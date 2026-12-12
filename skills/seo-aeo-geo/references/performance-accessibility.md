# Performance, Accessibility and Best Practices

Purpose: measure and fix page speed (Core Web Vitals), accessibility (WCAG 2.2 AA) and general web best practices, with evidence from field data, lab traces and source code.

## How to use this file

- **Field data first.** Core Web Vitals are judged on real users at the **75th percentile**, per device class (mobile and desktop separately), over a rolling 28 days. Sources: CrUX via PageSpeed Insights or the CrUX API (URL level, falling back to origin level), Search Console "Core Web Vitals" report, or your own RUM (`web-vitals` library).
- **Lab data to diagnose.** Lighthouse (CLI, DevTools, PageSpeed Insights) and DevTools performance traces explain *why*; they do not decide pass/fail. Lab INP does not exist: Lighthouse reports Total Blocking Time (TBT) as a proxy.
- **Code to fix.** Trace the failing metric to the resource or component, then to the file.
- Low-traffic sites often have no CrUX data. Say so, use lab data as a proxy, and label it as such.
- Severity scale: **Critical** = blocks users or fails a metric badly on key templates; **High** = fails a threshold or a WCAG A/AA criterion on key flows; **Medium** = "needs improvement" or a localized failure; **Low** = hygiene.

### Commands

```bash
# Lighthouse, mobile emulation (default), JSON output
npx lighthouse https://example.com --output=json --output-path=lh.json --quiet --chrome-flags="--headless"
# PageSpeed Insights API (lab + CrUX field data); a key is recommended for repeated use
curl -s "https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=https://example.com&strategy=mobile&category=performance&category=accessibility&category=best-practices&category=seo"
# CrUX API (p75 field data), requires an API key
curl -s -X POST "https://chromeuxreport.googleapis.com/v1/records:queryRecord?key=$KEY" -d '{"url":"https://example.com/","formFactor":"PHONE"}'
# Accessibility engine
npx @axe-core/cli https://example.com
npx pa11y https://example.com --standard WCAG2AA
# Compression and caching headers
curl -sI -H 'Accept-Encoding: br,gzip' https://example.com/ | grep -iE 'content-encoding|cache-control|age|cf-cache-status|x-vercel-cache'
```

Lighthouse scores vary run to run (network, CPU, extensions). Run 3-5 times and use the median; never quote a single score as proof.

### Real-user monitoring (when the codebase has none)

```js
// npm i web-vitals ; send p75-ready samples to your analytics endpoint
import { onLCP, onINP, onCLS, onTTFB } from 'web-vitals/attribution';
function send(metric) {
  navigator.sendBeacon('/rum', JSON.stringify({
    name: metric.name, value: metric.value, rating: metric.rating,
    page: location.pathname, target: metric.attribution?.interactionTarget || metric.attribution?.element
  }));
}
onLCP(send); onINP(send); onCLS(send); onTTFB(send);
```

The attribution build reports which element or interaction caused the value, which turns a failing metric into a file to fix. Next.js also exposes `useReportWebVitals` from `next/web-vitals`.

---

## Checklist

### 1. Core Web Vitals thresholds

| Metric | Good | Needs improvement | Poor | What it measures |
|---|---|---|---|---|
| LCP (Largest Contentful Paint) | <= 2.5 s | 2.5-4.0 s | > 4.0 s | When the largest image or text block in the viewport renders |
| INP (Interaction to Next Paint) | <= 200 ms | 200-500 ms | > 500 ms | Latency from user input to the next frame, across the visit (roughly the worst interaction) |
| CLS (Cumulative Layout Shift) | <= 0.1 | 0.1-0.25 | > 0.25 | Largest burst of unexpected layout shift |

A URL group "passes" only when all three are good at p75. Supporting metrics: TTFB (good <= 0.8 s), FCP (good <= 1.8 s), TBT in the lab (good <= 200 ms). INP replaced FID as a Core Web Vital in March 2024; do not report FID.

Severity: any metric "poor" on key templates = High (Critical if it reflects a broken experience, e.g. LCP > 6 s); "needs improvement" = Medium.

