<!--
Experiment spec: openspec/specs/<capability>/experiments/<acronym>/spec.md
Written DIRECTLY in openspec/specs/ after the results (not as a delta: archive would drop the tables).
Numbers are copied from the change's results.md, never recomputed. Later experiments reference this spec, they do not edit it.
-->

# <!-- Acronym --> – <!-- Descriptive Name -->

## Purpose
<!-- 1-2 sentences: what this experiment tested and why. -->

## Overview

| Field | Value |
|---|---|
| Acronym | <!-- e.g. HD-0.3 --> |
| Descriptive Name | <!-- e.g. Head dropout 0.3 --> |
| Type | <!-- experiment --> |
| Hypothesis | <!-- verbatim from proposal.md, or "none (<reason>)" --> |
| Status | <!-- supported / rejected / partially supported / no hypothesis --> |
| Capability | <!-- [<capability>](../../spec.md) --> |
| Change | <!-- [YYYY-MM-DD-<change>](../../../../changes/archive/YYYY-MM-DD-<change>/results.md) --> |
| Date | <!-- YYYY-MM-DD --> |

## Setup

<!--
- Baseline: ...
- Variant(s): ...
- Changed variables / controlled variables: ...
- Dataset and split: [<project>-dataset](../../../<project>-dataset/spec.md), <split>
- Model, seeds, git commit: ...
- Implementation: [implementation/<component>](../../implementation/<component>/spec.md), ...
- Run commands:
  ```bash
  python scripts/... --flag value
  ```
-->

## Evaluation Tables

### Standard Table
<!-- Same columns as the capability's standard table, one row per variant of this experiment (baselines/controls included):
| Experiment | Variant | Setting | Scoring | Micro P | Micro R | Micro F1 | Macro P | Macro R | Macro F1 | Evidence |
|---|---|---|---|---|---|---|---|---|---|---|
Evidence: link to the change's results.md. -->

### Additional Metrics
<!-- | Run | Metric | Value | Evidence | - deltas, CIs, per-seed spread, cost, latency. -->

### Slices
<!-- Per-slice tables (class-frequency buckets, score buckets, subgroups) as planned in evaluation.md. Delete if none. -->

### Ablations
<!-- Delete if none. -->

### Success Criteria
<!-- | # | Criterion (from evaluation.md) | Result | Met? | -->

## Analysis

### Observations
<!-- Facts only, no interpretation. -->

### Interpretation

### Conclusion
<!-- Was the hypothesis supported? (Or: which question do the numbers answer.) Never rewrite the hypothesis. -->

### Decision

### Follow-up Questions

## Requirements

### Requirement: Finding: <!-- the finding as a short statement -->
<!-- The resulting decision in one sentence with MUST/SHALL; may add 1-3 sentences of context (< ~1000 chars). -->

#### Evidence: <!-- which table/slice establishes it -->
- **WHEN** <!-- what was tried, on which data/split -->
- **THEN** <!-- key number(s) --> — see `### Standard Table` / `### Slices` above
