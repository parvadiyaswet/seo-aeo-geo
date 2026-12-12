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

New to this? Read section 10.3 ("First audit in 10 minutes") first: it shows
the whole flow end to end, including what the owner sees.

A few terms used below:
- **Indexing**: a search engine storing a page so it can appear in results.
- **Coverage**: the share of a category's checks that were actually run.
- **YMYL** ("Your Money or Your Life"): topics where bad advice could hurt
  someone's health, money, safety or rights.
- **Rule of thumb**: a practical habit, not an official rule.

The scoring model in section 5 (weights, deductions, coverage cap) is this
skill's own method. It is a consistent way to compare sites and track
progress, not a number any search engine uses.

---

## 1. Intake

Ask only what you cannot detect. If the user gave a URL and nothing else, start
the quick checks while you wait for answers.

Things the agent needs to know (detect first, ask only for the gaps):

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

Defaults when the user does not answer: quick mode on the URL given, report
only, business type and YMYL as detected (say so in the report), goal "more
qualified visitors", competitors chosen from the results pages.

### 1.1 Intake message template

Send one short message, at most three questions, and start working at the same
time. Fill the brackets from what you already detected; drop any question you
can already answer.

```
Thanks! I've started looking at [site]. From the homepage it looks like a
[business type] [serving city/region], so I'll check it with that in mind.

Three quick questions so the report fits you (skip any you like, and I'll
use sensible defaults):

1. What matters most in the next 3 months: more calls or bookings, more
   sales, more readers, or showing up in AI answers like ChatGPT?
2. Should I check just this page (about 5-10 minutes) or the whole site
   (longer, more complete)?
3. Do you have Google Search Console or Google Analytics set up? If yes,
   a quick export helps a lot; if not, no problem, I'll work from the
   live site.

I'll only report and suggest fixes; nothing on your site changes unless you
ask me to.
```

Rules for the message:
- Friendly, no jargon, no acronyms without a plain word next to them.
- Never ask for passwords or account logins. Ask for exports or screenshots
  instead.
- If the user already said what they want, skip the message and start.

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
| Search Console export | CSV from the UI (max 1,000 rows per table), API, or BigQuery bulk export | Real queries, CTR, indexing status, Core Web Vitals field data, AI Overviews/AI Mode impressions and clicks |
| GA4 export | CSV or API access | Landing pages, key events, AI Assistant channel sessions |
| Bing Webmaster Tools | Export or API | Bing indexing, backlinks, Copilot/Bing AI citation counts (AI Performance report) |
| Performance APIs | PageSpeed Insights API / CrUX, or local Lighthouse | Lab and field Core Web Vitals |
| Web search | Search tool available | Competitor and results-page checks, brand mentions, AI-answer proxies |

