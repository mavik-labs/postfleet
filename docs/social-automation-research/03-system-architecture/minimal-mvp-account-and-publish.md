# Minimal MVP: Multi-Account Onboarding + Posting

## What This MVP Does

Only two core capabilities:

1. Connect and manage many real social accounts safely.
2. Publish one uploaded video to selected accounts/platforms.

Everything else is secondary until this is stable.

---

## Core Use Cases

1. **Single upload, many destinations**
   - User uploads one video.
   - User selects platform accounts (TikTok/Instagram/X).
   - System publishes to all selected accounts with per-account status.

2. **Bulk account onboarding**
   - Team connects many real accounts through OAuth.
   - Accounts are grouped by workspace/brand.
   - Accounts can be enabled/disabled without deleting history.

3. **Safe retry**
   - Failed publishes can be retried for only failed accounts.
   - Successful accounts are not re-posted (idempotency).

4. **Operational visibility**
   - User sees connected account health, token expiry risk, and publish outcomes.

---

## Non-Negotiable Boundary: Account Creation

- **Do not automate social account creation in product backend.**
- Platform account creation and warm-up are manual/human-managed outside the product.
- The product starts at **account connection** (OAuth) and then handles scheduling/publishing.

Reason: automated account creation/botting is the highest policy and enforcement risk area across platforms.

---

## How Multi-Account Login/Storage Works

### 1) Account Connection (OAuth)

- User clicks `Connect Instagram` / `Connect TikTok` / `Connect X`.
- User finishes official OAuth consent.
- Backend receives access/refresh tokens.
- Tokens are encrypted and stored in server-side vault-backed storage.

### 2) What Is Stored

- `connected_account_id`
- `organization_id`, `workspace_id`, `brand_id`
- platform + external account handle/ID
- encrypted token references (not plaintext secrets)
- scopes, token expiry metadata, connector state

### 3) What Is NOT Stored

- Raw account passwords.
- Session cookies from unofficial login capture.
- Platform credentials in desktop/local plaintext files.

### 4) Isolation Rules

- Every publish job includes account + workspace IDs.
- Worker re-validates tenant/account before API call.
- Account A cannot read/write Account B payloads unless explicitly authorized by role policy.

---

## Posting Flow (Simple Version)

```mermaid
flowchart LR
  U[User upload video] --> A[Select connected accounts]
  A --> B[Create publish manifest]
  B --> C[Run preflight: token + quota + connector status]
  C --> D{Pass?}
  D -->|No| E[Mark account failed with reason]
  D -->|Yes| F[Dispatch per-account publish jobs]
  F --> G[Call official platform APIs]
  G --> H[Store status and external post IDs]
  H --> I[Show success/failed per account]
```

---

## Recommended Product Surface (Web vs Desktop)

### Recommended now: Web first

- Web app is enough for onboarding many accounts and publishing.
- Easier team collaboration, permissions, and audit logging.
- Lower operational complexity and faster time to ship.

### Desktop: optional later

- Add only if you need very fast local media ingest or notification-heavy reviewer workflows.
- Desktop should not become a second OAuth/token source of truth.

---

## Minimal Tech Stack (Keep It Lean)

- Backend API + workers: `Go`
- Web dashboard: `SvelteKit`
- DB: `PostgreSQL`
- Queue: `Redis` + `asynq` (Go-native) or `Temporal` if standardized
- Object storage: `S3-compatible`
- Secrets: cloud KMS + vault pattern

---

## MVP Delivery Checklist

- [ ] OAuth connect/disconnect for 1st platform.
- [ ] Connected account list + health states.
- [ ] Upload and publish to selected accounts.
- [ ] Per-account status tracking and safe retry.
- [ ] Encrypted token storage and no plaintext credential handling.
- [ ] Immutable audit events for connect + publish actions.

