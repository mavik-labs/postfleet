# QA and Release Strategy

## Test Pyramid

1. Unit tests (majority):
   - validators,
   - schedule calculations,
   - idempotency logic.
2. Integration tests:
   - DB + queue + connector adapters.
3. Contract tests:
   - request/response compatibility for platform adapters.
4. E2E/synthetic tests:
   - scheduled publish flow on dedicated test accounts.

---

## Critical Test Cases

- Duplicate publish prevention under retries.
- Approval bypass attempts.
- Cross-tenant access attempts.
- OAuth token expiry and refresh behavior.
- Platform rate-limit handling.
- Queue poison/dead-letter handling.

---

## Release Gates

1. PR merge gate:
   - unit + integration + contract tests pass.
2. Staging gate:
   - synthetic publish checks pass on connected test accounts.
3. Production gate:
   - canary deploy with SLO monitoring.
4. Rollback gate:
   - automatic rollback on SLO burn or connector error spikes.

---

## Reliability Drills

- Monthly queue chaos test.
- Monthly auth failure simulation.
- Quarterly regional failover exercise.
- Quarterly incident response tabletop.

