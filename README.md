# REWIND
### Give AI agents the power to pay. Keep humans in control.

**A reversible payment-control layer for AI-agent payments, built on PayPal Sandbox.**

REWIND introduces a safety checkpoint between an AI agent's payment request and the actual movement of money. Owners define signed spending mandates, a deterministic Guardian evaluates every payment, and an authorization is held during an undo window before capture.

**Agents propose. REWIND verifies. Owners stay in control.**

---

## The problem

AI agents are becoming capable of taking actions on behalf of people — including making purchases and initiating payments.

But giving an agent the ability to pay introduces a critical question:

**How do we let an AI agent spend money without giving it unrestricted financial authority?**

A payment can be technically valid and still be wrong:

- The recipient is not the intended payee.
- The requested amount exceeds the owner's limit.
- The same invoice is submitted more than once.
- A mandate has expired or been revoked.
- A payment is replayed or processed more than once.
- An owner realizes a payment should not proceed — but the payment has already been captured.

Traditional payment authorization alone does not provide a meaningful opportunity to reconsider an individual payment after authorization.

REWIND addresses this gap with **signed spending mandates, deterministic verification, and a reversible authorization window.**

## The solution

REWIND places a policy-enforcement and reversibility layer between an AI agent and PayPal.

An owner defines a mandate specifying:

| Mandate field | Purpose |
|---|---|
| Authorized payee | Who the agent is allowed to pay |
| Per-payment cap | Maximum amount allowed in one transaction |
| Total budget | Overall spending limit |
| Currency | Mandated transaction currency (USD) |
| Purpose | Reason for the spending mandate |
| Expiry | When the mandate stops being valid |
| Undo window | Time available to reverse an authorized payment before capture |

Each mandate is canonicalized and signed using **HMAC-SHA256**. REWIND verifies the stored signature before relying on the mandate.

The AI agent can request a payment and retrieve its status. It cannot directly authorize, capture, void, or refund payments.

The server-side orchestrator retains those privileged operations.

---

## Architecture

The system is organized around four responsibilities:

1. **Intent** — the owner defines what the agent is allowed to spend.
2. **Verification** — the Guardian checks the request against the mandate and observed payment data.
3. **Reversibility** — the authorization remains held during the undo window.
4. **Execution** — the orchestrator captures only after the hold expires, unless the owner undoes it first.

### System architecture

```mermaid
flowchart TB
    Owner["Owner"]
    Dashboard["Next.js Dashboard"]
    Agent["LangChain AI Agent<br/>OpenRouter"]
    API["REWIND API Routes"]
    Orchestrator["Payment Orchestrator"]
    Guardian["Deterministic Guardian<br/>Rules R1–R5"]
    Mandate["Signed Spending Mandate<br/>HMAC-SHA256"]
    DB[("Supabase PostgreSQL<br/>Budget · Payments · Audit")]
    Approval["Approval Provider"]
    Buyer["PayPal Sandbox Buyer"]
    Kernel["Kernel Browser Provider<br/>Optional"]
    PayPalAdapter["PayPal Orders v2 Adapter"]
    PayPal[("PayPal Sandbox")]
    Worker["Background Release Worker"]
    Webhook["Optional Webhook Notifications"]

    Owner --> Dashboard
    Dashboard --> API
    Agent -->|"request_payment<br/>get_payment_status"| API
    API --> Orchestrator
    Orchestrator --> Mandate
    Orchestrator --> Guardian
    Orchestrator <--> DB
    Orchestrator --> Approval
    Approval --> Buyer
    Approval -. Optional .-> Kernel
    Orchestrator --> PayPalAdapter
    PayPalAdapter <-->|"Orders · Authorizations<br/>Captures · Voids · Refunds"| PayPal
    Worker --> Orchestrator
    Dashboard -. "3-second fallback polling" .-> API
    Orchestrator -. Optional .-> Webhook
```

### Technology stack

