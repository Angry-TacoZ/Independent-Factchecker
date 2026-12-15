# Independent fact-checking service

**Phase 1 · Documentation only · Working title**

The proposed service will help people examine claims and arguments in public discussions. Someone could mention the service on X or Bluesky, or select a YouTube comment in a browser, to ask what the evidence supports. These [ways to request a check](docs/decisions/0002-platforms-and-browser-extension.md) are under consideration. The [funding and access policies](docs/decisions/0003-funding-and-allowances.md) provide for free public findings and private subscriber checks. Pricing remains open. Payment can never buy a favorable answer.

There is no running bot, integration, evaluation suite or deployment. No model, stack, hosting service, payment provider or final name has been selected. Implementation requires separate approval.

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
