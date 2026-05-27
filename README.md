# AI Maintenance Triage Workflow

An AI-powered triage pipeline for property maintenance tickets. When a tenant
submits a maintenance request in the **Properly** platform, this workflow
automatically analyzes it with an LLM agent, assigns a priority and ticket
type, generates safety guidance and troubleshooting steps, produces a probable
technician diagnosis — helping technicians prepare for the job and admins draft
a cost estimate for the reported concern — and writes the structured result back
into the application, notifying the admin and tenant by email.

The system combines three components:

| Component            | Role                                                                                                        | Hosted on                                |
| -------------------- | ----------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| **Properly backend** | Next.js app that owns tickets, fires the triage webhook, and persists results                               | `properly.wealthtech.website`            |
| **n8n workflow**     | Orchestration layer: receives the webhook, calls the AI agent, parses + validates the result, posts it back | n8n Cloud (`wealthy-flow.app.n8n.cloud`) |
| **Flowise agent**    | The LLM triage "brain" — turns a free-text maintenance request into structured JSON                         | Flowise Cloud (`cloud.flowiseai.com`)    |

---

## Architecture

```
 ┌──────────────────────┐   1. ticket created / re-triage
 │  Properly backend  │ ─────────────────────────────────┐
 │  (Next.js / Mongo)   │                                   │
 └──────────▲───────────┘                                   ▼
            │                                  ┌──────────────────────────┐
            │  4. POST result back             │  n8n: Maintenance AI      │
            │  /api/internal/tickets/          │  Triage Pipeline          │
            │      :ticketId/ai-triage         │                           │
            │  (PROCESSING → COMPLETED/FAILED) │  Receive Ticket           │
            │                                  │   → Normalize Payload     │
            └──────────────────────────────────│   → Mark Processing ──────┼──┐
                                               │   → Call Flowise Agent    │  │ 2. mark
                                               │   → Parse Result          │  │ PROCESSING
                                               │   → Is Triage Valid?      │  │
                                               │       ├─ yes → COMPLETED   │  │
                                               │       └─ no  → FAILED      │  │
                                               └────────────┬──────────────┘  │
                                                            │ 3. analyze       │
                                                            ▼                  │
                                               ┌──────────────────────────┐   │
                                               │  Flowise triage agent     │   │
                                               │  (LLM → structured JSON)  │   │
                                               └──────────────────────────┘   │
            ┌──────────────────────────────────────────────────────────────┘
            ▼
   5. emails: admin "triage complete" + tenant "triage complete"
```

### End-to-end flow

1. **Trigger.** A tenant creates a ticket (or an admin requests a re-triage).
   The backend (`src/lib/tickets/ai-triage-webhook.ts`) POSTs the ticket
   payload to the n8n production webhook.
2. **Mark processing.** n8n immediately calls back the internal API with
   `aiTriageStatus: PROCESSING` so the UI can show a live "analyzing" state.
3. **AI analysis.** n8n sends the ticket details to the Flowise prediction
   endpoint, using the `ticketId` as the Flowise `sessionId`.
4. **Parse & validate.** n8n robustly extracts JSON from the agent response
   (handles raw object, `text`/`json`/`output`/`answer` fields, or a JSON block
   embedded in prose). If a `priority` is present it is treated as valid.
5. **Write back.** n8n posts the full structured triage object with
   `aiTriageStatus: COMPLETED` (or `FAILED` with an error if nothing parseable
   came back).
6. **Notify.** On completion the backend advances the ticket status, maps the
   recommended ticket type, and sends admin + tenant "triage complete" emails.

---

## The n8n workflow

**File:** [`n8n/maintenance-ai-triage-pipeline.json`](n8n/maintenance-ai-triage-pipeline.json)
— import this into n8n via _Workflows → Import from File_.

**Webhook (trigger):**

- Production URL: `https://wealthy-flow.app.n8n.cloud/webhook/maintenance-triage`
- Test URL: `https://wealthy-flow.app.n8n.cloud/webhook-test/maintenance-triage`
- Method: `POST`
- Auth: header auth — requires an `Authorization: Bearer <secret>` header.

