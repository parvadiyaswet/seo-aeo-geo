# Audit Workflow: The Master Procedure

This is the procedure that ties every other reference together. Follow it in
order. Each step names the reference file with the detailed checks.

| Step | Topic | Reference |
|---|---|---|
| 3.1 | Crawlability, indexing, URLs, redirects, security | [technical-seo.md](technical-seo.md) |
| 3.2 | Core Web Vitals, mobile, accessibility | [performance-accessibility.md](performance-accessibility.md) |
| 3.3 | Titles, headings, content quality, internal links, images | [on-page-content.md](on-page-content.md) |
| 3.4 | Experience, expertise, authority, trust | [eeat.md](eeat.md) |
| 3.5 | Structured data | [schema.md](schema.md) |
| 3.6 | Generative engine visibility (AI citations, entity, crawlers) | [geo.md](geo.md) |
| 3.7 | Answer engine readiness (snippets, PAA, voice, FAQ) | [aeo.md](aeo.md) |
| 4 | Keyword gaps and content plan | [keywords-content-strategy.md](keywords-content-strategy.md) |
| 7 | Measurement, audience, monthly routine | [audience-growth.md](audience-growth.md) |

---

## 1. Intake

Ask only what you cannot detect. If the user gave a URL and nothing else, start
the quick checks while you wait for answers.

1. What should be audited? A live URL, a codebase path, or both.
2. Scope: one page (quick mode) or the whole site (full mode)?
3. Business type: SaaS, e-commerce, local business (storefront or service
   area), publisher/blog, agency/services, nonprofit, personal brand, other.
4. YMYL? Does the site give advice or sell things that affect health, money,
   safety, legal status, or major life decisions? If unsure, treat it as YMYL.
5. Goals: more organic traffic, leads, sales, local calls, AI citations, brand
   authority? Which matters most in the next 90 days?
6. Competitors: 2–5 sites the user competes with in search (not only business
   rivals). If none given, find them from the results pages for the main
   topics and say how you chose them.
7. Target market: country, language, and city or region for local businesses.
8. Constraints: CMS or framework, who can change code, anything that must not
   change (legal text, brand terms, regulated wording).
9. Data available: Search Console, GA4, Bing Webmaster Tools exports, server
   logs, previous audits.
10. Mode: report only, or report then fix mode (code changes)?

Business type can usually be detected from the homepage:

| Type | Signals |
|---|---|
| SaaS | Pricing page, free trial or sign-up calls to action, app subdomain, integrations |
| E-commerce | Product grids, cart, prices, product schema |
| Local | Street address, map embed, service areas, phone in header, opening hours |
| Publisher | Article archives, author pages, dates, RSS |
| Agency/services | Case studies, portfolio, team, client logos |
| Hybrid | Several of the above; classify by the dominant revenue path |

---

## 2. Detect access and degrade gracefully

Before checking anything, record what you can actually see. Every finding must
cite evidence from one of these sources, and the report must list what was not
available.

| Access | How to detect | What it unlocks |
|---|---|---|
| Live URL fetch | Fetch the homepage, robots.txt, sitemap.xml | Rendered HTML, headers, status codes, live schema |
| JavaScript rendering | Compare raw HTML with a headless-browser render | Whether content and links depend on JS |
| Crawl | Follow internal links (bounded, for example 100–500 pages, depth 4, respecting robots.txt) | Site-wide counts: duplicates, orphans, broken links |
| Codebase | A repo path with templates, routes, config | Root causes, metadata templates, schema generation, redirects, build config |
| Search Console export | CSV or API access | Real queries, CTR, indexing status, Core Web Vitals field data |
| GA4 export | CSV or API access | Landing pages, conversions, AI referral sessions |
| Bing Webmaster Tools | Export or API | Bing indexing, backlinks |
| Performance APIs | PageSpeed Insights / CrUX | Lab and field Core Web Vitals |
| Web search | Search tool available | Competitor and results-page checks, brand mentions, AI-answer proxies |

Degrade rules:
- No live fetch, codebase only: audit templates and config; mark live-only
  checks (status codes, rendered output, performance) as "not measured".
- Live URL only, no codebase: audit the output; recommendations describe the
  change, not the exact file.
- No analytics: do not invent traffic, ranking, or volume numbers. Mark them
  "not available" and say which export would provide them.
- Crawl blocked (robots.txt disallow, server errors, bot protection): stop
  site-wide scoring, report the block as a finding, and audit what you can.
- Partial crawl: say so, give the page count, and treat site-wide counts as
  lower bounds.