### 2. LCP

Break LCP into four parts (DevTools Performance panel "LCP breakdown", or PSI): **TTFB**, **resource load delay**, **resource load duration**, **element render delay**. Fix the largest part first. As a rough target, TTFB and load duration should each be about 40% of LCP and the two delays under 10% each.

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Server response | `curl -o /dev/null -s -w '%{time_starttransfer}\n' URL` from the target region; CrUX TTFB | p75 TTFB <= 0.8 s | CDN/edge caching of HTML, static generation, fewer origin round trips, avoid redirects before the document, database query fixes | High |
| LCP resource discoverable in HTML | Is the LCP image an `<img src>` in raw HTML, or a CSS background / JS-inserted image? | In initial HTML | Render the hero as `<img>` in server HTML; if it must come from CSS/JS, `<link rel="preload" as="image">` | High |
| LCP image not lazy-loaded | Look for `loading="lazy"` on the hero | Never lazy on the LCP element | Remove `loading="lazy"`; lazy-load only below-the-fold images | High |
| LCP image prioritized | `fetchpriority="high"` on the hero `<img>` | Present on exactly one or two hero candidates | Add `fetchpriority="high"` | Medium |
| LCP image weight and format | Network panel size; dimensions vs displayed size | Under ~200 KB for most heroes; AVIF or WebP; not larger than about 2x the displayed size | Responsive `srcset` + `sizes`, modern formats, quality ~70-80 | High |
| Render-blocking CSS and JS | Lighthouse "render-blocking requests" insight | No synchronous scripts in `<head>`; CSS small or critical-inlined | `defer` / `async` scripts; inline critical CSS (keep it under ~14 KB), load the rest normally; remove unused CSS | High |
| Third-party origins | Network panel | Critical third-party origins preconnected; non-critical ones deferred | `<link rel="preconnect">` for at most 2-4 critical origins; load tags after interaction or idle | Medium |
| Client-side rendering delay | LCP element render delay large; content arrives via JS fetch | Hero rendered in server HTML | SSR/SSG the above-the-fold content | High |
| Web font delaying text LCP | Text LCP waits for font | Text painted with a fallback immediately | `font-display: swap` (or `optional`), preload the one critical font, self-host | Medium |
| Repeat visits | Check back/forward cache in DevTools Application > Back/forward cache | Page is bfcache-eligible | Avoid `unload` handlers and `Cache-Control: no-store` on HTML where not needed; close open connections on `pagehide` | Low |

### 3. INP

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Long tasks | DevTools Performance trace while clicking, typing and opening menus; Lighthouse TBT | No task > 50 ms on the main thread during interactions; TBT <= 200 ms | Split work; yield to the main thread (`await scheduler.yield()` with a `setTimeout` fallback); move heavy computation to a Web Worker | High |
| Event handler cost | Trace "Interactions" track: input delay, processing time, presentation delay | Processing under ~100 ms | Do the visual update first, defer the rest (`requestAnimationFrame` then `setTimeout`); debounce input handlers | High |
| React re-render cost | React DevTools Profiler | Interactions re-render only affected subtrees | `startTransition` / `useDeferredValue` for non-urgent updates, memoization, list virtualization, avoid context that updates on every keystroke | Medium |
| Hydration blocking interactions | Long "hydrate" tasks soon after load | Main thread free within a few seconds on a mid-range phone | Less client JS, server components, islands/partial hydration, lazy-hydrate below-fold widgets | High |
| Large DOM | Lighthouse DOM size; `document.querySelectorAll('*').length` | Under roughly 1,500 nodes is comfortable; more than ~3,000 is a warning | Virtualize long lists, paginate, `content-visibility: auto` for off-screen sections | Medium |
| Third-party scripts | Trace attribution by origin | Tag managers, chat widgets, A/B tools not dominating main thread | Remove unused tags, delay until interaction, use facades for embeds (video, chat) | High |
| Layout thrashing | Trace "Forced reflow" warnings | None in handlers | Batch DOM reads before writes | Medium |

