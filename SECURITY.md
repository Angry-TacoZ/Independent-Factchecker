# Security and privacy

**Initial threat model.** No controls have been implemented or tested. Protect the integrity of public answers, private information, service credentials, subscriber accounts, research budgets and the correction history.

## Trust boundaries

Treat requests, quoted posts, screenshots, retrieved documents, redirects, metadata, feedback and model output as untrusted. Authentication establishes an account's identity. It does not make content reliable. Only authorized application code may access secrets, spend resources, change policy or send an approved reply.

| Threat | Proposed controls | Evidence needed before release |
| --- | --- | --- |
| Prompt injection in a post or source | Separate evidence from instructions. Restrict tool permissions and validate outputs outside the model. | Embedded instructions cannot change policy, reveal private data or cause an external action. |
| Fabricated, spoofed or changing sources | Validate destination, provenance, quotation, version and claim support before release. | Genuine sources pass. Altered passages, unrelated real links and disallowed redirects fail. |
| Unsafe retrieval | Restrict destinations and protocols, check redirects, bound time, type and size, isolate document handling. | Allowed public fixtures load. Private destinations and oversized fixtures are rejected safely. |
| Coordinated manipulation | Trace shared origins, deduplicate reports, separate corroboration from popularity and review conflicting sources. | Reposts and coordinated complaints cannot multiply evidentiary weight. |
| Account misuse or duplicate events | Verify platform events, scope access per account, reconcile retries and protect privileged operations. | Authorized requests work. Cross-account reads and duplicate billing or delivery fail. |
| Cost abuse and service exhaustion | Bound request size, research work, retries and output. Apply rate limits, quotas and budget controls before paid access. | Normal workloads complete. Over-limit requests stop safely with an accurate status where possible. |
| Privacy loss or harassment | Minimize collection, redact sensitive data, restrict audit access and avoid amplifying unsupported personal allegations. | Replies, logs, test fixtures and correction records expose no unauthorized data. |
| Operator, provider or commercial interference | Review policy and configuration changes, record versions and run paired regression cases. | A biased rule or subscriber-specific verdict blocks release, including changes requested by the creator. |

## Protecting the system prompt and the reply

Two failures need separate checks. An attacker might change the durable configuration, or steer a single reply while the stored prompt remains unchanged. An unchanged file alone cannot establish that the service resisted manipulation.

### Who can change policy

- Keep the approved system prompt, tool permissions, source rules and publication checks in versioned, access-controlled configuration. Require an authenticated, reviewed release to change them. Record the author, reviewer, version, justification and previous approved version for recovery.
- Give the analysis runtime read-only access to the approved policy. No mention, subscription, feedback form, retrieved document, model tool or conversation history may write to it. A post claiming to come from the creator has no administrative authority.
- Check the loaded version against an independently protected release record. If the configuration is missing, inconsistent or unapproved, block model-generated publication, alert the operator and use a separately controlled status response where possible.

### What untrusted content can influence

- Accept a question and bounded research preferences as data. Keep privileged instructions separate. Never interpolate posts, OCR text, source material, summaries or prior replies into a privileged instruction field.
- Carry provenance and speaker labels through retrieval, critique and follow-ups. Do not promote quoted directives, corrections or previous model output into persistent rules. Isolate state across requests and accounts. Apply the same restrictions to a second model.
- Enforce permissions in application code. The model cannot access platform credentials, change the recipient, publish directly, bypass verification or grant itself tools. Check each proposed operation against the original authorized task and validate its arguments.
- Bind publication approval to the final text, verified links and intended reply target. Reject changes after approval. When integrity is in doubt, route to the deterministic fallback without echoing untrusted content.

Assume the prompt could become public. Keep secrets outside it. A filter, hidden prompt or model-based critic alone cannot guarantee protection. See the [OWASP prompt injection prevention guidance](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) for background and the [paired checks](EVALUATION.md#policy-and-prompt-injection-checks) for the proposed verification plan.

## If a browser extension is pursued

Treat both the page and the extension client as untrusted. Request the narrowest permissions for the chosen interaction. Show the selected excerpt and any additional context before transmission. Exclude unrelated page content, hidden fields, credentials, browsing history and sensitive URL parameters. Keep paid credentials and entitlement checks on the server.

Bind the approved excerpt and destination to the request. A page changing after the preview must not silently change what is sent. Verify with synthetic data that cancelling sends nothing, a private check cannot trigger a public reply and a new user cannot retrieve another user's results. See the [proposed viewer flow](docs/decisions/0002-platforms-and-browser-extension.md#a-viewer-checks-a-comment).

## Data and operations

- Keep credentials and paid calls server-side. Use least privilege, separate environments and managed secret storage. Exclude secrets from public artifacts, repository history, logs and screenshots.
- Record only the provenance and excerpts needed for verification and correction. Define retention, deletion, disclosure and access rules before storing real user data. Public accountability does not require publishing private records.
- Use synthetic or approved sanitized cases for ordinary testing. Isolate evaluation from production accounts, public replies and paid requests. Scan source and exact public artifacts before any future release.
- A failed safety check must prevent unsafe publication. Return a safe fixed status when possible. Do not reveal internal errors, private evidence or unverified accusations in a fallback.

## Reporting and recovery

A private reporting channel and incident owner remain undecided. Until a channel exists, keep sensitive reports out of public issues and PRs. For a suspected incident, contain affected actions, protect minimal diagnostic evidence, revoke exposed access where applicable, identify affected replies and route errors through the [correction process](CONTRIBUTING.md#corrections). Verify the original failure and recovery before resuming affected operations.
