# PostFleet

Multi-account social publishing system — connect real accounts, upload once, publish everywhere.

## What It Does

1. **Connect** real social accounts (TikTok, Instagram, X) via official OAuth.
2. **Upload** one video or creative asset.
3. **Publish** to all selected accounts across platforms with per-account status tracking.
4. **Retry** only failed accounts safely (no duplicates).

## Architecture

- **Backend:** Go (fast, low memory footprint)
- **Web Dashboard:** SvelteKit
- **Database:** PostgreSQL
- **Queue:** Redis + asynq
- **Storage:** S3-compatible object storage
- **Secrets:** Cloud KMS / vault pattern

## Project Structure

```
docs/                   Research, architecture, and compliance documentation
  social-automation-research/
    00-input/           Problem framing and glossary
    01-transcript/      Source video analysis
    02-platform-compliance/  Policy boundaries and API capabilities
    03-system-architecture/  Target architecture and MVP spec
    04-product-ux/      Dashboard and companion specs
    05-security/        Threat model and controls
    06-gtm-economics/   Pricing and business model
    07-execution-plan/  Roadmap, backlog, QA strategy
    08-reference/       Research sources
```

## Design Principles

- **Compliance-first:** Official APIs + OAuth only. No scraping, no credential sharing, no evasion.
- **Minimal viable scope:** Account onboarding + posting. Ship these two well before adding anything else.
- **Per-account isolation:** Tokens, execution lanes, and health tracking are all per-account.
- **Fail-closed:** Ambiguous auth/policy state blocks publishing, never allows it.

## Status

Research and architecture phase — production code scaffolding next.

## License

Proprietary — Mavik Labs
