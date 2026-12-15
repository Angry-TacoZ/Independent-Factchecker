# Grant readiness

**December 15, 2026 · Mozilla Letter of Intent submitted.** The project has a governance framework and research specifications. No prototype, measured baseline, committed partner or funding award exists.

## Public benefit

A correction posted in a public discussion can reach people who never ask a question. Readers should be able to follow a citation to the relevant passage, see where interpretation begins and challenge the answer, including when it favors the person who requested the check. [Public findings and corrections](TRANSPARENCY.md#from-reply-to-evidence) would remain free.

Educators could use fictional cases to teach source verification. Newsrooms and independent developers could reuse the [evaluation methods](EVALUATION.md) and [publishable examples](BENCHMARK.md#sharing-evaluation-data) without subscribing to the hosted service.

## Research objective

A reader can follow a genuine citation and still be misled when a summary omits uncertainty or counts several articles as independent investigations. The proposed work asks whether checking each claim against its source in context and tracing shared origins can reduce those errors without suppressing reasonable interpretation. A second objective is to let readers inspect and challenge the result. The first comparison could use fixed evidence without any social network access.

## Deliverables and evidence

| Proposed milestone | What a reviewer could inspect | Completion check |
| --- | --- | --- |
| Establish the reference | [Research comparisons](RESEARCH.md), prior-work review and [benchmark design](BENCHMARK.md) | Freeze case mix, reference judgments, review procedure, repeat counts and thresholds before comparing outputs. Document unresolved disagreements. |
| Measure the baseline and candidate | Versioned results, matched cases, failure examples and cost records | A reviewer can reproduce the comparison on safe inputs and inspect regressions, omissions and blocked errors. Include unfavorable results. |
| Demonstrate accountability | [Evidence and correction record](TRANSPARENCY.md) for a fictional claim | A reader can trace a conclusion to its source and follow a challenge through revision. An unauthorized viewer cannot open private material. |
| Pilot one permitted channel | Access evidence, controlled request logs, delivery outcomes and recovery checks | Reconcile every request, including throttled and failed ones. Report cost and response time by outcome. No expansion until failures are understood. |
| Assess public benefit | Reader-task results and a comparison with an ordinary answer containing links | Measure how often readers identify unsupported claims and shared sources. Report sample size, selection limits and uncertainty. Do not equate views or request volume with improved understanding. |

These are candidate deliverables for the [roadmap](ROADMAP.md). Dates, staffing, budget, targets and implementation require later decisions. A funder may support a research question but cannot select a verdict, demand preferential coverage, suppress adverse findings or prevent corrections. Reject conflicting conditions. Distinguish research grants from public pool purchases and document how each grant would be disclosed before acceptance.

## Funding leads to screen

The following checks concern published program information on December 15, 2026. Verify the exact call again before relying on any deadline, applicant type or benefit. No funding is assumed in the operating budget.

| Route | Evidence and next check |
| --- | --- |
| US small-business research | [NSF 26-510](https://www.nsf.gov/funding/opportunities/small-business-innovation-research-small-business-technology/nsf26-510/solicitation) lists a Phase I ceiling of $305,000 and a March 4, 2027 full-proposal deadline. A Project Pitch and official invitation precede a Phase I proposal. Check [company, investigator and partnership requirements](https://seedfund.nsf.gov/solicitation-eligibility/), current intake and technical fit before planning around a deadline. A routine integration does not demonstrate research novelty. |
| Journalism and fact-checking | The [IFCN March 2025 application guide](https://www.poynter.org/wp-content/uploads/2025/03/How-to-Apply-for-a-GFCF-Grant-March-2025.docx.pdf) described a signatory endorsement route for non-signatories. It is historical evidence only. Find a current call and verify track record, geography, editorial requirements and whether a technology partner can apply. |
| Civic and media funding | [Mozilla's Human-Scale AI call](https://www.mozillafoundation.org/en/what-we-do/grantmaking/incubator/human-scale-ai/) listed November 20, 2026, already past. Monitor future calls. [Knight's local news work](https://knightfoundation.org/articles/feature/localnews/) is a lead for a genuine newsroom use case. No matching open award has been established. |
| Service credits | Compare [AWS Activate](https://aws.amazon.com/startups/credits/), [Google Cloud](https://cloud.google.com/startup/benefits) and [Microsoft for Startups](https://learn.microsoft.com/en-us/azure/signups/overview). Verify stage, company status, referrals, eligible services, expiry, previous credits and uncovered costs. Record credits separately from cash and model costs after expiry. Keep provider selection open. |

### Mozilla Fellowship

Mozilla acknowledged receipt of the Letter of Intent for the [2027–28 Fellowship](https://www.mozillafoundation.org/en/what-we-do/grantmaking/fellowship/2027-call-for-applications/) on December 15, 2026. A full application requires an invitation. No invitation, endorsement or funding is implied.

James accepts the [open licensing requirement](https://assets.mofoprod.net/network/documents/PUBLIC_2027_2028_Fellowship_RFP-3.pdf) if selected. Agree specific licenses with Mozilla for code and non-confidential materials created during the fellowship. The [fellowship outputs](https://www.mozillafoundation.org/en/what-we-do/grantmaking/fellowship/2027-call-for-applications/faqs/) must be independently usable without purchasing the hosted service. No license has been applied to the repository.

### Proposed fellowship schedule

This schedule assumes a prototype and reviewed reference cases are available at the start. Reassess readiness against the [roadmap](ROADMAP.md) first. If either is missing, finish that work before comparing models and defer the public pilot as needed.

| Quarter | Proposed work and evidence |
| --- | --- |
| 1 | Compare models on the same cases. Report citation errors, political role reversals, constitutional failures, manipulation attempts and inference costs. |
| 2 | If access, security and reliability checks pass, pilot one channel with consenting participants, including those without strong political affiliations. Compare independent accuracy assessments with [reader feedback](EVALUATION.md#reader-feedback). |
| 3 | Check reviewer agreements and disagreements against source evidence. Publish preliminary findings and assess whether another channel is feasible. Document changes and retest affected cases. |
| 4 | Release open code, research findings and reusable evaluation materials after privacy review. Publish a cost model and a plan for sustaining access without granting funders editorial control. |

For the third-quarter comparison, record each review before revealing the others. Verify each claim against the original passages in context, trace shared sources and compare findings with [independent reference judgments](BENCHMARK.md#what-reviewers-receive). Reviewer consensus can never replace source verification. Report individual errors separately from mistakes reviewers make together. Assess correlated errors across cases without assuming a shared cause from one example. Where evidence permits multiple interpretations or cannot resolve a dispute, record it as unresolved without assigning an error by vote.

### Applicant and partner checks

Compare an eligible business applicant, an eligible newsroom or research partner, and a qualifying fiscal sponsor against a specific call. Verify who controls funds, owns work, handles data, publishes results and bears reporting obligations. Do not choose a legal structure solely from this shortlist. [Open Collective Foundation announced dissolution effective December 31, 2024](https://opencollective.com/foundation/updates/announcement-we-are-dissolving-open-collective-foundation-at-the-end-of-this-year). [HCB limits new groups to teen-led organizations](https://help.hcb.hackclub.com/en/articles/15409923-who-can-apply-for-fiscal-sponsorship). Neither is a general sponsorship route for this project.

A newsroom could help select realistic, publishable examples. A research group could independently review paired cases. Before naming either, confirm consent, duties, conflicts, data rights and the right to publish negative results. No outreach has occurred.

## Risks and cost evidence

- **Access and rate limits.** Compare [channel requirements](docs/decisions/0002-platforms-and-browser-extension.md#channel-evidence). For a future pilot, bound retries, honor provider limits, account for duplicate events and preserve accurate delivery status. Use an offline demonstration if access is unavailable and label it accordingly.
- **Bias and evidence quality.** Show source inclusion and exclusion reasons, conflicting passages, political reversals and failed verification examples. A trusted publisher can still make an unsupported claim. Measure both false acceptance and unnecessary rejection.
- **Public access and sustainability.** Compare [funding options](docs/decisions/0003-funding-and-allowances.md#funding-options) against who benefits, who pays and how access survives grant expiry. Test whether equal inputs receive equal scrutiny across funding arrangements. Unlimited free hosted access, specific licenses and partner distribution remain undecided.

For a fixed period, total retrieval, platform, model, verification, retry, delivery and allocated operating costs once. Include unsuccessful attempts. Divide by unique accepted requests for cost per request and by delivered completed investigations for cost per completed result. Report both counts, the treatment of partial responses, latency distribution and zero denominators. Keep measured expenses separate from [posting cost scenarios](docs/decisions/0003-funding-and-allowances.md#cost-evidence). Add staff hours, rates and indirect expenses for a proposal budget without double counting.

## Before any further submission

Select a specific solicitation. Record its official terms, closing time and timezone, registration lead times, eligible applicant, allowed expenses, match requirements, data and publication obligations, reviewer criteria and evidence gaps. Obtain approval for the scope, budget, external representations and submission. If eligibility or independence remains unresolved, do not represent the project as ready to apply.
