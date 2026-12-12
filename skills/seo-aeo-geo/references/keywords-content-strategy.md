# Keywords and Content Strategy Reference

Purpose: find what people search for without paid tools, group it into a site structure that can win, plan and brief content, scale pages safely, earn links honestly, and keep content from decaying.

Plain-English glossary (used throughout):
- **Keyword / query**: the words someone types or says into a search engine.
- **SERP**: search engine results page, the page of results you see after searching.
- **Search intent**: what the person actually wants (learn, compare, buy, find a specific site).
- **Impressions**: how many times your page appeared in results. **Clicks**: how many times someone clicked it. **Average position**: the average ranking of your top result for that query (1 is the top). [source](https://support.google.com/webmasters/answer/7576553)
- **Cluster**: a group of related pages on one topic, linked together.
- **Cannibalization**: two of your own pages competing for the same search, so neither does well.

Numbers marked "(rule of thumb)" are practical guidelines from experience, not Google rules.

---

## 1. Keyword research without paid tools

Free sources, in order of usefulness:

| Source | What it gives | How to use it |
|---|---|---|
| Google Search Console (Performance > Search results) | Real queries, impressions, clicks and position for your own site | Set the date range up to the last 16 months; sort by impressions; find queries at position 8 to 30 (quick wins) and queries with impressions but no dedicated page (gaps). The screen and export show at most 1,000 rows. [source](https://developers.google.com/search/blog/2022/10/performance-data-deep-dive) |
| Google autocomplete | Real phrasing people type | Type the seed, then seed + each letter a to z, and "seed for", "seed vs", "how to seed", "is seed"; use a private or logged-out window so your history does not skew suggestions |
| People Also Ask (PAA) | Questions and sub-intents | Click 3 to 5 questions to make more appear; each question is a candidate heading or FAQ |
| Related searches (bottom of the results page) | Adjacent topics and modifiers | Feed back into autocomplete |
| The results page itself | Intent, format, competition | Note result types (guides, product pages, videos, forums, AI Overview), who ranks, and how old the pages are |
| Reddit, Quora, niche forums, Discord, product reviews | Pain points, real language, unanswered questions | Search Google for `site:reddit.com seed`; copy exact phrasing and recurring complaints |
| YouTube autocomplete and comments | Question-style and how-to demand | Good for tutorial and comparison topics |
| Competitor pages and sitemaps | Topic inventory | Read `/sitemap.xml`, category menus and top posts of 3 to 5 competitors; list topics they cover that you do not |
| Google Trends | Direction and seasonality | Compare up to 5 terms; check the 5-year view for decline and seasonal peaks |
| Bing Webmaster Tools Keyword Research; Google Ads Keyword Planner | Volume estimates | Keyword Planner is free to use but needs a Google Ads account with billing set up; [source](https://support.google.com/google-ads/answer/7337243) accounts with little or no ad spend often see wide ranges (rule of thumb). Treat numbers as relative, not exact |
| AI assistants (ChatGPT, Perplexity, Gemini, Google AI Mode) | Conversational sub-questions, entities mentioned | Ask the topic question; note which sources they cite and which sub-questions they answer |

### 1.1 Free keyword research walkthrough (about 2 hours for one topic)

You need: a Google account with Search Console set up for your site, a spreadsheet (Google Sheets or Excel), and a private browser window.

**Step 1. Write your seeds (10 minutes).**
List 5 to 15 short topics your business can genuinely help with. Use your product or service names, the problems customers mention, and questions your staff answer every week. Example format: `{{SERVICE}}`, `{{SERVICE}} cost`, `{{PROBLEM}} fix`.

**Step 2. Export your Search Console queries (15 minutes).**
1. Open search.google.com/search-console and pick your property (your site).
2. Left menu: Performance > Search results.
3. Click the Date filter at the top, choose Last 16 months, click Apply.
4. Make sure the Total clicks, Total impressions, Average CTR and Average position boxes are all switched on (click each box so it is coloured).
5. Below the chart, stay on the Queries tab.
6. Click the Export button (top right of the report, a download icon) and choose Google Sheets, Download Excel or Download CSV. [source](https://support.google.com/webmasters/answer/12919797)
7. Note: the export holds at most 1,000 rows, and very rare searches are hidden for privacy ("anonymized queries"), so totals in the chart will be higher than the sum of rows. [source](https://developers.google.com/search/blog/2022/10/performance-data-deep-dive)
8. Optional: to see which page ranks for a query, click + Add filter (or the filter icon), choose Query, enter the query, then switch to the Pages tab.

**Step 3. Collect Google autocomplete (20 minutes).**
1. Open a private or incognito window and go to google.com.
2. Type a seed slowly and copy every suggestion into your sheet (Source = "autocomplete").
3. Repeat with the seed plus each letter (`{{SEED}} a`, `{{SEED}} b` ...) and with question words: how, what, why, can, is, best, vs, for, near me, cost.
4. Do the same on YouTube's search box for how-to topics.

**Step 4. Collect People Also Ask and related searches (20 minutes).**
1. Search each seed.
2. In the People also ask box, click a question; new questions appear underneath. Click 3 to 5 of them.
3. Copy each question into the sheet (Source = "PAA").
4. Scroll to the bottom and copy the related searches.
5. Write one line on what kind of pages rank (guides, shops, videos, forums) in the Notes column.

**Step 5. Mine Reddit and forums (20 minutes).**
1. Search Google for `site:reddit.com {{SEED}}` and, if your niche has one, `site:{{FORUM_DOMAIN}} {{SEED}}`.
2. Open the 5 to 10 most active threads.
3. Copy the exact words people use for their problem, the questions that get many replies, and complaints about existing answers (Source = "Reddit").
4. Do not copy personal details about the posters; you only need the phrasing.

**Step 6. Clean and tag (20 minutes).**
1. Remove duplicates, off-topic terms and anything you cannot serve.
2. Merge plural and word-order variants into one row.
3. Fill in Intent (Section 2), Funnel stage and the priority score (Section 1.3).

**Step 7. Cluster and map (15 minutes).**
Group rows that need the same answer (Section 3.1), name each group after its strongest query, and decide: existing URL to improve, or new page.

### 1.2 Spreadsheet column layout

| Column | What goes in it | Example of the format |
|---|---|---|
| A Keyword | The exact query | `{{SEED}} cost` |
| B Source | GSC, autocomplete, PAA, related, Reddit, competitor, AI | `PAA` |
| C Intent | Informational, commercial, transactional, navigational, local | `commercial` |
| D Funnel stage | Awareness, consideration, decision | `consideration` |
| E GSC impressions (16 months) | From your export, blank if none | `{{NUMBER}}` |
| F GSC average position | From your export | `{{NUMBER}}` |
| G Ranking URL (yours) | Which of your pages shows, if any | `/{{PATH}}/` |
| H SERP format | What ranks now | `guides + video` |
| I Relevance (1 to 3) | Does it lead to what you sell | `3` |
| J Demand (1 to 3) | Autocomplete, PAA, Trends, impressions | `2` |
| K Winnability (1 to 3) | Small sites or forums ranking = easier | `2` |
| L Originality (1 to 3) | Can you add data, experience, tools | `3` |
| M Score | `=I*2+J+K+L` (relevance counts double) | formula |
| N Cluster | Group name | `{{CLUSTER_NAME}}` |
| O Primary or secondary | Primary = the page's main target | `primary` |
| P Target URL | Existing or planned page | `/{{CLUSTER}}/{{SLUG}}/` |
| Q Action | New page, improve, merge, ignore | `new page` |
| R Notes | Angle, gaps, forum language | free text |

### 1.3 Prioritizing without volume data

Score each candidate 1 to 3 on: business relevance (does it lead to the product), demand signal (autocomplete presence, PAA, Trends, Search Console impressions), winnability (forums, thin pages or small sites on page one suggest lower difficulty; dominant brands and government sites suggest higher), and your ability to add something original (data, experience, tools). Prioritize by total, with relevance weighted double (rule of thumb).

### 1.4 Filled-in example cluster (placeholders, not real data)

Replace the placeholders with your own findings. The structure is what matters.

| Keyword | Source | Intent | Score | Cluster | Role | Target URL | Action |
|---|---|---|---|---|---|---|---|
| `{{SERVICE}} cost` | GSC (position {{N}}) | commercial | 11 | `{{SERVICE}} pricing` | primary | `/{{SERVICE}}/cost/` | new page |
| `how much does {{SERVICE}} cost` | PAA | commercial | 10 | `{{SERVICE}} pricing` | secondary | `/{{SERVICE}}/cost/` | same page |
| `{{SERVICE}} price per {{UNIT}}` | autocomplete | commercial | 9 | `{{SERVICE}} pricing` | secondary | `/{{SERVICE}}/cost/` | same page |
| `is {{SERVICE}} worth it` | Reddit | commercial | 9 | `{{SERVICE}} pricing` | secondary (H2) | `/{{SERVICE}}/cost/` | same page |
| `{{SERVICE}} vs {{ALTERNATIVE}}` | autocomplete | commercial | 10 | `{{SERVICE}} comparisons` | primary | `/{{SERVICE}}/vs-{{ALTERNATIVE}}/` | new page |
| `how to {{TASK}} yourself` | PAA | informational | 8 | `{{SERVICE}} DIY` | primary | `/guides/{{TASK}}/` | improve existing |
| `{{SERVICE}} near me` | autocomplete | local | 12 | location pages | primary | `/locations/{{CITY}}/` | improve existing |
| `{{SERVICE}}` | GSC | mixed | 11 | pillar | primary | `/{{SERVICE}}/` | improve existing |

Reading it: the pillar `/{{SERVICE}}/` links to the cost, comparison, DIY and location pages, and each links back.

### 1.5 Workflow summary

1. Write 5 to 15 seed topics from the product, audience problems and existing Search Console data.
2. Expand each seed with autocomplete, PAA and forums into 50 to 300 raw queries.
3. Remove duplicates and off-topic terms; normalize plurals and word order.
4. Tag each with intent (Section 2), funnel stage and priority (Section 1.3).
5. Cluster (Section 3), then map clusters to existing or new URLs.

## 2. Search intent

| Intent | Signals in query | Results-page signals | Content that fits |
|---|---|---|---|
| Informational | how, what, why, guide, examples, ideas | Guides, PAA, videos, AI Overview | Guide, tutorial, explainer, definition |
| Commercial investigation | best, top, vs, review, alternatives, compare, pricing | Listicles, review sites, comparison tables | Comparison, roundup, alternatives page |
| Transactional | buy, price, discount, near me, signup, download, template | Product/category pages, shopping, local pack | Product, category, pricing, landing page, tool |
| Navigational | brand or product names, login | Brand site first | Make sure the brand page ranks; no new content needed |
| Local | near me, city names | Map pack | Location page plus Google Business Profile |

Rules:
- The results page decides intent, not the wording. If the top 10 are product pages, a blog post will rarely rank for that query.
- Mixed results (guides and products) mean split intent: pick the dominant format or serve both on one page with clear sections.
- One primary intent per URL. Two URLs aimed at the same query and intent cause cannibalization.
- For AI answer engines, also cover the conversational follow-ups (who it is for, cost, risks, alternatives), because AI answers often combine several sub-questions at once.

## 3. Topic clusters and pillar pages

- **Pillar (hub)**: a broad page covering a topic at overview depth (for example "email marketing"), linking to every cluster page.
- **Cluster page (spoke)**: one page per specific subtopic or query group ("email subject line examples"), linking back to the pillar and to 2 to 4 related spokes.
- A typical cluster is 1 pillar plus 8 to 25 spokes (rule of thumb). Start with the spokes that have the clearest demand and business value; publish the pillar early so links have a destination.

### 3.1 Semantic clustering by results overlap

Keywords belong on the same page when Google ranks the same URLs for them.
1. For each keyword, record the top 10 organic URLs (by hand for small sets; a results-page data service for large ones).
2. Compare pairs: 4 or more shared URLs in the top 10 means same page; 2 to 3 means related (same cluster, separate pages, link them); 0 to 1 means different clusters (rule of thumb).
3. Name each group after its highest-demand keyword; that becomes the page's primary keyword, the rest are secondary.

Without results data, cluster by meaning (same task and same answer = same page) and check doubtful pairs by hand.

### 3.2 Cannibalization check

| Check | How | Fail sign | Fix | Severity |
|---|---|---|---|---|
| Two URLs for one query | Search Console: filter by query, then Pages tab | 2+ URLs alternating for the same query | Merge into the stronger page, 301 the other, update links | High |
| Overlapping titles | Crawl export, sort titles | Near-identical H1s or titles | Differentiate intent or merge | Medium |

**How to fix cannibalization, step by step (High)**
1. In Search Console, Performance > Search results, click + Add filter > Query, enter the query exactly, then open the Pages tab.
2. If two or more of your URLs get impressions for it, open both and decide which one better answers the query (more clicks, better links, closer to the intent).
3. Copy anything useful from the weaker page into the stronger one.
4. Set a 301 redirect (a permanent redirect) from the weaker URL to the stronger one. In WordPress, use your SEO plugin's redirect feature or a redirect plugin; elsewhere, your host or framework's redirect settings.
5. Update internal links that pointed to the weaker URL so they go straight to the stronger one, and remove the weaker URL from your sitemap.
6. Re-check the Pages tab for that query after 4 to 8 weeks: one URL should now carry the impressions.

## 4. Content briefs

A content brief is a one-page plan a writer follows. Every brief should include:
1. Primary keyword, 3 to 10 secondary keywords and questions, and the target intent.
2. Target reader, their situation, and what they should be able to do after reading.
3. Results summary: format, typical depth, what the top 3 do well, what they miss (the angle).
4. Information gain: what this page will add that others lack (original data, first-hand testing, photos or screenshots, expert quotes, worked examples, a calculator).
5. Outline: H1, H2s and H3s, with the question each answers. Put a short direct answer (about 40 to 60 words, rule of thumb) under the H1 or first H2 for answer engines.
6. Entities and terms to cover (from PAA, competitor headings and AI answers), as concepts to explain, not words to stuff.
7. Evidence: sources to cite, data to gather, people to quote, media to create.
8. Internal links: the pillar, 2 to 4 siblings, and the relevant product or conversion page, with suggested anchor text. Also list existing pages that should link *to* the new page.
9. Schema type, title tag (often kept under about 60 characters so it is not cut off, rule of thumb), meta description (about 150 characters, rule of thumb), URL slug.
10. Author with relevant experience, reviewer for YMYL topics (health, money, legal, safety), and a target publish and refresh date.

Avoid word-count targets copied from competitors; length follows the question. Answer first, then explain.

### 4.1 Content brief template (copy and fill)

```markdown
# Brief: {{WORKING_TITLE}}

## Targeting
- URL slug: /{{CLUSTER}}/{{SLUG}}/
- Primary keyword: {{KEYWORD}}
- Intent: {{informational | commercial | transactional | local}}
- Secondary keywords and questions:
  - {{QUERY_1}}
  - {{QUERY_2}}
  - {{QUESTION_FROM_PAA}}
  - {{PHRASE_FROM_REDDIT}}

## Reader
- Who: {{ROLE_OR_SITUATION}}
- What they already know: {{PRIOR_KNOWLEDGE}}
- After reading they can: {{OUTCOME}}

## What already ranks
- Format of top results: {{guide | list | tool | product page | video}}
- What the top 3 do well: {{NOTES}}
- What they miss (our angle): {{GAP}}

## Information gain (what only we can add)
- {{OWN_DATA_OR_TEST}}
- {{FIRST_HAND_EXPERIENCE_OR_PHOTOS}}
- {{EXPERT_QUOTE_OR_WORKED_EXAMPLE}}

## Direct answer (about 40 to 60 words)
{{DRAFT_ANSWER}}

## Outline
- H1: {{H1}}
- H2: {{QUESTION}} -> answers {{SUB_INTENT}}
  - H3: {{DETAIL}}
- H2: {{QUESTION}} -> answers {{SUB_INTENT}}
- H2: {{COST_OR_RISKS_OR_ALTERNATIVES}}
- H2: Next step -> link to {{CONVERSION_PAGE}}

## Terms and entities to explain
- {{TERM_1}}, {{TERM_2}}, {{TERM_3}}

## Sources and evidence
- Cite: {{PRIMARY_SOURCE_URLS}}
- Collect: {{DATA_OR_PHOTOS}}
- Quote: {{PERSON_AND_ROLE}}

## Links
- Out: pillar {{URL}}; siblings {{URL}}, {{URL}}; conversion {{URL}}
- In (existing pages to update): {{URL}}, {{URL}}

## Page details
- Title tag (about 60 characters): {{TITLE}}
- Meta description (about 150 characters): {{DESCRIPTION}}
- Schema: {{BlogPosting or Article}} + BreadcrumbList
- Author: {{NAME}}, {{RELEVANT_EXPERIENCE}}
- Reviewer (YMYL only): {{NAME_AND_QUALIFICATION}}
- Publish by: {{DATE}}   First refresh review: {{DATE_PLUS_6_MONTHS}}
```

### 4.2 Content quality gates before publishing

| Check | How to verify | Pass | Fix | Severity |
|---|---|---|---|---|
| Matches results intent | Compare format with top 5 results | Same format family | Change format or target a different query | High |
| Direct answer early | Read first 100 words | Main question answered plainly | Add an answer paragraph near the top | Medium |
| Information gain present | Compare with top 3 | At least one element they lack | Add data, examples, first-hand detail | High |
| Named author with relevant experience | Byline and author page | Present | Add byline and bio | High for YMYL |
| Claims sourced | Spot-check statistics | Linked to primary sources | Cite or remove | Medium |
| Internal links in and out | Crawl or manual | Pillar, siblings, conversion page linked; 2+ inbound links | Add links | Medium |
| No cannibalization | Search Console and a `site:` search for the primary keyword | No other page targets it | Merge or re-target (Section 3.2) | High |

**How to fix the High gates, step by step**
- Intent mismatch: 1) Search the primary keyword in a private window. 2) Write down the format of the top 5 (list, guide, product page, tool, video). 3) If yours differs, either rebuild the page in that format or pick a different keyword whose results match your format. 4) Re-check the results page before publishing.
- No information gain: 1) Open the top 3 results and list what each covers. 2) Mark what none of them has. 3) Add at least one item only you can supply: a photo from your own job, a price table from your own quotes, a test you ran, a customer question with your answer, a quote from your expert. 4) Put it near the top, not at the end.
- No author for YMYL: 1) Choose a named person with real experience on the topic. 2) Add a visible byline linking to an author page with a bio, qualifications and contact or profile links. 3) For health, money or legal content, add a named reviewer and a "Reviewed by" line. 4) Mark up the author as a Person (see schema.md).
- Cannibalization: follow the steps in Section 3.2.

