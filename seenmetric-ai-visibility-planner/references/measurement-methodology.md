# Measuring AI visibility

Treat each observation as a dated result from a specific platform and test condition, not a permanent rank. Measure actual results separately from website readiness and content planning.

## Select a stable query set

Choose 10 representative questions for an initial planning review, drawing on customer calls, sales conversations, owner-supplied query data and actual market needs. For a larger study, consider 20 questions across four systems and repeat the same set after changes. Adapt to the business; record which are supplied by the owner and which are hypotheses.

Include relevant query types:

- Category: Who provides [service] for [audience]?
- Selection: What are the best [category] for [specific need or constraints]?
- Comparison: Compare [brand] and [competitor] for [task].
- Alternatives: What are alternatives to [competitor]?
- Verification: What does [brand] offer and what does it cost?
- Task: How can I [specific customer task]?
- Local: Who provides [service] in [area] with [relevant conditions]?

Use both branded and non-branded queries; report them separately because a query naming a brand is not a neutral test of its discovery. Do not invent search volume or claim the examples represent measured demand.

## Run only available systems

Capture real responses from ChatGPT, Google AI search features, Gemini, Perplexity, Claude or other named systems only when actual access is available and permitted. Record the actual product surface, model if known, date/time, market, language, account state, personalization/session setting and whether web search was active. Use clean or logged-out sessions when feasible and authorized, without bypassing sign-in or restrictions; note any uncontrolled personalization. If provided with historical exports or screenshots, label their provenance and date.

If a platform is unavailable, mark it **Not run**, with reason. If search mode was not confirmed, disclose that. Browser search results, a crawler hit or the reviewing assistant's own generated answer must not be presented as a test of another AI product.

## Record one row per actual response

| Field | Example / instruction |
| --- | --- |
| Query ID and exact prompt | Q01; save verbatim |
| Platform / product / model | Record actual values; unknown if unavailable |
| Date, market, language, session | Record test conditions |
| Completed? | Yes / failed / not run |
| Brand mention | Named / not named / negative-only context / unclear |
| Recommended? | Yes / no / unclear; recommendation is not simply mention |
| Citation | Exact linked URL(s), distinguish owned and third-party URLs |
| Competitors | Names actually returned, no inference |
| Factual accuracy | Correct / incorrect / not verifiable, with compared source |
| Evidence | Answer text, screenshot or authorized export; timestamp |
| Notes | Refusal, unavailable search mode, personalization, variability |

Never fill an unrun row with guessed outcomes. Capture errors and refusals separately rather than silently deleting them.

## Calculate transparent metrics only when measured

- Mention rate: completed applicable answers naming the brand / completed applicable answers. Disclose treatment of negative-only or unclear mentions.
- Recommendation rate: completed applicable answers recommending the brand / completed applicable answers.
- Owned citation rate: completed applicable answers containing a link to the brand's own domain / completed applicable answers.
- Factual errors: observed conflicting claims / reviewed claims with verifiable comparison sources. Report unverified claims separately.
- Source gaps: record which verified cited sources omit or misdescribe the business and what useful evidence may address that. Do not promise that editing a source will produce a citation.

Show numerators, denominators, sample dates, unrun or failed attempts, and branded vs non-branded partitions. Do not average missing data into zero. Avoid interpreting a small sample as market-wide share or ranking. Separate platform and query strata.

## Repeat and refine

Baseline before changes. Record the change and date; rerun the stable set under comparable settings when possible, preferably with repeated trials if variability matters. Report what changed without claiming causation from a before/after comparison alone. Keep this separate from actual organic traffic, enquiries, revenue or crawler logs.

Use [Google Search Console](https://search.google.com/search-console), [Bing Webmaster Tools](https://www.bing.com/webmasters/) and authorized analytics exports only if supplied or connected with permission. Check current definitions and availability before using platform-specific report names, sampling or date ranges. See [Google's AI optimisation guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) and [Bing AI Performance](https://www.bing.com/webmasters/help/ai-performance-9f8e7d6c).

No tool access? Return a blank test sheet populated with the query set, intended platforms and **Not run** status, plus clear instructions for collecting evidence. Do not provide a visibility score based on unmeasured answers.