### 4. CLS

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Media dimensions | Grep `<img` / `<video` / `<iframe` without `width`/`height` | Every one has dimensions or a CSS `aspect-ratio` | Add `width`/`height` attributes; reserve space with `aspect-ratio` | High |
| Ads, embeds, banners | DevTools "Layout shift culprits"; Performance "Layout shifts" track | Reserved containers (`min-height`); no content inserted above existing content after load | Reserve slots; place late-loading banners as overlays or at the bottom | High |
| Web fonts | Text reflows when the font swaps | Minimal shift | Metric-matched fallback (`size-adjust`, `ascent-override`, or framework font tools); preload critical fonts | Medium |
| Animations | Look for animated `top`, `left`, `width`, `height`, `margin` | Only `transform` and `opacity` animated | Switch to transforms | Medium |
| Shifts after interaction | Shifts within 500 ms of a user input do not count; later async inserts do | No late inserts | Skeletons with the final size | Medium |

### 5. Images

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Modern formats | Network panel content types; `<picture>` sources | AVIF or WebP for photos (with fallback when needed); SVG for icons and logos | Convert at build or via image CDN; serve by `Accept` header or `<picture>` | Medium |
| Responsive sizes | Compare intrinsic vs rendered size | `srcset` + accurate `sizes`; no 2,000 px image in a 400 px slot | Generate width variants | Medium |
| Lazy loading below the fold | `loading="lazy"` on non-hero images | Below-fold images lazy, hero eager | Add native lazy loading; `decoding="async"` for non-critical images | Medium |
| Compression | Bytes per image | Most content images under ~100-200 KB | Re-encode; strip unneeded metadata (keep copyright/IPTC if wanted) | Medium |
| Alt text | See accessibility section | Meaningful `alt` on content images; `alt=""` on decorative | Write alt text | High (accessibility), Low-Medium (image SEO) |
| Image SEO | File names, surrounding text, image sitemap where images matter | Descriptive file names; images crawlable (not CSS backgrounds) when they should rank | Rename on new uploads; do not mass-rename without redirects | Low |

JPEG XL support is still not broad enough across browsers to serve as the primary format; keep AVIF/WebP with fallback.

### 6. Fonts

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Format and count | Network panel | WOFF2 only; 2-4 font files on the critical path | Drop unused weights; use variable fonts | Medium |
| Display strategy | `@font-face` rules | `font-display: swap` or `optional` | Add | Medium |
| Self-hosting / preconnect | Fonts loaded from a third-party CSS chain | Self-hosted, or preconnect to the font origin | Self-host (also avoids privacy issues with third-party font CDNs) | Low |
| Subsetting | File sizes | Subset to the scripts used (e.g. `unicode-range` for Latin) | Subset at build | Low |

### 7. JavaScript and CSS budgets

Starting guardrails for a typical content or commerce page on mobile. Calibrate to the product; keep an existing project budget if one exists.

| Resource | Budget (compressed transfer) |
|---|---|
| Total page weight | < 1.5 MB |
| JavaScript | < 300 KB (content sites should aim far lower) |
| CSS | < 100 KB |
| Above-the-fold images | < 500 KB |
| Fonts | < 100 KB |
| Third-party | < 200 KB |

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Budget adherence | Lighthouse "network payload" / transfer sizes; bundle analyzer (`@next/bundle-analyzer`, `vite-bundle-visualizer`, `source-map-explorer`) | Within budget | Code-split by route, dynamic `import()` for heavy components, remove large dependencies (moment, lodash full, icon packs), tree-shake | Medium (High if 2x over) |
| Unused JS / CSS | DevTools Coverage tab | Under ~50% unused on first load | Split, purge CSS (Tailwind content config), drop polyfills for modern targets | Medium |
| Legacy JS | Lighthouse "legacy JavaScript" | Modern targets only | Update browserslist; ship ES2017+ | Low |
| Budgets enforced in CI | Look for `lighthouserc`, `size-limit`, `bundlesize` | Present for key routes | Add Lighthouse CI assertions or size-limit | Low |

