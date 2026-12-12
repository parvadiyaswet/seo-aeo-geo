# Technical SEO

Purpose: verify that search engines and AI crawlers can fetch, render, understand and index the pages that matter, and only those pages, from either a live URL or a codebase.

## How to use this file

- **Live mode** (you have a URL): run the curl/fetch checks below. Record raw evidence (status lines, headers, snippets) for every finding.
- **Code mode** (you have a repository): inspect the files listed under "Where to look in a codebase", then confirm in a local build (`npm run build && npm start`, then curl `localhost`) when possible.
- **Both**: prefer live evidence for status codes and headers (CDN and hosting can override code); prefer code evidence for root causes and fixes.
- Severity scale: **Critical** = blocks indexing of important pages or deindexes the site; **High** = large share of pages affected or ranking signals split; **Medium** = efficiency or clarity losses; **Low** = hygiene.
- Report only what was measured. A check you could not run is "not measured", never a pass.

### Live-mode toolkit

```bash
UA_G='Mozilla/5.0 (Linux; Android 6.0.1; Nexus 5X Build/MMB29P) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0 Mobile Safari/537.36 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)'
curl -sI https://example.com/page                       # status + headers
curl -sIL https://example.com/page | grep -iE '^(HTTP|location)'   # full redirect chain
curl -s -A "$UA_G" https://example.com/page -o raw.html # raw HTML as Googlebot smartphone sees it before JS
curl -s https://example.com/robots.txt
curl -s https://example.com/sitemap.xml | head -50
curl -s -o /dev/null -w '%{http_code} %{time_starttransfer}\n' https://example.com/does-not-exist-xyz
```

Compare `raw.html` with the rendered DOM (headless Chrome, Playwright, or DevTools "Elements" after load) to find JavaScript-dependent content. Spoofing the Googlebot UA only shows what the server returns to that string; true Googlebot is verified by reverse DNS, and Search Console's URL Inspection is the authoritative view.

### Where to look in a codebase

| Concern | Next.js (App Router) | Next.js (Pages Router) | Other |
|---|---|---|---|
| robots.txt | `app/robots.ts` or `public/robots.txt` | `public/robots.txt`, `next-sitemap.config.js` | `static/`, `public/`, server config, WordPress virtual robots (SEO plugin settings) |
| Sitemap | `app/sitemap.ts`, `app/**/sitemap.ts`, `generateSitemaps` | `next-sitemap`, `pages/sitemap.xml.ts` | `gatsby-plugin-sitemap`, `@astrojs/sitemap`, Yoast/Rank Math, Hugo/Jekyll templates |
| Title, meta, canonical, robots meta | `metadata` / `generateMetadata` in `layout.tsx` / `page.tsx`, `metadataBase` | `next/head`, `next-seo` (`DefaultSeo`, `NextSeo`) | `react-helmet(-async)`, Vue `useHead`, theme `header.php`, SEO plugin |
| Redirects, rewrites, headers | `next.config.(js|mjs|ts)` `redirects()`, `rewrites()`, `headers()`, `trailingSlash`; `middleware.ts` | same | `vercel.json`, `netlify.toml` / `_redirects`, `.htaccess`, nginx `server {}`, Cloudflare rules |
| Status codes | `notFound()`, `redirect()`, `permanentRedirect()`, `not-found.tsx` | `getServerSideProps` returning `notFound` / `redirect` | framework 404 route, catch-all routes |
| Rendering mode | `"use client"`, `dynamic = 'force-dynamic'`, `generateStaticParams`, `next/dynamic` with `ssr:false` | `getStaticProps` / `getServerSideProps` vs client fetch in `useEffect` | Vite/CRA SPA = CSR by default |
| hreflang / i18n | `metadata.alternates.languages`, `[locale]` segments, i18n middleware | `i18n` in `next.config` | sitemap generator, WPML/Polylang |
| Structured data | JSON-LD `<script type="application/ld+json">` in server components | `next/head` | theme templates, plugins |

