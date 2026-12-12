# On-Page and Content Quality Reference

Purpose: audit a single page (live URL, saved HTML, or source/CMS template) for on-page SEO elements, content helpfulness, search-intent fit, and click-through appeal, and score it 0-100.

## How to use this file

1. Identify the page type (homepage, service, product, category, blog/guide, comparison, landing, location, tool) and the primary query it should win. If no keyword is given, infer it from the overlap of title, H1 and first 200 words, and label it "inferred".
2. Run the checklist below. Take lengths and counts from a parser or script when one is available; do not recount by hand.
3. Label every metric Measured (tool, crawl, Search Console export), User-provided, or Estimated (model judgment). Never present an estimate as measured. If data is missing, mark the check N/A, not Pass.
4. Use judgment on context: `noindex` on a thank-you page is intended; a short contact page is not "thin"; two H1s rarely matter on their own.
5. Score with the rubric at the end and list fixes by severity, then by effort.

Severity scale used throughout:
- Critical: blocks indexing or ranking for the target query, or misleads users. Fix before anything else.
- High: materially limits ranking, CTR, or usefulness.
- Medium: clear improvement, moderate impact.
- Low: polish or best practice.

Accuracy notes:
- Google publishes no character limit for titles or descriptions. Length figures below are display-truncation heuristics (titles are cut by pixel width, roughly 580-600 px). Say "may be truncated", never "too long for Google".
- Google rewrites title links and snippets often. Meta descriptions are not a ranking factor; they influence CTR only.
- There is no target keyword density. Flag unnatural repetition as keyword stuffing instead.
- Word-count minimums are heuristics for spotting thin pages, not a ranking requirement. Google states that word count is not a ranking factor; compare against what the ranking pages actually provide.

---

## Checklist

### 1. Title tag

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| T1 | Exactly one `<title>` exists and is non-empty | View source or parsed HTML; in code, check the head component/template renders one title | Pass: one non-empty title. Fail: missing, empty, or duplicated tags | Render one title per page from the CMS field, with a sensible fallback | Critical |
| T2 | Title describes the page and contains the primary topic, ideally near the start | Compare title with H1 and target query | Pass: topic is clear in the first ~40 characters. Fail: generic ("Home", "Untitled", "Products") | Lead with the topic, then the differentiator, then the brand | High |
| T3 | Title is unique across the site | Crawl export or `SELECT title, COUNT(*)` on CMS data; Search Console "duplicate title" style reports | Pass: unique. Fail: shared with other indexable URLs | Write page-specific titles; fix template that injects a single site title | High |
| T4 | Length is roughly 30-60 characters | Character count; pixel preview tool if available | Pass: 30-60. Fail: under 30 (wasted space) or over ~60 (likely truncated) | Trim filler words and repeated brand; move brand to the end with a separator | Medium |
| T5 | No keyword stuffing or boilerplate repetition | Read it aloud; count repeats of the same term | Pass: each key term appears once. Fail: "Plumber - Plumbing - Plumbers" pattern | Rewrite as one natural phrase | High |
| T6 | Title promise matches the content delivered | Read title, then first screen of content | Pass: content delivers exactly what the title promises. Fail: clickbait, wrong year, wrong offer | Align title with content or update content to match | High |
| T7 | Title format suits the intent of the SERP | Look at top results: do they use "best", "vs", year, price, "near me", "how to"? | Pass: modifiers that match intent are used where true. Fail: informational title on a transactional SERP or the reverse | Add accurate modifiers (year only if content is genuinely current) | Medium |

### 2. Meta description

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| M1 | A meta description exists on indexable pages | View source / template | Pass: present. Fail: missing (Google will build one from page text, often poorly) | Add a page-specific description | Medium |
| M2 | Unique and written for this page | Crawl for duplicates; check for templated shape (opens by repeating the title, ends with a stock CTA like "Try it free!") | Pass: unique wording and shape. Fail: duplicated or templated site-wide | Write per page; for large catalogs, generate from real page attributes (price, specs, count), not one sentence pattern | Medium |
| M3 | Roughly 120-160 characters | Character count | Pass: in range. Fail: much shorter (weak pitch) or longer (truncated) | Put the key benefit and query terms in the first 120 characters | Low |
| M4 | Summarizes the answer or offer and gives a reason to click | Read it as a searcher | Pass: states a specific benefit, proof point, or what the user gets. Fail: vague ("Welcome to our website") | Add a concrete detail: number, price, timeframe, outcome | Medium |
| M5 | Accurate: does not promise what the page does not have | Compare with content | Pass: accurate. Fail: misleading (free when it is not, discounts that expired) | Correct it; misleading snippets also hurt trust | High |