**Nodes:**

| Node                           | Type         | Purpose                                                                                  |
| ------------------------------ | ------------ | ---------------------------------------------------------------------------------------- |
| Receive Ticket From Backend    | Webhook      | Entry point; header-auth secured                                                         |
| Normalize Ticket Payload       | Set          | Maps `body.*` / top-level fields to a flat shape; stamps `aiTriageRunId = $execution.id` |
| Mark Triage Processing         | HTTP Request | Posts `PROCESSING` to the internal API                                                   |
| Call Flowise Triage Agent      | HTTP Request | Sends the request to Flowise (120s timeout, `continueErrorOutput`)                       |
| Parse Flowise Result           | Set          | Defensive JSON extraction from the agent response                                        |
| Is Triage Valid?               | If           | Passes when `triage.priority` exists                                                     |
| Save Triage Result (Completed) | HTTP Request | Posts the full `COMPLETED` triage object                                                 |
| Save Triage Result (Failed)    | HTTP Request | Posts `FAILED` + error message                                                           |

All callback HTTP nodes use `neverError: true`, so a transient backend failure
does not crash the run.

### Credentials required in n8n

- **Header Auth (incoming webhook)** — the shared secret the backend sends.
- **Header Auth (Flowise)** — `Authorization: Bearer <FLOWISE_API_KEY>`.
- **Header Auth (Properly internal API)** — `Authorization: Bearer <N8N_WEBHOOK_SECRET>`,
  which must match the backend's `N8N_WEBHOOK_SECRET` / `INTERNAL_API_SECRET`.

---

## The Flowise agent

**File:** [`flowise/maintenance-triage-agent.json`](flowise/maintenance-triage-agent.json)
— import via Flowise _→ Add New → Import Chatflow_.

- Prediction endpoint: `https://cloud.flowiseai.com/api/v1/prediction/8712c783-59f1-4c0c-b3c1-6adcced2bbee`
- Input: a single `question` string containing the ticket fields, plus
  `overrideConfig.sessionId = ticketId`.
- Output contract: **only** valid JSON matching the triage schema below.

### Chatflow design

It's a classic **LLM Chain** wiring three nodes:

```
Prompt Template ─┐
Anthropic Claude ┼─→ LLM Chain ─→ structured JSON
Advanced Struct. ┘
Output Parser
```

| Node                                  | Configuration                                                                                                                                              |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Anthropic Claude**                  | `claude-sonnet-4-6`, `temperature 0.2`, `maxTokens 2000`, streaming on. Requires an `anthropicApi` credential.                                             |
| **Prompt Template**                   | The triage analyst system prompt (classification + ticket-type + safety + writing-style guidance), ending in `MAINTENANCE REQUEST TO ANALYZE: {question}`. |
| **Advanced Structured Output Parser** | Zod schema enforcing the triage object, with **Autofix enabled** — on a parse failure it makes a second model call to repair the JSON.                     |
| **LLM Chain**                         | Ties model + prompt + parser together; outputs the validated JSON.                                                                                         |

The low temperature (0.2) keeps classifications consistent, and the
autofix parser plus n8n's defensive parsing give two layers of resilience
against malformed output.

### Agent output schema (Zod, enforced in Flowise)

The parser guarantees these enums/constraints before the result ever reaches n8n:

- `priority`: `EMERGENCY | HIGH | MEDIUM | LOW` (**required**)
- `recommendedTicketType`: `repair | inspection | installation | replacement | preventive-maintenance | emergency` (**required**)
- `safetyRisk`: `Low | Medium | High`
- `confidenceScore`: float `0–1` (**required**)
- `userReply`: string ≤4000 (**required**)
- string arrays (`safetyInstructions`, `userTroubleshootingSteps`, `missingInformation`, `riskType`) capped at 25 items × 500 chars
- `technicianDiagnosis`: optional object (`probableIssue`, `inspectionPoints`, `recommendedTools`, `safetyNotes`) — see [The technician diagnosis](#the-technician-diagnosis) below

### Safety rails (in the prompt)

- Never instructs tenants to handle gas, live electricity, structural work, or
  roof access — those get safety-only steps + a technician dispatch.
- Sets `needsHumanReview: true` and fills `missingInformation` when the request
  lacks essentials or confidence is `< 0.6`.
- `EMERGENCY` reserved for safety/property-damage risks (gas, fire, sparking
  outlets, active flooding, sewage backup, no heat in winter, broken exterior locks).

> ⚠️ Before sharing the export, confirm no live credential is baked into the
> Anthropic node — the committed copy carries only a credential _reference_,
> which you re-attach on import.

---

## Data contracts

### 1. Backend → n8n (webhook payload)

Sent by `triggerAiTriageWebhook` in `src/lib/tickets/ai-triage-webhook.ts`:

```jsonc
{
  "ticketId": "665f1a...",
  "title": "Kitchen sink leaking under cabinet",
  "description": "Water pooling under the sink whenever the tap runs...",
  "area": "Kitchen",
  "category": "Plumbing",
  "property": "Maple Court",
  "unit": "3B",
  "images": ["https://.../leak1.jpg"],
  "videos": [],
  "documents": [],
  "isReTriage": false,
  "priorMissingInformation": [],
  "aiTriageContext": {
    "recommendedTicketType": {
      "instruction": "Return recommendedTicketType as exactly one of these enum values...",
      "enum": ["...ticket type enum values..."],
      "options": [
        /* label/description options for the prompt */
      ],
    },
    "reTriage": { "isReTriage": false, "priorMissingInformation": [] },
  },
}
```

### 2. n8n → Backend (result callback)

`POST https://properly.wealthtech.website/api/internal/tickets/:ticketId/ai-triage`
with `Authorization: Bearer <secret>`. Lifecycle fields (`ticketAiTriageWorkflowSchema`):

```jsonc
{
  "aiTriageStatus": "PROCESSING" | "COMPLETED" | "FAILED",
  "aiTriageSource": "n8n",
  "aiTriageRunId": "<n8n execution id>",
  "aiTriageStartedAt": "ISO-8601",
  "aiTriageCompletedAt": "ISO-8601",
  "aiTriageFailedAt": "ISO-8601",
  "aiTriageError": "string (required when status is FAILED)",
  "priority": "<TICKET_PRIORITY enum>",
  "aiTriage": { /* triage object, see below */ }
}
```

The triage object (`ticketAiTriageSchema`) the agent must produce:

| Field                         | Type                          | Notes                                        |
| ----------------------------- | ----------------------------- | -------------------------------------------- |
| `recommendedTicketType`       | enum                          | Must match a Properly ticket-type enum value |
| `recommendedTicketTypeReason` | string (≤1000)                | Why this type                                |
| `priorityReason`              | string (≤1000)                | Why this priority                            |
| `isMinorFix`                  | boolean                       | Tenant-fixable?                              |
| `requiresTechnician`          | boolean                       | Needs a professional?                        |
| `immediateActionRequired`     | boolean                       | Urgent intervention?                         |
| `safetyInstructions`          | string[]                      | Safety guidance for the tenant               |
| `userTroubleshootingSteps`    | string[]                      | Self-help steps                              |
| `technicianDiagnosis`         | object \| null                | Probable-cause diagnosis + inspection plan for the tech (see below); `null` when not applicable |
| `userReply`                   | string (≤4000)                | Friendly message back to the tenant          |
| `routeTo`                     | string (≤160)                 | Suggested assignee/team                      |
| `confidenceScore`             | number 0–1                    | Model confidence                             |
| `needsHumanReview`            | boolean                       | Flag for admin review                        |
| `missingInformation`          | string[]                      | What's needed to triage fully                |
| `safetyRisk`                  | `"Low"`\|`"Medium"`\|`"High"` | Risk level                                   |
| `riskType`                    | string[]                      | Categories of risk                           |
| `adminNotes`                  | string (≤4000)                | Internal notes                               |
| `estimatedResponseWindow`     | string (≤160)                 | e.g. "within 24 hours"                       |
| `analyzedAt`                  | date                          | Set by n8n/backend                           |
| `analyzedBy`                  | string                        | `flowise-maintenance-triage-agent`           |

### The technician diagnosis

`technicianDiagnosis` is the part of the triage object aimed squarely at the
people who do the work — the dispatched technician and the admin who scopes and
prices the job. When the agent decides a professional is needed
(`requiresTechnician: true`), it tries to fill this object; otherwise it returns
`null` (e.g. for a tenant-fixable minor issue).

| Sub-field          | Type           | Notes                                                                              |
| ------------------ | -------------- | ---------------------------------------------------------------------------------- |
| `probableIssue`    | string (≤1000) | The agent's best assessment of the likely root cause behind the reported concern   |
| `inspectionPoints` | string[]       | Specific things the technician should check on site to confirm or rule out the cause |
| `recommendedTools` | string[]       | Tools and parts likely needed for the job                                          |
| `safetyNotes`      | string[]       | Hazards the technician should be aware of before starting                          |

Why it matters:

- **Technicians arrive prepared.** Instead of a bare free-text complaint, the
  technician gets a probable diagnosis, a focused checklist of inspection points,
  the tools/parts to bring, and any on-site safety hazards — so the first visit
  is more likely to resolve the issue rather than turn into a "come back with the
  right part" trip.
- **Admins can draft cost estimates faster.** The probable issue plus the
  recommended tools/parts give the admin a concrete starting point for scoping
  labor and materials, so a cost estimate for the reported concern can be drafted
  up front — before a technician is ever dispatched — and refined once the
  inspection points are confirmed on site.

Because the field is advisory (and the model is instructed to leave it empty
rather than guess), treat it as a head start for human judgment, not a final
quote.

On `COMPLETED`, the backend ([internal route](https://properly.wealthtech.website)) maps
`recommendedTicketType` to a real ticket type, advances a `pending` ticket to
`processing`, and dispatches admin + tenant emails.

---

## Environment variables (backend)

| Variable                             | Purpose                                                       |
| ------------------------------------ | ------------------------------------------------------------- |
| `N8N_MAINTENANCE_TRIAGE_WEBHOOK_URL` | n8n production webhook URL (triggers triage)                  |
| `N8N_WEBHOOK_SECRET`                 | Shared bearer secret for the webhook + internal callback auth |
| `INTERNAL_API_SECRET`                | Fallback secret accepted by the internal callback route       |

---

## Setup & deployment

1. **Import the Flowise chatflow** (`flowise/maintenance-triage-agent.json`),
   attach your LLM credentials, and note the prediction endpoint ID.
2. **Import the n8n workflow** (`n8n/maintenance-ai-triage-pipeline.json`),
   configure the three Header Auth credentials, point the Flowise node at your
   endpoint, and activate the workflow.
3. **Configure the backend** env vars (above) with the n8n webhook URL and the
   shared secret.
4. **Test:** create a maintenance ticket in Properly and watch the ticket's
   AI triage panel move `PROCESSING → COMPLETED`.

### Manual test (without the UI)

```bash
curl -X POST https://wealthy-flow.app.n8n.cloud/webhook/maintenance-triage \
  -H "Authorization: Bearer $N8N_WEBHOOK_SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "ticketId": "TEST-123",
    "title": "No hot water in bathroom",
    "description": "The shower only runs cold since this morning.",
    "area": "Bathroom",
    "category": "Plumbing"
  }'
```

---

## Repository layout

```
.
├── README.md
├── n8n/
│   └── maintenance-ai-triage-pipeline.json   # importable n8n workflow
└── flowise/
    └── maintenance-triage-agent.json         # importable Flowise chatflow
```

---

## Capstone notes

This project demonstrates an end-to-end **AI agent orchestration** pattern:

- **Decoupled, async design** — the backend fires-and-forgets, n8n owns the
  long-running orchestration, and results stream back via a secured internal
  callback with a `PROCESSING → COMPLETED/FAILED` lifecycle.
- **Resilience** — defensive JSON parsing, validation gating, `neverError`
  callbacks, and an explicit failure path.
- **Structured AI output** — a strict JSON schema turns free-text complaints
  into actionable, typed data that drives ticket routing, priority, tenant
  guidance, and notifications.