Grep starting points: `noindex`, `nofollow`, `canonical`, `robots`, `Disallow`, `hreflang`, `alternates`, `redirect(`, `301`, `302`, `308`, `useEffect(` (data fetched client-side), `ssr: false`, `window.location` (JS redirects), `X-Robots-Tag`.

---

## Checklist

### 1. robots.txt

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| File exists at domain root and returns 200 | `curl -sI https://host/robots.txt` | 200 with `text/plain`. 404 = "allow all" (acceptable, but add one). **5xx = crawlers treat the site as fully disallowed** | Serve a static file; make sure the route is not behind auth or a WAF challenge | 5xx: Critical; 404: Low |
| No accidental site-wide block | Read file for `Disallow: /` under `User-agent: *` or `Googlebot` | No blanket disallow on production | Remove; keep staging blocks out of production builds (env-conditional `robots.ts`) | Critical |
| CSS, JS, images, API endpoints used for rendering are not blocked | Look for `Disallow: /_next/`, `/static/`, `/wp-includes/`, `/assets/`, `/api/` | Rendering resources crawlable | Remove those disallows | High |
| Sitemap declared | `Sitemap:` line with absolute URL that returns 200 | Present and valid | Add `Sitemap: https://host/sitemap.xml` | Low |
| Not used to deindex | Pages that should drop out are not merely disallowed | Disallowed URLs can still be indexed (URL only) from links; a disallowed page's `noindex` is never seen | To deindex: allow crawling and use `noindex`, or remove (404/410) | High |
| No reliance on unsupported directives | `Crawl-delay`, `Noindex:` in robots.txt | Google ignores both (Bing/Yandex honour `Crawl-delay`) | Use server capacity and `noindex` meta/header instead | Low |
| AI crawler policy is deliberate | Look for `GPTBot`, `OAI-SearchBot`, `ChatGPT-User`, `ClaudeBot`, `Claude-SearchBot`, `PerplexityBot`, `Google-Extended`, `Applebot-Extended`, `CCBot`, `Bytespider` groups, and CDN-level bot blocking (e.g. Cloudflare "Block AI bots") | Policy matches the owner's intent. Training bots and AI search bots are separate tokens: blocking `GPTBot` or `ClaudeBot` stops training use but not search citation, which follows `OAI-SearchBot` / `Claude-SearchBot`. `Google-Extended` does not affect Google Search or AI Overviews | Write one group per token; check CDN/WAF rules too, since they override robots.txt | High if AI search bots are blocked unintentionally |

Notes: rules are matched by the most specific `User-agent` group, then the longest matching path; a crawler obeys only its own group if one exists (it does not merge with `*`). User-triggered fetchers (for example a user pasting a link into an assistant) may not honour robots.txt; vendors differ.

### 2. XML sitemaps

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Sitemap reachable and valid XML | `curl -s` the URL; `xmllint --noout sitemap.xml` | 200, `application/xml` or `text/xml`, parses | Fix generator; avoid HTML error pages at the sitemap URL | High |
| Size limits | Count `<loc>` entries; file size uncompressed | <= 50,000 URLs and <= 50 MB per file; use a sitemap index beyond that | Split by type or date with `generateSitemaps` / index file | High |
| Only indexable canonical 200 URLs | Sample 50-100 URLs: `xargs -n1 curl -s -o /dev/null -w '%{http_code} %{url_effective}\n'` | 100% return 200, self-canonical, not noindex, not redirected, not blocked by robots.txt | Filter the generator query (published, canonical, indexable) | High |
| Absolute, canonical-form URLs | Protocol, host, trailing slash match the canonical | Exact match | Use one `siteUrl` / `metadataBase` constant | Medium |
| `lastmod` is truthful | Compare to real content edit dates; look for every URL sharing the build timestamp | Reflects meaningful content changes, W3C date format | Source from CMS `updatedAt`, not build time | Medium |
| `changefreq` / `priority` not relied on | Read file | Google ignores both; harmless but useless | Drop or leave; never treat as a fix | Low |
| Coverage | Compare sitemap set with crawl set and with key templates | Every important indexable page is listed; no orphan-only URLs | Add missing page types (often programmatic, pagination roots, locale variants) | Medium |
| Submitted | Search Console and Bing Webmaster Tools | Submitted and processed without errors | Submit; also reference in robots.txt | Low |
| Specialised sitemaps | News (last 2 days, max 1,000 news entries per file), image, video | Used only where content qualifies | Add when relevant | Low |