### 8. Caching, compression and delivery

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Text compression | `curl -sI -H 'Accept-Encoding: br,gzip'` | Brotli (preferred) or gzip on HTML, CSS, JS, JSON, SVG | Enable at CDN/server | High |
| Static asset caching | `cache-control` on hashed assets | `public, max-age=31536000, immutable` on fingerprinted files | Configure at host or `headers()` | Medium |
| HTML caching | `cache-control`, CDN hit headers (`age`, `x-cache`, `cf-cache-status`) | HTML served from edge where possible (`s-maxage` + `stale-while-revalidate`), or fast origin | ISR/SSG, edge caching, or full-page cache | Medium |
| Protocol | DevTools Network "Protocol" column | HTTP/2 or HTTP/3 | Enable at CDN | Low |
| CDN | Response headers, latency from several regions | Global audience served from edge | Use a CDN | Medium |
| Early Hints | Optional, when the trace shows slow HTML generation | Only proven critical preloads/preconnects hinted | `103 Early Hints` via CDN; measure the effect, vendor gains are not guaranteed | Low |

### 9. Lighthouse categories

Lighthouse reports **Performance, Accessibility, Best Practices and SEO** (the PWA category was removed in Lighthouse 12). Recent versions present Performance diagnostics as "insights" shared with the DevTools Performance panel; older audit IDs were renamed or merged, so do not require specific legacy audit IDs. Newer builds also add an agent-oriented category (agentic browsing / accessibility tree for agents); treat its result as a technical signal about how well assistants can operate the page, not as evidence of ranking or AI visibility.

- Performance score is a weighted blend of lab metrics (TBT and LCP weigh most, then CLS, FCP, Speed Index). It is not a Core Web Vitals assessment.
- The Lighthouse SEO category covers basics only (title, meta description, crawlable links, status, `robots`, `hreflang`, canonical, image alt, valid `lang`). A score of 100 does not mean a page is well optimized.
- Accessibility automation catches roughly a third to a half of WCAG issues; manual checks below are required.

### 10. Accessibility (WCAG 2.2 AA)

