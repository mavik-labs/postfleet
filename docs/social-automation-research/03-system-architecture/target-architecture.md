# Target System Architecture

## Architecture Goal

Accept one content input and reliably execute multi-platform publishing at scale with:

- strict tenant isolation,
- approval workflows,
- deterministic execution,
- full observability and auditability.

---

## Chosen Stack (v1)

- **Frontend (web):** `SvelteKit`
- **Backend API/services:** `Go`
- **Workflow engine:** `Temporal` (or equivalent durable orchestrator)
- **Queue layer:** `BullMQ/Redis` for high-throughput execution tasks
- **DB:** `PostgreSQL` (tenant-scoped schema with RLS defense in depth)
- **Object/media storage:** `S3-compatible storage + CDN`
- **Policy engine:** `OPA` for compliance and workflow rules
- **AuthN/AuthZ:** OAuth + RBAC + FGA-style resource checks
- **Desktop companion (phase 2):** `SwiftUI` macOS app

Note: platform OAuth tokens remain server-side in token vault. Desktop clients use app session tokens and never become a second token source of truth.

---

## System Component Diagram

```mermaid
flowchart TB
  subgraph UX[User Surfaces]
    WEB[SvelteKit Web App]
    MAC[SwiftUI macOS Companion]
  end

  subgraph CORE[Core Platform]
    API[API Gateway + BFF]
    AUTH[Auth Service OAuth + Sessions]
    TENANT[Tenant & RBAC Service]
    PLAN[AI Planning Service]
    WF[Workflow Orchestrator Temporal]
    POLICY[Policy Engine OPA]
    PHEALTH[Platform Health Service]
    AHEALTH[Account Health Service]
    AUDIT[Audit Service]
  end

  subgraph EXEC[Execution Plane]
    QUEUE[Job Queue Redis/BullMQ]
    MEDIA[Media Pipeline FFmpeg Workers]
    PUB[Platform Connector Workers]
    SCHED[Scheduling Service]
  end

  subgraph DATA[Data Plane]
    PG[(PostgreSQL)]
    OBJ[(Object Storage)]
    KV[(Token Vault / Secrets)]
    OBS[(Observability + Metrics)]
  end

  subgraph EXT[External Platforms]
    TIKTOK[TikTok APIs]
    IG[Instagram Graph APIs]
    XAPI[X API]
  end

  WEB --> API
  MAC --> API
  API --> AUTH
  API --> TENANT
  API --> PLAN
  API --> WF
  API --> AHEALTH
  WF --> POLICY
  WF --> PHEALTH
  WF --> QUEUE
  WF --> AUDIT
  SCHED --> PHEALTH
  QUEUE --> MEDIA
  QUEUE --> PUB
  SCHED --> WF
  MEDIA --> OBJ
  PUB --> KV
  PUB --> TIKTOK
  PUB --> IG
  PUB --> XAPI
  PUB --> PHEALTH
  PUB --> AHEALTH
  API --> PG
  WF --> PG
  AUDIT --> PG
  API --> OBS
  WF --> OBS
  PUB --> OBS
```

---

## Core Flow: One Video to Multi-Platform Publish

```mermaid
sequenceDiagram
  participant U as User
  participant APP as Web/Desktop App
  participant WF as Workflow Engine
  participant PLAN as AI Planner
  participant POL as Policy Engine
  participant MED as Media Workers
  participant PUB as Publish Workers
  participant PLAT as Platform APIs

  U->>APP: Upload video + campaign intent
  APP->>WF: Create workflow run
  WF->>PLAN: Generate publish plan draft
  PLAN-->>WF: Plan JSON (variants, copy, schedule)
  WF->>POL: Validate plan against policy rules
  POL-->>WF: pass/fail + remediation hints
  WF-->>APP: Gate 1 (strategy) approval required
  U->>APP: Approve/edit strategy
  APP->>WF: Approval signal
  WF->>MED: Render platform variants
  MED-->>WF: Assets ready + metadata
  WF-->>APP: Gate 2 (creative package) approval required
  U->>APP: Approve package
  APP->>WF: Gate 2 approval signal
  WF-->>APP: Gate 3 (publish manifest) approval required
  U->>APP: Approve final publish manifest
  APP->>WF: Gate 3 approval signal (artifact hash bound)
  WF->>PUB: Dispatch platform publish jobs
  PUB->>PLAT: API publish calls
  PLAT-->>PUB: Status + IDs + errors
  PUB-->>WF: Results
  WF-->>APP: Published / partial / failed
```

---

## Service Responsibilities

### API Gateway + BFF

- Authenticated user entry point.
- Tenant-scoped request context creation.
- Role checks before every mutation.

### AI Planning Service

- Suggests variants, hooks, captions, schedule windows.
- Produces structured JSON output only.
- No direct side effects.

### Workflow Engine

- Owns state transitions and retries.
- Handles human approval gates as first-class pauses.
- Enforces deterministic publish path.
- Is the only component allowed to dispatch publish jobs.

### Policy Engine

- Validates brand/compliance rules pre-render and pre-publish.
- Blocks risky content and invalid actions.

### Platform/Account Health Services

- `Platform Health`: tracks platform-level quotas, rate snapshots, policy versions, error trends.
- `Account Health`: tracks per-connected-account auth freshness, cooldown state, pending pressure.
- Scheduler preflight requires both layers to pass.

### Platform Connectors

- One adapter per platform.
- Responsible for auth/token refresh, payload shaping, publish call, status polling.
- Emits normalized results to workflow engine.

---

## Data Model Spine (High Level)

- `organization`
- `workspace`
- `brand`
- `connected_account`
- `campaign`
- `post_plan`
- `post_variant`
- `publish_plan`
- `publish_manifest`
- `approval_event`
- `publish_job`
- `publish_result`
- `audit_event`

All write paths include `organization_id` and `workspace_id` in persisted state.

---

## Reliability Design

1. **Idempotency** for all publish actions.
2. **Retry taxonomy**:
   - retryable: `429`, `5xx`, network.
   - non-retryable: invalid auth, policy rejection, malformed payload.
3. **Dead-letter queues** with replay tooling.
4. **Circuit breakers** per platform connector.
5. **Canary publishing** and synthetic checks per platform.

---

## Scaling Strategy

- Horizontal scaling by:
  - tenant partition,
  - connector type,
  - queue shard.
- Separate worker pools for:
  - media-heavy jobs,
  - API publish jobs,
  - analytics sync jobs.
- Promote selected high-volume tenants to isolated execution pools when required.

For queue classes, dispatch rules, and idempotency contract details, see `scheduling-and-queue-design.md`.