| Layer | Technology |
|---|---|
| Frontend | Next.js, React, TypeScript |
| AI agent | LangChain, OpenRouter |
| Payment processing | PayPal Orders v2 — Sandbox |
| Payment policy engine | Custom deterministic Guardian |
| Mandate integrity | HMAC-SHA256 |
| Persistence | Supabase PostgreSQL |
| Atomic budget operations | PostgreSQL transactions and RPCs |
| Dashboard data grid | AG Grid Community |
| Optional browser automation | Kernel, Playwright |
| Background processing | Node.js worker |
| Deployment configuration | Render Blueprint |
| Validation | Zod |
| Testing | Node.js test runner and integration scripts |

---

## How REWIND works

### End-to-end payment lifecycle

```mermaid
flowchart TD
    A["1. Owner creates a mandate"] --> B["2. Mandate is signed and stored"]
    B --> C["3. Agent requests payment"]
    C --> D["4. Guardian preflight checks R1–R4"]
    D -->|Rejected| X["Reject request<br/>No budget reservation<br/>No PayPal order"]
    D -->|Passed| E["5. Atomically reserve budget"]
    E --> F["6. Create PayPal AUTHORIZE order"]
    F --> G["7. Buyer approves Sandbox checkout"]
    G --> H["8. Server authorizes payment"]
    H --> I["9. Read back PayPal order and authorization"]
    I --> J["10. Guardian evaluates R1–R5"]
    J -->|Rejected| K["Attempt authorization void"]
    K --> L["Verify void result"]
    L --> M["Rejected if void confirmed<br/>Failed if verification fails"]
    J -->|Passed| N["11. Payment enters HELD state"]
    N --> O{"Owner action or release time?"}
    O -->|Undo| P["Void authorization"]
    P --> Q["Verify VOIDED<br/>Release reserved budget"]
    O -->|Undo window expires| R["Worker claims payment"]
    R --> S["Capture authorization"]
    S --> T["Verify completed capture"]
    T --> U["Move reserved budget to spent"]
    U --> V["Optional refund request"]
```

### Step-by-step explanation

**1. Create a mandate**

The owner creates a spending mandate. REWIND validates its fields, generates a canonical representation, and signs it using HMAC-SHA256.

**2. Submit a payment request**

The agent submits:

- Mandate ID
- Payee email
- Amount in integer USD cents
- Invoice ID

The agent does not receive direct access to PayPal payment operations.

**3. Guardian preflight**

Before creating a PayPal order, the server evaluates the request against the mandate. R1–R4 are checked at this stage. R5 is deferred because PayPal order and authorization IDs do not yet exist.

A rejected request is persisted as a rejected attempt. No budget is reserved and no PayPal order is created.

**4. Atomic budget reservation**

If preflight succeeds, the persistence layer atomically checks the mandate budget and reserves the requested amount. Duplicate invoices and budget conflicts are rejected.

**5. PayPal authorization**

REWIND creates a PayPal Orders v2 order with `intent=AUTHORIZE`. The Sandbox buyer approves the order. The server then authorizes it and reads the order and authorization back from PayPal.

**6. Post-authorization verification**

The Guardian evaluates all five rules using the observed provider data. If verification fails, REWIND attempts to void the authorization and checks the result.

If the verification passes, the payment enters the `held` state.

**7. Undo window**

The authorization remains uncaptured for the duration specified by the mandate. During this period, the owner can select **Undo**.

**8. Capture**

Once the undo window expires, the background worker claims the payment and attempts capture. A completed capture moves the amount from reserved budget to spent budget.

**9. Refund**

A captured payment can be submitted for a separate refund. REWIND records it as refunded only when PayPal confirms `COMPLETED`.

---

## The Guardian — five deterministic rules

The Guardian is the central policy-enforcement component of REWIND.

It does not rely on an LLM to decide whether a payment is permitted. It evaluates structured payment evidence against explicit mandate constraints.

| Rule | Name | What it verifies |
|---|---|---|
| **R1** | Payee Verification | The payee observed from PayPal matches the authorized mandate recipient, case-insensitively. |
| **R2** | Amount & Budget | The amount is positive, within the per-payment cap, within the remaining total budget, and uses the mandated currency. |
| **R3** | Invoice Uniqueness | The invoice ID exists and has not already been used under the same mandate. |
| **R4** | Mandate Validity | The mandate is active, unexpired, and not revoked. |
| **R5** | Replay Protection | PayPal order and authorization IDs exist, have not been processed globally, and the observed payment remains authorized. |

