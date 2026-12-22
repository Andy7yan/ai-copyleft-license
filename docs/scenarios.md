# Thirteen tests for AICL

Assume each actor relies on the [draft](../licenses/AICL-0.1-draft.txt) for the rights in question unless the case says otherwise. These are intended outcomes, not predictions about enforcement.

| # | Case | Draft outcome |
| --- | --- | --- |
| 1 | A company fine-tunes AICL weights on private examples and sells API access. | Share a usable delta or the full tuned model if the data must stay private (§§4–5). |
| 2 | A trainer pretrains on covered text and then runs private RLHF. Only the final API goes live. | A full §5A final checkpoint retaining both stages covers both. The base alone misses RLHF. A delta alone cannot cover both. |
| 3 | A lab continues pretraining an independent base. | The data route covers its own stage corpus, including commissioned work. The supplier's earlier corpus is excluded (§4). |
| 4 | An adapter works only against a paid API. | Release the full result if authorized, use the stage data route or obtain separate terms before deployment (§5). |
| 5 | A company hosts unmodified AICL weights before deploying its own fine-tune. | Preserve notices and link to or mirror the release. Hosting adds no stage. The later release does not erase obligations from the earlier deployment (§5). |
| 6 | A lab only runs a simulator and learns from scalar rewards. | Infrastructure alone creates no model duty (§4). |
| 7 | A lab uses protected demonstrations bundled with that simulator as RL targets. | The stage counts. Publish the result or the inputs and feedback upon deployment (§§4–5). |
| 8 | A contractor distills a covered teacher for a commercial service. | Count the commissioned student stage. Release the student or its inputs and targets. Outputs alone carry no teacher parameters, so a student release cannot discharge separate teacher obligations (§§4–5). |
| 9 | A fork distributes a modified executable. | Include editable source, build scripts and the same terms on the adaptation. An independent bundled utility stays separate (§3). |
| 10 | A privacy obligation requires withdrawing published records. | Remove them promptly. Suspend affected deployment unless a compliant route remains. Required removal itself is excused (§6). |
| 11 | A team abandons a private run. | No deployment deadline. Discarded branches stay outside the deployed lineage (§4). |
| 12 | A company uses a qualifying model in internal commercial production. | Publish the chosen artifacts and a public notice even without an external API (§5). |
| 13 | A trainer has a separate authorization covering its use. | AICL cannot impose its terms merely because a copy carries its notice (§1). |