Accessibility overlaps SEO where machines read the same signals: semantic headings, link text, alt text, page language and accessible names are how crawlers and AI agents understand a page too. Accessibility is not a direct ranking factor; it is a legal and user requirement in many markets (for example the European Accessibility Act, in force since June 2025, and ADA case law in the US).

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Automated scan | axe-core / pa11y / Lighthouse on key templates | Zero serious or critical axe violations | Fix per rule | High |
| Text alternatives (1.1.1) | Images without `alt`; icon buttons without names | Informative images described; decorative `alt=""`; icon buttons have `aria-label` or visible text | Add alt / accessible names | High |
| Color contrast (1.4.3, 1.4.11) | axe; DevTools contrast picker | Text 4.5:1 (3:1 for large text 24 px, or 18.66 px bold); UI components and focus indicators 3:1 | Adjust design tokens | High |
| Page language (3.1.1) | `<html lang>` | Present and correct | Set per locale | Medium |
| Page title (2.4.2) | `<title>` | Unique and descriptive | Generate per page | Medium |
| Headings and landmarks (1.3.1) | Heading outline (DevTools Accessibility pane, HeadingsMap) | One `<h1>` describing the page (a convention, not a WCAG rule), no skipped levels used for styling, `<header>`, `<nav>`, `<main>`, `<footer>` present | Fix markup | Medium |
| Link purpose (2.4.4) | Crawl anchor texts | No ambiguous "click here" / "read more" without context | Descriptive link text or `aria-label` that contains the visible text | Medium |
| Keyboard access (2.1.1, 2.1.2) | Tab through the page with no mouse | Every control reachable and operable; no keyboard traps; logical order | Native `<button>`, `<a href>`, form controls; no `tabindex` > 0 | Critical on key flows |
| Visible focus (2.4.7) and focus not obscured (2.4.11, new in 2.2) | Tab and watch | Focus indicator always visible and not hidden behind sticky headers or cookie banners | Restore `:focus-visible` styles; `scroll-padding-top` for sticky headers | High |
| Skip link (2.4.1) | First Tab press | "Skip to main content" or equivalent landmarks | Add skip link | Low |
| Forms (1.3.1, 3.3.1, 3.3.2) | Inspect inputs | Every input has a `<label>` (placeholder is not a label); errors identified in text and associated with the field (`aria-describedby`); `autocomplete` on personal data fields (1.3.5) | Fix markup | High |
| Target size (2.5.8, new in 2.2) | Measure controls | At least 24x24 CSS px or enough spacing | Increase hit areas | Medium |
| Dragging movements (2.5.7, new in 2.2) | Sliders, sortable lists, maps | Single-pointer alternative exists | Add buttons | Medium |
| Consistent help (3.2.6, new in 2.2) | Compare pages | Help/contact links in the same relative place | Move to a shared layout | Low |
| Redundant entry (3.3.7, new in 2.2) | Multi-step forms | Previously entered data is not requested again | Prefill or offer selection | Low |
| Accessible authentication (3.3.8, new in 2.2) | Login flows | No cognitive test required; paste and password managers allowed; CAPTCHA has an alternative | Allow paste, support passkeys/magic links | High |
| Zoom and reflow (1.4.4, 1.4.10) | 200% zoom; 320 px width | No loss of content, no 2D scrolling; zoom not disabled | Remove `maximum-scale=1` / `user-scalable=no`; responsive layout | High |
| Motion (2.3.3 is AAA, but respect it) | OS reduced-motion setting | Animations reduced under `prefers-reduced-motion` | Add media query | Low |
| Media (1.2.x) | Video and audio | Captions for prerecorded video; transcripts for audio | Add captions (also indexable text) | Medium |
| ARIA used correctly (4.1.2) | axe; inspect custom widgets | Native elements preferred; custom widgets have correct role, name, state; no `aria-hidden` on focusable elements | Replace `div` buttons with `<button>`; follow the ARIA Authoring Practices patterns | High |
| Dynamic updates (4.1.3) | Toasts, cart counts, form results | Announced via `role="status"` / `aria-live` | Add live regions | Medium |

Note: WCAG 2.2 removed 4.1.1 Parsing as a requirement. Manual screen-reader passes (NVDA or JAWS on Windows, VoiceOver on macOS/iOS, TalkBack on Android) on the main user journey are needed for a confident verdict.

