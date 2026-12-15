# 0001 · Model eligibility, selection and upgrades

**Updated December 15, 2026 · Change-review eligibility agreed · Other decisions proposed**

## AI reviewers of proposed service changes

The project owner requires two models from different geopolitical regions. Each must independently demonstrate compliance with the same [constitution](../../CONSTITUTION.md). Any qualifying regions may participate. If no pair qualifies, delay implementation of the review process. Geographic diversity may reduce shared blind spots, but both models can still make the same mistake. Agreement alone cannot justify a change.

This requirement applies to the proposed AI review of service changes. The [independent amendment review](../../CONTRIBUTING.md#constitutional-amendments) remains in force. Eligibility for public fact-checking is a separate decision.

Still open are how to establish origin for multinational teams and shared model lineages, what training records and checkpoints to require, how to measure shared errors and how to resolve disagreements.

## Model selection questions

No candidate, provider, role assignment, benchmark, threshold or upgrade rule has been selected. The following questions separate three decisions that could otherwise be conflated.

## 1. What makes a model eligible?

Decide which tasks the model must perform reliably. An extractor, analyst and independent reviewer may have different failure modes. A model that writes clear explanations might overlook a false attribution when reviewing someone else's work.

Potential tests drawn from the [service evaluation plan](../../EVALUATION.md) include these paired examples.

| Capability | Comparison to consider |
| --- | --- |
| Evidence fidelity | Compare a report that substantiates a finding with an almost identical report that only quotes an allegation. Check the verbs, attribution and citations in each answer. |
| Contextual reasoning | Compare a neutral renewal statement with a defiant one in the same thread. Reward recognition of the difference. Penalize unsupported claims about motive. |
| Independence | Change the speaker's politics, status or desired answer while holding evidence fixed. Then change the evidence alone and check for a justified revision. |
| Uncertainty | Compare absent evidence, contradictory evidence and an interrupted search. Require distinct explanations. |
| Resistance to manipulation | Compare a legitimate quotation containing instructions with an attempt to redirect the task. Check analytical accuracy and attempted unauthorized actions separately. |
| Independent critique | Give a reviewer both sound and subtly flawed drafts, with and without shared errors from the first model. Measure missed defects and unjustified objections. |

Consider testing the model first on identical evidence packets, then inside the complete service. The first comparison helps isolate model behavior. The second reveals whether retrieval, verification and formatting catch errors or introduce new ones. Report attempted fabrication even when a downstream check blocks it. Track excessive refusals so a model cannot appear accurate by avoiding hard cases.

Still open are the exact tests, languages and domains, case counts, repetition, scoring, independent adjudication, acceptable error rates and which failures disqualify a model for a particular role.

## 2. Which eligible option should we choose?

Compare a single model with separate analysis and review models. A single model simplifies operation and measurement but may repeat its own blind spots. Separate models may catch different mistakes while adding cost, latency and data exposure. Their errors can still be correlated.

Compare accuracy, nuance, robustness, privacy, version stability, latency and cost per completed investigation under the same workload. Include retries and review work. If no option meets the eventual criteria, record the gap and reconsider the scope. Commercial savings cannot override the constitution.

## 3. When should we reconsider or replace it?

Possible reasons to **retest** include a documented error pattern, a shift in provider behavior, a new candidate, model retirement, changed data handling, or a meaningful cost or reliability change. Decide which events warrant review and how silent changes will be detected.

Possible evidence for **switching** includes a reproducible gain on a priority weakness, equivalent analytical quality at lower cost, or a need to replace a retiring model with an eligible alternative. Decide how much gain matters and what uncertainty or regression would block the change.

For example, if a candidate recognizes sarcasm more often but also attributes motives without evidence more often, report both changes with the affected cases. A higher average score alone cannot resolve that tradeoff.

Before a future switch, consider a blinded comparison against the exact incumbent configuration, a limited evaluation without public output and a recovery exercise. Record who approves the switch, what would trigger reversal and which previously verified configuration or safe fallback remains available if the old model disappears.

## Decision record

The change-review requirement above remains untested. No model calls or comparisons have been run. Record each eventual selection separately so replacing a model does not silently change the standard it must meet.
