# Product UX Architecture (Web + macOS Companion)

## Web App IA (SvelteKit)

```mermaid
flowchart TB
  HOME[Home]
  CREATE[Create]
  CAL[Calendar]
  APPROVE[Approvals]
  PUBLISH[Publishing]
  CONTENT[Content Library]
  ANALYTICS[Analytics]
  SETTINGS[Settings]

  SETTINGS --> ORG[Organization]
  SETTINGS --> TEAM[Team + Roles]
  SETTINGS --> ACCOUNTS[Connected Accounts]
  SETTINGS --> WORKFLOWS[Approval Workflows]
  SETTINGS --> AUDIT[Audit Logs]
  SETTINGS --> BILLING[Billing + Usage]
```

---

## Primary Screens

### 1) Home (Command Center)

- Connection health.
- Pending approvals.
- Failed publishes.
- Usage alerts.
- Onboarding checklist.

### 2) Create / Compose

- Multi-platform post composer.
- Per-platform copy/media override.
- Live platform previews.
- Save draft / submit / schedule actions.

### 3) Calendar + Queue

- Month/week/list views.
- Drag-drop rescheduling.
- Conflict detection.
- Bulk operations.

### 4) Approvals

- Stage-based approval pipeline.
- Review comments and change requests.
- External reviewer links (optional, scoped).

### 5) Publishing Status

- Scheduled / in-progress / published / failed.
- Retry workflow for retryable failures.
- Account-level issue triage.

### 6) Analytics

- Cross-platform performance overview.
- Post-level drilldown.
- Attribution confidence views.
- Exportable reports.

---

## Role-Based Experience

| Capability | Owner | Operator | Approver |
|---|---:|---:|---:|
| Manage billing/settings/security | Yes | No | No |
| Connect/disconnect accounts | Yes | Limited | No |
| Draft/edit content | Yes | Yes | View/comment |
| Submit for approval | Yes | Yes | No |
| Approve/reject | Yes | If assigned | Yes |
| Publish now/schedule | Yes | If approved | No |
| Access audit logs | Yes | No | No |

---

## macOS Companion (SwiftUI) — Purpose

Use native app for speed-critical operations:

- Drag-drop media ingestion.
- Local draft queue.
- Quick approvals from notifications.
- Account health menu bar.

Web remains source of truth for:

- collaborative planning,
- settings and billing,
- deep analytics.

---

## UX Safeguards

1. Always show target account chips before publish.
2. Never auto-publish from ingestion without explicit workflow setting.
3. Force re-approval if post is edited after approval.
4. Show actionable failure errors (not raw API codes).
5. Enforce explicit timezone visibility in scheduling UI.

