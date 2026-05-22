# Source Context and Objective

## Source

- Video URL: `https://youtu.be/eh1SDHX84vQ?si=xY775QOfL_hvRolJ`
- Provided transcript: full chaptered transcript from `00:00` to `58:13`.

## Core Objective

Design a production-grade B2B system where a user gives one video (or content brief), and the system handles:

1. Creative planning and variant generation.
2. Multi-platform formatting and metadata.
3. Approval workflows.
4. Scheduling and posting across many connected accounts.
5. Performance measurement and optimization loops.

## Explicit Constraints

- Operate with real platform accounts.
- Support high scale (many accounts per workspace, potentially hundreds).
- Maintain strong account separation, security, and auditability.
- Optimize for long-term maintainability and operational reliability.

## Implementation Direction

- Delivery surfaces:
  - Web app (`SvelteKit`) for operations and collaboration.
  - Optional native macOS companion (`SwiftUI`) for fast local ingest and approvals.
- Backend preference:
  - Memory-efficient, lower-RAM operation with `Go` primary services.
  - Selective `Rust` for hot-path components only when profiling justifies it.
- Agentic architecture:
  - AI helps planning/creative decisions.
  - Deterministic workflow engine executes side effects.
  - Humans remain in approval loop before irreversible publish actions.

## Non-Goals

To keep the business durable and enforceable, this package excludes:

- Scraping-based automation.
- Browser botting and credential injection.
- Ban-evasion/fingerprint spoofing/proxy-rotation abuse patterns.

