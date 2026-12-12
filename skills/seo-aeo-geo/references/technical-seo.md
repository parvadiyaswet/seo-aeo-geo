# Technical SEO

Purpose: verify that search engines and AI crawlers can fetch, render, understand and index the pages that matter, and only those pages, from either a live URL or a codebase.

Plain-English summary: before any page can rank or be quoted by an AI assistant, a robot (a "crawler") has to be allowed in, has to receive a working page, has to be able to read the text, and has to be told which version of the page is the "real" one. This file checks each of those steps and shows how to fix what breaks.

## How to use this file

- **Live mode** (you have a URL): run the curl/fetch checks below. Record raw evidence (status lines, headers, snippets) for every finding.
- **Code mode** (you have a repository): inspect the files listed under "Where to look in a codebase", then confirm in a local build (`npm run build && npm start`, then curl `localhost`) when possible.
- **Both**: prefer live evidence for status codes and headers (CDN and hosting can override code); prefer code evidence for root causes and fixes.
- Severity scale: **Critical** = blocks indexing of important pages or deindexes the site; **High** = large share of pages affected or ranking signals split; **Medium** = efficiency or clarity losses; **Low** = hygiene.
- Report only what was measured. A check you could not run is "not measured", never a pass.
- Figures marked "(rule of thumb)" are community heuristics, not published Google rules. Say so in the report.

### Jargon in one line each

- **Status code**: the three-digit number a server sends back (200 = OK, 301/308 = moved for good, 302/307 = moved for now, 404/410 = gone, 5xx = server broke). **Crawling** = a robot fetching a page; **indexing** = Google storing it so it can appear in results.
- **Canonical**: the one URL you name as the master copy when several URLs show the same content. **noindex**: an instruction that says "do not show this page in search results".
- **Rendering**: running the page's JavaScript to build what a person sees. **Raw HTML**: what the server sends before any JavaScript runs; many AI crawlers likely read only this.

### Live-mode toolkit

macOS / Linux (bash or zsh):

```bash
URL=https://www.example.com/page
UA_G='Mozilla/5.0 (Linux; Android 6.0.1; Nexus 5X Build/MMB29P) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0 Mobile Safari/537.36 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)'
curl -sI "$URL"                                          # status + headers
curl -sIL "$URL" | grep -iE '^(HTTP|location)'           # full redirect chain
curl -s -A "$UA_G" "$URL" -o raw.html                    # raw HTML as the Googlebot smartphone string receives it (before JS)
curl -s https://www.example.com/robots.txt
curl -s https://www.example.com/sitemap.xml | head -50
curl -s -o /dev/null -w '%{http_code} %{time_starttransfer}\n' https://www.example.com/does-not-exist-xyz
```

Windows PowerShell (Windows 10 and 11 ship `curl.exe`; type `curl.exe`, because plain `curl` in Windows PowerShell 5.1 is an alias for `Invoke-WebRequest`):

```powershell
$URL = 'https://www.example.com/page'
$UA_G = 'Mozilla/5.0 (Linux; Android 6.0.1; Nexus 5X Build/MMB29P) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0 Mobile Safari/537.36 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)'
curl.exe -sI $URL
curl.exe -sIL $URL | Select-String -Pattern '^(HTTP|location)'
curl.exe -s -A $UA_G $URL -o raw.html
curl.exe -s https://www.example.com/robots.txt
curl.exe -s https://www.example.com/sitemap.xml | Select-Object -First 50
curl.exe -s -o NUL -w '%{http_code} %{time_starttransfer}\n' https://www.example.com/does-not-exist-xyz
```

To get the rendered page (after JavaScript), use headless Chrome: on macOS `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --dump-dom "$URL" > rendered.html`; on Linux the same with `google-chrome`; in PowerShell `& "C:\Program Files\Google\Chrome\Application\chrome.exe" --headless=new --dump-dom $URL | Out-File -Encoding utf8 rendered.html`.

