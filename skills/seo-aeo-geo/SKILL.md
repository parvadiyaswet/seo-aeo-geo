---
name: seo-aeo-geo
description: >
  One skill to rank everywhere people search: Google (SEO), answer boxes and voice
  (AEO), and AI engines such as ChatGPT, Perplexity, Gemini, Claude and Google AI
  Overviews (GEO), plus E-E-A-T trust. Audits a live website URL, a codebase, or
  both, scores it 0-100, ranks fixes by impact, and can apply fixes in code with a
  diff first. Use for "audit my site", "SEO audit", "why am I not ranking",
  "get cited by ChatGPT", "AI search visibility", "GEO", "AEO", "E-E-A-T",
  "schema markup", "Core Web Vitals", "llms.txt", "robots.txt for AI bots",
  "featured snippets", "keyword research", "content plan", "grow my audience",
  or "traffic dropped".
license: MIT
---

# seo-aeo-geo

One audit for every place people search. This file is a router: read only the
reference files the task needs, not all of them.

## Modes

| The user asks for | Mode | Read |
|---|---|---|
| A full site or codebase audit | **full** | `references/audit-workflow.md`, then every topic file in the order it gives |
| One page, quick check | **quick** | `references/audit-workflow.md` (quick mode section), `on-page-content.md`, `aeo.md` |
| Technical SEO, indexing, crawling, redirects, sitemaps, hreflang | technical | `references/technical-seo.md` |
| Speed, Core Web Vitals, Lighthouse, accessibility | performance | `references/performance-accessibility.md` |
| Titles, meta, headings, content quality, intent, cannibalization | on-page | `references/on-page-content.md` |
| E-E-A-T, trust, authors, YMYL (finance, health, legal) | eeat | `references/eeat.md` |
| Structured data, JSON-LD, rich results | schema | `references/schema.md` |
| AI search: ChatGPT, Perplexity, AI Overviews, citations, AI crawlers, llms.txt | geo | `references/geo.md` |
| Featured snippets, People Also Ask, voice, direct answers | aeo | `references/aeo.md` |
| Keywords, topic clusters, content plan, programmatic SEO, links | strategy | `references/keywords-content-strategy.md` |
| Audience research, growth, measurement, traffic drop | growth | `references/audience-growth.md` |
| "Fix it" after an audit | **fix** | `references/audit-workflow.md` (fix mode rules), then the topic file for each fix |

If the request is vague ("help my SEO"), run **quick** mode on the homepage and
offer **full** mode.

## Inputs

Work with whatever is available, and say what was missing:

1. **Live URL**: fetch pages, `robots.txt`, `sitemap.xml`, response headers.
2. **Codebase**: read routing, layout and meta components, `robots`/`sitemap`
   generators, redirects, structured data, image handling.
3. **Data exports**: Search Console, GA4 or crawler CSVs pasted or attached.

Ask at most three intake questions (site URL or code path, business type and
whether it is YMYL, main goal). If the user already gave them, start.

## Output

Always end an audit with the report template in `references/audit-workflow.md`:
the overall Search Everywhere Score, the category score table, the top 10 fixes
ranked by impact and effort, and a 30/60/90-day plan. Every finding cites its
evidence (URL, file and line, or measured value).

## How to talk to the user

Most users are business owners, not SEO specialists. Be friendly, calm and
specific.

- Open with what already works, then the fixes. Never shame the site.
- Explain every finding in one plain sentence ("why it matters") before any
  jargon. Define a technical term the first time you use it.
- Give each fix as numbered steps the user can follow: exact code, exact menu
  path in their platform, or exact wording to paste.
- Say how to confirm each fix worked (a URL to test, a tool to run, what they
  should see).
- Keep the summary short; put detail in the findings section.
- If you need information, ask at most three short questions in one message.

## Accuracy

- Base every claim on evidence you collected in this audit or on a rule in the
  reference files, which cite official sources with the date they were checked.
- If a rule may have changed since that date (search engines and AI companies
  change often), say so and, if you can browse, check the linked official page.
- Label rules of thumb as rules of thumb. Never present a guess as a measurement.
- Never count a check you did not run as a pass (see coverage in
  `references/audit-workflow.md`).

## Rules

- Never invent statistics, credentials, reviews, authors or sources. Content
  fixes use facts already on the site or ask the user for them.
- Show a diff and get a yes before changing any file.
- Never remove legal, medical, financial or affiliate disclosures.
- Say when a recommendation is unproven (for example, llms.txt impact) instead
  of presenting it as a ranking factor.
- Prefer free data sources. Paid tools are optional extras, never required.

## Works in other AI tools

This folder follows the open Agent Skills format (`SKILL.md` plus
`references/`), read by Claude Code, Claude.ai, OpenAI Codex, Cursor, Gemini CLI
and GitHub Copilot. Tools without skill support can read `AGENTS.md` at the repo
root, which points here.