- A category with no evidence gets "N/A" and its weight is redistributed
  proportionally across measured categories. Say this in the report.

Fetch once, share many times: save the homepage HTML, headers, robots.txt,
sitemaps, and crawl summary in an audit folder and let every check read from
there.

---

## 3. Order of checks

The order follows dependencies: nothing else matters if pages cannot be
crawled and indexed.

### 3.1 Technical foundation
robots.txt, meta robots and X-Robots-Tag, sitemaps, status codes, redirects
and chains, canonicals, HTTPS and mixed content, duplicate URLs and
parameters, hreflang, JavaScript rendering, internal link depth, orphan pages,
security headers. See [technical-seo.md](technical-seo.md).

### 3.2 Performance and accessibility
LCP, INP, CLS (field data first, lab data as fallback), page weight, image
formats and sizing, render-blocking resources, mobile layout and tap targets,
WCAG basics (alt text, contrast, headings, labels, keyboard use). See
[performance-accessibility.md](performance-accessibility.md).

### 3.3 On-page and content
Titles, meta descriptions, one clear H1, heading outline, intent match, thin
or duplicate content, readability, internal links and anchors, image alt text,
freshness, content gaps vs competitors. See
[on-page-content.md](on-page-content.md) and
[keywords-content-strategy.md](keywords-content-strategy.md).

### 3.4 E-E-A-T
Named authors with real credentials, about and contact pages, editorial and
review policies, citations of sources, first-hand experience, reviews and
reputation, trust signals (policies, secure checkout, company details). Weigh
more heavily for YMYL. See [eeat.md](eeat.md).

### 3.5 Schema
Detect existing JSON-LD and microdata, validate it, check it matches visible
content, find missing types (Organization, WebSite, BreadcrumbList, Article,
Product, LocalBusiness, Person, and others by page type). See
[schema.md](schema.md).

### 3.6 GEO
AI crawler access in robots.txt, server-rendered content, citable passages
(self-contained answers, specific facts, sources), entity clarity and
consistency across the web, brand mentions on platforms AI engines cite,
optional llms.txt. See [geo.md](geo.md).

### 3.7 AEO
Question-led headings, direct 40–60 word answers, lists and tables for
snippet formats, FAQ sections where they help users, People Also Ask coverage,
voice-friendly phrasing. See [aeo.md](aeo.md).

### 3.8 Local (if local business)
Google Business Profile completeness, NAP consistency, reviews and replies,
local landing pages, LocalBusiness schema, local links. Score these inside
E-E-A-T (reputation and trust), Schema (LocalBusiness), and GEO (entity
consistency); details in [audience-growth.md](audience-growth.md) section 5.4.

---

## 4. Running checks in parallel

If the agent can start subagents, split the work after step 2 so each works
from the shared audit folder instead of re-fetching.

Suggested split:
1. Technical + performance/accessibility
2. On-page/content + keywords and content gaps
3. E-E-A-T + schema
4. GEO + AEO (including results-page and brand-mention checks)
5. Local (only for local businesses)
6. Analytics (only if Search Console or GA4 data is available)

Each subagent returns: a category score, findings in the standard format
(section 6), and the evidence for each. The main agent then merges, removes
duplicates (the same root cause often shows up in several categories; keep it
once, in the category where the fix lives, and cross-reference it), scores,
and writes the report.

Without subagents, run the same groups one after another in the order of
section 3.

---

## 5. Scoring: the Search Everywhere Score

Each category is scored 0–100 from its checklist. The overall score is the
weighted average.

### 5.1 Default weights

| Category | Default | YMYL | Local |
|---|---|---|---|
| Technical | 20 | 17 | 15 |
| Performance & Accessibility | 10 | 8 | 10 |
| On-page & Content | 20 | 17 | 18 |
| E-E-A-T | 15 | 25 | 17 |
| Schema | 10 | 8 | 12 |
| GEO | 15 | 15 | 15 |
| AEO | 10 | 10 | 13 |
| Total | 100 | 100 | 100 |

Why the shifts:
- YMYL: trust and expertise decide whether a page can rank or be cited at all,
  so E-E-A-T rises and the rest shrink.
- Local: reviews and reputation (E-E-A-T), LocalBusiness data (Schema), and
  "near me" and voice questions (AEO) matter more; technical needs are usually
  lighter on small sites.
- A local YMYL business (clinic, law firm, financial adviser): start from the
  YMYL column and move 2 points from Technical to Schema.

### 5.2 Category scoring

