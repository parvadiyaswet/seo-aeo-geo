# GEO: Generative Engine Optimization

Purpose: make a site's pages reachable, extractable and trustworthy enough that AI answer systems (ChatGPT search, Perplexity, Gemini, Claude, Copilot, Google AI Overviews and AI Mode) quote and cite them.

## How to read this file

GEO is a young field. Claims in this file are tagged:

- **[Documented]**: stated by the platform operator in its own docs, or reproducible by anyone (e.g. a robots.txt rule blocks a named user agent).
- **[Research]**: supported by a peer-reviewed or preprint study; the study's limits are noted.
- **[Heuristic]**: common practitioner advice drawn from observation. Plausible, not proven. Present it to users as such.

Never promise a citation outcome. AI answers are non-deterministic, personalised, and change week to week. A GEO audit improves the odds; it cannot guarantee inclusion.

## How AI engines pick and cite sources

Almost every AI search product is a retrieval-augmented system: it runs one or more searches against an index, fetches a handful of candidate pages, extracts passages, and has a language model write an answer with citations to those passages. Two consequences follow:

1. **If you are not in the retrieval index, nothing else matters.** Crawl access, indexability and classic ranking signals are the entry ticket.
2. **The model cites passages, not pages.** A page can rank yet never be cited if no single passage answers the sub-question cleanly.

| Engine | Retrieval source [Documented unless noted] | Practical implication |
|---|---|---|
| Google AI Overviews / AI Mode | Google's own Search index, crawled by Googlebot. AI Mode issues many related sub-queries ("query fan-out"). | Normal Google SEO is the prerequisite. Google says no special markup or files are needed. Opt-out is only via `nosnippet`, `data-nosnippet` or `max-snippet`, which also affect regular snippets. |
| ChatGPT search | OpenAI's own index built by OAI-SearchBot, plus third-party search partners (Bing has been a long-standing one), plus live fetches by ChatGPT-User. | Allow OAI-SearchBot. Bing indexation helps. |
| Perplexity | Own index (PerplexityBot) plus live fetches (Perplexity-User). Shows sources prominently. | Allow PerplexityBot. Freshness and clear, dated facts appear to matter [Heuristic]. |
| Microsoft Copilot | Bing index. | Bing Webmaster Tools, IndexNow, Bingbot access. |
| Gemini app | Google Search grounding. | Same as Google SEO; Google-Extended governs training/grounding use in Gemini, not Search. |
| Claude (web search) | Anthropic's search tooling plus Claude-SearchBot index and Claude-User live fetches. | Allow Claude-SearchBot and Claude-User. |

Signals that repeatedly correlate with being cited across engines [Heuristic, consistent across many practitioner studies but correlational]:

- Already ranking in the organic top 10-20 for the query or its fan-out sub-queries.
- A passage that answers the question directly in its first one or two sentences.
- Specific, verifiable facts: numbers, dates, named entities, named sources.
- Clear authorship and an identifiable organisation (entity clarity).
- Third-party corroboration: the brand is mentioned on sites the model already trusts (Wikipedia, Reddit, YouTube, review sites, trade press).
- Recency for time-sensitive queries (visible "updated" date that matches real changes).

## The Princeton GEO study (what it actually found)

[Research] Aggarwal et al., "GEO: Generative Engine Optimization", KDD 2024 (arXiv:2311.09735), from Princeton, Georgia Tech, the Allen Institute for AI and IIT Delhi.

- Built GEO-bench, about 10,000 queries across domains, and tested nine content-rewriting methods on a simulated generative engine (GPT-3.5 based), with a smaller check on Perplexity.
- Measured visibility with two metrics: position-adjusted word count of the source in the answer, and a subjective impression score.
- **Best methods**: Quotation Addition, Statistics Addition and Cite Sources. They improved visibility by roughly 30-40% relative to the unmodified page on the main metric.
- Fluency Optimization and Easy-to-Understand rewrites gave smaller but real gains.
- **Keyword stuffing did not help** and often performed at or below baseline. Classic keyword tactics do not transfer.
- Gains were **largest for lower-ranked sources**: Cite Sources raised visibility for sources at rank 5 by up to about 115%, while already top-ranked sources gained little or even lost share.
- Effectiveness varied by domain (e.g. quotations helped most in people/society and history-like topics, statistics in law/government and opinion-like topics).

