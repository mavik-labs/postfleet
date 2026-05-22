# Measurement and Attribution Blueprint

## Why This Matters

The transcript repeatedly highlights a key issue:

- high views do not guarantee high downloads,
- weak measurement causes wrong format decisions.

This blueprint provides a system to link posts to outcomes without over-trusting vanity metrics.

---

## Measurement Stack

1. **Operational attribution**
   - Post-level tracked links and campaign IDs.
2. **Mobile attribution layer**
   - MMP event stitching.
3. **Backend truth layer**
   - Installs, revenue, retention from first-party systems.
4. **Incrementality layer**
   - Holdouts/geo tests for causal validation.
5. **Portfolio layer**
   - MMM for budget allocation across paid + organic.

---

## Core Data Spine

- `content_id`
- `campaign_id`
- `platform`
- `publish_time`
- `tracked_link_id`
- `click_events`
- `install_events`
- `revenue_events`
- `cohort_metrics` (`D1`, `D7`, `D30`)

---

## Decision Hierarchy

| Layer | Use |
|---|---|
| Incrementality results | Final budget truth for scaling decisions |
| Backend cohort revenue | Revenue truth |
| MMP + platform metrics | Day-to-day optimization |
| Engagement-only metrics | Creative diagnostics, not growth truth |

---

## Dashboard Requirements

1. Post performance table with confidence indicator.
2. Outlier tracker:
   - views outlier,
   - install outlier,
   - conversion outlier.
3. Ratio views-to-install by format family.
4. Country-level spread map for organic diffusion.
5. “False winner” detector:
   - high views + low conversion.

---

## Operating Rule

Never promote a format to fleet-wide deployment based only on views.
Require conversion evidence and, where possible, incrementality validation.

