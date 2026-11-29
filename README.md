# AI-Assisted Software Delivery Platform: Architecture & Operations

**Johnson Sheffield**, AI Engineer

I design and operate a multi-agent software engineering platform that builds, tests, reviews, and releases production systems. I own the architecture, specifications, quality gates, and release decisions; AI coding agents implement the work inside a pipeline I designed to route every change through independent review, verified test evidence, and a recorded approval pinned to the exact commit.

**At a glance**

- 30+ production releases per week on the primary platform over the most recent three weeks, each tagged so the previous release can be redeployed
- 7,300+ automated tests gating every push to main
- Daily database reads cut ~85% through performance budgets
- 3,100+ independent review receipts and 15,000+ logged orchestration events
- ~2,400 commits per month across multiple production codebases

## Proof

Real output from the platform, with identifying details hidden.

![Daily database reads](images/reads-chart.svg)
*Daily database reads on the production CRM, 11-14 to 11-28 (UTC), against a 192k/day goal. The spikes on 11-17, 11-20 and 11-27 came from full-scan queries.*

![Test suite summary](images/test-suite.svg)
*Raw test-runner summary from the full suite on a merged tree: 7,379 tests, 7,377 pass, 0 fail.*

![Release tags](images/release-tags.svg)
*Production release tags, newest first (feature suffixes hidden). Rollback means redeploying the previous tag.*

![Routing table](images/routing-table.svg)
*The routing config that maps each risk tier to a model and effort level (comments removed).*

![Review receipt](images/review-receipt.svg)
*One review receipt, keyed to the hash of the exact work order, with an expiry (hashes truncated, paths and names hidden).*

---

## The multi-agent development platform

**Build & Review**

```mermaid
flowchart TD
  H[Human owner] -->|goals, priorities| L[Lead agent per product]
  L -->|work order| D[Dispatcher]
  R[(Routing config<br/>risk tier to model)] --> D
  D -->|isolated git worktree| C[Single-use coder agent]
  C -->|branch + raw test output| V[Independent reviewer agent]
  V --> VD{Approved?}
  VD -->|no: findings| L
  VD -->|yes: receipt keyed<br/>to work-order hash| OUT([To Release & Verify])
  D & V --> E[(Telemetry event log)]
```

**Release & Verify**

```mermaid
flowchart TD
  IN([Approved change]) --> G{Full suite on<br/>merged tree}
  G -->|fail| L[Lead agent]
  G -->|pass| A[Recorded approval<br/>pinned to exact commit]
  H[Human owner] -->|approves| A
  A --> FM[Fleet-manager agent]
  FM --> T[Release tag] --> P[Deploy]
  P --> B{Browser verification agent}
  B -->|fail: lead cannot<br/>report done| L
  B -->|pass| DONE([Release complete])
  G --> E[(Telemetry event log)]
```

- **Role separation.** A lead agent per product plans work and writes scoped work orders. Fresh, single-use coder agents carry out each order. Independent reviewer agents, never the coder, approve or reject the change. A fleet-manager agent owns releases: it tags and deploys commits that have passed the gates and carry a recorded approval, and it maintains the process rules.
- **Risk-based model routing.** Every task gets a risk tier (none, normal, critical) that maps to a model and effort level from one config file. Routine work goes to a fast mid-tier model; critical reviews go to a frontier model.
- **Multi-provider failover.** A mode switch moves the entire agent team between Anthropic, OpenAI, and Google when quotas or outages hit.
- **Worktree isolation.** Every job runs in its own Git worktree under a fixed root. The dispatcher refuses any job pointed elsewhere, so parallel agents never share a working tree.
- **Hash-bound review receipts.** Each approval is recorded as a receipt keyed to the SHA-256 of the exact work order. If the order changes, the old approval no longer matches and a fresh review is required.
- **Evidence over claims.** Reviewers accept only raw test-runner output (tests, pass, fail, exit code), never an agent's statement that tests passed. The full suite runs on the merged tree before anything reaches main.
- **Manual mutation testing.** New tests must fail against deliberately broken code, proving they can actually catch the bug.
- **Browser verification agents.** After each release, a headless-browser agent signs in to the live app and checks the changed screens. If the check fails, the lead agent is blocked from reporting the work as done.
- **Telemetry.** Every dispatch, review, and gate decision is written to an append-only event log used for cost and throughput reporting.
- **Release discipline.** Every production release requires a recorded approval pinned to the exact commit and gets a release tag, so any earlier release can be redeployed.

---

## Production systems

### 1. Multi-tenant SaaS CRM and workflow automation (serverless, Firebase / GCP)

```mermaid
flowchart TD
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
flowchart TD
  AG[Browser dialer] --> SV[Dialer server]
  SV <-->|call control<br/>Twilio API| TP[Telephony provider]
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
flowchart TD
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
- **CI/CD gates:** independent review, full suite on the merged tree, recorded approval, tag, deploy, then browser verification after release
- **Performance budgets:** read limits written as requirements and checked by tests that stay flat as data grows

## Stack

- **AI & agents:** Claude Code, OpenAI Codex, Google Gemini, MCP, multi-agent orchestration, RAG, LLM integration
- **Voice & media:** Twilio (Voice, SIP, SMS), Vapi, Deepgram, ElevenLabs (narration for agent-produced website demo videos)
- **Languages & frameworks:** JavaScript / Node.js (Express), Python (Flask, FastAPI), SQL, HTML/CSS, Bash
- **Cloud & infrastructure:** Google Cloud Run, Firebase, Firestore, Pub/Sub, Cloud Monitoring, SQLite, Docker, Terraform, GitHub Actions
- **Integrations:** OAuth 2.0, REST APIs, webhooks, Salesforce, HubSpot, Zoho, GoHighLevel, n8n, Make, Zapier

---

Source code is proprietary. Live walkthroughs are available on request.

**Contact:** via LinkedIn or the email on my resume.
