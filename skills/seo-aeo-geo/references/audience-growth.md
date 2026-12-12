# Audience Growth: From Search Visibility to a Real Audience

Rankings and AI citations are only useful if they turn into people who come back,
subscribe, buy, or recommend you. This file covers the work around the page:
finding out who the audience is and where they spend attention, spotting demand
early, distributing and repurposing content, capturing email, earning mentions
and links, and measuring all of it with free tools.

Use it after the technical and content foundations are sound (see
[technical-seo.md](technical-seo.md) and [on-page-content.md](on-page-content.md)),
or alongside them when the site already gets some traffic.

A few terms used below: **Search Console (GSC)** is Google's free tool showing
how your site appears in Google Search; **GA4** (Google Analytics 4) shows what
visitors do once they arrive; **Bing Webmaster Tools** is Microsoft's version
of Search Console, covering Bing and Copilot.
**CTR** (click-through rate) is clicks divided by impressions (times shown).
**Rule of thumb** marks a practical habit, not an official rule or guarantee.

Facts were checked against official help pages on 2026-12-12. Tools change
often; if a menu label differs, search the tool's help center for the report.

---

## 1. Audience research

Goal: a short, evidence-based picture of who you serve, what they struggle with,
the exact words they use, and where they already gather.

### 1.1 Define the audience question

Start from one of these angles, whichever you can actually observe:

| Angle | Example | Best for |
|---|---|---|
| Job role | "Bookkeepers at small firms" | B2B |
| Interest | "Home espresso" | Consumer |
| Search behavior | "People searching 'best CRM for freelancers'" | Bottom-of-funnel intent |
| Competitor following | "People who follow competitor X" | Competitive positioning |
| Media habit | "Readers of a specific trade newsletter" | PR and partnerships |

Write the audience in one sentence: who they are, what they are trying to get
done, and what is in the way.

### 1.2 Map where their attention goes

For each channel type, list 3–10 concrete places and note size, activity, and
fit. Prefer places where the audience talks, not just where it scrolls.

- Communities: subreddits, niche forums, Discord, Slack and Facebook groups,
  Q&A sites. Check posting frequency and self-promotion rules.
- YouTube channels they watch, and the comments under top niche videos.
- Podcasts, publications and newsletters they follow; social accounts whose
  followers overlap with yours.
- Review sites and marketplaces: G2, Capterra, Trustpilot, Amazon, app
  stores, Google reviews for local businesses.

Channel evaluation checklist (score each place 1–5):
1. Audience fit: are these the people you serve?
2. Activity: new posts and replies in the past week?
3. Openness: are links or expert answers allowed and welcomed?
4. Search and AI footprint: do threads from this place show up in Google
   results or get cited by AI answer engines? Check by searching a few of
   your audience's questions and noting which sites appear.
5. Effort to participate well.

### 1.3 Mine pain points and language

Collect raw quotes, not paraphrases. For each, note the source and date.

- Search communities for "how do I", "is it worth", "vs", "alternative to",
  "frustrated", "recommend"; read the top-voted questions and thanked replies.
- Read one- to three-star competitor reviews: they show unmet needs.
- Note self-descriptions ("solo founder", "first-time landlord"); they make
  good headings and ad copy.

Sort quotes into a simple grid:

| Theme | Pain (their words) | Desired outcome | Objection or fear | Source |
|---|---|---|---|---|

While sorting, ask: what facts would settle their decision (logic), what
are they anxious or excited about (emotion), and who do they already trust
(credibility)?

### 1.4 Build light personas

Two or three personas are enough. Each fits on half a page:

```
Name / label:              Situation and goal:
Top 3 pains (quoted):      Words they use (and never use):
Where they look for answers (search, communities, AI assistants, people):
What makes them trust a source / leave:
Content for each stage (aware / considering / deciding):
```

Do not invent demographics you have no evidence for. Mark guesses as guesses.

### 1.5 Competitive landscape

List 3–5 competitors who reach the same audience (they may not be business
competitors; a popular blog or channel can own the attention). For each:
which channels they win in, which topics and formats get engagement, and what
they ignore. Gaps in the ignored column are your openings.

### 1.6 Audience research worksheet (about 2 hours, copy and fill in)

Work through the rows in order. Paste real text, with a link and the date, into
the "What to copy" column. Do not summarize yet; summarizing comes in step C.

**Step A: collect (90 minutes)**