### 3. Headings

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| H1 | One visible H1 that states the page topic | DOM inspection of main content (ignore logo or nav H1s added by themes, but note them) | Pass: one clear H1. Fail: none, or H1 is the logo/site name only | Make the page heading the H1; demote theme H1s | High |
| H2 | H1 and title are consistent (not necessarily identical) | Compare strings | Pass: same topic and promise. Fail: unrelated | Align wording | Medium |
| H3 | Heading hierarchy is logical in main content (H2 under H1, H3 under H2) | Outline the headings | Pass: no skipped levels used for styling. Fail: H4 used for big text, H2 inside cards for design | Use CSS for size; keep levels semantic | Low |
| H4 | H2s cover the sub-questions searchers ask | Compare H2 list against People Also Ask, related searches, competitor outlines | Pass: main sub-intents each have a section. Fail: major sub-intent missing | Add sections for missing sub-questions | Medium |
| H5 | Headings are descriptive, not decorative | Read headings alone as a table of contents | Pass: you can understand the page from headings. Fail: "Introduction", "More info", "Why us?" everywhere | Rewrite headings as statements or questions that carry meaning | Low |

### 4. URL slug

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| U1 | Short, readable, hyphen-separated, lowercase | Inspect URL | Pass: `/blue-widgets/`. Fail: IDs only, underscores, uppercase, session or tracking parameters | Fix for new pages; for existing ranked pages change only with a 301 and updated internal links | Low |
| U2 | Slug describes the topic without stuffing or dates that will age | Inspect URL | Pass: `/guide/roof-repair-cost/`. Fail: `/best-roof-repair-cost-roof-repair-2023/` | Remove years and repeats from evergreen slugs | Low |
| U3 | One canonical URL per piece of content | Check `rel=canonical`, trailing slash, case, parameter variants | Pass: variants redirect or canonicalize to one URL. Fail: several indexable variants | Pick one form; 301 or canonicalize others | High |
| U4 | Do not change a working URL for cosmetic reasons | Check rankings/backlinks before renaming | Pass: only renamed with a clear benefit and redirects. Fail: renamed without 301 | Restore or add 301 redirect | Critical (if broken) |

### 5. Internal links and anchor text

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| L1 | Page is not orphaned: at least one crawlable internal link points to it | Crawl inlinks; compare sitemap URLs to crawled URLs | Pass: linked from relevant pages. Fail: only in sitemap or nowhere | Link from hub/category and related articles | High |
| L2 | Important pages are within about 3 clicks of the homepage | Crawl depth report | Pass: 3 or fewer. Fail: deep pages that should rank | Add links from hubs, nav, or related-content modules | Medium |
| L3 | Links are real `<a href>` elements, not JS click handlers | Inspect DOM; in code, check router link components render `href` | Pass: crawlable anchors. Fail: `onclick` or buttons only | Render proper anchors | High |
| L4 | Anchor text is descriptive and varied | List inbound and outbound anchors | Pass: describes the target ("roof repair cost guide"). Fail: "click here", "read more", or the same exact-match anchor everywhere | Rewrite anchors naturally; vary phrasing | Medium |
| L5 | Page links out to its own cluster (pillar, siblings, next step) | Read outbound internal links | Pass: rough guide, long guide 5-10, service page 3-5, product 2-4 relevant links. Fail: no contextual links | Add contextual links in body copy, not only in footers | Medium |
| L6 | No broken internal links or redirect chains | Crawl status codes | Pass: all 200. Fail: 4xx or multiple redirect hops | Update links to final URLs | Medium |
| L7 | External links point to credible, relevant sources where claims need support | Inspect outbound links | Pass: primary sources. Fail: none on a fact-heavy page, or links to spammy sites | Cite primary sources; use `rel="sponsored"` or `rel="nofollow"` on paid/affiliate links | Medium |

