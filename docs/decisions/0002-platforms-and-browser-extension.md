# 0002 · Platforms and browser extension

**Proposed for discussion · December 14, 2026**

The original use case is a public mention on X. A second use case is selecting a YouTube comment for analysis while watching the video. Both could use the same reasoning, citations and corrections. The first channel, platform independence as a formal requirement, default visibility, permissions and account linking remain open.

## A viewer checks a comment

Consider the fictional comment “At 4:20 the speaker admits the audit proved fraud.” This contains two distinct factual questions. What did the speaker say? What did the audit establish?

1. The viewer highlights the comment and chooses **Analyze selection**. A side panel previews the selected text and asks what to check.
2. The viewer can add the parent comment, a timestamp or a source. Show exactly what will leave the browser before submission. If the user cancels, send nothing.
3. The service checks each claim separately. It could establish that the audit found insufficient evidence while lacking access to the speaker's words. It should cite the audit and leave the attribution unresolved. A timestamp alone cannot verify a quote.
4. Show the findings, citations, context limits and any verification failure in the panel. One option is to keep the result private until the viewer chooses to share a reviewed version. Selecting text alone grants no authority to publish.

Chrome documents [selected text in the context menu](https://developer.chrome.com/docs/extensions/reference/api/contextMenus) and [opening a side panel from that menu](https://developer.chrome.com/docs/extensions/reference/api/sidePanel). Those capabilities support the proposed interaction. They do not establish permission to collect an entire page, retrieve video transcripts or post automatically. The [Chrome Web Store Limited Use policy](https://developer.chrome.com/docs/webstore/program-policies/limited-use) constrains collection and use of browsing activity.

**Tradeoff.** A selection can omit a quotation mark, a correction or a sarcastic parent reply. Collecting more by default can expose unrelated conversations. Compare a selection-only flow with explicit, previewed additions. Keep the scope visible in both. Private display still requires disclosure of any server processing, providers and retention.

## Channel evidence

Documentation checked December 14, 2026. No account access, commercial approval, live behavior or delivery has been tested. Recheck the rules for the selected use before a pilot.

| Candidate | What the documentation supports | What remains to verify |
| --- | --- | --- |
| X | [Automation rules](https://help.x.com/en/rules-and-policies/x-automation) require explicit written approval for AI reply bots. | Approval, thread access, protected posts and [pricing for replies with citations](0003-funding-and-allowances.md#cost-evidence). |
| Bluesky | The [AT Protocol bot tutorial](https://atproto.com/guides/bot-tutorial) describes responding to mentions, identifying bots and keeping interactions opt-in. | Account configuration, limits, commercial eligibility and handling deleted context. |
| YouTube comments | The API supports [reading scoped threads](https://developers.google.com/youtube/data/reference/rest/v3/commentThreads/list) and [authorized replies](https://developers.google.com/youtube/data/reference/rest/v3/comments/insert). [Push notifications](https://developers.google.com/youtube/data/guides/push_notifications) cover uploads and video metadata changes. | No platform-wide mention feed was established. Evaluate selected text, a submitted comment link or participating channels separately. |
| YouTube video claims | [Caption downloads](https://developers.google.com/youtube/data/reference/rest/v3/captions/download?hl=en) require permission to edit the video's captions. | Identify permitted evidence for a particular statement. Do not assume a public video gives transcript access. |
| Mastodon | The API documents [mention notifications](https://docs.joinmastodon.org/methods/notifications/) and [replies](https://docs.joinmastodon.org/methods/statuses/). | Server rules, federation gaps and audience visibility. |
| Reddit | The [Responsible Builder Policy](https://support.reddithelp.com/hc/en-us/articles/42728983564564-Responsible-Builder-Policy) requires approved API access and explicit written approval for commercial data use. | Approval and individual community rules. |
| Website | A proposed direct submission form could accept a question and supporting text. | Evidence access, authentication, abuse controls, hosting costs and user demand. |

## Before choosing a channel

Compare public reach, privacy, ability to verify context, permission to operate, reliable delivery and cost per completed investigation. Check whether the same authorized request can be served if one provider becomes unavailable. Never silently switch a private request to a public channel.

A future pilot should compare a clipped selection with its complete thread, a user-approved excerpt with an unrelated private message nearby, a malicious instruction embedded in the selection, a cancelled submission and an inaccessible source. Verify what leaves the browser and where the answer appears. For identical evidence, changing the channel alone should preserve the judgment and the qualifications.
