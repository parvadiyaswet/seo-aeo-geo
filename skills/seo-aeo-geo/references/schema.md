# Structured Data (JSON-LD) Reference

Purpose: decide which schema.org types a site needs, write them as one linked JSON-LD graph, keep them eligible for Google features, and audit existing markup.

Last checked against Google Search Central documentation: December 2026. Google changes rich-result support often; re-check the "Search gallery" page before promising any SERP feature.

---

## 1. Ground rules

- Use JSON-LD in a `<script type="application/ld+json">` block. Google also reads Microdata and RDFa, but JSON-LD is easiest to maintain and is what Google recommends.
- Markup must describe content that is visible on the page. Hidden, invented or contradicting data (fake ratings, prices that differ from the page, authors who did not write the piece) is a spam-policy violation and can earn a manual action.
- Structured data makes a page *eligible* for rich results; it never guarantees them and is not a direct ranking factor.
- Beyond Google rich results, schema helps search engines and AI answer engines resolve entities (who the organization is, who wrote this, what the product costs). That is the main reason to keep markup even for types with no visible SERP feature. Treat any claimed AI-citation boost as plausible but unproven.
- Prefer fewer, accurate, complete types over many thin ones. Fill every *required* property and as many *recommended* properties as the page truthfully supports.
- Server-render the JSON-LD. Google can read JSON-LD injected by JavaScript, but many AI crawlers do not execute JavaScript, and rendering can be delayed.

---

## 2. Which types matter now

| Type | Google feature (Dec 2026) | Use on | Notes |
|---|---|---|---|
| Organization | Knowledge panel signals, logo, merchant info | Home or About page, once per site | Add `logo`, `url`, `sameAs`, `contactPoint`; subtypes like `OnlineStore`, `NewsMediaOrganization` allowed |
| WebSite | Site name in results | Home page | Sitelinks search box was retired (Nov 2024); `SearchAction` is no longer needed for Google but harmless |
| WebPage (and subtypes `AboutPage`, `ContactPage`, `CollectionPage`, `ProfilePage`) | No direct feature (`ProfilePage` supports profile/forum features) | Every page as the graph anchor | Links page to site, breadcrumb, primary entity |
| Article / NewsArticle / BlogPosting | Better title, image and date display; Top stories eligibility (news) | Editorial content | No strictly required properties; supply `headline`, `image`, `datePublished`, `dateModified`, `author` |
| Person | Author understanding, profile pages | Author pages, About | Link articles to authors by `@id`; use `sameAs` and `jobTitle` |
| BreadcrumbList | Breadcrumb trail in results (desktop; Google dropped it from mobile results in early 2025) | All non-home pages | Must match visible breadcrumbs |
| Product + Offer | Product snippets, merchant listings (price, availability, shipping, returns) | Product detail pages | Merchant listings need `offers` with `price` and `priceCurrency`; add `shippingDetails`, `hasMerchantReturnPolicy` |
| Review / AggregateRating | Review snippet stars | Product, Book, Recipe, SoftwareApplication, Course, etc. | Self-serving reviews of your own LocalBusiness or Organization are not eligible for stars |
| LocalBusiness (and subtypes) | Local business details, supports knowledge panel | Location pages | Name, address, phone must match Google Business Profile |
| FAQPage | None. Rich result retired for all sites on 7 May 2026 | Genuine FAQ sections only | Google says it still reads it for understanding; do not add it for SERP gain |
| QAPage | Q&A rich result | Pages where users submit answers to one question (forums, support communities) | Not for publisher-written FAQs |
| HowTo | None. Rich result removed (desktop and mobile) in 2023 | Optional | Vocabulary is valid; no Google display |
| VideoObject | Video results, key moments, live badge | Pages where a video is the main content | Needs `name`, `thumbnailUrl`, `uploadDate`; use `Clip` or `SeekToAction` for key moments |
| Dataset | Dataset Search only (not web rich results) | Data catalog pages | Still supported; do not remove |
| SoftwareApplication (`WebApplication`, `MobileApplication`) | Software app rich result | App landing pages | Requires `name`, `offers.price` (use 0 for free) and `aggregateRating` or `review` |
| Event | Event experience in Search | Individual event pages | `name`, `startDate`, `location`; use `eventStatus` and `eventAttendanceMode` |
| Recipe, JobPosting, Course list, Book, Movie carousel, Discussion forum, Image metadata, Paywalled content, Speakable (beta, US news) | Various | Where relevant | Check the Search gallery before using |

