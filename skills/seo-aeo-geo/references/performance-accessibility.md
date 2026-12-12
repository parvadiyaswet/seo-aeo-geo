# Performance, Accessibility and Best Practices

Purpose: measure and fix page speed (Core Web Vitals), accessibility (WCAG 2.2 AA) and general web best practices, with evidence from field data, lab traces and source code.

Plain-English summary: a page has to load fast, stay still while it loads, react quickly when tapped, and work for people who use a keyboard, a screen reader or large text. Google measures the first three with real visitors' phones and computers; the law in many places requires the last one.

## How to use this file

- **Field data first.** Core Web Vitals are judged on real users at the **75th percentile** (the value that 75% of visits beat), per device class (mobile and desktop separately), over a rolling 28 days ([source](https://developer.chrome.com/docs/crux/methodology)). Sources: CrUX (the Chrome UX Report, Google's public dataset of real Chrome visits) via PageSpeed Insights or the CrUX API (URL level, falling back to origin level), the Search Console "Core Web Vitals" report, or your own RUM (real-user monitoring, for example the `web-vitals` library).
- **Lab data to diagnose.** Lighthouse (CLI, DevTools, PageSpeed Insights) and DevTools performance traces explain *why*; they do not decide pass/fail. Lab INP does not exist in a page-load test: Lighthouse reports Total Blocking Time (TBT) as a proxy.
- **Code to fix.** Trace the failing metric to the resource or component, then to the file.
- Low-traffic sites often have no CrUX data. Say so, use lab data as a proxy, and label it as such.
- Severity scale: **Critical** = blocks users or fails a metric badly on key templates; **High** = fails a threshold or a WCAG A/AA criterion on key flows; **Medium** = "needs improvement" or a localized failure; **Low** = hygiene.
- Figures marked "(rule of thumb)" are community heuristics, not published standards. Say so in the report.

### Commands

macOS / Linux:

```bash
# Lighthouse, mobile emulation (default), JSON output. Add --preset=desktop for desktop.
npx lighthouse https://example.com --output=json --output-path=lh.json --quiet --chrome-flags="--headless=new"
# Read the key lab numbers from the JSON (needs jq)
jq '{lcp: .audits["largest-contentful-paint"].numericValue, tbt: .audits["total-blocking-time"].numericValue, cls: .audits["cumulative-layout-shift"].numericValue, perf: .categories.performance.score}' lh.json
# PageSpeed Insights API (lab + CrUX field data). Category values are UPPERCASE. A key is recommended for repeated use.
curl -s "https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=https://example.com&strategy=MOBILE&category=PERFORMANCE&category=ACCESSIBILITY&category=BEST_PRACTICES&category=SEO" -o psi.json
jq '.loadingExperience.metrics | map_values(.percentile)' psi.json
# CrUX API (p75 field data), requires an API key
curl -s -X POST "https://chromeuxreport.googleapis.com/v1/records:queryRecord?key=$KEY" \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com/","formFactor":"PHONE"}' \
  | jq '.record.metrics | map_values(.percentiles.p75)'
# Accessibility engines
npx @axe-core/cli https://example.com
npx pa11y https://example.com --standard WCAG2AA
# Compression and caching headers
curl -sI -H 'Accept-Encoding: br,gzip' https://example.com/ | grep -iE 'content-encoding|cache-control|^age|cf-cache-status|x-vercel-cache'
```

Windows PowerShell (use `curl.exe`, not `curl`, which is an alias for `Invoke-WebRequest` in Windows PowerShell 5.1):

```powershell
npx lighthouse https://example.com --output=json --output-path=lh.json --quiet --chrome-flags="--headless=new"
$lh = Get-Content lh.json -Raw | ConvertFrom-Json
$lh.audits.'largest-contentful-paint'.numericValue; $lh.audits.'total-blocking-time'.numericValue; $lh.audits.'cumulative-layout-shift'.numericValue
$psi = Invoke-RestMethod 'https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=https://example.com&strategy=MOBILE&category=PERFORMANCE'
$psi.loadingExperience.metrics
$body = '{"url":"https://example.com/","formFactor":"PHONE"}'
(Invoke-RestMethod -Method Post -ContentType 'application/json' -Body $body "https://chromeuxreport.googleapis.com/v1/records:queryRecord?key=$env:KEY").record.metrics
curl.exe -sI -H 'Accept-Encoding: br,gzip' https://example.com/ | Select-String -Pattern 'content-encoding|cache-control|^age|cf-cache-status|x-vercel-cache'
```

PageSpeed Insights category and strategy values are documented as `ACCESSIBILITY`, `BEST_PRACTICES`, `PERFORMANCE`, `SEO` and `DESKTOP`, `MOBILE` ([source](https://developers.google.com/speed/docs/insights/rest/v5/pagespeedapi/runpagespeed)). The CrUX API request format is documented at [source](https://developer.chrome.com/docs/crux/api).

Lighthouse scores vary run to run (network, CPU, extensions). Run 3-5 times and use the median ([source](https://developer.chrome.com/docs/lighthouse/performance/performance-scoring)); never quote a single score as proof.

```bash
for i in 1 2 3 4 5; do npx lighthouse https://example.com --quiet --chrome-flags="--headless=new" --output=json --output-path=run$i.json; done
for i in 1 2 3 4 5; do jq '.audits["largest-contentful-paint"].numericValue' run$i.json; done | sort -n | sed -n 3p   # median LCP in ms
```

```powershell
1..5 | ForEach-Object { npx lighthouse https://example.com --quiet --chrome-flags="--headless=new" --output=json --output-path="run$_.json" }
(1..5 | ForEach-Object { (Get-Content "run$_.json" -Raw | ConvertFrom-Json).audits.'largest-contentful-paint'.numericValue } | Sort-Object)[2]
```

### Real-user monitoring (when the codebase has none)

```js
// npm i web-vitals ; send samples to your analytics endpoint, then compute p75 per page
import { onLCP, onINP, onCLS, onTTFB } from 'web-vitals/attribution';
function send(metric) {
  navigator.sendBeacon('/rum', JSON.stringify({
    name: metric.name, value: metric.value, rating: metric.rating,
    page: location.pathname,
    target: metric.attribution?.interactionTarget || metric.attribution?.target
  }));
}
onLCP(send); onINP(send); onCLS(send); onTTFB(send);
```

The attribution build reports which element or interaction caused the value, which turns a failing metric into a file to fix ([source](https://github.com/GoogleChrome/web-vitals)). Attribution field names differ per metric and between library versions; log the whole `metric.attribution` object once and pick the fields you need. Next.js also exposes `useReportWebVitals` from `next/web-vitals`.

---

## Checklist

### 1. Core Web Vitals thresholds

| Metric | Good | Needs improvement | Poor | What it measures |
|---|---|---|---|---|
| LCP (Largest Contentful Paint) | <= 2.5 s | 2.5-4.0 s | > 4.0 s | When the largest image or text block in the viewport renders ([source](https://web.dev/articles/lcp)) |
| INP (Interaction to Next Paint) | <= 200 ms | 200-500 ms | > 500 ms | Delay from a tap, click or key press to the next frame on screen, across the visit (close to the slowest interaction) ([source](https://web.dev/articles/inp)) |
| CLS (Cumulative Layout Shift) | <= 0.1 | 0.1-0.25 | > 0.25 | Largest burst of unexpected layout shift ([source](https://web.dev/articles/cls)) |

A page or group "passes" only when all three are good at p75 ([source](https://web.dev/articles/vitals)). Supporting metrics: TTFB (Time to First Byte, good <= 0.8 s ([source](https://web.dev/articles/ttfb))), FCP (First Contentful Paint, good <= 1.8 s ([source](https://web.dev/articles/fcp))), TBT in the lab (Lighthouse treats about 200 ms or less on mobile as good). INP replaced FID as a Core Web Vital on 12 March 2024 ([source](https://web.dev/blog/inp-cwv-march-12)); do not report FID.

Severity: any metric "poor" on key templates = High (Critical if it reflects a broken experience, e.g. LCP > 6 s, a rule of thumb); "needs improvement" = Medium.

### 2. LCP

Break LCP into four parts (DevTools Performance panel "LCP breakdown", or PSI): **TTFB**, **resource load delay**, **resource load duration**, **element render delay**. Fix the largest part first. Google's suggested target: TTFB and load duration about 40% of LCP each, and the two delays under 10% each ([source](https://web.dev/articles/optimize-lcp)).

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Server response | `curl -o /dev/null -s -w '%{time_starttransfer}\n' URL` from the target region; CrUX TTFB | p75 TTFB <= 0.8 s | CDN/edge caching of HTML, static generation, fewer origin round trips, avoid redirects before the document, database query fixes | High |
| LCP resource discoverable in HTML | Is the LCP image an `<img src>` in raw HTML, or a CSS background / JS-inserted image? | In initial HTML | Render the hero as `<img>` in server HTML; if it must come from CSS/JS, `<link rel="preload" as="image">` | High |
| LCP image not lazy-loaded | Look for `loading="lazy"` on the hero | Never lazy on the LCP element ([source](https://web.dev/articles/lcp-lazy-loading)) | Remove `loading="lazy"`; lazy-load only below-the-fold images | High |
| LCP image prioritized | `fetchpriority="high"` on the hero `<img>` | Present on one (at most two) hero candidates | Add `fetchpriority="high"` ([source](https://web.dev/articles/fetch-priority)) | Medium |
| LCP image weight and format | Network panel size; dimensions vs displayed size | Under ~200 KB for most heroes (rule of thumb); AVIF or WebP; not larger than about 2x the displayed size | Responsive `srcset` + `sizes`, modern formats, quality ~70-80 (rule of thumb) | High |
| Render-blocking CSS and JS | Lighthouse "Render blocking requests" insight | No synchronous scripts in `<head>`; CSS small or critical-inlined | `defer` / `async` scripts; inline critical CSS (keep it under ~14 KB, rule of thumb), load the rest normally; remove unused CSS | High |
| Third-party origins | Network panel | Critical third-party origins preconnected; non-critical ones deferred | `<link rel="preconnect">` for at most 2-4 critical origins (rule of thumb); load tags after interaction or idle | Medium |
| Client-side rendering delay | LCP element render delay large; content arrives via JS fetch | Hero rendered in server HTML | SSR/SSG the above-the-fold content | High |
| Web font delaying text LCP | Text LCP waits for font | Text painted with a fallback immediately | `font-display: swap` (or `optional`), preload the one critical font, self-host | Medium |
| Repeat visits | DevTools Application > Back/forward cache > "Test back/forward cache" | Page is bfcache-eligible ([source](https://web.dev/articles/bfcache)) | Avoid `unload` handlers; avoid `Cache-Control: no-store` on HTML where not needed; close open connections on `pagehide` | Low |

#### How to fix, step by step: slow server response (High)

1. Measure from a few places and repeat 5 times (one sample is noise):

   ```bash
   for i in 1 2 3 4 5; do curl -o /dev/null -s -w '%{time_starttransfer}\n' https://www.example.com/; done
   ```

   ```powershell
   1..5 | ForEach-Object { curl.exe -o NUL -s -w '%{time_starttransfer}\n' https://www.example.com/ }
   ```

   Also check the CDN cache header: `curl -sI URL | grep -iE 'cf-cache-status|x-vercel-cache|x-cache|^age'`. `MISS` or `DYNAMIC` on every request means HTML is built on every visit.
2. Cache the HTML at the edge when the page is the same for everyone. Next.js App Router: make the page static or time-based:

   ```ts
   // app/blog/[slug]/page.tsx
   export const revalidate = 3600 // rebuild at most once an hour (ISR)
   ```

   Remove `export const dynamic = 'force-dynamic'` and avoid reading cookies/headers in content pages unless needed.
3. Other stacks: send `Cache-Control: public, s-maxage=600, stale-while-revalidate=86400` on cacheable HTML so the CDN keeps it; WordPress: turn on host page caching or a caching plugin.
4. Remove redirects before the page (for example `http` -> `https` -> `www` -> page) by linking straight to the final URL.
5. Verify: re-run step 1 (aim for well under 0.8 s on cached hits) and check CrUX/Search Console TTFB 28 days later.

#### How to fix, step by step: LCP image late, lazy or heavy (High)

1. Find the LCP element: DevTools > Performance > record a reload > click the "LCP" marker; or Lighthouse "Largest Contentful Paint element".
2. Make it a normal image in the server HTML, eager, high priority and with dimensions:

   ```html
   <img src="/img/hero-1200.avif"
        srcset="/img/hero-600.avif 600w, /img/hero-1200.avif 1200w, /img/hero-1800.avif 1800w"
        sizes="100vw" width="1200" height="600"
        fetchpriority="high" alt="Fresh sourdough loaves on a bakery counter">
   ```

   If the hero must be a CSS background, add to `<head>`:

   ```html
   <link rel="preload" as="image" href="/img/hero-1200.avif"
         imagesrcset="/img/hero-600.avif 600w, /img/hero-1200.avif 1200w" imagesizes="100vw" fetchpriority="high">
   ```

3. Next.js 16+: use `loading="eager"` with `fetchPriority="high"` on the hero, or `preload` when the image is discovered late; the old `priority` prop is deprecated since Next.js 16 (still the right prop on Next.js 15 and earlier) ([source](https://nextjs.org/docs/app/api-reference/components/image)):

   ```tsx
   import Image from 'next/image'
   <Image src="/img/hero.jpg" alt="Fresh sourdough loaves" width={1200} height={600}
          sizes="100vw" loading="eager" fetchPriority="high" />
   ```

   And in `next.config.js`: `images: { formats: ['image/avif', 'image/webp'] }`.
4. Shrink the file: export AVIF or WebP at the displayed width (and 2x for sharp screens). Command-line example with the `cwebp` and `avifenc` tools (from the libwebp and libavif packages):

   ```bash
   cwebp -q 75 -resize 1200 0 hero.jpg -o hero-1200.webp
   avifenc -q 60 hero.jpg hero.avif   # -q needs libavif 1.0 or newer
   ```

5. Verify: Lighthouse median of 3-5 runs shows lower LCP and the "LCP request discovery" insight passes; field LCP improves in CrUX within 28 days.

#### How to fix, step by step: render-blocking scripts and CSS (High)

1. List them: Lighthouse "Render blocking requests" insight, or `curl -s URL | grep -iE '<script[^>]*src=' | grep -viE 'defer|async|type="module"'`.
2. Add `defer` to scripts that are not needed for first paint: `<script src="/js/app.js" defer></script>`.
3. Load analytics and widgets late. Next.js:

   ```tsx
   import Script from 'next/script'
   <Script src="https://www.googletagmanager.com/gtag/js?id=G-XXXX" strategy="afterInteractive" />
   <Script src="https://widget.example-chat.com/loader.js" strategy="lazyOnload" />
   ```

4. Remove unused CSS (DevTools Coverage tab), and for large sites inline only the CSS for the top of the page.
5. Verify: re-run step 1 (empty list), then Lighthouse: FCP and LCP should drop.

### 3. INP

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Long tasks | DevTools Performance trace while clicking, typing and opening menus; Lighthouse TBT | No task > 50 ms on the main thread during interactions (a "long task" is defined as over 50 ms ([source](https://web.dev/articles/optimize-long-tasks))); TBT <= 200 ms | Split work; yield to the main thread (`await scheduler.yield()` with a `setTimeout` fallback); move heavy computation to a Web Worker | High |
| Event handler cost | Trace "Interactions" track: input delay, processing time, presentation delay | Processing under ~100 ms (rule of thumb) | Do the visual update first, defer the rest; debounce input handlers | High |
| React re-render cost | React DevTools Profiler | Interactions re-render only affected subtrees | `startTransition` / `useDeferredValue` for non-urgent updates, memoization, list virtualization, avoid context that updates on every keystroke | Medium |
| Hydration blocking interactions | Long "hydrate" tasks soon after load | Main thread free within a few seconds on a mid-range phone | Less client JS, server components, islands/partial hydration, lazy-hydrate below-fold widgets | High |
| Large DOM | Lighthouse "Optimize DOM size" insight; `document.querySelectorAll('*').length` | The older Lighthouse audit warned above ~800 body nodes and failed above ~1,400; Lighthouse 13 moved this into an insight ([source](https://developer.chrome.com/docs/lighthouse/performance/dom-size)) | Virtualize long lists, paginate, `content-visibility: auto` for off-screen sections | Medium |
| Third-party scripts | Trace attribution by origin | Tag managers, chat widgets, A/B tools not dominating main thread | Remove unused tags, delay until interaction, use facades for embeds (video, chat) | High |
| Layout thrashing | Trace "Forced reflow" warnings | None in handlers | Batch DOM reads before writes | Medium |

#### How to fix, step by step: slow interactions (High)

1. Reproduce: DevTools > Performance > turn on CPU throttling (4x or 6x slowdown) > record > use the slow control (menu, filter, add to cart) > stop. Look at the "Interactions" track and the long task under it.
2. If one handler does a lot, paint first, then yield before the rest:

   ```js
   function yieldToMain() {
     if (globalThis.scheduler?.yield) return scheduler.yield();
     return new Promise((resolve) => setTimeout(resolve, 0));
   }

   button.addEventListener('click', async () => {
     showSpinner();          // visible feedback right away
     await yieldToMain();    // let the browser paint
     recalculateCart();      // heavy work afterwards
     await yieldToMain();
     sendAnalytics();
   });
   ```

   `scheduler.yield()` is not in every browser yet, hence the fallback ([source](https://developer.mozilla.org/en-US/docs/Web/API/Scheduler/yield)).
3. React: mark slow updates as non-urgent so typing stays responsive:

   ```tsx
   const [query, setQuery] = useState('')
   const [isPending, startTransition] = useTransition()
   <input value={query} onChange={(e) => {
     setQuery(e.target.value)
     startTransition(() => setFilter(e.target.value)) // expensive list filter
   }} />
   ```

4. Delay third-party tags until the user interacts or the page is idle (`strategy="lazyOnload"` in Next.js), and remove tags nobody uses.
5. Verify: record the same interaction again; the long task should be split into pieces under 50 ms, and field INP (CrUX or your RUM) should fall below 200 ms over the next 28 days.

### 4. CLS

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Media dimensions | Grep `<img` / `<video` / `<iframe` without `width`/`height` | Every one has dimensions or a CSS `aspect-ratio` | Add `width`/`height` attributes; reserve space with `aspect-ratio` | High |
| Ads, embeds, banners | DevTools Performance "Layout shifts" track and layout shift culprits | Reserved containers (`min-height`); no content inserted above existing content after load | Reserve slots; place late-loading banners as overlays or at the bottom | High |
| Web fonts | Text reflows when the font swaps | Minimal shift | Metric-matched fallback (`size-adjust`, `ascent-override`, or framework font tools); preload critical fonts | Medium |
| Animations | Look for animated `top`, `left`, `width`, `height`, `margin` | Only `transform` and `opacity` animated | Switch to transforms | Medium |
| Shifts after interaction | Shifts within 500 ms of a user input do not count; later async inserts do ([source](https://web.dev/articles/cls)) | No late inserts | Skeletons with the final size | Medium |

#### How to fix, step by step: images and banners pushing content (High)

1. Find images without size: `curl -s URL | grep -io '<img[^>]*>' | grep -viE 'width=|height='` (PowerShell: `(curl.exe -s $URL | Select-String '<img[^>]*>' -AllMatches).Matches.Value | Where-Object { $_ -notmatch 'width=' }`).
2. Add the real pixel size as attributes; CSS keeps it responsive:

   ```html
   <img src="/img/shop.webp" width="800" height="533" alt="Our shop front on High Street">
   ```

   ```css
   img { max-width: 100%; height: auto; }
   .video-embed { aspect-ratio: 16 / 9; width: 100%; }
   .ad-slot-top { min-height: 250px; } /* reserve the ad's usual height */
   ```

3. Cookie banners and promo bars: show them as overlays (fixed position at the bottom) instead of pushing the page down.
4. Verify: DevTools > Performance > record a reload; the "Layout shifts" track should be empty or tiny, and Lighthouse CLS should be under 0.1.

### 5. Images

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Modern formats | Network panel content types; `<picture>` sources | AVIF or WebP for photos (with fallback when needed); SVG for icons and logos | Convert at build or via image CDN; serve by `Accept` header or `<picture>` | Medium |
| Responsive sizes | Compare intrinsic vs rendered size | `srcset` + accurate `sizes`; no 2,000 px image in a 400 px slot | Generate width variants | Medium |
| Lazy loading below the fold | `loading="lazy"` on non-hero images | Below-fold images lazy, hero eager | Add native lazy loading; `decoding="async"` for non-critical images | Medium |
| Compression | Bytes per image | Most content images under ~100-200 KB (rule of thumb) | Re-encode; strip unneeded metadata (keep copyright/IPTC if wanted) | Medium |
| Alt text | See accessibility section | Meaningful `alt` on content images; `alt=""` on decorative | Write alt text | High (accessibility), Low-Medium (image SEO) |
| Image SEO | File names, surrounding text, image sitemap where images matter | Descriptive file names; images crawlable (`<img>`, not CSS backgrounds) when they should rank ([source](https://developers.google.com/search/docs/appearance/google-images)) | Rename on new uploads; do not mass-rename without redirects | Low |

Browser support for JPEG XL is still limited; check current support on MDN or caniuse before serving it, and keep AVIF/WebP with fallback as the default.

### 6. Fonts

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Format and count | Network panel | WOFF2 only; 2-4 font files on the critical path (rule of thumb) | Drop unused weights; use variable fonts | Medium |
| Display strategy | `@font-face` rules | `font-display: swap` or `optional` | Add | Medium |
| Self-hosting / preconnect | Fonts loaded from a third-party CSS chain | Self-hosted, or preconnect to the font origin | Self-host (also avoids privacy issues with third-party font CDNs) | Low |
| Subsetting | File sizes | Subset to the scripts used (e.g. `unicode-range` for Latin) | Subset at build | Low |

Copy-paste pattern for a self-hosted font:

```html
<link rel="preload" href="/fonts/inter-var-latin.woff2" as="font" type="font/woff2" crossorigin>
<style>
  @font-face {
    font-family: 'Inter';
    src: url('/fonts/inter-var-latin.woff2') format('woff2');
    font-weight: 100 900;
    font-display: swap;
  }
</style>
```

The `crossorigin` attribute is required on font preloads, even for same-origin files, or the browser downloads the font twice ([source](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/rel/preload)).

### 7. JavaScript and CSS budgets

Starting guardrails for a typical content or commerce page on mobile (all rules of thumb). Calibrate to the product; keep an existing project budget if one exists.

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
| Budget adherence | Lighthouse network payload / transfer sizes; bundle analyzer (`@next/bundle-analyzer`, `vite-bundle-visualizer`, `source-map-explorer`) | Within budget | Code-split by route, dynamic `import()` for heavy components, remove large dependencies (moment, full lodash, icon packs), tree-shake | Medium (High if 2x over) |
| Unused JS / CSS | DevTools Coverage tab | Under ~50% unused on first load (rule of thumb) | Split, purge CSS (Tailwind content config), drop polyfills for modern targets | Medium |
| Legacy JS | Lighthouse "Legacy JavaScript" insight | Modern targets only | Update browserslist; ship modern syntax | Low |
| Budgets enforced in CI | Look for `lighthouserc`, `size-limit`, `bundlesize` | Present for key routes | Add Lighthouse CI assertions or size-limit | Low |

Lighthouse CI quick start (runs Lighthouse 3 times and keeps the results):

```bash
npx @lhci/cli autorun --collect.url=https://www.example.com/ --collect.numberOfRuns=3 --upload.target=temporary-public-storage
```

`temporary-public-storage` uploads the report to a public link; use `--upload.target=filesystem --upload.outputDir=./lhci-reports` for private sites ([source](https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/configuration.md)).

### 8. Caching, compression and delivery

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Text compression | `curl -sI -H 'Accept-Encoding: br,gzip' URL` | Brotli (preferred) or gzip on HTML, CSS, JS, JSON, SVG | Enable at CDN/server | High |
| Static asset caching | `cache-control` on hashed assets | `public, max-age=31536000, immutable` on fingerprinted files (file names that change when content changes) ([source](https://web.dev/articles/http-cache)) | Configure at host or `headers()` | Medium |
| HTML caching | `cache-control`, CDN hit headers (`age`, `x-cache`, `cf-cache-status`) | HTML served from edge where possible (`s-maxage` + `stale-while-revalidate`), or fast origin | ISR/SSG, edge caching, or full-page cache | Medium |
| Protocol | DevTools Network "Protocol" column | HTTP/2 or HTTP/3 | Enable at CDN | Low |
| CDN | Response headers, latency from several regions | Global audience served from edge | Use a CDN | Medium |
| Early Hints | Optional, when the trace shows slow HTML generation | Only proven critical preloads/preconnects hinted | `103 Early Hints` via CDN; measure the effect, gains are not guaranteed | Low |

#### How to fix, step by step: no text compression (High)

1. Check HTML, CSS and JS separately (the asset URLs come from DevTools Network):

   ```bash
   for u in https://www.example.com/ https://www.example.com/css/site.css https://www.example.com/js/app.js; do
     printf '%s ' "$u"; curl -sI -H 'Accept-Encoding: br,gzip' "$u" | grep -i '^content-encoding' || echo '(none)'
   done
   ```

   ```powershell
   foreach ($u in 'https://www.example.com/','https://www.example.com/css/site.css','https://www.example.com/js/app.js') {
     $enc = curl.exe -sI -H 'Accept-Encoding: br,gzip' $u | Select-String -Pattern '^content-encoding'
     "$u $(if ($enc) { $enc } else { '(none)' })"
   }
   ```

2. nginx (gzip is built in; Brotli needs the separate `ngx_brotli` module):

   ```nginx
   gzip on;
   gzip_comp_level 5;
   gzip_min_length 1024;
   gzip_types text/css application/javascript application/json image/svg+xml text/plain application/xml;
   # text/html is always compressed once gzip is on

   location ~* \.(?:js|css|woff2|avif|webp|png|jpg|svg)$ {
     # only for fingerprinted file names such as app.3f9c1a.js
     add_header Cache-Control "public, max-age=31536000, immutable";
   }
   ```

3. Apache: enable `mod_deflate` (`AddOutputFilterByType DEFLATE text/html text/css application/javascript application/json image/svg+xml`) or `mod_brotli`.
4. Managed hosts (Vercel, Netlify, Cloudflare) compress text by default; if the check still shows `(none)`, look for an origin sending `Cache-Control: no-transform` or an already-compressed response the CDN passes through.
5. Verify: re-run step 1; every line should show `content-encoding: br` or `gzip`.

### 9. Lighthouse categories

Lighthouse reports **Performance, Accessibility, Best Practices and SEO**. The PWA category was removed in Lighthouse 12 ([source](https://github.com/GoogleChrome/lighthouse/releases/tag/v12.0.0)). Lighthouse 13 presents Performance diagnostics as "insights" shared with the DevTools Performance panel, and several older audits were merged or renamed (for example DOM size became the "Optimize DOM size" insight ([source](https://developer.chrome.com/docs/lighthouse/performance/dom-size))), so do not require specific legacy audit IDs. Chrome has also published an experimental **Agentic Browsing** category that checks how well AI agents can operate a page (a subset of accessibility audits plus WebMCP checks); it has no weighted 0-100 score, needs a recent Chrome, and is informational ([source](https://developer.chrome.com/docs/lighthouse/agentic-browsing)). Treat its result as a technical signal about agent usability, not as evidence of ranking or AI visibility.

- The Performance score is a weighted blend of lab metrics: TBT 30%, LCP 25%, CLS 25%, FCP 10%, Speed Index 10% ([source](https://developer.chrome.com/docs/lighthouse/performance/performance-scoring)). It is not a Core Web Vitals assessment.
- The Lighthouse SEO category covers basics only (title, meta description, crawlable links, status, `robots`, `hreflang`, canonical, image alt, valid `lang`). A score of 100 does not mean a page is well optimized.
- Automated accessibility tools find only part of WCAG issues (roughly a third to a half is a common estimate, rule of thumb); the manual checks below are required.
- The old "known vulnerable JavaScript libraries" audit was removed in Lighthouse 10 ([source](https://developer.chrome.com/docs/lighthouse/best-practices/no-vulnerable-libraries)); use `npm audit` or a dependency scanner instead.

### 10. Accessibility (WCAG 2.2 AA)

WCAG (Web Content Accessibility Guidelines) is the W3C standard; "AA" is the level most laws point to ([source](https://www.w3.org/TR/WCAG22/)). Accessibility overlaps SEO where machines read the same signals: semantic headings, link text, alt text, page language and accessible names are how crawlers and AI agents understand a page too. Accessibility is not a confirmed direct ranking factor; it is a legal and user requirement in many markets (for example the European Accessibility Act, whose requirements apply from 28 June 2025 ([source](https://commission.europa.eu/strategy-and-policy/policies/justice-and-fundamental-rights/disability/union-equality-strategy-rights-persons-disabilities-2021-2030/european-accessibility-act_en)), and ADA case law in the US).

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Automated scan | axe-core / pa11y / Lighthouse on key templates | Zero serious or critical axe violations | Fix per rule | High |
| Text alternatives (1.1.1) | Images without `alt`; icon buttons without names | Informative images described; decorative `alt=""`; icon buttons have `aria-label` or visible text | Add alt / accessible names | High |
| Color contrast (1.4.3, 1.4.11) | axe; DevTools contrast picker | Text 4.5:1; large text 3:1 (large = 18 pt / 24 CSS px, or 14 pt / about 18.66 CSS px bold); UI component and graphic boundaries 3:1 ([source](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum)) | Adjust design tokens | High |
| Page language (3.1.1) | `<html lang>` | Present and correct | Set per locale | Medium |
| Page title (2.4.2) | `<title>` | Unique and descriptive | Generate per page | Medium |
| Headings and landmarks (1.3.1) | Heading outline (DevTools Accessibility pane, HeadingsMap) | One `<h1>` describing the page (a convention, not a WCAG rule), no skipped levels used for styling, `<header>`, `<nav>`, `<main>`, `<footer>` present | Fix markup | Medium |
| Link purpose (2.4.4) | Crawl anchor texts | No ambiguous "click here" / "read more" without context | Descriptive link text, or an `aria-label` that contains the visible text (2.5.3) | Medium |
| Keyboard access (2.1.1, 2.1.2) | Tab through the page with no mouse | Every control reachable and operable; no keyboard traps; logical order | Native `<button>`, `<a href>`, form controls; no `tabindex` > 0 | Critical on key flows |
| Visible focus (2.4.7) and focus not obscured (2.4.11, new in 2.2) | Tab and watch | Focus indicator always visible and not fully hidden behind sticky headers or cookie banners ([source](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum)) | Restore `:focus-visible` styles; `scroll-padding-top` for sticky headers | High |
| Skip link (2.4.1) | First Tab press | "Skip to main content" or equivalent landmarks | Add skip link | Low |
| Forms (1.3.1, 3.3.1, 3.3.2) | Inspect inputs | Every input has a `<label>` (placeholder is not a label); errors identified in text and associated with the field (`aria-describedby`); `autocomplete` on personal data fields (1.3.5) | Fix markup | High |
| Target size (2.5.8, new in 2.2) | Measure controls | At least 24x24 CSS px or enough spacing ([source](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum)) | Increase hit areas | Medium |
| Dragging movements (2.5.7, new in 2.2) | Sliders, sortable lists, maps | Single-pointer alternative exists | Add buttons | Medium |
| Consistent help (3.2.6, new in 2.2) | Compare pages | Help/contact links in the same relative place | Move to a shared layout | Low |
| Redundant entry (3.3.7, new in 2.2) | Multi-step forms | Previously entered data is not requested again | Prefill or offer selection | Low |
| Accessible authentication (3.3.8, new in 2.2) | Login flows | No cognitive test (remembering, transcribing, puzzles) without an alternative; paste and password managers allowed ([source](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum)) | Allow paste, support passkeys/magic links | High |
| Zoom and reflow (1.4.4, 1.4.10) | 200% zoom; 320 px width | No loss of content, no 2D scrolling; zoom not disabled | Remove `maximum-scale=1` / `user-scalable=no`; responsive layout | High |
| Motion (2.3.3 is AAA, but respect it) | OS reduced-motion setting | Animations reduced under `prefers-reduced-motion` | Add media query | Low |
| Media (1.2.x) | Video and audio | Captions for prerecorded video; transcripts for audio | Add captions (also indexable text) | Medium |
| ARIA used correctly (4.1.2) | axe; inspect custom widgets | Native elements preferred; custom widgets have correct role, name, state; no `aria-hidden` on focusable elements | Replace `div` buttons with `<button>`; follow the ARIA Authoring Practices patterns | High |
| Dynamic updates (4.1.3) | Toasts, cart counts, form results | Announced via `role="status"` / `aria-live` | Add live regions | Medium |

Note: WCAG 2.2 marks 4.1.1 Parsing as obsolete and removed ([source](https://www.w3.org/TR/WCAG22/#parsing)). Manual screen-reader passes (NVDA or JAWS on Windows, VoiceOver on macOS/iOS, TalkBack on Android) on the main user journey are needed for a confident verdict.

#### How to fix, step by step: automated scan failures, alt text and labels (High)

1. Scan the key templates and save the output:

   ```bash
   npx @axe-core/cli https://www.example.com/ https://www.example.com/contact --save axe.json
   npx pa11y https://www.example.com/contact --standard WCAG2AA --reporter cli
   ```

   (The same commands work in PowerShell.)
2. Fix images: describe informative images, empty `alt` for decorative ones:

   ```html
   <img src="/img/team.webp" width="800" height="500" alt="Our three plumbers standing beside the service van">
   <img src="/img/divider.svg" alt="">
   <button aria-label="Open menu"><svg aria-hidden="true" focusable="false">...</svg></button>
   ```

3. Fix forms: a real label, linked errors and autocomplete:

   ```html
   <label for="email">Email address</label>
   <input id="email" name="email" type="email" autocomplete="email"
          aria-describedby="email-error" aria-invalid="true" required>
   <p id="email-error">Enter an email address like name@example.com</p>
   ```

4. Re-run step 1 until there are no serious or critical violations, then do the manual keyboard check below.

#### How to fix, step by step: contrast, focus and keyboard (High / Critical)

1. Contrast: in DevTools, inspect the text, click the colour swatch and read the contrast ratio; raise it to 4.5:1 (3:1 for large text) by darkening the text or lightening the background in your design tokens.
2. Focus: never remove outlines without a replacement:

   ```css
   :focus-visible { outline: 3px solid #1a56db; outline-offset: 2px; }
   html { scroll-padding-top: 80px; } /* height of the sticky header, so focused items are not hidden */
   ```

3. Keyboard: unplug the mouse (or do not touch it) and press Tab through the page. Every link, button, menu and form field must be reachable, show focus, and work with Enter/Space; Esc should close dialogs. Replace clickable `<div>`s with `<button type="button">` and links with `<a href>`.
4. Skip link:

   ```html
   <a class="skip-link" href="#main">Skip to main content</a>
   <main id="main">...</main>
   <style>.skip-link{position:absolute;left:-9999px}.skip-link:focus{left:1rem;top:1rem}</style>
   ```

5. Zoom: make sure the viewport tag is `<meta name="viewport" content="width=device-width, initial-scale=1">` (no `maximum-scale=1`, no `user-scalable=no`), then test at 200% browser zoom and at 320 px width.
6. Verify: axe shows no contrast violations, the Tab walk-through reaches every control with a visible focus ring, and a quick screen-reader pass (VoiceOver: Cmd+F5 on macOS; NVDA is free on Windows) reads the main journey correctly.

### 11. Best practices and security

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Console errors | DevTools console or Lighthouse "errors logged to console" on load and key interactions | Zero errors on key templates | Fix failing requests, hydration mismatches, missing assets | Medium |
| HTTPS and mixed content | See technical-seo.md section 9 | All HTTPS, no mixed content | Fix URLs | Critical / Medium |
| Security headers | `curl -sI` | CSP (at least `frame-ancestors` and a reasonable `script-src`), HSTS, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy` | Add at host/CDN | Medium |
| Vulnerable libraries | `npm audit --omit=dev`, a dependency scanner (Dependabot, Snyk, OSV-Scanner), server version headers. Lighthouse no longer has this audit | No known high/critical vulnerabilities in shipped code | Upgrade; remove `X-Powered-By` and version banners | High |
| Deprecated APIs | Lighthouse "deprecations"; console "Deprecation" warnings | None | Replace `unload` handlers (use `pagehide`), synchronous XHR, `document.write`, third-party cookie reliance | Low |
| Image aspect ratio and resolution | Lighthouse image audits | Displayed with correct aspect ratio and adequate resolution for device pixel ratio | Fix sizes | Low |
| Doctype and charset | First bytes of HTML | `<!DOCTYPE html>` and `<meta charset="utf-8">` within the first 1,024 bytes ([source](https://html.spec.whatwg.org/multipage/semantics.html#charset)) | Fix template | Low |
| No intrusive permission requests | Load page | No geolocation or notification prompt on load | Ask after user action | Medium |
| Paste allowed in inputs | Try paste in password and code fields | Allowed | Remove paste blockers | Medium |
| Source maps | Check whether production `.map` files are public | Intentional decision either way | Upload privately to error tracking if needed | Low |
| Back-button behavior | Navigate in and press Back | No history manipulation that traps users (Google's spam policies name "back button hijacking" ([source](https://developers.google.com/search/docs/essentials/spam-policies))) | Remove `pushState` hijacks, including from ad scripts | High |

#### How to fix, step by step: vulnerable libraries (High)

1. List known issues in production dependencies:

   ```bash
   npm audit --omit=dev
   npm outdated
   ```

   (Same commands in PowerShell.) WordPress: Dashboard > Updates, plus Site Health.
2. Apply safe updates with `npm audit fix` (no `--force` without testing), and upgrade major versions one at a time with tests.
3. Remove version banners: Next.js `poweredByHeader: false`; nginx `server_tokens off;`; PHP `expose_php = Off`.
4. Turn on automatic alerts (GitHub Dependabot or equivalent).
5. Verify: `npm audit --omit=dev` reports no high or critical items, and `curl -sI URL | grep -iE 'x-powered-by|^server'` shows no version numbers.

#### How to fix, step by step: back-button hijacking (High)

1. Reproduce: arrive from a Google result or another site, click once, then press Back twice. If you stay on the site or see an unexpected page, history is being manipulated.
2. Search the code and tag manager for `history.pushState` / `replaceState` called on load or on `popstate`, and for ad or "exit-intent" scripts that do this.
3. Remove those calls; normal routers only add history entries when the user navigates.
4. Verify: repeat step 1; Back should return to the previous site.

---

## Worked example (report format)

**Finding: the homepage hero photo is lazy-loaded, so the main image appears late on phones (High)**

- **Evidence**: PageSpeed Insights (mobile, 2026-12-10) field data: LCP p75 = 4.6 s (poor), INP 140 ms, CLS 0.03. Lighthouse median of 5 lab runs: LCP 5.1 s; "LCP breakdown" shows resource load delay 2.9 s (57% of LCP). The LCP element is `<img src="/uploads/hero-bakery.jpg" loading="lazy" ...>` in `themes/bakery/header.php` line 42; the file is 1.4 MB, 3,000 px wide, displayed at 390 px on a phone.
- **Why it matters**: visitors on phones stare at an empty space for over four seconds before seeing what the business sells, and Google rates this page's loading as "poor".
- **Fix**: in `header.php`, remove `loading="lazy"` from the hero, add `fetchpriority="high"`, `width="1200" height="600"`, a `srcset` with 600/1200/1800 px WebP versions and `sizes="100vw"`, and re-export the image as WebP at quality 75 (about 120 KB for the 1200 px version).
- **How to verify the fix**: run Lighthouse 5 times and compare the median LCP (target under 2.5 s; resource load delay should drop below 10% of LCP); confirm with `curl -s https://www.example-bakery.com/ | grep -io '<img[^>]*hero[^>]*>'` that the tag no longer has `loading="lazy"`. Re-check PSI field LCP after 28 days, since CrUX is a rolling 28-day window.

---

## Common fixes by framework

### Next.js

- Images: `next/image` with `loading="eager"` plus `fetchPriority="high"` on the LCP image only (use `preload` if the image is discovered late; `priority` on Next.js 15 and earlier, deprecated from 16), `sizes` matched to the layout, and `placeholder` for perceived speed. It sets dimensions and lazy-loads others by default; configure `images.formats: ['image/avif', 'image/webp']` ([source](https://nextjs.org/docs/app/api-reference/components/image)).
- Fonts: `next/font` self-hosts, subsets and generates metric-matched fallbacks, removing most font CLS ([source](https://nextjs.org/docs/app/api-reference/components/font)). Load one family with the needed weights.
- Scripts: `next/script` with `strategy="afterInteractive"` or `"lazyOnload"` for analytics and widgets; `"worker"` (Partytown) is experimental and not supported in the App Router.
- Keep pages as server components; mark only interactive leaves with `"use client"` to cut hydration cost (INP). Use `dynamic()` imports for heavy client widgets below the fold.
- Static generation or ISR (`revalidate`) for cacheable pages to cut TTFB; avoid `force-dynamic` on content pages.
- Analyze bundles with `@next/bundle-analyzer`; check `optimizePackageImports` for large icon/UI libraries.
- Add security headers in `next.config` `headers()`; turn off `poweredByHeader`.
- Watch for hydration mismatch errors in the console; they cost INP and show up in Best Practices.

### React SPA (Vite, CRA)

- LCP and SEO both suffer from client rendering. Prerender public routes or move them to an SSR framework.
- Route-level code splitting with `React.lazy` + `Suspense`; manual vendor chunking (Vite `build.rollupOptions.output.manualChunks`) only when it helps caching.
- Put the hero `<img>` and critical CSS in `index.html` or the prerendered HTML so they are discoverable before JS.
- INP: `startTransition` for filtering/search updates, virtualization (`react-window`, TanStack Virtual) for long lists, avoid global state updates on each keystroke.
- Accessibility: manage focus on route changes (move focus to the new `<h1>` or main region and update `document.title`), since SPAs do not reset focus like full page loads.

### WordPress

- Use a full-page cache (host-level, or a caching plugin) and a CDN; this addresses most TTFB problems.
- Since WordPress 6.3, core adds `fetchpriority="high"` to the likely LCP image and skips lazy loading on it ([source](https://make.wordpress.org/core/2023/07/13/image-performance-enhancements-in-wordpress-6-3/)); check that themes or plugins do not override this with lazy-load-everything settings.
- Audit plugins: each can add CSS/JS on every page. Use asset-unloading per page or remove unused plugins; heavy page builders and slider plugins are common LCP/INP culprits.
- Serve WebP/AVIF via core support (WordPress 6.5+ accepts AVIF uploads where the server's image library supports it ([source](https://make.wordpress.org/core/2024/02/23/wordpress-6-5-adds-avif-support/))) or an image optimization plugin/CDN. A `.jpg` URL may in fact serve WebP based on the `Accept` header; check the `content-type` response header before flagging the format.
- Defer non-critical JavaScript (theme or optimization plugin setting), but test: deferring jQuery-dependent scripts can break pages.
- Choose an accessibility-ready theme; plugins that inject overlay "accessibility widgets" do not make a site conformant.

### Static sites (Hugo, Jekyll, Eleventy, Astro)

- Usually fast by default; issues come from oversized images, third-party embeds and web fonts. Use the framework's image pipeline (Hugo image processing, `@11ty/eleventy-img`, `astro:assets`) to emit AVIF/WebP with dimensions.
- Astro: keep components static by default and hydrate only interactive islands (`client:visible` / `client:idle` rather than `client:load`).
- Set long-lived immutable caching for fingerprinted assets at the host (`_headers`, `netlify.toml`, `vercel.json`).
- Replace heavy embeds (YouTube, maps, chat) with click-to-load facades.

---

## Notes on contested or unverified claims

- **Ranking weight of Core Web Vitals**: Google says Core Web Vitals, with other page experience aspects, align with what its core ranking systems reward and recommends good scores, but presents them as one part of page experience rather than a standalone lever; relevance and content quality still come first ([source](https://developers.google.com/search/docs/appearance/core-web-vitals)). Present fixes as user-experience and conversion wins first.
- **Lighthouse score vs field data**: sources sometimes treat a Lighthouse score of 90+ as a pass. It is not; field p75 decides. A page can score 95 in the lab and fail INP in the field.
- **Budgets and size targets** in this file are starting heuristics (rules of thumb), not standards.
- **Share of WCAG issues found automatically** varies by tool and site; any percentage is an estimate.
- **Agentic-browsing audits and llms.txt checks** in newer tooling measure readiness for AI agents; there is no evidence they influence search rankings or AI citations.

## Sources (checked 2026-12-12)

- web.dev, Web Vitals overview: https://web.dev/articles/vitals
- web.dev, LCP: https://web.dev/articles/lcp
- web.dev, Optimize LCP (breakdown targets): https://web.dev/articles/optimize-lcp
- web.dev, lazy-loading and LCP: https://web.dev/articles/lcp-lazy-loading
- web.dev, Fetch Priority: https://web.dev/articles/fetch-priority
- web.dev, INP: https://web.dev/articles/inp
- web.dev, INP becomes a Core Web Vital: https://web.dev/blog/inp-cwv-march-12
- web.dev, CLS: https://web.dev/articles/cls
- web.dev, TTFB: https://web.dev/articles/ttfb
- web.dev, FCP: https://web.dev/articles/fcp
- web.dev, optimize long tasks: https://web.dev/articles/optimize-long-tasks
- web.dev, back/forward cache: https://web.dev/articles/bfcache
- web.dev, HTTP cache: https://web.dev/articles/http-cache
- Chrome, CrUX methodology: https://developer.chrome.com/docs/crux/methodology
- Chrome, CrUX API: https://developer.chrome.com/docs/crux/api
- Chrome, Lighthouse performance scoring: https://developer.chrome.com/docs/lighthouse/performance/performance-scoring
- Chrome, Lighthouse DOM size: https://developer.chrome.com/docs/lighthouse/performance/dom-size
- Lighthouse v12.0.0 release notes (PWA removal): https://github.com/GoogleChrome/lighthouse/releases/tag/v12.0.0
- Chrome, Lighthouse agentic browsing: https://developer.chrome.com/docs/lighthouse/agentic-browsing
- Chrome, removed vulnerable-libraries audit: https://developer.chrome.com/docs/lighthouse/best-practices/no-vulnerable-libraries
- Google, PageSpeed Insights API: https://developers.google.com/speed/docs/insights/rest/v5/pagespeedapi/runpagespeed
- Google Search, Core Web Vitals and Search: https://developers.google.com/search/docs/appearance/core-web-vitals
- Google Search, image SEO: https://developers.google.com/search/docs/appearance/google-images
- Google Search, spam policies: https://developers.google.com/search/docs/essentials/spam-policies
- web-vitals library: https://github.com/GoogleChrome/web-vitals
- Lighthouse CI configuration: https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/configuration.md
- W3C, WCAG 2.2: https://www.w3.org/TR/WCAG22/
- W3C, Understanding 1.4.3 Contrast: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum
- W3C, Understanding 2.4.11 Focus Not Obscured: https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum
- W3C, Understanding 2.5.8 Target Size: https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum
- W3C, Understanding 3.3.8 Accessible Authentication: https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum
- European Commission, European Accessibility Act: https://commission.europa.eu/strategy-and-policy/policies/justice-and-fundamental-rights/disability/union-equality-strategy-rights-persons-disabilities-2021-2030/european-accessibility-act_en
- MDN, Scheduler.yield(): https://developer.mozilla.org/en-US/docs/Web/API/Scheduler/yield
- MDN, rel=preload: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/rel/preload
- WHATWG HTML, meta charset: https://html.spec.whatwg.org/multipage/semantics.html#charset
- Next.js, Image component: https://nextjs.org/docs/app/api-reference/components/image
- Next.js, Font: https://nextjs.org/docs/app/api-reference/components/font
- WordPress, 6.3 image performance: https://make.wordpress.org/core/2023/07/13/image-performance-enhancements-in-wordpress-6-3/
- WordPress, 6.5 AVIF support: https://make.wordpress.org/core/2024/02/23/wordpress-6-5-adds-avif-support/
