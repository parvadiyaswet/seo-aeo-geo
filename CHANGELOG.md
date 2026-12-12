# Changelog

## 1.1.1 (2026-12-13)

- Googlebot verification no longer accepts `googleusercontent.com` (any Google Cloud
  customer resolves there).
- GEO and AEO rubrics are marked as standalone; quick and full audits use the
  deductions in audit-workflow.md, so scores are consistent.
- FTC review rule summarized accurately (fake, paid-for-sentiment and undisclosed
  insider reviews), marked as not legal advice.
- FAQ retirement and PageSpeed API sources corrected; YMYL factual-error cap is 39
  everywhere; robots.ts example matches the robots.txt template.
- Example audit: a missing reviewer on YMYL pages is now High, range 71 to 94.
- README: new Responsible use section (own sites only, no affiliation, not legal
  advice).

## 1.1.0 (2026-12-12)

Accuracy and usability release.

- **Fact-checked every reference file** against official sources (Google
  Search Central, web.dev, Chrome for Developers, OpenAI, Anthropic, Perplexity,
  Apple, Meta, Bing, schema.org, W3C, FTC). Over 100 corrections, including:
  Search Console's Generative AI report and AI-feature opt-out setting, Bing's
  AI Performance report and new AI training/grounding controls, GA4's AI
  Assistant channel, current rich-result retirements with exact dates, Event
  and Product markup requirements, robots.txt group rules (RFC 9309), Next.js 16
  changes (proxy.ts, image preload), Lighthouse scoring weights, the latest
  Search Quality Rater Guidelines and YMYL categories, and FTC disclosure and
  fake-review rules.
- Each reference file now ends with "Sources (checked 2026-12-12)" and links
  key claims inline. Rules of thumb are labelled as such.
- **Much more practical:** step-by-step fixes with copy-paste code for every
  High and Critical check (macOS/Linux and Windows), templates with
  placeholders instead of invented facts, a worked example and a glossary in
  every file.
- **Friendlier output:** the skill leads with what works, explains each issue
  in plain language, and says how to confirm each fix.
- New docs: GETTING-STARTED, PROMPTS, FAQ, and a real example audit.
## 1.0.1 (2026-12-12)

Fixes found by running the skill on a live site.

- Scoring: unchecked items no longer count as passes. Each category now reports
  coverage (checks run / checks available) and is capped by it; low-coverage
  audits report an estimate range instead of one number.
- Quick mode: on YMYL sites, or sites whose value is in product, profile or
  article pages, it audits one money page as well as the homepage.
- PageSpeed: when the keyless API returns HTTP 429, it falls back to an API
  key, then local Lighthouse, then marks Performance N/A. It never guesses
  Core Web Vitals.

## 1.0.0 (2026-12-12)

First release: one router skill and ten reference files for SEO, AEO, GEO and
E-E-A-T audits.