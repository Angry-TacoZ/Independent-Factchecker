# Decision register and handoff

Phase 1 · December 14, 2026

## First question for the next discussion

**How should a subscriber's research allowance change when a request ends in a technical failure, a verified partial response or a completed investigation with insufficient evidence?**

Leave all three outcomes open. The proposed starting point is to waive technical failures and count completed investigations even when inconclusive. Use the [same investigation under six different outcomes](0003-funding-and-allowances.md#first-discussion) to compare policies. A response can be required even when no charge is appropriate. This proposal authorizes no billing behavior.

## Direction already agreed

- Protect the constitution with explicit justification, documented consequences, independent review and permanent amendment history.
- Analyze explicit and implicit meaning. Distinguish reasonable interpretations, observed effects and established intent. Scrutinize the requester and operator equally.
- Provide independent judgments when requested and supported. Explain assumptions, evidence, limitations and what could change the conclusion.
- Require traceable sources. Prevent publication of invented links and real citations that misrepresent their sources.
- Provide a response whenever delivery is possible. Use a deterministic backup independent of model availability and distinguish failed verification from completed inconclusive research.
- Protect standing instructions against unauthorized changes and constrain prompt injection from posts, sources and follow-ups.

## Questions still open

Take these one at a time. The sequence after the allowance discussion is flexible.

| Area | Decision to make |
| --- | --- |
| Interpretation | When intent is ambiguous, how far should the bot go in weighing plausible motives without an explicit request? When should it stop at contextual implications? |
| Conversation scope | How much thread history should be examined, and when should the bot request missing context? How should source constraints be presented? |
| Evidence | What is adequate support by claim type and risk? How should inaccessible, changing, translated or conflicting sources be handled? |
| Review | Who qualifies as an independent reviewer for amendments and difficult cases? How should unresolved disagreements be settled? |
| Transparency and corrections | Which prompts, changes, evidence records and evaluations should be public? Where can someone appeal, and how quickly should corrections be delivered? |
| Security and privacy | Who may authorize policy releases? Which controls protect configuration, audit records and personal data? What are the retention and incident reporting policies? |
| Reliability | What are acceptable response times, retry limits, outage notices and escalation paths when delivery is impossible? |
| Evaluation | Which reference cases, reviewers, repetitions, costs and thresholds will support a release decision? |
| Model eligibility | Which tests must a candidate pass, which failures disqualify it, and how much evidence is enough? |
| Initial model choice | Which eligible model or combination of models, if any, fits the research, review, privacy and operating constraints? |
| Model upgrades | What warrants reevaluation, what improvement justifies switching, and what would trigger a rollback? |
| Funding | What financial goal should guide the [funding options](0003-funding-and-allowances.md#funding-options)? Who may request research and who may read it? |
| Channels | Should the service work independently of X? Which [channel](0002-platforms-and-browser-extension.md#channel-evidence) should be piloted first? |
| Browser extension | Should [selected-comment checks](0002-platforms-and-browser-extension.md#a-viewer-checks-a-comment) be private by default? What context may be sent, retained or shared? |
| Product | What name, license, account eligibility, pricing and usage limits make sense? |
| Implementation | Which stack, retrieval sources, validation method, identity system, hosting and payment providers fit the approved scope? No selection yet. |

## Initial assumptions and risks

- X was the original use case. Bluesky and checking selected YouTube comments are also of interest. No launch order has been chosen. Access, thread visibility and reliable delivery have yet to be established.
- The service may have only fragments of a conversation. Missing context can alter apparent tone, intent or audience reaction. State coverage explicitly.
- Direct sources may be wrong and separate publishers can share one origin. Automated checks can miss misleading context. Independent reviewers may share a model's biases.
- A deterministic fallback can communicate known status. It cannot recover missing facts or compensate for every system outage. Any retained finding must still pass verification.
- Prompt isolation and restricted permissions reduce risk. A model can still produce a biased answer without changing stored policy. Check both behavior and configuration.
- Public accountability can conflict with privacy and source retention. Recurring costs may exceed subscriptions. Neither risk justifies weakening analytical standards.

## Architecture decision records

All three records are discussion drafts. No technical decision has been accepted.

- [0001 · Model eligibility, selection and upgrades](0001-model-eligibility.md)
- [0002 · Platforms and browser extension](0002-platforms-and-browser-extension.md)
- [0003 · Funding and research allowances](0003-funding-and-allowances.md)

Add future records in numbered Markdown files here and link them from this register.

Record the date, status, question, constraints, options and tradeoffs, evidence, decision owner, review, consequences and reconsideration triggers. Start as **Proposed**. Mark **Accepted**, **Rejected** or **Superseded** only with supporting evidence. Link replacements and preserve earlier decisions. Use the [constitutional process](../../CONTRIBUTING.md#constitutional-amendments) for changes to principles.
