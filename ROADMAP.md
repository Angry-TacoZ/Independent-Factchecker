# Development roadmap

Only Phase 1 is authorized. Later phases and exit criteria are proposals. Each phase needs evidence of completion and a separate decision to proceed.

| Phase | Scope | Proposed evidence for completion |
| --- | --- | --- |
| 1. Foundation | Document the mission, boundaries, protections, review process and open questions. | All requested documents and PR checklist exist, internal links resolve, decisions are distinguishable from proposals and no executable service or dependencies were added. |
| 2. Reference cases | Agree on scope and create a reviewed offline benchmark after authorization. | Every [evaluation category](EVALUATION.md) has expected outcomes and failure criteria. Reviewers record disagreements. Define [model eligibility and upgrade criteria](docs/decisions/0001-model-eligibility.md), metrics, repetition counts and thresholds before candidate runs. |
| 3. Offline analysis | Compare candidate approaches on fixed evidence without external posting. | Every material claim can be traced to supporting passages or is withheld. Compare per-case results with the reference, including reversals and ambiguity. Resolve all critical failures. |
| 4. Retrieval and validation | Test controlled retrieval, independent critique, final citations and corrections. | Demonstrate accepted and rejected examples for every citation challenge. Trace a corrected premise to every affected conclusion. Report coverage, cost and latency. |
| 5. Security and reliability | Exercise permissions, untrusted inputs, isolated state and service failures in a controlled environment. | Demonstrate allowed and denied policy changes, safe handling of injection, accurate non-model responses for each failure and recovery without duplicate delivery. |
| 6. Limited platform pilot | After explicit approval and platform access, validate mentions, context, replies and corrections with consenting testers. | Reconcile each accepted request with a confirmed reply or documented delivery failure. Verify isolation, correction visibility, abuse controls and incident recovery. Resolve unexplained losses before expansion. |
| 7. Subscription and public readiness | Decide allowance rules and assess commercial independence, costs and release controls. | Verify charge outcomes against approved examples, equal standards on matched paid and unpaid requests, budget limits and independent review. Require a separate public release decision. |

## Current stop point

Stop after the foundation. Resume with the [open product questions](docs/decisions/README.md). No later phase, public posting, paid service or deployment is authorized by this roadmap.
