# Keywords and Content Strategy Reference

Purpose: find what people search for without paid tools, group it into a site structure that can win, plan and brief content, scale pages safely, earn links honestly, and keep content from decaying.

---

## 1. Keyword research without paid tools

Free sources, in order of usefulness:

| Source | What it gives | How to use it |
|---|---|---|
| Google Search Console (Performance > Search results) | Real queries, impressions, clicks, position for your site | Filter last 3 to 16 months; sort by impressions; find queries at position 8 to 30 (quick wins) and queries with impressions but no dedicated page (gaps) |
| Google autocomplete | Real phrasing people type | Type the seed, then seed + each letter a-z, and "seed for", "seed vs", "how to seed", "is seed"; use a clean or logged-out session |
| People Also Ask (PAA) | Questions and sub-intents | Open 3 to 5 PAA boxes to expand more; each question is a candidate H2 or FAQ |
| Related searches (bottom of SERP) | Adjacent topics and modifiers | Feed back into autocomplete |
| SERP itself | Intent, format, competition | Note result types (guides, product pages, videos, forums, AI Overview), who ranks, and their age |
| Reddit, Quora, niche forums, Discord, product reviews | Pain points, language, unanswered questions | Search `site:reddit.com seed`; collect exact phrasing and recurring complaints |
| YouTube autocomplete and comments | Question-style and how-to demand | Good for tutorial and comparison topics |
| Competitor pages and sitemaps | Topic inventory | Read `/sitemap.xml`, category nav, and top posts of 3 to 5 competitors; list topics they cover that you do not |
| Google Trends | Direction and seasonality | Compare 2 to 5 terms; check 5-year view for decline and seasonal peaks |
| Bing Webmaster Tools keyword research, Google Ads Keyword Planner (free account) | Volume ranges | Use as relative ranges only |
| AI assistants (ChatGPT, Perplexity, Gemini, Google AI Mode) | Conversational sub-questions, entities mentioned | Ask the topic question; note which sources they cite and which sub-questions they answer |

Workflow:
1. Write 5 to 15 seed topics from the product, audience problems and existing GSC data.
2. Expand each seed with autocomplete, PAA and forums into 50 to 300 raw queries.
3. Remove duplicates and off-topic terms; normalize plurals and word order.
4. Tag each with intent (Section 2), funnel stage, and a rough priority (Section 1.1).
5. Cluster (Section 3), then map clusters to existing or new URLs.

### 1.1 Prioritizing without volume data

Score each candidate 1 to 3 on: business relevance (does it lead to the product), demand signal (autocomplete presence, PAA, Trends, GSC impressions), winnability (forums, thin pages or small sites ranking on page one means low difficulty; dominant brands and government sites mean high), and your ability to add something original (data, experience, tools). Prioritize by total, with relevance weighted double.

## 2. Search intent

| Intent | Signals in query | SERP signals | Content that fits |
|---|---|---|---|
| Informational | how, what, why, guide, examples, ideas | Guides, PAA, videos, AI Overview | Guide, tutorial, explainer, definition |
| Commercial investigation | best, top, vs, review, alternatives, compare, pricing | Listicles, review sites, comparison tables | Comparison, roundup, alternatives page |
| Transactional | buy, price, discount, near me, signup, download, template | Product/category pages, shopping, local pack | Product, category, pricing, landing page, tool |
| Navigational | brand or product names, login | Brand site first | Make sure the brand page ranks; no new content needed |
| Local | near me, city names | Map pack | Location page plus Google Business Profile |

Rules:
- The SERP decides intent, not the wording. If the top 10 are product pages, a blog post will not rank for that query.
- Mixed SERPs (guides and products) mean split intent: pick the dominant format or serve both on one page with clear sections.
- One primary intent per URL. Two URLs aimed at the same query and intent cause cannibalization.
- For AI answer engines, also map the conversational follow-ups (who it is for, cost, risks, alternatives) because AI answers synthesize several sub-questions at once.

## 3. Topic clusters and pillar pages

