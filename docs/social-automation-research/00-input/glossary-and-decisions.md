# Glossary and Locked Definitions

## Terminology

### Tenant Hierarchy

- `organization`: top-level customer account.
- `workspace`: operational unit inside an organization (team/client environment).
- `brand`: brand/entity managed inside a workspace.
- `connected_account`: one OAuth-connected social account profile.

In this pack, `tenant` means `organization` unless explicitly stated otherwise.

### Health Services

- `Platform Health`: platform-level policy/rate/quota telemetry.
- `Account Health`: per-connected-account auth and runtime state.

Both are required for preflight publish checks.

### Approval Gates

- `Gate 1`: strategy approval.
- `Gate 2`: creative package approval.
- `Gate 3`: final publish manifest approval.

No publish call executes without a valid Gate 3 approval bound to artifact hash.

### Publish Artifacts

- `publish_plan`: structured plan draft for variants/copy/schedule.
- `publish_manifest`: final approved execution manifest.
- `idempotency_key`: unique execution key preventing duplicates.

### Pricing Units

- `profile` (pricing context) = `connected_account`.
- `workspace plan` = subscription package boundary.

---

## Locked Decisions

1. API-first production publishing.
2. Human-gated publish authorization (3 gates).
3. Deterministic orchestration with AI assistance.
4. Compliance controls treated as core product, not add-ons.
5. Web-first delivery; desktop companion follows core web stability.