IndexNow (Bing, Yandex, Naver, Seznam and others; not Google) can speed discovery on non-Google engines. Treat it as optional.

### 3. Indexability and status codes

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Important pages return 200 | `curl -sI` key templates (home, category, product/article, location) | 200 | Fix routing, auth, geo or bot blocking | Critical |
| No unintended `noindex` | `grep -i 'name="robots"' raw.html`; `curl -sI ... | grep -i x-robots-tag` | No `noindex` on pages meant to rank. Check both meta and header, and both raw and rendered HTML | Remove; make staging-only noindex conditional on environment | Critical |
| noindex not removed by JavaScript | Compare raw vs rendered robots meta | If raw HTML says `noindex`, Google may skip rendering and honour it even if JS removes it | Serve the correct directive in server HTML | High |
| Missing pages return real 404/410 | Fetch a random non-existent URL | 404 or 410, not 200, not a redirect to home | Return proper status (`notFound()` in Next.js); custom 404 page is fine | High |
| No soft 404s | Pages with "no results", "out of stock, gone", empty templates returning 200; Search Console "Soft 404" report | Thin/empty pages return 404/410 or carry real content | Return 404/410, or `noindex` thin search/filter results, or add content | Medium |
| JS content on error pages | Google does not render pages returning non-200 | No reliance on JS-injected content for 4xx/5xx | n/a | Low |
| 5xx rate | Server logs, Search Console Crawl stats | Near zero; sustained 5xx or 429 makes Google slow crawling and can drop URLs | Fix capacity; use 503 + `Retry-After` for planned maintenance only | High |
| Redirect types | `curl -sIL` | 301/308 for permanent moves; 302/307 only for genuinely temporary | Change to permanent; avoid meta-refresh and JS redirects for permanent moves | Medium |
| Redirect chains and loops | `curl -sIL url | grep -c '^HTTP'` | At most 1 hop from any linked or old URL to the final 200 | Point every source straight to the final URL; update internal links to final URLs | Medium (High if loops or on key pages) |
| HTTP, www and trailing-slash variants consolidate | Fetch `http://`, `https://www.`, `https://`, with and without `/` | All variants 301 to one canonical form in one hop | Configure at CDN/host; set Next.js `trailingSlash` to match | High |

### 4. Canonicalization and duplicate content

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Every indexable page has a canonical | `grep -io '<link[^>]*rel="canonical"[^>]*>' raw.html` | Exactly one, absolute URL, in `<head>` of server HTML | Generate per page from route params | High |
| Canonical is self-referencing on originals | Compare to final URL | Matches (protocol, host, slash, case) | Fix `metadataBase` / base URL constant | High |
| Canonical target is a 200, indexable page | Fetch the target | 200, not noindex, not redirected, not blocked | Point at the final URL | High |
| No raw-vs-rendered conflict | Compare canonical in raw and rendered HTML | Identical; Google may pick either if they differ | Set canonical server-side only; remove client-side helmet overrides | High |
| No canonical + noindex mix on the same page | Inspect head | Not both (sends conflicting signals) | Choose one: canonical to consolidate, noindex to exclude | Medium |
| Parameter duplicates handled | Crawl tracking/sort/session params (`?utm_`, `?sort=`, `?sessionid=`) | Canonical to clean URL; internal links never include tracking params | Strip params in links; canonical to clean URL | Medium |
| Near-duplicate templates | Crawl and compare body text (similarity over ~85-90% on many URLs) | Each indexable page has meaningful unique content | Merge, differentiate, or noindex | Medium |
| Canonical is a hint, not a directive | Search Console URL Inspection: "Google-selected canonical" | Matches declared canonical | Align internal links, sitemap and redirects with the declared canonical; re-evaluation can take a couple of weeks | Medium |
| Syndicated / cross-domain copies | Partner sites copy content | Partners use cross-domain canonical or noindex | Agreement with partners | Low |