- **Pillar (hub)**: broad page covering a topic at overview depth (for example "email marketing"), linking to every cluster page.
- **Cluster (spoke)**: one page per specific subtopic or query group ("email subject line examples"), linking back to the pillar and to 2 to 4 sibling spokes.
- A typical cluster is 1 pillar plus 8 to 25 spokes. Start with the spokes that have the clearest demand and business value; publish the pillar early so links have a destination.

### 3.1 Semantic clustering by SERP overlap

Keywords belong on the same page when Google ranks the same URLs for them.
1. For each keyword, record the top 10 organic URLs (manual for small sets; a SERP API for large ones).
2. Compare pairs: 4 or more shared URLs in the top 10 means same page; 2 to 3 means related (same cluster, separate pages, interlink); 0 to 1 means different clusters.
3. Name each group after its highest-demand keyword; that becomes the page's primary keyword, the rest are secondary.

Without SERP data, cluster by meaning (same task and same answer = same page) and confirm the doubtful ones manually.

### 3.2 Cannibalization check

| Check | How | Fail sign | Fix | Severity |
|---|---|---|---|---|
| Two URLs for one query | GSC: filter query, Pages tab | 2+ URLs alternating for the same query | Merge into the stronger page, 301 the other, update links | High |
| Overlapping titles | Crawl export, sort titles | Near-identical H1/titles | Differentiate intent or merge | Medium |

## 4. Content briefs

Every brief should fit on one page and include:
1. Primary keyword, 3 to 10 secondary keywords and questions, and the target intent.
2. Target reader, their situation, and what they should be able to do after reading.
3. SERP summary: format, typical depth, what the top 3 do well, what they miss (the angle).
4. Information gain: what this page will add that others lack (original data, first-hand testing, screenshots, expert quotes, worked examples, a calculator).
5. Outline: H1, H2s and H3s, with the question each answers. Put a 40 to 60 word direct answer under the H1 or first H2 for answer engines.
6. Entities and terms to cover (from PAA, competitor headings and AI answers), as concepts to explain, not words to stuff.
7. Evidence: sources to cite, data to gather, people to quote, media to create.
8. Internal links: the pillar, 2 to 4 siblings, and the relevant product/conversion page, with suggested anchors. Also list existing pages that should link *to* the new page.
9. Schema type, title tag (under about 60 characters), meta description (about 150 characters), URL slug.
10. Author with relevant experience, reviewer for YMYL topics, and a target publish and refresh date.

Avoid word-count targets copied from competitors; length follows the question. Answer first, then explain.

### 4.1 Brief skeleton (copy and fill)

```markdown
# Brief: <working title>
- URL slug: /<cluster>/<slug>/
- Primary keyword: <keyword>   Intent: <informational | commercial | transactional>
- Secondary keywords / questions:
  - <query 1>
  - <query 2>
- Reader: <who, situation, prior knowledge>
- Outcome: after reading, the reader can <do X>
- SERP notes: format = <guide/list/tool>; top results miss <gap>
- Our angle / information gain: <original data, test, example, expert>
- Direct answer (40-60 words): <draft>
- Outline:
  - H2 <question> -> answers <sub-intent>
  - H2 <question> -> answers <sub-intent>
- Entities to explain: <term>, <term>
- Sources and evidence: <links, data to collect, people to quote>
- Internal links out: pillar <url>; siblings <url>, <url>; conversion <url>
- Internal links in (pages to update): <url>, <url>
- Title tag: <under ~60 chars>   Meta description: <~150 chars>
- Schema: <Article/BlogPosting + BreadcrumbList>
- Author: <name, relevant experience>   Reviewer (YMYL): <name>
- Publish by: <date>   First refresh review: <date + 6 months>
```

### 4.2 Content quality gates before publishing

| Check | How to verify | Pass | Fix | Severity |
|---|---|---|---|---|
| Matches SERP intent | Compare format with top 5 results | Same format family | Change format or target a different query | High |
| Direct answer early | Read first 100 words | Main question answered plainly | Add an answer paragraph near the top | Medium |
| Information gain present | Compare with top 3 | At least one element they lack | Add data, examples, first-hand detail | High |
| Named author with relevant experience | Byline and author page | Present | Add byline and bio | High for YMYL |
| Claims sourced | Spot-check statistics | Linked to primary sources | Cite or remove | Medium |
| Internal links in and out | Crawl or manual | Pillar, siblings, conversion page linked; 2+ inbound links | Add links | Medium |
| No cannibalization | GSC and `site:` search for the primary keyword | No other page targets it | Merge or re-target | High |

