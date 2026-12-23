# AI-Assisted Software Delivery Platform: Architecture & Operations

**Johnson Sheffield**, AI Engineer

I design and operate a multi-agent software engineering platform that builds, tests, reviews, and releases production systems. I own the architecture, specifications, quality gates, and release rules; AI agents implement the work inside a pipeline I designed to route every change through independent review and verified test evidence, and every release through an authorization pinned to the exact commit.

**At a glance** (December 2026)

- 25+ successful production deploys per week on the primary platform over the most recent three weeks, each tagged so the previous release can be redeployed
- 8,900+ automated tests that must be green before a change joins main
- Daily database reads cut ~97%, from an average of 3.5 million a day to about 107,000, through performance budgets
- 3,000+ recorded review approvals and 19,500+ logged orchestration events
- 1,700+ commits to main in the last 30 days across four production codebases

## Proof

Real output from the platform, with identifying details hidden.

![Daily database reads](images/reads-chart.svg)

*Daily database reads on the production CRM, 10-22 to 12-22 (UTC), against a 192k/day goal set on 11-13. Average before the goal (10-22 to 11-12): 3.5M a day. Average for the latest week (12-16 to 12-22): 107k a day.*

![Test suite summary](images/test-suite.svg)

*Raw test-runner summary from the full suite on a merged tree: 8,981 tests, 8,979 pass, 0 fail.*

![Release tags](images/release-tags.svg)

*Production release tags, newest first (feature suffixes hidden). Rollback means redeploying the previous tag.*

![Routing table](images/routing-table.svg)

*The current routing profile for coder and reviewer agents, which maps each risk tier to a model, an effort level, and a fallback model. Lead agents run on Claude Opus 5.6 or GPT-6.3 Astra. Other modes route the same tiers to Anthropic or OpenAI models.*

![Review receipt](images/review-receipt.svg)

*One review receipt, tied to the exact commit that was reviewed (commit truncated, paths and names hidden).*

---

## The multi-agent development platform

**Build & Review**

```mermaid
flowchart TD
  H[Human owner] -->|goals,<br/>priorities| L[Lead agent<br/>per product]
  L -->|big or parallel<br/>work: order| D[Dispatcher]
  L -->|smaller work:<br/>codes it in its<br/>own worktree| V
  R[(Routing<br/>config: risk<br/>tier to model)] --> D
  D -->|isolated<br/>git worktree| C[Single-use<br/>coder agent]
  C -->|branch +<br/>raw test<br/>output| V[Independent<br/>reviewer<br/>agent]
  V --> VD{Approved?}
  VD -->|no:<br/>findings| L
  VD -->|yes: receipt<br/>keyed to<br/>exact commit| OUT([To Release<br/>& Verify])
  D & V --> E[(Telemetry<br/>event log)]
```

**Release & Verify**

```mermaid
flowchart TD
  IN([Approved<br/>change]) --> G{Full suite<br/>on merged<br/>tree}
  G -->|fail| L[Lead agent]
  G -->|pass| FM[Fleet-manager<br/>agent]
  H[Human owner] -->|sets release<br/>rules| FM
  FM --> A[Recorded<br/>authorization,<br/>pinned to<br/>exact commit]
  A --> T[Release tag] --> P[Deploy]
  P --> B{Browser<br/>verification<br/>agent}
  B -->|fail: lead<br/>cannot<br/>report done| L
  B -->|pass| DONE([Release<br/>complete])
  G --> E[(Telemetry<br/>event log)]
```

- **Role separation.** A lead agent per product plans the work and writes the smaller changes itself. Big or parallel work goes to fresh, single-use coder agents through scoped work orders. An independent reviewer agent, never the author, approves or rejects every finished branch. A fleet-manager agent owns releases: under rules the human owner sets, it authorizes the exact commit that passed the gates, and it maintains the process rules.
- **Lean by design.** The process is measured and trimmed. In December, separate reviews of work orders were dropped in favor of one independent review per finished branch. Low-risk changes can join main after a clean review and a green full suite, without a separate authorization; going live still requires one.
- **Risk-based model routing.** Every task gets a risk tier (none, normal, critical) that maps to a model and effort level from one config file. Routine work goes to a fast model; hard coding tasks and critical reviews go to a stronger one, and each has the other as its fallback.
- **Multi-provider failover.** A mode switch moves the entire agent team between Anthropic, OpenAI, and Google when quotas or outages hit.
- **Worktree isolation.** Every job runs in its own Git worktree under a fixed root. The dispatcher refuses any job pointed elsewhere, so parallel agents never share a working tree.
- **Commit-bound review receipts.** Each approval is recorded as a receipt tied to the exact commit that was reviewed. New code on the branch means a new commit, which needs its own review.
- **Evidence over claims.** Reviewers accept only raw test-runner output (tests, pass, fail, exit code), never an agent's statement that tests passed. The full suite runs on the merged tree before anything reaches main.
- **Manual mutation testing.** New tests must fail against deliberately broken code, proving they can actually catch the bug.
- **Browser verification agents.** After each release, a headless-browser agent signs in to the live app and checks the changed screens. If the check fails, the lead agent is blocked from reporting the work as done.
- **Telemetry.** Every dispatch, review, and gate decision is written to an append-only event log used for cost and throughput reporting.
- **Release discipline.** Every production release requires a recorded authorization pinned to the exact commit and gets a release tag, so any earlier release can be redeployed.