### 5. URL structure

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Readable, stable URLs | Crawl export | Lowercase, hyphen-separated, descriptive, no IDs-only slugs where avoidable | Change only with 301s; do not churn URLs for cosmetic gains | Low |
| No fragments for distinct content | Look for `#!` or hash routing | Distinct pages have distinct paths (Google ignores fragments) | Switch to history-API routing | High |
| Length | Crawl export | Flag > ~100 characters as a hygiene issue (not a ranking rule) | Shorten new URLs | Low |
| Case and slash consistency | Fetch mixed-case and slash variants | One form; others 301 | Normalize in middleware or server | Medium |

### 6. Site architecture and internal linking

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Click depth | Crawler (Screaming Frog, Sitebulb, or a scripted BFS from home) | Important pages within ~3 clicks of the homepage | Hub/category pages, breadcrumbs, related links | Medium |
| Orphan pages | Diff sitemap / analytics / log URLs against crawl-discovered URLs | No indexable page is reachable only via sitemap | Link from relevant hubs and related content | Medium |
| Links are crawlable `<a href>` | Inspect nav, pagination, "load more", cards | Real `<a href="/path">`; not `onClick` handlers, `<div>`s, or `javascript:` | Use `<Link href>` / `<a>`; keep JS enhancement on top | High |
| Anchor text | Crawl inlink anchors | Descriptive, varied; few "click here" | Rewrite anchors | Low |
| Broken internal links | Crawl for 4xx targets | Zero | Fix or redirect | Medium |
| Links point to final URLs | Crawl for internal links that hit a redirect | Under ~1% of internal links redirect | Update links | Low |
| `nofollow` on internal links | Grep `rel="nofollow"` in templates | Not used to sculpt internal links | Remove | Low |
| Breadcrumbs | Inspect templates | Present on deep templates, with `BreadcrumbList` JSON-LD | Add | Low |

### 7. JavaScript rendering

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Primary content in server HTML | `grep -c` a distinctive sentence from the page in `raw.html` | Main text, headings, links, title, meta description, canonical, robots and JSON-LD present before JS runs | SSR or SSG for public pages; CSR only behind login | High (Critical if the body is empty) |
| Rendering mode of key routes | Code: `"use client"` at page level, data fetched in `useEffect`, `dynamic(..., { ssr:false })` wrapping main content; Next.js build output (`○` static, `●` SSG, `ƒ` dynamic) | Content-bearing routes render on server or at build | Move data fetching to server components / `getStaticProps` / `getServerSideProps`; keep client components for interactivity | High |
| AI crawlers see content | Most AI crawlers do not execute JS; use the raw HTML as their view | Same as above | Same as above | High for AEO/GEO |
| Hydration errors | Browser console; React "Hydration failed" / text mismatch warnings | None on key templates | Remove non-deterministic render output (dates, random IDs, `window` checks in render) | Medium |
| Dynamic rendering (serving bots a different prerender) | Compare responses with bot vs browser UA | Avoid for new builds; Google calls it a workaround | Migrate to SSR/SSG; if kept, content must match | Medium |
| Lazy content discoverable | Content loaded on scroll or click | Infinite scroll backed by paginated URLs; tabs/accordions present in DOM | Render in HTML, reveal with CSS/JS | Medium |
| Googlebot fetch limit | Size of raw HTML | Googlebot uses the first 2 MB of an HTML file (uncompressed); content beyond is ignored | Remove inlined base64 assets and giant JSON payloads (`__NEXT_DATA__` bloat) | Medium |
| Resources not blocked | URL Inspection "page resources" | No blocked JS/CSS/API needed for render | Fix robots.txt or CORS | High |

