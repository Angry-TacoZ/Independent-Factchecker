# Proposed architecture

**Design for discussion.** These are responsibilities and information boundaries. They can live in one application or several. No runtime, model, vendor or storage layout has been chosen.

## Responsibilities

| Responsibility | Input and output | Boundary |
| --- | --- | --- |
| Social platform integration | Mention and available thread → attributed, time-ordered request. Approved reply → delivery receipt | Preserve quotes and speaker boundaries. Only this adapter may post. |
| Identity and subscription authorization | Account and entitlement → access decision and research limits | Keep identity, billing records and subscriber tier out of analytical instructions. |
| Claim extraction | Request and context → questions, speakers, explicit claims, possible implications, source constraints | Separate quoted claims from the requester's own assertions. |
| Evidence retrieval | Research questions → retrieved documents, provenance and coverage status | Record failures separately from completed searches with no matches. |
| Source evaluation | Documents → relevant passages, origin relationships, limitations and conflicts | Evaluate each source for the specific claim. Group dependent reports. |
| Analytical reasoning | Questions and evidence → findings, alternatives, dependencies and uncertainty | Explain independent judgments. Avoid inferring intent from effect alone. |
| Independent critique and validation | Evidence and draft findings → challenges, failed checks and supported revisions | Test the strongest material objections and reverse roles. Cannot waive a citation failure. |
| Response generation | Reviewed findings → proposed wording and evidence identifiers | Cannot invent destinations, approve wording or publish. |
| Citation verification | Final claims and identifiers → support decisions and verified links | Check the exact wording readers will receive, including quoted text and context. |
| Usage and cost management | Budget, work performed and outcome → resource accounting | Enforce bounds. Apply the allowance policy if metered. No influence over conclusions. |
| Audit logging | Stage events → restricted record of versions, evidence, decisions and delivery | Minimize sensitive data. Separate identifiers from analysis where possible. |
| Corrections and feedback | Report, original finding and new evidence → reassessment and linked update | Reapply the normal checks. Complaint volume cannot determine truth. |
| Evaluation and regression testing | Versioned cases and candidate configuration → comparison with reference results | Keep test runs isolated from public posting and billing. |

## Requests from different channels

The [browser extension proposal](docs/decisions/0002-platforms-and-browser-extension.md) would let a viewer submit selected text without granting authority to post. Keep the source of the claim separate from the authorized destination of the answer. A public comment can be the subject of a private request. Preserve that boundary in follow-ups, delivery retries, logs and corrections.

The public mention flow below illustrates one channel. A browser request could use the same evidence checks, with an explicit submission instead of a mention and a result displayed in the panel instead of a public reply. Track the [research outcome, delivery and allowance decision](docs/decisions/0003-funding-and-allowances.md#allowance-policy) separately for either flow.

## From mention to reply

The proposed release process supplies a verified, read-only policy version to each request. Public inputs cannot set that version or change permissions. Separate the authority to change policy from the authority to process a mention. See [system prompt protection](SECURITY.md#protecting-the-system-prompt-and-the-reply).

1. **Receive.** Validate the platform event, identify duplicates and record delivery state. Check access and limits. If a request cannot proceed, use an accurate status response where a reply is permitted.
2. **Frame.** Preserve the question, quoted post, follow-ups and speaker attribution. Mark missing context. Split compound claims and identify what would support or refute each. A constraint such as “use only this document” limits the answer's scope.
3. **Investigate.** Fetch permitted evidence through a controlled retrieval boundary. Assign identifiers to material actually retrieved. Record source, publisher, date, retrieval time, final destination, document version where available, passage location and relevant context. Map derivative reporting to its origins.
4. **Assess.** For each finding, record the precise proposition, evidence for and against, relationship to each passage, assumptions, uncertainty and dependencies. Distinguish an author's assertion from independent corroboration. Explain any inference beyond the sources.
5. **Challenge.** Independently compare the evidence with the stated premises and conclusion. Check for omitted context, stronger alternative explanations, pressure to agree and inconsistent standards. A second model might repeat the same error. The form of independent review is open.
6. **Compose and verify.** Generate a draft using evidence identifiers. After assessing the claim, check the subject against the full public contribution history and include any [required disclosure](docs/decisions/0003-funding-and-allowances.md#disclosure-in-the-answer) in the final wording, including shortened replies. Resolve links from the verified source records. Validate each citation against the final claim and recheck meaning after shortening or splitting the reply. A user-supplied URL must pass the same checks. Keep only approved text and links.
7. **Deliver.** The platform adapter checks that the exact text, links and reply target match the approved response or a permitted deterministic fallback. Track the receipt and avoid duplicate replies after ambiguous delivery failures. Record actual work and outcome separately. A fallback notice alone never consumes a credit.

Changes to a premise, quotation or source invalidate dependent judgments. Recheck affected text before delivery. If a later correction changes a published finding, link the corrected version to the original, identify the error and notify affected readers where the platform permits.

## What the citation check must catch

The proposed [reader evidence record](TRANSPARENCY.md) connects each published finding to its verified passages, public explanation and correction history. Generate it from the same approved evidence as the reply. Keep restricted audit data separate.

Consider a fictional audit that says “We could not establish whether funds were diverted.” A verified link to that audit supports a report of uncertainty. It cannot support “the audit cleared the officials” or “the audit proved diversion.” Either conclusion and downstream claims relying on it must be withheld or revised.

Programmatic checks can reject unknown source identifiers, broken destinations and mismatched quotes. Establishing whether a passage supports a conclusion in context requires substantive review. A working link alone cannot pass both checks.

## Deterministic fallback

Select a prewritten response using observed stage outcomes, without calling a model. Insert only approved fields and previously validated, self-contained findings. Never quote raw errors, untrusted links, speculative explanations or unchecked drafts. If independence of a partial finding is uncertain, use a status message alone.

| Observed outcome | Permitted response or action |
| --- | --- |
| Search completed, evidence insufficient | Identify what was checked and what remains unresolved. Include supported context where available. |
| Search interrupted or source inaccessible | Identify the coverage gap. Do not report that no evidence exists. |
| Model unavailable or timed out | Explain the interruption. Preserve any separately verified material that still stands. |
| Citation fails | Exclude the affected claim, link and dependent reasoning. Explain the verification limit. |
| Independent review unavailable or failed | Withhold unvalidated analysis. Report that review could not be completed or that the draft failed a check, as applicable. |
| Several stages fail or state is unknown | Use a minimal accurate notice such as “We couldn't complete this check. No verified conclusion is available.” |
| Delivery fails | Keep the approved response pending. Reconcile uncertain delivery before bounded retries. Record unresolved delivery rather than claiming success. |

The goal is a response for every accepted request. A platform outage, deleted post or loss of posting access can prevent delivery. Response generation and confirmed delivery are distinct outcomes. Retry timing, escalation and reconciliation of uncertain receipts remain open.

## Provider independence

Keep platform, retrieval, model, payment and storage adapters replaceable. Express findings and checks in service-owned terms. Do not let a provider's confidence score, citation format or error message define the analytical standard. Reevaluate changes to providers, prompts, retrieval or output formatting against the same [evaluation plan](EVALUATION.md).
