# GEO: Generative Engine Optimization

Purpose: make a site's pages reachable, easy to quote, and trustworthy enough that AI answer systems (ChatGPT search, Perplexity, Gemini, Claude, Microsoft Copilot, Google AI Overviews and AI Mode) quote and cite them.

Plain-English glossary (used throughout this file):

- **Crawler / bot / user agent**: a program that downloads web pages. Each one announces a name (its "user agent"), such as `GPTBot`.
- **robots.txt**: a text file at `https://yoursite.com/robots.txt` that tells crawlers what they may download. It is a request, not a lock: well-behaved crawlers follow it.
- **Training vs retrieval**: a *training* bot collects pages to teach a future AI model. A *retrieval* (search) bot collects pages so an AI can quote and link them in today's answers. You can block one and allow the other.
- **Grounding**: when an AI looks up web pages at the moment it answers, so the answer is based on ("grounded in") real sources.
- **Snippet**: the short text a search engine shows from your page.
- **Citation**: a link or source name the AI shows next to its answer.

## How to read this file

GEO is a young field. Claims in this file are tagged:

- **[Documented]**: stated by the platform operator in its own docs, or reproducible by anyone (e.g. a robots.txt rule blocks a named user agent). A [source] link is given next to key claims.
- **[Research]**: supported by a peer-reviewed or preprint study; the study's limits are noted.
- **[Heuristic]**: common practitioner advice drawn from observation. Plausible, not proven. Every number in a heuristic is a **(rule of thumb)**, not a platform requirement. Present it to users as such.

Never promise a citation outcome. AI answers are non-deterministic (the same question can get a different answer each time), personalised, and change week to week. A GEO audit improves the odds; it cannot guarantee inclusion.

Crawler names, settings and dates in this file were checked on 2026-12-12. They change often. Re-check the operator pages listed under "Sources" before each audit.

## How AI engines pick and cite sources

Almost every AI search product works the same way: it runs one or more searches against an index, fetches a handful of candidate pages, pulls out passages, and has a language model write an answer with citations to those passages. Two consequences follow:

1. **If you are not in the retrieval index, nothing else matters.** Crawl access, indexing and classic ranking signals are the entry ticket.
2. **The model cites passages, not pages.** A page can rank yet never be cited if no single passage answers the sub-question cleanly.

