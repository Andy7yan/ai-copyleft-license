# AI Copyleft License (AICL)

**v0.1 Public Draft** · [中文](README.zh-CN.md) · [Read the proposed terms](licenses/AICL-0.1-draft.txt)

> If you learn from the commons, give the commons the means to learn from you.

AICL proposes a choice for people who rely on its permission to train a model on protected code, writing or data and then deploy it. **Share the weights or share the training data.** Commercial use is welcome.

## What would a developer have to share?

Within 30 calendar days of first deployment, publish one option for each applicable stage.

| Training stage | Share parameters | Or share data |
| --- | --- | --- |
| Initial or continued pretraining | Full model | Full corpus, including earlier pretraining |
| Fine-tuning, including LoRA, SFT and DPO | Usable adapter or delta and exact base reference, or the full tuned model | Complete fine-tuning data |
| Distillation | Student model | Complete distillation data |

For example, a lab fine-tunes a public 9B model on covered examples and launches a free demo. The lab could publish its adapter, base revision and loading instructions if the base meets section 5. It could instead release the fine-tuning dataset and processing scripts. It would owe no original pretraining data solely because it fine-tuned the model.

Distribution, hosted inference and internal commercial production count as deployment. Running a training library alone does not. [Work through the cases](docs/scenarios.md).

## What remains uncertain?

A public notice cannot settle whether a trainer needs copyright permission. The draft preserves independent legal rights. Its effect across jurisdictions and downstream model transfers remains unresolved. AICL makes no claim of OSI approval. Seek qualified advice before adopting it.

This repository develops the proposal. Its contents are not automatically licensed under AICL. No repository-wide reuse license has been selected.

## Review the draft

- [Open questions](docs/open-questions.md) cover restricted bases, mixed training stages and practical compliance.
- [Machine-readable reservations](specifications/machine-readable.md) explain what a repository can signal.
- [Contributing](CONTRIBUTING.md) explains how to submit a counterexample or a clause revision.