### 6. Images and media

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| I1 | Informative images have descriptive `alt` text; decorative images have `alt=""` | Parse `<img>` tags; in code, check components require an alt prop | Pass: alt describes the image subject. Fail: missing, filename, "image", or stuffed keywords | Write what the image shows; keyword only where it fits naturally | Medium |
| I2 | File names are descriptive | Inspect `src` | Pass: `red-trail-shoe-side.webp`. Fail: `IMG_0042.jpg` | Rename on upload going forward | Low |
| I3 | Images are sized and compressed; modern format served | Check served bytes and content type (a `.jpg` URL may serve WebP) | Pass: under ~200 KB typical. Fail: over 500 KB on content images | Compress, resize, serve WebP/AVIF | Medium |
| I4 | `width`/`height` set; hero image not lazy-loaded | Inspect markup | Pass: dimensions present, LCP image eager. Fail: layout shift or lazy hero | Add dimensions; remove lazy loading from the first visible image | Medium |
| I5 | Original images where experience matters (reviews, how-to, case studies) | Reverse-image search or look for stock watermarks/style | Pass: own photos, screenshots, charts. Fail: only stock images | Replace at least the key image with an original one | Medium |

### 7. Search intent and SXO (page type versus SERP)

A page can be technically perfect and still fail because it is the wrong type of page for the query.

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| S1 | Page type matches the dominant result type in the top 10 | Classify each top-10 result (product, category, guide, listicle, comparison, tool, video, local). Over 60% one type = strong consensus; 40-60% mixed; under 40% fragmented | Pass: same type as consensus. Fail: blog post targeting a SERP of product pages, or product page on an informational SERP | Build or re-target the right page type; do not keep polishing the mismatched one | Critical (blog vs product), High (other mismatches) |
| S2 | Intent type is clear: informational, commercial investigation, transactional, navigational, local | Read the SERP and page | Pass: page serves that intent first. Fail: hard sell on a "how does X work" query | Lead with the intent; move secondary intent lower | High |
| S3 | Direct answer appears early | Read first 150 words / first screen | Pass: core answer or offer visible without scrolling far. Fail: long preamble, story, or hero with no substance | Put a 1-3 sentence answer or the key offer at the top | High |
| S4 | Format matches SERP features | Note featured snippet type (paragraph, list, table), video carousel, image pack, People Also Ask | Pass: page offers the expected format. Fail: SERP shows tables and page has prose only | Add the matching format (comparison table, numbered steps, video) | Medium |
| S5 | Each main persona can find their answer in about 10 seconds and has a clear next step | Derive 3-5 personas from PAA, ads, related searches; check relevance, clarity, trust, action for each | Pass: each scored acceptable. Fail: a key persona has no path | Add sections, CTAs, or jump links for the weakest persona | Medium |
| S6 | Above-the-fold content serves the query, not ads or interstitials | Mobile viewport screenshot | Pass: content visible. Fail: intrusive pop-up, ad wall | Remove or delay interstitials | High |

### 8. Content depth and helpfulness

Helpfulness is assessed by Google's core ranking systems (the standalone helpful content system was folded into core ranking in March 2024). Use Google's "Who, How, Why" questions as the frame.

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| C1 | Who: it is clear who created the content | Byline, author page, or clear organizational owner | Pass: visible. Fail: anonymous where readers would expect an author | Add byline and author page (see eeat.md) | High (Critical for YMYL) |
| C2 | How: creation process is explained where readers would ask (testing method, data source, AI assistance) | Look for methodology or "how we tested" | Pass: present where relevant. Fail: product review with no testing evidence | Add a short methodology section | Medium |
| C3 | Why: the page exists to help people, not mainly to attract search clicks | Judge: is it written to a word count, on a topic the site has no expertise in, or republished only to look fresh? | Pass: clear user purpose. Fail: search-first content | Merge, rewrite with genuine value, or remove | High |
| C4 | Covers the main sub-questions and edge cases | Compare against PAA, top competitors, and customer questions | Pass: covers needed sub-topics, including when advice does not apply. Fail: covers only the obvious | Add missing sections; add "who this is not for" | Medium |
| C5 | Offers information gain: something not on the other ranking pages | Compare with top 3-5 results | Pass: original data, examples, photos, tools, or expert view. Fail: rewritten consensus | Add first-party data, a worked example, a template, or an expert quote | High |
| C6 | Specific rather than generic: names, numbers, versions, prices, dates | Scan for vague phrasing ("many experts", "studies show") | Pass: precise and sourced. Fail: vague claims | Replace with named sources and exact figures | Medium |
| C7 | Factually accurate and internally consistent | Spot-check verifiable claims; look for contradictions | Pass: no errors found. Fail: errors or contradictions | Correct and note the update | Critical for YMYL, High otherwise |
| C8 | Not mass-produced or AI-spun without oversight | Look for repetitive templates across pages, generic phrasing, no original insight | Pass: edited, specific, unique. Fail: scaled low-value content (a named Google spam policy) | Consolidate and rewrite; add human review | High |
| C9 | No hidden text or hidden links | Compare rendered text to HTML; check CSS-hidden blocks (accordions and tabs are fine) | Pass: none. Fail: text hidden for search engines only | Remove | Critical |