Notes on data exports:
- A Search Console table exported from the interface is cut at 1,000 rows
  ("representative examples"); chart totals still include all data
  [[source](https://support.google.com/webmasters/answer/12919797)]. Treat
  query-level counts from a UI export as a sample, not the full list.
- Search Console keeps about 16 months of performance data
  [[source](https://developers.google.com/search/docs/monitor-debug/debugging-search-traffic-drops)].
- Google AI Overviews and AI Mode traffic is part of Search Console's normal
  Web search data and also has its own Generative AI report
  [[source](https://support.google.com/webmasters/answer/16984139)]. In GA4
  it counts as Organic Search, not as the AI Assistant channel
  [[source](https://support.google.com/analytics/answer/9756891)].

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
- A category with no evidence, or under 20% coverage (section 5.2a), gets
  "N/A" and its weight is redistributed proportionally across measured
  categories. Say this in the report.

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
Question-led headings, a direct answer of roughly 40–60 words near the top
(rule of thumb), lists and tables for snippet formats, FAQ sections where they
help users, People Also Ask coverage, voice-friendly phrasing. See
[aeo.md](aeo.md).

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

Each subagent returns: a category score, its coverage (checks run / checks in
the checklist), findings in the standard format (section 6), and the evidence
for each. The main agent then merges, removes duplicates (the same root cause
often shows up in several categories; keep it once, in the category where the
fix lives, and cross-reference it), scores, and writes the report.

Without subagents, run the same groups one after another in the order of
section 3.

---

## 5. Scoring: the Search Everywhere Score

Each category is scored 0–100 from its checklist. The overall score is the
weighted average. The weights and deductions below are this skill's own
judgment calls, chosen to reflect what usually blocks results first.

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
- YMYL: Google's guidance puts extra weight on trust for these topics, so
  E-E-A-T rises and the rest shrink.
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
When the overall score is a range that spans two bands, name both
("Needs work to Good").

### 5.4 Worked score example (coverage math)

Placeholder site: "Example Bakery" (`example.com`), a local bakery, not YMYL,
quick mode on the homepage plus the order page. Local weights apply. The
checklist sizes below are illustrative; use the real counts from each
reference file.

Step 1: raw score per category (100 minus deductions, section 5.2).

- Technical: two Medium (5 + 5) and one Low (2) = 88.
- Performance: PageSpeed API returned 429, no Lighthouse available: 0 checks
  run, so N/A.
- On-page: one High (12), one Low (2), one Medium (5) = 81.
- E-E-A-T: two High (12 + 12) and three Low (2 + 2 + 2) = 70. A missing
  author on the order page also appeared under On-page; it was merged and
  deducted once, here, where the fix lives (section 4).
- Schema: no LocalBusiness (High 12), no BreadcrumbList on order page (High
  12, template-wide), two Medium (5 + 5), one Low (2) = 64.
- GEO: one Medium (5) = 95.
- AEO: one Medium (5), one Medium (5), one Low (2) = 88.

Step 2: coverage cap `60 + 40 × coverage`, and N/A under 20%.

| Category | Raw | Coverage | Cap | Score used | Weight (Local) | Effective weight | Weighted |
|---|---|---|---|---|---|---|---|
| Technical | 88 | 9/24 = 0.38 | 75.0 | 75 | 15 | 16.7 | 12.5 |
| Performance & Accessibility | N/A | 0/15 = 0.00 | - | N/A | 10 | 0 | - |
| On-page & Content | 81 | 12/20 = 0.60 | 84.0 | 81 | 18 | 20.0 | 16.2 |
| E-E-A-T | 70 | 6/18 = 0.33 | 73.3 | 70 | 17 | 18.9 | 13.2 |
| Schema | 64 | 5/12 = 0.42 | 76.7 | 64 | 12 | 13.3 | 8.5 |
| GEO | 95 | 5/22 = 0.23 | 69.1 | 69 | 15 | 16.7 | 11.5 |
| AEO | 88 | 5/14 = 0.36 | 74.3 | 74 | 13 | 14.4 | 10.7 |
| Total | | 42/125 = 34% | | | 100 | 100 | **72.6** |

Step 3: redistribute the N/A weight. Measured weights add to 90, so each
effective weight = weight / 90 × 100 (Technical: 15 / 90 × 100 = 16.7).

Step 4: low end (capped) = sum of Weighted = 72.6, rounded to **73**.

Step 5: high end (uncapped, raw scores with the same effective weights):
(88×15 + 81×18 + 70×17 + 64×12 + 95×15 + 88×13) / 90 = 7,305 / 90 = 81.2,
rounded to **81**.

Step 6: overall coverage is 34%, under 50%, so report a range:

```
Overall Search Everywhere Score: 73-81 (estimate; Needs work to Good)
Coverage: 42 of 125 checks (34%). Performance not measured (PageSpeed API
rate-limited, Lighthouse not available). Running Lighthouse and a 100-page
crawl would close most of the gap.
```

Notice what the cap did: GEO looked nearly perfect (95) but only 5 of 22
checks ran, so it counts as 69. That is the point of 5.2a: a clean result on a
few checks is not evidence that the rest pass.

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

### 6.1 Worked example finding

Placeholder site `example.com`, a plumbing business on a typical CMS.

```
Title: The services page tells search engines not to list it
Severity: Critical
Category: Technical
Evidence:
  - https://example.com/services/ returns 200 but the HTML contains
    <meta name="robots" content="noindex, follow"> (line 14 of the fetched source).
  - Response headers: no X-Robots-Tag, so the meta tag is the only directive.
  - The page is in sitemap.xml (conflicting signals).
  - Codebase: templates/page-services.php line 9 sets
    $robots = 'noindex, follow'; (left over from the staging site).
Why it matters: Google is being told to keep your main services page out of
  search results, so people searching for your services cannot find it.
Fix:
  1. In templates/page-services.php line 9, change the value to
     'index, follow' (or remove the line so the site default applies).
     In a CMS without code access: open the page, find the SEO or
     "Search engine visibility" panel, and switch "Allow search engines to
     show this page" to Yes.
  2. Deploy, then in Search Console use URL Inspection on the page and click
     "Request indexing".
Effort: Low (under 1 hour)
Where the fix lives: code/CMS
How to verify:
  - View the page source: the robots meta tag is gone or says "index".
  - Search Console URL Inspection > "Test live URL" shows
    "Indexing allowed? Yes".
  - Within a few days to a few weeks, the page appears for a
    site:example.com/services search.
```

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
non-technical owner (see 8.1 for tone).

```markdown
# Search Everywhere Audit: <site>

Date: <date>  |  Mode: Quick | Full  |  Business type: <type>  |  YMYL: yes/no
Scope: <URLs or pages crawled, codebase path>
Data sources used: <live fetch, crawl N pages, codebase, GSC export, ...>
Not available: <list, and how it affects confidence>

## Executive summary
- Overall Search Everywhere Score: NN/100 (<band>), or NN-NN (estimate)
  when overall coverage is under 50% (section 5.2a)
- What is already working (2-3 points)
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
| Total | | NN/NN (NN%) | 100 | NN (or range) | |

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

## Not checked
Checks that did not run and why (feeds the coverage numbers above).

## Re-check
Date for the next audit and the metrics to compare.
```

### 8.1 Presenting findings to a non-technical owner

Most owners did not ask for an SEO lesson; they asked "why are people not
finding me?". Order and wording matter as much as the findings.

Order of the conversation (in chat and in the executive summary):
1. **Start with what works**, specifically. "Your site loads over HTTPS, your
   phone number is on every page, and Google has indexed all 34 pages in your
   sitemap." Real praise, from evidence; never generic.
2. **Then the one thing that matters most**, in one sentence, with the
   business effect. "Your services page is hidden from Google, so people
   searching for 'emergency plumber [city]' cannot find it."
3. **Then the short fix list**, ordered by impact, each with who can do it
   (you, your web person, your hosting company).
4. **Then the detail**, for whoever does the work.

Wording rules:
- Lead each finding with "why it matters" in one plain sentence before any
  technical term.
- Define a term the first time: "schema (a small block of code that tells
  search engines your opening hours and address)".
- Say "this page" and "your customers", not "the URL" and "users".
- Use "missing" or "could be clearer", not "broken", "terrible", or
  "failing", unless something is actually broken.
- Give a time estimate for each fix in plain units ("about 20 minutes in your
  website editor").
- Never promise rankings or traffic. Say "this removes a blocker" or "this
  gives Google and AI tools clearer information", not "this will get you to
  number one".
- If the score is low, frame it as room to grow and point to the quickest
  win.

Translation table for common findings:

| Technical finding | Plain-language "why it matters" |
|---|---|
| noindex on a key page | Google is told to leave this page out of search results. |
| robots.txt blocks AI crawlers | ChatGPT and similar tools cannot read your site, so they are unlikely to recommend you. |
| Missing title tag | Search results show a guessed headline for this page instead of the one you would choose. |
| Slow LCP (largest content loads late) | The main part of the page appears slowly on phones, and some visitors leave before it does. |
| No LocalBusiness schema | Search engines have to guess your hours and address instead of reading them directly. |
| No author or sources on advice pages | Readers and search engines cannot tell who is behind the advice, so it is trusted less. |
| Images without alt text | People using screen readers, and search engines, cannot tell what the pictures show. |
| Duplicate pages | Google has to pick between two near-identical pages and may show the weaker one. |

Example opening message after a quick audit:

```
Good news first: example.com is in good shape on the basics. It's secure
(HTTPS), loads properly on phones, and Google can read every page I checked.

The one thing I'd fix first: your Services page has a hidden setting that
tells Google not to show it in search results. That's probably why it
doesn't appear when people search for your services. It's about a
10-minute fix in your website editor, and I've written the exact steps
below.

After that, there are 4 smaller improvements, listed in order. The overall
estimate is 73-81 out of 100. It's a range because I only checked 2 pages
and couldn't measure speed today. A full check would give a firmer number.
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
10. After fixes, re-run the affected checks and update the scores and
    coverage.

---

## 10. Quick mode vs full mode

### 10.1 Quick mode (single page, about 5 minutes)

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

PageSpeed Insights API details
[[source](https://developers.google.com/speed/docs/insights/v5/reference/pagespeedapi/runpagespeed)]:
- Endpoint (one `category` parameter per category; without any, only
  Performance runs; `strategy` defaults to desktop, so set `mobile`):

```
https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=https%3A%2F%2Fexample.com%2F&strategy=MOBILE&category=PERFORMANCE&category=ACCESSIBILITY&category=SEO&category=BEST_PRACTICES
```

- Add `&key=<API key>` for regular or automated use. A key comes from the
  Google Cloud Console Credentials page
  [[source](https://developers.google.com/speed/docs/insights/v5/get-started)];
  the user creates it. Your project's quota is shown on the API's page in
  Cloud Console.
- Field data (real Chrome users, from CrUX) is in `loadingExperience` (this
  URL) and `originLoadingExperience` (whole site). If both are missing, the
  page has too little traffic for field data; say so and use lab data.

Lighthouse CLI notes [[source](https://github.com/GoogleChrome/lighthouse)]:
- Needs Node.js (current Lighthouse requires Node 22 or later) and a local
  Chrome.
- Valid `--only-categories` values: `performance`, `accessibility`,
  `best-practices`, `seo`.
- `--output=json` writes to stdout unless `--output-path` is given; use
  `--output-path=./audit/lighthouse.json` to save it in the audit folder.
- Mobile is the default; for desktop add `--preset=desktop`.
- Lab results vary between runs (rule of thumb: run 3 times and use the
  median); never present one lab run as what real visitors experience.

Output: score per category with its coverage (section 5.2a), the overall score
as an estimate range, the top 5 fixes, and whether a full audit is worth
running. Skip competitor analysis and the 30/60/90 plan unless asked.

### 10.2 Full mode (site-wide)

1. Intake (section 1), access detection (section 2).
2. Crawl and save the shared corpus.
3. All checks in section 3, in parallel where possible (section 4).
4. Competitor snapshot (2–5 competitors) and keyword and content gap table.
5. AI visibility check: run 5–10 of the audience's real questions through web
   search and, where possible, AI assistants; record mentions and citations
   with the date. Results vary between runs; treat them as a snapshot. If the
   owner shares Search Console's Generative AI report or Bing's AI
   Performance report, use those measured numbers first.
6. Score (section 5), prioritize (section 7), and write the report
   (section 8).
7. Offer fix mode (section 9) and a re-check date. Hand off ongoing
   measurement to the monthly routine in
   [audience-growth.md](audience-growth.md) section 9.

### 10.3 First audit in 10 minutes: walkthrough

What the agent does, and what the owner sees, for a typical first request
such as "can you check my site example.com?".

| Minute | Agent does | Owner sees |
|---|---|---|
| 0–1 | Fetches the homepage, headers, robots.txt and sitemap.xml. Detects business type and YMYL from the homepage (section 1 table). Saves everything in an audit folder. | The intake message (1.1), with at most 3 questions, saying work has started. |
| 1–2 | Picks the money page (quick mode "Pick the right page") from the navigation or sitemap. Records access (section 2): live fetch yes, codebase no, analytics no. | Nothing new; no need to wait for answers. |
| 2–4 | Indexability on both pages: status code, meta robots, X-Robots-Tag, canonical, presence in sitemap. robots.txt rules for Googlebot, Bingbot and AI crawlers. Compares raw HTML with rendered content if a headless browser is available. | Nothing yet. If a Critical blocker turns up (for example site-wide noindex), a short heads-up message right away. |
| 4–6 | Title, meta description, H1, headings, intent match, direct answer near the top, question headings, author/date/sources, contact and trust details. Extracts JSON-LD and checks type and match with visible content. | Nothing yet. |
| 6–8 | Runs PageSpeed Insights (mobile). On 429: key if the user gave one, else local Lighthouse, else Performance N/A (10.1 step 7). | Nothing yet. |
| 8–9 | Counts checks run per category, applies deductions (5.2), coverage cap and N/A rule (5.2a), redistributes weights, computes the range (see 5.4). Merges duplicate root causes. | Nothing yet. |
| 9–10 | Writes the quick report: what works, score range with coverage, top 5 fixes in the finding format with plain "why it matters", and what a full audit would add. | A friendly summary message (8.1 example), followed by the short report. One offer at the end: "Want me to run the full check, or help with fix #1?" |

What the agent must not do in those 10 minutes:
- Present a single confident score (quick mode is always a range).
- Guess traffic, rankings, keyword volume, or Core Web Vitals.
- Change anything on the site.
- Ask more than three questions, or ask for passwords.

---

## 11. Quality gates before delivering

- Every finding has evidence and a specific fix.
- No numbers that were not measured; estimates are labeled.
- Score math adds up, coverage is shown for every category, and N/A
  categories are explained.
- Overall score is a range whenever overall coverage is under 50%.
- Duplicate root causes are merged.
- The top 10 fixes match the user's stated goal.
- The summary opens with what works and uses plain language (8.1).
- Legal disclosures and facts are untouched or flagged, never invented.
- The report says what was not checked and why.

---

## Sources (checked 2026-12-12)

- Search Console, export data from a report (1,000-row limit): https://support.google.com/webmasters/answer/12919797
- Search Console, Generative AI performance report (Search): https://support.google.com/webmasters/answer/16984139
- Google Search Central, debugging Search traffic drops (16 months of data): https://developers.google.com/search/docs/monitor-debug/debugging-search-traffic-drops
- Google Search Central blog, generative AI performance reports (June 2026): https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports
- GA4, traffic-source dimensions and default channel group (AI Assistant channel; AI Overviews count as Organic Search): https://support.google.com/analytics/answer/9756891
- Bing Webmaster Tools, AI Performance public preview: https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview
- PageSpeed Insights API, runPagespeed reference (parameters, categories, strategy): https://developers.google.com/speed/docs/insights/v5/reference/pagespeedapi/runpagespeed
- PageSpeed Insights API, get started (API key): https://developers.google.com/speed/docs/insights/v5/get-started
- Lighthouse CLI documentation (flags, Node requirement): https://github.com/GoogleChrome/lighthouse
