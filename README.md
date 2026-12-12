# seo-aeo-geo

**One skill to rank everywhere people search: Google, answer boxes, and AI engines.**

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
AGENTS.md                          pointer for agents without skill support
.claude-plugin/                    Claude Code plugin and marketplace manifests
```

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

## Contributing

Issues and pull requests are welcome: new checks, corrections when search
engines change their rules, and translations.

## License

MIT. See [LICENSE](LICENSE). Third-party notices in
[`THIRD_PARTY_LICENSES/`](THIRD_PARTY_LICENSES/).