## 5. Programmatic SEO

Programmatic pages are generated from a template plus a dataset (locations x services, integrations, comparisons, glossaries, templates, stats pages, conversions).

**Works when**: there is real search demand for many variants of one pattern; you have data that differs meaningfully per page (proprietary, aggregated, user-generated or computed); and each page fully satisfies its query.

**Fails when**: pages only swap a city or product name in otherwise identical text, the data is thin or scraped, or pages exist mainly to rank. Google's scaled content abuse policy (March 2024) targets mass-produced pages with little value, whether made by AI, templates or people.

Quality gates (all must pass before indexing):
| Gate | Threshold or test | Severity if failed |
|---|---|---|
| Unique value per page | A reader of two sibling pages learns different, useful facts; aim for most of the main content to differ | Critical |
| Data completeness | Required fields present; hide or noindex pages with missing data | High |
| Demand | Pattern validated in autocomplete/GSC; long tail is fine, zero-intent combinations are not | Medium |
| Near-duplicates | Similarity check between siblings; collapse near-identical pages | High |
| Rollout | Launch a sample (for example 50 to 100 pages), watch indexing and engagement 4 to 8 weeks before scaling | High |
| Index control | Thin or empty combinations `noindex` or not generated; sitemap lists only indexable pages | High |
| Linking | Each page reachable from a hub within 3 clicks; related-item links by shared attributes | Medium |
| Maintenance | Data refresh schedule; stale prices or counts flagged | Medium |

Verify with GSC Pages report: a large "Crawled - currently not indexed" or "Discovered - currently not indexed" share for the template is a quality signal. Prune or improve before adding more.

## 6. Site architecture and internal linking

- Keep important pages within 3 clicks of the home page. Flat, logical hierarchy: `/category/subcategory/page` only where it reflects real grouping; short, lowercase, hyphenated slugs.
- Navigation links to pillars and money pages; footer links to trust pages (About, Contact, policies).
- Contextual links in body text pass the most meaning. Use descriptive anchors that vary naturally; avoid "click here" and avoid exact-match repetition on every link.
- Breadcrumbs on all non-home pages, matching the URL hierarchy.
- Faceted navigation: allow indexing only for facet combinations with search demand; canonicalize or block the rest to prevent crawl waste.

Audit checks:
| # | Check | How to verify | Pass | Fix | Severity |
|---|---|---|---|---|---|
| A1 | Orphan pages | Compare sitemap/GSC URLs with crawl-discovered URLs | None important orphaned | Add contextual links from relevant pages | High |
| A2 | Click depth | Crawler depth report | Key pages at depth 3 or less | Link from hubs, nav or home | Medium |
| A3 | Pillar links to all spokes and back | Crawl inlinks/outlinks | Complete hub-spoke loop | Add missing links | Medium |
| A4 | Internal links to redirects or 404s | Crawl | None | Point to final URL | Medium |
| A5 | Money pages get internal links from high-traffic posts | GSC top pages vs inlinks | Yes | Add links in top posts | High |
| A6 | Anchor text descriptive | Crawl anchor report | Varied and descriptive | Rewrite generic anchors | Low |

## 7. Competitor and comparison pages

Types: "X vs Y" (you vs a competitor, or two third-party options), "X alternatives", "best X for Y" roundups, and "switching from X" pages.

Rules:
- Be accurate and current: verify competitor pricing and features on their site; date-stamp the page ("Pricing checked December 2026").
- Be fair: state where the competitor is better and who it suits. One-sided pages convert worse and lose trust with both readers and AI systems summarizing them.
- Use a comparison table (features, pricing, limits, support, integrations) plus a short verdict per use case.
- Do not imply partnership or use competitor logos in misleading ways; trademark names in text for comparison are generally fine, but avoid false claims.
- Mark up with Article or WebPage; do not add Product reviews with ratings you invented.
- Refresh at least quarterly.