| # | Where to look | How to search | What to copy | Stop when |
|---|---|---|---|---|
| 1 | Your own inbox, chat, sales calls, support tickets | Search for "?" and "how" | Exact questions customers asked, word for word | 20 questions |
| 2 | Search Console, Performance, Queries tab (last 3 months) | Sort by Impressions | Queries with many impressions and few clicks | 20 queries |
| 3 | Search Console Insights report, "Queries leading to your site" | Look at "trending up" | Rising queries and query groups | 10 items |
| 4 | Google results for your 5 main topics | Open "People also ask" and autocomplete | The question wording Google shows | 15 questions |
| 5 | Reddit and niche forums | `site:reddit.com <topic>` in Google, or the forum's own search sorted by new | Questions and complaints with upvotes | 15 quotes |
| 6 | YouTube | Top 3 videos on your topic, sort comments by top | Objections, confusions, "I wish..." comments | 10 quotes |
| 7 | Competitor reviews (G2, Trustpilot, Google Maps, Amazon, app stores) | Filter to 1-3 stars | What disappointed people | 10 quotes |
| 8 | AI assistants (ChatGPT, Gemini, Copilot, Perplexity) | Ask 5 of the audience's questions | Which brands and sites they name and cite | 5 answers |

**Step B: tag (15 minutes)**

Give every row one tag: `pain`, `goal`, `objection`, `comparison`, `how-to`,
or `trust`. Highlight the words people repeat. Repeated words are the
headings and titles you will use.

**Step C: turn it into content (15 minutes)**

| Tag | Becomes | Example |
|---|---|---|
| how-to | A step-by-step guide or short video | "How to descale an espresso machine without vinegar" |
| comparison | A comparison page with clear criteria | "Option A vs Option B for small kitchens" |
| objection | An FAQ answer or a section on the sales page | "Is it worth it if I only make two coffees a day?" |
| pain | An explainer that names the problem in their words | "Why my espresso tastes sour (and 4 fixes)" |
| trust | Proof: case study, reviews, author bio, method page | "How we test machines" |
| goal | A hub page or lead magnet | "Home espresso starter checklist" |

Rule of thumb: if 3 or more different people asked the same thing in their own
words, it deserves its own page or section. If only one person asked, add it to
an FAQ.

Keep the worksheet; re-run Step A every quarter.

---

## 2. Trend research and intent signals

### 2.1 Free demand signals

- Google Trends (5-year and 12-month views, rising related queries), search
  autocomplete, and "People also ask" boxes for real question phrasing.
