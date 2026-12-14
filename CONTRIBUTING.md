# Contributing

Phase 1 covers documentation only. Check the [decision register](docs/decisions/README.md) before proposing work. Keep changes focused and identify affected callers, evidence rules, user-visible behavior and risks.

## Review process

1. State the problem, evidence and expected result. Explain which assumptions remain open. Compare alternatives when proposing an architectural choice.
2. Use the [pull request template](.github/pull_request_template.md) for every change. Address each item with evidence or a specific explanation of why it does not apply. Include documentation-only changes in this review.
3. Check documentation links and consistency. For behavioral changes, follow [EVALUATION.md](EVALUATION.md) and [SECURITY.md](SECURITY.md). Preserve safe reproduction evidence. Distinguish simulated, local and live results.
4. Request Codex code review and resolve findings against the current head. Confirm completed review and CI in their owning systems. Identify checks that were never run. A requested review or checked box alone cannot establish a pass.
5. Block any material compromise of the [constitution](CONSTITUTION.md), including a result preferred by the owner. Record the concern, evidence, remedy and recheck. Escalate unresolved disagreements for independent review. Obtain explicit approval for merging.

## Constitutional amendments

Propose the exact old and new text, justification, alternatives, likely consequences, affected cases and potential misuse. Identify what becomes easier to get wrong and how reviewers could detect it.

Obtain independent review from someone other than the author and preserve the findings, responses and final decision. The reviewer eligibility and dispute process remain open. Author preference cannot resolve a blocking integrity issue.

For each approved amendment, append a dated entry to the [permanent history](CONSTITUTION.md#amendment-history) linking the proposal, prior text, review evidence, rationale, consequences and approval. Preserve superseded records. Architecture decisions cannot silently amend this constitution.

## Corrections

For a disputed public answer, identify the exact claim and version, the supporting evidence and the proposed correction. Accept relevant counterevidence regardless of who submits it. Reassess dependent claims under the original standard and document whether the evidence changed or the earlier reasoning was flawed.

Publish a linked correction for material mistakes, preserve a privacy-safe record of the change and make unresolved challenges visible where appropriate. Include the original failure in regression evaluation when it can be safely reproduced. The submission channel and response times remain open.
