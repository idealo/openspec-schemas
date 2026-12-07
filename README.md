# ml-research — OpenSpec community schema

This repository adapts [OpenSpec](https://github.com/Fission-AI/OpenSpec), a
spec-driven development framework, to machine-learning research. Hypothesis
(the why), design (the how), evaluation plan (how we measure) and tasks (the
what) are captured as Markdown before an experiment runs, so that humans and AI
coding agents can plan, execute, document and iterate on experiments with a
traceable research history. It is the practical foundation for the blog post
[*"AI assisted Research with OpenSpec: From Spec-Driven Development to
Spec-Driven ML Research"*](https://medium.com/idealo-tech-blog/ai-assisted-research-with-openspec-from-spec-driven-development-to-spec-driven-ml-research-dc76d505febf?sharedUserId=tsenst).

## The Missing Layer in ML Experiment Tracking

Tools like MLflow or Weights & Biases store metrics, models and datasets, but
answering *why* an experiment was run and *what was learned* from it a year
later is much harder. This schema adds that missing layer: a structured,
traceable record of hypothesis, design, evaluation plan and decision for every
experiment.

## What's in this repo

- [`openspec/schemas/ml-research/`](openspec/schemas/ml-research) — the schema
  and its artifact templates
- [`examples/`](examples) — a worked example of a full experiment lifecycle
- [`CHANGELOG.md`](CHANGELOG.md) — schema versions and migration notes

## Overview

An [OpenSpec](https://github.com/Fission-AI/OpenSpec) workflow schema for
iterative machine-learning research. It extends OpenSpec's default
`proposal → design → tasks` flow with an **evaluation** artifact and a
results-first **specs** convention, so that:

- success criteria are fixed *before* an experiment runs,
- results, interpretation and decision are kept separate and never silently
  overwrite the original hypothesis,
- only evidence-backed findings — including refuted hypotheses — become
  durable knowledge in `openspec/specs/`,
- each capability spec is a living summary: an experiment registry, a
  standard metrics table that makes every run comparable, and short,
  linked findings.

Not every change is an experiment. Each proposal declares a **type**:
`experiment` (variant vs. baseline), `dataset` (creating, resampling or
analysing data) or `change` (tooling, code, spec maintenance). A hypothesis
is **optional**: the agent always asks for one and never invents it. Without
one, the proposal states a research question or goal instead.

## Versions

The current schema version is the `version:` field in
[`schema.yaml`](openspec/schemas/ml-research/schema.yaml). Each version is
tagged as `ml-research-v<N>` and published as a GitHub release. See the
[CHANGELOG](CHANGELOG.md) for changes and migration notes.

## Install

Copy the schema bundle into your project:

```bash
cp -r openspec/schemas/ml-research <your-project>/openspec/schemas/
```

Then point your project at it in `openspec/config.yaml`:

```yaml
schema: ml-research
```

Validate it resolves correctly:

```bash
openspec schema validate ml-research
```

## Workflow

| Artifact | Written | Purpose |
|---|---|---|
| `proposal.md` | before the experiment | name + acronym, type (`experiment`/`dataset`/`change`), research question or goal, prior findings, falsifiable hypothesis **or** "No hypothesis (reason)", expected outcome |
| `design.md` | before the experiment | baseline vs. variant, changed vs. controlled variables, model/data/training setup, seeds, reproducibility |
| `evaluation.md` | before the experiment | primary metric, secondary metrics (always micro **and** macro P/R/F1), fixed evaluation setting, baseline comparison, slices, ablations, success criteria, falsification condition (if there is a hypothesis); for dataset changes: statistics and quality checks |
| `tasks.md` | before execution | concrete, executable steps (incl. exact script calls/parameters) covering implementation → run → evaluation → `results.md` → specs |
| `results.md` | after the experiment | strictly separated: Results (starting with the micro/macro P/R/F1 table), Observations, Interpretation, Conclusion, Decision, Follow-up Questions |
| `specs/<capability>/implementation/<component>/spec.md` | with design/implementation | how the experiment code looks: entry point and exact CLI call, inputs/outputs, core behaviour, variant switches — classic SHALL requirements with scenarios, one spec per component, written as delta |
| `openspec/specs/<capability>/experiments/<acronym>/spec.md` | after the experiment | one spec per experiment: overview, setup, evaluation tables (standard table, additional metrics, slices, ablations, success criteria) and the analysis — written directly into `openspec/specs/` |
| `specs/<capability>/spec.md` | during/after results | only the durable, evidence-backed finding — a short `### Requirement: Finding: <statement>` (one MUST/SHALL sentence, < ~500 chars) with a `#### Evidence:` (WHEN/THEN) block linking the experiment spec |

### Spec structure

Each capability has three kinds of specs:

```
openspec/specs/
  <project>-dataset/spec.md          # single dataset spec
  <capability>/
    spec.md                          # summary: registry, standard table, short findings
    experiments/<acronym>/spec.md    # one per experiment: tables + analysis
    implementation/<component>/spec.md  # one per code component: how it works
```

| Kind | Written | How | Content |
|---|---|---|---|
| Implementation spec | up front, with design/implementation | delta in the change (only `## Purpose` and requirements survive archive, so CLI, I/O and behaviour are requirements) | which code produced the numbers: files, entry point, inputs/outputs, behaviour, variant flags |
| Experiment spec | post-results | directly in `openspec/specs/` (archive would drop tables in a delta) | overview, setup, evaluation tables, analysis (observations → interpretation → conclusion → decision → follow-ups), detailed findings |
| Capability summary | post-results | reference sections directly, findings as delta | see below |

The capability summary's reference sections are edited in place, not
through deltas:

| Section | Content |
|---|---|
| `## Purpose` | what body of knowledge the capability covers (new capabilities only) |
| `## Implementation` | current code state in 1-3 sentences plus a table linking every implementation spec |
| `## Datasets` | only in **one** dedicated dataset spec (e.g. `<project>-dataset`); other specs link to it. Per dataset: size, role, ID/OOD, how it was generated, statistics, what it implies |
| `## Experiments` | registry: `Acronym \| Descriptive Name \| Type \| Hypothesis \| Result \| Experiment Spec \| Change` |
| `## Evaluation Metrics Overview` | only the mandatory standard table (micro/macro P/R/F1 for every variant, same test split, failed runs included), evidence links the experiment spec; additional metrics live in the experiment specs |
| `## Requirements` | the short findings |

Standard OpenSpec commands drive this (`/opsx:propose`, `/opsx:apply`,
`/opsx:archive`, or your agent's generated skills) — only the artifacts and
their instructions are specific to this schema.

Key rules enforced by the schema's instructions:

- A hypothesis is never invented: the agent asks, and "No hypothesis
  (reason)" is a valid answer.
- The hypothesis in `proposal.md` is never rewritten after seeing results.
- A refuted hypothesis is still a finding worth recording (e.g. "approach X
  degrades OOD generalization — do not use it").
- Findings and experiment specs are written **post-results**, never up
  front — they record the decision, not the untested hypothesis.
  Implementation specs describe code and are written up front.
- Use `skip_specs: true` only when an experiment established nothing durable
  at all (pure tooling, aborted run, no interpretable evidence).

## Example `config.yaml` additions

Optional project-level context/rules that complement the schema (adjust to
your project):

```yaml
schema: ml-research

context: |
  This repository contains iterative machine-learning research.
  Experiments should build on previous experimental evidence.
  When previous related experiments exist, inspect them before
  proposing a new experiment.

rules:
  proposal:
    - Reference relevant previous experiments whenever possible.
    - Prefer falsifiable hypotheses.
  specs:
    - Record findings post-results, never the untested hypothesis.
    - A refuted hypothesis is still a finding worth recording.

operations:
  archive:
    guidance:
      - Ensure results.md contains the final results and conclusion.
      - Sync the experiment's finding into the knowledge base (openspec/specs/).
```

## License

MIT, see [LICENSE](LICENSE).
