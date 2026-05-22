# Security Threat Model and Control Baseline

## Critical Assets

- OAuth refresh/access tokens.
- Connected account mappings.
- Draft and scheduled content.
- Publish job queue state.
- Approval decisions and audit logs.

---

## Trust Boundaries

```mermaid
flowchart TB
  U[Users] --> EDGE[API Edge]
  EDGE --> APP[Application Services]
  APP --> AI[AI Planning + Verifier Layer]
  APP --> WF[Workflow + Queue]
  WF --> MEDIA[Media Processing Workers]
  WF --> PUB[Publish Workers]
  PUB --> PLAT[Platform APIs]
  APP --> DB[(Tenant DB)]
  APP --> VAULT[(Secrets Vault)]
  APP --> OBJ[(Object Storage)]
  APP --> DESK[Desktop Companion Sessions]
  APP --> AUD[(Audit Store)]
```

---

## Top Threats and Mitigations

| Threat | Impact | Mitigation |
|---|---|---|
| Token theft | Unauthorized posting across accounts | Vault encryption + least-privilege IAM + no token logging + rapid revoke |
| Cross-tenant data leakage | Confidentiality breach | Tenant-scoped keys, RLS, mandatory `organization_id` filters, isolation tests |
| Queue injection/tampering | Wrong-account posting | Signed job payloads + consume-time account/tenant re-validation |
| Approval bypass | Unapproved content published | Server-enforced state machine + immutable approval checks |
| AI planning manipulation | Policy-violating publish plans | Structured output schema + policy verification before and after planning |
| Malicious media payload | Worker compromise or cost DoS | Upload validation + sandboxed processing + per-tenant quotas |
| Insider misuse | Data export abuse | JIT admin access + dual approval + full admin action audit |
| Platform abuse/flood | Ban/rate-limit lockouts | Per-tenant quotas + connector circuit breakers + anti-spam policy checks |
| Replay/duplicate publishing | Duplicate public posts | Idempotency keys + publish dedupe table |

---

## Security Controls (Minimum Launch)

1. MFA for all privileged users.
2. OAuth-only account connections (no password ingestion).
3. Secret scanning in CI.
4. Immutable audit for all sensitive actions.
5. Role-based access with least privilege.
6. Platform-specific rate-limit handling and cooldown.
7. Incident runbooks with revoke-and-freeze workflow.
8. Structured policy checks for AI-generated manifests.
9. Sandboxed media processing and upload abuse controls.

---

## Incident Response Triggers

| Trigger | Immediate Action |
|---|---|
| Suspicious token use | Revoke token family, freeze connector, notify workspace admin |
| Cross-tenant access anomaly | Freeze affected service path, incident bridge, access audit |
| Sudden queue spike from one tenant | Throttle tenant, isolate queue lane, abuse review |
| Repeated 403 policy errors | Disable affected feature flag and launch policy review |
| Unauthorized publish report | Pause publishing, collect forensic trail, rollback where possible |

### Incident Readiness Requirements

- Define severity levels (`SEV1`-`SEV4`) and on-call ownership.
- Set escalation SLA for legal/platform notices.
- Preserve forensic evidence chain for all high-severity incidents.
- Run quarterly tabletop exercises including token theft and unauthorized publish scenarios.

---

## Compliance Baseline Targets

- SOC 2 Security controls from day one design.
- GDPR/CCPA processor posture with DPA and deletion paths.
- Annual penetration test and quarterly access review.
- 12-month searchable security logs with immutable archival tier.

