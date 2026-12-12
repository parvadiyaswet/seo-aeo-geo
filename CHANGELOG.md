# Changelog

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