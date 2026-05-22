# Account Isolation and Operations Model

## Objective

Operate many connected social accounts with strict separation and minimal blast radius.

---

## Account Onboarding Boundary

- Account creation itself is manual/human-managed outside the product.
- Product automation begins at official OAuth connection.
- No password ingestion, no cookie/session import, no account farming automation.

---

## Isolation Layers

1. **Identity isolation**
   - OAuth token set per connected account.
   - No shared account credentials.
2. **Data isolation**
   - Account resources scoped by workspace/brand.
3. **Execution isolation**
   - Job routing and concurrency controls by account.
4. **Failure isolation**
   - Connector circuit breaker per account/platform pair.

---

## Execution Model

```mermaid
flowchart TB
  Q[Global Scheduled Queue] --> R[Router]
  R --> A1[Account Lane 1]
  R --> A2[Account Lane 2]
  R --> A3[Account Lane N]
  A1 --> W1[Worker Pool]
  A2 --> W2[Worker Pool]
  A3 --> W3[Worker Pool]
```

Each lane applies:

- max concurrent jobs,
- min spacing between posts,
- per-platform quota checks.

---

## Account Health Model

Per connected account track:

- auth status,
- token expiry horizon,
- recent publish error classes,
- current throttle state,
- pending job count.

Use these signals to dynamically:

- pause account,
- reduce throughput,
- request re-auth.

---

## Network/Egress Model (Legitimate)

- Stable datacenter egress with auditable logs.
- Region-aware routing for latency/compliance needs.
- No anti-detection proxy rotation strategy.

The network layer is for reliability and compliance, not platform evasion.

