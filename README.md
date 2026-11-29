# AI-Assisted Software Delivery Platform: Architecture & Operations

**Johnson Sheffield**, AI Engineer

I design and operate a multi-agent software engineering platform that builds, tests, reviews, and releases production systems. I own the architecture, specifications, quality gates, and release decisions; AI coding agents implement the work inside a pipeline I designed to route every change through independent review, verified test evidence, and a recorded approval pinned to the exact commit.

**At a glance**

- 30+ production releases per week on the primary platform over the most recent three weeks, each with a rollback tag
- 7,300+ automated tests gating every push to main
- Daily database reads cut ~85% through performance budgets
- 3,100+ independent review receipts and 15,000+ logged orchestration events
- ~2,400 commits per month across multiple production codebases

---

## The multi-agent development platform

```mermaid
flowchart TD
  H[Human owner] -->|goals, priorities| L[Lead agent per product]
  L -->|work order| D[Dispatcher]
  R[(Routing config<br/>risk tier to model)] --> D
  D -->|isolated git worktree| C[Single-use coder agent]
  C -->|branch + raw test output| V[Independent reviewer agent]
  V --> VD{Approved?}
  VD -->|no: findings| L
  VD -->|yes: receipt keyed<br/>to work-order hash| G{Full suite on<br/>merged tree}
  G -->|fail| L
  G -->|pass| A[Recorded approval<br/>pinned to exact commit]
  H -->|approves exact commit| A
  A --> T[Release tag + rollback tag] --> P[Deploy]
  P --> B[Browser verification agent]
  D & V & G --> E[(Telemetry event log)]
```

- **Role separation.** A lead agent per product plans work and writes scoped work orders. Fresh, single-use coder agents carry out each order. Independent reviewer agents, never the coder, approve or reject the change. A fleet-manager agent owns releases and process rules.
- **Risk-based model routing.** Every task gets a risk tier (none, normal, critical) that maps to a model and effort level from one config file. Routine work goes to a fast mid-tier model; critical reviews go to a frontier model.
- **Multi-provider failover.** A mode switch moves the entire agent team between Anthropic, OpenAI, and Google when quotas or outages hit.
- **Worktree isolation.** Every job runs in its own Git worktree under a fixed root. The dispatcher refuses any job pointed elsewhere, so parallel agents never share a working tree.
- **Hash-bound review receipts.** Each approval is recorded as a receipt keyed to the SHA-256 of the exact work order. If the order changes, the old approval no longer matches and a fresh review is required.
- **Evidence over claims.** Reviewers accept only raw test-runner output (tests, pass, fail, exit code), never an agent's statement that tests passed. The full suite runs on the merged tree before anything reaches main.
- **Manual mutation testing.** New tests must fail against deliberately broken code, proving they can actually catch the bug.
- **Browser verification agents.** After each release, a headless-browser agent signs in to the live app and checks the changed screens.
- **Telemetry.** Every dispatch, review, and gate decision is written to an append-only event log used for cost and throughput reporting.
- **Release discipline.** Every production release requires a recorded approval pinned to the exact commit and gets a release tag plus a rollback tag.

---

## Production systems

### 1. Multi-tenant SaaS CRM and workflow automation (serverless, Firebase / GCP)

```mermaid
flowchart LR
  U[Browser app] --> API[API functions]
  API --> DB[(Document DB<br/>per-tenant security rules)]
  DB -->|change events| O[(Outbox)]
  O --> W[Drain worker<br/>lease + takeover]
  W --> S[(Per-tenant search index)]
  REC[Scheduled reconciler] -->|compare| DB
  REC -->|repair| S
  API & W --> M[Read meter] --> MON[Cloud Monitoring alerts]
```

Per-tenant data isolation enforced by security rules; a change-data-capture search pipeline with an outbox, lease-based drain workers, and a scheduled reconciler; durable LLM background jobs with automatic recovery; Cloud Monitoring alert policies defined as code; and a per-function database read meter with read budgets.

### 2. Real-time voice platform

```mermaid
flowchart LR
  AG[Browser dialer] --> SV[Dialer server]
  SV <--> TP[Telephony provider]
  TP -->|status webhooks| SV
  SV -->|calls, callbacks| CRM[(CRM: source of record)]
  CRM -->|due callbacks| SV
```

Browser-based calling through Twilio with callback reconciliation against the CRM as the single source of record, using optimistic concurrency control (version checks) to handle out-of-order webhooks.

### 3. Event-driven LLM messaging microservices (Cloud Run, Pub/Sub)

```mermaid
flowchart LR
  EXT[Messaging provider] -->|webhook| IN[Ingest service]
  IN --> Q[[Pub/Sub]] --> RT[Inbound router]
  RT --> OR[Orchestrator]
  OR <-->|state + retrieval context| DB[(Conversation store)]
  OR <-->|prompt / reply| LLM[Reply generator<br/>LLM + rule checks]
  OR --> SND[Rate-limited sender] --> EXT
```

Separately deployed services for webhook ingest, inbound routing, orchestration, LLM reply generation with retrieval context, rate-limited sending, and authentication. Rule-based quality checks score tone, intent, and next action.

### 4. Tenant migration pipeline

```mermaid
flowchart LR
  SRC[(Source env)] --> X[Copy tenant files<br/>refuse unsafe paths] --> MAN[(SHA-256 manifest)]
  MAN --> VER{Verify-only pass:<br/>file set + hashes match}
  VER -->|mismatch| STOP[Stop, no cutover]
  VER -->|match| CUT[Cutover] --> DST[(Target env)]
```

Moves tenants between environments with hash-verified transfers: every file is recorded in a SHA-256 manifest, and a separate verify-only pass checks that the target's file set and hashes match exactly before cutover. Symlinks and unsafe paths are refused.

### 5. OAuth 2.0 authorization server

An OAuth 2.0 authorization server (authorization code flow) that lets outside apps connect to the voice platform. Codes and tokens are stored only as SHA-256 hashes, so the plaintext secret never touches the database. Authorization codes are short-lived and redeemed exactly once inside a database transaction. Refresh rotates the access token and kills the old one, and tokens can be revoked. Storage is durable and shared, so a token issued on one Cloud Run replica validates on every other, and survives restarts. Expired records are removed automatically with database TTLs. I also built OAuth client integrations for third-party CRMs. The Zoho integration keeps per-tenant credentials with per-tenant file locking, atomic credential writes (temp file, fsync, then swap), an HTTPS host allowlist for outbound calls, and errors with tokens and URLs redacted. The GoHighLevel integration handles the OAuth callback, stores each account's tokens with their expiry, and refreshes them.

---

## Engineering techniques

- **Concurrency control:** leases with takeover and recovery for single-writer background workers; optimistic concurrency control (version checks) for webhook races
- **Durable jobs:** crash-safe job records with scheduled recovery sweeps that restart stalled work
- **Idempotency:** repeated webhook deliveries and retries never double-send
- **CI/CD gates:** full suite, independent review, browser check, recorded approval, tag, deploy
- **Performance budgets:** read limits written as requirements and checked by tests that stay flat as data grows

## Stack

Claude Code, OpenAI Codex, Google Gemini, MCP · JavaScript / Node.js, Python · Google Cloud Run, Firebase, Firestore, Pub/Sub, Cloud Monitoring · Docker, Terraform, GitHub Actions · Twilio, Vapi · OAuth 2.0, REST, webhooks

---

Source code is proprietary. Live walkthroughs are available on request.

**Contact:** via LinkedIn or the email on my resume.