### Retired or restricted (do not recommend for SERP benefit)

| Type | Status |
|---|---|
| FAQPage rich result | Restricted to authoritative government and health sites in August 2023, then retired for every site on 7 May 2026. Search Console report and Rich Results Test support were scheduled for removal in mid-2026. |
| HowTo rich result | Removed in September 2023. |
| Sitelinks search box (`WebSite` + `SearchAction`) | Retired November 2024. |
| ClaimReview, Vehicle listing, Estimated salary, Learning video, Course info | Retired June 2025 (ClaimReview still feeds Fact Check Explorer). |
| SpecialAnnouncement | Retired July 2025. |
| Practice problem | Deprecated late 2025; tooling removed January 2026. |
| Anything not listed in Google's current Search gallery | Assume no Google display; confirm before promising a feature. |

How to handle existing deprecated markup: leave it if accurate (it costs little and other consumers such as Bing and AI systems may read it), mark it Low severity in audits, and never promise a visual feature from it.

---

## 3. The @id graph

Write one `@graph` per page in which each entity has a stable `@id` (a URL plus a fragment). Other nodes reference it instead of repeating it. This tells parsers that the author on page A and the author on page B are the same person.

Conventions:
- `https://example.com/#organization`, `https://example.com/#website`, `https://example.com/about/#person-jane-doe` (or the author page URL plus `#person`).
- Page-level nodes: `https://example.com/post-slug/#webpage`, `#article`, `#breadcrumb`, `#primaryimage`.
- Keep `@id` values identical across every page. They are identifiers, not links, but using real URLs keeps them unique.
- `WebPage.isPartOf` -> WebSite; `WebSite.publisher` -> Organization; `Article.isPartOf` / `mainEntityOfPage` -> WebPage; `Article.author` -> Person; `Article.publisher` -> Organization; `WebPage.breadcrumb` -> BreadcrumbList.
- Define the full Organization node on every page (or at least on the home page) and reference it by `@id` elsewhere; Google does not fetch other URLs to resolve an `@id`.

## 4. sameAs and entity identity

`sameAs` lists URLs that unambiguously identify the same entity: Wikidata item, Wikipedia article, official social profiles (LinkedIn, X, YouTube, Instagram, GitHub), Crunchbase, ORCID for researchers, Google Business Profile URL for local businesses.

Rules: only profiles you control or that are about exactly this entity; absolute https URLs; no link to a search result or to a page that merely mentions you. For people, add `knowsAbout`, `jobTitle`, `worksFor`, `alumniOf`, `hasCredential` only when true and visible on the author page. Consistent name, logo and description across these profiles strengthens entity resolution for both the Knowledge Graph and LLMs.

---

## 5. Copy-ready templates

Replace every placeholder. Delete properties you cannot fill truthfully rather than leaving empty strings.

### 5.1 Site-wide graph (home page)

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://example.com/#organization",
      "name": "Example Co",
      "url": "https://example.com/",
      "logo": { "@type": "ImageObject", "url": "https://example.com/logo-512.png", "width": 512, "height": 512 },
      "description": "One-sentence description that matches the About page.",
      "sameAs": [
        "https://www.wikidata.org/wiki/Q000000",
        "https://www.linkedin.com/company/example",
        "https://www.youtube.com/@example"
      ],
      "contactPoint": { "@type": "ContactPoint", "contactType": "customer support", "email": "support@example.com" }
    },
    {
      "@type": "WebSite",
      "@id": "https://example.com/#website",
      "url": "https://example.com/",
      "name": "Example Co",
      "alternateName": "Example",
      "publisher": { "@id": "https://example.com/#organization" },
      "inLanguage": "en"
    }
  ]
}
```

### 5.2 Article page with author and breadcrumb

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "WebPage",
      "@id": "https://example.com/guides/topic/#webpage",
      "url": "https://example.com/guides/topic/",
      "name": "Page title as shown",
      "isPartOf": { "@id": "https://example.com/#website" },
      "breadcrumb": { "@id": "https://example.com/guides/topic/#breadcrumb" },
      "primaryImageOfPage": { "@id": "https://example.com/guides/topic/#primaryimage" }
    },
    {
      "@type": "ImageObject",
      "@id": "https://example.com/guides/topic/#primaryimage",
      "url": "https://example.com/img/topic-1200x675.jpg",
      "width": 1200, "height": 675
    },
    {
      "@type": "BlogPosting",
      "@id": "https://example.com/guides/topic/#article",
      "headline": "Headline under about 110 characters",
      "description": "Summary matching the meta description.",
      "image": { "@id": "https://example.com/guides/topic/#primaryimage" },
      "datePublished": "2026-11-02T09:00:00+00:00",
      "dateModified": "2026-12-01T14:30:00+00:00",
      "author": { "@id": "https://example.com/authors/jane-doe/#person" },
      "publisher": { "@id": "https://example.com/#organization" },
      "mainEntityOfPage": { "@id": "https://example.com/guides/topic/#webpage" },
      "isPartOf": { "@id": "https://example.com/guides/topic/#webpage" },
      "inLanguage": "en"
    },
    {
      "@type": "Person",
      "@id": "https://example.com/authors/jane-doe/#person",
      "name": "Jane Doe",
      "url": "https://example.com/authors/jane-doe/",
      "jobTitle": "Senior Data Engineer",
      "worksFor": { "@id": "https://example.com/#organization" },
      "knowsAbout": ["Data pipelines", "PostgreSQL"],
      "sameAs": ["https://www.linkedin.com/in/janedoe", "https://github.com/janedoe"]
    },
    {
      "@type": "BreadcrumbList",
      "@id": "https://example.com/guides/topic/#breadcrumb",
      "itemListElement": [
        { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://example.com/" },
        { "@type": "ListItem", "position": 2, "name": "Guides", "item": "https://example.com/guides/" },
        { "@type": "ListItem", "position": 3, "name": "Topic" }
      ]
    }
  ]
}
```