Compare `raw.html` with `rendered.html` (or DevTools "Elements" after load) to find JavaScript-dependent content. Spoofing the Googlebot user agent only shows what the server returns to that string; real Googlebot is verified by reverse DNS ([source](https://developers.google.com/search/docs/crawling-indexing/verifying-googlebot)), and Search Console's URL Inspection tool is the authoritative view of what Google saw.

### Where to look in a codebase

| Concern | Next.js (App Router) | Next.js (Pages Router) | Other |
|---|---|---|---|
| robots.txt | `app/robots.ts` or `public/robots.txt` | `public/robots.txt`, `next-sitemap.config.js` | `static/`, `public/`, server config, WordPress virtual robots (SEO plugin settings) |
| Sitemap | `app/sitemap.ts`, `app/**/sitemap.ts`, `generateSitemaps` | `next-sitemap`, `pages/sitemap.xml.ts` | `gatsby-plugin-sitemap`, `@astrojs/sitemap`, Yoast/Rank Math, Hugo/Jekyll templates |
| Title, meta, canonical, robots meta | `metadata` / `generateMetadata` in `layout.tsx` / `page.tsx`, `metadataBase` | `next/head`, `next-seo` (`DefaultSeo`, `NextSeo`) | `react-helmet(-async)`, Vue `useHead`, theme `header.php`, SEO plugin |
| Redirects, rewrites, headers | `next.config.(js|mjs|ts)` `redirects()`, `rewrites()`, `headers()`, `trailingSlash`; `proxy.ts` (Next.js 16+; called `middleware.ts` in 15 and earlier) | same | `vercel.json`, `netlify.toml` / `_redirects`, `.htaccess`, nginx `server {}`, Cloudflare rules |
| Status codes | `notFound()`, `redirect()`, `permanentRedirect()`, `not-found.tsx` | `getServerSideProps` returning `notFound` / `redirect` | framework 404 route, catch-all routes |
| Rendering mode | `"use client"`, `dynamic = 'force-dynamic'`, `generateStaticParams`, `next/dynamic` with `ssr:false` | `getStaticProps` / `getServerSideProps` vs client fetch in `useEffect` | Vite/CRA SPA = CSR by default |
| hreflang / i18n | `metadata.alternates.languages`, `[locale]` segments, i18n in `proxy.ts` | `i18n` in `next.config` | sitemap generator, WPML/Polylang |
| Structured data | JSON-LD `<script type="application/ld+json">` in server components | `next/head` | theme templates, plugins |

Next.js 16 renamed the `middleware` file convention to `proxy`; a codemod (`npx @next/codemod@canary middleware-to-proxy .`) renames it ([source](https://nextjs.org/docs/app/api-reference/file-conventions/proxy)). Search for both file names in mixed-version codebases.

Grep starting points: `noindex`, `nofollow`, `canonical`, `robots`, `Disallow`, `hreflang`, `alternates`, `redirect(`, `301`, `302`, `308`, `useEffect(` (data fetched client-side), `ssr: false`, `window.location` (JS redirects), `X-Robots-Tag`.

```bash
grep -rnE "noindex|X-Robots-Tag|Disallow: /$|canonical|ssr: ?false" \
  --include='*.ts' --include='*.tsx' --include='*.js' --include='*.jsx' --include='*.mjs' \
  --include='*.php' --include='*.txt' --include='*.json' --include='*.toml' \
  --exclude-dir=node_modules --exclude-dir=.next --exclude-dir=dist .
```

```powershell
Get-ChildItem -Recurse -File -Include *.ts,*.tsx,*.js,*.jsx,*.mjs,*.php,*.txt,*.json,*.toml | Where-Object { $_.FullName -notmatch '\\(node_modules|\.next|dist)\\' } | Select-String -Pattern 'noindex|X-Robots-Tag|Disallow: /$|canonical|ssr: ?false'
```

---

## Checklist

### 1. robots.txt

robots.txt is a plain text file at the root of the site that tells crawlers which paths they may fetch. It controls crawling, not indexing.

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| File exists at domain root and returns 200 | `curl -sI https://host/robots.txt` | 200 with `text/plain`. Any 4xx except 429 = Google treats it as "no robots.txt, crawl everything" (acceptable, but add one). **5xx or 429 = Google stops crawling the whole site for the first 12 hours**, then uses the last good copy for up to 30 days ([source](https://developers.google.com/search/docs/crawling-indexing/robots/robots_txt)) | Serve a static file; make sure the route is not behind auth or a WAF/bot challenge | 5xx/429: Critical; 404: Low |
| File under the size limit | `curl -s https://host/robots.txt | wc -c` | Under 500 KiB; Google ignores anything after that ([source](https://developers.google.com/search/docs/crawling-indexing/robots/robots_txt)) | Collapse rules with wildcards | Low |
| No accidental site-wide block | Read file for `Disallow: /` under `User-agent: *` or `Googlebot` | No blanket disallow on production | Remove; keep staging blocks out of production builds (env-conditional `robots.ts`) | Critical |
| CSS, JS, images, API endpoints used for rendering are not blocked | Look for `Disallow: /_next/`, `/static/`, `/wp-includes/`, `/assets/`, `/api/` | Rendering resources crawlable | Remove those disallows | High |
| Sitemap declared | `Sitemap:` line with absolute URL that returns 200 | Present and valid | Add `Sitemap: https://host/sitemap.xml` | Low |
| Not used to deindex | Pages that should drop out are not merely disallowed | Disallowed URLs can still be indexed (URL only) from links, and a disallowed page's `noindex` is never seen ([source](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag)) | To deindex: allow crawling and use `noindex`, or remove (404/410) | High |
| No reliance on unsupported directives | `Crawl-delay`, `Noindex:` in robots.txt | Google supports only `user-agent`, `allow`, `disallow` and `sitemap` and ignores the rest ([source](https://developers.google.com/search/docs/crawling-indexing/robots/robots_txt)). Bing and some AI crawlers (for example Anthropic's) honour `Crawl-delay` | Use server capacity and `noindex` meta/header instead | Low |
| AI crawler policy is deliberate | Look for `GPTBot`, `OAI-SearchBot`, `ChatGPT-User`, `ClaudeBot`, `Claude-SearchBot`, `Claude-User`, `PerplexityBot`, `Google-Extended`, `Applebot-Extended`, `CCBot` groups, and CDN-level bot blocking (e.g. Cloudflare AI bot blocking) | Policy matches the owner's intent. Training bots and AI search bots are separate tokens: blocking `GPTBot` or `ClaudeBot` signals "no training use" but does not remove you from ChatGPT search or Claude search, which follow `OAI-SearchBot` / `Claude-SearchBot` ([OpenAI](https://developers.openai.com/api/docs/bots), [Anthropic](https://support.claude.com/en/articles/8896518)). `Google-Extended` does not affect inclusion or ranking in Google Search ([source](https://developers.google.com/crawling/docs/google-extended)) | Write one group per token; check CDN/WAF rules too, since they block before robots.txt is ever read | High if AI search bots are blocked unintentionally |

Notes: a crawler obeys only the single most specific `User-agent` group that matches it; it does not also apply the `*` group. Several groups naming the same bot are merged. Inside a group, the rule with the longest matching path wins, and on a tie Google picks the less restrictive rule ([source](https://developers.google.com/search/docs/crawling-indexing/robots/robots_txt)). User-triggered fetchers (for example a person asking ChatGPT to open a link) may not follow robots.txt; OpenAI says robots.txt rules "may not apply" to `ChatGPT-User` ([source](https://developers.openai.com/api/docs/bots)). Google has said it intends to support a shared AI-training preference token (`__usage_ai-training`) in early 2027 ([source](https://developers.google.com/search/docs/fundamentals/gen-ai-controls)); re-check its status before recommending it.

#### How to fix, step by step: robots.txt

1. Fetch the live file and its status:
   ```bash
   curl -s -o /dev/null -w '%{http_code} %{content_type}\n' https://www.example.com/robots.txt
   curl -s https://www.example.com/robots.txt
   ```
   ```powershell
   curl.exe -s -o NUL -w '%{http_code} %{content_type}\n' https://www.example.com/robots.txt
   curl.exe -s https://www.example.com/robots.txt
   ```
2. If it returns 5xx or a bot challenge page, fix hosting first (serve it as a static file, exclude `/robots.txt` from WAF challenges and auth).
3. Replace a site-wide block with a safe production file. A typical small-business file:
   ```text
   # Everyone may crawl the public site
   User-agent: *
   Disallow: /cart
   Disallow: /checkout
   Disallow: /account
   Disallow: /search
   # AI search and answer bots: allowed (they cite and link to you)
   User-agent: OAI-SearchBot
   User-agent: Claude-SearchBot
   User-agent: PerplexityBot
   Allow: /
   # AI training bots: decide on purpose. Remove this group to allow training.
   User-agent: GPTBot
   User-agent: ClaudeBot
   User-agent: Google-Extended
   User-agent: Applebot-Extended
   User-agent: CCBot
   Disallow: /
   Sitemap: https://www.example.com/sitemap.xml
   ```
   Remember: a bot that has its own group ignores the `*` group, so repeat any private paths (`/cart`, `/account`) inside a named group if that bot should also skip them.
4. In Next.js (App Router), generate it per environment so staging can never leak into production. `VERCEL_ENV` is set by Vercel; use your own variable on other hosts:
   ```ts
   // app/robots.ts
   import type { MetadataRoute } from 'next'
   export default function robots(): MetadataRoute.Robots {
     const isProduction = process.env.VERCEL_ENV === 'production' // or process.env.APP_ENV === 'production'
     if (!isProduction) return { rules: { userAgent: '*', disallow: '/' } }
     return {
       rules: [
         { userAgent: '*', allow: '/', disallow: ['/cart', '/checkout', '/account', '/search'] },
         { userAgent: ['GPTBot', 'ClaudeBot', 'Google-Extended', 'Applebot-Extended', 'CCBot'], disallow: '/' },
       ],
       sitemap: 'https://www.example.com/sitemap.xml',
     }
   }
   ```
5. Delete any `public/robots.txt` if you use `app/robots.ts` (keep one source of truth).
6. Verify: re-run step 1 after deploy, then in Search Console open Settings > robots.txt report to see the version Google fetched.

### 2. XML sitemaps

A sitemap is a file that lists the URLs you want search engines to find.

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Sitemap reachable and valid XML | `curl -s` the URL; `xmllint --noout sitemap.xml` | 200, `application/xml` or `text/xml`, parses | Fix generator; avoid HTML error pages at the sitemap URL | High |
| Size limits | Count `<loc>` entries; file size uncompressed | <= 50,000 URLs and <= 50 MB uncompressed per file; use a sitemap index beyond that ([source](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)) | Split by type or date with `generateSitemaps` / index file | High |
| Only indexable canonical 200 URLs | Sample 50-100 URLs with the script below | 100% return 200, self-canonical, not noindex, not redirected, not blocked by robots.txt | Filter the generator query (published, canonical, indexable) | High |
| Absolute, canonical-form URLs | Protocol, host, trailing slash match the canonical | Exact match | Use one `siteUrl` / `metadataBase` constant | Medium |
| `lastmod` is truthful | Compare to real content edit dates; look for every URL sharing the build timestamp | Google uses `lastmod` only if it is "consistently and verifiably" accurate; W3C date format ([source](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)) | Source from CMS `updatedAt`, not build time | Medium |
| `changefreq` / `priority` not relied on | Read file | Google ignores both ([source](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)) | Drop or leave; never treat as a fix | Low |
| Coverage | Compare sitemap set with crawl set and with key templates | Every important indexable page is listed; no orphan-only URLs | Add missing page types (often programmatic, pagination roots, locale variants) | Medium |
| Submitted | Search Console and Bing Webmaster Tools | Submitted and processed without errors | Submit; also reference in robots.txt | Low |
| Specialised sitemaps | News (articles from the last 2 days, max 1,000 `news:news` entries per file), image, video ([source](https://developers.google.com/search/docs/crawling-indexing/sitemaps/news-sitemap)) | Used only where content qualifies | Add when relevant | Low |

IndexNow (a ping protocol used by Bing, Yandex, Naver, Seznam and others; not Google) can speed discovery on non-Google engines ([source](https://www.bing.com/indexnow)). Treat it as optional.

#### How to fix, step by step: sitemap with non-200 or wrong URLs

1. List URLs that do not return a plain 200 (first 100):
   ```bash
   curl -s https://www.example.com/sitemap.xml \
     | grep -o '<loc>[^<]*</loc>' | sed -e 's/<loc>//' -e 's#</loc>##' \
     | head -100 \
     | while read -r u; do printf '%s %s\n' "$(curl -s -o /dev/null -w '%{http_code}' "$u")" "$u"; done \
     | grep -v '^200 '
   ```
   ```powershell
   [xml]$sm = (curl.exe -s https://www.example.com/sitemap.xml) -join "`n"
   $sm.urlset.url.loc | Select-Object -First 100 | ForEach-Object { $code = curl.exe -s -o NUL -w '%{http_code}' $_; if ($code -ne '200') { "$code $_" } }
   ```
   If the file is a sitemap index (`<sitemapindex>`), run the same loop on each child sitemap (`$sm.sitemapindex.sitemap.loc` in PowerShell).
2. Build the sitemap from the same data that builds the pages, and filter out drafts, redirects and noindex pages. Next.js App Router:
   ```ts
   // app/sitemap.ts
   import type { MetadataRoute } from 'next'
   import { getPublishedPosts } from '@/lib/posts' // your data source
   export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
     const posts = await getPublishedPosts() // only published, indexable posts
     return [
       { url: 'https://www.example.com/', lastModified: new Date('2026-12-01') },
       ...posts.map((p) => ({
         url: `https://www.example.com/blog/${p.slug}`,
         lastModified: p.updatedAt, // real edit date, not build time
       })),
     ]
   }
   ```
3. WordPress: let one SEO plugin own the sitemap (`/sitemap_index.xml` for Yoast and Rank Math; core uses `/wp-sitemap.xml`), and set noindex content types to "not in sitemap" in the plugin.
4. Verify: re-run step 1 (expect no output), then resubmit in Search Console > Sitemaps and check the "Discovered pages" count.

### 3. Indexability and status codes

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Important pages return 200 | `curl -sI` key templates (home, category, product/article, location) | 200 | Fix routing, auth, geo or bot blocking | Critical |
| No unintended `noindex` | `grep -io '<meta[^>]*name="robots"[^>]*>' raw.html`; `curl -sI URL | grep -i x-robots-tag` | No `noindex` on pages meant to rank. Check both meta tag and `X-Robots-Tag` header, and both raw and rendered HTML | Remove; make staging-only noindex conditional on environment | Critical |
| noindex not removed by JavaScript | Compare raw vs rendered robots meta | If raw HTML says `noindex`, Google may skip rendering, so JavaScript that removes it may never run ([source](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics)) | Serve the correct directive in server HTML | High |
| Missing pages return real 404/410 | Fetch a random non-existent URL | 404 or 410, not 200, not a redirect to home | Return proper status (`notFound()` in Next.js); custom 404 page is fine | High |
| No soft 404s | Pages with "no results", "out of stock, gone", empty templates returning 200; Search Console "Soft 404" in the Page indexing report | Thin/empty pages return 404/410 or carry real content | Return 404/410, or `noindex` thin search/filter results, or add content | Medium |
| JS content on error pages | Google may skip rendering for pages with a non-200 status ([source](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics)) | No reliance on JS-injected content for 4xx/5xx | n/a | Low |
| 5xx and 429 rate | Server logs, Search Console Crawl stats | Near zero; Google lowers its crawl rate when it sees 5xx or 429 ([source](https://developers.google.com/crawling/docs/crawl-budget)), and long-lasting errors can drop URLs from the index | Fix capacity; use 503 + `Retry-After` for planned maintenance only | High |
| Redirect types | `curl -sIL` | 301/308 for permanent moves; 302/307 only for genuinely temporary ([source](https://developers.google.com/search/docs/crawling-indexing/301-redirects)) | Change to permanent; avoid meta-refresh and JS redirects for permanent moves | Medium |
| Redirect chains and loops | `curl -sIL url | grep -c '^HTTP'` | One hop from any linked or old URL to the final 200 (rule of thumb; Google generally follows up to 10 hops ([source](https://developers.google.com/search/docs/crawling-indexing/http-network-errors)), but each hop slows users and crawlers) | Point every source straight to the final URL; update internal links to final URLs | Medium (High if loops or on key pages) |
| HTTP, www and trailing-slash variants consolidate | Fetch `http://`, `https://www.`, `https://`, with and without `/` | All variants 301/308 to one canonical form in one hop | Configure at CDN/host; set Next.js `trailingSlash` to match | High |

#### How to fix, step by step: unintended noindex (Critical)

1. Find it, in both places it can live:
   ```bash
   curl -s "$URL" | grep -io '<meta[^>]*name="robots"[^>]*>'
   curl -sI "$URL" | grep -i '^x-robots-tag'
   ```
   ```powershell
   (curl.exe -s $URL | Select-String -Pattern '<meta[^>]*name="robots"[^>]*>' -AllMatches).Matches.Value
   curl.exe -sI $URL | Select-String -Pattern '^x-robots-tag'
   ```
2. Find the source. Common causes: WordPress Settings > Reading > "Discourage search engines from indexing this site" left ticked (it adds `noindex, nofollow` to every page ([source](https://developer.wordpress.org/reference/functions/wp_robots_no_robots/))); a staging `robots: { index: false }` in a root Next.js layout; a CDN or host rule adding `X-Robots-Tag: noindex` (Vercel adds it on preview deployments, which is correct there).
3. Fix it so it depends on the environment, for example in Next.js:
   ```ts
   // app/layout.tsx
   import type { Metadata } from 'next'
   const isProduction = process.env.VERCEL_ENV === 'production'
   export const metadata: Metadata = {
     metadataBase: new URL('https://www.example.com'),
     robots: isProduction ? { index: true, follow: true } : { index: false, follow: false },
   }
   ```
4. Verify: re-run step 1 on the live site (expect no `noindex`), then use Search Console URL Inspection > "Test live URL" and click "Request indexing" for the key pages.

#### How to fix, step by step: missing pages return 200 (soft 404)

1. Confirm: `curl -s -o /dev/null -w '%{http_code}\n' https://www.example.com/this-page-does-not-exist-9f3` (PowerShell: same with `curl.exe` and `-o NUL`). Anything other than 404 or 410 fails.
2. Next.js App Router: call `notFound()` before rendering when the record is missing, and add `app/not-found.tsx` for the friendly page.
   ```ts
   // app/blog/[slug]/page.tsx
   import { notFound } from 'next/navigation'
   export default async function Page({ params }: { params: Promise<{ slug: string }> }) {
     const { slug } = await params
     const post = await getPost(slug)
     if (!post) notFound() // sends a 404 status
     return <Article post={post} />
   }
   ```
3. Pages Router: return `{ notFound: true }` from `getStaticProps` / `getServerSideProps`. Single-page apps on static hosts: do not send `index.html` with 200 for every path; on Netlify add a real `404.html`, on nginx use `try_files $uri $uri/ =404;` for non-app paths.
4. Verify: re-run step 1; after a few weeks the Search Console "Soft 404" count should fall.

#### How to fix, step by step: http/www/slash variants (High)

1. Test all four variants; each should answer with one 301/308 to the same final URL:
   ```bash
   for u in http://example.com/ http://www.example.com/ https://example.com/ https://www.example.com/; do
     echo "== $u"; curl -sI "$u" | grep -iE '^(HTTP|location)'
   done
   ```
   ```powershell
   foreach ($u in 'http://example.com/','http://www.example.com/','https://example.com/','https://www.example.com/') {
     "== $u"; curl.exe -sI $u | Select-String -Pattern '^(HTTP|location)'
   }
   ```
2. nginx (one hop to `https://www.example.com`):
   ```nginx
   server {
     listen 80;
     server_name example.com www.example.com;
     return 301 https://www.example.com$request_uri;
   }
   server {
     listen 443 ssl;
     server_name example.com;
     # ssl_certificate and ssl_certificate_key lines here
     return 301 https://www.example.com$request_uri;
   }
   ```
3. Apache `.htaccess`:
   ```apache
   RewriteEngine On
   RewriteCond %{HTTPS} off [OR]
   RewriteCond %{HTTP_HOST} !^www\.example\.com$ [NC]
   RewriteRule ^ https://www.example.com%{REQUEST_URI} [L,R=301]
   ```
4. Next.js (host-based redirect in `next.config.js`; `permanent: true` sends 308 ([source](https://nextjs.org/docs/app/api-reference/config/next-config-js/redirects))):
   ```js
   // next.config.js
   module.exports = {
     trailingSlash: false, // pick one form and keep it
     async redirects() {
       return [
         { source: '/:path*', has: [{ type: 'host', value: 'example.com' }],
           destination: 'https://www.example.com/:path*', permanent: true },
         { source: '/old-page', destination: '/new-page', permanent: true },
       ]
     },
   }
   ```
   Next.js matches redirect sources case-insensitively, so a redirect from `/About` to `/about` loops; do case-only redirects in `proxy.ts` instead ([source](https://nextjs.org/docs/app/api-reference/config/next-config-js/redirects)). On Vercel or Netlify, add the apex-to-www redirect in the domain settings instead; it is faster than app code.
   Cloudflare: turn on SSL/TLS > Edge Certificates > "Always Use HTTPS", and add a Redirect Rule (Rules > Redirect Rules) from `example.com/*` to `https://www.example.com/${1}` with status 301 and "preserve query string".
5. Verify: re-run step 1. Each variant should show exactly one `HTTP/... 301` (or 308) line followed by a `200`.

### 4. Canonicalization and duplicate content

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Every indexable page has a canonical | `grep -io '<link[^>]*rel="canonical"[^>]*>' raw.html` | Exactly one, absolute URL, in `<head>` of server HTML | Generate per page from route params | High |
| Canonical is self-referencing on originals | Compare to final URL | Matches (protocol, host, slash, case) | Fix `metadataBase` / base URL constant | High |
| Canonical target is a 200, indexable page | Fetch the target | 200, not noindex, not redirected, not blocked | Point at the final URL | High |
| No raw-vs-rendered conflict | Compare canonical in raw and rendered HTML | Identical. Google asks that JavaScript never change the canonical to a different URL ([source](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics)) | Set canonical server-side only; remove client-side helmet overrides | High |
| No canonical + noindex mix on the same page | Inspect head | Not both (they send opposite messages; Google does not recommend `noindex` to steer canonical choice within a site and prefers `rel="canonical"` ([source](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls))) | Choose one: canonical to consolidate, noindex to exclude | Medium |
| Parameter duplicates handled | Crawl tracking/sort/session params (`?utm_`, `?sort=`, `?sessionid=`) | Canonical to clean URL; internal links never include tracking params | Strip params in links; canonical to clean URL | Medium |
| Near-duplicate templates | Crawl and compare body text | Each indexable page has meaningful unique content (flag text similarity above about 85-90% across many URLs; rule of thumb) | Merge, differentiate, or noindex | Medium |
| Canonical is a hint, not a directive | Search Console URL Inspection: "Google-selected canonical" | Matches declared canonical | Align internal links, sitemap and redirects with the declared canonical; Google needs to recrawl before it changes its choice, which can take weeks | Medium |
| Syndicated / cross-domain copies | Partner sites copy content | Partners use `noindex` on their copy (the most reliable option) or a cross-domain canonical back to you, plus a visible link to the original | Agreement with partners | Low |

#### How to fix, step by step: missing or wrong canonical (High)

1. Check the canonical in raw HTML and compare it with the final URL:
   ```bash
   curl -s "$URL" | grep -io '<link[^>]*rel="canonical"[^>]*>'
   curl -s -o /dev/null -w '%{url_effective}\n' -L "$URL"
   ```
   ```powershell
   (curl.exe -s $URL | Select-String -Pattern '<link[^>]*rel="canonical"[^>]*>' -AllMatches).Matches.Value
   curl.exe -s -o NUL -w '%{url_effective}\n' -L $URL
   ```
2. Next.js App Router: set `metadataBase` once, then a canonical per page. Never put `alternates.canonical: '/'` in the root layout; every page would then point at the homepage.
   ```ts
   // app/layout.tsx
   export const metadata = { metadataBase: new URL('https://www.example.com') }
   // app/blog/[slug]/page.tsx
   import type { Metadata } from 'next'
   export async function generateMetadata(
     { params }: { params: Promise<{ slug: string }> }
   ): Promise<Metadata> {
     const { slug } = await params
     return { alternates: { canonical: `/blog/${slug}` } } // becomes https://www.example.com/blog/<slug>
   }
   ```
3. WordPress: let the SEO plugin output canonicals; remove any hard-coded `<link rel="canonical">` in `header.php`. Plain HTML: `<link rel="canonical" href="https://www.example.com/blog/my-post">` inside `<head>`.
4. Verify: re-run step 1 on three pages of each template; each canonical should equal its own final URL. Two to four weeks later, URL Inspection should show "Google-selected canonical" equal to "User-declared canonical".

### 5. URL structure

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Readable, stable URLs | Crawl export | Lowercase, hyphen-separated, descriptive, no IDs-only slugs where avoidable ([source](https://developers.google.com/search/docs/crawling-indexing/url-structure)) | Change only with 301s; do not churn URLs for cosmetic gains | Low |
| No fragments for distinct content | Look for `#!` or hash routing | Distinct pages have distinct paths; Google generally ignores the part after `#` ([source](https://developers.google.com/search/docs/crawling-indexing/url-structure)) | Switch to History API routing | High |
| Length | Crawl export | Flag > ~100 characters as hygiene (rule of thumb; not a ranking rule) | Shorten new URLs | Low |
| Case and slash consistency | Fetch mixed-case and slash variants | One form; others 301 | Normalize in `proxy.ts` / server | Medium |

#### How to fix, step by step: hash routing (High)

1. Confirm: if page addresses look like `example.com/#/services` or `#!/services`, Google sees them all as the homepage.
2. React Router: replace `createHashRouter` / `<HashRouter>` with `createBrowserRouter` / `<BrowserRouter>`. Vue Router: `createWebHistory()` instead of `createWebHashHistory()`. Configure the host so deep links load the app (for example nginx `try_files $uri /index.html;` for app routes) while unknown paths still 404 (see section 3).
3. Old shared links: the part after `#` never reaches the server, so it cannot be 301-redirected; add a small homepage script that reads `location.hash` and calls `location.replace('/services')`.
4. Verify: `curl -sI https://www.example.com/services` returns 200, and the raw HTML of that path contains the services text (after moving to SSR/prerendering; see section 7).

### 6. Site architecture and internal linking

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Click depth | Crawler (Screaming Frog, Sitebulb, or a scripted crawl from home) | Important pages within ~3 clicks of the homepage (rule of thumb) | Hub/category pages, breadcrumbs, related links | Medium |
| Orphan pages | Diff sitemap / analytics / log URLs against crawl-discovered URLs | No indexable page is reachable only via sitemap | Link from relevant hubs and related content | Medium |
| Links are crawlable `<a href>` | Inspect nav, pagination, "load more", cards | Real `<a href="/path">`; Google can only reliably follow `<a>` elements with an `href` ([source](https://developers.google.com/search/docs/crawling-indexing/links-crawlable)) | Use `<Link href>` / `<a>`; keep JS enhancement on top | High |
| Anchor text | Crawl inlink anchors | Descriptive, varied; few "click here" | Rewrite anchors | Low |
| Broken internal links | Crawl for 4xx targets | Zero | Fix or redirect | Medium |
| Links point to final URLs | Crawl for internal links that hit a redirect | Under ~1% of internal links redirect (rule of thumb) | Update links | Low |
| `nofollow` on internal links | Grep `rel="nofollow"` in templates | Not used on your own pages | Remove | Low |
| Breadcrumbs | Inspect templates | Present on deep templates, with `BreadcrumbList` JSON-LD | Add | Low |

#### How to fix, step by step: links that are not real links (High)

1. Count real links in raw HTML: `grep -o '<a [^>]*href="/[^"]*"' raw.html | wc -l` (PowerShell: `(Select-String -Path raw.html -Pattern '<a [^>]*href="/[^"]*"' -AllMatches).Matches.Count`). Compare with the number of links you see in the menu.
2. In the code, search for `onClick={() => router.push(` and `<div onClick` used for navigation, and replace them with real links:
   ```tsx
   // Before (not crawlable)
   <div onClick={() => router.push('/services/plumbing')}>Plumbing</div>
   // After
   import Link from 'next/link'
   <Link href="/services/plumbing">Plumbing</Link>
   ```
3. For "load more" buttons, also render a plain `<a href="?page=2">Next page</a>` (see section 11).
4. Verify: re-run step 1; the count should match the visible links.

### 7. JavaScript rendering

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Primary content in server HTML | `grep -c` a distinctive sentence from the page in `raw.html` | Main text, headings, links, title, meta description, canonical, robots and JSON-LD present before JS runs | SSR or SSG for public pages; client-side rendering only behind login | High (Critical if the body is empty) |
| Rendering mode of key routes | Code: `"use client"` at page level, data fetched in `useEffect`, `dynamic(..., { ssr:false })` wrapping main content; Next.js build output (`○` static, `●` SSG, `ƒ` dynamic) | Content-bearing routes render on server or at build | Move data fetching to server components / `getStaticProps` / `getServerSideProps`; keep client components for interactivity | High |
| AI crawlers see content | Treat the raw HTML as the AI crawler's view (many AI crawlers are reported not to run JavaScript; vendors rarely document this, so state it as likely, not certain) | Same as above | Same as above | High for AEO/GEO |
| Hydration errors | Browser console; React "Hydration failed" / text mismatch warnings | None on key templates | Remove non-deterministic render output (dates, random IDs, `window` checks in render) | Medium |
| Dynamic rendering (serving bots a different prerender) | Compare responses with bot vs browser UA | Avoid for new builds; Google calls it a workaround, not a long-term solution ([source](https://developers.google.com/search/docs/crawling-indexing/javascript/dynamic-rendering)) | Migrate to SSR/SSG; if kept, content must match | Medium |
| Lazy content discoverable | Content loaded on scroll or click | Infinite scroll backed by paginated URLs; tabs/accordions present in DOM | Render in HTML, reveal with CSS/JS | Medium |
| Googlebot fetch limit | Size of raw HTML: `curl -s --compressed URL | wc -c` | Googlebot reads the first 2 MB of an HTML file, measured uncompressed; the rest is ignored ([source](https://developers.google.com/search/docs/crawling-indexing/googlebot)) | Remove inlined base64 assets and giant JSON payloads (`__NEXT_DATA__` / RSC payload bloat) | Medium |
| Resources not blocked | URL Inspection "page resources" | No blocked JS/CSS/API needed for render | Fix robots.txt or CORS | High |

#### How to fix, step by step: content only appears after JavaScript (High/Critical)

1. Prove it. Pick a sentence from the middle of the page and search the raw HTML:
   ```bash
   curl -s "$URL" | grep -c "a sentence copied from the page"
   ```
   ```powershell
   (curl.exe -s $URL | Select-String -SimpleMatch 'a sentence copied from the page').Count
   ```
   0 means search and AI crawlers that do not run JavaScript see nothing.
2. In Next.js App Router, move data fetching into the server component and keep only the interactive part on the client:
   ```tsx
   // app/services/page.tsx  (server component: no "use client")
   import { BookingButton } from './booking-button' // this small file has "use client"
   export default async function Page() {
     const services = await getServices() // runs on the server
     return (
       <main>
         <h1>Our services</h1>
         {services.map((s) => <section key={s.id}><h2>{s.name}</h2><p>{s.summary}</p></section>)}
         <BookingButton />
       </main>
     )
   }
   ```
3. Remove `dynamic(() => import('./Content'), { ssr: false })` around main content.
4. Vite/CRA single-page apps: move public pages to a framework with server rendering or static generation (Next.js, React Router framework mode, Astro), or prerender public routes at build time as a stopgap.
5. Verify: re-run step 1 (count >= 1), then run `next build` and check the route shows `○` or `●` (or `ƒ` with server-rendered HTML), and use Search Console URL Inspection > "View crawled page".

### 8. Mobile-first indexing

Google indexes with a smartphone crawler, so what the mobile page lacks, Google treats as missing ([source](https://developers.google.com/search/docs/crawling-indexing/mobile/mobile-sites-mobile-first-indexing)).

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Viewport meta | `grep -i 'name="viewport"' raw.html` | `width=device-width, initial-scale=1`; no `user-scalable=no` / `maximum-scale=1` (also an accessibility failure, WCAG 1.4.4) | Fix layout meta | High |
| Content parity | Fetch with mobile and desktop UAs (or compare responsive breakpoints) | Same primary content, headings, links, structured data, robots meta, title and description | Do not hide content on mobile; separate m-dot sites need bidirectional `alternate`/`canonical` | High |
| No horizontal scroll, readable text, tappable targets | Lighthouse mobile, DevTools device mode | No overflow at 320-360 px; targets >= 24x24 CSS px (WCAG 2.2 AA, 2.5.8) | Responsive CSS | Medium |
| Intrusive interstitials | Load on mobile | No popups covering main content right after arriving from search; cookie/legal notices and age gates are acceptable ([source](https://developers.google.com/search/docs/appearance/avoid-intrusive-interstitials)) | Banners instead of overlays | Medium |

#### How to fix, step by step: viewport and mobile parity (High)

1. Check: `curl -s "$URL" | grep -io '<meta[^>]*name="viewport"[^>]*>'`.
2. Set the standard tag: `<meta name="viewport" content="width=device-width, initial-scale=1">`. Next.js adds this by default; to customise, export `viewport` (not inside `metadata`):
   ```ts
   // app/layout.tsx
   import type { Viewport } from 'next'
   export const viewport: Viewport = { width: 'device-width', initialScale: 1 } // no maximumScale, no userScalable:false
   ```
3. For parity, fetch once with `$UA_G` and once with a desktop browser user agent and compare word counts (`| sed 's/<[^>]*>//g' | wc -w`). A large gap means phones get different content; responsive sites (same HTML for all) avoid this.
4. Verify: Lighthouse mobile run (see `performance-accessibility.md`) and URL Inspection screenshot.

### 9. HTTPS and security headers

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| HTTPS everywhere | `curl -sI http://host/` | 301/308 to HTTPS in one hop; valid certificate covering apex and www; no expiry within 30 days (rule of thumb buffer) | Host/CDN config, auto-renewing certificates | Critical if broken |
| Mixed content | Console warnings; grep `http://` in `src=`/`href=` of HTML and CSS | None | Use `https://` asset URLs | Medium |
| HSTS | `curl -sI https://host | grep -i strict-transport` | `max-age` >= 31536000 (one year); add `includeSubDomains`; add `preload` only when every subdomain is HTTPS ([source](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security)) | Add header at CDN or `next.config` `headers()` | Medium |
| Other headers | Same | `X-Content-Type-Options: nosniff`, `Referrer-Policy`, a CSP (or `frame-ancestors` / `X-Frame-Options`) | Add headers | Low |

Security headers protect users and trust; they are not confirmed ranking signals. HTTPS is a confirmed but very lightweight ranking signal ([source](https://developers.google.com/search/blog/2014/08/https-as-ranking-signal)).

#### How to fix, step by step: HTTPS and certificate (Critical if broken)

1. Check the redirect and the certificate dates:
   ```bash
   curl -sI http://www.example.com/ | grep -iE '^(HTTP|location)'
   echo | openssl s_client -connect www.example.com:443 -servername www.example.com 2>/dev/null | openssl x509 -noout -subject -dates
   ```
   ```powershell
   curl.exe -sI http://www.example.com/ | Select-String -Pattern '^(HTTP|location)'
   $req = [Net.HttpWebRequest]::Create('https://www.example.com/'); $req.GetResponse().Close()
   $req.ServicePoint.Certificate.Subject; $req.ServicePoint.Certificate.GetExpirationDateString()
   ```
2. Use an auto-renewing certificate: managed hosts (Vercel, Netlify, Cloudflare) do this automatically once the domain is verified; on your own server use Let's Encrypt with `certbot` and its renewal timer.
3. Redirect HTTP to HTTPS (see the nginx/Apache/Cloudflare snippets in section 3).
4. Add HSTS after HTTPS works everywhere:
   ```nginx
   add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
   add_header X-Content-Type-Options "nosniff" always;
   add_header Referrer-Policy "strict-origin-when-cross-origin" always;
   ```
   ```js
   // next.config.js
   module.exports = {
     poweredByHeader: false,
     async headers() {
       return [{
         source: '/(.*)',
         headers: [
           { key: 'Strict-Transport-Security', value: 'max-age=31536000; includeSubDomains' },
           { key: 'X-Content-Type-Options', value: 'nosniff' },
           { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
         ],
       }]
     },
   }
   ```
   Cloudflare: SSL/TLS > Edge Certificates > HTTP Strict Transport Security (HSTS).
5. Verify: re-run step 1; expect one 301/308 to `https://`, `notAfter` more than 30 days away, and the `strict-transport-security` header on `curl -sI https://www.example.com/`.

### 10. International and hreflang

hreflang tells Google which language or country version of a page to show to which user.

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Valid codes | Extract `hreflang` values (HTML head, HTTP `Link` header, or sitemap `xhtml:link`) | ISO 639-1 language, optional ISO 3166-1 alpha-2 region (`en`, `en-GB`, `pt-BR`); `en-UK` is invalid (use `en-GB`); region alone is invalid ([source](https://developers.google.com/search/docs/specialty/international/localized-versions)) | Correct codes | High |
| Self-reference | Each page lists itself | Present | Add | Medium |
| Return links (reciprocity) | For each alternate, fetch it and confirm it links back | Every pair bidirectional; if two pages do not point to each other, the tags are ignored ([source](https://developers.google.com/search/docs/specialty/international/localized-versions)) | Generate all alternates from one shared mapping | High |
| Targets are canonical 200s | Fetch each alternate | 200, self-canonical, indexable; canonical never points across languages | Fix canonical to self; do not canonicalize locales to the default language | High |
| `x-default` | Look for `hreflang="x-default"` | Present for the fallback/selector page (recommended, not mandatory) | Add | Low |
| One method only | Check HTML, headers and sitemap | One consistent source (mixing invites conflicts) | Consolidate | Low |
| No forced geo-redirects | Fetch with different `Accept-Language` / from different regions | Users and Googlebot (which mostly crawls from US IP addresses ([source](https://developers.google.com/search/docs/specialty/international/locale-adaptive-pages))) can reach every locale; suggest via banner instead | Remove IP/language auto-redirects or make all URLs reachable | High |
| Real localisation | Compare locale pages | Translated main content, local currency, units, contact details; not just a translated nav | Localise content; machine translation needs human review | Medium |
| `lang` attribute | `<html lang>` | Matches page language | Set per locale | Low |

Bing: Bing staff have described hreflang as a weaker signal for Bing than the `content-language` meta tag or header, and `<html lang>` (a staff statement, not formal documentation; re-check Bing Webmaster guidance). Setting both costs little. URL structure choice (ccTLD, subdirectory, subdomain) is a business trade-off; subdirectories are the simplest to maintain.

#### How to fix, step by step: broken hreflang (High)

1. Extract every hreflang on a page and check each target's status:
   ```bash
   curl -s "$URL" | grep -io '<link[^>]*hreflang="[^"]*"[^>]*>'
   ```
   ```powershell
   (curl.exe -s $URL | Select-String -Pattern '<link[^>]*hreflang="[^"]*"[^>]*>' -AllMatches).Matches.Value
   ```
   Repeat on each alternate URL and confirm it lists the original back.
2. Generate all alternates from one map. Next.js App Router:
   ```ts
   // app/[locale]/about/page.tsx
   import type { Metadata } from 'next'
   const locales = { 'en-US': '/en-us', 'en-GB': '/en-gb', 'de-DE': '/de' }
   export async function generateMetadata(
     { params }: { params: Promise<{ locale: string }> }
   ): Promise<Metadata> {
     const { locale } = await params
     return {
       alternates: {
         canonical: `/${locale}/about`, // self, never the English page
         languages: {
           ...Object.fromEntries(Object.entries(locales).map(([code, path]) => [code, `${path}/about`])),
           'x-default': '/en-us/about',
         },
       },
     }
   }
   ```
3. WordPress: use the multilingual plugin's built-in hreflang (WPML, Polylang) and make sure the SEO plugin is not adding a second set.
4. Verify: re-run step 1 on two locales; each set must be identical, include itself and `x-default`, and every target must return 200.

### 11. Pagination, faceted navigation and crawl budget

Crawl budget (how many URLs Google is willing and able to fetch) is mostly a concern for very large sites. Google's own guide is aimed at sites with over 1 million pages that change weekly, sites with over 10,000 pages that change daily, or sites with many URLs stuck in "Discovered - currently not indexed", and says these are not exact thresholds ([source](https://developers.google.com/crawling/docs/crawl-budget)).

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Paginated series crawlable | Inspect page 2+ | Each page has its own URL (`?page=2` or `/page/2/`), `<a href>` links, and a self-canonical (not canonical to page 1) ([source](https://developers.google.com/search/docs/specialty/ecommerce/pagination-and-incremental-page-loading)) | Fix canonicals and links; `rel=next/prev` is no longer used by Google (harmless) | Medium |
| Infinite scroll / load more | Disable JS, look for links | Backed by paginated URLs reachable via links | Add paginated fallback | Medium |
| Facet explosion | Crawl or logs: counts of parameter combinations | Only valuable facet combinations (with search demand) are indexable; the rest are not linked crawlably, or are noindexed/disallowed ([source](https://developers.google.com/crawling/docs/faceted-navigation)) | Allowlist indexable facets with static paths; disallow or canonical the rest; avoid crawlable links for multi-select combos | High on e-commerce |
| Internal search results | `site:` sample, logs | Not indexable; not linked | `noindex` and/or disallow `/search` | Medium |
| Out-of-stock and discontinued products | Templates | Temporarily out of stock: keep 200 with availability; permanently gone: 301 to closest relevant item or 404/410 (not mass redirects to home, which Google treats as soft 404s) | Implement per state | Medium |
| Crawl waste | Log files (below) | Bots spend most hits on indexable URLs | Fix traps (calendars, session IDs, infinite filters) | Medium |

`robots.txt` disallow saves crawling but does not merge ranking signals; `noindex` and canonical merge or exclude but still cost crawls. Pick per case.

#### How to fix, step by step: facet explosion (High on e-commerce)

1. Measure: count distinct parameter URLs Googlebot fetched in your logs (section 12), or crawl with a limit and count URLs containing `?`.
2. Decide which filters deserve their own page (for example "red running shoes" has searches; "size 9 + blue + under $50 + sort by price" does not).
3. Give the valuable ones clean static paths (`/shoes/running/red/`) with real content and links.
4. Block crawling of the rest in robots.txt (Google supports `*` wildcards):
   ```text
   User-agent: *
   Disallow: /*?*sort=
   Disallow: /*?*price=
   Disallow: /*?*sessionid=
   ```
5. Render multi-select filters as buttons or form controls, not `<a href>` links, so crawlers do not discover millions of combinations.
6. Verify: after a few weeks, Search Console > Settings > Crawl stats "By file type / purpose" and your logs should show a lower share of parameter URLs.

### 12. Log file analysis

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Verified bot hits | Filter access logs by UA, then verify via reverse DNS (for Googlebot the IP should resolve to `googlebot.com` or `google.com` (never accept `googleusercontent.com`, which any Google Cloud customer can have; only user-triggered fetchers use `gae.googleusercontent.com`), and the name should resolve back to the same IP) or Google's published IP ranges ([source](https://developers.google.com/search/docs/crawling-indexing/verifying-googlebot)) | Fake Googlebots excluded before analysis | n/a | n/a |
| Crawl distribution | Group hits by directory and status | Key sections crawled regularly; few hits on parameters, redirects, 404s | Fix linking and traps | Medium |
| Status mix for bots | Count 3xx/4xx/5xx served to bots | 5xx near zero; 3xx and 4xx a small share | Fix sources | High if 5xx |
| Fresh pages discovered | Time from publish to first bot hit | Days, not weeks, for important pages (rule of thumb) | Sitemaps with accurate `lastmod`, internal links from crawled hubs | Low |
| AI crawler activity | Count hits by AI bot tokens | Matches the intended policy | Adjust robots.txt or CDN rules | Low |

#### How to fix, step by step: 5xx served to Googlebot (High)

1. Count statuses served to anything calling itself Googlebot (combined log format, status is field 9):
   ```bash
   grep -i 'googlebot' access.log | awk '{print $9}' | sort | uniq -c | sort -rn
   grep -i 'googlebot' access.log | awk '$9 ~ /^5/ {print $7}' | sort | uniq -c | sort -rn | head -20
   ```
   ```powershell
   Select-String -Path access.log -Pattern 'googlebot' | ForEach-Object { ($_.Line -split ' ')[8] } | Group-Object | Sort-Object Count -Descending
   ```
2. Verify an IP is really Google (reverse, then forward):
   ```bash
   host 66.249.66.1            # expect ...googlebot.com
   host crawl-66-249-66-1.googlebot.com   # expect 66.249.66.1
   ```
   ```powershell
   Resolve-DnsName 66.249.66.1
   Resolve-DnsName crawl-66-249-66-1.googlebot.com
   ```
3. Fix the URLs from step 1 (slow database queries, timeouts, rate limiters that answer 429/503 to bots). Do not block or rate-limit verified Googlebot at the WAF.
4. For planned maintenance only, return `503` with `Retry-After: 3600`.
5. Verify: re-run step 1 a week later and check Search Console > Settings > Crawl stats > "By response" for a falling server-error share.

### 13. Programmatic, local and e-commerce specifics

- **Programmatic pages** (location x service, comparison, glossary at scale): each page needs unique, useful data, not a swapped keyword. Watch index coverage ("Crawled - currently not indexed" growing is a quality signal). Roll out in batches, track indexation per batch, and noindex pages that lack data. Severity High when thousands of near-empty pages exist: Google's spam policies name "scaled content abuse" ([source](https://developers.google.com/search/docs/essentials/spam-policies#scaled-content)).
- **Local / multi-location**: one crawlable page per location with consistent name, address and phone in HTML text (not only in an embedded map or image), linked from a locations hub, with `LocalBusiness` JSON-LD.
- **E-commerce**: variant URLs (colour/size) canonical to the main product unless variants have distinct demand; product JSON-LD in server HTML (JS-injected Product markup can be processed later and less reliably); facets and sorting handled as in section 11.

### 14. Monitoring and regression (drift)

| Check | How to verify | Pass / fail | Fix | Severity |
|---|---|---|---|---|
| Baseline captured | Store per-template snapshots: status, title, meta description, canonical, robots, hreflang, H1, JSON-LD types | Baseline exists before releases and migrations | Snapshot script in CI | Medium |
| Release diff | Re-run after each deploy; diff against baseline | No unintended changes to robots, canonical, status, noindex | Block deploys on Critical diffs | High |
| Migration readiness | Redirect map from every old URL (from logs, sitemap, backlinks, analytics) to its new equivalent | 100% of URLs with traffic or links mapped 1:1; tested before launch | Build and test the map; keep redirects for at least one year, ideally permanently ([source](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)) | Critical during migrations |
| Search Console | Page indexing report, Crawl stats, Core Web Vitals, manual actions | No sudden drops or new error classes | Investigate per class | High |

#### How to fix, step by step: release diff and migration checks (High/Critical)

1. Save a list of key URLs, one per line, in `urls.txt` (one or two per template).
2. Snapshot the SEO-critical bits before and after each deploy:
   ```bash
   while read -r u; do
     html=$(curl -s "$u")
     printf '%s\t%s\t%s\t%s\n' "$u" \
       "$(curl -s -o /dev/null -w '%{http_code}' "$u")" \
       "$(printf '%s' "$html" | grep -io '<link[^>]*rel="canonical"[^>]*>' | head -1)" \
       "$(printf '%s' "$html" | grep -io '<meta[^>]*name="robots"[^>]*>' | head -1)"
   done < urls.txt > seo-snapshot-$(date +%F).tsv
   diff seo-snapshot-BEFORE.tsv seo-snapshot-AFTER.tsv
   ```
   ```powershell
   Get-Content urls.txt | ForEach-Object {
     $html = curl.exe -s $_
     $code = curl.exe -s -o NUL -w '%{http_code}' $_
     $can  = ([regex]::Match($html, '<link[^>]*rel="canonical"[^>]*>', 'IgnoreCase')).Value
     $rob  = ([regex]::Match($html, '<meta[^>]*name="robots"[^>]*>', 'IgnoreCase')).Value
     "$_`t$code`t$can`t$rob"
   } | Out-File -Encoding utf8 "seo-snapshot-$(Get-Date -Format yyyy-MM-dd).tsv"
   Compare-Object (Get-Content seo-snapshot-BEFORE.tsv) (Get-Content seo-snapshot-AFTER.tsv)
   ```
3. For a migration, test the redirect map before launch (`old_url<TAB>new_url` per line):
   ```bash
   while IFS=$'\t' read -r old new; do
     got=$(curl -s -o /dev/null -w '%{http_code} %{redirect_url}' "$old")
     [ "$got" = "301 $new" ] || [ "$got" = "308 $new" ] || echo "FAIL $old -> $got (want $new)"
   done < redirects.tsv
   ```
   ```powershell
   Get-Content redirects.tsv | ForEach-Object { $old, $new = $_ -split "`t"
     $got = curl.exe -s -o NUL -w '%{http_code} %{redirect_url}' $old
     if ($got -ne "301 $new" -and $got -ne "308 $new") { "FAIL $old -> $got (want $new)" } }
   ```
4. Verify: the diff shows only intended changes, and the redirect test prints no `FAIL` lines. After launch, use Search Console's Change of Address tool if the domain changed.

---

## Worked example (report format)

**Finding: every page tells Google the homepage is the "real" version (Critical)**

- **Evidence**: `curl -s https://www.example-bakery.com/menu/sourdough | grep -io '<link[^>]*rel="canonical"[^>]*>'` returned `<link rel="canonical" href="https://www.example-bakery.com/">`. The same result appeared on 12 of 12 sampled URLs across the menu, blog and location templates. In the repo, `app/layout.tsx` line 14 sets `alternates: { canonical: '/' }`. Search Console URL Inspection for `/menu/sourdough` shows "Duplicate, Google chose different canonical than user" and only 9 of 140 submitted pages are indexed.
- **Why it matters**: the site is asking Google to ignore every page except the homepage, so menu items and blog posts cannot appear in search or in AI answers.
- **Fix**: remove `alternates.canonical` from the root layout, keep `metadataBase: new URL('https://www.example-bakery.com')` there, and add ``alternates: { canonical: `/menu/${slug}` }`` inside `generateMetadata` in `app/menu/[slug]/page.tsx` (same pattern for blog and location routes). Deploy, then request indexing for the 10 most important URLs in Search Console.
- **How to verify the fix**: re-run the curl command on one URL per template; each canonical must equal that page's own URL. In 2-4 weeks, the Page indexing report should show the "Duplicate, Google chose different canonical" count falling and indexed pages rising toward 140.

---

## Common fixes by framework

### Next.js (App Router)

- Code for canonicals, robots, sitemap, redirects, `notFound()`, hreflang and headers is in sections 1-10 above. The most common Critical bug: a hard-coded canonical in the root layout, which points every page at the homepage.
- Use `generateSitemaps` beyond 50,000 URLs. Small and medium redirect maps fit `next.config` `redirects()`; for thousands of redirects Next.js documents a lookup pattern in `proxy.ts` (formerly `middleware.ts`) ([source](https://nextjs.org/docs/app/guides/redirecting)).
- In streaming responses, call `notFound()` before any content streams, or the 200 status may already have been sent. Watch `__NEXT_DATA__` / RSC payload size; pass only needed fields to client components.

### Next.js (Pages Router)

- `getStaticProps` / `getServerSideProps` for SEO content; return `{ notFound: true }` and `{ redirect: { destination, permanent: true } }` for correct status codes.
- `next-seo` `DefaultSeo` must not set a global canonical; set per page.
- `next-sitemap` with `exclude` for noindex routes and `robotsTxtOptions` to generate robots.txt.

### React SPA (Vite, CRA, client-only routers)

- Biggest risks: empty `<div id="root">` in raw HTML, one shared title, `react-helmet-async` titles and canonicals that exist only after JS, and every unknown route returning 200 (`index.html` fallback = site-wide soft 404s).
- Preferred fix: move public pages to an SSR/SSG framework (Next.js, React Router framework mode, Astro); interim: build-time prerendering. Return 404 for unknown paths, or a `noindex` 404 view only as a stopgap.
- Use `<a href>` (router `<Link>`), never click handlers, for navigation.

### WordPress

- Settings > Reading: "Discourage search engines from indexing this site" unchecked on production (when ticked it adds `noindex, nofollow` to every page ([source](https://developer.wordpress.org/reference/functions/wp_robots_no_robots/))).
- One SEO plugin only (Yoast, Rank Math, or similar), controlling titles, canonicals, sitemaps (`/sitemap_index.xml`) and robots meta; these plugins switch off the core sitemap (`/wp-sitemap.xml`, added in WordPress 5.5) when they provide their own.
- Noindex thin archives (tag, date, author on single-author sites); redirect attachment pages to the parent post or file.
- Permalinks set to post name; changes require redirects (Redirection plugin or server rules).
- WooCommerce: canonical filtered and sorted URLs to the base category; handle `?add-to-cart=` and `?orderby=` parameters.
- Keep core, theme and plugins patched; check the server version exposed in headers.

### Static sites (Hugo, Jekyll, Eleventy, Astro, Gatsby)

- Set the base URL (`baseURL`, `url`, `site`) correctly; wrong values produce wrong canonicals and sitemap URLs.
- Use the built-in or official sitemap plugin; exclude drafts and noindex pages.
- Configure the host for trailing slashes, a real 404 page that returns status 404, and redirects (`_redirects`, `netlify.toml`, `vercel.json`, S3/CloudFront rules). Static hosts often serve `/page`, `/page/` and `/page.html`; pick one and redirect the rest.

---

## Notes on contested or unverified claims

- **llms.txt**: Google says you do not need any new machine-readable files or special markup to appear in its AI features ([source](https://developers.google.com/search/docs/appearance/ai-features)). Some other AI tools may read llms.txt; no reliable evidence shows a ranking or citation effect. Treat it as optional, low-cost hygiene, never as a fix for crawl or index problems.
- **Crawl budget** is rarely the bottleneck for small sites; on sites with a few thousand pages, indexing problems are usually quality or duplication, not budget (see Google's thresholds in section 11).
- **AI crawlers and JavaScript**: most AI vendors do not document whether their crawlers render JavaScript. Treat "raw HTML is what AI crawlers see" as a safe working assumption, not a published fact.
- **Core Web Vitals** are a ranking input but a modest one; see `performance-accessibility.md`. INP replaced FID as a Core Web Vital on 12 March 2024 ([source](https://web.dev/blog/inp-cwv-march-12)); do not report FID.
- **URL keyword, length, click-depth and similarity thresholds** above are practical heuristics (rules of thumb), not documented ranking rules.

## Sources (checked 2026-12-12)

- Google crawling and indexing: [robots.txt spec](https://developers.google.com/search/docs/crawling-indexing/robots/robots_txt), [robots meta / X-Robots-Tag](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag), [Googlebot (2 MB limit)](https://developers.google.com/search/docs/crawling-indexing/googlebot), [verifying Googlebot](https://developers.google.com/search/docs/crawling-indexing/verifying-googlebot), [common crawlers](https://developers.google.com/search/docs/crawling-indexing/google-common-crawlers), [Google-Extended](https://developers.google.com/crawling/docs/google-extended), [crawl budget](https://developers.google.com/crawling/docs/crawl-budget), [faceted navigation](https://developers.google.com/crawling/docs/faceted-navigation)
- Google sitemaps and status codes: [build a sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap), [news sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/news-sitemap), [redirects](https://developers.google.com/search/docs/crawling-indexing/301-redirects), [HTTP status codes and network errors](https://developers.google.com/search/docs/crawling-indexing/http-network-errors), [site moves](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)
- Google rendering, URLs and links: [JavaScript SEO basics](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics), [dynamic rendering](https://developers.google.com/search/docs/crawling-indexing/javascript/dynamic-rendering), [canonicalization](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls), [URL structure](https://developers.google.com/search/docs/crawling-indexing/url-structure), [crawlable links](https://developers.google.com/search/docs/crawling-indexing/links-crawlable), [pagination](https://developers.google.com/search/docs/specialty/ecommerce/pagination-and-incremental-page-loading)
- Google mobile and international: [mobile-first indexing](https://developers.google.com/search/docs/crawling-indexing/mobile/mobile-sites-mobile-first-indexing), [intrusive interstitials](https://developers.google.com/search/docs/appearance/avoid-intrusive-interstitials), [hreflang](https://developers.google.com/search/docs/specialty/international/localized-versions), [locale-adaptive pages](https://developers.google.com/search/docs/specialty/international/locale-adaptive-pages)
- Google policy and AI: [spam policies](https://developers.google.com/search/docs/essentials/spam-policies), [AI features and your website](https://developers.google.com/search/docs/appearance/ai-features), [HTTPS as a ranking signal (2014)](https://developers.google.com/search/blog/2014/08/https-as-ranking-signal)
- web.dev: [INP becomes a Core Web Vital](https://web.dev/blog/inp-cwv-march-12). MDN: [Strict-Transport-Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security)
- AI crawlers: [OpenAI bots](https://developers.openai.com/api/docs/bots), [Anthropic crawlers](https://support.claude.com/en/articles/8896518). Bing: [IndexNow](https://www.bing.com/indexnow)
- Frameworks: [Next.js proxy](https://nextjs.org/docs/app/api-reference/file-conventions/proxy), [Next.js redirects](https://nextjs.org/docs/app/api-reference/config/next-config-js/redirects), [WordPress wp_robots_no_robots](https://developer.wordpress.org/reference/functions/wp_robots_no_robots/)