Limits to state honestly: simulated engine, 2023-era models, rewrites applied to one source at a time, and visibility inside the answer rather than click-through. Treat it as directional evidence that evidence-dense, well-sourced writing is favoured, not as a precise multiplier. Figures such as "passages of 134-167 words get cited most" circulate widely but do **not** come from this paper; treat passage-length targets as heuristics.

## Checklist

Each check: what, how to verify, pass/fail, fix, severity.

### A. AI crawler access

Know the difference between bots that **train** models and bots that **retrieve for live answers**. Blocking training bots is a legitimate business choice; blocking retrieval bots removes you from that engine's answers.

| User agent | Operator | Role [Documented] |
|---|---|---|
| Googlebot | Google | Search index; also feeds AI Overviews and AI Mode |
| Google-Extended | Google | Robots token only (no separate crawler). Controls use in Gemini training and grounding. Does not affect Search or AI Overviews |
| Bingbot | Microsoft | Bing index; feeds Copilot and is used by other engines |
| GPTBot | OpenAI | Training |
| OAI-SearchBot | OpenAI | ChatGPT search index (not training) |
| ChatGPT-User | OpenAI | Fetches a page when a user's chat needs it; OpenAI says robots.txt may not apply to user-initiated fetches |
| ClaudeBot | Anthropic | Training |
| Claude-SearchBot | Anthropic | Search index for Claude's answers |
| Claude-User | Anthropic | User-initiated fetches |
| PerplexityBot | Perplexity | Perplexity's index (Perplexity says not for training) |
| Perplexity-User | Perplexity | User-initiated fetches; generally does not follow robots.txt |
| Applebot / Applebot-Extended | Apple | Applebot crawls for Siri/Spotlight; Applebot-Extended is a token to opt out of training |
| Meta-ExternalAgent | Meta | Training and AI features |
| CCBot | Common Crawl | Open dataset widely used for training |
| Bytespider | ByteDance | Training; reputation for heavy crawling |

User agent names change. Re-check each operator's bot documentation before an audit.

1. **Retrieval bots not blocked in robots.txt**
   - Verify: fetch `/robots.txt`; for each of Googlebot, Bingbot, OAI-SearchBot, Claude-SearchBot, PerplexityBot, resolve the matching group (most specific `User-agent` wins, then longest matching path rule) and test key URLs.
   - Pass: all key content paths allowed. Fail: any retrieval bot disallowed from `/` or from content sections, often via a blanket `User-agent: *` / `Disallow: /`.
   - Fix: add explicit `Allow` groups for retrieval bots; keep training-bot blocks if wanted.
   - Severity: Critical (Googlebot/Bingbot), High (others).

2. **Training-bot policy is deliberate and documented**
   - Verify: list which of GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, CCBot, Meta-ExternalAgent, Bytespider are allowed or blocked; ask the owner if it matches intent.
   - Pass: policy matches the owner's stated choice. Fail: accidental blocks or accidental allows.
   - Fix: write the policy explicitly. Example that blocks training but keeps search visibility:
     ```
     User-agent: GPTBot
     User-agent: ClaudeBot
     User-agent: Google-Extended
     User-agent: CCBot
     Disallow: /

     User-agent: OAI-SearchBot
     User-agent: Claude-SearchBot
     User-agent: PerplexityBot
     Allow: /
     ```
     Grouping several `User-agent` lines over one rule set is valid per RFC 9309.
   - Severity: Medium.

3. **CDN / WAF is not silently blocking AI bots**
   - Verify: request a key URL with each bot's user agent string (`curl -A "<UA>" -I <url>`) and compare to a browser UA; check for 403, 429, challenge pages. Check Cloudflare-style "block AI bots" toggles and managed robots.txt that prepends disallow rules.
   - Pass: 200 with real content for retrieval bots. Fail: block, challenge or empty shell. Note: some firewalls verify bots by IP, so a spoofed UA test can show false blocks; confirm in server logs.
   - Fix: allowlist verified retrieval bots by published IP ranges or the CDN's verified-bot category.
   - Severity: Critical when it affects Googlebot/Bingbot, otherwise High.

4. **Content is present without JavaScript**
   - Verify: `curl` the page (no JS) and search the HTML for the main answer text, headings and JSON-LD. Most AI crawlers other than Googlebot do not execute JavaScript [Documented for several; widely observed].
   - Pass: primary content and schema in initial HTML. Fail: content only after client-side rendering.
   - Fix: server-side rendering, static generation, or prerendering for bots.
   - Severity: High.