Use `NewsArticle` for news, `BlogPosting` for blog posts, `Article` otherwise. On the author page, use a `ProfilePage` whose `mainEntity` is the same Person `@id`. For an expert reviewer, add `reviewedBy` on the WebPage pointing to another Person.

### 5.3 Product with offer and rating

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "@id": "https://example.com/p/widget-pro/#product",
  "name": "Widget Pro",
  "image": ["https://example.com/img/widget-pro-1x1.jpg", "https://example.com/img/widget-pro-16x9.jpg"],
  "description": "Visible product description.",
  "sku": "WP-100",
  "gtin13": "0000000000000",
  "brand": { "@type": "Brand", "name": "Example" },
  "offers": {
    "@type": "Offer",
    "url": "https://example.com/p/widget-pro/",
    "price": "49.00",
    "priceCurrency": "USD",
    "availability": "https://schema.org/InStock",
    "itemCondition": "https://schema.org/NewCondition",
    "shippingDetails": {
      "@type": "OfferShippingDetails",
      "shippingRate": { "@type": "MonetaryAmount", "value": "0", "currency": "USD" },
      "shippingDestination": { "@type": "DefinedRegion", "addressCountry": "US" }
    },
    "hasMerchantReturnPolicy": {
      "@type": "MerchantReturnPolicy",
      "applicableCountry": "US",
      "returnPolicyCategory": "https://schema.org/MerchantReturnFiniteReturnWindow",
      "merchantReturnDays": 30
    }
  },
  "aggregateRating": { "@type": "AggregateRating", "ratingValue": "4.6", "reviewCount": "128" }
}
```

Use `AggregateOffer` (`lowPrice`, `highPrice`, `offerCount`) for multi-seller pages. Product variants can use `ProductGroup` with `hasVariant` and `variesBy`. Ratings must come from real reviews shown on the page.

### 5.4 LocalBusiness

```json
{
  "@context": "https://schema.org",
  "@type": "Dentist",
  "@id": "https://example.com/locations/austin/#business",
  "name": "Example Dental Austin",
  "url": "https://example.com/locations/austin/",
  "image": "https://example.com/img/austin-office.jpg",
  "telephone": "+1-512-555-0100",
  "priceRange": "$$",
  "address": { "@type": "PostalAddress", "streetAddress": "100 Main St", "addressLocality": "Austin", "addressRegion": "TX", "postalCode": "78701", "addressCountry": "US" },
  "geo": { "@type": "GeoCoordinates", "latitude": 30.2672, "longitude": -97.7431 },
  "openingHoursSpecification": [
    { "@type": "OpeningHoursSpecification", "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday"], "opens": "08:00", "closes": "17:00" }
  ],
  "parentOrganization": { "@id": "https://example.com/#organization" },
  "sameAs": ["https://maps.google.com/?cid=0000000000"]
}
```

Use the most specific subtype available (`Restaurant`, `Plumber`, `LegalService`, `MedicalClinic`). One location per page.

### 5.5 VideoObject

```json
{
  "@context": "https://schema.org",
  "@type": "VideoObject",
  "name": "How to calibrate Widget Pro",
  "description": "Two-minute walkthrough of the calibration steps.",
  "thumbnailUrl": ["https://example.com/img/video-thumb-1280x720.jpg"],
  "uploadDate": "2026-10-15T08:00:00+00:00",
  "duration": "PT2M14S",
  "contentUrl": "https://example.com/video/calibrate.mp4",
  "embedUrl": "https://www.youtube.com/embed/VIDEOID",
  "hasPart": [
    { "@type": "Clip", "name": "Open settings", "startOffset": 0, "endOffset": 30, "url": "https://example.com/videos/calibrate/?t=0" }
  ]
}
```

### 5.6 SoftwareApplication

```json
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "Example App",
  "operatingSystem": "Windows, macOS",
  "applicationCategory": "BusinessApplication",
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "USD" },
  "aggregateRating": { "@type": "AggregateRating", "ratingValue": "4.4", "ratingCount": "312" }
}
```

### 5.7 Event

```json
{
  "@context": "https://schema.org",
  "@type": "Event",
  "name": "Example Summit 2027",
  "startDate": "2027-03-10T09:00:00-05:00",
  "endDate": "2027-03-11T17:00:00-05:00",
  "eventStatus": "https://schema.org/EventScheduled",
  "eventAttendanceMode": "https://schema.org/MixedEventAttendanceMode",
  "location": [
    { "@type": "Place", "name": "Convention Center", "address": { "@type": "PostalAddress", "addressLocality": "Chicago", "addressRegion": "IL", "addressCountry": "US" } },
    { "@type": "VirtualLocation", "url": "https://example.com/summit/live" }
  ],
  "organizer": { "@id": "https://example.com/#organization" },
  "offers": { "@type": "Offer", "price": "199", "priceCurrency": "USD", "availability": "https://schema.org/InStock", "url": "https://example.com/summit/tickets", "validFrom": "2026-12-01T00:00:00-05:00" }
}
```

### 5.8 Dataset and FAQPage (short forms)

Dataset: `name`, `description` (50 to 5,000 characters), `url`, `license`, `creator`, `distribution` (`DataDownload` with `encodingFormat`, `contentUrl`), `temporalCoverage`, `spatialCoverage`.

FAQPage (only if the Q&A is visible on the page; no Google display):
```json
{ "@context": "https://schema.org", "@type": "FAQPage",
  "mainEntity": [ { "@type": "Question", "name": "Question text as shown?",
    "acceptedAnswer": { "@type": "Answer", "text": "Answer text as shown." } } ] }