## 5. Programmatic SEO

Programmatic pages are generated from a template plus a dataset (locations x services, integrations, comparisons, glossaries, templates, stats pages, conversions).

**Works when**: there is real search demand for many variants of one pattern; you have data that differs meaningfully per page (your own, aggregated, user-generated or calculated); and each page fully answers its query.

**Fails when**: pages only swap a city or product name in otherwise identical text, the data is thin or scraped, or pages exist mainly to rank. Google's scaled content abuse policy (announced 5 March 2024) covers pages made in large numbers mainly to manipulate rankings rather than help users, whether made by automation, people or both. [source](https://developers.google.com/search/blog/2024/03/core-update-spam-policies) [source](https://developers.google.com/search/docs/essentials/spam-policies) Google says using generative AI to create many pages without adding value may violate this policy. [source](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content)

Quality gates (all must pass before indexing):

| Gate | Threshold or test | Severity if failed |
|---|---|---|
| Unique value per page | A reader of two sibling pages learns different, useful facts; aim for most of the main content to differ (rule of thumb) | Critical |
| Data completeness | Required fields present; hide or noindex pages with missing data | High |
| Demand | Pattern validated in autocomplete or Search Console; long tail is fine, zero-intent combinations are not | Medium |
| Near-duplicates | Similarity check between siblings; collapse near-identical pages | High |
| Rollout | Launch a sample (for example 50 to 100 pages, rule of thumb), watch indexing and engagement 4 to 8 weeks before scaling | High |
| Index control | Thin or empty combinations get `noindex` or are not generated; sitemap lists only indexable pages | High |
| Linking | Each page reachable from a hub within 3 clicks; related-item links by shared attributes | Medium |
| Maintenance | Data refresh schedule; stale prices or counts flagged | Medium |