### 8. Mobile-first indexing

Google indexes with a smartphone crawler. What the mobile page lacks, Google treats as missing.

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Viewport meta | `grep -i 'name="viewport"' raw.html` | `width=device-width, initial-scale=1`; no `user-scalable=no` / `maximum-scale=1` (also an accessibility failure) | Fix layout meta | High |
| Content parity | Fetch with mobile and desktop UAs (or compare responsive breakpoints) | Same primary content, headings, links, structured data, robots meta, title and description | Do not hide content on mobile; separate m-dot sites need bidirectional `alternate`/`canonical` | High |
| No horizontal scroll, readable text, tappable targets | Lighthouse mobile, DevTools device mode | No overflow at 320-360 px; targets >= 24x24 CSS px (WCAG 2.2 AA) | Responsive CSS | Medium |
| Intrusive interstitials | Load on mobile | No full-screen popups covering content on arrival from search (legal/cookie notices and age gates are acceptable) | Banners instead of overlays | Medium |

### 9. HTTPS and security headers

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| HTTPS everywhere | `curl -sI http://host/` | 301 to HTTPS in one hop; valid certificate covering apex and www; no expiry within 30 days | Host/CDN config, auto-renewing certificates | Critical if broken |
| Mixed content | Console warnings; grep `http://` in `src=`/`href=` of HTML and CSS | None | Use `https://` or protocol-relative asset URLs | Medium |
| HSTS | `curl -sI https://host | grep -i strict-transport` | `max-age` >= 31536000 (add `includeSubDomains`; `preload` only when every subdomain is HTTPS) | Add header at CDN or `next.config` `headers()` | Medium |
| Other headers | Same | `X-Content-Type-Options: nosniff`, `Referrer-Policy`, a CSP (or `frame-ancestors` / `X-Frame-Options`) | Add headers | Low |

Security headers protect users and trust; they are not confirmed ranking signals. HTTPS is a lightweight confirmed signal.

### 10. International and hreflang

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Valid codes | Extract `hreflang` values (HTML head, HTTP `Link` header, or sitemap `xhtml:link`) | ISO 639-1 language, optional ISO 3166-1 alpha-2 region (`en`, `en-GB`, `pt-BR`); `en-UK` is invalid (use `en-GB`); region alone is invalid | Correct codes | High |
| Self-reference | Each page lists itself | Present | Add | Medium |
| Return links (reciprocity) | For each alternate, fetch it and confirm it links back | Every pair bidirectional; unreciprocated annotations are ignored | Generate all alternates from one shared mapping | High |
| Targets are canonical 200s | Fetch each alternate | 200, self-canonical, indexable; canonical never points across languages | Fix canonical to self; do not canonicalize locales to the default language | High |
| `x-default` | Look for `hreflang="x-default"` | Present for the fallback/selector page (recommended, not mandatory) | Add | Low |
| One method only | Check HTML, headers and sitemap | One consistent source (mixing invites conflicts) | Consolidate | Low |
| No forced geo-redirects | Fetch with different `Accept-Language` / from different regions | Users and Googlebot (mostly US IPs) can reach every locale; suggest via banner instead | Remove IP/language auto-redirects or exempt crawlers by making all URLs reachable | High |
| Real localisation | Compare locale pages | Translated main content, local currency, units, contact details; not just a translated nav | Localise content; machine translation needs human QA | Medium |
| `lang` attribute | `<html lang>` | Matches page language | Set per locale | Low |

Bing relies more on `content-language` meta/header and `<html lang>` than on hreflang. URL structure choice (ccTLD, subdirectory, subdomain) is a business trade-off; subdirectories are the simplest to maintain.

### 11. Pagination, faceted navigation and crawl budget

