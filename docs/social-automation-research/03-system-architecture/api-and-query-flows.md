# API and Query Flows

## User and Workspace Management Flow

```mermaid
sequenceDiagram
  participant Admin as Workspace Owner
  participant Web as Web App
  participant API as API Gateway
  participant Auth as Auth Service
  participant RBAC as Tenant/RBAC Service
  participant DB as PostgreSQL

  Admin->>Web: Invite user to workspace
  Web->>API: POST /workspaces/{id}/invites
  API->>Auth: Validate session
  API->>RBAC: Check owner/admin permission
  RBAC-->>API: allowed
  API->>DB: Insert invite + role assignment
  DB-->>API: invite created
  API-->>Web: Invite URL + status
```

## OAuth Account Connection Flow

```mermaid
sequenceDiagram
  participant User as Operator
  participant Web as Web App
  participant API as Backend
  participant Plat as Platform OAuth
  participant Vault as Token Vault
  participant DB as PostgreSQL

  User->>Web: Connect account
  Web->>API: GET /connect/{platform}/start
  API-->>Web: OAuth redirect URL
  Web->>Plat: OAuth consent
  Plat->>API: Callback with auth code
  API->>Plat: Exchange code for tokens
  API->>Vault: Store refresh/access token
  API->>DB: Save connected_account metadata
  API-->>Web: Connection success + health state
```

## Publish Query Flow

```mermaid
sequenceDiagram
  participant UI as User
  participant API as Backend
  participant WF as Workflow Engine
  participant HEALTH as Platform/Account Health
  participant POL as Policy Engine
  participant Q as Queue
  participant W as Publish Worker
  participant P as Platform API
  participant DB as PostgreSQL

  UI->>API: Submit Gate 3 publish approval
  API->>WF: Signal Gate 3 approval (manifest hash)
  WF->>HEALTH: Preflight connector/account status
  WF->>POL: Validate policy preconditions
  POL-->>WF: pass
  WF->>Q: Enqueue platform jobs
  W->>DB: Check idempotency key
  W->>P: Publish call
  P-->>W: status/id/error
  W->>DB: Save publish result + external ID
  WF->>DB: Final workflow status + audit binding
  WF-->>API: Publish terminal state
  API-->>UI: Published / partial / failed
```

---

## Query Access Rules

1. Every API request resolves tenant context from authenticated session.
2. Every data query includes tenant scope.
3. Read models for dashboard analytics are derived from event/audit tables and publish results.
4. Sensitive tables (tokens, audit internals) are never directly queryable from client-facing APIs.

---

## Key API Surface (Initial)

- `POST /campaigns`
- `POST /assets`
- `POST /plans/generate` (creates workflow run + draft publish plan)
- `POST /plans/{id}/approve-strategy` (Gate 1)
- `POST /plans/{id}/approve-package` (Gate 2)
- `POST /manifests/{id}/approve-publish` (Gate 3)
- `GET /publishes/{id}`
- `GET /accounts/health`
- `GET /platforms/health`
- `GET /analytics/overview`
- `GET /audit/events`

