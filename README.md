# AI Copyleft License (AICL)

**Share the weights or share the training data. Choose at each stage.**

[v0.1 Public Draft](licenses/AICL-0.1-draft.txt) · [中文](README.zh-CN.md) · [13 test cases](docs/scenarios.md) · [Related work](docs/related-work.md)

A lab releases model weights. A company fine-tunes them on private data and sells API access. **Can it keep both the update and the data private?**

Under AICL, if the company relies on the license for that update, **no**. It can keep its data private by publishing a usable update. It can keep the update private by sharing the full fine-tuning data. It can charge for the API either way.

## How the choice works

For each stage covered by the [draft (§§4–5)](licenses/AICL-0.1-draft.txt), publish one side within 30 days of first deployment.

| Stage | Share parameters | Or share data |
| --- | --- | --- |
| Pretraining, including continued training | Full checkpoint | Corpus used in that stage |
| Fine-tuning or reinforcement learning | Usable delta or full result | Stage inputs and feedback |
| Distillation | Student checkpoint | Inputs and targets |

**One full release can cover multiple stages.** If only the final model goes live after pretraining, SFT and RL, publishing its complete usable checkpoint under §5A covers all three when it retains their updates. No intermediate checkpoints are required. A separately deployed base keeps its own deadline.

An independent lab's earlier corpus stays out of scope. Your own later updates count, even when you switch to private data. For example, you could share a pretrained checkpoint and the preference data for a later alignment stage. An adapter that requires a paid API fails the usability test.

The draft also covers distributed software modifications and source availability. Simply running a training library does not trigger a model release.

## Try to break the rule

[Submit a counterexample](https://github.com/Andy7yan/ai-copyleft-license/issues/new?template=counterexample.md) or [review the open questions](docs/open-questions.md). Start with a real constraint. What could the next developer actually run?

This is an experimental proposal for review. A trainer may have independent rights or exclude the material entirely. Copyright in weights and the reach of downstream conditions remain uncertain. No OSI approval or guaranteed enforcement is claimed. Seek legal review before adoption.

[Contributing](CONTRIBUTING.md) · [Machine-readable reservations](specifications/machine-readable.md) · [Text and docs under CC BY 4.0](LICENSE)
