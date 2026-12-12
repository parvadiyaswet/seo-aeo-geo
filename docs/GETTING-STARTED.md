# Getting started

This guide takes you from zero to your first audit in about 10 minutes. No SEO
experience needed.

## 1. Install

Pick the tool you use. You only need one.

### Claude Code

Type these two lines inside Claude Code:

```
/plugin marketplace add parvadiyaswet/seo-aeo-geo
/plugin install seo-aeo-geo@seo-aeo-geo
```

Restart Claude Code. Check it worked by typing `/plugin` and looking for
`seo-aeo-geo` in the installed list.

To get new versions later:

```
/plugin marketplace update seo-aeo-geo
```

### Claude.ai (web or desktop app)

1. Download this repository as a ZIP (green **Code** button, then **Download ZIP**).
2. Unzip it and zip only the `skills/seo-aeo-geo` folder.
3. In Claude.ai open **Settings > Capabilities > Skills**, choose **Upload skill**
   and select that ZIP.
4. Make sure the skill's switch is on.

### OpenAI Codex, Cursor, Gemini CLI, GitHub Copilot and others

Copy the skill folder into your project (or your tool's global skills folder):

macOS / Linux:

```
git clone https://github.com/parvadiyaswet/seo-aeo-geo
mkdir -p .agents/skills
cp -r seo-aeo-geo/skills/seo-aeo-geo .agents/skills/
cp seo-aeo-geo/AGENTS.md ./AGENTS.md   # only if your project has no AGENTS.md yet
```

Windows PowerShell:

```
git clone https://github.com/parvadiyaswet/seo-aeo-geo
New-Item -ItemType Directory -Force .agents\skills | Out-Null
Copy-Item -Recurse seo-aeo-geo\skills\seo-aeo-geo .agents\skills\
```

If your project already has an `AGENTS.md`, add this line to it instead:

```
For SEO, AEO, GEO or E-E-A-T work, read .agents/skills/seo-aeo-geo/SKILL.md first.
```

## 2. Run your first audit

Start with a quick check. It looks at your homepage plus one important page and
takes a few minutes:

```
Quick SEO, AEO and GEO check of https://your-site.com
```

The skill may ask up to three short questions first (what the site does,
whether it gives money, health or legal guidance, and your main goal). Answer
in a few words; it uses this to weigh the scores.

## 3. Read the results

You get:

- **A score or a score range.** A quick check runs only part of the checks, so
  it shows a range such as "71 to 94". That is honest, not a bug. A full audit
  narrows it.
- **What already works.** Keep these.
- **The top fixes,** each with the evidence (the exact URL, file or measured
  value), a one-line reason in plain English, the fix, and how to confirm it
  worked.
- **What was not checked,** so you know the limits.

See a real example: [examples/quick-audit-franchise-research-site.md](../examples/quick-audit-franchise-research-site.md).

## 4. Fix things

If your site's code is open in your AI tool, ask:

```
Fix the top 3 issues from the audit
```

The skill shows you each change as a diff and waits for your OK before it
edits anything. It never invents facts: if a fix needs information it does not
have (an author's credentials, a business address), it leaves a clear
`TO CONFIRM` note for you.

If your site is on WordPress, Shopify, Wix or similar, ask:

```
Give me step-by-step instructions to make these fixes in WordPress
```

## 5. Go deeper

When the quick check looks good, run the full audit:

```
Full SEO, AEO, GEO and E-E-A-T audit of https://your-site.com
```

For more ready-made prompts, see [PROMPTS.md](PROMPTS.md). If something does
not work, see [FAQ.md](FAQ.md).

## Optional: better data

The skill works with no accounts at all. These free extras make results more
precise:

| Extra | What it adds | How |
|---|---|---|
| Google Search Console | Real searches, clicks and indexing problems | Export the Performance report as CSV and attach it, or paste it in |
| PageSpeed Insights API key | Avoids "too many requests" errors for speed checks | Create a free key in Google Cloud Console and give it to the agent when asked |
| Search Console "Generative AI" report | Impressions and clicks from Google AI Overviews and AI Mode | Open it under Performance in Search Console and export it |
| Bing Webmaster Tools | Bing data, plus the AI Performance report: how often Copilot and Bing AI answers cite your pages | Import your sites from Search Console in one click |