- Start each category at 100 and subtract per finding: Critical 25,
  High 12, Medium 5, Low 2. Floor at 0.
- Count a repeated issue once per root cause, not once per page, but let
  scale raise its severity (one missing title is Low; a template that drops
  titles on every product page is High).
- If a category could not be measured, mark it N/A and redistribute its weight.

### 5.2a Coverage: do not score what you did not check

Unchecked items must never count as passes. For every category, record
**coverage** = checks actually run / checks in that category's checklist.

- Report coverage next to each category score, for example `96 (coverage 6/22)`.
- Cap each category score at `60 + 40 × coverage`. A category where only a
  quarter of the checks ran can score at most 70, however clean it looked.
- Below 20% coverage, mark the category N/A instead of scoring it.
- Report the overall score as a range when overall coverage is under 50%:
  the capped score as the low end, the uncapped score as the high end, and
  say which checks would close the gap.
- Quick mode always has low coverage, so its headline is the estimate range
  plus the top 5 fixes, never a single confident number.

### 5.3 Score bands

| Score | Band | Meaning |
|---|---|---|
| 90–100 | Excellent | Maintain and refine |
| 75–89 | Good | A few clear gains left |
| 60–74 | Needs work | Real issues holding back results |
| 40–59 | Poor | Fundamental problems |
| 0–39 | Critical | Visibility is seriously at risk |

Always show the math: category scores, weights, and the weighted total.

---

## 6. Severity definitions

| Severity | Definition | Examples |
|---|---|---|
| Critical | Blocks indexing or citation, or causes serious trust or legal risk; fix now | Site-wide noindex, robots.txt blocking key sections, canonicals to wrong domain, hacked content, YMYL advice with no author or sources |
| High | Clearly suppresses rankings, rich results, or AI citations across many pages | Missing or duplicate titles across a template, content invisible without JS, LCP far over threshold, no Organization schema, AI crawlers blocked unintentionally |
| Medium | Limits performance on some pages or a feature | Thin category pages, missing FAQ answers for common questions, weak internal linking, invalid schema on some pages |
| Low | Polish; small gains | Overlong meta descriptions, minor alt text gaps, small heading-order issues |
| Info | Observation, no action needed or depends on business choice | llms.txt absent, optional schema types |

Each finding uses this format:

```
Title:
Severity: Critical | High | Medium | Low | Info
Category:
Evidence: URL(s), code location, header, screenshot, or export row
Why it matters:
Fix: specific change (file and line when codebase is available)
Effort: Low (under 1 hour) | Medium (under 1 day) | High (more than 1 day)
Where the fix lives: code/CMS | hosting/DNS | off-site accounts | content team
How to verify:
```

No evidence, no finding. If something is suspected but not confirmed, list it
under "To confirm" with the check that would confirm it.

---

## 7. Prioritization: impact vs effort

Place each finding in a quadrant:

| | Low effort | High effort |
|---|---|---|
| High impact | Quick wins: do first | Strategic projects: plan and schedule |
| Low impact | Fill-ins: batch when convenient | Avoid or defer |

Impact considers: severity, how many pages or how much traffic it affects,
whether it blocks other fixes, and fit with the user's stated goal.

Priority score (optional, for sorting): impact (1–5) x confidence (1–3) /
effort (1–3). Critical items always go first regardless of score.

Dependencies: fix crawl and indexing before content, and content before
outreach. Note "unblocks" and "depends on" for each top fix.

---

## 8. Report template

Write the report in this order. Keep the executive summary readable by a
non-technical owner.

```markdown
# Search Everywhere Audit: <site>

Date: <date>  |  Mode: Quick | Full  |  Business type: <type>  |  YMYL: yes/no
Scope: <URLs or pages crawled, codebase path>
Data sources used: <live fetch, crawl N pages, codebase, GSC export, ...>
Not available: <list, and how it affects confidence>

## Executive summary
- Overall Search Everywhere Score: NN/100 (<band>)
- The 3 most important problems, in plain language
- The 3 biggest opportunities
- What to do this week

## Score table
| Category | Score | Coverage | Weight | Weighted | Top issue |
|---|---|---|---|---|---|
| Technical | | | | | |
| Performance & Accessibility | | | | | |
| On-page & Content | | | | | |
| E-E-A-T | | | | | |
| Schema | | | | | |
| GEO | | | | | |
| AEO | | | | | |
| Total | | | 100 | NN (or range) | |

## Top 10 fixes
| # | Fix | Severity | Impact | Effort | Category | Owner/where |
|---|---|---|---|---|---|---|

## Findings by category
### Technical
What works:
Findings: (standard finding format, evidence for each)
(repeat for every category)

## Competitor snapshot
| Dimension | Site | Competitor A | Competitor B |

## 30/60/90-day plan
### Days 1-30: fix the foundation
Critical and quick-win items; measurement set up.
### Days 31-60: build
High-impact content, schema, E-E-A-T improvements; strategic technical work.
### Days 61-90: grow
Content gaps, GEO/AEO expansion, PR and links, community presence.

## To confirm
Items that need data or a decision from the owner.

## Re-check
Date for the next audit and the metrics to compare.
```

