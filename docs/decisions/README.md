# Decision register and handoff

Phase 1 · Updated December 15, 2026

## First question for the next discussion

**When intent is ambiguous, should the service weigh possible motives by default or only when asked?**

## Direction already agreed

- Require [two AI reviewers of proposed service changes](0001-model-eligibility.md#ai-reviewers-of-proposed-service-changes) from different geopolitical regions. Each must independently demonstrate constitutional compliance, even if qualification delays implementation.
- Prioritize public benefit. [Revenue](0003-funding-and-allowances.md#financial-objective) should cover API costs and the operator's oversight time.
- If selected for the [Mozilla Fellowship](../../GRANT_READINESS.md#mozilla-fellowship), release fellowship-created code and non-confidential materials under open licenses agreed with Mozilla. Specific licenses remain open.
- Follow the agreed [financial reporting](0003-funding-and-allowances.md#financial-reporting), [commercial independence](0003-funding-and-allowances.md#commercial-independence) and [customer access](0003-funding-and-allowances.md#customer-access-and-pricing) policies in items 13–42.
- Apply [funding independence](0003-funding-and-allowances.md#funding-independence) to all purchasers. Political affiliation does not affect eligibility. Payment buys research capacity only.
- Allow [organizational purchases](0003-funding-and-allowances.md#organizational-purchases) for members, the shared public pool or both.
- Combine daily per-user limits with a [dynamic public budget](0003-funding-and-allowances.md#public-credit-distribution).
- Publish [public pool contributions](0003-funding-and-allowances.md#funding-transparency) by organization, amount and date. Show rolling 12-month and lifetime shares together. Keep ordinary purchases private.
- [Update the register](0003-funding-and-allowances.md#register-updates) immediately on payment confirmation. Automatically recalculate affected shares and tiers after refunds, reversals and rolling-window changes.
- [Disclose the funding relationship in the answer](0003-funding-and-allowances.md#disclosure-in-the-answer) for current and former contributors indefinitely. Identify their status regardless of the outcome.
- Accept uncapped public contributions, [flag concentration at 10%, 25% and 50%](0003-funding-and-allowances.md#funding-concentration-and-reserves) and maintain independent reserves against the loss of any one contributor. Every funding disclosure must state that contributors have no editorial control.
- If usage is metered, follow the [approved allowance policy](0003-funding-and-allowances.md#allowance-policy). Completed inconclusive research counts. Technical failures and corrections are free.
- Protect the constitution with explicit justification, documented consequences, independent review and permanent amendment history.
- Analyze explicit and implicit meaning. Distinguish reasonable interpretations, observed effects and established intent. Scrutinize the requester and operator equally.
- Provide independent judgments when requested and supported. Explain assumptions, evidence, limitations and what could change the conclusion.
- Require traceable sources. Prevent publication of invented links and real citations that misrepresent their sources.
- Provide a response whenever delivery is possible. Use a deterministic backup independent of model availability and distinguish failed verification from completed inconclusive research.
- Protect standing instructions against unauthorized changes and constrain prompt injection from posts, sources and follow-ups.

## Questions still open

Take these one at a time. The sequence is flexible.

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
| Funding | Which [funding options](0003-funding-and-allowances.md#funding-options) are sustainable at measured costs? |
| Grants | Which [research funding route](../../GRANT_READINESS.md) fits the project and its disclosure requirements? |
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

Record 0001 includes the agreed eligibility requirement for AI reviewers of service changes. Record 0003 contains the agreed funding and customer policies, exploratory directions and deferred decisions. Model and technology choices remain open.

- [0001 · Model eligibility, selection and upgrades](0001-model-eligibility.md)
- [0002 · Platforms and browser extension](0002-platforms-and-browser-extension.md)
- [0003 · Funding and research allowances](0003-funding-and-allowances.md)

Add future records in numbered Markdown files here and link them from this register.

Record the date, status, question, constraints, options and tradeoffs, evidence, decision owner, review, consequences and reconsideration triggers. Start as **Proposed**. Mark **Accepted**, **Rejected** or **Superseded** only with supporting evidence. Link replacements and preserve earlier decisions. Use the [constitutional process](../../CONTRIBUTING.md#constitutional-amendments) for changes to principles.
