# Browser and Automation Strategy

## Decision

Primary production path is **API-first**.

Browser automation is not used for core publishing because it is fragile and policy-risky for third-party social platforms.

---

## Recommended Browser Roles

### 1) Internal UI Automation and QA

- Use `Playwright` for testing your own product UI.
- Use browser automation for regression tests, not for third-party account actions.

### 2) Optional User-Local Assistance (Strictly Limited)

If a platform gap requires a temporary bridge:

- Run user-visible, local, human-confirmed assistance only.
- No unattended cloud browser botting.
- No credential harvesting.

This remains a fallback, not the core architecture.

---

## Why Not Bot-Driven Production Posting

1. Higher maintenance from frequent UI changes.
2. Poor reliability under auth/challenge flows.
3. High policy and legal enforcement risk.
4. Weak auditability compared with API-based operations.

---

## Product Rule

- Core feature roadmap must be implementable through official APIs and approved scopes.
- Any browser fallback must be feature-flagged, documented, and removable without breaking core service.

