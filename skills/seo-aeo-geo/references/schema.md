# Structured Data (JSON-LD) Reference

Purpose: decide which schema.org types a site needs, write them as one linked JSON-LD graph, keep them eligible for Google features, and audit existing markup.

Plain-English glossary (used throughout):
- **Structured data**: a small block of machine-readable text in a page that tells search engines facts about the page ("this is a product, it costs 20 dollars, it is in stock").
- **schema.org**: the shared vocabulary (list of types and properties) that Google, Bing and others read.
- **JSON-LD**: the format Google recommends for writing that vocabulary. It sits inside a `<script type="application/ld+json">` tag and does not change how the page looks.
- **Rich result**: an enhanced Google listing, such as review stars, price, breadcrumbs or a video thumbnail.
- **Required / recommended property**: Google's own split. Missing a required property makes the item ineligible; recommended ones improve quality. [source](https://developers.google.com/search/docs/appearance/structured-data/sd-policies)

Last checked against Google Search Central documentation: 12 December 2026. Google changes rich-result support often; re-check the [Search gallery](https://developers.google.com/search/docs/appearance/structured-data/search-gallery) and the [documentation updates log](https://developers.google.com/search/updates) before promising any feature.

---

## 1. Ground rules

- Use JSON-LD. Google also reads Microdata and RDFa, but marks JSON-LD as "recommended". [source](https://developers.google.com/search/docs/appearance/structured-data/sd-policies)
- Markup must describe content visible on the page. Google's guideline: do not mark up content that is not visible to readers. Fake ratings, prices that differ from the page, or authors who did not write the piece break the structured data guidelines. [source](https://developers.google.com/search/docs/appearance/structured-data/sd-policies)
- What happens if you break them: Google can apply a structured data manual action (a penalty applied by a Google reviewer). The page then loses eligibility for rich results; Google says this does not affect how it ranks in normal web search. Fake reviews used to manipulate rankings can also fall under the general spam policies. [source](https://developers.google.com/search/docs/appearance/structured-data/sd-policies)
- Valid markup makes a page *eligible* for rich results. Google does not guarantee they will show, even when the Rich Results Test passes. [source](https://developers.google.com/search/docs/appearance/structured-data/sd-policies)
- Beyond Google rich results, schema helps search engines and AI systems understand entities (who the organization is, who wrote this, what the product costs). That is the main reason to keep markup even for types with no visible feature. Any claimed "AI citation boost" from schema is plausible but unproven; do not promise it.
- Prefer fewer, accurate, complete types over many thin ones. Fill every required property and as many recommended properties as the page truthfully supports.
- Put JSON-LD in the server-rendered HTML when you can. Google can read JSON-LD injected by JavaScript if it is in the DOM after rendering, but for Product markup Google warns that JavaScript-generated markup can make Shopping crawls less frequent and less reliable. [source](https://developers.google.com/search/docs/appearance/structured-data/generate-structured-data-with-javascript) Many other crawlers, including several AI crawlers, are reported not to run JavaScript at all (rule of thumb: assume they only see raw HTML).

---

## 2. Which types matter now (December 2026)

The Google Search gallery currently lists these features: Article, Breadcrumb, Carousel, Course list, Dataset, Discussion forum, Education Q&A, Employer aggregate rating, Event, Image metadata, Job posting, Local business, Math solver, Movie, Organization, Product, Profile page, Q&A, Recipe, Review snippet, Software app, Speakable, Subscription and paywalled content, Vacation rental, Video. [source](https://developers.google.com/search/docs/appearance/structured-data/search-gallery)

| Type | Google feature (Dec 2026) | Use on | Notes |
|---|---|---|---|
| Organization (subtypes `OnlineStore`, `NewsMediaOrganization`, etc.) | Logo and details in knowledge panels; merchant return and shipping policies | Home page or one About page | No required properties. Recommended: `name`, `url`, `logo` (at least 112x112 px, looks right on white), `sameAs`, `contactPoint`, `address`, identifiers like `vatID`. Not needed on every page. [source](https://developers.google.com/search/docs/appearance/structured-data/organization) |
| WebSite | Site name shown in results | Home page only (domain or subdomain root) | Required: `name`, `url`. Recommended: `alternateName`. Sitelinks search box was retired in November 2024; `SearchAction` is harmless but unused. [source](https://developers.google.com/search/docs/appearance/site-names) |
| WebPage (and `AboutPage`, `ContactPage`, `CollectionPage`, `ProfilePage`) | No direct feature, except `ProfilePage` (profile page feature) | Every page as the graph anchor | Links the page to the site, breadcrumb and main entity. |
| Article / NewsArticle / BlogPosting | Better title, image and date display | Editorial content | No required properties. Recommended: `headline`, `image`, `datePublished`, `dateModified`, `author` with `author.name` and `author.url`. One `author` entry per person; only the name in `author.name`. [source](https://developers.google.com/search/docs/appearance/structured-data/article) |
| Person | Helps author understanding; profile pages | Author pages, About | Link articles to authors by `@id`; use `sameAs`, `jobTitle` only when true. |
| BreadcrumbList | Breadcrumb trail in results (desktop only since January 2025) | All non-home pages | Needs at least two `ListItem`s with `position`, `name`, `item`; the last item may omit `item`. Must match visible breadcrumbs. [source](https://developers.google.com/search/docs/appearance/structured-data/breadcrumb) [source](https://developers.google.com/search/updates) |
| Product + Offer | Product snippets (stars, price) and merchant listings (price, shipping, returns in Shopping surfaces) | Product detail pages | Product snippet: `name` plus one of `offers`, `review`, `aggregateRating`. Merchant listing: `name`, `image`, `offers` with `price` (greater than zero) and `priceCurrency`. [source](https://developers.google.com/search/docs/appearance/structured-data/product-snippet) [source](https://developers.google.com/search/docs/appearance/structured-data/merchant-listing) |
| Review / AggregateRating | Review snippet stars | Book, Course, Event, Game, LocalBusiness, Movie, Product, Recipe, SoftwareApplication and other listed types | A business that controls reviews about itself cannot get stars for its own `LocalBusiness` or `Organization` markup. No fake or undisclosed incentivized reviews (guideline added July 2026). [source](https://developers.google.com/search/docs/appearance/structured-data/review-snippet) |
| LocalBusiness (and subtypes) | Business details in Search and Maps | Location pages | Required: `name`, `address`. Recommended: `geo` (at least 5 decimal places), `openingHoursSpecification`, `telephone`, `url`, `priceRange`. [source](https://developers.google.com/search/docs/appearance/structured-data/local-business) Keep name, address and phone identical to your Google Business Profile (rule of thumb). |
| FAQPage | None. No longer shown for any site from 7 May 2026 | Genuine FAQ sections only | Valid vocabulary; Google's FAQ documentation was removed on 15 June 2026. Do not add it for Google display. [source](https://developers.google.com/search/updates) |
| QAPage | Q&A rich result | Pages where users submit answers to a question (forums, support communities, peer-to-peer Q&A) | Not for publisher-written FAQs. Google expanded the examples on 11 December 2026. [source](https://developers.google.com/search/updates) |
| HowTo | None since September 2023 | Optional | Vocabulary is valid; no Google display. [source](https://developers.google.com/search/blog/2023/08/howto-faq-changes) |
| VideoObject | Video results, key moments, LIVE badge | Pages where users can watch the video | Required: `name`, `thumbnailUrl`, `uploadDate`. Recommended: `description`, `duration`, `contentUrl` or `embedUrl`, `creator` (added September 2026), `interactionStatistic`, `hasPart` (`Clip`) or `SeekToAction` for key moments. [source](https://developers.google.com/search/docs/appearance/structured-data/video) |
| Dataset | Dataset Search only (not regular web results) | Data catalog pages | Required: `name`, `description` (50 to 5,000 characters). Google clarified in November 2025 that this markup is used only by Dataset Search. [source](https://developers.google.com/search/docs/appearance/structured-data/dataset) |
| SoftwareApplication (`WebApplication`, `MobileApplication`) | Software app rich result | App landing pages | Required: `name`, `offers.price` (use 0 for free), and `aggregateRating` or `review`. Recommended: `applicationCategory`, `operatingSystem`. [source](https://developers.google.com/search/docs/appearance/structured-data/software-app) |
| Event | Event experience in Search | Individual event pages for events at a physical place | Required: `name`, `startDate`, `location` with `location.address`. Purely virtual events are not supported; Google removed its online-event properties in June 2025. [source](https://developers.google.com/search/docs/appearance/structured-data/event) |
| Recipe, Job posting, Course list, Movie carousel, Discussion forum, Education Q&A, Math solver, Employer aggregate rating, Image metadata, Paywalled content, Vacation rental, Speakable (beta) | Various | Where relevant | Check each feature's page in the Search gallery for current eligibility and countries before using. |

### Retired or restricted (do not recommend for Google display)

| Type | Status (verified against Google's updates log and blog) |
|---|---|
| FAQPage rich result | Restricted to well-known government and health sites on 8 August 2023. No longer shown for any site from 7 May 2026 (notice added 8 May 2026); documentation removed 15 June 2026. Industry reports say the Search Console report and Rich Results Test support were removed in June 2026 and Search Console API support in August 2026 (not confirmed on a Google page). Google keeps reading the markup to understand pages. [source](https://developers.google.com/search/updates) [source](https://developers.google.com/search/blog/2023/08/howto-faq-changes) |
| HowTo rich result | Mobile removed August 2023; desktop removed 13 September 2023. [source](https://developers.google.com/search/blog/2023/08/howto-faq-changes) |
| Sitelinks search box (`WebSite` + `SearchAction`) | Removed from results starting 21 November 2024. No need to delete the markup; keep the `WebSite` site-name markup. [source](https://developers.google.com/search/blog/2024/10/sitelinks-search-box) |
| Course info, Estimated salary, Learning video, Vehicle listing, ClaimReview | Phase-out announced 12 June 2025; removed from Search results, Search Console reports and the Rich Results Test from 9 September 2025. ClaimReview is still used by the Fact Check Explorer tool. [source](https://developers.google.com/search/blog/2025/06/simplifying-search-results) [source](https://developers.google.com/search/docs/appearance/structured-data/factcheck) |
| SpecialAnnouncement | Deprecated from 31 July 2025; documentation removed 9 September 2025. [source](https://developers.google.com/search/updates) |
| Practice problem | Deprecated 5 November 2025; no longer shown and documentation removed 6 January 2026. [source](https://developers.google.com/search/updates) |
| Book actions | Was on the June 2025 list, but Google removed the deprecation banner in November 2025 because the markup is still used. Still supported. [source](https://developers.google.com/search/updates) |
| Anything not in the current Search gallery | Assume no Google display; confirm before promising a feature. |

How to handle existing deprecated markup: leave it if it is accurate (Google says unsupported markup does not cause problems, and other consumers such as Bing and AI systems may read it), mark it Low severity in audits, and never promise a visual feature from it.

---

## 3. The @id graph

Write one `@graph` (a list of connected items) per page in which each entity has a stable `@id`: a URL plus a fragment such as `#organization`. Other items point to that id instead of repeating everything. This tells parsers that the author on page A and the author on page B are the same person.

Conventions:
- `https://example.com/#organization`, `https://example.com/#website`, `https://example.com/authors/<author-slug>/#person`.
- Page-level nodes: `https://example.com/<page-path>/#webpage`, `#article`, `#breadcrumb`, `#primaryimage`.
- Keep `@id` values identical on every page. They are identifiers, not links, but using real URLs keeps them unique.
- `WebPage.isPartOf` -> WebSite; `WebSite.publisher` -> Organization; `Article.mainEntityOfPage` -> WebPage; `Article.author` -> Person; `Article.publisher` -> Organization; `WebPage.breadcrumb` -> BreadcrumbList.
- Put the full Organization node on the home page (Google only needs it once). On other pages, either repeat a short Organization node with the same `@id` and `name`, or reference the `@id`. Repeating name and URL is the safer choice (rule of thumb), because tools test one page at a time.

## 4. sameAs and entity identity

`sameAs` lists URLs that clearly identify the same entity: a Wikidata item, a Wikipedia article, official social profiles (LinkedIn, X, YouTube, Instagram, GitHub), Crunchbase, ORCID for researchers, the Google Business Profile URL for local businesses.

Rules: only profiles you control or that are about exactly this entity; absolute https URLs; never a search result page or a page that merely mentions you. For people, add `knowsAbout`, `jobTitle`, `worksFor`, `alumniOf`, `hasCredential` only when true and visible on the author page. Consistent name, logo and description across these profiles helps search engines and AI systems match them up (rule of thumb).

---

## 5. Copy-ready templates

How to use them:
1. Copy the block.
2. Replace `example.com` with your domain and every `{{PLACEHOLDER}}` with your real, visible information.
3. Delete any line you cannot fill truthfully. Never leave a placeholder or an empty string in production.
4. Validate (Section 7) before publishing.

All templates below parse as valid JSON and use only schema.org properties.

### 5.1 Site-wide graph (home page)

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://example.com/#organization",
      "name": "{{ORGANIZATION_NAME}}",
      "url": "https://example.com/",
      "logo": {
        "@type": "ImageObject",
        "url": "https://example.com/{{LOGO_FILE}}.png"
      },
      "description": "{{ONE_SENTENCE_DESCRIPTION_MATCHING_ABOUT_PAGE}}",
      "email": "{{PUBLIC_CONTACT_EMAIL}}",
      "telephone": "{{PHONE_WITH_COUNTRY_CODE}}",
      "sameAs": [
        "{{OFFICIAL_LINKEDIN_URL}}",
        "{{OFFICIAL_YOUTUBE_URL}}",
        "{{WIKIDATA_URL_IF_ONE_EXISTS}}"
      ],
      "contactPoint": {
        "@type": "ContactPoint",
        "contactType": "customer support",
        "email": "{{SUPPORT_EMAIL}}"
      }
    },
    {
      "@type": "WebSite",
      "@id": "https://example.com/#website",
      "url": "https://example.com/",
      "name": "{{SITE_NAME}}",
      "alternateName": "{{SHORT_NAME_OR_ACRONYM}}",
      "publisher": { "@id": "https://example.com/#organization" },
      "inLanguage": "{{LANGUAGE_CODE_E_G_en}}"
    }
  ]
}
```

Use `OnlineStore` instead of `Organization` for an online shop, or the right `LocalBusiness` subtype for a business with a storefront. [source](https://developers.google.com/search/docs/appearance/structured-data/organization)

### 5.2 Article page with author and breadcrumb

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "WebPage",
      "@id": "https://example.com/{{PAGE_PATH}}/#webpage",
      "url": "https://example.com/{{PAGE_PATH}}/",
      "name": "{{PAGE_TITLE_AS_SHOWN}}",
      "isPartOf": { "@id": "https://example.com/#website" },
      "breadcrumb": { "@id": "https://example.com/{{PAGE_PATH}}/#breadcrumb" },
      "primaryImageOfPage": { "@id": "https://example.com/{{PAGE_PATH}}/#primaryimage" }
    },
    {
      "@type": "ImageObject",
      "@id": "https://example.com/{{PAGE_PATH}}/#primaryimage",
      "url": "https://example.com/{{IMAGE_FILE}}.jpg"
    },
    {
      "@type": "BlogPosting",
      "@id": "https://example.com/{{PAGE_PATH}}/#article",
      "headline": "{{HEADLINE_AS_SHOWN_ON_PAGE}}",
      "description": "{{SHORT_SUMMARY}}",
      "image": { "@id": "https://example.com/{{PAGE_PATH}}/#primaryimage" },
      "datePublished": "{{YYYY-MM-DDTHH:MM:SS+00:00}}",
      "dateModified": "{{YYYY-MM-DDTHH:MM:SS+00:00}}",
      "author": { "@id": "https://example.com/authors/{{AUTHOR_SLUG}}/#person" },
      "publisher": { "@id": "https://example.com/#organization" },
      "mainEntityOfPage": { "@id": "https://example.com/{{PAGE_PATH}}/#webpage" },
      "inLanguage": "{{LANGUAGE_CODE}}"
    },
    {
      "@type": "Person",
      "@id": "https://example.com/authors/{{AUTHOR_SLUG}}/#person",
      "name": "{{AUTHOR_FULL_NAME}}",
      "url": "https://example.com/authors/{{AUTHOR_SLUG}}/",
      "jobTitle": "{{AUTHOR_REAL_JOB_TITLE}}",
      "worksFor": { "@id": "https://example.com/#organization" },
      "sameAs": ["{{AUTHOR_LINKEDIN_OR_OTHER_PROFILE_URL}}"]
    },
    {
      "@type": "BreadcrumbList",
      "@id": "https://example.com/{{PAGE_PATH}}/#breadcrumb",
      "itemListElement": [
        { "@type": "ListItem", "position": 1, "name": "Home", "item": "https://example.com/" },
        { "@type": "ListItem", "position": 2, "name": "{{SECTION_NAME}}", "item": "https://example.com/{{SECTION_PATH}}/" },
        { "@type": "ListItem", "position": 3, "name": "{{PAGE_TITLE_SHORT}}" }
      ]
    }
  ]
}
```

Use `NewsArticle` for news, `BlogPosting` for blog posts, `Article` otherwise. On the author page, use a `ProfilePage` whose `mainEntity` is the same Person `@id`. For an expert reviewer (useful on health, money or legal topics), add `reviewedBy` on the WebPage pointing to another Person.

### 5.3 Product with offer, shipping, returns and rating

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "@id": "https://example.com/{{PRODUCT_PATH}}/#product",
  "name": "{{PRODUCT_NAME}}",
  "image": [
    "https://example.com/{{IMAGE_1x1}}.jpg",
    "https://example.com/{{IMAGE_4x3}}.jpg",
    "https://example.com/{{IMAGE_16x9}}.jpg"
  ],
  "description": "{{VISIBLE_PRODUCT_DESCRIPTION}}",
  "sku": "{{SKU}}",
  "gtin13": "{{GTIN13_FROM_PACKAGING_OR_DELETE}}",
  "brand": { "@type": "Brand", "name": "{{BRAND_NAME}}" },
  "offers": {
    "@type": "Offer",
    "url": "https://example.com/{{PRODUCT_PATH}}/",
    "price": "{{PRICE_E_G_49.00}}",
    "priceCurrency": "{{ISO_4217_CURRENCY_E_G_USD}}",
    "availability": "https://schema.org/InStock",
    "itemCondition": "https://schema.org/NewCondition",
    "shippingDetails": {
      "@type": "OfferShippingDetails",
      "shippingRate": { "@type": "MonetaryAmount", "value": "{{SHIPPING_COST}}", "currency": "{{ISO_4217_CURRENCY}}" },
      "shippingDestination": { "@type": "DefinedRegion", "addressCountry": "{{TWO_LETTER_COUNTRY_CODE}}" },
      "deliveryTime": {
        "@type": "ShippingDeliveryTime",
        "handlingTime": { "@type": "QuantitativeValue", "minValue": "{{MIN_HANDLING_DAYS}}", "maxValue": "{{MAX_HANDLING_DAYS}}", "unitCode": "DAY" },
        "transitTime": { "@type": "QuantitativeValue", "minValue": "{{MIN_TRANSIT_DAYS}}", "maxValue": "{{MAX_TRANSIT_DAYS}}", "unitCode": "DAY" }
      }
    },
    "hasMerchantReturnPolicy": {
      "@type": "MerchantReturnPolicy",
      "applicableCountry": "{{TWO_LETTER_COUNTRY_CODE}}",
      "returnPolicyCategory": "https://schema.org/MerchantReturnFiniteReturnWindow",
      "merchantReturnDays": "{{NUMBER_OF_DAYS}}",
      "returnMethod": "https://schema.org/ReturnByMail",
      "returnFees": "https://schema.org/FreeReturn"
    }
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "{{AVERAGE_FROM_VISIBLE_REVIEWS}}",
    "reviewCount": "{{NUMBER_OF_VISIBLE_REVIEWS}}"
  }
}
```

Notes:
- Replace numeric placeholders with plain numbers (for example `"minValue": 0`), not quoted text.
- Merchant listings need a price greater than zero; product snippets accept 0. [source](https://developers.google.com/search/docs/appearance/structured-data/merchant-listing)
- When you add `shippingDetails`, Google requires `shippingRate`, `shippingDestination` and `deliveryTime` for it to count. [source](https://developers.google.com/search/docs/appearance/structured-data/merchant-listing)
- Return policy needs `applicableCountry` and `returnPolicyCategory`, plus `merchantReturnDays` for a finite window. You can instead set one store-wide policy on your `Organization` or `OnlineStore`. [source](https://developers.google.com/search/docs/appearance/structured-data/return-policy)
- Use `AggregateOffer` (`lowPrice`, `priceCurrency` required; `highPrice`, `offerCount`) for pages listing several sellers. Product variants (sizes, colours) can use `ProductGroup` with `hasVariant` and `variesBy`.
- Delete `aggregateRating` if there are no real reviews shown on the page.

### 5.4 LocalBusiness

```json
{
  "@context": "https://schema.org",
  "@type": "{{MOST_SPECIFIC_SUBTYPE_E_G_Dentist}}",
  "@id": "https://example.com/{{LOCATION_PATH}}/#business",
  "name": "{{BUSINESS_NAME_EXACTLY_AS_ON_GOOGLE_BUSINESS_PROFILE}}",
  "url": "https://example.com/{{LOCATION_PATH}}/",
  "image": "https://example.com/{{STOREFRONT_PHOTO}}.jpg",
  "telephone": "{{PHONE_WITH_COUNTRY_CODE}}",
  "priceRange": "{{PRICE_RANGE_E_G_$$}}",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "{{STREET_AND_NUMBER}}",
    "addressLocality": "{{CITY}}",
    "addressRegion": "{{STATE_OR_REGION}}",
    "postalCode": "{{POSTAL_CODE}}",
    "addressCountry": "{{TWO_LETTER_COUNTRY_CODE}}"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": "{{LATITUDE_5_DECIMALS}}",
    "longitude": "{{LONGITUDE_5_DECIMALS}}"
  },
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "{{HH:MM}}",
      "closes": "{{HH:MM}}"
    }
  ],
  "parentOrganization": { "@id": "https://example.com/#organization" },
  "sameAs": ["{{GOOGLE_BUSINESS_PROFILE_OR_MAPS_URL}}"]
}
```

Use the most specific subtype (`Restaurant`, `Plumber`, `LegalService`, `MedicalClinic`). One location per page. Closed all day: `"opens": "00:00", "closes": "00:00"`; open 24 hours: `"00:00"` to `"23:59"`. Latitude and longitude need at least 5 decimal places; write them as numbers (remove the quotes around the placeholders in the template). [source](https://developers.google.com/search/docs/appearance/structured-data/local-business)

### 5.5 VideoObject

```json
{
  "@context": "https://schema.org",
  "@type": "VideoObject",
  "name": "{{UNIQUE_VIDEO_TITLE}}",
  "description": "{{WHAT_THE_VIDEO_SHOWS}}",
  "thumbnailUrl": ["https://example.com/{{THUMBNAIL}}.jpg"],
  "uploadDate": "{{YYYY-MM-DDTHH:MM:SS+00:00}}",
  "duration": "{{ISO_8601_DURATION_E_G_PT2M14S}}",
  "contentUrl": "https://example.com/{{VIDEO_FILE}}.mp4",
  "embedUrl": "{{PLAYER_EMBED_URL}}",
  "creator": { "@type": "Organization", "name": "{{CREATOR_NAME}}", "url": "https://example.com/" },
  "hasPart": [
    {
      "@type": "Clip",
      "name": "{{CHAPTER_TITLE}}",
      "startOffset": "{{START_SECONDS}}",
      "endOffset": "{{END_SECONDS}}",
      "url": "https://example.com/{{VIDEO_PAGE_PATH}}/?t={{START_SECONDS}}"
    }
  ]
}
```

Add it only on a page where people can actually watch the video. `Clip` needs `name`, `startOffset` (seconds, as a number: remove the quotes around the placeholder) and `url`. [source](https://developers.google.com/search/docs/appearance/structured-data/video)

### 5.6 SoftwareApplication

```json
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "{{APP_NAME}}",
  "operatingSystem": "{{E_G_Windows, macOS}}",
  "applicationCategory": "{{E_G_BusinessApplication}}",
  "offers": { "@type": "Offer", "price": "{{PRICE_OR_0}}", "priceCurrency": "{{ISO_4217_CURRENCY}}" },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "{{AVERAGE_FROM_REAL_REVIEWS}}",
    "ratingCount": "{{NUMBER_OF_RATINGS}}"
  }
}
```

Without a real `aggregateRating` or `review`, this type is not eligible for the rich result. [source](https://developers.google.com/search/docs/appearance/structured-data/software-app)

### 5.7 Event (physical location)

```json
{
  "@context": "https://schema.org",
  "@type": "Event",
  "name": "{{EVENT_NAME}}",
  "description": "{{EVENT_DESCRIPTION}}",
  "image": ["https://example.com/{{EVENT_IMAGE}}.jpg"],
  "startDate": "{{YYYY-MM-DDTHH:MM:SS-05:00}}",
  "endDate": "{{YYYY-MM-DDTHH:MM:SS-05:00}}",
  "eventStatus": "https://schema.org/EventScheduled",
  "location": {
    "@type": "Place",
    "name": "{{VENUE_NAME}}",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "{{STREET}}",
      "addressLocality": "{{CITY}}",
      "addressRegion": "{{REGION}}",
      "postalCode": "{{POSTAL_CODE}}",
      "addressCountry": "{{TWO_LETTER_COUNTRY_CODE}}"
    }
  },
  "organizer": { "@type": "Organization", "name": "{{ORGANIZER_NAME}}", "url": "https://example.com/" },
  "offers": {
    "@type": "Offer",
    "url": "https://example.com/{{TICKETS_PATH}}/",
    "price": "{{TICKET_PRICE}}",
    "priceCurrency": "{{ISO_4217_CURRENCY}}",
    "availability": "https://schema.org/InStock",
    "validFrom": "{{YYYY-MM-DDTHH:MM:SS-05:00}}"
  }
}
```

Replace `-05:00` with your event's time-zone offset. Google requires the event to be open to the public and held at a physical place; online-only events are not eligible. [source](https://developers.google.com/search/docs/appearance/structured-data/event)

### 5.8 Dataset and FAQPage (short forms)

Dataset (Dataset Search only): required `name` and `description` (50 to 5,000 characters); useful additions `url`, `license`, `creator`, `distribution` (`DataDownload` with `encodingFormat` and `contentUrl`), `temporalCoverage`, `spatialCoverage`.

FAQPage (only if the questions and answers are visible on the page; no Google display since May 2026):

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "{{QUESTION_AS_SHOWN}}",
      "acceptedAnswer": { "@type": "Answer", "text": "{{ANSWER_AS_SHOWN}}" }
    }
  ]
}
```

---

## 6. Adding the markup, step by step

### 6.1 Next.js (App Router)

Next.js recommends rendering JSON-LD as a native `<script>` tag inside `layout.js`/`layout.tsx` or `page.js`/`page.tsx`. [source](https://nextjs.org/docs/app/guides/json-ld)

1. Create `lib/schema.ts` with a function that returns your shared Organization and WebSite nodes (Section 5.1) so every page reuses the same `@id`s.
2. In the page file (for example `app/blog/[slug]/page.tsx`), load the same data you use to render the page (CMS record, product record).
3. Build the graph object from that data and render it:
   ```tsx
   export default async function Page({ params }) {
     const { slug } = await params;
     const post = await getPost(slug); // same data that renders the page
     const jsonLd = {
       "@context": "https://schema.org",
       "@graph": [
         /* WebPage, BlogPosting, Person, BreadcrumbList nodes built from `post` */
       ],
     };
     return (
       <article>
         <script
           type="application/ld+json"
           dangerouslySetInnerHTML={{ __html: JSON.stringify(jsonLd).replace(/</g, "\\u003c") }}
         />
         {/* visible page content */}
       </article>
     );
   }
   ```
4. Keep the `.replace(/</g, "\\u003c")`. It stops a `</script>` sequence inside your content from breaking out of the tag (a cross-site scripting risk). [source](https://nextjs.org/docs/app/guides/json-ld)
5. Use a plain `<script>`, not `next/script` (that component is for executable JavaScript), and do not use `next/head` in the App Router. Keep schema out of client-only code (`"use client"` plus `useEffect`).
6. Optional: type your objects with the `schema-dts` package so mistakes show up in your editor.
7. Run `next build && next start`, open the page, choose View Page Source, and search for `application/ld+json` to confirm it is in the server HTML.

Pages Router: place the same `<script>` inside `next/head`. Single-page apps (Vite, Create React App): prerender or server-render; otherwise only JavaScript-running crawlers see the markup.

### 6.2 Plain HTML (any static site or hand-built page)

1. Open the page's HTML file in a text editor.
2. Paste the filled-in template inside a script tag, usually just before `</head>`:
   ```html
   <script type="application/ld+json">
   { "@context": "https://schema.org", "@type": "Organization", "name": "{{ORGANIZATION_NAME}}", "url": "https://example.com/" }
   </script>
   ```
3. Use straight quotes (`"`), not curly quotes from a word processor.
4. Save, upload, and view the live page source to confirm it is there.
5. For Hugo, Jekyll, Eleventy or Astro, build the block in a layout partial from front matter (`title`, `date`, `lastmod`, `author`, `image`) and output it with the generator's JSON function (for example `jsonify` in Hugo or Jekyll) so quotes are escaped.

### 6.3 WordPress

Most SEO plugins already output a linked graph (Organization or Person, WebSite, WebPage, Article, BreadcrumbList). Configure the plugin first instead of pasting duplicate code.

Yoast SEO:
1. Go to Yoast SEO > Settings > Site representation.
2. Choose Organization (or Person), enter the organization name, upload a logo (at least 112x112 px), and add profile URLs under Other profiles. Click Save changes. [source](https://yoast.com/help/yoast-seo-settings-site-representation/)
3. For extra types, a developer can add pieces with the `wpseo_schema_graph_pieces` filter or change the whole graph with `wpseo_schema_graph`, referencing Yoast's existing `@id`s. [source](https://developer.yoast.com/features/schema/api/)

Rank Math:
1. Go to Rank Math SEO > Titles & Meta > Local SEO, choose Person or Organization, and fill in name, logo and URL. [source](https://rankmath.com/kb/organization-schema/)
2. Add social profile URLs under Titles & Meta > Social Meta.
3. For a single post or page, open the Rank Math panel in the editor and use the Schema tab to pick or edit the schema type. Some options (for example importing custom JSON-LD) depend on the plan you have; check your version.

WooCommerce outputs Product markup; check it includes `shippingDetails` and a return policy, or set them at store level. Finally, audit for duplicates: theme plus plugin plus page builder often each output an Organization or Article.

---

## 7. Validation workflow

1. **Rich Results Test** (search.google.com/test/rich-results): enter the live URL, click Test URL, and read which Google features the page is eligible for, with errors and warnings. Prefer testing by URL over pasting code, because pasted code has JavaScript limits. [source](https://developers.google.com/search/docs/appearance/structured-data/generate-structured-data-with-javascript)
2. **Schema Markup Validator** (validator.schema.org): checks general schema.org validity for any type, including types Google has no feature for (FAQPage, HowTo).
3. **Search Console enhancement reports** (left menu, under Shopping or Enhancements: Product snippets, Merchant listings, Breadcrumbs, Videos, Events, Review snippets and so on): site-wide errors over time. After deploying a fix, open the issue and click Validate fix.
4. **URL Inspection**: paste the URL into the top bar of Search Console, click Test live URL, then View tested page > HTML to confirm Googlebot received the JSON-LD.
5. **Quick local check**: `curl -s https://example.com/page/ | grep -c 'application/ld+json'` counts blocks in the raw HTML (no JavaScript). Then paste each block into a JSON parser (or the validator) to catch syntax errors.

---

## 8. Audit checklist

| # | Check | How to verify | Pass | Fail fix | Severity |
|---|---|---|---|---|---|
| S1 | JSON-LD parses | Validator or `JSON.parse` on each block | No syntax errors | Fix trailing commas, unescaped quotes, curly quotes | Critical |
| S2 | Markup present in server HTML | `curl` raw HTML, compare to rendered | Same blocks in both | Move schema to server rendering or static generation | High |
| S3 | Markup matches visible content | Compare price, rating, author, dates, Q&A to page | All match | Generate schema from the same data source | Critical |
| S4 | Required properties for targeted feature | Rich Results Test | No errors | Add missing fields (`offers.price`, `image`, `startDate`, etc.) | High |
| S5 | No fake or self-serving reviews | Check source of ratings; LocalBusiness/Organization stars | Ratings from real visible reviews; none on own business | Remove `aggregateRating` from own-business markup | Critical |
| S6 | Organization defined once with logo and sameAs | Home page source | Single node, stable `@id`, valid logo URL | Consolidate duplicates | Medium |
| S7 | Entities linked by `@id` | Inspect graph | Article author/publisher reference `@id`s | Introduce `@graph` and stable ids | Medium |
| S8 | Article dates in ISO 8601 with timezone; `dateModified` changes only on real edits | Source | Valid and honest | Fix format; stop auto-bumping dates | Medium |
| S9 | Author is a Person with a real author page | Follow `author.url` | Page exists, bio, sameAs | Build author pages (E-E-A-T) | High for YMYL, else Medium |
| S10 | BreadcrumbList matches visible breadcrumb and URL hierarchy | Compare | Matches | Regenerate from routing | Low |
| S11 | Deprecated types used for display expectations | Look for FAQPage, HowTo, SpecialAnnouncement, ClaimReview, practice problem | Kept only when accurate; no promised features | Reset expectations; keep or remove | Low |
| S12 | Duplicate conflicting blocks | Count types per page | One node per entity | Disable overlapping plugin/theme output | Medium |
| S13 | Absolute, crawlable URLs in `url`, `image`, `logo` | Fetch each | HTTP 200, not blocked by robots.txt | Fix paths, unblock images | Medium |
| S14 | Search Console enhancement reports clean | Search Console | No unresolved errors | Fix and "Validate fix" | High |
| S15 | Correct type for page purpose | Review | `Product` on product pages, not on category pages; `QAPage` only for user Q&A; `Event` only for physical events | Change type | Medium |

YMYL means "Your Money or Your Life": topics such as health, finance, legal or safety, where wrong information can hurt people.

### 8.1 How to fix, step by step (Critical and High checks)

**S1 JSON-LD does not parse (Critical)**
1. Copy each `<script type="application/ld+json">` block from View Page Source.
2. Paste it into validator.schema.org (Code snippet tab). It shows the line with the error.
3. Common causes: a comma after the last item in a list, curly quotes, an unescaped `"` inside text (write `\"`), a line break inside a string.
4. Fix the source (template, plugin field or CMS field), not just the live HTML.
5. Re-test the live URL in the Rich Results Test.

**S2 Markup missing from server HTML (High)**
1. Run `curl -s URL | grep -c 'application/ld+json'`. If it returns 0 but the browser's Elements panel shows the block, it is injected by JavaScript.
2. Move the code to the server: a Server Component in Next.js (Section 6.1), a theme template or SEO plugin in WordPress, or a static `<script>` tag (Section 6.2).
3. If using Google Tag Manager, replace it with server output; Tag Manager copies can drift from the page.
4. Re-run the `curl` check, then URL Inspection > Test live URL.

**S3 Markup does not match the page (Critical)**
1. List every value in the markup (price, currency, availability, rating, review count, author, dates, Q&A text).
2. Compare each with what a visitor sees on the page.
3. Change the code so the markup is built from the same data that fills the page (same database field, same product API), not typed by hand.
4. Where a value is not shown on the page, either show it or delete it from the markup.
5. Re-test and spot-check again after the next price or content change.

**S4 Required properties missing (High)**
1. Run the Rich Results Test on the URL; note each error labeled as missing a required field.
2. Open the feature's Google page (for example the Product, Event or Video page in the Search gallery) and read the "Required properties" table.
3. Add each missing property with real data. If you do not have it (for example no reviews for SoftwareApplication), the page is not eligible; do not invent it.
4. Re-test, then click Validate fix in the matching Search Console report.

**S5 Fake or self-serving reviews (Critical)**
1. Find every `aggregateRating` and `review` in the markup.
2. For each, ask: are these real reviews shown on this page, from customers, with any incentive disclosed?
3. Remove ratings on your own `Organization` or `LocalBusiness` pages if you collect them yourself (for example a testimonials widget); Google says these are not eligible for stars.
4. Remove any rating that is not backed by visible reviews, or that came from paid or undisclosed incentivized reviews.
5. Keep genuine product reviews, generated from your review system's live numbers.

**S9 No real author page (High for YMYL)**
1. Create one page per author at a stable URL (for example `/authors/<name>/`) with a photo, a short bio, relevant experience or qualifications, and links to profiles.
2. Mark it up as `ProfilePage` with `mainEntity` pointing to the Person `@id`.
3. In each article's markup, set `author` to that Person `@id`, and add `author.url` to the author page.
4. Show a visible byline linking to the author page.

**S14 Search Console enhancement errors (High)**
1. In Search Console, open each report under Shopping or Enhancements and click the error row to see example URLs.
2. Fix the shared cause in the template (usually one template produces all the errors).
3. Test one example URL in the Rich Results Test.
4. Back in the report, click Validate fix. Google re-checks the affected pages over the following days or weeks.

---

## 9. Worked example (report format)

**Finding S5 (Critical): Review stars on the company's own LocalBusiness markup come from a testimonials widget.**

- Evidence: `https://example.com/` contains a `Plumber` node with `"aggregateRating": {"ratingValue": "4.9", "reviewCount": "212"}`. The page shows six hand-picked testimonials; no review list or source for 212 reviews is visible. (Values here are illustrative of how to record evidence; record the real ones you find.)
- Why it matters: Google says businesses that control their own reviews are not eligible for stars, and markup that does not match the page can lead to a manual action that removes all rich results for the site.
- Fix: Delete the `aggregateRating` block from the `Plumber` node in the theme template. Keep the testimonials as normal page content. If the business wants stars in Google, collect reviews on its Google Business Profile instead.
- How to verify: View Page Source and search for `aggregateRating` (expect 0 matches on that page); run the Rich Results Test on the live URL (no Review snippet errors); check Search Console > Security & Manual actions > Manual actions shows no issues.

---

## 10. Common errors

- `Missing field "image"` / `"price"`: required properties absent. An out-of-stock product should keep its price and set `availability` to `https://schema.org/OutOfStock`.
- `Invalid value in field "availability"`: use full schema.org URLs (`https://schema.org/InStock`).
- Dates like `12/01/2026`: use ISO 8601 (`2026-12-01`, or with time and offset `2026-12-01T09:00:00+00:00`).
- `ratingValue` outside the `bestRating`/`worstRating` range (default 1 to 5), or a `reviewCount` of 0.
- Product markup on category or listing pages (use `CollectionPage` or `ItemList` instead).
- `author` as a plain string, or the company name for a personal article; use a Person with `name` and `url`. Do not put job titles or "Posted by" in `author.name`.
- Shipping details missing `deliveryTime`, or a return policy missing `applicableCountry`.
- Online-only events marked up as `Event` and expected to show in Google.
- Multiple Organization nodes with different names or logos from theme and plugin.
- JSON-LD injected only by client-side JavaScript, so crawlers that do not run JavaScript see nothing.
- Templates copied without replacing placeholders (`{{...}}`, `example.com`, sample phone numbers).
- HTML inside `text` fields that is not on the page, or a `</script>` sequence that breaks the block.

---

## Sources (checked 2026-12-12)

- Google Search gallery: https://developers.google.com/search/docs/appearance/structured-data/search-gallery
- Google documentation updates log (FAQ, practice problem, special announcement, book actions, breadcrumb, event, video dates): https://developers.google.com/search/updates
- Structured data general guidelines: https://developers.google.com/search/docs/appearance/structured-data/sd-policies
- JavaScript-generated structured data: https://developers.google.com/search/docs/appearance/structured-data/generate-structured-data-with-javascript
- HowTo and FAQ changes (August and September 2023): https://developers.google.com/search/blog/2023/08/howto-faq-changes
- Sitelinks search box retirement: https://developers.google.com/search/blog/2024/10/sitelinks-search-box
- Simplifying the search results page (June 2025 phase-outs): https://developers.google.com/search/blog/2025/06/simplifying-search-results
- Fact check (ClaimReview): https://developers.google.com/search/docs/appearance/structured-data/factcheck
- Organization: https://developers.google.com/search/docs/appearance/structured-data/organization
- Site names (WebSite): https://developers.google.com/search/docs/appearance/site-names
- Article: https://developers.google.com/search/docs/appearance/structured-data/article
- Breadcrumb: https://developers.google.com/search/docs/appearance/structured-data/breadcrumb
- Product snippet: https://developers.google.com/search/docs/appearance/structured-data/product-snippet
- Merchant listing: https://developers.google.com/search/docs/appearance/structured-data/merchant-listing
- Return policy: https://developers.google.com/search/docs/appearance/structured-data/return-policy
- Review snippet: https://developers.google.com/search/docs/appearance/structured-data/review-snippet
- Local business: https://developers.google.com/search/docs/appearance/structured-data/local-business
- Video: https://developers.google.com/search/docs/appearance/structured-data/video
- Software app: https://developers.google.com/search/docs/appearance/structured-data/software-app
- Event: https://developers.google.com/search/docs/appearance/structured-data/event
- Dataset: https://developers.google.com/search/docs/appearance/structured-data/dataset
- Rich Results Test: https://search.google.com/test/rich-results
- Schema Markup Validator: https://validator.schema.org/
- schema.org vocabulary: https://schema.org/
- Next.js JSON-LD guide: https://nextjs.org/docs/app/guides/json-ld
- Yoast Site representation: https://yoast.com/help/yoast-seo-settings-site-representation/
- Yoast Schema API: https://developer.yoast.com/features/schema/api/
- Rank Math Organization schema: https://rankmath.com/kb/organization-schema/