## 8. Link building and digital PR (white-hat)

Earn links by making things worth citing:
- **Original data**: surveys, analysis of public datasets, benchmark reports, annual "state of" studies. Publish the method and a downloadable summary.
- **Free tools and calculators**, templates and checklists that others reference.
- **Digital PR**: pitch a newsworthy angle from your data to relevant journalists; respond to journalist request services (for example Qwoted, Featured, Source of Sources) with expert quotes.
- **Unlinked mentions**: find brand mentions without a link (search `"brand name" -site:yourdomain.com`) and ask politely for a link.
- **Broken link building**: find dead resources on relevant pages, offer your equivalent page.
- **Resource pages and associations**: industry directories, chambers of commerce, partner and supplier pages, university resource lists where genuinely relevant.
- **Guest contributions** to relevant publications for audience and authority, not for keyword-anchored links.
- **Podcasts, webinars, conference talks**: show notes usually link back.

Do not: buy or sell links that pass PageRank, run link exchanges at scale, use PBNs, place keyword-rich anchors in widgets or footers, or publish guest posts at scale for links. These violate Google's spam policies. Sponsored or paid placements must use `rel="sponsored"`; user-generated links `rel="ugc"`.

Backlink audit:
| Check | How | Fail sign | Fix | Severity |
|---|---|---|---|---|
| Referring domain quality | GSC Links report, Bing Webmaster Tools, free tiers of backlink tools | Many links from spam or irrelevant sites | Usually ignore; disavow only for manual action or clear paid-link schemes | Low to Medium |
| Anchor text profile | Same reports | Large share of exact-match commercial anchors | Stop the practice; build branded and natural links | High |
| Links to dead pages | GSC 404s with external links | Linked URLs returning 404 | 301 to the closest relevant page | Medium |
| Manual action | GSC Security & Manual actions | Unnatural links action | Clean up, document, reconsideration request | Critical |

## 9. Content refresh and decay

Signs of decay: clicks down more than about 20 percent over 3 to 6 months versus the prior period, falling average position, outdated years, prices, screenshots or facts, competitors publishing fresher or deeper pages, or AI Overviews absorbing the query.

Process (quarterly):
1. GSC: compare last 3 months to the previous 3 (and year over year for seasonal topics); export pages with the largest click losses.
2. For each page, diagnose: intent shift (SERP format changed), freshness, depth gap, cannibalization, technical issue, or lost links.
3. Choose an action: **refresh** (update facts, add new sections, examples, original data), **consolidate** (merge overlapping pages and 301), **rewrite** for the new intent, or **prune** (noindex or remove and redirect pages with no traffic, links or purpose).
4. Change `dateModified` and the visible "Updated" date only when content materially changed.
5. Re-request indexing for important pages and annotate the change date; review again after 4 to 8 weeks.

| Check | Pass | Severity if failed |
|---|---|---|
| Top 20 traffic pages reviewed in last 6 months | Yes | High |
| No visible outdated year in titles/H1 | Yes | Medium |
| Pages with zero clicks for 12 months reviewed for merge or prune | Yes | Medium |

## 10. 90-day content plan template

**Days 1 to 14: Foundation**
- Pull 16 months of GSC data; list quick wins (positions 8 to 30) and decaying pages.
- Run keyword research for 2 to 3 priority topics; cluster and map to URLs; flag cannibalization.
- Fix critical architecture issues (orphans, broken internal links, missing breadcrumbs).
- Define author pages and an editorial standard (sources, review, update policy).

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
- Compare GSC clicks, impressions, indexed pages and conversions against the day-1 baseline.
- Check which clusters gained impressions; double down there; revise briefs for laggards.
- Check AI answer visibility manually for 10 to 20 priority questions (which sources are cited).
- Plan the next quarter's clusters and refresh queue.

Weekly cadence table to fill in:

| Week | Publish | Refresh | Links/PR | Technical | KPI check |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| ... | | | | | |
| 13 | | | | | |

KPIs: non-brand organic clicks, impressions for target clusters, pages indexed versus submitted, number of queries in top 10, referring domains earned, conversions from organic, and citations in AI answers for tracked questions.
