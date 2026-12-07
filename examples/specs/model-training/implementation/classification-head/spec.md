# model-training/implementation/classification-head Specification

## Purpose

`model/head.py::ClassificationHead` puts dropout and one linear layer on top
of the mean-pooled encoder output. `train.py` builds it from
`conf/train.yaml` and trains encoder and head together.

## Requirements

### Requirement: Entry point

Training SHALL be started via `python train.py` with Hydra overrides from
`conf/train.yaml`.

#### Scenario: Train one seed

- **WHEN** `python train.py model.head_dropout=0.3 seed=17` is run
- **THEN** the checkpoint and `metrics.json` (micro/macro P/R/F1 on val and test) are written to `outputs/<date>/<run>/`

### Requirement: Configurable head dropout

`ClassificationHead` SHALL apply dropout with rate `model.head_dropout`
(default `0.1`) before the linear layer and read the value from nowhere
else.

#### Scenario: Variant switch

- **WHEN** `model.head_dropout=0.3` is passed (HD-0.3)
- **THEN** only the head dropout rate changes; encoder, optimizer and data pipeline are identical to BERT-B