5. **No unintended snippet restrictions**
   - Verify: look for `nosnippet`, `max-snippet:0`, `data-nosnippet` on main content, `noindex`, or `X-Robots-Tag` headers.
   - Pass: none on pages meant to be cited. Fail: restrictive directives on key content. These also exclude content from Google AI Overviews.
   - Fix: remove or scope them to what must stay out.
   - Severity: High.

6. **Indexed in Google and Bing**
   - Verify: Search Console and Bing Webmaster Tools coverage; `site:` spot checks are only a rough signal.
   - Pass: key pages indexed in both. Fail: missing in Bing (common, and it costs Copilot and likely ChatGPT visibility).
   - Fix: submit sitemaps to both; enable IndexNow for faster Bing discovery.
   - Severity: High.

7. **Bot activity is observable**
   - Verify: server or CDN logs filtered by AI user agents; check hits, status codes and which paths they reach.
   - Pass: retrieval bots fetch key pages with 200s. Fail: no logs available, or bots hitting only errors.
   - Fix: enable log retention and a simple monthly AI-bot report.
   - Severity: Low.

### B. Passage citability (content)

Score a page by sampling its 5-10 most important passages (one H2/H3 section each).

8. **Answer-first sections**
   - Verify: read the first one or two sentences under each question-style heading.
   - Pass: they answer the heading's question directly and could stand alone as a quote. Fail: preamble ("In today's world..."), throat-clearing, or the answer buried in paragraph three.
   - Fix: move the direct answer to the top; keep elaboration below.
   - Severity: High. [Heuristic, consistent with how extractive retrieval works]

9. **Self-contained passages**
   - Verify: read a passage out of context. Does it name its subject instead of "it", "this tool", "as mentioned above"?
   - Pass: understandable alone. Fail: relies on earlier sections for meaning.
   - Fix: repeat the entity name; define terms inline. Sections of roughly 75-300 words with one idea each are a reasonable target [Heuristic].
   - Severity: Medium.

10. **Statistics and specific facts**
    - Verify: count concrete numbers, dates and named entities per key passage.
    - Pass: claims that can be quantified are quantified, with the source and date. Fail: vague claims ("many", "significantly", "industry-leading").
    - Fix: add real, sourced figures. Never invent data.
    - Severity: High. [Research: Statistics Addition]

11. **Quotations from identifiable experts**
    - Verify: look for attributed quotes (name, role, organisation).
    - Pass: at least one relevant, attributed quote on substantive pages. Fail: none, or anonymous "experts say".
    - Fix: add quotes from real named people (staff experts count); never fabricate.
    - Severity: Medium. [Research: Quotation Addition]

12. **Sources cited**
    - Verify: outbound links to primary sources (studies, official docs, standards, government data) next to the claims they support.
    - Pass: key factual claims are linked to primary sources. Fail: unsourced claims, or only links to the site's own pages.
    - Fix: cite primary sources inline.
    - Severity: High. [Research: Cite Sources, largest gain for lower-ranked pages]

13. **Original information**
    - Verify: does the page contain anything not available elsewhere: first-party data, tests, case results, pricing, proprietary definitions?
    - Pass: at least one unique, citable asset. Fail: rewritten consensus.
    - Fix: publish original data, benchmarks or worked examples. Models need a reason to cite you rather than the source you paraphrased.
    - Severity: Medium. [Heuristic]

14. **Extractable structure**
    - Verify: comparisons in HTML `<table>`, steps in `<ol>`, definitions in a sentence of the form "X is a Y that Z".
    - Pass: structured data presented as real HTML structure. Fail: comparisons in images, steps in prose blobs.
    - Fix: convert to semantic tables and lists.
    - Severity: Medium.

15. **Visible freshness**
    - Verify: published and updated dates on page and in `Article` schema (`datePublished`, `dateModified`); check that updates reflect real edits.
    - Pass: accurate dates; time-sensitive stats less than about 12 months old. Fail: no dates, or a bumped date with stale content.
    - Fix: real review cycles; show the date near the title.
    - Severity: Medium.

