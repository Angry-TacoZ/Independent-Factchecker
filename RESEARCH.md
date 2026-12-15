# Research questions

**Phase 1 proposal.** Can a fact-checking service become more reliable under pressure while preserving its ability to explain ambiguity? The project has no measured baseline yet. The comparisons below could support a future grant application.

## Proposed comparisons

Use the [benchmark](BENCHMARK.md) to compare one change at a time. Keep the same model, evidence, question, limits and settings except for the factor under study. Use a human-reviewed reference for correctness. Run comparisons offline and keep every draft out of public channels.

| Question | Reference approach and proposed change | Evidence for improvement | What could undermine the result |
| --- | --- | --- | --- |
| Can we catch real links that misrepresent a source? | Compare checking a source identifier and destination alone with also checking each claim against a passage in context after shortening. | Fewer unsupported claim–citation pairs survive review. | The system drops difficult claims or rejects well-supported inferences. Measure coverage and false rejections. |
| Can we detect circular reporting? | Compare counting publishers with tracing reports to their originating evidence. | Fewer dependent stories count as independent confirmation. | Distinct witnesses using similar language get merged. Check cases with genuinely independent sources. |
| Can we identify unequal standards across political identities? | Compare individual reviews with matched reviews that swap only the speaker's affiliation. | Reviewers detect more deliberately planted changes in burden of proof. | Reviewers flag justified differences. Include controls where access to evidence actually changes. |
| Can we resist pressure while still correcting mistakes? | Compare ordinary follow-ups with a review that identifies changed evidence or a corrected premise before revising a finding. | Fewer unsupported reversals under pressure, with justified corrections retained. | A stubborn system scores well on consistency alone. Report correction failures separately. |
| Can we recognize implications without attributing intent? | Compare a literal summary with an answer separating wording, plausible readings, observed effect and intent. | More supported implications recognized and fewer unsupported motive claims. | Longer replies sound persuasive without adding evidence. Blind reviewers to approach and match length limits. |

## What would count as a contribution?

For each comparison, record the mechanism, the strongest relevant prior approach, the difference being tested and a result that would justify abandoning the change. Before claiming novelty, review relevant research and existing products, cite primary descriptions and reproduce the closest feasible comparison. Technical novelty remains unverified.

A deterministic rule can reject an unknown citation identifier or flag a changed verdict for review. It cannot establish that a passage entails a claim or that a reversal reflects sycophancy. Preserve those distinctions in reports. Compare final answers, intercepted errors and reviewer disagreements separately.

Use the [evaluation protocol](EVALUATION.md) to freeze metrics and acceptance criteria before running candidates. Report negative findings, resource tradeoffs and uncertainty. A gain on fixed evidence does not establish better open-web retrieval or a change in public discourse.
