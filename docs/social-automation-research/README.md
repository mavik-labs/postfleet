# Social Automation System Research Pack

This folder contains a complete research and architecture package for building a multi-platform social publishing business system from one content input to many platform outputs.

The design is intentionally compliance-first:

- Use official platform APIs and OAuth flows.
- Keep full auditability across planning, approval, publishing, and analytics.
- Do not use scraping, credential sharing, or ban-evasion mechanics.

## Folder Index

- `00-input/`
  - Problem framing, assumptions, and source context.
  - Glossary and locked definitions.
- `01-transcript/`
  - Exhaustive extraction of the provided video transcript and all discussed points.
- `02-platform-compliance/`
  - Allowed/disallowed policy boundaries and platform capability constraints.
- `03-system-architecture/`
  - Target architecture, agentic workflow, data flow, scheduling, and queue design.
- `04-product-ux/`
  - Dashboard and desktop information architecture and role-based workflows.
- `05-security/`
  - Threat model, risk controls, and incident response strategy.
- `06-gtm-economics/`
  - Packaging, pricing model, cost drivers, and margin strategy.
- `07-execution-plan/`
  - Phase-based implementation roadmap, backlog, and QA/release strategy.
- `08-reference/`
  - Source list and verification notes from parallel research passes.

## High-Level Decisions Locked In

1. Build around `official APIs + OAuth + human approval gates`.
2. Launch with `SaaS web dashboard` first and add `SwiftUI macOS companion` as an accelerator for power users.
3. Use an `agentic planner/executor/verifier` loop, but keep deterministic orchestration and strict guardrails.
4. Use `hybrid pricing` (workspace platform fee + usage credits) to protect margins.
5. Prioritize `compliance primitives` (audit trails, token vaulting, policy engine) as core product features, not add-ons.

## Suggested Reading Paths

### Engineering Lead

1. `00-input/video-context.md`
2. `00-input/glossary-and-decisions.md`
3. `03-system-architecture/target-architecture.md`
4. `03-system-architecture/api-and-query-flows.md`
5. `07-execution-plan/roadmap-and-milestones.md`
6. `07-execution-plan/implementation-backlog.md`

### Compliance / Legal

1. `02-platform-compliance/policy-boundary.md`
2. `02-platform-compliance/platform-api-capabilities.md`
3. `02-platform-compliance/legal-risk-notes.md`
4. `05-security/security-threat-model.md`
5. `08-reference/research-sources.md`

### Product / Design

1. `01-transcript/chapter-by-chapter-extraction.md`
2. `04-product-ux/dashboard-information-architecture.md`
3. `04-product-ux/desktop-companion-spec.md`
4. `03-system-architecture/agentic-workflow.md`

## Key Entry Files

- MVP first-read: `03-system-architecture/minimal-mvp-account-and-publish.md`
- Architecture start: `03-system-architecture/target-architecture.md`
- Queue/scheduler details: `03-system-architecture/scheduling-and-queue-design.md`
- Compliance boundary: `02-platform-compliance/policy-boundary.md`
- Roadmap: `07-execution-plan/roadmap-and-milestones.md`
- Backlog: `07-execution-plan/implementation-backlog.md`