### Two-stage verification

```mermaid
flowchart LR
    A["Payment Request"] --> B["Preflight"]
    B --> C["R1"]
    B --> D["R2"]
    B --> E["R3"]
    B --> F["R4"]
    B --> G["R5 Deferred"]
    G --> H["PayPal Authorization"]
    H --> I["Provider Readback"]
    I --> J["Post-Authorization Guardian"]
    J --> K["R1–R5"]
    K --> L{"Decision"}
    L -->|PASS| M["Held"]
    L -->|REJECT| N["Void and verify"]
```

The two stages matter:

- **Preflight** prevents invalid requests from reaching PayPal.
- **Post-authorization verification** checks the actual payment details returned by PayPal, rather than trusting only the original request.

Every decision records its phase, verdict, and individual rule evidence, including expected and actual values.

---

## Undo is not Refund

One of REWIND's central design decisions is the distinction between reversing an authorization and returning money after capture.

<details>
<summary><strong>Undo — before capture</strong></summary>

- Available only while a payment is `held`.
- Voids the PayPal authorization.
- Requires PayPal to confirm `VOIDED`.
- Releases the reserved budget.
- The payment was not captured.

**Undo means stopping the payment before capture.**

</details>

<details>
<summary><strong>Refund — after capture</strong></summary>

- Available only after a payment reaches `captured`.
- Initiates a separate PayPal refund operation.
- Requires PayPal to report `COMPLETED` before REWIND marks it `refunded`.
- Restores spent budget only after confirmed completion.

**Refund means requesting the return of money that has already been captured.**

</details>

### Payment state machine

```mermaid
stateDiagram-v2
    [*] --> requested
    requested --> authorized: Buyer approval and authorization
    requested --> rejected: Preflight or reservation rejection
    requested --> failed: Provider operation failure
    authorized --> held: Guardian passes
    authorized --> rejected: Guardian fails and void is verified
    authorized --> failed: Verification or void failure
    held --> voided: Owner Undo, void verified
    held --> captured: Capture completed
    held --> failed: Definitive operation failure
    captured --> refunded: Refund completed
```

**Important:** a PayPal capture or refund can be `PENDING`. A pending capture leaves the payment held so that a later worker pass can reconcile or retry it. A pending refund does not mark the payment as refunded.

A `failed` status is not proof that PayPal voided an authorization. If a void could not be verified, inspect the matching authorization in PayPal Sandbox.

---

## Budget integrity

REWIND separates reserved funds from captured spending.

```text
Available Budget = Total Cap - Spent Total - Reserved Total
```

| Event | Budget effect |
|---|---|
| Payment reservation | Increases reserved total |
| Verified authorization void | Releases reserved total |
| Completed capture | Moves reserved amount to spent |
| Completed refund | Restores spent budget |
| Pending capture | Keeps payment held; reservation remains |
| Pending refund | Keeps payment captured; spent budget remains |

Reservations are performed atomically in the persistence layer to protect against concurrent payment requests exceeding the mandate's total budget.

---

## AI agent and human control

REWIND uses LangChain with OpenRouter to interpret payment instructions and invoke a limited set of tools.

The agent exposes only:

| Tool | Capability |
|---|---|
| `request_payment` | Submit a payment request under an existing mandate. |
| `get_payment_status` | Retrieve the status of an existing payment. |

The dashboard agent route also checks that the model's tool arguments match the mandate, payee, amount, and invoice supplied by the user.

The agent cannot directly:

- Authorize a PayPal order.
- Capture an authorization.
- Void a payment.
- Issue a refund.
- Modify a spending mandate.

The orchestrator and Guardian remain authoritative regardless of whether a request originates from the dashboard or the AI agent.

---

## Run locally

### Prerequisites

