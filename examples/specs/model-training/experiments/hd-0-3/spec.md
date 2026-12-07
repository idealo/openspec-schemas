# HD-0.3 – Head dropout 0.3

## Purpose

Tests whether raising the classification-head dropout from 0.1 to 0.3
closes the train/val gap of the BERT-base classifier without costing
validation accuracy.

## Overview

| Field | Value |
|---|---|
| Acronym | HD-0.3 |
| Descriptive Name | Head dropout 0.3 |
| Type | experiment |
| Hypothesis | Dropout 0.3 shrinks the train/val gap by >=2pp at <=0.5pp val accuracy cost |
| Status | rejected |
| Capability | [model-training](../../spec.md) |
| Change | [2026-01-20-add-dropout-regularization](../../../../changes/archive/2026-01-20-add-dropout-regularization/results.md) |
| Date | 2026-01-20 |

## Setup

- Baseline: BERT-base classifier (BERT-B), head dropout 0.1, re-run with the
  same seeds.
- Variant: Head dropout 0.3 (HD-0.3), only `model.head_dropout` changed.
- Controlled: encoder, tokenizer, max length 128, lr 2e-5, batch 32, 5 epochs,
  AdamW, 10% warmup, preprocessing.
- Dataset and split: [`reviews-sentiment-v2`](../../../text-classifier-dataset/spec.md), test split.
- Seeds: 17, 23, 41.
- Implementation: [implementation/classification-head](../../implementation/classification-head/spec.md).
- Run commands:
  ```bash
  python train.py model.head_dropout=0.1 seed=17   # baseline, also 23, 41
  python train.py model.head_dropout=0.3 seed=17   # variant, also 23, 41
  ```

## Evaluation Tables

### Standard Table

| Experiment | Variant | Setting | Scoring | Micro P | Micro R | Micro F1 | Macro P | Macro R | Macro F1 | Evidence |
|---|---|---|---|---|---|---|---|---|---|---|
| add-dropout-regularization | BERT-B – BERT-base classifier (re-run) | test, 3-seed mean | argmax | 0.858 | 0.858 | 0.858 | 0.856 | 0.852 | 0.854 | [results](../../../../changes/archive/2026-01-20-add-dropout-regularization/results.md) |
| add-dropout-regularization | HD-0.3 – Head dropout 0.3 | test, 3-seed mean | argmax | 0.845 | 0.845 | 0.845 | 0.843 | 0.836 | 0.839 | [results](../../../../changes/archive/2026-01-20-add-dropout-regularization/results.md) |

### Additional Metrics

| Run | Metric | Value | Evidence |
|---|---|---|---|
| BERT-B (re-run) | val accuracy / train/val gap | 0.861 ± 0.002 / 8.1 ± 0.4pp | [results](../../../../changes/archive/2026-01-20-add-dropout-regularization/results.md) |
| HD-0.3 | val accuracy / train/val gap | 0.848 ± 0.002 / 4.3 ± 0.3pp | [results](../../../../changes/archive/2026-01-20-add-dropout-regularization/results.md) |
| HD-0.3 vs. BERT-B | train accuracy delta | −5.1pp | [results](../../../../changes/archive/2026-01-20-add-dropout-regularization/results.md) |

### Slices

| Config | Short review acc. (<20 tokens) | Long review acc. |
|---|---|---|
| BERT-B (mean) | 0.831 | 0.869 |
| HD-0.3 (mean) | 0.796 | 0.861 |

### Success Criteria

| # | Criterion (from evaluation.md) | Result | Met? |
|---|---|---|---|
| 1 | Gap reduced by >= 2.0pp | 3.8pp | met |
| 2 | Val accuracy drop <= 0.5pp | −1.3pp | not met |

## Analysis

### Observations

- The accuracy drop is concentrated in short reviews (−3.5pp vs. −0.8pp on
  long reviews).
- All three seeds agree in direction and magnitude.
- Train accuracy fell by 5.1pp.

### Interpretation

The gap shrank because train accuracy fell, not because val accuracy rose:
more regularization, but a worse model. The slice pattern points to
capacity loss on short inputs rather than a fix for overfitting.

### Conclusion

Hypothesis rejected by its pre-registered falsification condition, although
the gap-reduction half held.

### Decision

Keep head dropout at 0.1.

### Follow-up Questions

1. Does dropout 0.2 land in between, or is the cost non-linear?
2. Do other regularizers (label smoothing) show the same short-review skew?
3. What drives the 8.1pp gap at dropout 0.1 (data size, label noise)?

## Requirements

### Requirement: Finding: Head dropout 0.3 costs more accuracy than it buys in generalization

The reference configuration SHALL keep `head_dropout=0.1`. The gap
reduction comes from lower train accuracy, and the loss falls mostly on
short reviews.

#### Evidence: Head dropout 0.3 (HD-0.3)

- **WHEN** head dropout is raised from 0.1 to 0.3 on `reviews-sentiment-v2`, 3 seeds, all else fixed
- **THEN** val accuracy −1.3pp, gap −3.8pp, short reviews −3.5pp — see `### Additional Metrics` and `### Slices` above
