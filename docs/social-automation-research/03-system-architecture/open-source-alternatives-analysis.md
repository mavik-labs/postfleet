# Open-Source Alternatives and Build Strategy

## Shortlist

| Subsystem | Option | License | Recommendation |
|---|---|---|---|
| Workflow orchestration | Temporal | MIT | Adopt for durable multi-step publish workflows |
| Job queue | BullMQ | MIT | Adopt for high-throughput execution tasks |
| Identity | Ory (Kratos/Hydra) | Apache-2.0 | Adopt when self-host identity is required |
| Fine-grained auth | OpenFGA | Apache-2.0 | Adopt for resource-level authorization |
| Policy engine | OPA | Apache-2.0 | Adopt for publish/compliance policies |
| Media transform | FFmpeg | LGPL/GPL variants | Adopt with controlled build profile |
| Image optimization | imgproxy | Apache-2.0 | Adopt for preview and asset transforms |
| All-in-one social platform reference | Postiz | AGPL-3.0 | Learn architecture patterns; avoid direct core reuse unless legal strategy is clear |

---

## Build vs Reuse Decision

### Build In-House

- Platform connectors and publish workflow.
- Tenant model and approval system.
- Audit and compliance subsystem.
- Attribution and optimization logic.

### Reuse from OSS

- Workflow runtime.
- Queue primitives.
- Policy and auth frameworks.
- Observability stack components.

---

## Avoid/Defer

1. Full AGPL core adoption in multi-tenant proprietary SaaS without legal review.
2. New custom orchestrator when stable alternatives already exist.
3. Over-abstracting all platforms under one generic model too early.

---

## 90-Day Engineering Starter Stack

1. `Go API`
2. `PostgreSQL`
3. `Redis + BullMQ`
4. `Temporal`
5. `OPA`
6. `OpenTelemetry + Grafana`
7. `SvelteKit frontend`

This gives fast delivery while preserving clear migration paths.

