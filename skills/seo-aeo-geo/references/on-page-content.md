# On-Page and Content Quality Reference

Purpose: audit a single page (live URL, saved HTML, or source/CMS template) for on-page SEO elements, content helpfulness, search-intent fit, and click-through appeal, and score it 0-100.

Plain-English glossary (first use):
- SERP: the search engine results page, the list of results Google shows for a query.
- Title tag / title link: the `<title>` in the page code; Google shows it (or a rewrite of it) as the blue clickable "title link".
- Meta description: a short summary in the page code that Google may show as the grey "snippet" under the title link.
- H1, H2, H3: heading levels. H1 is the main page heading; H2s are section headings.
- Canonical: the one URL you tell search engines is the "main" version of a page.
- CTR (click-through rate): clicks divided by impressions (times your result was shown).
- YMYL ("Your Money or Your Life"): topics where bad information could seriously hurt someone's health, money, safety or society. See eeat.md.
- Search Console: Google's free tool that shows how your site appears and performs in Google Search.

## How to use this file

1. Identify the page type (homepage, service, product, category, blog/guide, comparison, landing, location, tool) and the primary query it should win. If no keyword is given, infer it from the overlap of title, H1 and first 200 words, and label it "inferred".
2. Run the checklist below. Take lengths and counts from a parser or script when one is available; do not recount by hand.
3. Label every metric Measured (tool, crawl, Search Console export), User-provided, or Estimated (model judgment). Never present an estimate as measured. If data is missing, mark the check N/A, not Pass.
4. Use judgment on context: `noindex` on a thank-you page is intended; a short contact page is not "thin"; two H1s rarely matter on their own.
5. Score with the rubric at the end and list fixes by severity, then by effort.
6. For every High or Critical finding, copy the matching recipe from "How to fix, step by step" and fill in the placeholders with the site's real data. Never invent facts (prices, years, credentials, test results) to fill a placeholder; if the data is unknown, say so and ask the owner.

Severity scale used throughout:
- Critical: blocks indexing or ranking for the target query, or misleads users. Fix before anything else.
- High: materially limits ranking, CTR, or usefulness.
- Medium: clear improvement, moderate impact.
- Low: polish or best practice.

