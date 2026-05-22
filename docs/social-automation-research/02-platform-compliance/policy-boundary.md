# Platform Policy Boundary (Compliance-First)

This is the operating boundary for product architecture and roadmap decisions.

If a feature falls in a disallowed category below, it is out of scope.

---

## Scope Rule

No new platform connector can ship unless it has:

1. a completed allowed/disallowed matrix entry,
2. a documented preflight/checklist in `platform-api-capabilities.md`,
3. enforcement triggers defined in this file.

---

## Allowed vs Disallowed (Product-Level)

| Area | Allowed | Disallowed |
|---|---|---|
| Authentication | Official OAuth flows, scoped permissions, token refresh | Password collection, session-cookie reuse, account credential sharing |
| Data access | Official API endpoints and explicitly platform-approved research APIs | Scraping/crawling consumer sites or mobile apps |
| Publishing | API-based scheduling and posting within approved scopes | Unofficial endpoints, unattended cloud browser posting, evasion-driven automation |
| Browser assistance (exception lane) | User-local, user-visible, human-confirmed fallback under strict feature flag | Hidden automation, unattended posting, credential harvesting |
| Account creation | Human-managed account creation outside product, then OAuth connection into product | Automated account farming/spinning, scripted signup bypass workflows |
| Multi-account ops | Per-account OAuth connect, role-scoped workspace controls | Bulk fake account operations, ban-evasion account spinning |
| Engagement automation | Explicitly reviewed, policy-allowed actions only (default disabled at launch) | Mass unsolicited actions (spam DM/follow/comment pods) |
| Synthetic/AI media | Allowed with required disclosure and platform-compliant labeling | Undisclosed synthetic media where disclosure is required |
| Platform adaptation | Respect rate limits, compliance deletion, app review | Circumventing technical controls, bypassing limits, anti-detection tooling |

---

## Platform-Specific Boundary

### Instagram / Meta

- Use only `graph.facebook.com` / Instagram Platform APIs.
- Automated collection from `instagram.com` or non-Graph endpoints is prohibited.
- API publishing requires Professional accounts and proper permission review.
- Build and maintain data deletion callback/data deletion instruction URL.
- Use `content_publishing_limit` preflight checks and enforce publish quotas before enqueue.

### X (Twitter)

- Use X API only.
- Do not automate x.com website actions.
- Treat separately:
  - rate limits,
  - pricing/credits,
  - compliance sync obligations for stored content.
- Treat posting + reposting caps and endpoint caps as independent controls.

### TikTok

- Use TikTok Developer services only.
- Content Posting API has audit gates and strict UX requirements.
- Unreviewed/un-audited clients are restricted (private-only behavior, user caps).
- Treat creator-info query and privacy options as mandatory pre-publish checks.

---

## Legal Boundary (US + EU Practical)

- Public web scraping case law is not a product permission model.
- Credential-gated access plus platform revocation creates highest legal risk.
- User consent alone does not override platform authorization boundaries.
- For EU-targeted operations, enforce synthetic-content disclosure in publish workflow.

---

## Product Guardrail Rules

1. **API-first execution**: all production publishing runs through official APIs.
2. **No evasion feature set**: no proxy-rotation anti-detection package, no fingerprint spoofing.
3. **Fail-closed behavior** on ambiguous auth/scope/policy state.
4. **Policy-as-code** gates before queue enqueue and before publish call.
5. **Platform Health preflight** is mandatory before scheduling and publish dispatch.
6. **Publish authorization binding**: no publish without valid Gate 3 approval matching artifact hash.
7. **Immutable audit** for who approved, what was posted, where, and when.
8. **Category kill-switches** must exist for publishing, engagement, analytics sync, and AI generation.

---

## Enforcement Triggers and Actions

| Trigger | System Response |
|---|---|
| Repeated `401/403` on platform publish APIs | Freeze publishing for affected connector, start re-auth flow |
| Sustained `429` patterns | Auto-throttle and reschedule |
| Compliance deletion events | Sync/delete local copies within required time window and audit action |
| Synthetic media missing required disclosure | Block enqueue/publish, route to compliance review |
| Platform policy change notice | Feature-flag lock and legal/compliance review |
| Legal/platform cease-and-desist notice | Activate category kill-switch within incident SLA and preserve evidence |
| App review/audit rejection | Keep integration in restricted mode; block public rollout |
| TikTok creator-info mismatch or unaudited restrictions violated | Fail-closed publish and enforce restricted mode |
| Platform Health stale/invalid for connector | Block scheduling and publish dispatch until recovered |