```

---

## 6. Implementation by stack

### Next.js (App Router) / React
- Render JSON-LD inside the page component so it ships in the server HTML:
  ```tsx
  export default function Page() {
    const jsonLd = { "@context": "https://schema.org", "@graph": [/* nodes */] };
    return (
      <>
        <script
          type="application/ld+json"
          dangerouslySetInnerHTML={{ __html: JSON.stringify(jsonLd).replace(/</g, "\\u003c") }}
        />
        {/* page */}
      </>
    );
  }
  ```
- Escaping `<` prevents a `</script>` in user content from breaking out (XSS).
- Build the graph from the same data that renders the page (CMS record, product API) so markup cannot drift from visible content. Put shared Organization/WebSite nodes in a helper and reuse the `@id`s.
- Do not use `next/head` in the App Router, and avoid client-only components (`"use client"` with `useEffect`) for schema.
- Pages Router: place the same `<script>` inside `next/head`. Vite/CRA SPAs: prerender or SSR; otherwise only JavaScript-executing crawlers see it.

### WordPress
- An SEO plugin (Yoast, Rank Math, SEOPress, All in One SEO) emits a linked graph for Organization, WebSite, WebPage, Article, Person and BreadcrumbList. Configure the organization name, logo and social profiles in its settings rather than adding duplicate code.
- For extra types, use the plugin's schema blocks or a filter hook (for example `wpseo_schema_graph` in Yoast) to append nodes that reference the plugin's `@id`s. WooCommerce outputs Product markup; check it for `shippingDetails` and return policy.
- Audit for duplicates: theme plus plugin plus page builder often each output Organization or Article.

### Static HTML / other generators
- Paste the `<script type="application/ld+json">` in `<head>` (or body). For Hugo, Jekyll, Eleventy or Astro, build it in a layout partial from front matter (`title`, `date`, `lastmod`, `author`, `image`) and serialize with the generator's JSON function so quotes are escaped.

---

## 7. Validation workflow

1. **Rich Results Test** (search.google.com/test/rich-results): shows which Google features the page is eligible for, with errors and warnings, using the rendered page. Use the live URL and the "smartphone" crawler.
2. **Schema Markup Validator** (validator.schema.org): checks general schema.org validity for any type, including ones Google has no feature for.
3. **Search Console** enhancement reports (Products, Merchant listings, Breadcrumbs, Videos, Events, Review snippets, etc.): site-wide errors over time; use "Validate fix" after deploying.
4. **URL Inspection > View crawled page**: confirms Googlebot received the JSON-LD in the rendered HTML.
5. Quick local check: `curl -s URL | grep -o 'application/ld+json' | wc -l` to count blocks in the raw HTML (no JavaScript execution), then parse each block with a JSON parser.

---

## 8. Audit checklist

| # | Check | How to verify | Pass | Fail fix | Severity |
|---|---|---|---|---|---|
| S1 | JSON-LD parses | Validator or `JSON.parse` on each block | No syntax errors | Fix trailing commas, unescaped quotes, smart quotes | Critical |
| S2 | Markup present in server HTML | `curl` raw HTML, compare to rendered | Same blocks in both | Move schema to SSR/SSG | High |
| S3 | Markup matches visible content | Compare price, rating, author, dates, Q&A to page | All match | Generate schema from the same data source | Critical |
| S4 | Required properties for targeted feature | Rich Results Test | No errors | Add missing fields (`offers.price`, `image`, `startDate`, etc.) | High |
| S5 | No fake or self-serving reviews | Check source of ratings; LocalBusiness/Organization stars | Ratings from real visible reviews; none on own business | Remove `aggregateRating` from own-business markup | Critical |
| S6 | Organization defined once with logo and sameAs | Home page source | Single node, stable `@id`, valid logo URL | Consolidate duplicates | Medium |
| S7 | Entities linked by `@id` | Inspect graph | Article author/publisher reference `@id`s | Introduce `@graph` and stable ids | Medium |
| S8 | Article dates in ISO 8601 with timezone; `dateModified` changes only on real edits | Source | Valid and honest | Fix format; stop auto-bumping dates | Medium |
| S9 | Author is a Person with a real author page | Follow `author.url` | Page exists, bio, sameAs | Build author pages (E-E-A-T) | High for YMYL, else Medium |
| S10 | BreadcrumbList matches visible breadcrumb and URL hierarchy | Compare | Matches | Regenerate from routing | Low |
| S11 | Deprecated types used for SERP expectations | Look for FAQPage, HowTo, SpecialAnnouncement, ClaimReview | Kept only when accurate; no promised features | Reset expectations; keep or remove | Low |
| S12 | Duplicate conflicting blocks | Count types per page | One node per entity | Disable overlapping plugin/theme output | Medium |
| S13 | Absolute, crawlable URLs in `url`, `image`, `logo` | Fetch each | HTTP 200, not blocked by robots.txt | Fix paths, unblock images | Medium |
| S14 | Search Console enhancement reports clean | GSC | No unresolved errors | Fix and "Validate fix" | High |
| S15 | Correct type for page purpose | Review | `Product` on product pages, not on category pages; `QAPage` only for user Q&A | Change type | Medium |

## 9. Common errors

- `Missing field "image"` / `"price"`: required properties absent; often price is empty when out of stock (keep price, set `availability` to `OutOfStock`).
- `Invalid value in field "availability"`: use full schema.org URLs (`https://schema.org/InStock`).
- Dates like `12/01/2026`: use ISO 8601 (`2026-12-01` or with time and offset).
- `ratingValue` outside `bestRating`/`worstRating` range, or `reviewCount` of 0.
- Product markup on category/listing pages (use `ItemList` or `CollectionPage` instead).
- `author` as a plain string or an organization name for a personal article; use a Person with `name` and `url`.
- Multiple Organization nodes with different names or logos from theme and plugin.
- JSON-LD injected only on the client, so non-rendering crawlers see nothing.
- Copying templates without removing placeholder values (`Q000000`, sample phone numbers).
- HTML inside `text` fields that is not on the page, or a `</script>` sequence that breaks the block.