- Google Search Console: queries with rising impressions but low clicks are
  demand you already half-own. The Insights report lists top, trending-up and
  trending-down queries and pages in plain language
  [[source](https://support.google.com/webmasters/answer/16308503)].
- Reddit, YouTube and forums sorted by new (topics repeating this month),
  YouTube suggestions, and industry or regulatory news (predictable hooks).

### 2.2 Classify intent

For each topic, decide what the searcher wants and what format serves them:

| Intent | Signals in the query | Format that fits |
|---|---|---|
| Informational | how, what, why, guide | Explainer, tutorial, FAQ |
| Commercial | best, vs, review, alternative | Comparison, roundup with criteria |
| Transactional | buy, price, near me, booking | Product, pricing, local landing page |
| Navigational | brand names | Clear brand pages, help docs |

Check the current results page: if the top results are videos, lists, or tools,
a text essay is the wrong format. More detail in
[keywords-content-strategy.md](keywords-content-strategy.md).

### 2.3 Trend vs evergreen

- Trend content: fast, short, dated; link it to an evergreen hub and refresh
  or retire it later. Cover a trend only if it fits the audience and you can
  add something real.
- Evergreen content: the hub pages that keep earning traffic and citations.
  Most effort goes here.

---

## 3. Distribution and repurposing

Publishing is the start of distribution, not the end.

### 3.1 Distribution checklist for every important piece

1. Make sure search engines know about it: keep the sitemap current (Google
   reads sitemaps), use Search Console URL Inspection and "Request indexing"
   for a few priority pages, and ping IndexNow for Bing and other
   participating engines (Google does not take part in IndexNow; see 6.3).
2. Link to it from 2–5 relevant existing pages on your own site (rule of thumb).
3. Send it to the email list if it helps them; share it natively on the one
   or two social channels where the audience is (not just a pasted link).
4. Answer one or two real community questions where it genuinely helps,
   following each community's rules on links.
5. Tell anyone you quoted, cited, or featured.

### 3.2 Repurposing map

One researched piece can feed many formats:

| Source | Repurposed into |
|---|---|
| Long guide | Short video script, carousel, email series, FAQ block, slide deck |
| Original data or survey | Chart images, press pitch, social thread, quotable stats page |
| Webinar or podcast | Transcript-based article, clips, quote cards, show notes with timestamps |
| Customer questions | FAQ page, short videos, help-center articles |
| Case study | Before/after post, sales one-pager, testimonial snippets |

Adapt to each platform, keep one canonical version on your site, link back to
it, and do not publish near-duplicate pages on your own domain.

### 3.3 Video and community presence helps AI visibility

AI answer engines often cite YouTube videos, Reddit threads, review sites,
and reference sites. Being genuinely present there (helpful answers, a channel
with clear titles and descriptions, a consistent brand name) increases the
chance your brand is mentioned. Search Console now reports how a YouTube,
Instagram, TikTok or X profile added as a platform property performs in
Google's AI features
[[source](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights)].
See [geo.md](geo.md).

---

## 4. Email capture and lead magnets

Search and social reach are rented; an email list is owned.

### 4.1 Lead magnet types that work

Checklists and templates that save real time, calculators or small tools,
original data reports, short email courses (one idea per day), and example
libraries. A good magnet is specific to the page it sits on. A post about "how to price a
logo" should offer a pricing worksheet, not a generic newsletter.

### 4.2 Placement

- In-content box after the first useful section, and at the end; a matching
  content upgrade on the top 10 traffic pages (from GA4 or Search Console).
- A light exit or scroll prompt only if it does not cover content on mobile;
  intrusive interstitials hurt user experience and Google treats them as a
  negative page-experience signal.

### 4.3 Basics that matter

- Ask for as little as possible (email only); say what they get and how often.
- Follow consent rules for your region (for example GDPR in the EU, CAN-SPAM
  in the US); do not pre-tick consent boxes. This is not legal advice; check
  the rules that apply to you.
- Send a welcome sequence: deliver the magnet, introduce your best content,
  ask one question to learn what they need.
- Track signups per page so you know which content builds the list.

---

## 5. Community, PR and links

Links are a known ranking signal for Google, and being mentioned on sites that
AI tools read makes your brand more likely to appear in their answers (rule of
thumb; no AI provider publishes its exact signals).

### 5.1 Community participation

- Be useful first: answer fully in the thread; link only when your page adds
  something the answer cannot. Use one identity and disclose affiliation.
- Track threads that rank in Google or get cited by AI assistants; those are
  worth updating with better answers.

### 5.2 Digital PR

- Original data, surveys, or analysis earn the most links (rule of thumb);
  publish the method. Tools and calculators attract links for years.
- Expert commentary: answer journalist requests with specific, quotable
  answers from a real named expert; on current stories, within 24–48 hours
  (rule of thumb; news interest fades fast).

### 5.3 Link building that is safe

- Earn links from relevant sites through content, relationships, and
  resources. Avoid paid links without `rel="sponsored"` or `rel="nofollow"`,
  link schemes, private blog networks, and mass guest posting; Google's spam
  policies treat these as link spam.
- Ask politely for a link where you are mentioned without one; reclaim links
  to moved pages with 301 redirects; find sites that link to several
  competitors but not you.
- Free data sources: Search Console Links report, Bing Webmaster Tools
  backlinks, and spot checks with free tiers of commercial tools.

### 5.4 Local businesses

Other files point here for local checks. Keep this section number.

- **Google Business Profile** (the free listing in Maps and local results):
  correct categories, hours (including holidays), photos, services, regular
  updates, and a reply to every review.
- **Consistent name, address and phone (NAP)** on site, profile, directories
  and social pages, with exactly the same spelling and format.
- **Reviews**: ask every customer the same way. Google's policies forbid
  offering incentives (payment, discounts, free goods) for reviews and forbid
  selectively asking only happy customers or discouraging negative reviews
  [[source](https://support.google.com/business/answer/7400114)]. Breaking
  this can get reviews removed and the profile restricted.
- **Measure**: the profile's Performance view shows interactions such as
  calls, direction requests, website clicks, bookings and messages, and the
  searches that showed your profile
  [[source](https://support.google.com/business/answer/9918094)].
- **Local links**: chambers of commerce, sponsorships, local news, partners.
- **Local rankings vary by location**: results change with the searcher's
  position, so check from several points around the business (paid grid tools
  do this) rather than one search from your desk (rule of thumb).
- **Local landing pages**: one page per real location or service area, with
  unique content (staff, photos, directions, local FAQs), not the same text
  with the city name swapped.
- **Schema**: `LocalBusiness` (or a more specific type) with the same NAP as
  the profile; see [schema.md](schema.md).

Quick local check (10 minutes):

```
[ ] Profile verified and owned by the business; primary category = main service
[ ] Hours correct, including upcoming holidays
[ ] Phone and address identical on site, profile, and top 3 directories
[ ] At least one new photo in the last 3 months
[ ] Every review from the last 3 months has a reply
[ ] Website link on the profile goes to the right page (location page, not a 404)
[ ] LocalBusiness schema on that page matches the profile
```

---

## 6. Measuring growth with free tools

### 6.1 Google Search Console

#### Set it up (15 minutes, once)

Choose the property type first
[[source](https://support.google.com/webmasters/answer/34592)]:

| Property type | Covers | Verification | Use when |
|---|---|---|---|
| Domain (`example.com`) | All subdomains (www, shop, blog), both http and https | DNS record only | Default choice if you can edit DNS |
| URL-prefix (`https://www.example.com/`) | Only URLs starting with that exact address | HTML file, HTML tag, GA, Google Tag Manager, or DNS | You cannot edit DNS, or you want a report for one folder |

Click path for a Domain property:

1. Go to `https://search.google.com/search-console` and sign in with the
   Google account that should own the data (not a contractor's personal one).
2. Open the property selector (top left) and click **+ Add property**.
3. Choose **Domain**, type the bare domain (`example.com`, no `https://`, no
   `www`), and continue.
4. Search Console shows a TXT record value starting with
   `google-site-verification=`. Copy it.
5. In a new tab, open the DNS settings wherever your DNS is managed (domain
   registrar, host, or CDN). Add a record: Type **TXT**, Host/Name **@** (or
   blank, depending on the provider), Value: the string. Save.
6. Back in Search Console click **Verify**. If it fails, wait and try again:
   Google says a new record can take up to two or three days to start being
   served [[source](https://support.google.com/webmasters/answer/9008080)].
   Do not delete the TXT record later; removing it un-verifies you.
7. Submit the sitemap: left menu **Sitemaps**, enter the sitemap URL (often
   `sitemap.xml` or `sitemap_index.xml`), **Submit**.
8. Add teammates: **Settings**, **Users and permissions**, **Add user**
   ("Full" rather than "Owner" unless they need ownership). Data starts
   appearing within a few days.

#### What to use it for

- **Performance (Search results)**: clicks, impressions, CTR, average position
  by query, page, country, device, and search appearance. Compare periods
  (28 days vs previous 28 days, and year over year for seasonal sites).
- **Generative AI performance report**: impressions, clicks and CTR for your
  pages when they are shown in Google's AI Overviews and AI Mode
  [[source](https://support.google.com/webmasters/answer/16984139)]. It is
  listed under Performance in the left menu. This data is also included in
  the normal Performance report (Web search type), so do not add the two
  together [[source](https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports)].
  Clicks and CTR were added on 2026-12-01; before that the report showed
  impressions only
  [[source](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights)].
  It has no history before 2026, so year-over-year comparisons are not
  possible yet.
- **Insights report** (formerly the separate "Search Console Insights"): a
  plain-language overview of top and trending pages and queries, branded vs
  non-branded clicks, and a "Search generative AI features" card with query
  groups and an impression share range (shown only for groups with at least
  100 impressions) [[source](https://support.google.com/webmasters/answer/16308503)].
  Google says it is rolling out gradually, so not every property has every
  card yet.
- **Pages** (indexing status and reasons), **URL Inspection** (live test,
  request indexing), **Sitemaps**, **Core Web Vitals**, **HTTPS**, **Links**,
  and **Manual actions** / **Security issues** (check after any sudden drop).

Quick opportunity filters (rules of thumb):
- Queries at position 5–15 with high impressions: improve the page that ranks.
- Pages with high impressions and CTR well below similar pages: rewrite title
  and meta description.
- Queries you rank for with the wrong page: fix internal links and intent.

Data notes:
- Performance data covers the last **16 months**; Google's own drop-debugging
  guide says to set the range to 16 months to spot yearly patterns
  [[source](https://developers.google.com/search/docs/monitor-debug/debugging-search-traffic-drops)].
  Export monthly if you want longer history.
- The newest days are preliminary and can change; data usually arrives with a
  delay of a couple of days.
- The **Export** button in the interface gives at most **1,000 rows**
  ("representative examples"); the totals in the chart still include
  everything. For more rows use the Search Console API or the bulk export to
  BigQuery [[source](https://support.google.com/webmasters/answer/12919797)].
- Some rare queries are hidden for privacy (anonymized), so query rows never
  add up exactly to the page totals.
- If numbers look strange, check the Data anomalies page first
  [[source](https://support.google.com/webmasters/answer/6211453)].

### 6.2 GA4

- Key events (formerly called conversions): signup, purchase, lead form,
  contact click. Mark them in **Admin**, **Data display**, **Events**.
- Landing page report filtered to Organic Search: which pages bring engaged
  sessions and key events, not just visits.
- Link GA4 to Search Console
  [[source](https://support.google.com/analytics/answer/10737381)]: you need
  Editor on GA4 and verified owner on Search Console. **Admin**, under
  **Product links** click **Search Console links**, **Link**, **Choose
  accounts**, pick the property, **Confirm**, **Next**, pick the web data
  stream, **Next**, **Submit**. Then go to **Reports**, **Library**, find the
  **Search Console** collection and **Publish** it (it is unpublished by
  default). It adds query, organic traffic, and generative AI reports; data
  shows about 48 hours after Search Console collects it.
- Consent mode: in regions that need consent, data will be partial; note this
  when comparing numbers.

### 6.3 Bing Webmaster Tools and IndexNow

Setup by importing from Search Console (5 minutes)
[[source](https://blogs.bing.com/webmaster/september-2019/Import-sites-from-Search-Console-to-Bing-Webmaster-Tools)]:

1. Go to `https://www.bing.com/webmasters`, sign in, and on **My Sites**
   click **Import**.
2. Sign in with the Google account that owns the Search Console property and
   click **Allow**.
3. Tick the sites to bring over and click **Import**. Bing copies the list of
   verified sites and their sitemaps and verifies them automatically.
4. Traffic data can take up to 48 hours to appear. Bing re-checks ownership
   with Search Console from time to time; if you remove that access later,
   verify another way (meta tag or DNS record).

What to use it for:
- Search Performance, Sitemaps, URL Inspection, Site Scan, Backlinks, and
  Keyword Research; all free.
- **AI Performance** (public preview since February 2026): how often your
  pages are cited as sources in Microsoft Copilot, Bing's AI-generated
  summaries, and some partner AI experiences, with total citations, cited
  pages, and sampled "grounding queries" (the phrases the AI used to find your
  content) [[source](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview)].
  In June 2026 Bing added intent and topic grouping, a citation-share figure,
  and period comparison
  [[source](https://blogs.bing.com/search/June-2026/New-AI-Visibility-Insights-in-Bing-Webmaster-Tools-Intents-Topics-Citation-Share-Compare)].
  It counts citations, not clicks; use GA4 for visits.
- Bing data matters beyond Bing: Microsoft Copilot and some other AI products
  draw on Bing's index, so pages Bing cannot index are less likely to be cited
  there.

IndexNow [[source](https://www.indexnow.org/faq)]:
- A free way to tell participating search engines that a URL was added,
  changed, or deleted. Participants listed on indexnow.org include Bing,
  Yandex, Naver, Seznam.cz, Yep and Amazon; a submission to one is shared
  with the others.
- **Google does not use IndexNow.** Keep the XML sitemap current for Google.
- Setup: generate a key (8–128 letters, numbers or hyphens), host it as a text
  file at `https://example.com/<key>.txt`, then ping
  `https://api.indexnow.org/indexnow?url=<encoded-url>&key=<key>` or POST up
  to 10,000 URLs at once. Many CMS plugins and CDNs do this automatically.
- Only submit URLs that really changed, not the same URL many times a day.

### 6.4 Other free sources

PageSpeed Insights and the Chrome UX Report (field performance data), Google
Business Profile performance (5.4), YouTube Studio (video traffic and search
terms), and server logs (real crawler activity, including AI crawlers).

---

## 7. AI-referral traffic tracking

Traffic from AI assistants is growing but is undercounted: some apps send no
referrer, so those visits show as Direct.

### 7.1 What you can measure

- **GA4 "AI Assistant" channel.** GA4's default channel group now includes an
  AI Assistant channel for visits from recognized assistants such as ChatGPT,
  Gemini, DeepSeek, Copilot, and Grok. GA4 sets the medium to `ai-assistant`
  when the referrer is on Google's list
  [[source](https://support.google.com/analytics/answer/9756891)]. See it in
  **Reports**, **Acquisition**, **Traffic acquisition**, with the table set to
  "Session default channel group".
- **What it does not include.** Google's own AI Overviews and AI Mode count as
  **Organic Search** in GA4, not AI Assistant
  [[source](https://support.google.com/analytics/answer/9756891)]. To see
  those, use the Search Console Generative AI report (6.1).
- **Assistants not on Google's list** still land in Referral; check with the
  exploration below. Their landing pages show which content is being cited.
- **Direct traffic to deep pages.** Unexplained rises in Direct sessions
  landing on long, specific articles are often uncounted AI clicks (rule of
  thumb; it cannot be proven from GA4 alone).

#### GA4 exploration: AI referrals by landing page (10 minutes, copy-paste)

1. GA4, left menu **Explore**, click **Free form**. Name it "AI referrals";
   date range: last 90 days.
2. **Dimensions** (click +): add **Session source / medium**, **Session
   default channel group**, and **Landing page + query string**.
3. **Metrics** (click +): add **Sessions**, **Engaged sessions**,
   **Engagement rate**, **Key events**.
4. Drag **Landing page + query string** and **Session source / medium** to
   **Rows**; drag **Sessions**, **Engaged sessions**, **Key events** to
   **Values**.
5. **Filters**: drag **Session source / medium**, choose **matches regex**,
   and paste:

```
.*(chatgpt|openai|perplexity|gemini|copilot|claude|deepseek|grok|meta\.ai|mistral|you\.com).*
```

6. Click **Apply**. Sort by Sessions.

Why the `.*` at both ends: GA4 regular expressions are a **full match** and
**case-sensitive** by default, so a bare `chatgpt` would not match
`chatgpt.com / referral` [[source](https://support.google.com/analytics/answer/1034324)].
("partially matches regex", where offered, needs no `.*`). Source values
are normally lowercase. Before trusting the pattern, remove the filter once
and scan all Session source / medium values for AI tools you missed;
`copilot` may also catch unrelated tools with that name.

To compare with GA4's built-in channel: add a second tab with the same
setup but filter **Session default channel group** exactly matches
`AI Assistant`. If your regex finds clearly more sessions, the extra sources
are landing in Referral.

### 7.2 Manual visibility checks

Keep a fixed list of 10–30 questions your audience asks. Once a month, ask
them in the main assistants and note: is your brand mentioned, is your page
cited, which competitors are cited, and what sources are used. Record the
date; answers vary from run to run, so look at trends, not single results.

Pair these checks with measured data: Bing's AI Performance report and
Search Console's Generative AI report. More in [geo.md](geo.md) and
[aeo.md](aeo.md). Log template:

```
Date | Assistant | Question | Brand mentioned (y/n) | Our URL cited (URL or -) | Competitors cited | Notes
```

---

## 8. Traffic-drop diagnosis

Do not change things until you know the cause. Google lists the usual
causes: algorithm updates, technical, security or spam issues, seasonality,
site moves, and reporting glitches [[source](https://developers.google.com/search/docs/monitor-debug/debugging-search-traffic-drops)].

### 8.1 Decision tree

```
START: "Traffic dropped"
|
+-- Q1. Did Search Console clicks drop too, or only GA4 sessions?
|     +-- Only GA4 dropped --> TRACKING problem.
|     |     Check: tag still on every page? new consent banner? GA4 filter
|     |     or data stream changed? site rebuilt without the tag?
|     |     STOP here; fix tracking.
|     +-- Both dropped --> go to Q2
|
+-- Q2. Is it the same as this time last year? (set GSC range to 16 months)
|     +-- Yes, same dip last year --> SEASONAL. Confirm in Google Trends.
|     |     No fix needed; plan content ahead of the next season.
|     +-- No --> go to Q3
|
+-- Q3. Check the Data anomalies page and the Search Status Dashboard.
|     +-- Known reporting issue on those dates --> REPORTING GLITCH. Wait.
|     +-- A core or spam update rolled out around the drop date --> go to Q6
|     +-- Neither --> go to Q4
|
+-- Q4. Did IMPRESSIONS fall, or only CTR?
|     +-- Impressions steady, clicks down --> SERP CHANGE.
|     |     Search the lost queries yourself: an AI Overview, ads, videos,
|     |     or a competitor rich result now sits above you?
|     |     Fix: improve titles and snippets, target the features shown,
|     |     check the Generative AI report for those pages.
|     +-- Impressions down --> go to Q5
|
+-- Q5. Whole site, or some pages/sections? (GSC Pages tab, sort by
|       Clicks difference, compare periods)
|     +-- Whole site, sudden (one day) --> TECHNICAL or MANUAL ACTION.
|     |     Check in this order: Manual actions, Security issues,
|     |     robots.txt, noindex on templates, server errors in Crawl stats,
|     |     Page indexing report, recent deploy or migration.
|     +-- Some pages --> URL Inspection on 3 of them. Not indexed or
|     |     wrong canonical --> TECHNICAL (page level).
|     |     Indexed and fine --> go to Q6
|     +-- One country or device only --> check hreflang, mobile rendering,
|           local competitors.
|
+-- Q6. Who ranks now for the lost queries?
      +-- Fresher, deeper, or better-format pages --> CONTENT/QUALITY.
      |     Improve helpfulness across the affected section (eeat.md).
      |     After a core update, recovery often waits for later updates.
      +-- Same pages as before, you just slipped --> keep improving and
            watch 4 weeks before bigger changes (rule of thumb).
```

### 8.2 Things to compare against a baseline

Compare titles, canonicals, robots directives, status codes, schema, and
internal links on key pages with the last saved copy. Typical culprits: an
accidental `noindex`, a robots.txt block, canonicals pointing to the wrong URL,
removed content, broken redirects, or a JavaScript change that hides content
from crawlers.

### 8.3 Act by cause

- Technical breakage: fix, then use URL Inspection and "Request indexing" for
  a few key pages.
- Algorithm update: improve quality and helpfulness across affected
  sections (see [eeat.md](eeat.md)); there is no quick switch.
- SERP change: improve titles, target the features available, and build
  non-search channels (email, community, video).
- Record what happened, the cause, and the fix, so the next drop is faster to
  diagnose.

Severity for monitoring changes:

| Level | Meaning | Response |
|---|---|---|
| Critical | Change likely to cause traffic loss (noindex, blocked, 5xx, canonical to wrong page) | Same day |
| Warning | Possible impact (title rewritten, schema removed, content cut) | Within a week |
| Info | Awareness only, may be intended | Next review |

---

## 9. Monthly review routine

### 9.1 The 30-minute monthly checklist

For small sites and busy owners. Same day each month; put it in the calendar.
Compare "last 28 days" with "previous 28 days" unless noted.

```
MINUTES 0-10: NUMBERS (write them in the log)
[ ] Search Console > Performance: total clicks, impressions, CTR
[ ] Search Console > Generative AI report: impressions and clicks
[ ] GA4 > Reports > Acquisition > Traffic acquisition:
      Organic Search sessions, AI Assistant sessions, key events
[ ] Bing Webmaster Tools: clicks; AI Performance citations
[ ] Local only: Business Profile calls, directions, website clicks,
      new reviews and average rating

MINUTES 10-18: WINNERS AND LOSERS
[ ] Search Console > Performance > Pages, Compare mode,
      sort by "Clicks difference": note top 3 up and top 3 down
[ ] For any page down more than ~30%: run Q1-Q5 of the decision tree (8.1)

MINUTES 18-24: HEALTH
[ ] Search Console > Pages (indexing): any new "Not indexed" reason growing?
[ ] Manual actions and Security issues: both empty?
[ ] Core Web Vitals: any URL group newly "Poor"?

MINUTES 24-30: DECIDE AND LOG
[ ] Pick ONE opportunity: a query at position 5-15 with high impressions,
      or a page with low CTR. Write the change you will make.
[ ] Write the log entry (template below).
```

Log entry template:

```
Month:
Clicks (GSC) / change:      Impressions / change:
Organic sessions (GA4):     AI Assistant sessions:     Key events:
AI Overviews/AI Mode clicks (GSC):     Bing AI citations:
Top gaining page:           Top losing page (cause if known):
Health issues found:
One action for next month (owner, date):
```

### 9.2 The full monthly review (60–90 minutes)

For sites with a team. Do 9.1, also compare with the same month last year,
and add: top 10 gaining and losing pages (decision tree on the losers); AI
query groups, Bing grounding queries and the "AI referrals" exploration
(7.1); signups per page; opportunities from communities and "People also
ask"; key pages vs the baseline (8.2); the AI question list (7.2). Then pick
3–5 actions with an owner and date, and export Search Console data you want
to keep beyond 16 months.

Quarterly, add: a content inventory pass (refresh, merge, or remove weak
pages), a backlink and mention review, a re-run of the audience worksheet
(1.6), and a re-run of the full audit in
[audit-workflow.md](audit-workflow.md).

---

## 10. Growth plan template

```
Audience (one sentence):
Personas (2-3, linked):
Top 5 pains with quotes and sources:
Where they gather (ranked list with scores):
Content pillars (3-5) and the hub page for each:
Distribution channels (primary, secondary):
Lead magnet per pillar:
PR / link plays this quarter:
Metrics and targets (clicks, signups, AI referrals, conversions):
Monthly review date and owner:
```

Keep claims honest: no invented numbers, testimonials, or audience sizes; where
data is missing, name the tool or step that would provide it.

---

## 11. Worked example: a finding from a growth review

Placeholder "Example Bakery" (`example.com`), in the standard finding format
from [audit-workflow.md](audit-workflow.md) section 6.

```
Title: AI assistant visits are hidden in Referral and the order page gets none
Severity: Medium
Category: Measurement (growth)
Evidence:
  - GA4 Traffic acquisition, last 90 days: "AI Assistant" channel = 41 sessions.
  - GA4 Explore "AI referrals" (7.1 regex): 63 sessions; the 22 extra are
    perplexity.ai / referral (19) and one smaller assistant (3).
  - All 63 landed on /blog/sourdough-starter-guide; 0 on /order; key events 0.
  - Search Console Generative AI report: the same guide has
    1,240 impressions and 18 clicks from AI Overviews/AI Mode (28 days).
Why it matters: AI tools already send people to your sourdough guide, but
  none of them find their way to ordering, so this attention is not turning
  into customers.
Fix:
  1. Save the "AI referrals" exploration and check it monthly (section 9.1).
  2. On /blog/sourdough-starter-guide add a short box after the first
     section: "Prefer to skip the 7 days? Order a ready starter for pickup"
     linking to /order.
  3. Add the guide's question ("how long does a sourdough starter take")
     as a direct 40-60 word answer near the top (see aeo.md).
Effort: Low (under 1 hour)
Where the fix lives: code/CMS
How to verify: after 30 days, the same exploration shows key events above 0
  for AI sessions, and a Path exploration starting at the guide shows visits
  continuing to /order.
```

(Numbers are placeholders. In a real report every number comes from the
owner's own exports.)

---

## Sources (checked 2026-12-12)

Google Search Console and Search Central
- Add a website property (Domain vs URL-prefix): https://support.google.com/webmasters/answer/34592
- Verify site ownership (DNS TXT, keep the record): https://support.google.com/webmasters/answer/9008080
- Export data from a report (1,000-row limit, API, BigQuery): https://support.google.com/webmasters/answer/12919797
- Generative AI performance report (Search): https://support.google.com/webmasters/answer/16984139
- Insights report (query groups, AI impression share): https://support.google.com/webmasters/answer/16308503
- Data anomalies in Search Console: https://support.google.com/webmasters/answer/6211453
- Announcement of generative AI performance reports (June 2026): https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports
- Clicks, CTR, query groups and impression share for AI features (December 2026): https://developers.google.com/search/blog/2026/12/search-generative-ai-insights
- AI features and your website: https://developers.google.com/search/docs/appearance/ai-features
- Debugging drops in Google Search traffic (causes, 16 months): https://developers.google.com/search/docs/monitor-debug/debugging-search-traffic-drops
- Google Search Status Dashboard: https://status.search.google.com/

Google Analytics 4
- Traffic-source dimensions and default channel group (AI Assistant channel): https://support.google.com/analytics/answer/9756891
- About regular expressions (full match, case-sensitive): https://support.google.com/analytics/answer/1034324
- Link Search Console to GA4: https://support.google.com/analytics/answer/10737381

Bing and IndexNow
- Import sites from Search Console to Bing Webmaster Tools: https://blogs.bing.com/webmaster/september-2019/Import-sites-from-Search-Console-to-Bing-Webmaster-Tools
- AI Performance in Bing Webmaster Tools (February 2026): https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview
- AI visibility insights update (June 2026): https://blogs.bing.com/search/June-2026/New-AI-Visibility-Insights-in-Bing-Webmaster-Tools-Intents-Topics-Citation-Share-Compare
- IndexNow FAQ (participants, key file, limits): https://www.indexnow.org/faq

Google Business Profile
- Business Profile performance: https://support.google.com/business/answer/9918094
- Prohibited and restricted content (review incentives, selective solicitation): https://support.google.com/business/answer/7400114
