# Deployment Topology (Recommended)

## Primary Recommendation

Start with warm-standby multi-region topology.

- Region A: active production.
- Region B: warm standby for failover.

This gives high reliability without immediate active-active complexity.

---

## Topology Diagram

```mermaid
flowchart TB
  subgraph R1[Region A Active]
    EDGE1[API/Ingress]
    APP1[App Services]
    WF1[Workflow + Queue]
    DB1[(Primary DB)]
    OBJ1[(Object Storage)]
  end

  subgraph R2[Region B Warm Standby]
    EDGE2[API/Ingress Standby]
    APP2[Scaled-to-low App Services]
    WF2[Workflow Standby]
    DB2[(Replica DB)]
    OBJ2[(Replicated Storage)]
  end

  USERS[Users] --> EDGE1
  EDGE1 --> APP1 --> WF1 --> DB1
  APP1 --> OBJ1
  DB1 -.replication.-> DB2
  OBJ1 -.replication.-> OBJ2
```

---

## Failover Trigger Logic

1. Detect sustained health-check failures in active region.
2. Promote standby DB.
3. Scale standby app/worker pools.
4. Redirect traffic.
5. Run synthetic publish validation.

---

## Cloud Choice Guidance

### AWS-first path

- Strong ecosystem for queues, media, and reliability patterns.
- Good fit for multi-service B2B SaaS with heavy async workloads.

### GCP-first path

- Strong Cloud Run/Eventarc workflow simplicity.
- Good fit for teams already standardized on GCP and container-first operations.

---

## Non-Functional Targets

- Availability SLO: `99.9%` initial.
- Schedule-to-publish delay SLO: P99 under agreed threshold.
- Recovery:
  - RTO and RPO targets defined before enterprise sales motion.