- Node.js **24.16.0** (the version pinned in the Render Blueprint).
- npm.
- PayPal Developer Sandbox REST app credentials.
- A PayPal Sandbox business account for the payee.
- A separate PayPal Sandbox personal account for buyer approval.
- A configured Supabase project.
- An OpenRouter API key and model identifier if you want to use the AI agent.

### 1. Clone the repository

```bash
git clone https://github.com/KushalJain07/paypal-ai-hackathon.git
cd paypal-ai-hackathon
```

### 2. Install dependencies

```bash
npm ci
```

### 3. Create your environment file

**Windows PowerShell:**

```powershell
if (-not (Test-Path .env)) {
    Copy-Item .env.example .env
}
notepad .env
```

**macOS / Linux:**

```bash
cp .env.example .env
```

Configure the required server-side variables in `.env`.

For the standard local demonstration, use manual buyer approval:

```dotenv
PAYPAL_BASE_URL=https://api-m.sandbox.paypal.com
APPROVAL_PROVIDER=manual
APPROVAL_FALLBACK_MANUAL=true
```

The checked-in `.env.example` selects Kernel approval; change it to `manual` for this basic setup. Kernel is optional.

The Supabase project must have the repository's versioned persistence schema provisioned. Its migration files are maintained under `supabase/migrations/`; database administration commands are intentionally not part of this quick-start.

### 4. Generate a mandate signing secret

Run:

```bash
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

Copy the generated value into:

```dotenv
MANDATE_SIGNING_SECRET=your_generated_secret
```

Use at least 32 characters. Keep the same signing secret across restarts and deployments so previously created mandate signatures remain verifiable.

### 5. Start the application

```bash
npm run dev
```

Open:

**http://localhost:3000/rewind/mandates**

The dashboard provides the mandate, payment, and simulator interfaces.

### 6. Start the release worker

Open a second terminal in the repository root.

For local development, explicitly load `.env`:

```bash
node --env-file=.env --disable-warning=MODULE_TYPELESS_PACKAGE_JSON scripts/worker.ts
```

The worker periodically recovers stale release claims and processes payments whose undo windows have expired.

On Render, environment variables are injected by the platform, so the configured worker command is `npm run worker`.

The dashboard also polls the release endpoint every three seconds as a fallback.

---

## Environment configuration

Keep all credentials server-side. Never commit `.env` or expose private keys through browser code.

| Variable | Purpose |
|---|---|
| `PAYPAL_CLIENT_ID` | PayPal Sandbox REST application client ID. |
| `PAYPAL_CLIENT_SECRET` | PayPal Sandbox REST application secret. |
| `PAYPAL_BASE_URL` | Must be `https://api-m.sandbox.paypal.com`. |
| `MANDATE_SIGNING_SECRET` | HMAC-SHA256 signing secret, minimum 32 characters. |
| `SUPABASE_URL` | Configured Supabase project URL. |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-side Supabase service-role key. |
| `APPROVAL_PROVIDER` | `manual` or `kernel`. |
| `APPROVAL_FALLBACK_MANUAL` | Allows manual approval when Kernel fails. |
| `KERNEL_API_KEY` | Optional Kernel API key. |
| `KERNEL_PROFILE_NAME` | Optional persistent Kernel browser profile. |
| `SANDBOX_BUYER_EMAIL` | Sandbox buyer email for Kernel approval. |
| `SANDBOX_BUYER_PASSWORD` | Sandbox buyer password for Kernel approval. |
| `PAYPAL_SMOKE_PAYEE_EMAIL` | Default Sandbox business/payee email for smoke scripts. |
| `OPENROUTER_API_KEY` | OpenRouter API key for the AI agent. |
| `OPENROUTER_MODEL` | OpenRouter model identifier. |
| `REWIND_API_BASE_URL` | Optional API base URL for the standalone agent CLI; defaults to localhost. |
| `WORKER_INTERVAL_MS` | Optional worker polling interval; default 3000 ms. |
| `STALE_CLAIM_SECONDS` | Optional stale-claim recovery threshold; default 120 seconds. |
| `ZAPIER_WEBHOOK_URL` | Optional HTTPS webhook for payment event notifications. |

