# Implementation Backlog (Execution-Ready)

## Current Priority Filter (Do First)

- Multi-account OAuth onboarding and secure token storage.
- Upload-once publish-many flow with per-account status and safe retry.

Defer non-essential features until these are stable in production.

---

## Epic 1 — Tenant Core and Auth

- [ ] `[P0]` Create tenant/workspace/brand/account schema.
- [ ] `[P0]` Implement OAuth connect/disconnect lifecycle.
- [ ] `[P0]` Integrate token vault for OAuth credentials.
- [ ] `[P1]` Add baseline role and permission model.
- [ ] `[P1]` Add account health status service.

## Epic 2 — Workflow and Approvals

- [ ] `[P0]` Implement workflow state machine.
- [ ] `[P1]` Add Gate 1/2/3 approval checkpoints.
- [ ] `[P1]` Bind publish authorization to artifact hash.
- [ ] `[P1]` Persist immutable approval events.
- [ ] `[P1]` Add retry and dead-letter handling.
- [ ] `[P1]` Add signed publish job payload enforcement.

## Epic 3 — Platform Connectors

- [ ] `[P0.5]` Submit first platform app review/audit package.
- [ ] `[P1]` Instagram connector v1.
- [ ] `[P1]` X connector v1.
- [ ] `[P2]` TikTok connector v1.
- [ ] `[P1]` Connector-level preflight checks and quotas.
- [ ] `[P1]` Platform Health and Account Health integration.

## Epic 4 — Media Pipeline

- [ ] `[P1]` Ingest and probe source media.
- [ ] `[P1]` Single-variant media path for first platform.
- [ ] `[P2]` Generate per-platform variants.
- [ ] `[P2]` Caption overlay pipeline.
- [ ] `[P2]` Storage lifecycle and CDN delivery.

## Epic 5 — Product UX

- [ ] `[P1]` Web dashboard shell and nav.
- [ ] `[P1]` Compose + approval screens (Gate 1/2/3 aware).
- [ ] `[P2]` Calendar and queue operations.
- [ ] `[P2]` Publishing status and retry tooling.
- [ ] `[P2]` Analytics overview.

## Epic 6 — Security and Compliance

- [ ] `[P0]` Policy engine v0 for publish gating.
- [ ] `[P1]` Cross-tenant isolation test suite and RLS checks.
- [ ] `[P2]` Audit log export endpoint.
- [ ] `[P3]` Incident response runbook implementation.
- [ ] `[P3]` Data deletion callback/compliance sync workflows.
- [ ] `[P3]` Synthetic media disclosure enforcement rules.

## Epic 7 — Measurement and Optimization

- [ ] `[P2]` Post/install/revenue data linkage.
- [ ] `[P2]` Outlier detection dashboards.
- [ ] `[P3]` Attribution confidence scoring.
- [ ] `[P4]` Experiment framework for format testing.

## Epic 8 — GTM and Commercialization

- [ ] `[P3]` Packaging and plan limits implementation.
- [ ] `[P3]` Usage metering and overage handling.
- [ ] `[P3]` Trust center and compliance docs.
- [ ] `[P1]` Design partner onboarding playbook.