Verify with the Search Console Pages report (Indexing > Pages): a large share of the template's URLs under "Crawled - currently not indexed" or "Discovered - currently not indexed" is a quality warning sign. Prune or improve before adding more.

**How to fix the Critical and High gates, step by step**
1. Pick 5 random sibling pages and read them side by side. Highlight text that is identical apart from the swapped name.
2. If most of the main content is identical (Critical), stop publishing new pages. Add per-page data that genuinely differs: local prices, counts, availability, photos, reviews, rules, or a calculation for that variant. If you have no such data, do not build that page set.
3. In your generator, add a rule: if a required field is empty, either skip the page or output `<meta name="robots" content="noindex">` and leave it out of the sitemap.
4. Run a similarity check (many site crawlers have a near-duplicate report) and merge pages that are near-identical, with 301 redirects.
5. Publish a small pilot only, then watch Indexing > Pages and Performance for 4 to 8 weeks before releasing the rest.

## 6. Site architecture and internal linking

- Keep important pages within about 3 clicks of the home page (rule of thumb). Flat, logical hierarchy: `/category/subcategory/page` only where it reflects real grouping; short, lowercase, hyphenated slugs (Google recommends hyphens over underscores in URLs). [source](https://developers.google.com/search/docs/crawling-indexing/url-structure)
- Navigation links to pillars and money pages; footer links to trust pages (About, Contact, policies).
- Links inside body text carry the most context. Use descriptive anchor text (the clickable words) that varies naturally; avoid "click here" and avoid the same exact keyword on every link.
- Breadcrumbs on all non-home pages, matching the URL hierarchy.
- Faceted navigation (filter combinations such as colour + size): allow indexing only for combinations with search demand; canonicalize or block the rest to avoid wasted crawling.

Audit checks:

| # | Check | How to verify | Pass | Fix | Severity |
|---|---|---|---|---|---|
| A1 | Orphan pages | Compare sitemap and Search Console URLs with crawl-discovered URLs | No important page orphaned | Add contextual links from relevant pages | High |
| A2 | Click depth | Crawler depth report | Key pages at depth 3 or less | Link from hubs, nav or home | Medium |
| A3 | Pillar links to all spokes and back | Crawl inlinks/outlinks | Complete hub-spoke loop | Add missing links | Medium |
| A4 | Internal links to redirects or 404s | Crawl | None | Point to final URL | Medium |
| A5 | Money pages get internal links from high-traffic posts | Search Console top pages vs inlinks | Yes | Add links in top posts | High |
| A6 | Anchor text descriptive | Crawl anchor report | Varied and descriptive | Rewrite generic anchors | Low |

An orphan page is a page no other page on your site links to, so visitors and crawlers struggle to find it.

**How to fix A1 (orphan pages), step by step**
1. Export all URLs from your XML sitemap (or Search Console > Indexing > Pages, which lists indexed pages with examples).
2. Crawl the site with a free crawler (many have a free tier up to a few hundred URLs) starting from the home page, and export the URLs it found.
3. In a spreadsheet, list URLs in the sitemap that the crawl did not find: those are orphans.
4. For each important orphan, add a link from its pillar page and from 2 or 3 related articles, using descriptive anchor text.
5. For unimportant orphans (old, thin, outdated), merge, redirect or remove them.
6. Re-crawl to confirm they are now found.

**How to fix A5 (money pages lack internal links), step by step**
1. In Search Console, Performance > Search results > Pages tab, sort by clicks and copy your top 20 pages.
2. For each, ask: is there a natural place to mention the related service, product or contact page?
3. Add one contextual link per page in the body text (not only in the footer), with anchor text that describes the destination (for example "our {{SERVICE}} pricing").
4. Check after 4 to 8 weeks whether the money pages gained impressions or conversions.

## 7. Competitor and comparison pages

Types: "X vs Y" (you vs a competitor, or two third-party options), "X alternatives", "best X for Y" roundups, and "switching from X" pages.

Rules:
- Be accurate and current: verify competitor pricing and features on their own site; date-stamp the page ("Pricing checked {{MONTH YEAR}}").
- Be fair: state where the competitor is better and who it suits. One-sided pages tend to lose reader trust (rule of thumb).
- Use a comparison table (features, pricing, limits, support, integrations) plus a short verdict per use case.
- Do not imply partnership or use competitor logos in misleading ways. Naming competitors for honest comparison is common practice, but trademark and advertising rules vary by country; avoid false claims and ask a lawyer if unsure.
- Mark up with Article or WebPage; do not add Product review ratings you made up.
- Refresh at least quarterly (rule of thumb).

## 8. Link building and digital PR (white-hat)

A backlink is a link from another website to yours. Search engines treat good ones as a sign of trust. Earn them by making things worth citing:
- **Original data**: surveys, analysis of public datasets, benchmark reports, annual "state of" studies. Publish the method and a downloadable summary.
- **Free tools and calculators**, templates and checklists that others reference.
- **Digital PR**: pitch a newsworthy angle from your data to relevant journalists; answer journalist request services (several free and paid ones exist) with expert quotes.
- **Unlinked mentions**: find brand mentions without a link (search `"brand name" -site:yourdomain.com`) and ask politely for a link.
- **Broken link building**: find dead resources on relevant pages and offer your equivalent page.
- **Resource pages and associations**: industry directories, chambers of commerce, partner and supplier pages, university resource lists where genuinely relevant.
- **Guest contributions** to relevant publications for audience and authority, not for keyword-rich links.
- **Podcasts, webinars, conference talks**: show notes usually link back.

Do not: buy or sell links for ranking (including giving free products in exchange for a link), run excessive link exchanges ("link to me and I'll link to you"), use private blog networks, place keyword-rich links in widgets or footers spread across many sites, or run guest posting campaigns with keyword-rich anchor links. Google lists these as link spam. [source](https://developers.google.com/search/docs/essentials/spam-policies)

How to mark links correctly: [source](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links)
- `rel="sponsored"` for ads and paid placements (preferred for paid links; `rel="nofollow"` is also acceptable).
- `rel="ugc"` for user-generated content such as comments and forum posts.
- `rel="nofollow"` when the others do not apply and you do not want to vouch for the link.

Also avoid site reputation abuse: hosting third-party pages on your site mainly to exploit your site's ranking signals (for example an unrelated "best casinos" section). Since August 2026, Google handles this differently inside the European Economic Area (pages may be ranked separately from the host site instead of a manual action). [source](https://developers.google.com/search/docs/essentials/spam-policies)

Backlink audit:

| Check | How | Fail sign | Fix | Severity |
|---|---|---|---|---|
| Referring domain quality | Search Console Links report, Bing Webmaster Tools, free tiers of backlink tools | Many links from spam or irrelevant sites | Usually ignore; Google says most sites do not need to disavow | Low to Medium |
| Anchor text profile | Same reports | Large share of exact-match commercial anchors | Stop the practice; build branded and natural links | High |
| Links to dead pages | Search Console 404s that have external links | Linked URLs returning 404 | 301 to the closest relevant page | Medium |
| Manual action | Search Console > Security & Manual Actions > Manual actions | Unnatural links action | Clean up, document, request reconsideration | Critical |

**How to fix an unnatural anchor text profile, step by step (High)**
1. In Search Console, open Links and look at Top linking text under External links; export it.
2. Mark anchors that are exact commercial keywords (for example "cheap {{SERVICE}} {{CITY}}") rather than your brand name, URL or natural phrases.
3. If you or an agency paid for, exchanged or mass-placed those links, stop now and keep a record of where they are.
4. Ask site owners to remove paid links or add `rel="sponsored"`.
5. Going forward, earn links through the methods above; let anchors be whatever the linking site naturally writes.
6. Only consider the disavow tool if you have many such links and they caused, or will likely cause, a manual action. Google warns it can hurt performance if misused. [source](https://support.google.com/webmasters/answer/2648487)

**How to fix a manual action for unnatural links, step by step (Critical)**
1. Open Search Console > Security & Manual Actions > Manual actions and read the exact issue and example URLs.
2. Download your links (Links report > Export external links > More sample links or Latest links).
3. List every link you or anyone on your behalf bought, exchanged or placed at scale.
4. Contact each site and ask for removal or `rel="sponsored"`/`nofollow`; log the date and reply in a spreadsheet.
5. For links you could not get removed, upload a disavow file through Google's disavow links tool.
6. Click Request review in the Manual actions report. Explain what happened, what you removed, and link to your log (as a shared document). Wait for Google's reply; it can take days to weeks.

## 9. Content refresh and decay

Signs of decay: clicks down more than about 20 percent over 3 to 6 months versus the previous period (rule of thumb), falling average position, outdated years, prices, screenshots or facts, competitors publishing fresher or deeper pages, or AI Overviews answering the query on the results page.

Process (quarterly):
1. Search Console: Performance > Search results > Date > Compare tab > "Compare last 3 months to previous period" (and year over year for seasonal topics). Open the Pages tab, sort by the clicks difference, and export pages with the largest losses.
2. For each page, diagnose: intent shift (results format changed), freshness, depth gap, cannibalization, technical issue, or lost links.
3. Choose an action: **refresh** (update facts, add new sections, examples, original data), **consolidate** (merge overlapping pages and 301), **rewrite** for the new intent, or **prune** (noindex, or remove and redirect pages with no traffic, links or purpose).
4. Change `dateModified` and the visible "Updated" date only when content materially changed.
5. Request indexing for important pages (URL Inspection > Request indexing), note the change date, and review again after 4 to 8 weeks.

| Check | Pass | Severity if failed |
|---|---|---|
| Top 20 traffic pages reviewed in last 6 months | Yes | High |
| No visible outdated year in titles/H1 | Yes | Medium |
| Pages with zero clicks for 12 months reviewed for merge or prune | Yes | Medium |

**How to fix "top pages not reviewed", step by step (High)**
1. Export your top 20 pages by clicks for the last 12 months (Pages tab, Export).
2. Add columns: Last reviewed, Facts still true?, Prices current?, Screenshots current?, Links working?, Intent still the same?, Action, Owner.
3. Review 5 pages a week. For each, open the live results page for its main query and compare.
4. Make the fixes, update the visible date only if content really changed, and request indexing.
5. Put the next review date in your calendar (6 months later).

## 10. 90-day content plan template

**Days 1 to 14: Foundation**
- Pull 16 months of Search Console data; list quick wins (positions 8 to 30) and decaying pages.
- Run keyword research for 2 to 3 priority topics (Section 1.1); cluster and map to URLs; flag cannibalization.
- Fix critical architecture issues (orphans, broken internal links, missing breadcrumbs).
- Set up author pages and an editorial standard (sources, review, update policy).

**Days 15 to 45: Quick wins and first cluster**
- Refresh 5 to 10 quick-win pages (better answers, internal links, updated titles).
- Publish the first pillar plus 4 to 6 spokes, each with a brief.
- Add internal links from existing high-traffic pages to the new cluster.
- Start one linkable asset (data study or free tool).

**Days 46 to 75: Expand and earn links**
- Publish 4 to 8 more spokes and 1 to 2 comparison or alternatives pages.
- Launch the linkable asset; pitch 20 to 40 relevant journalists or sites; reclaim unlinked mentions.
- If programmatic pages are planned, ship a 50 to 100 page pilot with quality gates.

**Days 76 to 90: Measure and adjust**
- Compare Search Console clicks, impressions, indexed pages and conversions against the day-1 baseline.
- Check which clusters gained impressions; double down there; revise briefs for laggards.
- Check AI answer visibility by hand for 10 to 20 priority questions (which sources are cited). If your Search Console property shows Google's generative AI reporting (added December 2026), use it as well. [source](https://developers.google.com/search/updates)
- Plan the next quarter's clusters and refresh queue.

Weekly cadence table to fill in:

| Week | Publish | Refresh | Links/PR | Technical | KPI check |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| ... | | | | | |
| 13 | | | | | |

KPIs (key numbers to track): non-brand organic clicks, impressions for target clusters, pages indexed versus submitted, number of queries in the top 10, referring domains earned, conversions from organic search, and citations in AI answers for tracked questions.

---

## 11. Worked example (report format)

**Finding (High): Two pages compete for "{{SERVICE}} cost", and neither reaches page one.**

- Evidence: In Search Console (Performance > Search results, last 3 months, filter Query = "{{SERVICE}} cost", Pages tab), two URLs both get impressions: `/blog/{{SERVICE}}-prices/` (average position {{N1}}) and `/{{SERVICE}}/` (average position {{N2}}). The Dates view shows them taking turns. Both pages have an H2 about price ranges with overlapping text.
- Why it matters: Google cannot tell which page you want to rank, so it splits signals between them and both rank lower than one strong page would.
- Fix: 1) Keep `/{{SERVICE}}/cost/` as the single answer page (create it from the blog post's best content plus the price table from the service page). 2) 301-redirect `/blog/{{SERVICE}}-prices/` to it. 3) On `/{{SERVICE}}/`, replace the long price section with a two-sentence summary and a link "see full {{SERVICE}} cost breakdown". 4) Update internal links and the sitemap. 5) Add the information gain the top results lack: your own price ranges from recent jobs, dated.
- How to verify: After 4 to 8 weeks, the same filter shows one URL with most impressions; its average position has improved; `site:example.com "{{SERVICE}} cost"` returns the new page first; the old URL returns a 301 when checked with `curl -I`.

(Replace the placeholders with what you actually find; do not report numbers you have not seen in the data.)

---

## Sources (checked 2026-12-12)

- Search Console Performance report: https://support.google.com/webmasters/answer/7576553
- Export data from Search Console reports (formats and 1,000-row limit): https://support.google.com/webmasters/answer/12919797
- Performance data filtering and limits (anonymized queries, export limit): https://developers.google.com/search/blog/2022/10/performance-data-deep-dive
- Google spam policies (scaled content abuse, site reputation abuse, link spam): https://developers.google.com/search/docs/essentials/spam-policies
- March 2024 core update and new spam policies: https://developers.google.com/search/blog/2024/03/core-update-spam-policies
- Using generative AI content: https://developers.google.com/search/docs/fundamentals/using-gen-ai-content
- Qualify outbound links (sponsored, ugc, nofollow): https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links
- Disavow links: https://support.google.com/webmasters/answer/2648487
- URL structure best practices: https://developers.google.com/search/docs/crawling-indexing/url-structure
- Google Search Central documentation updates: https://developers.google.com/search/updates
- Google Ads Keyword Planner: https://support.google.com/google-ads/answer/7337243