Heuristic word-count floors for spotting thin pages (compare to the SERP, do not pad to hit them): homepage ~500, service ~800, product ~400 unique, category ~400 unique intro plus listings, blog/guide ~1,500 for competitive informational queries, landing ~600, location ~500-600 with mostly unique local content.

### 9. Readability and structure

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| R1 | Reading level suits the audience | Flesch Reading Ease or grade level (60+ / grade 8-9 for general audiences; technical audiences can go lower) | Pass: fits audience. Fail: dense jargon for consumers | Shorter sentences, define terms on first use | Low |
| R2 | Paragraphs are short and single-topic | Scan | Pass: mostly 2-5 sentences. Fail: walls of text | Split and add subheadings | Low |
| R3 | Lists, tables, and summaries used where content is parallel | Scan | Pass: steps numbered, comparisons in tables, key takeaways near top. Fail: comparisons buried in prose | Convert to lists/tables; add a short summary | Medium |
| R4 | Long pages have a table of contents with jump links | Check pages over ~1,500 words | Pass: present. Fail: absent | Add anchored TOC | Low |
| R5 | Mobile readable: font size, tap targets, no horizontal scroll | Mobile viewport | Pass: readable. Fail: tiny text, overflowing tables | Responsive tables, base font 16 px | Medium |

### 10. Freshness and dates

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| F1 | Articles show a published date and, if substantially revised, an updated date | Visible text plus `datePublished`/`dateModified` in Article schema | Pass: visible and consistent with schema. Fail: missing, or schema and visible dates disagree | Show both; keep schema in sync | Medium |
| F2 | Date changes reflect real updates | Compare old and new versions (Wayback, CMS revisions) | Pass: content changed meaningfully. Fail: date bumped with no change (Google warns against faking freshness) | Only update the date when content changes; note what changed | High |
| F3 | Time-sensitive facts are current (prices, laws, specs, "best of" years, screenshots) | Spot-check | Pass: current. Fail: outdated presented as current | Refresh on a schedule: news in days, pricing/compliance monthly to quarterly, evergreen guides yearly | High (Critical for YMYL) |
| F4 | Decaying pages are identified | Search Console: clicks down over 3-6 months with stable impressions or falling position | Pass: monitored. Fail: no refresh process | Refresh, expand, or consolidate decaying pages | Medium |

### 11. Thin and duplicate content

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| D1 | Main content is substantially unique on the site | Compare body text similarity across pages (shingling, crawler near-duplicate report) | Pass: mostly unique. Fail: near-identical pages differing only by city, color, or keyword | Merge, canonicalize, or add genuinely distinct content | High |
| D2 | Not a doorway pattern (many location or "X for Y" pages with swapped names) | Count template pages; inspect differences | Pass: each has local or segment-specific substance. Fail: only the name changes | Keep pages with real local presence and unique info; noindex or remove the rest. Treat 30+ such pages as a warning and 50+ as needing explicit justification | Critical |
| D3 | Content is not copied from other sites without added value | Search exact sentences in quotes | Pass: original or properly quoted and attributed. Fail: scraped or spun | Rewrite with original value, or canonical to source for syndicated content | Critical |
| D4 | Low-value URL types are kept out of the index (tag pages, internal search results, empty categories, faceted combinations) | Crawl indexable URLs by type | Pass: controlled. Fail: thousands of thin indexable URLs | Noindex, consolidate, or block faceted crawling | High |

