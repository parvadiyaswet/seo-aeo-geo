# seo-aeo-geo: SEO, AEO, GEO and E-E-A-T audits in one agent skill

[![Release](https://img.shields.io/github/v/release/parvadiyaswet/seo-aeo-geo)](https://github.com/parvadiyaswet/seo-aeo-geo/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Stars](https://img.shields.io/github/stars/parvadiyaswet/seo-aeo-geo?style=social)](https://github.com/parvadiyaswet/seo-aeo-geo/stargazers)

**One skill to rank everywhere people search: Google, answer boxes, and AI engines.**

**Quick start (Claude Code):**

```
/plugin marketplace add parvadiyaswet/seo-aeo-geo
/plugin install seo-aeo-geo@seo-aeo-geo
```

Then ask: `Audit https://your-site.com`. Other agents: see [Install](#install).

SEO + AEO + GEO + E-E-A-T audits for your website **and** your code, in one agent
skill. Works in Claude Code, Claude.ai, OpenAI Codex, Cursor, Gemini CLI and
GitHub Copilot.

Most SEO skills cover one slice. Installing ten of them gives your agent ten
overlapping `seo-audit` checklists and it picks the wrong one. This skill merges
the best checks from 15 well-known open-source skill packs (91 skills) into one
router plus ten focused reference files, with the duplicates removed.

## What it checks

| Area | Covers |
|---|---|
| **Technical SEO** | Crawling, robots.txt, sitemaps, indexing, canonicals, redirects, JS rendering, hreflang |
| **Performance & accessibility** | Core Web Vitals (LCP, INP, CLS), Lighthouse, images, fonts, WCAG 2.2 |
| **On-page & content** | Titles, meta, headings, intent match, helpful content, cannibalization |
| **E-E-A-T** | Experience, expertise, authority, trust, with a stricter rubric for YMYL (finance, health, legal) |
| **Schema** | JSON-LD templates, current rich-result rules, @id entity graph |
| **GEO** | Citations in ChatGPT, Perplexity, Gemini, Claude and AI Overviews; AI crawlers; llms.txt (with honest caveats) |
| **AEO** | Answer-first content, featured snippets, People Also Ask, voice, local answers |
| **Strategy & growth** | Free keyword research, topic clusters, programmatic SEO, audience research, measurement |

Every audit ends with a **Search Everywhere Score (0-100)**, a category score
table, the top 10 fixes ranked by impact and effort, and a 30/60/90-day plan.
In fix mode it edits your code, showing a diff before each change.

## Why you can trust the results

- **Checked against official sources.** Every reference file lists the
  official pages it relies on (Google Search Central, web.dev, OpenAI, Anthropic
  and Perplexity crawler docs, schema.org, W3C) with the date they were checked.
- **No fake perfect scores.** A check that was not run never counts as a pass.
  Quick checks show a score range and say exactly what was not checked.
- **No invented facts.** Fixes never make up reviews, credentials, statistics or
  sources; missing facts become `TO CONFIRM` notes for you.
- **Rules of thumb are labelled** as rules of thumb, and unproven ideas (such as
  llms.txt) are marked optional.
- **Friendly output.** Findings start with what already works, explain each
  problem in one plain sentence, and give step-by-step fixes you can follow
  without being an SEO expert.

## See it in action

A real quick audit of a live site:
[examples/quick-audit-franchise-research-site.md](examples/quick-audit-franchise-research-site.md)

New here? Start with [docs/GETTING-STARTED.md](docs/GETTING-STARTED.md), then
grab ready-made prompts from [docs/PROMPTS.md](docs/PROMPTS.md). Stuck? See
[docs/FAQ.md](docs/FAQ.md).

## Install

**Claude Code (plugin):**

```
/plugin marketplace add parvadiyaswet/seo-aeo-geo
/plugin install seo-aeo-geo@seo-aeo-geo
```

**Claude Code (skill only), Codex, Cursor, Gemini CLI, Copilot:** copy the
`skills/seo-aeo-geo` folder into your tool's skills folder, for example:

```
git clone https://github.com/parvadiyaswet/seo-aeo-geo
cp -r seo-aeo-geo/skills/seo-aeo-geo ~/.claude/skills/        # Claude Code
cp -r seo-aeo-geo/skills/seo-aeo-geo .agents/skills/          # Codex and others using .agents
```

Or with the skills CLI: `npx skills add parvadiyaswet/seo-aeo-geo`

**Claude.ai:** zip the `skills/seo-aeo-geo` folder and upload it under
Settings > Capabilities > Skills.

## Use

```
Audit https://example.com for SEO, AEO and GEO
Quick check this page: https://example.com/pricing
Audit this codebase for technical SEO and schema, then fix the top 5 issues
Why doesn't ChatGPT mention my brand?
Score my E-E-A-T, it's a personal finance site
Build me a 90-day content plan to grow organic traffic
```

## How it is built

```
skills/seo-aeo-geo/
  SKILL.md                         router: picks the mode, loads only what it needs
  references/
    audit-workflow.md              intake, scoring model, report template, fix rules
    technical-seo.md
    performance-accessibility.md
    on-page-content.md
    eeat.md
    schema.md
    geo.md
    aeo.md
    keywords-content-strategy.md
    audience-growth.md
docs/
  GETTING-STARTED.md               install and first audit in 10 minutes
  PROMPTS.md                       copy-paste prompts for every task
  FAQ.md                           questions and troubleshooting
examples/
  quick-audit-franchise-research-site.md   a real quick audit, start to finish
AGENTS.md                          pointer for agents without skill support
CHANGELOG.md                       what changed in each version
.claude-plugin/                    Claude Code plugin and marketplace manifests
```

Each reference file has step-by-step fixes with copy-paste code, a worked
example, a plain-English glossary, and a "Sources (checked <date>)" list of the
official pages it relies on.

Only the router loads at the start, so it costs few tokens until you use it.

## Credits

Built on the work of these open-source projects. Their checks and ideas were
merged, rewritten and de-duplicated here. Licenses are in
[`THIRD_PARTY_LICENSES/`](THIRD_PARTY_LICENSES/).

| Project | Author | License |
|---|---|---|
| [claude-seo](https://github.com/AgriciDaniel/claude-seo) | Agrici Daniel | MIT |
| [geo-seo-claude](https://github.com/zubair-trabzada/geo-seo-claude) | Zubair Trabzada | MIT |
| [marketingskills](https://github.com/coreyhaines31/marketingskills) | Corey Haines | MIT |
| [amazing-seo-skill](https://github.com/metawhisp/amazing-seo-skill) | metawhisp | Apache-2.0 |
| [best-aeo-skill](https://github.com/metawhisp/best-aeo-skill) | metawhisp | MIT |
| [ultimate-seo-geo](https://github.com/mykpono/ultimate-seo-geo) | Myk Pono | MIT |
| [seo-analysis-skill](https://github.com/ninryt/seo-analysis-skill) | Nina Ryttel | MIT |
| [claude-aeo](https://github.com/KingForm242/claude-aeo) | Corey Fox | MIT |
| [aeo-audit](https://github.com/Canonry/aeo-audit) | AINYC | MIT |
| [omni-impact-aeo-skill](https://github.com/omniimpactlabs/omni-impact-aeo-skill) | Omni Impact | MIT |
| [web-quality-skills](https://github.com/addyosmani/web-quality-skills) | Addy Osmani | MIT |
| [aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills) | Aaron He Zhu | Apache-2.0 |
| [awesome-muse-skills](https://github.com/aicodedecode/awesome-muse-skills) (eeat-audit) | Awesome Muse Skills contributors | MIT |
| [clawfu-skills](https://github.com/guia-matthieu/clawfu-skills) (audience-research) | Guia | MIT |
| [claude-skills](https://github.com/ckorhonen/claude-skills) (content-trend-researcher) | Chris Korhonen | MIT |

## Responsible use

- **Only audit sites you own or are allowed to test.** The scanner sends a handful of ordinary requests (the page, robots.txt, the sitemap, llms.txt and one 404 check), and `--bot-check` repeats the page request with search and AI bot user-agent strings. Use `--bot-check` on your own sites only.
- **Your data stays with you.** The skill has no tracking. Optional tools (PageSpeed Insights, Search Console) use your own accounts and keys; keep keys out of chats and commits.
- **Not legal, financial or medical advice.** Notes on FTC rules, disclosures and YMYL topics explain what official sources say; ask a qualified professional about your own situation.
- **No guarantees.** Search engines and AI assistants decide rankings and citations themselves. This project improves the odds; it cannot promise results.
- **Trademarks.** Google, Bing, ChatGPT, OpenAI, Claude, Anthropic, Perplexity, Gemini, Copilot and other names belong to their owners and are used only to describe compatibility. This project is independent and not affiliated with or endorsed by any of them.
## Related project

[rank-everywhere](https://github.com/parvadiyaswet/rank-everywhere): a fully
original skill with a built-in, zero-install site scanner (robots.txt verdicts
for 16 search and AI bots) and 147 step-by-step plays.

## Support the project

If this skill helped your site, a star helps other people find it, and issues
with ideas or corrections make it better for everyone.

## Contributing

Issues and pull requests are welcome: new checks, corrections when search
engines change their rules, and translations.

## License

MIT. See [LICENSE](LICENSE). Third-party notices in
[`THIRD_PARTY_LICENSES/`](THIRD_PARTY_LICENSES/).
