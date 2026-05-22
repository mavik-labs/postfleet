# Agentic Workflow Design (Deterministic + Human-Gated)

## Principle

Use AI to propose and optimize, but keep execution deterministic and governed.

- AI decides recommendations.
- Workflow engine decides transitions.
- Humans approve irreversible actions.

---

## Agent Roles

| Agent | Input | Output | Side Effects |
|---|---|---|---|
| Intake Agent | Uploaded media + brief | Transcript, scene map, metadata | No |
| Planning Agent | Intake outputs + account context | Publish plan draft JSON | No |
| Variant Agent | Plan + source media | Platform-specific media variants | Yes (asset creation) |
| Metadata Agent | Plan + variants + brand kit | Captions/hashtags/titles/CTA variants | No (draft only) |
| Compliance Verifier | Plan/package | Policy pass/fail + issues | No |
| Quality Verifier | Rendered variants | Quality score + fix suggestions | No |
| Scheduling Agent | Approved package + performance history | Slot recommendations | No |
| Execution Agent | Approved publish manifest | API publish attempts + result capture | Yes (publish) |

---

## Control Loop

```mermaid
flowchart LR
  A[Plan] --> B[Validate]
  B --> C{Valid?}
  C -->|No| D[Repair/Replan]
  D --> A
  C -->|Yes| E[Execute]
  E --> F[Verify Outcome]
  F --> G{Success?}
  G -->|No| H[Retry or Escalate]
  H --> F
  G -->|Yes| I[Commit + Audit]
```

---

## Human Approval Gates

### Gate 1 — Strategy Approval

- Review:
  - chosen clips,
  - hooks,
  - platform mapping,
  - estimated spend/effort.
- Actions:
  - approve,
  - edit,
  - reject with feedback.

### Gate 2 — Creative Package Approval

- Review:
  - final variants,
  - captions/hashtags,
  - compliance warnings.
- Actions:
  - approve,
  - request revision.

### Gate 3 — Final Publish Approval

- Review:
  - exact accounts,
  - publish times,
  - final copy/media hashes.
- Actions:
  - approve publish,
  - hold,
  - cancel.

No publish worker call is allowed unless Gate 3 approval exists for the same artifact hash.

---

## Artifact Contracts

### `publish_plan.json`

- `plan_id`
- `campaign_id`
- `source_asset_id`
- `variants[]` (platform, clip range, aspect ratio)
- `copy_variants[]`
- `schedule_candidates[]`
- `risk_flags[]`
- `plan_hash`

### `publish_manifest.json`

- `manifest_id`
- `plan_hash`
- `approved_by`
- `approvals[]`
- `final_posts[]` (account_id, platform, media_id, copy_id, schedule_at)
- `idempotency_namespace`

---

## Failure and Fallback Policy

1. **Retryable execution errors**
   - exponential backoff with jitter.
2. **Policy failures**
   - route to human review and block execution.
3. **Quality failures**
   - bounded replan loops (`max_replans`).
4. **Partial publish**
   - mark partial state, provide replay/compensation workflow.
5. **Auth failures**
   - freeze connector, force account re-auth, no blind retries.

---

## Anti-Runaway Controls

- Per-run token budget.
- Per-run tool-call budget.
- Maximum replan iterations.
- Hard timeout per workflow stage.
- Feature-flag kill switch per platform/agent capability.

---

## Observability and Audit Requirements

Each step logs:

- `trace_id`
- `workflow_run_id`
- `tenant_id`
- `agent_name`
- `input_hash`
- `output_hash`
- decision score / reason
- actor (human/system)
- timestamp

This makes every output explainable and replayable.