Crawl budget matters mainly for large sites (roughly 10k+ URLs) or sites with fast-changing inventory.

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Paginated series crawlable | Inspect page 2+ | Each page has its own URL (`?page=2` or `/page/2/`), `<a href>` links, and a self-canonical (not canonical to page 1) | Fix canonicals and links; `rel=next/prev` is no longer used by Google (harmless) | Medium |
| Infinite scroll / load more | Disable JS, look for links | Backed by paginated URLs reachable via links | Add paginated fallback | Medium |
| Facet explosion | Crawl or logs: counts of parameter combinations | Only valuable facet combinations (with search demand) are indexable; the rest are not linked crawlably, or are noindexed/disallowed | Allowlist indexable facets with static paths; canonical or disallow the rest; avoid crawlable links for multi-select combos | High on e-commerce |
| Internal search results | `site:` sample, logs | Not indexable; not linked | `noindex` and/or disallow `/search` | Medium |
| Out-of-stock and discontinued products | Templates | Temporarily out of stock: keep 200 with availability; permanently gone: 301 to closest relevant item or 404/410 (not mass redirects to home) | Implement per state | Medium |
| Crawl waste | Log files (below) | Bots spend most hits on indexable URLs | Fix traps (calendars, session IDs, infinite filters) | Medium |

Note that `robots.txt` disallow saves crawl budget but does not consolidate signals; `noindex` and canonical consolidate but still cost crawls. Pick per case.

### 12. Log file analysis

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Verified bot hits | Filter access logs by UA, then verify via reverse DNS (`host <ip>` should resolve to `googlebot.com` / `google.com`, then forward-confirm) or Google's published IP ranges | Fake Googlebots excluded before analysis | n/a | n/a |
| Crawl distribution | Group hits by directory and status | Key sections crawled regularly; few hits on parameters, redirects, 404s | Fix linking and traps | Medium |
| Status mix for bots | Count 3xx/4xx/5xx served to bots | 5xx near zero; 3xx and 4xx a small share | Fix sources | High if 5xx |
| Fresh pages discovered | Time from publish to first bot hit | Days, not weeks, for important pages | Sitemaps with accurate `lastmod`, internal links from crawled hubs | Low |
| AI crawler activity | Count hits by AI bot tokens | Matches the intended policy | Adjust robots.txt or CDN rules | Low |

### 13. Programmatic, local and e-commerce specifics

- **Programmatic pages** (location x service, comparison, glossary at scale): each page needs unique, useful data, not a swapped keyword. Watch index coverage ("Crawled - currently not indexed" growing is a quality signal). Roll out in batches, track indexation per batch, and noindex pages that lack data. Severity High when thousands of near-empty pages exist (scaled-content abuse risk).
- **Local / multi-location**: one crawlable page per location with consistent name, address and phone in HTML (not only in an embedded map or image), linked from a locations hub, with `LocalBusiness` JSON-LD.
- **E-commerce**: variant URLs (colour/size) canonical to the main product unless variants have distinct demand; product JSON-LD in server HTML (JS-injected Product markup can be processed late); facets and sorting handled as in section 11.

### 14. Monitoring and regression (drift)

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Baseline captured | Store per-template snapshots: status, title, meta description, canonical, robots, hreflang, H1, JSON-LD types | Baseline exists before releases and migrations | Snapshot script in CI | Medium |
| Release diff | Re-run after each deploy; diff against baseline | No unintended changes to robots, canonical, status, noindex | Block deploys on Critical diffs | High |
| Migration readiness | Redirect map from every old URL (from logs, sitemap, backlinks, analytics) to its new equivalent | 100% of URLs with traffic or links mapped 1:1; tested before launch | Build and test the map; keep redirects for at least a year, ideally permanently | Critical during migrations |
| Search Console | Page indexing report, Crawl stats, Core Web Vitals, manual actions | No sudden drops or new error classes | Investigate per class | High |

---

## Common fixes by framework

### Next.js (App Router)

