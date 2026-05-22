# SwiftUI macOS Companion Spec

## Purpose

Accelerate power-user workflows that are slower in browser-only operation.

Primary desktop jobs:

- rapid media drop ingestion,
- local draft queue,
- quick approval actions from notifications,
- account health at a glance.

---

## Core Features

1. **Dropzone**
   - Drag files from Finder.
   - Auto-validate format/size.
2. **Local Draft Queue**
   - Offline-safe draft staging.
   - Sync retries when online.
3. **Approval Inbox**
   - Keyboard-first approve/reject.
4. **Menu Bar Health**
   - Connection failures,
   - token expiry warnings,
   - failed publishes.

---

## App Architecture

```mermaid
flowchart TB
  UI[SwiftUI Views] --> VM[ViewModels]
  VM --> SYNC[Sync Engine Actor]
  VM --> UP[Upload Queue Actor]
  SYNC --> API[Backend API]
  UP --> API
  VM --> SD[(SwiftData)]
  VM --> KC[(Keychain)]
```

---

## Security Rules

- Store app session/refresh tokens in Keychain only.
- Keep short-lived app access tokens in memory where possible.
- Do not store third-party platform OAuth tokens on desktop; platform tokens remain server-vault managed.
- Never store plaintext credentials in local files.
- Require server-driven re-auth on persistent connector refresh failures.

---

## Desktop vs Web Split

| Capability | Web | Desktop |
|---|---:|---:|
| Team collaboration | Primary | Secondary |
| Calendar planning | Primary | View-only/supportive |
| Media ingest speed | Secondary | Primary |
| Notification-driven approvals | Secondary | Primary |
| Billing/security settings | Primary | No |