16. **Authorship and trust signals**
    - Verify: named author with bio and credentials, About and contact pages, editorial policy where relevant.
    - Pass: present and consistent. Fail: anonymous content on YMYL topics.
    - Fix: see the E-E-A-T reference.
    - Severity: High for health, finance, legal; Medium otherwise.

### C. Structured data for entity clarity

Schema does not guarantee citations; its main role is making entities unambiguous [Heuristic for AI engines; Documented for Google rich results].

17. **Organization (or Person) schema with sameAs**
    - Verify: JSON-LD on the home page with `name`, `url`, `logo`, and `sameAs` linking to Wikipedia, Wikidata, LinkedIn, YouTube, Crunchbase and other official profiles. Validate with the Schema.org validator and Google's Rich Results Test.
    - Pass: valid, matches visible facts, `sameAs` points to real profiles. Fail: missing, invalid, or contradicting the page.
    - Fix: add one consistent Organization node and reference it by `@id` across the site.
    - Severity: Medium.

18. **Page-type schema in server HTML**
    - Verify: `Article`/`BlogPosting` with `author` and dates, `Product`, `LocalBusiness`, `SoftwareApplication` as appropriate, present in the non-JS HTML.
    - Pass: valid and matching visible content. Fail: missing, JS-injected only, or describing content not on the page.
    - Fix: render JSON-LD server-side.
    - Severity: Medium.

### D. llms.txt

What it is: a proposed convention (llmstxt.org, 2024) for a Markdown file at `/llms.txt` that summarises a site and links to LLM-friendly pages, optionally with `/llms-full.txt` holding full text.

Honest status [Documented]: Google has said publicly that it does not use llms.txt for Search or AI Overviews, and no major AI search engine has confirmed using it as a retrieval or ranking input. Server-log studies have found few or no fetches by the main AI crawlers. It is useful mainly for developer documentation consumed by coding agents and IDE tools.

19. **llms.txt treated as optional**
    - Verify: fetch `/llms.txt`. If present, check it is valid Markdown (H1 name, short blockquote summary, sections of links with one-line descriptions) and that links resolve.
    - Pass: absent (fine) or present and accurate. Fail: present but broken, stale, or contradicting the site.
    - Fix: low priority. Recommend it mainly for docs-heavy or developer-facing sites. Never present it as a ranking or citation lever.
    - Severity: Low.

### E. Brand and entity presence off-site

AI answers lean on third-party sources, especially for "best X" and comparison prompts [Heuristic, strongly and repeatedly observed]. Unlinked brand mentions appear to matter, not just backlinks.

20. **Knowledge-base entities**
    - Verify: search Wikidata for the brand; check for a Wikipedia article and whether it is accurate; check the Google Knowledge Panel.
    - Pass: Wikidata item exists with correct official website and identifiers; Wikipedia article if the brand meets notability. Fail: missing or wrong facts.
    - Fix: create or correct the Wikidata item with references. Do not write your own Wikipedia article (conflict-of-interest rules); get independent coverage first and request edits on talk pages.
    - Severity: Medium.

21. **Community presence (Reddit, forums, Q&A)**
    - Verify: search Reddit and niche forums for the brand and for the category questions it should appear in.
    - Pass: genuine mentions in relevant threads. Fail: absent where competitors are discussed.
    - Fix: real participation by identified staff, helpful answers, AMAs. Astroturfing violates platform rules and gets removed.
    - Severity: Medium.

22. **Video presence**
    - Verify: YouTube search for brand and category queries; check titles, descriptions, chapters and transcripts.
    - Pass: brand has explanatory videos with accurate transcripts. Fail: none.
    - Fix: publish videos that answer category questions; add chapters and correct captions.
    - Severity: Low to Medium.

23. **Review and listing sites**
    - Verify: G2, Capterra, Trustpilot, Yelp, TripAdvisor, Google reviews, industry directories, whichever fit the vertical.
    - Pass: listed with current details and recent reviews. Fail: missing, stale or inconsistent facts.
    - Fix: claim listings, align facts (name, pricing, features), ask real customers for reviews.
    - Severity: Medium.

24. **Consistent facts everywhere**
    - Verify: compare founding year, headquarters, pricing, product names and key claims across site, schema, LinkedIn, Wikidata, directories.
    - Pass: consistent. Fail: conflicts (a frequent source of wrong AI answers).
    - Fix: one fact sheet, propagated to all profiles.
    - Severity: High.

### F. Platform-specific tips