### 12. Keyword cannibalization

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| K1 | One primary page per search intent | Search Console Performance: filter a query, switch to Pages; two or more URLs sharing impressions or swapping positions over time indicates competition. Also `site:example.com "topic"` | Pass: one clear page per intent. Fail: several pages with the same intent trading positions | Choose the strongest page (links, traffic, conversions); merge content into it and 301 the others, or re-target the weaker page to a distinct intent | High |
| K2 | Titles and H1s of related pages target distinct intents | List titles in the cluster | Pass: distinct angles. Fail: near-identical titles | Differentiate titles and content angles | Medium |
| K3 | Internal anchors point the target query to the chosen page | Check anchors using the query | Pass: consistent target. Fail: same anchor points to several URLs | Repoint anchors to the primary page | Medium |
| K4 | Do not mislabel as cannibalization: different intents legitimately ranking (for example a product page and a guide) | Check whether the SERP shows both types | Pass: different intents. Fail: N/A | Leave alone if both serve distinct intents | Low |

### 13. CTR improvement

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| CT1 | Pages with high impressions and low CTR for their position are identified | Search Console: sort by impressions; compare each page's CTR to the site's own average CTR at that position (public CTR curves vary widely) | Pass: reviewed. Fail: never reviewed | Prioritize rewriting title/description for these pages | High |
| CT2 | Title offers a specific, true hook: number, outcome, year (if current), price, format | Compare with competitors in the same SERP | Pass: differentiated. Fail: same phrasing as every competitor | Test a more specific title; measure 2-4 weeks before and after | Medium |
| CT3 | Google is not rewriting the title because of a mismatch | Compare the shown title in search with the HTML title | Pass: shown as written. Fail: rewritten (often because of stuffing, boilerplate, or mismatch with H1) | Make title concise and consistent with H1 | Medium |
| CT4 | Eligible rich results are used correctly (Product, Review snippet, Breadcrumb, Video, Article) | Rich Results Test; Search Console enhancements | Pass: valid markup that matches visible content. Fail: invalid or misleading markup | Fix markup. Do not promise FAQ or HowTo rich results: Google has limited or removed them | Medium |
| CT5 | Favicon, site name, and breadcrumb display correctly | Check a live SERP | Pass: correct. Fail: generic or wrong | Set favicon, WebSite schema with `name`, BreadcrumbList | Low |

### 14. Technical items to confirm on the page (light pass)

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| X1 | Page is indexable: 200 status, no `noindex` in meta or `X-Robots-Tag`, not blocked in robots.txt | Headers, source, robots.txt tester, URL Inspection | Pass: indexable. Fail: blocked by mistake | Remove the block | Critical |
| X2 | Canonical points to itself or to the intended preferred URL | Source | Pass: correct. Fail: points to another page or homepage by template error | Fix template | Critical |
| X3 | Main content is present in rendered HTML (JS-rendered content loads without user interaction) | Compare raw HTML with rendered DOM; URL Inspection screenshot | Pass: content visible to Google. Fail: empty shell | Server-render or pre-render main content | High |
| X4 | Open Graph title, description, image present | Source | Pass: present. Fail: missing | Add for social sharing | Low |

---

## Page-level scoring rubric (0-100)

Score each area from its checks: full points when all checks pass, partial when minor fails, zero when a Critical check in that area fails. Areas marked N/A are removed and the total is rescaled to 100.

| Area | Weight | Main checks |
|---|---|---|
| Intent and page-type fit (SXO) | 20 | S1-S6 |
| Content depth, helpfulness, information gain | 20 | C1-C9 |
| Title, meta description and CTR | 12 | T1-T7, M1-M5, CT1-CT5 |
| Headings and content structure/readability | 10 | H1-H5, R1-R5 |
| Internal links and anchors | 10 | L1-L7 |
| Uniqueness and cannibalization | 10 | D1-D4, K1-K4 |
| Freshness and accuracy of dates | 6 | F1-F4 |
| Images and media | 6 | I1-I5 |
| URL and on-page technical basics | 6 | U1-U4, X1-X4 |
| Total | 100 | |

Hard caps (apply after scoring):
- Page not indexable by mistake (X1/X2 fail): cap at 20.
- Critical intent mismatch (S1 Critical): cap at 50, because on-page polish cannot overcome the wrong page type.
- Doorway, scraped, or hidden-text content (D2, D3, C9 fail): cap at 30.
- YMYL page with a factual error (C7 fail): cap at 40.