---

## 9. Fix mode rules

Only enter fix mode when the user asks for changes to be made.

1. Show a diff before each code change and say what it fixes and why. Apply it
   only after approval (or after the user has approved a batch explicitly).
2. One logical change per diff. Group identical template fixes together.
3. Never invent facts: no made-up statistics, prices, ratings, review counts,
   awards, credentials, author bios, dates, addresses, or customer names. If a
   fix needs a fact you do not have, insert a clearly marked placeholder such
   as `TO CONFIRM: author's license number` and list it for the owner.
4. Schema must describe what is visible on the page. Never add review or
   rating markup without real reviews shown on the page.
5. Never remove or weaken legal disclosures, disclaimers, affiliate notices,
   privacy or cookie notices, medical or financial warnings, or regulated
   wording. Moving them is allowed only if they stay equally visible.
6. Do not change robots.txt, canonicals, redirects, or noindex rules on a whole
   section without stating exactly which URLs are affected.
7. Preserve existing URLs; if a URL must change, add a 301 redirect in the
   same change.
8. Keep the brand voice. Rewrite titles and copy for clarity and intent, not
   to stuff keywords.
9. Run the project's build, lint, or tests after changes if they exist, and
   report the result.
10. After fixes, re-run the affected checks and update the scores.

---

## 10. Quick mode vs full mode

### Quick mode (single page, about 5 minutes)

Use when the user gives one URL or asks for a fast check.

Pick the right page. If the user only named the homepage and the site is YMYL
or has product, service, profile or article pages that earn the money, audit
the homepage **and** one such money page (take it from the main navigation or
the sitemap). Trust and answer quality are judged on the money page; the
homepage alone overstates them.

1. Fetch the page, its headers, robots.txt, and check it is indexable
   (status 200, no noindex, canonical to itself or the intended URL).
2. Title, meta description, H1, heading outline, word count, intent match.
3. Schema present and valid for the page type.
4. Author, date, sources, and trust signals visible (more weight if YMYL).
5. One direct answer near the top for the main question; question-led
   subheadings.
6. AI crawler access in robots.txt; content visible without JavaScript.
7. Mobile view and a PageSpeed Insights run. The keyless PageSpeed API is
   often rate-limited (HTTP 429). If that happens, in order: retry once with
   an API key (`&key=...`, free from Google Cloud Console; ask the user, never
   invent one); else run Lighthouse locally
   (`npx lighthouse <url> --only-categories=performance,accessibility,seo,best-practices --output=json --quiet --chrome-flags="--headless"`);
   else mark Performance N/A and tell the user how to run it themselves.
   Never guess Core Web Vitals.

Output: score per category with its coverage (section 5.2a), the overall score
as an estimate range, the top 5 fixes, and whether a full audit is worth
running. Skip competitor analysis
and the 30/60/90 plan unless asked.

### Full mode (site-wide)

1. Intake (section 1), access detection (section 2).
2. Crawl and save the shared corpus.
3. All checks in section 3, in parallel where possible (section 4).
4. Competitor snapshot (2–5 competitors) and keyword and content gap table.
5. AI visibility check: run 5–10 of the audience's real questions through web
   search and, where possible, AI assistants; record mentions and citations
   with the date. Results vary between runs; treat them as a snapshot.
6. Score (section 5), prioritize (section 7), and write the report
   (section 8).
7. Offer fix mode (section 9) and a re-check date. Hand off ongoing
   measurement to the monthly routine in
   [audience-growth.md](audience-growth.md).

---

## 11. Quality gates before delivering

- Every finding has evidence and a specific fix.
- No numbers that were not measured; estimates are labeled.
- Score math adds up and N/A categories are explained.
- Duplicate root causes are merged.
- The top 10 fixes match the user's stated goal.
- Legal disclosures and facts are untouched or flagged, never invented.
- The report says what was not checked and why.
