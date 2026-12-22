# Applying the draft

Assume the trainer relies on AICL for protected examples unless stated otherwise. These are readings of the [proposal](../licenses/AICL-0.1-draft.txt), not conclusions about local law.

| Case | Result under v0.1 | Reason |
| --- | --- | --- |
| A team runs a covered optimizer on its own data. | No model release. | The optimizer is infrastructure (§4). Sharing its code still invokes §3. |
| A researcher trains privately and evaluates locally. | No publication deadline yet. | Training alone does not start the clock (§4). |
| A team offers a free inference API after pretraining. | Release the full model or corpus within 30 days. | Hosted access counts even without a fee (§§4–5). |
| A lab publishes a LoRA for a freely available base. | Supply the precise base, loading instructions and rights required by §5, or release the fine-tuning inputs and processing code. | An adapter can be sufficient without the original corpus. |
| A clinic can only access its base by paid API and cannot lawfully share the patient data or full model. | Seek separate permission before deployment. | Neither route is available (§§5–6). |
| A company continues pretraining without access to the original corpus. | Release the full resulting model if authorized, or obtain separate terms before deployment. | A list of new sources alone fails route B (§5). |
| A teacher produces targets from covered examples for a student served to customers. | Release the student or the complete distillation inputs and targets. | Deliberate indirect use counts (§§4–5). |
| A fork adds an independent MIT module. | Keep AICL notices and terms on the inherited protected portions. | Independent additions can retain their own terms (§3). |
| A trainer sells a checkpoint to a separate host. | The sale already triggers the trainer's duty. | The host's independent obligations remain an [open question](open-questions.md). |
