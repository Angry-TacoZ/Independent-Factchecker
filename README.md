# Independent fact-checking service

**Phase 1 · Documentation only · Working title**

When five articles repeat the same allegation, readers can mistake repetition for independent confirmation. This project proposes an AI fact-checker that follows claims back to their sources, explains what the evidence supports and shows readers how to challenge its findings.

Someone could mention the service on X or Bluesky, or select a YouTube comment in a browser. These [ways to request a check](docs/decisions/0002-platforms-and-browser-extension.md) are under consideration. Everyone reading a public discussion could [inspect the evidence and request corrections](TRANSPARENCY.md) for free. Private checks would stay private. Under the [funding policy](docs/decisions/0003-funding-and-allowances.md), payment buys research capacity and gives no editorial control.

There is no running bot, integration, evaluation suite or deployment. No model, stack, hosting service, payment provider or final name has been selected. Implementation requires separate approval.

## What readers can examine today

- **Who can change the rules?** The [amendment procedure](CONTRIBUTING.md#constitutional-amendments) requires independent review even for changes proposed by the founder. The [AI reviewer criteria](docs/decisions/0001-model-eligibility.md#ai-reviewers-of-proposed-service-changes) address shared blind spots.
- **How would we know it works?** The [benchmark proposal](BENCHMARK.md#evaluation-groups) combines controlled comparisons, authorized real discussions and private blind tests. The [evaluation plan](EVALUATION.md#reader-feedback) distinguishes verified accuracy, perceived accuracy, perceived fairness and agreement with the conclusion.
- **What comes next?** The [roadmap](ROADMAP.md) describes the work before a pilot. The [proposed fellowship schedule](GRANT_READINESS.md#proposed-fellowship-schedule) explains what funding could enable.

## What a useful answer looks like

Consider a fictional reply to a boycott call. “I just renewed for another year. Nobody tells me what to buy.”

- **Explicit meaning** — The author reports renewing and objects to pressure. The post alone cannot verify the purchase.
- **Implication** — In this context, announcing the renewal can reasonably read as defiance. The wording alone cannot establish a position on every issue behind the boycott.
- **Independent judgment** — A reader has grounds to perceive defiance. A claim that the author deliberately sought clicks would need further evidence. Apply the same scrutiny to the reader's wording.
- **Evidence** — A real response would cite the post and relevant surrounding exchange. Any external factual claim needs its own support.

Every accepted request should get a response. If verification breaks, a deterministic fallback must explain what failed without inventing an answer. A completed investigation can legitimately find the evidence inconclusive.

## Where to start

| Document | Purpose |
| --- | --- |
| [Constitution](CONSTITUTION.md) | Binding principles, corrections and protected amendments |
| [Architecture](ARCHITECTURE.md) | Proposed responsibilities, evidence flow and failure handling |
| [Evaluation](EVALUATION.md) | How to test accuracy, nuance, consistency and resistance to pressure |
| [Research questions](RESEARCH.md) | Proposed comparisons and what could undermine the results |
| [Benchmark specification](BENCHMARK.md) | Proposed case mix and checks for all seven constitutional sections |
| [Reader transparency](TRANSPARENCY.md) | How a reader could inspect evidence and challenge a finding |
| [Grant readiness](GRANT_READINESS.md) | Candidate deliverables, funding leads and evidence still needed |
| [Security](SECURITY.md) | Threats, trust boundaries and safeguards |
| [Roadmap](ROADMAP.md) | Proposed phases, evidence for completion and current stop point |
| [Decision register and handoff](docs/decisions/README.md) | Agreed direction, risks and the next question |
| [Contributing](CONTRIBUTING.md) | Review standards and blocking findings |
| [Agent guidance](AGENTS.md) | Instructions for coding agents |
| [Pull request checklist](.github/pull_request_template.md) | Required technical and analytical review |

The policies describe intended safeguards. Their effectiveness remains untested.