---

## Production systems

### 1. Multi-tenant SaaS CRM and workflow automation (serverless, Firebase / GCP)

```mermaid
flowchart TD
  U[Browser app] --> API[API functions]
  API --> DB[(Document DB<br/>per-tenant<br/>security rules)]
  DB -->|change<br/>events| O[(Outbox)]
  O --> W[Drain worker<br/>lease +<br/>takeover]
  W --> S[(Per-tenant<br/>search index)]
  REC[Scheduled<br/>reconciler] -->|compare| DB
  REC -->|repair| S
  API & W --> M[Read meter] --> MON[Cloud<br/>Monitoring<br/>alerts]
```

Per-tenant data isolation enforced by security rules; a change-data-capture search pipeline with an outbox, lease-based drain workers, and a scheduled reconciler; durable LLM background jobs with automatic recovery; Cloud Monitoring alert policies defined as code; and a per-function database read meter with read budgets.

### 2. Real-time voice platform

```mermaid
flowchart TD
  AG[Browser dialer] --> SV[Dialer server]
  SV <-->|call control<br/>Twilio API| TP[Telephony<br/>provider]
  TP -->|status<br/>webhooks| SV
  SV -->|calls,<br/>callbacks| CRM[(CRM: source<br/>of record)]
  CRM -->|due<br/>callbacks| SV
```

Browser-based calling through Twilio with callback reconciliation against the CRM as the single source of record, using optimistic concurrency control (version checks) to handle out-of-order webhooks.

### 3. Event-driven LLM messaging microservices (Cloud Run, Pub/Sub)

```mermaid
flowchart TD
  EXT[Messaging<br/>provider] -->|webhook| IN[Ingest service]
  IN --> Q[[Pub/Sub]] --> RT[Inbound router]
  RT --> OR[Orchestrator]
  OR <-->|state +<br/>retrieval<br/>context| DB[(Conversation<br/>store)]
  OR <-->|prompt /<br/>reply| LLM[Reply<br/>generator:<br/>LLM + rule<br/>checks]
  OR --> SND[Rate-limited<br/>sender] --> EXT
```

Separately deployed services for webhook ingest, inbound routing, orchestration, LLM reply generation with retrieval context, rate-limited sending, and authentication. Rule-based quality checks score tone, intent, and next action.

### 4. Tenant migration pipeline

```mermaid
flowchart TD
  SRC[(Source env)] --> X[Copy tenant<br/>files, refuse<br/>unsafe paths] --> MAN[(SHA-256<br/>manifest)]
  MAN --> VER{Verify-only<br/>pass: file<br/>set + hashes<br/>match}
  VER -->|mismatch| STOP[Stop, no<br/>cutover]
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
- **CI/CD gates:** independent review, full suite on the merged tree, recorded authorization, tag, deploy, then browser verification after release
- **Performance budgets:** read limits written as requirements and checked by tests that stay flat as data grows

## Stack

- **AI & agents:** Claude Code, OpenAI Codex, Google Gemini, MCP, multi-agent orchestration, RAG, LLM integration
- **Voice & media:** Twilio (Voice, SIP, SMS), Vapi, Deepgram, ElevenLabs (narration for agent-produced website demo videos)
- **Languages & frameworks:** JavaScript / Node.js (Express), Python (Flask, FastAPI), SQL, HTML/CSS, Bash
- **Cloud & infrastructure:** Google Cloud Run, Firebase, Firestore, Pub/Sub, Cloud Monitoring, Meilisearch, SQLite, Docker, Terraform, GitHub Actions
- **Integrations:** OAuth 2.0, REST APIs, webhooks, Salesforce, HubSpot, Zoho, GoHighLevel, n8n, Make, Zapier

---

Source code is proprietary. Live walkthroughs are available on request.

**Contact:** via LinkedIn or the email on my resume.