`PAYPAL_AUTOMATION_ENABLED` belongs to the separate legacy Payouts prototype; it does not configure REWIND's Orders v2 payment flow.

---

## Testing and verification

The repository includes unit tests and dedicated scripts for integration checks.

### Standard project checks

```bash
npm test
npm run lint
npm run typecheck
npm run build
```

| Command | Purpose |
|---|---|
| `npm test` | Runs domain, persistence, PayPal, orchestrator, API, notification, and worker tests. |
| `npm run lint` | Runs ESLint. |
| `npm run typecheck` | Runs TypeScript checking with `tsc --noEmit`. |
| `npm run build` | Creates the Next.js production build. |

These commands should be run in your local checkout. Their presence in the repository does not imply that they have already passed in every environment.

### PayPal Sandbox smoke test

```bash
npm run paypal:smoke -- --payee-email <sandbox-business-email>
```

This script:

1. Creates a Sandbox authorization order.
2. Waits for manual buyer approval.
3. Authorizes and reads back the order.
4. Attempts capture and, only after completed capture, a refund.
5. Creates a second authorization order.
6. Authorizes and voids the second order.

The default amount is 5000 cents (USD 50.00). The script creates persistent Sandbox transactions. A pending capture is not refunded; inspect the detailed output rather than assuming that a final success message means every operation completed.

### End-to-end scenarios

```bash
npm run e2e -- valid-capture --payee-email <sandbox-business-email>
```

Supported scenarios:

| Scenario | What it demonstrates |
|---|---|
| `valid-capture` | Valid mandate, authorization, hold, and capture attempt. |
| `undo` | Owner reverses a held authorization. |
| `refund` | Capture followed by a separate refund attempt. |
| `wrong-payee` | R1 rejects an unauthorized recipient. |
| `over-cap` | R2 rejects an amount above the per-payment cap. |
| `reused-invoice` | R3 rejects a duplicate invoice. |
| `expired-mandate` | R4 rejects an expired mandate. |

The E2E script uses real configured persistence and PayPal Sandbox operations. It creates persistent mandate/payment records. The successful payment scenarios require manual Sandbox buyer approval.

The test mandate uses a USD 100 per-payment cap, USD 200 total cap, a USD 5 test payment, a 10-second undo window, and a 24-hour expiry except for the expired-mandate scenario.

The E2E script invokes the release operation itself; a separate background worker is not required for that script.

**Note:** PayPal may return `PENDING` for capture or refund operations. The payment must not be described as captured or refunded until the corresponding completion is confirmed.

### Optional Kernel approval test

```bash
npm run kernel:approve
```

Requires Kernel credentials and Sandbox buyer credentials. It creates a USD 5 Sandbox order and checks whether PayPal reports the order as `APPROVED`.

If manual fallback is enabled, a passing result does not by itself prove that Kernel completed the browser approval.

### Optional Supabase persistence check

The repository also contains `npm run supabase:smoke` for validating the configured persistence RPC. It is an optional integration test and requires the relevant database schema to be provisioned.

---

## Deployment — Render

The repository includes a Render Blueprint (`render.yaml`) defining two services.

| Service | Responsibility |
|---|---|
| `rewind-web` | Next.js application and API routes. |
| `rewind-worker` | Background release and stale-claim recovery. |

### Deployment configuration

The Blueprint configures:

- Node.js `24.16.0`.
- Web build: `npm ci && npm run build`.
- Web start: `npm run start`.
- Worker build: `npm ci && npm run build`.
- Worker start: `npm run worker`.
- Health endpoint: `/api/rewind/health`.
- PayPal Sandbox API endpoint.
- Shared Supabase and mandate-signing configuration.

To deploy:

1. Connect the repository to Render.
2. Create a new Blueprint using `render.yaml`.
3. Configure the required secrets for both services.
4. Use the same `MANDATE_SIGNING_SECRET` for the web and worker services.
5. Keep PayPal configured for Sandbox only.
6. Configure OpenRouter and optional Kernel credentials where required.
7. Verify the web health endpoint and confirm that the worker is running.

The presence of a deployment Blueprint does not mean a live deployment has already been verified.

---

## Security and engineering considerations