Accuracy notes (what Google actually says):
- Google sets no character limit for titles or meta descriptions. Both are cut off in results "as needed, typically to fit the device width" [source](https://developers.google.com/search/docs/appearance/title-link) [source](https://developers.google.com/search/docs/appearance/snippet). The 30-60 character and 120-160 character ranges below are display-truncation rules of thumb (titles are cut by pixel width, roughly 580-600 px on desktop, rule of thumb). Say "may be truncated", never "too long for Google".
- Google may rewrite the title link. Its documented triggers are: half-empty titles, obsolete titles (old year), inaccurate titles, micro-boilerplate (near-identical titles across pages), no clear main heading, a language/script mismatch, and a repeated site name [source](https://developers.google.com/search/docs/appearance/title-link).
- Snippets come mainly from page content; Google uses the meta description when it describes the page more accurately than on-page text, and the snippet can change per query [source](https://developers.google.com/search/docs/appearance/snippet). Google documents the meta description as a snippet control, not as a ranking signal: treat it as a CTR lever only.
- There is no target keyword density. Unnatural repetition is "keyword stuffing", a named Google spam policy [source](https://developers.google.com/search/docs/essentials/spam-policies).
- Word count is not a ranking target. Google's helpful-content guidance asks: "Are you writing to a particular word count because you've heard or read that Google has a preferred word count? (No, we don't.)" [source](https://developers.google.com/search/docs/fundamentals/creating-helpful-content). Word-count floors in this file are rules of thumb for spotting thin pages only.
- The separate "helpful content system" no longer exists as its own system; Google says it became part of its core ranking systems in March 2024 [source](https://developers.google.com/search/docs/appearance/ranking-systems-guide) [source](https://developers.google.com/search/blog/2024/03/core-update-spam-policies).

---

## Checklist

### 1. Title tag

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| T1 | Exactly one `<title>` exists and is non-empty | View source or parsed HTML; in code, check the head component/template renders one title | Pass: one non-empty title. Fail: missing, empty, or duplicated tags | Render one title per page from the CMS field, with a sensible fallback (recipe T1) | Critical |
| T2 | Title describes the page and contains the primary topic, ideally near the start | Compare title with H1 and target query | Pass: topic is clear in the first ~40 characters (rule of thumb). Fail: generic ("Home", "Untitled", "Products") | Lead with the topic, then the differentiator, then the brand (recipe T2) | High |
| T3 | Title is unique across the site | Crawl export (Screaming Frog, Sitebulb or similar) or `SELECT title, COUNT(*)` on CMS data. Note: Search Console no longer has a duplicate-title report; use a crawler | Pass: unique. Fail: shared with other indexable URLs (Google calls near-identical titles "micro-boilerplate" and may rewrite them) | Write page-specific titles; fix template that injects a single site title (recipe T3) | High |
| T4 | Length is roughly 30-60 characters (rule of thumb) | Character count; pixel preview tool if available | Pass: 30-60. Fail: under 30 (wasted space) or over ~60 (likely truncated) | Trim filler words and repeated brand; move brand to the end with a separator | Medium |
| T5 | No keyword stuffing or boilerplate repetition | Read it aloud; count repeats of the same term | Pass: each key term appears once. Fail: "Plumber - Plumbing - Plumbers" pattern | Rewrite as one natural phrase (recipe T2) | High |
| T6 | Title promise matches the content delivered | Read title, then first screen of content | Pass: content delivers exactly what the title promises. Fail: clickbait, wrong year, wrong offer | Align title with content or update content to match (recipe T6) | High |
| T7 | Title format suits the intent of the SERP | Look at top results: do they use "best", "vs", year, price, "near me", "how to"? | Pass: modifiers that match intent are used where true. Fail: informational title on a transactional SERP or the reverse | Add accurate modifiers (year only if content is genuinely current) | Medium |

### 2. Meta description

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| M1 | A meta description exists on key indexable pages | View source / template | Pass: present. Fail: missing (Google builds a snippet from page text instead) | Add a page-specific description; Google suggests prioritizing the home page and popular pages if you cannot do every page [source](https://developers.google.com/search/docs/appearance/snippet) | Medium |
| M2 | Unique and written for this page | Crawl for duplicates; check for templated shape (opens by repeating the title, ends with a stock CTA like "Try it free!") | Pass: unique wording and shape. Fail: duplicated or templated site-wide | Write per page; for large catalogs, generate from real page attributes (price, specs, count). Google says programmatic descriptions are fine if readable and varied | Medium |
| M3 | Roughly 120-160 characters (rule of thumb) | Character count | Pass: in range. Fail: much shorter (weak pitch) or longer (truncated) | Put the key benefit and query terms in the first 120 characters | Low |
| M4 | Summarizes the answer or offer and gives a reason to click | Read it as a searcher | Pass: states a specific benefit, proof point, or what the user gets. Fail: vague ("Welcome to our website") or a keyword list | Add a concrete detail: number, price, timeframe, outcome | Medium |
| M5 | Accurate: does not promise what the page does not have | Compare with content | Pass: accurate. Fail: misleading (free when it is not, discounts that expired) | Correct it; misleading snippets also hurt trust (recipe M5) | High |

### 3. Headings

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| H1 | One visible H1 that states the page topic | DOM inspection of main content (ignore logo or nav H1s added by themes, but note them) | Pass: one clear H1. Fail: none, or H1 is the logo/site name only | Make the page heading the H1; demote theme H1s (recipe H1). Google recommends making the main title visually prominent, such as with the first `<h1>` [source](https://developers.google.com/search/docs/appearance/title-link) | High |
| H2 | H1 and title are consistent (not necessarily identical) | Compare strings | Pass: same topic and promise. Fail: unrelated | Align wording | Medium |
| H3 | Heading hierarchy is logical in main content (H2 under H1, H3 under H2) | Outline the headings | Pass: no skipped levels used for styling. Fail: H4 used for big text, H2 inside cards for design | Use CSS for size; keep levels semantic | Low |
| H4 | H2s cover the sub-questions searchers ask | Compare H2 list against People Also Ask, related searches, competitor outlines | Pass: main sub-intents each have a section. Fail: major sub-intent missing | Add sections for missing sub-questions | Medium |
| H5 | Headings are descriptive, not decorative | Read headings alone as a table of contents | Pass: you can understand the page from headings. Fail: "Introduction", "More info", "Why us?" everywhere | Rewrite headings as statements or questions that carry meaning | Low |

### 4. URL slug

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| U1 | Short, readable, hyphen-separated, lowercase | Inspect URL | Pass: `/blue-widgets/`. Fail: IDs only, underscores, uppercase, session or tracking parameters | Fix for new pages; for existing ranked pages change only with a 301 and updated internal links | Low |
| U2 | Slug describes the topic without stuffing or dates that will age | Inspect URL | Pass: `/guide/roof-repair-cost/`. Fail: `/best-roof-repair-cost-roof-repair-2023/` | Remove years and repeats from evergreen slugs | Low |
| U3 | One canonical URL per piece of content | Check `rel=canonical`, trailing slash, case, parameter variants | Pass: variants redirect or canonicalize to one URL. Fail: several indexable variants | Pick one form; 301 or canonicalize others (recipe U3) | High |
| U4 | Do not change a working URL for cosmetic reasons | Check rankings/backlinks before renaming | Pass: only renamed with a clear benefit and redirects. Fail: renamed without 301 | Restore or add 301 redirect (recipe U4) | Critical (if broken) |

### 5. Internal links and anchor text

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| L1 | Page is not orphaned: at least one crawlable internal link points to it | Crawl inlinks; compare sitemap URLs to crawled URLs | Pass: linked from relevant pages. Fail: only in sitemap or nowhere | Link from hub/category and related articles (recipe L1) | High |
| L2 | Important pages are within about 3 clicks of the homepage (rule of thumb) | Crawl depth report | Pass: 3 or fewer. Fail: deep pages that should rank | Add links from hubs, nav, or related-content modules | Medium |
| L3 | Links are real `<a href>` elements, not JS click handlers | Inspect DOM; in code, check router link components render `href`. Google says it "can only crawl your link if it's an `<a>` HTML element" with an `href` [source](https://developers.google.com/search/docs/crawling-indexing/links-crawlable) | Pass: crawlable anchors. Fail: `onclick` or buttons only | Render proper anchors (recipe L3) | High |
| L4 | Anchor text is descriptive and varied | List inbound and outbound anchors | Pass: describes the target ("roof repair cost guide"). Fail: "click here", "read more", or the same exact-match anchor everywhere | Rewrite anchors naturally; vary phrasing | Medium |
| L5 | Page links out to its own cluster (pillar, siblings, next step) | Read outbound internal links | Pass (rule of thumb): long guide 5-10, service page 3-5, product 2-4 relevant links. Fail: no contextual links | Add contextual links in body copy, not only in footers | Medium |
| L6 | No broken internal links or redirect chains | Crawl status codes | Pass: all 200. Fail: 4xx or multiple redirect hops | Update links to final URLs | Medium |
| L7 | External links point to credible, relevant sources where claims need support | Inspect outbound links | Pass: primary sources. Fail: none on a fact-heavy page, or links to spammy sites | Cite primary sources; mark paid and affiliate links with `rel="sponsored"` (`rel="nofollow"` is also accepted) [source](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links) | Medium |

### 6. Images and media

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| I1 | Informative images have descriptive `alt` text; decorative images have `alt=""` | Parse `<img>` tags; in code, check components require an alt prop | Pass: alt describes the image subject. Fail: missing, filename, "image", or stuffed keywords | Write what the image shows; keyword only where it fits naturally [source](https://developers.google.com/search/docs/appearance/google-images) | Medium |
| I2 | File names are descriptive | Inspect `src` | Pass: `red-trail-shoe-side.webp`. Fail: `IMG_0042.jpg` | Rename on upload going forward | Low |
| I3 | Images are sized and compressed; modern format served | Check served bytes and content type (a `.jpg` URL may serve WebP) | Pass (rule of thumb): under ~200 KB typical. Fail: over 500 KB on content images | Compress, resize, serve WebP/AVIF | Medium |
| I4 | `width`/`height` set; hero image not lazy-loaded | Inspect markup | Pass: dimensions present, main above-the-fold image loads eagerly. Fail: layout shift or lazy hero | Add dimensions; remove lazy loading from the first visible image | Medium |
| I5 | Original images where experience matters (reviews, how-to, case studies) | Reverse-image search or look for stock watermarks/style | Pass: own photos, screenshots, charts. Fail: only stock images | Replace at least the key image with an original one | Medium |

### 7. Search intent and SXO (page type versus SERP)

SXO means "search experience optimization": making sure the page is the kind of page searchers want, not just technically correct. A page can be technically perfect and still fail because it is the wrong type of page for the query.

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| S1 | Page type matches the dominant result type in the top 10 | Classify each top-10 result (product, category, guide, listicle, comparison, tool, video, local). Rule of thumb: over 60% one type = strong consensus; 40-60% mixed; under 40% fragmented | Pass: same type as consensus. Fail: blog post targeting a SERP of product pages, or product page on an informational SERP | Build or re-target the right page type; do not keep polishing the mismatched one (recipe S1) | Critical (blog vs product), High (other mismatches) |
| S2 | Intent type is clear: informational, commercial investigation, transactional, navigational, local | Read the SERP and page | Pass: page serves that intent first. Fail: hard sell on a "how does X work" query | Lead with the intent; move secondary intent lower (recipe S3) | High |
| S3 | Direct answer appears early | Read first 150 words / first screen | Pass: core answer or offer visible without scrolling far. Fail: long preamble, story, or hero with no substance | Put a 1-3 sentence answer or the key offer at the top (recipe S3) | High |
| S4 | Format matches SERP features | Note featured snippet type (paragraph, list, table), video carousel, image pack, People Also Ask | Pass: page offers the expected format. Fail: SERP shows tables and page has prose only | Add the matching format (comparison table, numbered steps, video) | Medium |
| S5 | Each main persona can find their answer in about 10 seconds and has a clear next step | Derive 3-5 personas from PAA, ads, related searches; check relevance, clarity, trust, action for each | Pass: each scored acceptable. Fail: a key persona has no path | Add sections, CTAs, or jump links for the weakest persona | Medium |
| S6 | Above-the-fold content serves the query, not ads or interstitials | Mobile viewport screenshot | Pass: content visible. Fail: intrusive pop-up, ad wall | Remove or delay interstitials (recipe S6) | High |

### 8. Content depth and helpfulness

Helpfulness is assessed by Google's core ranking systems (the standalone helpful content system became part of core ranking in March 2024 [source](https://developers.google.com/search/docs/appearance/ranking-systems-guide)). Use Google's "Who, How, Why" questions as the frame; Google calls "Why" "perhaps the most important question" [source](https://developers.google.com/search/docs/fundamentals/creating-helpful-content).

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| C1 | Who: it is clear who created the content | Byline, author page, or clear organizational owner | Pass: visible. Fail: anonymous where readers would expect an author | Add byline and author page (recipe C1; full kit in eeat.md) | High (Critical for YMYL) |
| C2 | How: creation process is explained where readers would ask (testing method, data source, AI assistance) | Look for methodology or "how we tested" | Pass: present where relevant. Fail: product review with no testing evidence | Add a short methodology section | Medium |
| C3 | Why: the page exists to help people, not mainly to attract search clicks | Judge: is it written to a word count, on a topic the site has no expertise in, or republished only to look fresh? | Pass: clear user purpose. Fail: search-first content | Merge, rewrite with genuine value, or remove (recipe C3) | High |
| C4 | Covers the main sub-questions and edge cases | Compare against PAA, top competitors, and customer questions | Pass: covers needed sub-topics, including when advice does not apply. Fail: covers only the obvious | Add missing sections; add "who this is not for" | Medium |
| C5 | Offers information gain: something not on the other ranking pages | Compare with top 3-5 results. Google asks whether content provides "original information, reporting, research, or analysis" and "substantial value when compared to other pages in search results" [source](https://developers.google.com/search/docs/fundamentals/creating-helpful-content) | Pass: original data, examples, photos, tools, or expert view. Fail: rewritten consensus | Add first-party data, a worked example, a template, or an expert quote (recipe C5) | High |
| C6 | Specific rather than generic: names, numbers, versions, prices, dates | Scan for vague phrasing ("many experts", "studies show") | Pass: precise and sourced. Fail: vague claims | Replace with named sources and exact figures | Medium |
| C7 | Factually accurate and internally consistent | Spot-check verifiable claims; look for contradictions | Pass: no errors found. Fail: errors or contradictions | Correct and note the update (recipe C7) | Critical for YMYL, High otherwise |
| C8 | Not mass-produced without oversight | Look for repetitive templates across pages, generic phrasing, no original insight | Pass: edited, specific, unique. Fail: many pages made mainly to rank with little value. Google's "scaled content abuse" spam policy covers this however the pages are made, explicitly including "using generative AI tools or other similar tools to generate many pages without adding value for users" [source](https://developers.google.com/search/docs/essentials/spam-policies) | Consolidate and rewrite; add human review (recipe C8) | High |
| C9 | No hidden text or hidden links | Compare rendered text to HTML; check CSS-hidden blocks (accordions and tabs that users can open are fine) | Pass: none. Fail: text hidden for search engines only ("hidden text and link abuse" spam policy) | Remove (recipe C9) | Critical |

Word-count floors (rule of thumb, for spotting thin pages only; compare to the SERP, never pad to hit them): homepage ~500, service ~800, product ~400 unique, category ~400 unique intro plus listings, blog/guide ~1,500 for competitive informational queries, landing ~600, location ~500-600 with mostly unique local content.

### 9. Readability and structure

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| R1 | Reading level suits the audience | Flesch Reading Ease or grade level (rule of thumb: 60+ / grade 8-9 for general audiences; technical audiences can go lower) | Pass: fits audience. Fail: dense jargon for consumers | Shorter sentences, define terms on first use | Low |
| R2 | Paragraphs are short and single-topic | Scan | Pass: mostly 2-5 sentences. Fail: walls of text | Split and add subheadings | Low |
| R3 | Lists, tables, and summaries used where content is parallel | Scan | Pass: steps numbered, comparisons in tables, key takeaways near top. Fail: comparisons buried in prose | Convert to lists/tables; add a short summary | Medium |
| R4 | Long pages have a table of contents with jump links | Check pages over ~1,500 words | Pass: present. Fail: absent | Add anchored TOC | Low |
| R5 | Mobile readable: font size, tap targets, no horizontal scroll | Mobile viewport | Pass: readable. Fail: tiny text, overflowing tables | Responsive tables, base font 16 px | Medium |

### 10. Freshness and dates

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| F1 | Articles show a published date and, if substantially revised, an updated date | Visible text plus `datePublished`/`dateModified` in Article schema. Google asks for a prominent visible date, labelled ("Published", "Last updated"), that matches the structured data [source](https://developers.google.com/search/docs/appearance/publication-dates) | Pass: visible and consistent with schema. Fail: missing, or schema and visible dates disagree | Show both; keep schema in sync | Medium |
| F2 | Date changes reflect real updates | Compare old and new versions (Wayback Machine, CMS revisions) | Pass: content changed meaningfully. Fail: date bumped with no change. Google asks: "Are you changing the date of pages to make them seem fresh when the content has not substantially changed?" [source](https://developers.google.com/search/docs/fundamentals/creating-helpful-content). The December 2026 rater guidelines update is reported to add guidance that fake dates making old content look new deserve Low or Lowest ratings (secondary reports; check the PDF) [source](https://www.seroundtable.com/google-search-quality-raters-guidelines-updated-42734.html) | Only update the date when content changes; note what changed (recipe F2) | High |
| F3 | Time-sensitive facts are current (prices, laws, specs, "best of" years, screenshots) | Spot-check | Pass: current. Fail: outdated presented as current | Refresh on a schedule (rule of thumb): news in days, pricing/compliance monthly to quarterly, evergreen guides yearly (recipe F3) | High (Critical for YMYL) |
| F4 | Decaying pages are identified | Search Console: clicks down over 3-6 months with stable impressions or falling position | Pass: monitored. Fail: no refresh process | Refresh, expand, or consolidate decaying pages | Medium |

### 11. Thin and duplicate content

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| D1 | Main content is substantially unique on the site | Compare body text similarity across pages (shingling, crawler near-duplicate report) | Pass: mostly unique. Fail: near-identical pages differing only by city, color, or keyword | Merge, canonicalize, or add genuinely distinct content (recipe D1) | High |
| D2 | Not a doorway pattern (many location or "X for Y" pages with swapped names) | Count template pages; inspect differences. Google's "doorway abuse" policy covers pages "created to rank for specific, similar search queries" that funnel users elsewhere [source](https://developers.google.com/search/docs/essentials/spam-policies) | Pass: each has local or segment-specific substance. Fail: only the name changes | Keep pages with real local presence and unique info; noindex or remove the rest (recipe D2). Rule of thumb: treat 30+ such pages as a warning and 50+ as needing explicit justification | Critical |
| D3 | Content is not copied from other sites without added value | Search exact sentences in quotes | Pass: original or properly quoted and attributed. Fail: scraped or spun (Google's "scraping" spam policy) | Rewrite with original value, or canonical to source for syndicated content (recipe D3) | Critical |
| D4 | Low-value URL types are kept out of the index (tag pages, internal search results, empty categories, faceted combinations) | Crawl indexable URLs by type | Pass: controlled. Fail: thousands of thin indexable URLs | Noindex, consolidate, or block faceted crawling (recipe D4) | High |

### 12. Keyword cannibalization

"Cannibalization" means two or more of your own pages compete for the same search intent, so Google keeps swapping which one it shows and neither ranks as well as one strong page would.

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| K1 | One primary page per search intent | Search Console Performance: filter a query, switch to the Pages tab; two or more URLs sharing impressions or swapping positions over time indicates competition. Also `site:example.com "topic"` | Pass: one clear page per intent. Fail: several pages with the same intent trading positions | Follow the cannibalization procedure (recipe K1) | High |
| K2 | Titles and H1s of related pages target distinct intents | List titles in the cluster | Pass: distinct angles. Fail: near-identical titles | Differentiate titles and content angles | Medium |
| K3 | Internal anchors point the target query to the chosen page | Check anchors using the query | Pass: consistent target. Fail: same anchor points to several URLs | Repoint anchors to the primary page | Medium |
| K4 | Do not mislabel as cannibalization: different intents legitimately ranking (for example a product page and a guide) | Check whether the SERP shows both types | Pass: different intents. Fail: N/A | Leave alone if both serve distinct intents | Low |

### 13. CTR improvement

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| CT1 | Pages with high impressions and low CTR for their position are identified | Search Console: sort by impressions; compare each page's CTR to the site's own average CTR at that position (public CTR curves vary widely) | Pass: reviewed. Fail: never reviewed | Prioritize rewriting title/description for these pages (recipe CT1) | High |
| CT2 | Title offers a specific, true hook: number, outcome, year (if current), price, format | Compare with competitors in the same SERP | Pass: differentiated. Fail: same phrasing as every competitor | Test a more specific title; measure 2-4 weeks before and after (rule of thumb) | Medium |
| CT3 | Google is not rewriting the title | Compare the shown title in search with the HTML title | Pass: shown as written. Fail: rewritten. Check Google's listed triggers: half-empty, obsolete, inaccurate, micro-boilerplate, unclear main heading, language mismatch, repeated site name [source](https://developers.google.com/search/docs/appearance/title-link) | Make the title concise, current, and consistent with the H1 | Medium |
| CT4 | Eligible rich results are used correctly (Product, Review snippet, Breadcrumb, Video, Article) | Rich Results Test; Search Console enhancement reports | Pass: valid markup that matches visible content. Fail: invalid or misleading markup | Fix markup. Do not recommend FAQ or HowTo markup for rich results: HowTo rich results stopped showing in September 2023 [source](https://developers.google.com/search/blog/2023/08/howto-faq-changes), and FAQ rich results stopped showing in Google Search from May 7, 2026 [source](https://developers.google.com/search/updates). Several other types (for example course info, estimated salary, vehicle listing, practice problem) were also retired in 2025-2026 | Medium |
| CT5 | Favicon, site name, and breadcrumb display correctly | Check a live SERP | Pass: correct. Fail: generic or wrong | Set favicon, WebSite schema with `name` [source](https://developers.google.com/search/docs/appearance/site-names), BreadcrumbList | Low |

### 14. Technical items to confirm on the page (light pass)

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| X1 | Page is indexable: 200 status, no `noindex` in meta or `X-Robots-Tag`, not blocked in robots.txt | Headers, source, robots.txt report in Search Console, URL Inspection | Pass: indexable. Fail: blocked by mistake | Remove the block (recipe X1) | Critical |
| X2 | Canonical points to itself or to the intended preferred URL | Source | Pass: correct. Fail: points to another page or homepage by template error | Fix template (recipe X2) | Critical |
| X3 | Main content is present in rendered HTML (JS-rendered content loads without user interaction) | Compare raw HTML with rendered DOM; URL Inspection "View crawled page" | Pass: content visible to Google. Fail: empty shell | Server-render or pre-render main content (recipe X3) | High |
| X4 | Open Graph title, description, image present | Source | Pass: present. Fail: missing | Add for social sharing | Low |

---

## How to fix, step by step (High and Critical checks)

Every template uses placeholders in square brackets. Replace them only with facts the owner confirms. If a fact is not known (a price, a year, a test result), leave it out rather than guess.

### Titles: T1, T2, T3, T5, T6

Recipe T1 (missing or duplicate `<title>`):
1. View source (Ctrl+U) and search for `<title`. Count matches.
2. If zero: open the SEO title field in the CMS (WordPress: Yoast/Rank Math box; Shopify: "Search engine listing"; custom code: the head/layout component) and fill it.
3. If two or more: a theme and an SEO plugin are both printing one. Turn off the title output in one of them (usually the theme).
4. Set a page-specific fallback in the template: `[Page name] | [Brand]`, never the bare site name.
5. Verify: reload, view source, exactly one `<title>`; then URL Inspection > Test live URL.

Recipe T2 / T5 (generic or stuffed title). Pattern: `[Primary topic]: [specific benefit or angle] | [Brand]`.

| Before | After |
|---|---|
| `Home` | `[Service] in [City] - [real proof point, e.g. years trading] \| [Brand]` |
| `Plumber - Plumbing - Plumbers Denver` | `Emergency Plumber in Denver, Open [hours] \| [Brand]` |
| `Products` | `[Product category] for [audience] \| [Brand]` |
| `Blog post 14` | `How to [task]: [number] steps for [audience]` |

Steps: (1) write the topic the searcher typed first, (2) add one true differentiator, (3) put the brand last after a separator, (4) read it aloud: each key word once, (5) check the H1 says the same thing in different or identical words.

Recipe T3 (duplicate titles across many pages):
1. Export all titles from a crawler; sort and count duplicates.
2. Group duplicates by template (for example 200 product pages all titled with the shop name).
3. Fix the template, not each page: build the title from page fields, for example `[product name] - [key attribute] | [Brand]`.
4. For remaining hand-written duplicates, rewrite the weaker page's title to its distinct angle, or merge (see recipe K1).
5. Recrawl; target zero duplicates among indexable URLs.

Recipe T6 (title promise does not match content):
- If the title says "2026 prices" but prices date from 2024: update the prices with real current figures, or remove the year from the title.
- If the title promises "10 tools" and the page lists 7: change the number, or add genuine items.
- Before: `Free [Tool] - No Signup` (signup required). After: `[Tool]: Free 14-Day Trial` only if that is the real offer; otherwise state the actual offer.

### Meta description: M5

Recipe M5 (misleading description):
1. List every claim in the description (free, discount, delivery time, count).
2. Check each against the page. Delete any claim the page does not support.
3. Rewrite with this shape: sentence 1 answers or frames the query; sentence 2 gives one true proof point; end with an action written for this page.

Before: `Welcome to our website. We offer the best services at the lowest prices. Call now!`
After: `[Service] in [area] for [audience]. [True proof point: e.g. number of jobs, guarantee, response time]. See prices and book online.`

### Headings: H1

Recipe H1:
1. In the browser console run `document.querySelectorAll('h1')` and note each.
2. If the logo or site name is the only H1, change the logo wrapper to a `<div>` or `<p>` in the theme header.
3. Make the page heading (the CMS "title" field) the H1.
4. If cards or widgets use H1 for size, switch them to `<p>` or `<h3>` with a CSS class.
5. Before: `<h1>[Brand]</h1>` ... `<h2>Welcome!</h2>`. After: `<h1>[Primary topic stated plainly]</h1>`.

### URLs: U3, U4

Recipe U3 (several versions of one page indexable):
1. Test each variant: `http://`, `https://`, `www.`/non-www, trailing slash/no slash, uppercase, `?utm_` parameters.
2. Choose one preferred form for the whole site.
3. 301-redirect host and protocol variants at the server or CDN.
4. Add `<link rel="canonical" href="[preferred URL]">` on every page, pointing to itself.
5. Update internal links and the sitemap to list only preferred URLs.
6. Verify: URL Inspection shows "Google-selected canonical" equals your preferred URL (may take days).

Recipe U4 (URL changed without redirect):
1. Find the old URL (Search Console Pages report "Not found (404)", old sitemap, Wayback Machine).
2. Add a single-hop 301 from old URL to new URL.
3. Update internal links to point straight at the new URL.
4. Verify with `curl -I [old URL]`: expect `301` and `location: [new URL]`, then `200` at the new URL.

### Links: L1, L3

Recipe L1 (orphan page):
1. Pick 3-5 existing pages on the same topic that already get traffic (Search Console > Pages).
2. In each, add one sentence-level link with a descriptive anchor: `<a href="[/target-url/]">[descriptive phrase]</a>`.
3. Add the page to its hub or category page and to the sitemap.
4. Recrawl and confirm the inlink count is above zero.

Recipe L3 (JavaScript-only links):
- Before: `<span onclick="go('/pricing')">Pricing</span>`
- After: `<a href="/pricing">Pricing</a>` (framework link components such as Next.js `<Link>` render this already; check the output HTML).

### Intent: S1, S2, S3, S6

Recipe S1 (wrong page type):
1. Search the target query in a private window (or use SERP data). Classify the top 10 results by type.
2. If most results are a different type from your page, do not rewrite the current page into something it is not. Instead:
   a. Create the page type the SERP rewards (for example a comparison guide).
   b. Link your existing page from it as one option.
   c. Re-target the existing page to the query it does fit (for example the brand-plus-model query).
3. Re-check the SERP in 4-8 weeks (rule of thumb); intent can also shift.

Recipe S3 (answer buried):
- Before (intro): `Since the dawn of time, homeowners have wondered about roofs. In this article we will explore...`
- After (intro): `A [roof repair type] in [area] typically costs [range from the business's own job data] in [year]. The main factors are [factor 1], [factor 2] and [factor 3]. This guide covers [what], [what] and when to replace instead of repair.`
- Pattern: answer in 1-3 sentences, then who it is for, then what the page covers.

Recipe S6 (interstitial covers content):
1. Load the page on a phone-sized screen. If a pop-up covers the main content on arrival, change it to a slim banner, or trigger it later (for example on exit intent or after scrolling).
2. Keep legally required banners (cookies, age checks) but make them compact.

### Content: C1, C3, C5, C7, C8, C9

Recipe C1 (no visible author): add a byline under the H1 that links to an author page. Copy the author-box HTML and Person JSON-LD from eeat.md (section "Author box and author page kit").

Recipe C3 (page exists mainly for search):
1. Ask: would we publish this if search engines did not exist? Does our business have real knowledge here?
2. If yes: rewrite around a real reader task and add the business's own data or experience.
3. If no: merge useful parts into a stronger page and 301 the URL, or remove it (410 or 404) if it has no traffic or links.

Recipe C5 (no information gain): add at least one of the following, using only real material:
- A table of the business's own numbers (prices charged, timings, results) with the date range.
- A worked example from a real job or customer (with permission or anonymized).
- Original photos or screenshots of the process.
- A downloadable checklist or calculator.
- A quote from a named in-house expert.

Recipe C7 (factual errors):
1. List every checkable claim (numbers, laws, dates, specs).
2. Check each against a primary source (official site, statute, manufacturer doc).
3. Correct errors, link the source next to the claim, and add a dated note at the end: `Updated [date]: corrected [what changed].`
4. For YMYL pages, have a qualified reviewer sign off (see eeat.md).

Recipe C8 (mass-produced pages):
1. Export the page group; sort by clicks over 12 months.
2. Pages with no clicks, no links and no unique content: merge into a stronger page (301) or remove.
3. Pages worth keeping: rewrite with unique facts, a named editor, and a human review step before publishing.
4. Stop the generator or template that produced them until a review step exists.

Recipe C9 (hidden text): delete text hidden with `display:none`, off-screen positioning, white-on-white, or zero font size when users can never reveal it. Accordions and tabs users can click open are fine.

### Freshness: F2, F3

Recipe F2 (fake freshness):
1. Turn off any plugin or script that auto-updates the "Last updated" date on every save.
2. Change the date only after a meaningful edit (new facts, new sections, corrected errors).
3. Add a short change note: `Last updated [date]: [what changed].`
4. Keep `dateModified` in schema equal to the visible "Last updated" date.

Recipe F3 (stale facts): create a simple sheet: URL, time-sensitive facts on it, source for each, review interval, next review date, owner. Review on schedule and log each check.

### Duplicates: D1, D2, D3, D4

Recipe D1 (near-duplicates): pick the best page per topic, merge unique details from the others into it, 301 the others to it, update internal links.

Recipe D2 (doorway location pages):
1. List all location pages. For each, mark whether the business has a real presence there (office, staff, regular jobs).
2. Keep pages with real presence and add local substance: address or service radius, local photos, local jobs done, local staff, directions, local prices if different.
3. For areas served without presence, replace many thin pages with one "Areas we serve" page listing them.
4. 301 the removed pages to that page or to the nearest real location page.

Recipe D3 (copied content): rewrite in your own words with your own examples, or, for content you are allowed to syndicate, add a link to the original and ask the original publisher whether a canonical is appropriate.

Recipe D4 (thin URL types): set `noindex` on internal search results and thin tag archives; remove empty categories from navigation; stop faceted filter URLs from being linked and crawled (for example with robots.txt rules for parameter patterns) once they are already out of the index.

### Cannibalization: K1 (Search Console procedure)

1. In Search Console go to Performance > Search results. Set the date range to the last 3 months (or 16 months for seasonal topics).
2. Click "+ New" > Query > "Queries containing" and enter the target phrase.
3. Open the Pages tab. Note every URL with impressions for that phrase, with clicks, impressions, CTR and average position.
4. Switch the chart to "Compare" (previous period) or look at the Dates tab per URL: if two URLs alternate, or both sit in positions 8-30 with split impressions, that is likely cannibalization.
5. Confirm intent: search the phrase yourself. If the SERP shows both types (for example a guide and a product), it may not be cannibalization (check K4).
6. Choose the primary page using, in order: matches the SERP's page type, most external links, most conversions, most clicks.
7. Act on the other page(s):
   - Same intent, little unique value: move any unique content into the primary page, then 301 the old URL to it.
   - Same intent, must stay (for example a product page needed for sales): change its title, H1 and intro to a distinct intent, and link from it to the primary page with the target phrase as anchor.
8. Repoint internal links that use the target phrase so they all go to the primary page (K3).
9. Update the sitemap to remove redirected URLs.
10. Verify after 4-8 weeks (rule of thumb): repeat steps 2-4. Success is one URL holding most impressions for the phrase.

### CTR: CT1

Recipe CT1:
1. Search Console > Performance > Pages. Show clicks, impressions, CTR and position. Export.
2. Filter pages with position 1-10 and many impressions. Compare each page's CTR to the site's own average CTR for pages at a similar position.
3. For the five biggest gaps, search their main query and read the competing titles.
4. Rewrite the title (recipe T2) and description (recipe M5 shape) with a specific, true hook.
5. Record the change date. Compare the same page's CTR for 2-4 weeks before and after (rule of thumb), at a similar average position.

### Technical: X1, X2, X3

Recipe X1 (blocked by mistake):
1. URL Inspection: read "Indexing allowed?" and "Crawl allowed?".
2. Remove `<meta name="robots" content="noindex">` from the page or template; check the `X-Robots-Tag` header with `curl -I [URL]`.
3. WordPress: Settings > Reading > untick "Discourage search engines" if it is on in production.
4. Remove the robots.txt `Disallow` that covers the URL if it should be crawled.
5. Request indexing in URL Inspection.

Recipe X2 (wrong canonical): find where the template sets the canonical; make it output the page's own preferred URL. Check that paginated, filtered and translated pages do not all point at the homepage.

Recipe X3 (content only loads with JavaScript): compare "View page source" with the rendered page. If the main text is missing from the source, enable server-side rendering or static generation for that route, and confirm with URL Inspection > View crawled page > HTML.

---

## Page-level scoring rubric (0-100)

This rubric is this skill's own convention for prioritizing work, not a Google formula. Score each area from its checks: full points when all checks pass, partial when minor fails, zero when a Critical check in that area fails. Areas marked N/A are removed and the total is rescaled to 100.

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
- YMYL page with a factual error (C7 fail): cap at 39 (same gate as `eeat.md`).

Grade bands:
- 85-100 Strong: maintain, refresh on schedule, focus on links and CTR tests.
- 70-84 Good: fix the High items.
- 50-69 Needs work: fix intent and content gaps before metadata polish.
- Below 50 Poor: rethink the page type or consolidate with another URL.

Report format for each page:
1. Target query (stated or inferred) and page type versus SERP consensus.
2. Score table by area with evidence for each deduction.
3. Issues ordered Critical, High, Medium, Low. For each: Evidence, Why it matters (one plain sentence), Fix (exact rewrite or recipe), How to verify.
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
5. Prioritize by traffic or revenue potential: high-impression pages with low CTR or positions 4-15 usually return the most per hour of work (rule of thumb).

## Worked examples

### Example A (abbreviated): wrong page type

Query: "best running shoes for flat feet". Top 10: eight listicle reviews, two retailer category pages, so strong consensus for review listicles.

Page audited: a product page for one shoe.
- S1 Critical: page type mismatch (single product vs review listicles). Cap at 50.
- T2 High: title "Model X Runner | Brand" does not mention flat feet or comparison.
- C5 High: no testing data; the competitors show gait photos and mileage.
- CT1 High: 18,000 impressions, CTR well below the site's own average at position 9.

Recommendation: create a "Best running shoes for flat feet (tested)" guide with methodology, original photos, comparison table, and the product as one pick; link the product page to the guide and re-target the product page to its brand-plus-model query. Expected outcome: the guide competes for the listicle SERP while the product page stops being a weak fit for it.

### Example B (full report format): local service page with cannibalization

Site: a small plumbing business. Target query: "water heater installation [city]" (user-provided). Data: Search Console export, last 3 months (Measured); live page HTML (Measured); SERP check (Measured, one private-window search, location set to the city).

Finding 1. K1 Keyword cannibalization. Severity: High.
- Evidence: Search Console, query contains "water heater installation": `/services/water-heaters/` 2,140 impressions, average position 14.2; `/blog/how-much-does-water-heater-installation-cost/` 1,980 impressions, average position 16.8. The Dates view shows the two URLs alternating week to week. The SERP is mostly local service pages and a map pack, so both URLs are chasing the same transactional intent.
- Why it matters: Google keeps switching between two half-strong pages, so neither reaches the first page.
- Fix: keep `/services/water-heaters/` as the primary page (it matches the SERP type and has the booking form). Move the blog post's price table into the service page under an H2 "[City] water heater installation prices", using the business's own current price list. Re-target the blog post to "tank vs tankless water heater" (a distinct informational intent) with a new title and H1, and add a link from it to the service page with the anchor "water heater installation in [city]". Repoint the 6 internal links that use "water heater installation" so they all go to the service page.
- How to verify: in 6-8 weeks repeat the Search Console query filter; success is the service page holding most impressions for the phrase and a better average position. Also run URL Inspection on both URLs to confirm they are indexed.

Finding 2. T2 Generic title. Severity: High.
- Evidence: `<title>Services | [Brand]</title>` (Measured, view source). The H1 is "Our Services".
- Why it matters: searchers and Google cannot tell from the title that this page is about water heater installation in this city.
- Fix: Before `Services | [Brand]`. After `Water Heater Installation in [City] - [true proof point] | [Brand]`. H1: `Water Heater Installation in [City]`. Fill the proof point only with something the owner confirms (for example licence status or years in business).
- How to verify: view source shows the new title; after recrawl, search the query and check whether Google shows the title as written (CT3).

Not checked: backlinks (no link data), rendering on other devices.

## Common false positives to avoid

- Flagging a missing meta description as a ranking problem (it affects snippets only).
- Calling a short page thin when the query wants a quick answer, a tool, or a contact detail.
- Calling two ranking URLs cannibalization when they serve different intents.
- Recommending a URL change for cosmetic reasons on a page that already ranks.
- Recommending FAQ or HowTo markup for rich results (neither shows in Google Search any more; FAQ markup may still be harmless for other uses, but promise no rich result).
- Treating exact keyword matches or density targets as requirements; Google understands synonyms and entities.
- Calling a title "too long for Google"; say "may be truncated".

## Sources (checked 2026-12-12)

- Google Search Central, Creating helpful, reliable, people-first content: https://developers.google.com/search/docs/fundamentals/creating-helpful-content
- Google Search Central, Influencing title links: https://developers.google.com/search/docs/appearance/title-link
- Google Search Central, Control your snippets (meta descriptions): https://developers.google.com/search/docs/appearance/snippet
- Google Search Central, Spam policies for Google web search: https://developers.google.com/search/docs/essentials/spam-policies
- Google Search Central, Guide to Google Search ranking systems (helpful content system retired into core): https://developers.google.com/search/docs/appearance/ranking-systems-guide
- Google Search Central Blog, March 2024 core update and new spam policies: https://developers.google.com/search/blog/2024/03/core-update-spam-policies
- Google Search Central Blog, Changes to HowTo and FAQ rich results (2023): https://developers.google.com/search/blog/2023/08/howto-faq-changes
- Google Search Central, Latest documentation updates (FAQ rich results removed May-June 2026; other structured data retirements): https://developers.google.com/search/updates
- Google Search Central, Influence your byline dates: https://developers.google.com/search/docs/appearance/publication-dates
- Google Search Central, Qualify your outbound links: https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links
- Google Search Central, Make your links crawlable: https://developers.google.com/search/docs/crawling-indexing/links-crawlable
- Google Search Central, Image SEO best practices: https://developers.google.com/search/docs/appearance/google-images
- Google Search Central, Site names in Google Search: https://developers.google.com/search/docs/appearance/site-names
- Search Engine Roundtable report on the December 10, 2026 rater guidelines update (secondary source): https://www.seroundtable.com/google-search-quality-raters-guidelines-updated-42734.html
