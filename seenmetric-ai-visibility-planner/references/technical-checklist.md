# Technical readiness checklist

Record each check as observed, not verified, or not applicable. Use specific evidence, URL and date. A sampled review is not a full crawl or a verified index audit.

## Access and discovery

| Check | What to inspect | Limits and response |
| --- | --- | --- |
| Public URL access | Representative URL status, redirects, login/cookie barriers and error pages | If status or response headers are unavailable, record only visible behavior. |
| Preferred URL | Canonical tag, duplicates, www/non-www or locale variants | A canonical is a signal, not proof of Google's selected canonical. |
| Indexability | Robots meta, X-Robots-Tag when available, robots.txt, sitemap | A noindex directive is not equivalent to a crawl block. A sitemap does not ensure indexing. Verify actual status with authorized Search Console/Bing data if supplied. |
| Internal discovery | Navigation and crawlable links to important commercial pages | Do not infer site-wide orphan status without full crawl data. |
| Rendering | Compare initial HTML and rendered view if possible. Check that core business facts are not hidden or only in images. | JavaScript is not inherently problematic; flag observed missing or delayed content. |
| Structure | Clear title, H1, meaningful headings, link text, useful accessible content | Avoid speculative ranking scores. |
| Structured data | Supported markup matching visible content, validated if tools permit | No special AI ranking guarantee. Do not invent markup or facts. |
| Mobile | Inspect common customer paths and readability on mobile when available | A visual form is not proof that submission works. No real submissions. |

## Search, user-directed fetching and training controls

Check current provider docs before giving platform-specific advice. Treat search discovery, user-directed fetching, training and non-search grounding as distinct. Do not recommend blanket access for all crawlers or alter owner preferences.

| Provider | Search discovery | Other controls |
| --- | --- | --- |
| OpenAI | OAI-SearchBot | GPTBot relates to model training. ChatGPT-User relates to user-directed access; it does not control Search inclusion. |
| Google | Googlebot and applicable Search controls | Google-Extended is a robots.txt product token, not a separate crawler. It controls training and non-Search grounding, not ordinary Google Search inclusion or ranking. Review Search generative AI controls separately where available. |
| Bing | Bingbot | Check Microsoft documentation and owner-facing settings before advising on other uses. |
| Perplexity | PerplexityBot surfaces and links websites in search; it is not a foundation-model training crawler | Perplexity-User relates to user-directed fetching; consult current provider documentation. |
| Other providers | Verify current official docs for each named agent | Do not infer function from a bot name. |

Inspect relevant user-agent rules and path-specific blocks, including wildcard rules; if possible, examine authorized log evidence and WAF/CDN behavior. A successful HTTP request by the assistant or a crawler log entry is not proof that a provider can or will cite the page. Verify verified bot identity using provider-published methods where available rather than trusting user-agent strings alone.

## Official sources

- Google: [Optimising for generative AI features on Google Search](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
- Google: [Generative AI controls](https://developers.google.com/search/docs/fundamentals/gen-ai-controls)
- Google: [How Google-Extended works](https://developers.google.com/crawling/docs/google-extended)
- Google: [JavaScript SEO basics](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics)
- OpenAI: [Overview of crawlers](https://developers.openai.com/api/docs/bots)
- Perplexity: [Perplexity crawlers](https://docs.perplexity.ai/docs/resources/perplexity-crawlers)
- Bing: [IndexNow](https://www.bing.com/indexnow/getstarted)

IndexNow is a change notification mechanism for participating engines, not an indexing or citation guarantee. Do not submit URLs or change robots directives without explicit permission. If a platform's documentation or a tool is unavailable, mark the specific check not verified.