REWIND is designed around a strict separation of responsibilities:

- The AI agent proposes payment requests; it does not execute privileged payment operations.
- The Guardian uses deterministic rules rather than model-generated authorization decisions.
- Mandates are signed and verified using HMAC-SHA256.
- Budget reservations are atomic to prevent concurrent requests from exceeding the mandate budget.
- PayPal order and authorization IDs are checked for replay.
- Payment actions use claims to prevent concurrent Undo and capture operations.
- Stale release claims are reconciled against PayPal before retrying uncertain operations.
- Payment events and Guardian decisions are persisted for auditability.
- The PayPal adapter enforces the Sandbox API endpoint.

### Current scope and limitations

REWIND is a hackathon prototype, not a production payment platform.

- **Sandbox only:** the PayPal adapter rejects non-Sandbox API endpoints.
- **No owner authentication yet:** dashboard and payment APIs are not protected by user sessions. Do not expose the prototype to untrusted users.
- **Kernel is optional and not live-verified:** manual Sandbox approval is the recommended demonstration path.
- **OpenRouter live execution is not established by source code alone:** configure credentials and verify the agent flow in your environment.
- **Render is configured, not confirmed live:** the Blueprint describes the services but does not prove deployment.
- **Zapier is optional:** webhook notification code exists, but a live Zap is not configured by the repository.
- **Refund completion depends on PayPal:** a refund request is not equivalent to a completed refund.
- **Failure is not proof of void:** when an authorization void cannot be verified, inspect the actual PayPal Sandbox authorization.
- **Dashboard approval-link handoff needs verification:** the project demo notes identify a gap in the payment-request route's approval URL response. The backend E2E flow can be used to verify the Sandbox payment path independently.
- **Legacy Payouts code remains in the repository:** it is separate from REWIND's Orders v2 flow.

---

## Repository structure

```text
paypal-ai-hackathon/
│
├── app/
│   ├── rewind/
│   │   ├── mandates/
│   │   ├── payments/
│   │   └── simulator/
│   └── api/
│       └── rewind/
│
├── components/
│   └── rewind/
│
├── domain/
│   ├── guardian.ts
│   ├── mandate.ts
│   ├── payment.ts
│   ├── decision.ts
│   └── state-machine.ts
│
├── orchestrator/
│   ├── service.ts
│   └── ports.ts
│
├── paypal/
│   ├── sandbox-payment-provider.ts
│   ├── manual-approval-provider.ts
│   └── kernel-approval-provider.ts
│
├── persistence/
│   ├── supabase.ts
│   └── ...
│
├── supabase/
│   └── migrations/
│
├── src/
│   ├── agent/
│   ├── api/
│   └── config/
│
├── notifications/
├── scripts/
├── tests/
├── docs/
│
├── render.yaml
├── package.json
└── README.md
```

### Key modules

| Module | Responsibility |
|---|---|
| `domain/` | Mandates, payment types, Guardian rules, and state machine. |
| `orchestrator/` | Payment lifecycle, signing, authorization, Undo, capture, refund, and recovery. |
| `paypal/` | PayPal Sandbox Orders v2 integration and approval providers. |
| `persistence/` | Persistence contracts and Supabase implementation. |
| `src/agent/` | LangChain/OpenRouter payment agent. |
| `app/api/rewind/` | Server-side REWIND API routes. |
| `scripts/` | Worker, smoke tests, E2E scenarios, and agent demo. |
| `notifications/` | Optional payment event notifications. |
| `tests/` | Automated tests across domain, provider, persistence, API, and worker layers. |

---

## The bigger idea

REWIND is built around a simple principle:

**AI agents should be able to act, but their authority should remain bounded, observable, and reversible.**

Instead of choosing between fully autonomous payments and no autonomy at all, REWIND introduces a controlled execution model:

**Mandate → Verify → Authorize → Hold → Undo or Capture.**

The goal is not merely to stop bad payments.

It is to make agentic payments safer to delegate in the first place.

---

**REWIND — Agents propose. REWIND verifies. You can still rewind.**

*Built for the PayPal AI Hackathon 2026.*