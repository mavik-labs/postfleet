# Legal Risk Notes (US/EU Practical)

## Core Legal Position for Product

Use platform-authorized API paths only.

Even if users consent, platform revocation and ToS boundaries can still create legal exposure for credential-gated automation.

---

## US Case-Law Relevance (Operational)

### hiQ v LinkedIn

- Often cited for public scraping context.
- Limited to public/unauthenticated data context.
- Does not justify logged-in account automation.

### Facebook v Power Ventures

- Strong warning signal for credential-gated access after platform revocation.
- User consent did not override platform authorization boundary.

### 2026 AI-agent access disputes

- Emerging pattern reinforces:
  - platform authorization matters,
  - agentic action in gated environments carries high risk if not expressly authorized.

---

## EU Practical Overlay

- AI transparency obligations become enforcement-relevant for synthetic content publishing.
- Platform policy compliance and regulatory compliance both apply.
- Keep disclosure and provenance strategy in publishing workflow, not as manual afterthought.
- For EU-targeted operations, disclosure must be part of pre-publish checks, not post-publish cleanup.

---

## Contract and Ops Safeguards

1. Clear acceptable-use restrictions in customer contracts.
2. Immediate kill-switch capability for disallowed feature categories (operational SLA should be minutes, not days).
3. Platform notice/C&D escalation runbook.
4. Audit-ready records for auth scopes, approvals, and publish actions.

### Minimum Acceptable Use Clauses

- No scraping or reverse-engineered endpoint usage.
- No credential sharing or account hijack workflows.
- No anti-detection/bypass behavior.
- No mass unsolicited outreach automation.
- No undisclosed synthetic media where disclosure is required.

### Kill-Switch Operational Requirement

- Maintain category switches for:
  - publishing,
  - engagement automation,
  - analytics sync,
  - AI generation.
- Kill-switch events must create immutable audit records.
- Legal/platform notice events should trigger mandatory switch review.