Grade bands:
- 85-100 Strong: maintain, refresh on schedule, focus on links and CTR tests.
- 70-84 Good: fix the High items.
- 50-69 Needs work: fix intent and content gaps before metadata polish.
- Below 50 Poor: rethink the page type or consolidate with another URL.

Report format for each page:
1. Target query (stated or inferred) and page type versus SERP consensus.
2. Score table by area with evidence for each deduction.
3. Issues ordered Critical, High, Medium, Low, each with the exact fix (rewritten title, description, H1, or section outline where relevant).
4. Quick wins (under 30 minutes each) separated from structural work.
5. What could not be checked (no Search Console access, JS rendering not tested, no SERP data).

## Rewrite patterns

- Title: `[Primary topic]: [specific benefit or angle] | [Brand]` for informational; `[Product/Service] in [Place] - [proof point] | [Brand]` for local commercial; `[A] vs [B]: [decision criterion] ([Year])` for comparisons, year only when the content is current.
- Meta description: one sentence answering or framing the query, one sentence with a specific proof point or what the user gets, an action phrase written for this page.
- Opening: answer in 1-3 sentences, then who it is for, then what the page covers.
- Section for each sub-question, each opening with its own short direct answer, which also helps AI answer engines extract and cite the passage.

## Verifying in code or a CMS (no live URL)

When auditing a repository or CMS instead of a live page, check the templates once and the data per page:

- Head component or layout: renders exactly one `<title>`, one `<meta name="description">`, one canonical, and `lang` on `<html>`; values come from per-page fields, with fallbacks that are page-specific (for example product name plus category), never one site-wide string.
- Routing: slugs generated lowercase with hyphens; trailing-slash policy enforced in one place; old slugs keep a redirect map when content is renamed.
- Heading components: the page title field renders as the only H1 in main content; card and widget components do not hard-code H1 or H2 for styling.
- Link components: framework links render real `<a href>`; "read more" components accept a descriptive label; related-content modules exist on article templates.
- Image components: `alt` is a required prop (empty string allowed for decorative images); width and height set; the first above-the-fold image is not lazy-loaded.
- Content model: has fields for author, reviewer, published date, updated date, and summary; updated date is set by meaningful edits, not every save.
- Indexing controls: `noindex` is applied by rule to search results, thin tag archives, and staging, and never to production templates by accident (check environment flags).
- Rendering: main content and links are present in server-rendered HTML, or pre-rendered, for crawlers.
- Data checks across all pages: export titles, descriptions, H1s and slugs; find empties, duplicates, over-length values, and templated patterns in one pass.

## Bulk audits (5 or more URLs)

1. Group URLs by template or cluster (blog, product, category, location, landing).
2. Run template-level checks once per group; most metadata, heading, and link problems are template bugs.
3. Sample 2-3 pages per group for content-level checks (intent fit, depth, information gain).
4. Report pattern findings ("all 40 product pages share one description shape") with the count of affected URLs, then the page-specific exceptions.
5. Prioritize by traffic or revenue potential: high-impression pages with low CTR or positions 4-15 usually return the most per hour of work.

## Worked example (abbreviated)

Query: "best running shoes for flat feet". Top 10: eight listicle reviews, two retailer category pages, so strong consensus for review listicles.

Page audited: a product page for one shoe.
- S1 Critical: page type mismatch (single product vs review listicles). Cap at 50.
- T2 High: title "Model X Runner | Brand" does not mention flat feet or comparison.
- C5 High: no testing data; the competitors show gait photos and mileage.
- CT1 High: 18,000 impressions, CTR well below the site's own average at position 9.

Recommendation: create a "Best running shoes for flat feet (tested)" guide with methodology, original photos, comparison table, and the product as one pick; link the product page to the guide and re-target the product page to its brand-plus-model query. Expected outcome: the guide competes for the listicle SERP while the product page stops being a weak fit for it.

## Common false positives to avoid

- Flagging a missing meta description as a ranking problem (it affects snippets only).
- Calling a short page thin when the query wants a quick answer, a tool, or a contact detail.
- Calling two ranking URLs cannibalization when they serve different intents.
- Recommending a URL change for cosmetic reasons on a page that already ranks.
- Recommending FAQ or HowTo markup for rich results.
- Treating exact keyword matches or density targets as requirements; Google understands synonyms and entities.
