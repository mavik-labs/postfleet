# Scheduling and Queue Design

## Goal

Guarantee predictable scheduling and safe publish execution at scale.

---

## Ownership Split

| Concern | Owner |
|---|---|
| Workflow state, approvals, compensation | Workflow Engine (Temporal) |
| Short-lived execution jobs | Queue Workers (BullMQ/Redis) |
| Publish due-time selection | Scheduling Service |
| Connector health gating | Platform Health + Account Health |

---

## Queue Classes

1. `media.render`
2. `platform.preflight`
3. `platform.publish`
4. `platform.status_poll`
5. `analytics.sync`
6. `compliance.sync`

---

## Dispatch Flow

```mermaid
flowchart LR
  A[Scheduled item due] --> B[Platform Health preflight]
  B --> C{Pass?}
  C -->|No| D[Reschedule + notify]
  C -->|Yes| E[Workflow dispatch]
  E --> F[Queue publish job]
  F --> G[Worker call platform API]
  G --> H[Store result + poll if needed]
```

---

## Retry and Dead-Letter Rules

- Retryable errors:
  - transient network,
  - `429`,
  - connector `5xx`.
- Non-retryable errors:
  - auth invalid/revoked,
  - policy violation,
  - malformed payload.
- Dead-letter queue contains:
  - tenant/workspace/account IDs,
  - connector type,
  - artifact hash,
  - error class and retry history.

---

## Account-Level Fairness

- Apply per-account concurrency cap.
- Apply per-account minimum spacing between publishes.
- Prevent one noisy account/workspace from starving others.

---

## Idempotency Contract

- Idempotency key generated from:
  - manifest ID,
  - connector,
  - account,
  - scheduled slot.
- Worker checks key before API call.
- Duplicate attempt with same key returns existing result reference.