| Engine | Where it gets pages | Practical implication |
|---|---|---|
| Google AI Overviews / AI Mode | Google's own Search index, crawled by Googlebot. AI Mode runs many related sub-searches at once ("query fan-out") [Documented] [source](https://developers.google.com/search/docs/appearance/ai-features) | Normal Google SEO is the prerequisite. A page must be indexed and eligible to show a snippet. Google says no special files, markup or Markdown are needed [Documented] [source](https://developers.google.com/search/docs/appearance/ai-features). Controls: a Search Console setting, `nosnippet`/`max-snippet`, `noindex` (see check 5). |
| ChatGPT search | OpenAI's index built by OAI-SearchBot; live page visits by ChatGPT-User [Documented] [source](https://developers.openai.com/api/docs/bots). OpenAI also uses third-party search providers; which ones is not fully documented. | Allow OAI-SearchBot. Being indexed in Bing is widely believed to help [Heuristic]. |
| Perplexity | Own index (PerplexityBot) plus live fetches (Perplexity-User) [Documented] [source](https://docs.perplexity.ai/guides/bots) | Allow PerplexityBot. Fresh, clearly dated facts appear to matter [Heuristic]. |
| Microsoft Copilot and Bing AI answers | Bing index (Bingbot) [Documented] [source](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview) | Bing Webmaster Tools, IndexNow, Bingbot access. |
| Gemini app | Google Search index used for grounding [Documented] [source](https://developers.google.com/crawling/docs/google-extended) | Same as Google SEO. The Google-Extended token controls use in Gemini training and Gemini-app grounding, not Search. |
| Claude (web search) | Claude-SearchBot index plus Claude-User live fetches [Documented] [source](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) | Allow Claude-SearchBot and Claude-User. |
| Meta AI | Meta-WebIndexer for AI search citations; Meta-ExternalFetcher for user-requested fetches [Documented] [source](https://developers.facebook.com/docs/sharing/webmasters/web-crawlers/) | Allow Meta-WebIndexer if you want Meta AI to cite and link you. |

Signals that repeatedly correlate with being cited across engines [Heuristic: consistent across many practitioner studies, but correlation, not proof]:

- Already ranking in the organic top 10-20 for the query or its fan-out sub-queries (rule of thumb).
- A passage that answers the question directly in its first one or two sentences.
- Specific, checkable facts: numbers, dates, named things, named sources.
- Clear authorship and an identifiable organisation ("entity clarity": the AI can tell exactly who you are).
- Third-party mentions: the brand is mentioned on sites the model already trusts (Wikipedia, Reddit, YouTube, review sites, trade press).
- Recency for time-sensitive queries (a visible "updated" date that matches real changes).

Google's own advice for AI features [Documented] [source](https://developers.google.com/search/docs/appearance/ai-features): follow normal SEO; write original, non-commodity content with a first-hand or expert view; keep facts accurate; keep pages crawlable with clear headings; keep Merchant Center feeds and Google Business Profile up to date. Google warns that mass-producing pages for every query variation to target AI answers can break its scaled content abuse policy.

## The Princeton GEO study (what it actually found)

[Research] Aggarwal, Murahari, Rajpurohit, Kalyan, Narasimhan and Deshpande, "GEO: Generative Engine Optimization", KDD 2024 (arXiv:2311.09735), from Princeton, Georgia Tech, the Allen Institute for AI and IIT Delhi [source](https://arxiv.org/abs/2311.09735).

- Built GEO-bench: 10,000 queries (8,000 train / 1,000 validation / 1,000 test) across many topics, and tested nine content-rewriting methods on a simulated generative engine built on gpt-3.5-turbo using the top 5 Google results per query, plus a smaller test on Perplexity.ai [source](https://arxiv.org/html/2311.09735v3).
- Measured visibility two ways: "position-adjusted word count" (how many words of the answer come from your source, weighted toward the top of the answer) and a "subjective impression" score judged by a model.
- **Best methods**: Cite Sources, Quotation Addition and Statistics Addition. They improved visibility by about 30-40% on position-adjusted word count and about 15-30% on subjective impression, relative to the unmodified page. The abstract's headline is "up to 40%".
- Fluency Optimization and Easy-to-Understand rewrites gave smaller but real gains. The best pair was Fluency Optimization plus Statistics Addition (more than 5.5% better than any single method, on a 200-query subset).
- **Keyword stuffing did not help**: it scored below the unmodified baseline on the main metric (17.8 vs 19.5), and about 10% below baseline on Perplexity. Classic keyword tactics do not transfer.
- Gains were **largest for lower-ranked sources**: Cite Sources raised visibility for the source at rank 5 by 115.1%, while the rank-1 source **lost** 30.3% (Quotation Addition: +99.7% / -22.9%; Statistics Addition: +97.9% / -20.6%).
- On Perplexity.ai, Quotation Addition gave about a 22% gain on position-adjusted word count, and Statistics Addition about 37% on subjective impression.
- Effectiveness varied by topic (for example, quotations helped most for people/society, explanation and history topics; statistics for law/government and opinion topics).

Limits to state honestly: simulated engine, 2023-era models, rewrites applied to one source at a time, and "visibility inside the answer" rather than clicks or sales. Treat it as directional evidence that evidence-dense, well-sourced writing is favoured, not as a precise multiplier. Figures such as "passages of 134-167 words get cited most" circulate widely but do **not** come from this paper; treat passage-length targets as rules of thumb.

## Checklist

Each check: what, how to verify, pass/fail, fix, severity. Every High or Critical check has a "How to fix, step by step" block.

### A. AI crawler access

Know the difference between bots that **train** models and bots that **retrieve for live answers**. Blocking training bots is a legitimate business choice; blocking retrieval bots removes you from that engine's answers.

| User agent (robots.txt token) | Operator | Role [Documented] | Follows robots.txt? |
|---|---|---|---|
| Googlebot | Google | Search index; also feeds AI Overviews and AI Mode [source](https://developers.google.com/search/docs/appearance/ai-features) | Yes |
| Google-Extended | Google | A robots.txt token only: "Google-Extended doesn't have a separate HTTP request user agent string" [source](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers). Controls use for training Gemini models and for grounding in the Gemini app and Grounding with Google Search on Vertex AI. Does **not** affect Search inclusion, ranking, AI Overviews or AI Mode [source](https://developers.google.com/crawling/docs/google-extended) | Yes (token) |
| GoogleOther | Google | Generic crawler for non-Search uses such as research crawls; blocking it does not affect Search [source](https://developers.google.com/search/docs/fundamentals/gen-ai-controls) | Yes |
| Bingbot | Microsoft | Bing index; feeds Copilot and Bing AI answers. AI training and grounding are set by separate preferences, not by blocking Bingbot (see check 2) [source](https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/) | Yes |
| GPTBot | OpenAI | Collects content that may be used to train OpenAI's foundation models [source](https://developers.openai.com/api/docs/bots) | Yes |
| OAI-SearchBot | OpenAI | Surfaces sites in ChatGPT search. Sites that block it are not shown in ChatGPT search answers (they may still appear as a plain navigational link). Changes take about 24 hours [source](https://developers.openai.com/api/docs/bots) | Yes |
| ChatGPT-User | OpenAI | Visits a page when a ChatGPT user or Custom GPT asks for it. Not used for automatic crawling and not used to decide search eligibility. OpenAI: "robots.txt rules may not apply" [source](https://developers.openai.com/api/docs/bots) | Not reliably |
| OAI-AdsBot | OpenAI | Checks landing pages submitted as ChatGPT ads; not used for training [source](https://developers.openai.com/api/docs/bots) | Not stated |
| ClaudeBot | Anthropic | Collects content that may be used to train Anthropic's models [source](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) | Yes |
| Claude-SearchBot | Anthropic | Indexes pages to improve Claude's search results [source](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) | Yes |
| Claude-User | Anthropic | Fetches a page when a Claude user's question needs it [source](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) | Yes (Anthropic says its bots honour robots.txt) |
| PerplexityBot | Perplexity | Surfaces and links sites in Perplexity results; "not used to crawl content for AI foundation models" [source](https://docs.perplexity.ai/guides/bots) | Yes |
| Perplexity-User | Perplexity | User-initiated fetches; "generally ignores robots.txt rules" [source](https://docs.perplexity.ai/guides/bots) | Generally no |
| Applebot | Apple | Powers Siri, Spotlight and Safari search; its data may also be used to train Apple's models unless you block Applebot-Extended [source](https://support.apple.com/en-us/119829) | Yes |
| Applebot-Extended | Apple | A token only ("does not crawl webpages"). Blocking it opts out of training Apple's foundation models; pages can still appear in Apple search results [source](https://support.apple.com/en-us/119829) | Yes (token) |
| meta-externalagent | Meta | Crawls for training AI models or improving products [source](https://developers.facebook.com/docs/sharing/webmasters/web-crawlers/) | Yes |
| meta-webindexer | Meta | Indexes content so Meta AI can cite and link it [source](https://developers.facebook.com/docs/sharing/webmasters/web-crawlers/) | Yes |
| meta-externalfetcher | Meta | User-requested fetches for AI features; may bypass robots.txt [source](https://developers.facebook.com/docs/sharing/webmasters/web-crawlers/) | Not reliably |
| CCBot | Common Crawl | Builds an open web archive that many AI companies use for training; IP list at `https://index.commoncrawl.org/ccbot.json` [source](https://commoncrawl.org/ccbot) | Yes (blocking via robots.txt is the documented method) |
| Bytespider | ByteDance | Widely reported as a training crawler; we found no operator documentation, so treat its behaviour as unverified | Unverified |

New in late 2026 [Documented]: a shared robots.txt token, `__usage_ai-training`, for saying "do not train AI on this content", proposed in an IETF Internet-Draft (not yet a standard) [source](https://datatracker.ietf.org/doc/html/draft-kelley-aipref-training-preference-signal). Microsoft Bing honours it from 1 February 2027 [source](https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/). Google "intends to support" it in early 2027 [source](https://developers.google.com/search/docs/fundamentals/gen-ai-controls). Anthropic says a robots.txt rule that names ClaudeBot takes priority over a general training signal [source](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler). Crawlers that do not know the token simply ignore it, so adding it is harmless.

How robots.txt groups work (RFC 9309) [Documented] [source](https://www.rfc-editor.org/rfc/rfc9309.html): a crawler obeys only the group whose `User-agent` line matches its name; it falls back to the `User-agent: *` group only if no group names it. Inside a group, the longest matching path rule wins (when an `Allow` and a `Disallow` rule match equally, Google uses the less restrictive one, `Allow`). Several `User-agent` lines may share one rule set. **Trap**: once you give a bot its own group, it no longer reads your `*` rules, so copy any private-area blocks (e.g. `/admin/`, `/cart/`) into that group.

1. **Retrieval bots not blocked in robots.txt**
   - Verify: fetch `/robots.txt`; for each of Googlebot, Bingbot, OAI-SearchBot, Claude-SearchBot, PerplexityBot, find the group that applies (named group first, else `*`) and test key URLs against its rules. Google Search Console's robots.txt report shows what Google fetched.
   - Pass: all key content paths allowed. Fail: any retrieval bot disallowed from `/` or from content sections, often via a blanket `User-agent: *` / `Disallow: /` left over from a staging site.
   - Severity: Critical (Googlebot/Bingbot), High (others).
   - How to fix, step by step:
     1. Download the current file (`https://yoursite.com/robots.txt`) and keep a dated copy as a backup.
     2. Decide the policy with the owner: "allow everything" or "allow AI search, block training" (check 2).
     3. Paste the matching template below. Keep any private-area `Disallow` lines and copy them into every named group.
     4. Upload it to the site root (or change it in your CMS or SEO plugin, which often generates robots.txt).
     5. Re-fetch `/robots.txt` in a browser to confirm the live version changed (CDNs can cache it).
     6. Re-test with Search Console's robots.txt report and with check 3. OpenAI says changes take about 24 hours to apply; Meta says up to 24 hours.

   Template A: allow everything (simplest; good for most small businesses that want maximum AI visibility):

   ```
   # robots.txt - allow all crawlers, including AI search and AI training
   User-agent: *
   Disallow: /admin/
   Disallow: /cart/
   Allow: /

   Sitemap: https://www.example.com/sitemap.xml
   ```

   Template B: allow AI search, block AI training:

   ```
   # robots.txt - allow search and AI answers, opt out of AI training
   # Checked against operator docs on 2026-12-12. Re-check names before use.

   # 1. Training crawlers and training tokens: blocked
   User-agent: GPTBot
   User-agent: ClaudeBot
   User-agent: Google-Extended
   User-agent: Applebot-Extended
   User-agent: meta-externalagent
   User-agent: CCBot
   User-agent: Bytespider
   Disallow: /

   # 2. Shared training-preference token (Bing from 1 Feb 2027; Google planned early 2027)
   User-agent: __usage_ai-training
   Disallow: /

   # 3. Search and AI-answer crawlers: allowed (copy your private-area blocks here)
   User-agent: Googlebot
   User-agent: Bingbot
   User-agent: OAI-SearchBot
   User-agent: ChatGPT-User
   User-agent: Claude-SearchBot
   User-agent: Claude-User
   User-agent: PerplexityBot
   User-agent: Perplexity-User
   User-agent: Applebot
   User-agent: meta-webindexer
   Disallow: /admin/
   Disallow: /cart/
   Allow: /

   # 4. Everyone else
   User-agent: *
   Disallow: /admin/
   Disallow: /cart/
   Allow: /

   Sitemap: https://www.example.com/sitemap.xml
   ```

   Notes on Template B: blocking Google-Extended does not remove you from AI Overviews or AI Mode, and blocking Applebot-Extended does not remove you from Siri or Spotlight [Documented]. Perplexity-User and ChatGPT-User may not obey robots.txt at all, so listing them under "allowed" simply documents intent.

2. **Training-bot policy is deliberate and documented**
   - Verify: list which of GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, CCBot, meta-externalagent, Bytespider and `__usage_ai-training` are allowed or blocked; ask the owner whether it matches what they want.
   - Pass: policy matches the owner's stated choice. Fail: accidental blocks or accidental allows (common when a CMS plugin or CDN toggle was switched on and forgotten).
   - Fix: use Template A or B from check 1 and write the choice down in the audit notes.
   - Microsoft Bing note [Documented] [source](https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/): you cannot split training from search by blocking Bingbot. From 1 February 2027 Bing reads `__usage_ai-training` in robots.txt for training, and a page-level grounding preference for AI answers. The old `NOARCHIVE`/`NOCACHE` tags stop counting as AI preferences after 1 March 2027. Sites that used them can record a temporary grounding preference in Bing Webmaster Tools from 15 December 2026. Page-level examples:
     ```html
     <!-- Bing: do not use this page for AI training -->
     <meta name="Bingbot" content="ai-training:disallow">
     <!-- Bing: do not use this page in AI answers (Copilot etc.) -->
     <meta name="Bingbot" content="ai-grounding:disallow">
     <!-- Bing: allow AI answers only in Microsoft's own products -->
     <meta name="Bingbot" content="ai-grounding:disallowextended">
     ```
     HTTP header form: `X-Robots-Tag: Bingbot: ai-training:disallow`.
   - Severity: Medium.

3. **CDN / firewall is not silently blocking AI bots**
   - Verify: request a key URL with each bot's user agent string (`curl -A "<UA>" -I <url>`) and compare with a normal browser user agent; look for 403, 429, challenge or "verify you are human" pages. Check CDN settings such as "block AI bots" or "AI crawl control" toggles, and any managed robots.txt the CDN adds on top of yours.
   - Pass: 200 with real content for retrieval bots. Fail: block, challenge or empty page. Note: some firewalls verify bots by IP address, so a fake user agent from your laptop can show a block that real bots do not get; confirm in server logs.
   - Severity: Critical when it affects Googlebot/Bingbot, otherwise High.
   - How to fix, step by step:
     1. In the CDN or firewall dashboard, search the security/bot settings for words like "AI", "bot fight", "crawler" and "managed robots.txt".
     2. Turn off any blanket "block AI bots" rule, or edit it so it only covers the training bots you chose in check 2.
     3. Allow verified search and retrieval bots. Most CDNs have a "verified bots" category; otherwise allowlist the operator's published IP lists (e.g. `https://openai.com/searchbot.json`, `https://www.perplexity.ai/perplexitybot.json`) [Documented].
     4. Make sure rate limits do not return 429 to verified bots during normal crawling.
     5. Re-run the `curl` test and, after a few days, confirm 200 responses for those bots in the logs (check 7).

4. **Content is present without JavaScript**
   - Verify: `curl` the page (no JavaScript runs) or use "view source", and search the HTML for the main answer text, headings and JSON-LD.
   - Background: Googlebot renders JavaScript [Documented]. Many AI crawlers appear to read only the initial HTML; operators rarely document this either way, so treat it as a strong rule of thumb [Heuristic].
   - Pass: primary content and schema in the initial HTML. Fail: content appears only after JavaScript runs in the browser.
   - Severity: High.
   - How to fix, step by step:
     1. Confirm which parts are missing from the raw HTML (body text, headings, prices, FAQ answers, JSON-LD).
     2. Ask the developer to switch those pages to server-side rendering (SSR) or static generation; most modern frameworks (Next.js, Nuxt, Astro, SvelteKit) support this.
     3. If a rebuild is not possible, use prerendering (a service that stores a finished HTML copy for bots). Serve bots the same content users see, otherwise it can count as cloaking.
     4. Re-run `curl` and confirm the answer text and JSON-LD are present.

5. **No unintended snippet or AI-feature restrictions**
   - Verify: look for `noindex`, `nosnippet`, `max-snippet:0` or very low `max-snippet`, `data-nosnippet` around main content, and the same rules in `X-Robots-Tag` HTTP headers. In Google Search Console, open Settings, then "Search generative AI", and check the setting [source](https://support.google.com/webmasters/answer/16908024).
   - What each control does on Google [Documented] [source](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag):
     - `nosnippet`: no text snippet anywhere in Search, and the page is not used as a direct input for AI Overviews and AI Mode.
     - `max-snippet:[number]`: limits snippet length, and also limits how much can be used as direct input for AI Overviews and AI Mode. `max-snippet:0` equals `nosnippet`.
     - `data-nosnippet`: excludes one marked section (on `span`, `div` or `section`) from snippets.
     - `noindex`: removes the page from Search entirely, including AI features.
     - Search Console "Search generative AI" control: "Exclude" removes your links and content from AI Overviews, AI Mode and generative AI features in Discover, without changing regular rankings. It does not control training (use Google-Extended) and it usually takes effect within a few days. Rolled out to all sites worldwide as of 31 August 2026 [source](https://support.google.com/webmasters/answer/16908024).
   - Pass: no restriction on pages meant to be cited, and the Search Console control is on "Include" (the default). Fail: restrictive rules on key content, or "Exclude" set by mistake.
   - Severity: High.
   - How to fix, step by step:
     1. Run a crawler (or `curl -I` for headers) over key pages and list every robots meta tag and `X-Robots-Tag` header.
     2. Remove `nosnippet`, `max-snippet:0` and `noindex` from pages that should be cited. Check SEO plugin defaults and page templates, not only single pages.
     3. Keep restrictions only where they are wanted, and scope them narrowly. Examples:
        ```html
        <!-- Normal page: no restrictions needed (you can omit the tag) -->
        <meta name="robots" content="index, follow, max-snippet:-1, max-image-preview:large">

        <!-- Keep a whole page out of snippets and Google AI features -->
        <meta name="robots" content="nosnippet">

        <!-- Keep only one passage (e.g. a paid tip) out of snippets -->
        <p>Our basic plan costs $29 a month.
          <span data-nosnippet>Member-only discount codes are listed below.</span></p>
        ```
        Header form for PDFs and other files: `X-Robots-Tag: nosnippet`.
     4. In Search Console, set "Search generative AI" to "Include" unless the owner wants to leave Google's AI features.
     5. Use URL Inspection in Search Console to re-crawl a fixed page and confirm the live rules.

6. **Indexed in Google and Bing**
   - Verify: page indexing reports in Google Search Console and Bing Webmaster Tools; `site:` searches are only a rough signal.
   - Pass: key pages indexed in both. Fail: missing from Bing (common, and it costs Copilot visibility and likely some ChatGPT visibility).
   - Severity: High.
   - How to fix, step by step:
     1. Verify the site in Bing Webmaster Tools (you can import a verified site from Google Search Console).
     2. Submit the XML sitemap in both tools.
     3. Turn on IndexNow (many CMS and CDN plugins offer it) so Bing hears about new and changed pages quickly.
     4. Fix the reasons pages are excluded (duplicate, `noindex`, soft 404, blocked) as listed in each tool.
     5. Re-check coverage after 1-2 weeks (rule of thumb).

7. **Bot activity is observable**
   - Verify: server or CDN logs filtered by AI user agents; check hits, status codes and which paths they reach. Bing Webmaster Tools also offers an "AI Performance" report (public preview since February 2026) showing citations in Copilot and Bing AI answers, cited pages and sample "grounding queries" [Documented] [source](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview).
   - Pass: retrieval bots fetch key pages with 200s. Fail: no logs available, or bots hitting only errors.
   - Fix: enable log retention and a simple monthly AI-bot report (bot, pages hit, status codes).
   - Severity: Low.

### B. Passage citability (content)

Score a page by sampling its 5-10 most important passages (one H2/H3 section each).

8. **Answer-first sections**
   - Verify: read the first one or two sentences under each question-style heading.
   - Pass: they answer the heading's question directly and could stand alone as a quote. Fail: preamble ("In today's world..."), throat-clearing, or the answer buried in paragraph three.
   - Severity: High. [Heuristic, consistent with how passage extraction works]
   - How to fix, step by step:
     1. For each section, write the question the heading asks in plain words.
     2. Write the answer in one or two sentences using the template below, and put it directly under the heading.
     3. Move background, stories and caveats below that answer.
     4. Read the answer alone. If it still makes sense without the heading, it passes.

   Answer-first paragraph template:

   ```
   [Heading as a question]
   [Subject] is/costs/takes [direct answer with a number, range or clear yes/no] [for whom / under what condition].
   [One sentence with the main reason, key fact or exception, with a source or date if it can change].
   [Optional: a pointer to detail below: steps, table, example.]
   ```

   Example (illustrative figures): "How much does a boiler service cost in Leeds? A standard gas boiler service in Leeds costs £70-£110 in 2026, including the safety check. Prices are higher for oil boilers or if parts are needed; we list every price on our pricing page."

9. **Self-contained passages**
   - Verify: read a passage out of context. Does it name its subject instead of "it", "this tool", "as mentioned above"?
   - Pass: understandable alone. Fail: relies on earlier sections for meaning.
   - Fix: repeat the entity name; define terms inline. Sections of roughly 75-300 words with one idea each are a reasonable target (rule of thumb).
   - Severity: Medium.

10. **Statistics and specific facts**
    - Verify: count concrete numbers, dates and named entities per key passage.
    - Pass: claims that can be quantified are quantified, with the source and date. Fail: vague claims ("many", "significantly", "industry-leading").
    - Severity: High. [Research: Statistics Addition]
    - How to fix, step by step:
      1. Highlight every vague word ("many", "fast", "affordable", "leading").
      2. Replace each with a real figure you can prove: your own data (orders, response times, prices) or a named external source.
      3. Add the source and date next to the figure ("according to the ONS, 2025").
      4. Never invent or round up numbers; if you have no figure, describe the fact plainly instead.

11. **Quotations from identifiable experts**
    - Verify: look for attributed quotes (name, role, organisation).
    - Pass: at least one relevant, attributed quote on substantive pages. Fail: none, or anonymous "experts say".
    - Fix: add quotes from real named people (staff experts count); never fabricate.
    - Severity: Medium. [Research: Quotation Addition]

12. **Sources cited**
    - Verify: outbound links to primary sources (studies, official docs, standards, government data) next to the claims they support.
    - Pass: key factual claims are linked to primary sources. Fail: unsourced claims, or only links to the site's own pages.
    - Severity: High. [Research: Cite Sources, largest gain for lower-ranked pages]
    - How to fix, step by step:
      1. List the 3-5 most important factual claims on the page.
      2. Find the original source for each (the regulator, the study, the manufacturer's spec), not a blog that repeats it.
      3. Link the source inline, right next to the claim, with descriptive link text.
      4. Re-check the links once a year and replace broken or outdated ones.

13. **Original information**
    - Verify: does the page contain anything not available elsewhere: first-party data, tests, case results, pricing, proprietary definitions?
    - Pass: at least one unique, citable asset. Fail: rewritten consensus.
    - Fix: publish original data, benchmarks or worked examples. Models need a reason to cite you rather than the source you paraphrased. Google's AI features guidance also asks for "non-commodity" content [Documented].
    - Severity: Medium.

14. **Extractable structure**
    - Verify: comparisons in HTML `<table>`, steps in `<ol>`, definitions in a sentence of the form "X is a Y that Z".
    - Pass: structured information presented as real HTML structure. Fail: comparisons in images, steps in prose blobs.
    - Fix: convert to semantic tables and lists.
    - Severity: Medium.

15. **Visible freshness**
    - Verify: published and updated dates on page and in `Article` schema (`datePublished`, `dateModified`); check that updates reflect real edits.
    - Pass: accurate dates; time-sensitive stats less than about 12 months old (rule of thumb). Fail: no dates, or a bumped date with stale content.
    - Fix: real review cycles; show the date near the title.
    - Severity: Medium.

16. **Authorship and trust signals**
    - Verify: named author with bio and credentials, About and contact pages, editorial policy where relevant.
    - Pass: present and consistent. Fail: anonymous content on "Your Money or Your Life" (YMYL) topics: health, money, legal and safety.
    - Severity: High for health, finance, legal; Medium otherwise.
    - How to fix, step by step:
      1. Add a byline with the author's real name to every substantive article.
      2. Create an author page: role, qualifications, experience, photo, links to professional profiles.
      3. For YMYL topics, add a "reviewed by" line naming a qualified reviewer and the review date.
      4. Make sure About and Contact pages name the business, address and a way to reach a person.
      5. See the E-E-A-T reference for the full checklist.

### C. Structured data for entity clarity

Structured data (schema markup: code that labels facts for machines) does not guarantee citations. Google says it "isn't required for generative AI search" [Documented] [source](https://developers.google.com/search/docs/appearance/ai-features). Its main role here is making entities unambiguous [Heuristic for AI engines; Documented for Google rich results].

17. **Organization (or Person) schema with sameAs**
    - Verify: JSON-LD on the home page with `name`, `url`, `logo`, and `sameAs` linking to Wikipedia, Wikidata, LinkedIn, YouTube, Crunchbase and other official profiles. Validate with the Schema.org validator and Google's Rich Results Test.
    - Pass: valid, matches visible facts, `sameAs` points to real profiles. Fail: missing, invalid, or contradicting the page.
    - Fix: add one consistent Organization node and reference it by `@id` across the site.
    - Severity: Medium.

18. **Page-type schema in server HTML**
    - Verify: `Article`/`BlogPosting` with `author` and dates, `Product`, `LocalBusiness`, `SoftwareApplication` as appropriate, present in the non-JavaScript HTML.
    - Pass: valid and matching visible content. Fail: missing, injected only by JavaScript, or describing content not on the page.
    - Fix: render JSON-LD server-side.
    - Severity: Medium.

### D. llms.txt

What it is: a proposed convention by Jeremy Howard (llmstxt.org, first published 3 September 2024) for a Markdown file at `/llms.txt` that gives AI tools a short overview of a site and links to its most useful pages [source](https://llmstxt.org/). The only required part is an H1 with the site or project name; a blockquote summary and H2 sections of links are optional. The proposal also suggests offering clean Markdown copies of pages (the same URL with `.md`). `/llms-full.txt` (all content in one file) is a common community add-on, not part of the core spec.

Honest status:

- Google: "You don't need to create new machine readable files, AI text files, markup, or Markdown to appear in Google Search" [Documented] [source](https://developers.google.com/search/docs/appearance/ai-features).
- OpenAI, Anthropic and Perplexity: their crawler documentation tells site owners to use robots.txt and does not mention llms.txt as an input for search or citations. We found no official statement that their crawlers use it (checked 2026-12-12). Both OpenAI and Anthropic publish llms.txt files for their own developer docs, which shows use by coding tools, not by search.
- Log studies by SEO tool vendors report that most llms.txt files receive few or no requests from AI crawlers [Heuristic].
- It is useful mainly for developer documentation read by coding agents and IDE tools.

19. **llms.txt treated as optional**
    - Verify: fetch `/llms.txt`. If present, check it is valid Markdown (H1 name, optional short blockquote summary, H2 sections of `[name](url): note` links) and that links resolve.
    - Pass: absent (fine) or present and accurate. Fail: present but broken, stale, or contradicting the site.
    - Fix: low priority. Recommend it mainly for docs-heavy or developer-facing sites. Never present it as a ranking or citation lever.
    - Severity: Low.

### E. Brand and entity presence off-site

AI answers lean on third-party sources, especially for "best X" and comparison prompts [Heuristic, strongly and repeatedly observed]. Brand mentions without a link appear to matter, not just backlinks.

20. **Knowledge-base entities**
    - Verify: search Wikidata for the brand; check for a Wikipedia article and whether it is accurate; check the Google knowledge panel.
    - Pass: Wikidata item exists with correct official website and identifiers; Wikipedia article if the brand meets notability rules. Fail: missing or wrong facts.
    - Fix: create or correct the Wikidata item with references. Do not write your own Wikipedia article (conflict-of-interest rules); get independent coverage first and request edits on talk pages.
    - Severity: Medium.

21. **Community presence (Reddit, forums, Q&A)**
    - Verify: search Reddit and niche forums for the brand and for the category questions it should appear in.
    - Pass: genuine mentions in relevant threads. Fail: absent where competitors are discussed.
    - Fix: real participation by identified staff, helpful answers, AMAs. Fake accounts and paid posts break platform rules and get removed.
    - Severity: Medium.

22. **Video presence**
    - Verify: YouTube search for brand and category queries; check titles, descriptions, chapters and transcripts.
    - Pass: brand has explanatory videos with accurate transcripts. Fail: none.
    - Fix: publish videos that answer category questions; add chapters and correct captions.
    - Severity: Low to Medium.

23. **Review and listing sites**
    - Verify: G2, Capterra, Trustpilot, Yelp, TripAdvisor, Google reviews, industry directories, whichever fit the business.
    - Pass: listed with current details and recent reviews. Fail: missing, stale or inconsistent facts.
    - Fix: claim listings, align facts (name, pricing, features), ask real customers for reviews.
    - Severity: Medium.

24. **Consistent facts everywhere**
    - Verify: compare founding year, address, opening hours, pricing, product names and key claims across site, schema, Google Business Profile, LinkedIn, Wikidata and directories.
    - Pass: consistent. Fail: conflicts (a frequent source of wrong AI answers).
    - Severity: High.
    - How to fix, step by step:
      1. Create a one-page "fact sheet": legal and trading name, address, phone, hours, founding year, prices or price ranges, main products, key people.
      2. Publish those facts on the site in plain text (About, Contact, Pricing pages) and in matching schema.
      3. Update every profile from the fact sheet: Google Business Profile, Bing Places, Apple Business Connect, social profiles, Wikidata, directories.
      4. Search for old versions (old address, old prices, old name) and fix or request removal.
      5. Re-check the fact sheet whenever something changes, and update all profiles the same week.

### F. Platform-specific tips

- **Google AI Overviews / AI Mode**: classic SEO first. Cover the sub-questions a fan-out would generate (who, cost, vs, alternatives, how-to) on the page or in linked cluster pages, but do not mass-produce near-duplicate pages [Documented]. Keep Merchant Center and Business Profile data current [Documented]. Check the Search Console "Search generative AI" setting and the Generative AI performance report (section G).
- **ChatGPT search**: allow OAI-SearchBot; make sure you are in Bing; keep facts current. For product queries, accurate product data (price, availability) in schema and feeds helps [Heuristic].
- **Perplexity**: favours recent, clearly dated, fact-dense pages and community sources [Heuristic].
- **Copilot**: Bing Webmaster Tools, IndexNow, healthy Bingbot access; check the AI Performance report. Plan for Bing's new training and grounding preferences before 1 March 2027 if the site uses `NOARCHIVE` or `NOCACHE` [Documented].
- **Claude**: allow Claude-SearchBot and Claude-User; clean server-rendered HTML.
- **Gemini app**: uses Google Search for grounding; Google-Extended controls Gemini training and Gemini-app grounding, not Search [Documented].
- **Meta AI**: allow meta-webindexer if you want Meta AI to cite you [Documented].

### G. Measuring AI visibility

What the platforms now report [Documented]:

- **Google**: Search Console has a "Generative AI" performance report (announced June 2026; rolled out to all sites as of 31 August 2026) with clicks, impressions and CTR from AI Overviews and AI Mode combined; it does not separate the two [source](https://support.google.com/webmasters/answer/16984139). A separate report covers generative AI features in Discover.
- **Bing**: the AI Performance report in Bing Webmaster Tools (public preview) shows citations, cited pages and sample grounding queries for Copilot, Bing AI summaries and some partners [source](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview).
- **ChatGPT, Perplexity, Claude, Gemini app**: no owner dashboard. Measure manually (below) and through referral analytics. Third-party trackers exist; their numbers are samples, not ground truth.

25. **Prompt set exists**
    - Build 20-50 prompts real buyers would ask (rule of thumb), split into the five groups in the template below.
    - Pass: documented, stable set that is reused every month. Fail: ad-hoc spot checks.
    - Severity: Medium.

    Prompt set template (replace the brackets; 30 prompts total):

    ```
    BRAND (5)
    B1  What is [brand]?
    B2  Is [brand] legit / any good?
    B3  How much does [brand] cost?
    B4  Where is [brand] based and who runs it?
    B5  What do customers say about [brand]?

    CATEGORY (10)
    C1  What is the best [category] for [use case]?
    C2  Best [category] in [city/region] (if local)
    C3  Cheapest reliable [category] for [audience]
    ... (add C4-C10 using real customer wording from sales calls and reviews)

    COMPARISON (5)
    V1  [brand] vs [competitor A]
    V2  [brand] vs [competitor B]
    V3  Alternatives to [competitor A]
    V4  Is [brand] better than [competitor A] for [use case]?
    V5  [category] comparison [year]

    PROBLEM / HOW-TO (7)
    P1  How do I [job the product does]?
    P2  Why does [common problem] happen and how do I fix it?
    ... (P3-P7 from support tickets and People Also Ask)

    LOCAL (3, only if relevant)
    L1  [service] near [neighbourhood]
    L2  Who is open on Sunday for [service] in [city]?
    L3  Emergency [service] in [city]
    ```

26. **Citation log**
    - Run each prompt on each engine you care about (e.g. ChatGPT, Perplexity, Google AI Mode, Copilot, Gemini, Claude) in a logged-out or fresh session, from the same country, once a month.
    - Run each prompt 3 times per engine per month (rule of thumb); answers vary between runs. Report rates ("cited in 7 of 30 runs"), not single results.
    - Pass: log exists with a baseline month. Fail: no baseline to compare against.
    - Severity: Medium.

    Log sheet (copy as spreadsheet columns or CSV header):

    ```
    date,engine,mode_or_model,country,logged_in(y/n),prompt_id,prompt_text,run_no(1-3),brand_mentioned(y/n),site_cited(y/n),cited_url,position_in_answer(1st/2nd/later/none),competitors_cited,sentiment(pos/neutral/neg),factual_error(y/n),error_text,screenshot_file,notes
    ```

    Monthly summary to report: for each engine and prompt group, mention rate (mentions / runs), citation rate (citations / runs), top competitors cited, and number of factual errors. Compare with last month; a change smaller than about 10 percentage points on 30 runs can be noise (rule of thumb).

27. **Referral analytics**
    - Verify: analytics segment for referrers such as chatgpt.com, perplexity.ai, copilot.microsoft.com, gemini.google.com, claude.ai. Some AI traffic arrives with no referrer and shows as direct. Google AI Overviews and AI Mode clicks arrive as normal Google traffic; use the Search Console report above for those.
    - Pass: segment configured and reviewed. Fail: not tracked.
    - Severity: Low.

### H. Fixing wrong AI answers

Severity of a materially wrong answer about pricing, safety, legal status or availability: High.

How to fix, step by step:

1. **Capture it.** Record the exact wrong statement, engine, prompt, date, and a screenshot in the citation log. Note every source the answer cites.
2. **Reproduce it.** Run the same prompt 3 times and in a second engine. A one-off error may not need action; a repeated one does.
3. **Trace the source.** Open each cited page. If none is cited, search the wrong fact in quotes on Google and Bing. Usual culprits: an old page on your own site, an old press article, a directory listing, Wikipedia/Wikidata, a forum thread, a competitor comparison page.
4. **Fix your own source of truth.** Publish one clear, dated, self-contained statement of the correct fact on your site (pricing page, facts page, FAQ), using the answer-first template from check 8, for example: "As of December 2026, [brand] does not charge a call-out fee in [city]." Update matching schema and remove or redirect outdated pages.
5. **Fix third-party sources.** Update your listings; email publishers with the correction and a link to your fact page; edit Wikidata with a reference; suggest Wikipedia edits on the talk page; update your Google Business Profile.
6. **Help crawlers find the change.** Request indexing in Google Search Console URL Inspection; submit via IndexNow or Bing Webmaster Tools.
7. **Report it in the product.** Use the engine's feedback control (thumbs down or "report") and paste the correct fact with your source link.
8. **Re-test on schedule.** Re-run the prompts weekly for a month, then monthly. Expect weeks for answers built from live search, and much longer (often until a new model version) for facts baked into a model's training.

Correction email template (to a publisher or directory):

```
Subject: Correction request: [brand] [fact] on [page title]

Hello,
Your page [URL] says "[wrong statement]". This is out of date.
The correct information is: [correct fact], as shown on our official page [URL] (updated [date]).
Could you update the page? Happy to provide anything else you need.
Thanks,
[Name], [role], [brand], [contact]
```

## Worked example (report format)

**Finding GEO-3: ChatGPT search crawler blocked by the CDN (High)**

- **Evidence**: `robots.txt` allows all bots, but `curl -A "<OAI-SearchBot user agent string from OpenAI's bots page>" -I https://www.example.com/pricing` returns `403 Forbidden`; the same URL returns 200 with a browser user agent. Server logs for the last 30 days show 412 OAI-SearchBot and 388 PerplexityBot requests, all 403. The CDN dashboard shows "Block AI bots" switched on. In the manual prompt log (30 prompts x 3 runs), the site was cited in 0 of 90 ChatGPT runs and 0 of 90 Perplexity runs, while competitors were cited in 41 and 37.
- **Why it matters**: ChatGPT and Perplexity cannot read the site, so they cannot quote or link it, however good the content is.
- **Fix**: (1) In the CDN, turn off "Block AI bots" or limit it to the training bots the owner chose (GPTBot, ClaudeBot, CCBot). (2) Allow the "verified bots" category. (3) Publish Template B from check 1 so the training opt-out is still expressed in robots.txt. (4) Keep the old CDN settings noted in the audit file for rollback.
- **How to verify**: re-run the `curl` test (expect 200 with page content); after 3-7 days confirm 200 responses for OAI-SearchBot and PerplexityBot in logs; re-run the prompt set after 4 weeks and compare citation rates against the 0-of-90 baseline.

## GEO score rubric (0-100)

Score each category 0-100 from the checks above, then weight. Weights reflect what is a hard prerequisite (access) versus what is evidence-backed (citability) versus what is plausible but less proven (llms.txt).

| Category | Weight | Checks | Basis |
|---|---|---|---|
| AI crawler access and indexability | 25% | 1-7 | Documented: blocked or unindexed means invisible |
| Passage citability | 30% | 8-14 | Research plus extraction mechanics |
| Trust and freshness (authorship, dates, sources) | 15% | 15-16 | Documented quality guidance, heuristic for AI |
| Off-site brand and entity presence | 20% | 20-24 | Heuristic, strongly observed |
| Structured data and entity markup | 8% | 17-18 | Documented for Google; heuristic for AI |
| llms.txt and agent-friendly extras | 2% | 19 | Speculative |

This rubric is for a standalone GEO review of one page or site. In quick and full audits, score GEO with the deductions in `audit-workflow.md` section 5 instead, so every category uses the same scale.

Category scoring: a Critical fail caps the category at 30; each High fail subtracts 20; Medium 10; Low 5; floor 0.

Gating: if a Critical access check fails (Googlebot/Bingbot blocked, content invisible without JavaScript to Google), report the overall score but cap it at 40 and list the blocker first.

Bands: 85-100 strong; 70-84 good, targeted gaps; 50-69 fair, several structural gaps; below 50 weak, start with access and citability.

The score measures readiness, not measured visibility. Always pair it with the citation log from section G and the Google and Bing AI reports.

## Sources (checked 2026-12-12)

- Google, AI features and your website: https://developers.google.com/search/docs/appearance/ai-features
- Google, controlling how your content is used for generative AI: https://developers.google.com/search/docs/fundamentals/gen-ai-controls
- Google Search Console Help, Search generative AI control: https://support.google.com/webmasters/answer/16908024
- Google Search Console Help, Generative AI performance report (Search): https://support.google.com/webmasters/answer/16984139
- Google, robots meta tag, data-nosnippet and X-Robots-Tag: https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag
- Google, Google-Extended overview: https://developers.google.com/crawling/docs/google-extended
- Google, common crawlers list: https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers
- OpenAI, overview of OpenAI crawlers: https://developers.openai.com/api/docs/bots
- Anthropic, crawler and robots.txt guidance: https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler
- Perplexity, crawlers: https://docs.perplexity.ai/guides/bots
- Microsoft Bing, training and grounding preferences (October 2026): https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/
- Microsoft Bing, AI Performance in Bing Webmaster Tools: https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview
- Apple, about Applebot: https://support.apple.com/en-us/119829
- Meta, web crawlers: https://developers.facebook.com/docs/sharing/webmasters/web-crawlers/
- Common Crawl, CCBot: https://commoncrawl.org/ccbot
- IETF Internet-Draft, training preference signal (`__usage_ai-training`): https://datatracker.ietf.org/doc/html/draft-kelley-aipref-training-preference-signal
- RFC 9309, Robots Exclusion Protocol: https://www.rfc-editor.org/rfc/rfc9309.html
- Aggarwal et al., GEO: Generative Engine Optimization (KDD 2024): https://arxiv.org/abs/2311.09735 and full text https://arxiv.org/html/2311.09735v3
- llms.txt proposal: https://llmstxt.org/
