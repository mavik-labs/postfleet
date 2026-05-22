# Platform API Capability and Constraint Matrix (2026)

This file captures practical automation capability for launch planning.

---

## Core Capability Matrix

| Capability | TikTok | Instagram (Meta Graph) | X API v2 |
|---|---|---|---|
| OAuth account connect | Yes | Yes | Yes |
| Video publish | Yes (Content Posting API) | Yes (container + publish flow) | Yes (media upload + create post) |
| Draft/inbox mode | Yes (`video.upload` path) | No true draft API | No true draft API |
| Native API scheduling | No (build your own scheduler) | No (build your own scheduler) | No (build your own scheduler) |
| Post-level analytics | Basic list/metrics | Strong account/media insights | Post analytics endpoints |
| DM/engagement automation | Scope-limited / not default | Scope-limited / not default | Scope-limited / strict policy |
| Content compliance sync for stored data | Required if data retained | Required if data retained | Required if data retained |
| Direct web automation alternative | Disallowed | Disallowed | Disallowed |

---

## Verified High-Impact Constraints

### TikTok

- Posting flow requires strict UX implementation and creator info checks.
- App audit state affects publish behavior.
- Treat posting throughput as multi-dimensional:
  - per-token request limits,
  - creator/day publishing boundaries,
  - client-level active user boundaries.

### Instagram

- Publishing via Professional accounts only.
- Container creation and publish quotas are distinct controls.
- Container expiry requires near-time scheduling (do not create too far ahead).
- Rate behavior should be enforced via response headers plus quota endpoint checks.

### X

- Pricing model and rate-limit docs can drift; read current console and runtime headers.
- `create post`, media upload steps, and analytics are separate bill/rate dimensions.
- Separate throughput limits from spend controls.

---

## Conservative Engineering Defaults

1. Query platform state before publish:
   - platform health,
   - account health,
   - token validity,
   - quota headroom.
2. Use idempotency keys for every publish attempt.
3. Store per-platform adapter configs in database/config service so limits can be updated without code deploy.
4. Keep per-platform circuit breakers to prevent global queue failure.
5. Keep engagement automation disabled by default until platform-specific review is completed.
6. Enforce synthetic-content disclosure checks before publish where required.

---

## Runtime Validation Strategy

```mermaid
flowchart LR
  A[Scheduler picks pending post] --> K[Kill-switch check]
  K --> B[Platform + account preflight check]
  B --> L[Synthetic disclosure check]
  L --> C{Pass?}
  C -->|No| D[Reschedule / needs re-auth / compliance review]
  C -->|Yes| E[Publish with idempotency key]
  E --> F[Collect response headers + status]
  F --> G[Update quota/cache + audit log]
  F --> H{Error class}
  H -->|429/5xx| I[Retry with backoff]
  H -->|4xx policy/auth| J[Pause connector + notify]
```

---

## Drift-Prone Claims to Never Hardcode

1. Single static per-day post limits.
2. Single static rate-limit tables from docs only.
3. “No-cost” assumptions on X operations.
4. One auth path that covers all Instagram features.
5. Assuming app review/audit status has no runtime effect.

---

## Product Requirement

Add a `Platform Health` service that continuously records:

- platform-level policy/rate snapshots,
- observed limits from response headers,
- quota endpoint values,
- recent error code distributions,
- token freshness,
- policy version snapshots.

This service is authoritative for scheduler decisions.

Add an `Account Health` service view that records:

- per-connected-account auth state,
- connector cooldown/throttle status,
- pending queue pressure,
- last successful publish window.

`Platform Health` and `Account Health` are separate layers and must both pass preflight.

