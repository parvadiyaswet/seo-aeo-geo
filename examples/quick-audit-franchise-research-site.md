# Example: quick audit of a real site

This is a real quick-mode run of the skill (version 1.0.1 rules) on
**truefranchisecost.com**, a franchise-cost research site, on 12 December 2026.
It shows what you get back: plain-language findings, evidence for each one,
honest coverage, and a short fix list. Numbers were measured on that date and
will change as the site changes.

Prompt used:

```
Quick SEO, AEO and GEO check of https://truefranchisecost.com
```

---

# Search Everywhere Audit: truefranchisecost.com

Date: 2026-12-12  |  Mode: Quick  |  Business type: research publisher  |  YMYL: yes (people use it to decide on investments of $100K to $2M+)
Scope: homepage and one money page (`/franchise/7-brew`, picked from the sitemap because profile pages are where the site earns its traffic)
Data sources used: live fetch as Googlebot, robots.txt, sitemap.xml (587 URLs), response headers, JSON-LD
Not available: PageSpeed Insights (keyless API returned HTTP 429; local Lighthouse not run), Search Console, AI-answer checks. Performance is N/A and the overall score is a range.

## Executive summary

- **Overall Search Everywhere Score: 71 to 94 (estimate range, low coverage; "Needs work" to "Excellent").**
  Everything checked was in very good shape. The range is wide only because a
  quick audit runs about a quarter of the checks; a full audit would narrow it.
- **What already works well:** pages are indexable and fast to respond, AI
  search bots are allowed, the content is in the HTML (no JavaScript needed),
  profile pages open with a direct answer and cite the official filing, and the
  site has methodology, corrections and editorial-policy pages linked in its
  structured data.
- **The 3 most useful improvements:**
  1. Put a named, qualified reviewer on profile pages (finance-type pages are
     judged more strictly on who stands behind them).
  2. Link the organization to its official profiles with `sameAs`, so search
     and AI engines can confirm who publishes the site.
  3. Give the homepage a 40 to 60 word direct answer to "how much does a
     franchise cost?" and a visible "data last updated" date.
- **This week:** fixes 1 to 3 below. Each is under an hour of work.

## Score table

Weights use the YMYL column. Performance is N/A (not measured), so its weight
is shared out. Caps follow the coverage rule: a category can score at most
`60 + 40 x coverage`, and below 20% coverage it is N/A.

| Category | Raw score | Coverage | Capped score | Weight | Top issue |
|---|---|---|---|---|---|
| Technical | 100 | 11 checks, about 28% | 71 | 17 | None found in what was checked |
| Performance & Accessibility | N/A | 0% | N/A | (8, shared out) | PageSpeed rate-limited |
| On-page & Content | 98 | 8 checks, about 27% | 71 | 17 | Homepage has no "last updated" date |
| E-E-A-T | 88 | 6 checks, about 24% | 70 | 25 | No named reviewer on YMYL profile pages |
| Schema | 93 | 5 checks, about 33% | 73 | 8 | Organization has no `sameAs` |
| GEO | N/A | about 18% | N/A | 15 | Too few checks for a score; all checks passed |
| AEO | N/A | about 12% | N/A | 10 | Too few checks for a score |
| **Overall** | **94** (uncapped) | | **71** (capped) | 67 used | |

Math: capped = (17x71 + 17x71 + 25x70 + 8x73) / 67 = 70.9; uncapped =
(17x100 + 17x98 + 25x88 + 8x93) / 67 = 94.2. E-E-A-T is 88 because the
missing reviewer on YMYL pages is a High finding (minus 12).

## Top 5 fixes

| # | Fix | Severity | Impact | Effort | Category | Where |
|---|---|---|---|---|---|---|
| 1 | Add a named reviewer with real, checkable credentials to franchise profile pages, shown on the page and as `reviewedBy` in the WebPage JSON-LD | High | High | Low | E-E-A-T | Profile page template |
| 2 | Add `sameAs` links (LinkedIn, X, Crunchbase or similar official profiles) to the Organization JSON-LD | Medium | Medium | Low | Schema | Site-wide JSON-LD |
| 3 | Add a 40 to 60 word answer paragraph under the homepage H1 that states the typical cost range the site covers, with a link to the methodology | Low | Medium | Low | AEO | Homepage |
| 4 | Show "Data last updated: <date>" on the homepage | Low | Low | Low | On-page | Homepage |
| 5 | Mark up the homepage comparison table as an `ItemList` of the franchise profiles it links to | Low | Low | Medium | Schema | Homepage |

## Findings with evidence

### What works (keep it)

- Indexable: `200`, `index, follow, max-snippet:-1`, self-canonical on both pages.
- `http://`, `www.` and `http://www.` all 301 to `https://truefranchisecost.com/`.
- HSTS with preload; a missing URL returns a real `404`.
- robots.txt allows Googlebot, Bingbot, OAI-SearchBot, PerplexityBot, GPTBot,
  ClaudeBot, Applebot and Google-Extended, and lists the sitemap.
- Content is server-rendered: about 2,200 words on the homepage and 3,700 on
  the profile page are readable without JavaScript.
- Profile page opens with the answer: "A 7 Brew franchise costs an estimated
  $940,500 to $2,283,500 to open, according to Item 7 of the 2026 Franchise
  Disclosure Document", followed by question-led headings that match what
  people search.
- Profile page shows the filing date, the date it was checked, and an update
  date, and its Article JSON-LD has `datePublished`, `dateModified`, and
  `citation` / `isBasedOn` pointing to the state filing.
- Organization JSON-LD links `publishingPrinciples`, `correctionsPolicy` and
  `ethicsPolicy`, and the founder has an author page with Person schema.

### E-E-A-T: no named reviewer on profile pages (High)

- **Evidence:** `/franchise/7-brew` Article `author` is the Organization; no
  person is named as author or reviewer on the page.
- **Why it matters:** for pages that guide large financial decisions, readers,
  Google's quality guidelines and AI engines all look for a real, qualified
  person accountable for the numbers.
- **Fix:** name the reviewer on the page with a link to their author page, and
  add `"reviewedBy": {"@id": "https://truefranchisecost.com/authors/<slug>#person"}`
  to the WebPage JSON-LD. Use only credentials that are real and checkable
  (TO CONFIRM with the owner).
- **Verify:** the name is visible above the fold; the Rich Results Test and
  Schema Markup Validator show no errors.

### Schema: Organization has no sameAs (Medium)

- **Evidence:** homepage Organization JSON-LD has no `sameAs` property.
- **Why it matters:** `sameAs` tells search and AI engines which official
  profiles belong to this publisher, which helps them recognize the brand as
  one entity.
- **Fix:** add the official profile URLs that exist (TO CONFIRM which ones).
- **Verify:** Schema Markup Validator shows the property.

## Not checked in quick mode

Core Web Vitals and Lighthouse, accessibility, internal-link depth across the
site, duplicate and thin pages at scale, off-site brand mentions, live checks
of whether ChatGPT, Perplexity or Google AI Overviews cite the site. A full
audit covers these and would narrow the 71 to 94 range.

## Is a full audit worth it?

Yes, mainly for the parts quick mode cannot see: AI-answer citations for
"franchise cost" questions and Core Web Vitals from real users. The
foundations are already strong, so the full audit is about growth, not repair.
