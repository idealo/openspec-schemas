<!--
Implementation spec (delta): <change>/specs/<capability>/implementation/<component>/spec.md
Describes HOW the experiment code looks and behaves. One spec per component (script, module, pipeline stage), shared by all experiments.
Written UP FRONT with design/implementation, kept in sync while applying. No run results here.
On creation only "## Purpose" and the requirements survive archive - so module layout, CLI and outputs are requirements.
For an existing spec use MODIFIED (copy the whole block) / REMOVED / RENAMED instead of ADDED.
-->

## Purpose
<!-- New specs only: 2-4 sentences - what the component does, its main files/functions (e.g. `scripts/run_labeling.py`, `labeler/agent.py::run_loop`), where it sits in the pipeline. -->

## ADDED Requirements

### Requirement: Entry point
<!-- The <component> SHALL be run via `python scripts/<script>.py ...` with arguments ... -->

#### Scenario: <!-- e.g. Run on the test split -->
- **WHEN** <!-- exact call, e.g. `python scripts/run.py --split test --variant agent` -->
- **THEN** <!-- what is produced, e.g. `outputs/<run>/predictions.jsonl` with columns ... -->

### Requirement: Inputs and outputs
<!-- The <component> SHALL read ... (data, config keys, models) and write ... (files, formats, columns). -->

#### Scenario: <!-- ... -->
- **WHEN** <!-- ... -->
- **THEN** <!-- ... -->

### Requirement: <!-- core behaviour the experiments depend on, e.g. "Tool loop stops after max turns" -->
<!-- The <component> SHALL ... -->

#### Scenario: <!-- ... -->
- **WHEN** <!-- ... -->
- **THEN** <!-- ... -->

### Requirement: Variant switches
<!-- The <component> SHALL select the experiment variant via ... (flag/config -> acronym, e.g. `--mode agent` -> AGENT-RULES). -->

#### Scenario: <!-- ... -->
- **WHEN** <!-- ... -->
- **THEN** <!-- ... -->
