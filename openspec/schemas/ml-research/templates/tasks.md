# Experiment Tasks

## Implementation

- [ ] Write/update implementation spec deltas (specs/<capability>/implementation/<component>/spec.md) for every component added or changed
- [ ] Implement experimental variant
- [ ] Add or update tests
- [ ] Verify baseline behavior remains unchanged where required
- [ ] Check implementation spec deltas still match the code

## Experiment

- [ ] Run baseline
- [ ] Run experimental configuration
- [ ] Run required seeds
- [ ] Store configurations and run identifiers

## Evaluation

- [ ] Calculate primary metric
- [ ] Calculate secondary metrics (micro/macro precision, recall, F1)
- [ ] Run required slice analysis
- [ ] Run required ablations

## Documentation

- [ ] Create results.md
- [ ] Record numerical results
- [ ] Record factual observations
- [ ] Interpret findings
- [ ] State whether hypothesis was supported
- [ ] Record decision
- [ ] Record possible follow-up experiments
- [ ] Write the experiment spec openspec/specs/<capability>/experiments/<acronym>/spec.md (evaluation tables + analysis, numbers from results.md)
- [ ] Update the capability summary: Implementation table, Experiments row, Evaluation Metrics Overview (and Datasets for dataset changes)
- [ ] Add the finding as delta in specs/<capability>/spec.md, evidence linking the experiment spec
