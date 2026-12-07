<!--
Capability summary: openspec/specs/<capability>/spec.md
The sections before "## ADDED Requirements" are edited directly in openspec/specs/ (not part of the delta).
Experiment specs:      <capability>/experiments/<acronym>/spec.md      -> templates/experiment-spec.md (written directly, post-results)
Implementation specs:  <capability>/implementation/<component>/spec.md -> templates/implementation-spec.md (delta, up front)
-->

## Purpose
<!-- New capabilities only: one or two sentences (50+ chars) on which body of validated knowledge this capability covers. Delete this section when adding to an existing capability. -->

## Implementation
<!-- Edited directly. 1-3 sentences on what the code currently does, then:
| Component | Purpose | Spec |
|---|---|---|
| agent-loop | tool-calling loop around the labeler | [implementation/agent-loop](implementation/agent-loop/spec.md) |
-->

## Datasets
<!-- Only in the single dedicated dataset spec (e.g. `<project>-dataset`); other specs link there. Edited directly. Per dataset/split: name, size, role, ID/OOD, how generated (script, sampling, link to archived change), statistics, what it implies. -->

## Experiments
<!-- Edited directly.
| Acronym | Descriptive Name | Type | Hypothesis (or "none") | Result (1 sentence) | Experiment Spec | Change |
|---|---|---|---|---|---|---|
| BERT-FT | BERT fine-tuned | experiment | ... | ... | [bert-ft](experiments/bert-ft/spec.md) | [YYYY-MM-DD-<change>](../../changes/archive/YYYY-MM-DD-<change>/results.md) |
-->

## Evaluation Metrics Overview
<!-- Edited directly. ONLY the standard table (one row per variant, all columns mandatory, Evidence links the experiment spec):
| Experiment | Variant (`Acronym – descriptive name`) | Setting | Scoring | Micro P | Micro R | Micro F1 | Macro P | Macro R | Macro F1 | Evidence |
|---|---|---|---|---|---|---|---|---|---|---|
Additional metrics, slices and ablations live in the experiment specs. -->

## ADDED Requirements

### Requirement: Finding: <!-- the finding itself as a short statement, e.g. "Per-root-group fine-tuning gives a small, consistent gain" -->
<!-- ONE sentence: the resulting decision, with MUST/SHALL. Whole block < ~500 chars; details stay in the experiment spec. -->

#### Evidence: <!-- descriptive name of the experiment -->
- **WHEN** <!-- what was tried, on which data/split (one line) -->
- **THEN** <!-- key number(s) (one line) --> — [<acronym>](experiments/<acronym>/spec.md)
