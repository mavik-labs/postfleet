# Execution Roadmap and Milestones

## MVP Focus Rule

For current execution, prioritize only:

1. Multi-account onboarding (official OAuth connect + storage safety).
2. Multi-account publishing flow (upload -> select accounts -> publish -> status/retry).

All other capabilities are deferred unless they are required to keep these two stable.

---

## Phase 0 — Foundation (Weeks 1-3)

### Deliverables

- Tenant/account data model finalized.
- OAuth connector setup for first platform.
- Token vault integration for platform OAuth secrets.
- Workflow engine skeleton with approval gate support.
- Policy v0 checks (auth/scope/connector state) wired into pre-publish path.
- Audit event schema and logging pipeline.

### Exit Criteria

- One account can connect, create draft, and pass through approval state machine.

---

## Phase 0.5 — Platform Onboarding and Review Track (Parallel)

### Deliverables

- Developer app setup for first launch platform.
- App review/audit submission prepared and submitted.
- Dedicated test/sandbox accounts provisioned.
- Restricted-mode publish behavior documented (if review not yet approved).

### Exit Criteria

- First platform can be tested in approved or explicitly restricted integration mode.

---

## Phase 1 — Single-Platform Production Path (Weeks 4-7)

### Deliverables

- End-to-end flow on one platform (recommended: Instagram or X):
  - ingest,
  - plan (manual/structured plan contract),
  - approve,
  - publish,
  - status tracking.
- Gate 1/2/3 approval states enforced server-side.
- Retry and idempotency implemented.
- Basic health dashboard for auth/quota issues.
- Synthetic staging publish checks wired into release gate.

### Exit Criteria

- Deterministic publish with no duplicate post under retry tests.

---

## Phase 2 — Multi-Platform Expansion (Weeks 8-12)

### Deliverables

- Add TikTok and second/third connectors.
- Media variant pipeline for per-platform formats.
- Role-based permissions and approval routing.
- Calendar and queue UX hardened.
- Canary release path for connectors and queues.

### Exit Criteria

- One source asset can produce and schedule variants to multiple connected accounts safely.

---

## Phase 3 — Compliance and Reliability Hardening (Weeks 13-18)

### Deliverables

- Policy engine v1 rules for content and publish constraints.
- Security hardening:
  - key rotation paths,
  - incident runbooks,
  - least-privilege review.
- Synthetic checks and canary publish automation.
- Data retention/deletion workflows.
- Billing/usage metering and overage controls.

### Exit Criteria

- Platform outages or auth failures degrade safely without cross-tenant impact.

---

## Phase 4 — Agentic Optimization Layer (Weeks 19-24)

### Deliverables

- Planning and quality-verifier agents in production.
- A/B hook and metadata experimentation loops.
- Attribution dashboard linking posts to install/revenue signals.

### Exit Criteria

- Teams can run measurable optimization cycles without bypassing approval and policy controls.

---

## Engineering Workstreams (Parallel)

1. **Connector Team**
   - Platform adapters, auth refresh, quota logic.
2. **Workflow Team**
   - State machine, retries, approvals, idempotency.
3. **Product Team**
   - Compose, calendar, approvals UX.
4. **Security/Platform Team**
   - Secrets, policy engine, audit and SRE.
5. **Data Team**
   - Attribution pipeline and analytics reliability.

---

## Product Surface Note

- Web platform is in-scope for Phases 0-4.
- macOS companion is a separate product surface and starts after web core stability unless explicitly prioritized.

---

## Quality Gates by Milestone

| Gate | Requirement |
|---|---|
| Pre-merge | Unit + integration + policy tests pass |
| Pre-release | Contract tests + staging synthetic publish pass |
| Post-release | Canary window healthy + no SLO burn |
| Ongoing | Weekly connector health review and monthly chaos test |

---

## Go/No-Go Checklist for Commercial Launch

- Official API-only architecture in production.
- Platform app reviews/audits completed for required scopes.
- Incident response and legal escalation runbooks tested.
- Billing/usage visibility and overage controls active.
- Audit logs exportable by workspace owner.
- Platform Health and Account Health services are active and gating publish.