- Set `metadataBase` once in the root `layout.tsx`, then `alternates: { canonical: '/path' }` per page via `generateMetadata`. Avoid a hard-coded canonical in the root layout, which makes every page canonical to the homepage (a frequent, Critical bug).
- `app/robots.ts` returning `rules` and `sitemap`; gate a full `disallow: '/'` on a non-production environment variable, and confirm production output with curl after deploy.
- `app/sitemap.ts` built from the same data source as the pages; use `generateSitemaps` for more than 50,000 URLs; set `lastModified` from content timestamps.
- Permanent redirects in `next.config` `redirects()` with `permanent: true` (emits 308, treated like 301). Keep large maps out of middleware where possible; middleware runs on every request.
- Use `notFound()` for missing records so the route returns 404, not a 200 "not found" view. In streaming responses, call it before rendering starts or the status may already be 200.
- Keep content-bearing pages as server components; push `"use client"` down to interactive leaves. Do not wrap main content in `dynamic(() => ..., { ssr: false })`.
- Watch `__NEXT_DATA__` / RSC payload size; pass only needed fields to client components.
- hreflang: `alternates.languages` in `generateMetadata` from one locale map; `x-default` key supported.
- Security headers via `headers()` in `next.config` or the host (`vercel.json`).

### Next.js (Pages Router)

- `getStaticProps` / `getServerSideProps` for SEO content; return `{ notFound: true }` and `{ redirect: { destination, permanent: true } }` for correct status codes.
- `next-seo` `DefaultSeo` must not set a global canonical; set per page.
- `next-sitemap` with `exclude` for noindex routes and `robotsTxtOptions` to generate robots.txt.

### React SPA (Vite, CRA, client-only routers)

- Biggest risk: empty `<div id="root">` in raw HTML, a single shared title, and every unknown route returning 200 (`index.html` fallback = site-wide soft 404s).
- Preferred fix: move public pages to an SSR/SSG framework (Next.js, Remix/React Router framework mode, Astro). Interim: build-time prerendering for public routes.
- `react-helmet-async` titles and canonicals only exist after JS; AI crawlers and first-pass indexing miss them.
- Configure the host to return 404 for unknown paths that are not app routes, or render a `noindex` 404 view and accept the soft-404 risk only as a stopgap.
- Use `<a href>` (router `<Link>`), never click handlers, for navigation.

### WordPress

- Settings > Reading: "Discourage search engines" unchecked on production (adds a site-wide `noindex`).
- One SEO plugin only (Yoast, Rank Math, or similar), controlling titles, canonicals, sitemaps (`/sitemap_index.xml`) and robots meta; core sitemaps (`/wp-sitemap.xml`) are disabled when a plugin provides its own.
- Noindex thin archives (tag, date, author on single-author sites, attachment pages; redirect attachment URLs to the parent or file).
- Permalinks set to post name; changes require redirects (Redirection plugin or server rules).
- WooCommerce: canonical filtered and sorted URLs to the base category; handle `?add-to-cart=` and `?orderby=` parameters.
- Keep core, theme and plugins patched; check the server version exposed in headers.

### Static sites (Hugo, Jekyll, Eleventy, Astro, Gatsby)

- Set the base URL (`baseURL`, `url`, `site`) correctly; wrong values produce wrong canonicals and sitemap URLs.
- Use the built-in or official sitemap plugin; exclude drafts and noindex pages.
- Configure the host for trailing slashes, a real 404 page that returns status 404, and redirects (`_redirects`, `netlify.toml`, `vercel.json`, S3/CloudFront rules).
- Static hosts often serve both `/page` and `/page/` or `/page.html`; pick one and redirect the rest.

---

## Notes on contested or unverified claims

- **llms.txt**: Google has said Search does not use it and that no special file or markup is needed for its AI features. Some other AI tools may read it; no reliable evidence shows a ranking or citation effect. Treat it as optional, low-cost hygiene, never as a fix for crawl or index problems.
- **Crawl budget** is rarely the bottleneck for sites under ~10k URLs; on small sites, indexing problems are usually quality or duplication, not budget.
- **Core Web Vitals** are a ranking input but a modest one; see `performance-accessibility.md`. INP replaced FID in March 2024; do not report FID.
- **URL keywords, length and depth thresholds** above are practical heuristics, not documented ranking rules.
