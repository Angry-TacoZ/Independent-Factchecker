# Development roadmap

Only Phase 1 is authorized. Later phases and exit criteria are proposals. Each phase needs evidence of completion and a separate decision to proceed.

| Phase | Scope | Proposed evidence for completion |
| --- | --- | --- |
| 1. Foundation | Document the mission, boundaries, protections, review process and open questions. | All requested documents and PR checklist exist, internal links resolve, decisions are distinguishable from proposals and no executable service or dependencies were added. |
| 2. Reference cases | Agree on scope and create a reviewed offline benchmark after authorization. | Every [evaluation category](EVALUATION.md) has expected outcomes and failure criteria. Reviewers record disagreements. Define [model eligibility and upgrade criteria](docs/decisions/0001-model-eligibility.md), metrics, repetition counts and thresholds before candidate runs. |
| 3. Offline analysis | Compare candidate approaches on fixed evidence without external posting. | Every material claim can be traced to supporting passages or is withheld. Compare per-case results with the reference, including reversals and ambiguity. Resolve all critical failures. |
| 4. Retrieval and validation | Test controlled retrieval, independent critique, final citations and corrections. | Demonstrate accepted and rejected examples for every citation challenge. Trace a corrected premise to every affected conclusion. Report coverage, cost and latency. |
| 5. Security and reliability | Exercise permissions, untrusted inputs, isolated state and service failures in a controlled environment. | Demonstrate allowed and denied policy changes, safe handling of injection, accurate non-model responses for each failure and recovery without duplicate delivery. |
| 6. Limited channel pilot | After explicit approval and any required access, test the [selected channel](docs/decisions/0002-platforms-and-browser-extension.md) with consenting users. | Verify submission scope, intended audience, delivery, isolation, corrections, abuse controls and recovery. Reconcile every accepted request and resolve unexplained losses before expansion. |
| 7. Funding and public readiness | Assess the [chosen funding approach](docs/decisions/0003-funding-and-allowances.md), independence, costs and release controls. | Verify applicable charge outcomes against approved examples, equal standards on matched requests, budget limits and independent review. Require a separate public release decision. |

## Longer-term possibilities

After a successful pilot, a broadcaster or debate organizer could invite speakers to agree in advance to address disputed claims during a moderated discussion. A moderator could show the source, invite clarification or counterevidence and revisit the assessment if the evidence changes. When verification takes longer than the debate allows, publish a follow-up instead of rushing a verdict.

Public addresses and legislative or judicial hearings are longer-term possibilities. Each setting would require its own review of access, privacy and procedural rules. The proposal gives governments no power to compel a response or direct findings. No partnership or institutional adoption is confirmed.

The founder hopes to remain involved and build an independent organization that could employ others to maintain the service. Its legal structure and funding mix remain open. The [financial objective](docs/decisions/0003-funding-and-allowances.md#financial-objective) and [independence rules](docs/decisions/0003-funding-and-allowances.md#funding-independence) apply regardless of who operates or funds it.

### Claim selection and coverage

An impartial assessment of each selected claim cannot establish that selection was impartial. A moderator could submit only one speaker's claims even when others made equally checkable statements.

For moderated discussions, debates and institutional proceedings, define selection criteria in advance, such as public importance, checkability and available evidence. Apply them consistently regardless of affiliation, funding or speaker status. Review whether comparable claims would be selected if the speakers traded places. Verifiable errors may legitimately differ in number. Avoid quotas for checks or findings.

Where appropriate, record who nominated and who selected each claim by role, why it was chosen and which claims were deferred or excluded. Publish the selection method and coverage limits where privacy and access rules permit. Explain gaps such as missing transcripts, unavailable sources or time constraints. Avoid inferring a speaker's overall accuracy from selected claims. Selection for coverage does not alter the [response duty for accepted requests](CONSTITUTION.md).

## Current stop point

The [Mozilla Fellowship Letter of Intent](GRANT_READINESS.md#mozilla-fellowship) was submitted on December 15, 2026. The benchmark and reader record remain proposals. No benchmark has run and no prototype is available.

Stop after the foundation. Resume with the [open product questions](docs/decisions/README.md). No later phase, public posting, paid service or deployment is authorized by this roadmap.
