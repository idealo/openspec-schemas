# Changelog

All notable changes to the `ml-research` schema. Versions match the
`version:` field in [`schema.yaml`](openspec/schemas/ml-research/schema.yaml)
and the `ml-research-v<N>` git tags. Format based on
[Keep a Changelog](https://keepachangelog.com).

## [3] - 2026-12-07

### Added

- Experiment specs `openspec/specs/<capability>/experiments/<acronym>/spec.md`
  (template `experiment-spec.md`): one per experiment with overview, setup,
  evaluation tables (standard table, additional metrics, slices, ablations,
  success criteria) and the analysis. Written directly in `openspec/specs/`
  after the results, because `openspec archive` drops non-requirement
  sections when it creates a spec from a delta.
- Implementation specs `<capability>/implementation/<component>/spec.md`
  (template `implementation-spec.md`): one per code component, describing
  entry point, inputs/outputs, behaviour and variant switches as SHALL
  requirements with scenarios. Written as delta up front, with the design.
- `## Implementation Components` in `design.md`, matching tasks in
  `tasks.md`.

### Changed

- The capability summary replaces `## Code State` with `## Implementation`
  (code state plus a table of implementation specs).
- `## Experiments` gets an `Experiment Spec` column.
- `## Evaluation Metrics Overview` keeps only the standard table, and its
  evidence links the experiment spec. Additional metrics move into the
  experiment specs.
- Finding evidence links the experiment spec instead of `results.md`.
  Dataset and tooling changes without an experiment spec still link
  `results.md`.

### Migration from v2

1. Per archived experiment, create `experiments/<acronym>/spec.md` from its
   `results.md` and move the `### Additional Metrics` rows there.
2. Split `## Code State` into implementation specs and replace it with
   `## Implementation`.
3. Add the `Experiment Spec` column and point evidence links to the
   experiment specs.

## [2] - 2026-11-19

### Added

- Change types `experiment`, `dataset` and `change` (`Type:` in the proposal).
- Descriptive name plus acronym for every change (`Name:` in the proposal).
- Spec sections `## Experiments` (registry of all changes) and a mandatory
  standard table in `## Evaluation Metrics Overview` (micro and macro P/R/F1
  for every variant on the same test split), followed by additional metrics.
- `## Evaluation Setting` in `evaluation.md`. Micro/macro P/R/F1 are always
  secondary metrics, and `results.md` starts with the same table.
- Dataset changes: evaluation and results report dataset statistics and
  quality checks instead of model metrics.

### Changed

- The hypothesis is optional. The agent always asks for one and never
  invents it. Without one, the proposal states "No hypothesis (reason)" and
  a research question or goal.
- `## Datasets` lives only in one dedicated dataset spec. Other specs link
  to it.
- Findings are short (one MUST/SHALL sentence, under ~500 characters). The
  header is the finding itself, and evidence links the archived
  `results.md`.

### Migration from v1

Existing specs stay valid for `openspec validate`, but lack the new
structure:

1. Move `## Datasets` content into a single `<project>-dataset` spec and
   replace it elsewhere with a link.
2. Add an `## Experiments` table with one row per archived change.
3. Convert `## Evaluation Metrics Overview` to the standard table. Where a
   v1 run lacks micro/macro numbers, note this in the row.
4. Optionally shorten long findings and move details into the linked
   `results.md`.

## [1] - 2026-10-05

Initial release: `proposal → design → evaluation → tasks → specs` workflow
with post-results findings and evidence blocks.