### 11. Best practices and security

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Console errors | DevTools console or Lighthouse "errors logged to console" on load and key interactions | Zero errors on key templates | Fix failing requests, hydration mismatches, missing assets | Medium |
| HTTPS and mixed content | See technical-seo.md section 9 | All HTTPS, no mixed content | Fix URLs | Critical / Medium |
| Security headers | `curl -sI` | CSP (at least `frame-ancestors` and a reasonable `script-src`), HSTS, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy` | Add at host/CDN | Medium |
| Vulnerable libraries | `npm audit --omit=dev`, Lighthouse "known vulnerabilities" where shown, server version headers | No known high/critical vulnerabilities in shipped code | Upgrade; remove `X-Powered-By` and version banners | High |
| Deprecated APIs | Lighthouse "deprecations"; console "Deprecation" warnings | None | Replace `unload` handlers (use `pagehide`), synchronous XHR, `document.write`, third-party cookie reliance | Low |
| Image aspect ratio and resolution | Lighthouse image audits | Displayed with correct aspect ratio and adequate resolution for device pixel ratio | Fix sizes | Low |
| Doctype and charset | First bytes of HTML | `<!DOCTYPE html>` and `<meta charset="utf-8">` within the first 1,024 bytes | Fix template | Low |
| No intrusive permission requests | Load page | No geolocation or notification prompt on load | Ask after user action | Medium |
| Paste allowed in inputs | Try paste in password and code fields | Allowed | Remove paste blockers | Medium |
| Source maps | Check whether production `.map` files are public | Intentional decision either way | Upload privately to error tracking if needed | Low |
| Back-button behavior | Navigate in and press Back | No history manipulation that traps users (also a spam-policy issue) | Remove `pushState` hijacks, including from ad scripts | High |

---

## Common fixes by framework

### Next.js

- Images: `next/image` with `priority` (newer versions: `preload`) on the LCP image only, `sizes` matched to the layout, and `placeholder` for perceived speed. It sets dimensions and lazy-loads others by default; configure `images.formats: ['image/avif', 'image/webp']`.
- Fonts: `next/font` self-hosts, subsets and generates metric-matched fallbacks, removing most font CLS. Load one family with the needed weights.
- Scripts: `next/script` with `strategy="afterInteractive"` or `"lazyOnload"` for analytics and widgets; `"worker"` (Partytown) is experimental.
- Keep pages as server components; mark only interactive leaves with `"use client"` to cut hydration cost (INP). Use `dynamic()` imports for heavy client widgets below the fold.
- Static generation or ISR (`revalidate`) for cacheable pages to cut TTFB; avoid `force-dynamic` on content pages.
- Analyze bundles with `@next/bundle-analyzer`; check `optimizePackageImports` for large icon/UI libraries.
- Add security headers in `next.config` `headers()`; turn off `poweredByHeader`.
- Watch for hydration mismatch errors in the console; they cost INP and show up in Best Practices.

### React SPA (Vite, CRA)

- LCP and SEO both suffer from client rendering. Prerender public routes or move them to an SSR framework.
- Route-level code splitting with `React.lazy` + `Suspense`; vendor chunking in Vite `build.rollupOptions.output.manualChunks` only when it helps caching.
- Put the hero `<img>` and critical CSS in `index.html` or the prerendered HTML so they are discoverable before JS.
- INP: `startTransition` for filtering/search updates, virtualization (`react-window`, TanStack Virtual) for long lists, avoid global state updates on each keystroke.
- Accessibility: manage focus on route changes (move focus to the new `<h1>` or main region and update `document.title`), since SPAs do not reset focus like full page loads.

### WordPress

- Use a full-page cache (host-level, or a caching plugin) and a CDN; this addresses most TTFB problems.
- Since WordPress 6.3, core adds `fetchpriority="high"` to the likely LCP image and skips lazy loading on it; check that themes or plugins do not override this with lazy-load-everything settings.
- Audit plugins: each can add CSS/JS on every page. Use asset-unloading per page or remove unused plugins; heavy page builders and slider plugins are common LCP/INP culprits.
- Serve WebP/AVIF via core support (6.5+ handles AVIF uploads where the server supports it) or an image optimization plugin/CDN. Verify that a `.jpg` URL may in fact serve WebP based on the `Accept` header before flagging the format.
- Defer non-critical JavaScript (theme or optimization plugin setting), but test: deferring jQuery-dependent scripts can break pages.
- Choose an accessibility-ready theme; plugins that inject overlay "accessibility widgets" do not make a site conformant.

### Static sites (Hugo, Jekyll, Eleventy, Astro)

- Usually fast by default; issues come from oversized images, third-party embeds and web fonts. Use the framework's image pipeline (Hugo image processing, `@11ty/eleventy-img`, `astro:assets`) to emit AVIF/WebP with dimensions.
- Astro: keep components static by default and hydrate only interactive islands (`client:visible` / `client:idle` rather than `client:load`).
- Set long-lived immutable caching for fingerprinted assets at the host (`_headers`, `netlify.toml`, `vercel.json`).
- Replace heavy embeds (YouTube, maps, chat) with click-to-load facades.

---

## Notes on contested or unverified claims

- **Ranking weight of Core Web Vitals**: confirmed as a page-experience input but a small one relative to relevance and quality; a "good" CWV result is a tie-breaker, not a growth lever on its own. Present fixes as user-experience and conversion wins first.
- **Lighthouse score vs field data**: sources sometimes treat a Lighthouse score of 90+ as a pass. It is not; field p75 decides. A page can score 95 in the lab and fail INP in the field.
- **Budgets and size targets** in this file are starting heuristics, not standards.
- **Agentic-browsing audits and llms.txt checks** in newer tooling measure readiness for AI agents; there is no evidence they influence search rankings or AI citations.