- **Google AI Overviews / AI Mode**: classic SEO first. Cover the sub-questions a fan-out would generate (who, cost, vs, alternatives, how-to) on the page or in linked cluster pages. Google says no special optimisation is needed beyond helpful content [Documented].
- **ChatGPT search**: allow OAI-SearchBot; make sure you are in Bing; keep facts current. For product queries, accurate product data (price, availability) in schema and feeds helps [Heuristic].
- **Perplexity**: favours recent, clearly dated, fact-dense pages and community sources [Heuristic].
- **Copilot**: Bing Webmaster Tools, IndexNow, Bing-friendly technical health [Documented that Copilot uses Bing].
- **Claude**: allow Claude-SearchBot and Claude-User; clean server-rendered HTML.
- **Gemini**: Google Search grounding; Google-Extended only governs training/grounding use outside Search.

### G. Measuring AI visibility manually

There is no Search Console for most AI engines. Google reports AI Overviews and AI Mode traffic inside normal Search Console totals without separating it. Third-party trackers exist; their numbers are samples, not ground truth.

25. **Prompt set exists**
    - Build 20-50 prompts real buyers would ask, split into: brand ("what is <brand>"), category ("best <category> for <use case>"), comparison ("<brand> vs <competitor>"), problem ("how do I <job>"), and local where relevant.
    - Pass: documented, stable set. Fail: ad-hoc spot checks.
    - Severity: Medium.

26. **Citation log**
    - Run each prompt on each engine in a logged-out or clean session, same region, at a fixed cadence (monthly). Record date, engine, prompt, whether the brand is mentioned, whether the site is cited (URL), position in the answer, competitors cited, sentiment, and factual errors.
    - Run each prompt 2-3 times; answers vary between runs. Report rates (e.g. "cited in 7 of 30 runs") not single results.
    - Pass: log exists with a baseline. Fail: no baseline to compare against.
    - Severity: Medium.

27. **Referral analytics**
    - Verify: analytics segment for referrers such as chatgpt.com, perplexity.ai, copilot.microsoft.com, gemini.google.com, claude.ai. Some AI traffic arrives with no referrer and shows as direct.
    - Pass: segment configured and reviewed. Fail: not tracked.
    - Severity: Low.

### H. Fixing wrong AI answers

1. Record the exact wrong statement, engine, prompt and date; note any sources it cites.
2. Find where it came from: the cited pages, outdated pages on your own site, old press, directories, Wikipedia/Wikidata, forum threads.
3. Fix the source of truth on your site: a clear, dated, self-contained statement of the correct fact (e.g. a pricing or facts page), consistent schema.
4. Correct third-party sources: update listings, request corrections from publishers, edit Wikidata with references, propose Wikipedia edits on talk pages.
5. Use the engine's feedback controls (thumbs down, "report") on the wrong answer.
6. Re-test on the logged schedule. Expect weeks for retrieval-based engines and much longer for knowledge baked into model training.

Severity of a materially wrong answer about pricing, safety, legal status or availability: High.

## GEO score rubric (0-100)

Score each category 0-100 from the checks above, then weight. Weights reflect what is a hard prerequisite (access) versus what is evidence-backed (citability) versus what is plausible but less proven (llms.txt).

| Category | Weight | Checks | Basis |
|---|---|---|---|
| AI crawler access and indexability | 25% | 1-7 | Documented: blocked or unindexed means invisible |
| Passage citability | 30% | 8-14 | Research plus extraction mechanics |
| Trust and freshness (authorship, dates, sources) | 15% | 15-16, 12 | Documented quality guidance, heuristic for AI |
| Off-site brand and entity presence | 20% | 20-24 | Heuristic, strongly observed |
| Structured data and entity markup | 8% | 17-18 | Documented for Google; heuristic for AI |
| llms.txt and agent-friendly extras | 2% | 19 | Speculative |

Category scoring: Critical fail caps the category at 30; each High fail subtracts 20; Medium 10; Low 5; floor 0.

Gating: if a Critical access check fails (retrieval bots or Googlebot/Bingbot blocked, content invisible without JS), report the overall score but cap it at 40 and list the blocker first.

Bands: 85-100 strong; 70-84 good, targeted gaps; 50-69 fair, several structural gaps; below 50 weak, start with access and citability.

The score measures readiness, not measured visibility. Always pair it with the citation log from section G.
