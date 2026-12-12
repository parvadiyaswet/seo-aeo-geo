# E-E-A-T Reference (Experience, Expertise, Authoritativeness, Trust)

Purpose: audit a page and its site for the credibility signals described in Google's Search Quality Rater Guidelines, score them 0-100 with a stricter YMYL modifier, and list the fixes that matter most.

Plain-English glossary (first use):
- E-E-A-T: Experience (has the creator actually done or used the thing), Expertise (do they know the subject), Authoritativeness (do others recognize them as a go-to source), Trust (is the page honest, accurate and safe).
- QRG: Google's Search Quality Rater Guidelines, a public PDF manual for the people Google pays to rate search results.
- YMYL ("Your Money or Your Life"): topics where bad information could seriously hurt someone's health, safety, money, or society.
- JSON-LD / schema markup: a block of code that labels page facts (author, date, organization) for machines. It does not replace what people can see.
- Affiliate link: a link that pays the site a commission when someone buys.

## What E-E-A-T is, and what it is not

- E-E-A-T is a concept from the QRG. The latest version is dated December 10, 2026, a minor update (Google's changelog reportedly calls it clarifications on query interpretation, multi-part queries, and outdated or mildly misleading content, with "no change to our rating guidance"); the previous version was September 11, 2025 [source](https://www.seroundtable.com/google-search-quality-raters-guidelines-updated-42734.html). Always check the version date on the current PDF [source](https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf).
- Raters do not rank pages. Google says "Search raters have no control over how pages rank. Rater data is not used directly in our ranking algorithms" [source](https://developers.google.com/search/docs/fundamentals/creating-helpful-content). Their ratings help Google evaluate changes to its systems.
- It is not a single ranking factor or score. Google says "E-E-A-T itself isn't a specific ranking factor"; its systems use a mix of signals that help identify content with good E-E-A-T [source](https://developers.google.com/search/docs/fundamentals/creating-helpful-content). Treat every check below as "evidence a rater or user would look for", and say so in reports. Do not claim a check directly moves rankings.
- Trust is the center. The QRG describes Trust as the most important member of the E-E-A-T family; Experience, Expertise and Authoritativeness support it. A page can have strong credentials and still be untrustworthy (deceptive, inaccurate, undisclosed ads).
- The extra "E" for Experience was added on December 15, 2022: first-hand involvement, such as "actual use of a product, having actually visited a place" [source](https://developers.google.com/search/blog/2022/12/google-raters-guidelines-e-e-a-t).
- How much E-E-A-T is needed depends on the topic. YMYL topics need the highest level; Google says its systems give more weight to E-E-A-T signals for these [source](https://developers.google.com/search/docs/fundamentals/creating-helpful-content). Informal topics (hobbies, humor) need less; everyday experience can be enough.
- Demonstrated beats declared. A bio paragraph is table stakes. What matters is whether the content shows the author has done the thing and whether claims can be checked.
- Schema without substance does nothing useful. Person markup on a page with no visible author, or with fabricated credentials, is worse than none.

### YMYL scope

Google describes YMYL topics as ones that "could significantly impact the health, financial stability, or safety of people, or the welfare or well-being of society" [source](https://developers.google.com/search/docs/fundamentals/creating-helpful-content). The QRG groups them as YMYL Health or Safety, YMYL Financial Security, YMYL Government, Civics and Society (renamed and widened in September 2025 to include election and voting information), and YMYL Other [source](https://www.seroundtable.com/google-search-quality-raters-guidelines-update-40092.html). When unsure, treat a page as YMYL.

Examples for audits (the grouping is ours; check the PDF for Google's own examples):
- Health and safety: conditions, symptoms, drugs and dosages, mental health, pregnancy, nutrition for a condition, DIY electrical/gas, child safety, food safety.
- Financial security: investing, tax, loans, mortgages, credit, insurance, retirement, crypto, bankruptcy. Large purchases where a bad choice materially hurts (a car, a long contract) are borderline: treat as YMYL when the advice could cost the reader significant money (rule of thumb).
- Government, civics and society: elections and voting procedures, public benefits, public-health guidance, news on important events, content about groups of people.
- Other (often legal): contracts, immigration, family, criminal, employment, tenancy, wills.

A $5 kitchen gadget review is not YMYL; a mortgage comparison is.

### Google spam policies that overlap with E-E-A-T

These are written policies, not rater concepts, and can lead to manual actions or lower rankings [source](https://developers.google.com/search/docs/essentials/spam-policies):
- Scaled content abuse: "many pages are generated for the primary purpose of manipulating search rankings" with little value for users, however they are produced, including with generative AI.
- Site reputation policy (often called "site reputation abuse"): third-party content "published on a host site mainly because of that host's already-established ranking signals". Having third-party content is not a problem in itself; authored content with editorial oversight and clearly marked affiliate links is described as unlikely to be actioned. Enforcement began May 5, 2024 [source](https://developers.google.com/search/blog/2024/03/core-update-spam-policies); Google noted an adjusted enforcement approach in the European Economic Area in August 2026 [source](https://developers.google.com/search/updates).
- Expired domain abuse: buying an expired domain and repurposing it "primarily to manipulate search rankings" with low-value content.
- Thin affiliation: affiliate pages that copy merchant descriptions and add no original value. Google says "Not every site that participates in an affiliate program is a thin affiliate."
- Google also states that its spam policies apply to generative AI responses in Google Search (May 2026 documentation update) [source](https://developers.google.com/search/updates).

---

## Checklist

Severity: Critical (harmful, deceptive, or blocks trust entirely), High (strong negative signal), Medium (clear gap), Low (polish). For YMYL pages, raise High to Critical where noted.

### 1. Trust (site and page level)

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| TR1 | Clear site ownership: who runs the site is stated | About page, footer, legal notice; Organization schema in code | Pass: named organization or person with real details. Fail: no owner identifiable | Add an About page naming the business/person, location, founding year, team (recipe TR1) | High (Critical YMYL) |
| TR2 | Contact information is easy to find and real | Contact page linked site-wide; check for at least two methods (email, phone, address, form) | Pass: two or more working methods; physical address for local or YMYL businesses. Fail: form only, or none | Add a contact page linked in header/footer; for stores, add returns and customer service info (recipe TR1) | High |
| TR3 | Privacy policy and terms are present and current | Footer links; date on policy | Pass: present. Fail: missing on a site that collects data or sells | Publish policies; keep dated | Medium (High for e-commerce) |
| TR4 | HTTPS site-wide with no mixed content or browser warnings | Load pages; check console for mixed content | Pass: clean. Fail: warnings | Fix certificates and mixed resources | High |
| TR5 | Affiliate, sponsored, and material-connection disclosures are clear and placed near the recommendation and links | Read the page; inspect links for affiliate parameters; in code, check link components add `rel="sponsored"` | Pass: plain-language disclosure the reader sees before or alongside the first recommendation/link. Fail: missing, only in the footer or a separate page, or only the words "affiliate link" | Add a disclosure near the top and qualify paid links (recipe TR5). FTC: "The closer the disclosure is to your recommendation, the better"; a single homepage disclosure "won't be sufficient"; "affiliate link" alone may not be understood [source](https://www.ftc.gov/business-guidance/resources/ftcs-endorsement-guides-what-people-are-asking) | Critical when affiliate links exist without disclosure |
| TR6 | Ads and monetization do not dominate or disguise the main content | Mobile screenshot; ads vs content above the fold; native ads labeled | Pass: content leads; ads labeled. Fail: ads interrupt main content, disguised as content, aggressive interstitials | Reduce ad density, label sponsored units | High |
| TR7 | Factual accuracy: checkable claims are correct | Spot-check 5-10 claims against primary sources; record which could not be verified | Pass: no errors found. Fail: any error (YMYL: a single error is disqualifying in this rubric) | Correct, cite, and note the correction (recipe TR7) | Critical YMYL, High otherwise |
| TR8 | Sources are cited and linked, primary first | Count citations; check source type (government, peer-reviewed, official docs, original data vs blog-citing-blog) | Pass: key claims link to primary sources (rule of thumb: about one citation per 500 words on fact-heavy pages). Fail: "studies show" with no link | Replace vague attributions with named source, year, and link (recipe TR7) | High (Critical YMYL) |
| TR9 | Visible published and last-updated dates, consistent with schema | Visible byline area; `datePublished`/`dateModified` in JSON-LD. Google asks for a prominent, labelled visible date matching the structured data [source](https://developers.google.com/search/docs/appearance/publication-dates) | Pass: present and consistent. Fail: missing on time-sensitive content, or dates bumped without changes (the December 2026 QRG reportedly rates fake dates Low or Lowest) | Show dates; only update when content changes | Medium (High YMYL) |
| TR10 | Editorial policy and corrections policy are published | Look for editorial standards, fact-checking, AI-use, and corrections pages linked from articles or About | Pass: present and specific. Fail: absent on a publisher, review, or YMYL site | Publish how content is researched, reviewed, updated, and corrected (recipe TR10) | Medium (High YMYL) |
| TR11 | Required disclaimers appear where content could be misused | YMYL pages: "not medical/financial/legal advice; consult a professional" plus when to seek help | Pass: visible, specific. Fail: missing or hidden | Add a short, specific disclaimer near the advice, not only in the footer (recipe TR11) | High YMYL, Low otherwise |
| TR12 | Reviews and testimonials look authentic | Check for full names or verified-buyer labels, dates, mixed ratings, links to third-party platforms | Pass: verifiable and balanced. Fail: all five-star, anonymous, or copied; self-serving review markup on own business | Use real, attributed reviews; link to independent review platforms; do not mark up reviews of your own business that you host yourself [source](https://developers.google.com/search/docs/appearance/structured-data/review-snippet). In the US, the FTC rule banning fake reviews and testimonials took effect October 21, 2024 [source](https://www.ftc.gov/business-guidance/resources/consumer-reviews-testimonials-rule-questions-answers) | High |
| TR13 | Reputation is not negative on independent sources | Search the brand plus "reviews", "complaints", "scam"; check BBB/Trustpilot/industry regulators; search the author's name | Pass: neutral or positive, or issues answered. Fail: unaddressed fraud or safety complaints | Address complaints publicly; fix underlying problems. Raters weigh independent reputation over what a site says about itself | High (Critical YMYL) |
| TR14 | Honest framing: limitations and alternatives stated | Read conclusions and product picks | Pass: says what did not work, who should not buy, names alternatives. Fail: one-sided sales copy posing as review | Add limitations and "who this is not for" | Medium |

### 2. Experience (first-hand evidence)

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| EX1 | First-person, specific narration of having done the thing | Read the first 300-500 words for "I tested", "we ran", with concrete actions | Pass: specific moments, not generic "we love this product". Fail: summary of other sources | Add a concrete account: what was done, when, with what result (recipe EX1) | High |
| EX2 | Details only a practitioner would know: exact numbers, versions, error messages, durations, costs | Scan for precise figures | Pass: several precise details. Fail: only rounded or generic statements | Add measured values from real use; Google's review guidance asks for "quantitative measurements" [source](https://developers.google.com/search/docs/specialty/ecommerce/write-high-quality-reviews) | Medium |
| EX3 | Original visual proof: own photos, screenshots, data charts | Check image sources, EXIF where available, consistency across images; reverse image search | Pass: two or more original visuals tied to the claims. Fail: only stock or manufacturer images | Replace a key stock image with an original screenshot or photo. Google asks reviewers to "provide evidence such as visuals, audio, or other links of your own experience" [source](https://developers.google.com/search/docs/specialty/ecommerce/write-high-quality-reviews) | High for reviews and how-tos |
| EX4 | Problems encountered and how they were solved | Look for failure stories with a cause | Pass: at least one real problem with mechanism. Fail: everything went perfectly | Add what went wrong and why | Medium |
| EX5 | Duration and repetition of use | "After 6 months", "tested on 3 devices", before/after comparisons | Pass: stated and plausible. Fail: absent on a review or comparison | State test period, sample size, and conditions | Medium |
| EX6 | Methodology for reviews, rankings, and data pieces | Look for "how we tested/chose" | Pass: criteria, products tested, period, measurements. Fail: ranked list with no method | Add a methodology box near the top (recipe EX6) | High for product reviews |
| EX7 | YMYL: experience is backed by professional practice, not a single anecdote | Check for repeated cases, documented outcomes, practitioner context | Pass: multiple cases or professional track record. Fail: only "I had this once" | Pair lived experience with expert review (recipe EP5) | High YMYL |

Lived experience counts in its own right (for example a patient's account of living with a condition), but on YMYL topics it does not replace expert accuracy; label it as personal experience and have it reviewed.

### 3. Expertise (author and content)

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| EP1 | Visible byline naming a real person (or clear organizational author where that is the norm) | Top of article; in code, check the article template renders author name and link. Google suggests bylines where readers expect them, leading to more information about the author [source](https://developers.google.com/search/docs/fundamentals/creating-helpful-content) | Pass: named, linked byline. Fail: "Admin", "Staff", or none | Add real bylines linked to author pages (recipe EP1) | High (Critical YMYL) |
| EP2 | Author page exists with relevant bio, photo, credentials, and other work | Follow byline link | Pass: dedicated page, bio of a few sentences (rule of thumb: 30+ words), topic-relevant credentials, list of articles. Fail: no page or generic bio | Build author pages (recipe EP1) | High |
| EP3 | Credentials match the topic | Compare credentials to subject: for example a licensed clinician for medical, a recognized finance qualification for financial planning, a lawyer licensed in the relevant jurisdiction for legal | Pass: relevant. Fail: marketing writer giving dosage advice | Assign a qualified author or add a qualified reviewer (recipe EP5) | Critical YMYL, Medium otherwise |
| EP4 | Credentials are verifiable | Links to license registries (medical board, bar association, FINRA BrokerCheck in the US), institution pages, LinkedIn, ORCID, Google Scholar | Pass: a reader can check. Fail: unlinked "Dr. [Name], MD" | Link each credential to an external verifier | High YMYL, Medium otherwise |
| EP5 | Expert review shown where needed ("Medically reviewed by", "Fact-checked by") with reviewer page | Byline area | Pass: named reviewer with credentials and date. Fail: missing on YMYL | Add a reviewer workflow and label (recipe EP5) | High YMYL |
| EP6 | Content depth shows expertise: correct terminology, edge cases, trade-offs, reasoning | Expert read; check for "when this does not apply", "we chose A over B because" | Pass: precise and nuanced. Fail: accurate but shallow, or misuses terms | Add edge cases, decision criteria, reasoning | Medium |
| EP7 | Content is current with the field | Check guidance against latest official sources (guidelines, laws, product versions) | Pass: current. Fail: outdated guidance presented as current | Update and date the change (recipe TR7) | High (Critical YMYL) |

### 4. Authoritativeness (recognition by others)

Mostly a site and entity level property; page fixes help only at the margins.

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| AU1 | Site has topical focus: a cluster of related pages on this subject, interlinked | Count related pages; check pillar and sibling links | Pass: real cluster (rule of thumb for a YMYL guide: 20+ related pages). Fail: isolated post on an unrelated site | Build the cluster or publish where the site has standing | Medium (High YMYL) |
| AU2 | Independent mentions and citations of the brand or author | Search brand and author names excluding own site; backlink tool for referring domains from relevant authorities | Pass: cited by reputable, relevant sources. Fail: none | Original research, expert commentary, digital PR, contributing to industry publications | Medium |
| AU3 | Author has an external footprint on the topic | Talks, books, papers, podcasts, professional bodies, consistent profiles | Pass: findable and consistent. Fail: no trace outside the site | Link those profiles; contribute externally | Medium |
| AU4 | Entity consistency across the web | Same name, logo, address, founders, descriptions on site, Google Business Profile, LinkedIn, Wikidata, directories | Pass: consistent. Fail: conflicting names or details | Align profiles; use `sameAs` to connect them | Medium |
| AU5 | "As featured in", awards, and partnerships are real and linked | Click each logo or claim | Pass: links to the actual coverage or award. Fail: unlinked logos or claims that cannot be found | Link to proof or remove (recipe AU5) | High if fabricated |

### 5. Author pages, bylines, and schema (implementation)

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| AS1 | Each author has one canonical, indexable author URL | Crawl `/author/` paths; check they are not noindexed or thin tag archives | Pass: one URL per person with bio and articles. Fail: duplicate or empty archives | Consolidate to one profile page per author | Medium |
| AS2 | Article markup names the author as a Person with `name` and `url` | Rich Results Test or JSON-LD inspection; in code, check the Article template | Pass: `author` is a Person (or Organization) with `url` (or `sameAs`) identifying the author. Fail: author is a plain string, or missing. Google: put only the name in `author.name`, list multiple authors separately, use `Person` for people [source](https://developers.google.com/search/docs/appearance/structured-data/article) | Output Person with `name`, `url`, `sameAs` | Medium |
| AS3 | Person markup on the author page is complete and matches visible content | Inspect JSON-LD | Pass: `name`, `url`, `image`, `jobTitle`, `worksFor`, `knowsAbout` (narrow, honest), `sameAs` to real profiles, optional `alumniOf`/`hasCredential` [source](https://schema.org/Person). Fail: missing or claims not shown on the page | Fill fields from visible bio only | Low |
| AS4 | Organization markup declared once site-wide and referenced by `@id` | Inspect homepage/site-wide JSON-LD | Pass: `name`, `url`, `logo`, `sameAs`, `contactPoint`, address where relevant [source](https://developers.google.com/search/docs/appearance/structured-data/organization). Fail: missing or inconsistent | Add one Organization block; reference it as `publisher` | Low |
| AS5 | `datePublished` and `dateModified` present and truthful | Inspect Article JSON-LD vs visible dates | Pass: matches. Fail: missing or contradicts page | Generate from CMS revision data | Medium (High YMYL) |
| AS6 | Reviewer markup where a reviewer is shown | Inspect for `reviewedBy` (a schema.org property of WebPage, expecting a Person or Organization [source](https://schema.org/reviewedBy)) | Pass: present and matches visible label. Fail: label without data, or data without label | Add both or neither. Google documents no rich result for `reviewedBy`; it only makes the visible label machine-readable | Low |

### 6. Content-type specific bars

| Page type | Must-have E-E-A-T evidence | Severity if missing |
|---|---|---|
| Product review / "best X" | Hands-on testing method, original photos, pros and cons, who it is not for, affiliate disclosure, comparison to alternatives, links to more than one seller where sensible [source](https://developers.google.com/search/docs/specialty/ecommerce/write-high-quality-reviews) | High (Critical if affiliate links undisclosed) |
| Service page (legal, medical, financial) | Named practitioners with licenses linked, jurisdiction or service area, case examples with consent, clear pricing or fee approach, contact details | High |
| Case study | Named client (or explained anonymization), starting baseline, actions taken, measured outcomes with dates, what did not work | Medium |
| Pricing page | Clear prices or ranges, what is included, cancellation/refund terms, no hidden fees | High |
| About page | Real people with photos and roles, history, mission, physical presence, credentials, press with links | High |
| Thought leadership | Named expert author, original argument backed by evidence, disclosed interests | Medium |
| Health/finance/legal article | Qualified author or reviewer, primary-source citations, dates, disclaimer, update cadence | Critical |

---

## How to fix, step by step (High and Critical checks)

All templates use placeholders in square brackets. Fill them only with facts the owner confirms. Never invent a credential, reviewer, test, award, review or date. If a placeholder has no true value, delete that line.

### Author box and author page kit (EP1, EP2, EP4, AS2, AS3)

Recipe EP1:
1. Create one page per author at a stable URL, for example `/authors/[first-last]/`.
2. Put the author box below the H1 of every article they wrote (short version) and on their author page (full version).
3. Link every credential to a place a stranger can check it (licence registry, employer page, professional body).
4. Add Person JSON-LD to the author page and reference it from each article.
5. Verify: click the byline from three articles; each lands on the same author page; run the Rich Results Test on one article and confirm `author` is a Person with a `url`.

Author box HTML (article byline version):

```html
<div class="author-box">
  <img src="/images/authors/[first-last].jpg" alt="Photo of [Full Name]" width="64" height="64">
  <p>
    By <a href="/authors/[first-last]/" rel="author">[Full Name]</a>, [real job title or role]
    <!-- Only if a real review happened: -->
    <br>Reviewed by <a href="/authors/[reviewer-first-last]/">[Reviewer Full Name]</a>, [verifiable credential], on <time datetime="[YYYY-MM-DD]">[Month D, YYYY]</time>
  </p>
  <p>Published <time datetime="[YYYY-MM-DD]">[Month D, YYYY]</time> · Last updated <time datetime="[YYYY-MM-DD]">[Month D, YYYY]</time></p>
</div>
```

Author page outline:
1. H1: `[Full Name]`
2. Photo (real, not stock) and role: `[job title] at [Organization]`.
3. Bio, 3-6 sentences: what they do day to day, how long, what topics they cover on this site and why they are qualified for them.
4. Credentials list, each linked to a verifier: `[Credential name], [issuing body], [registry link]`.
5. Experience evidence: `[projects, cases, products tested, years in the trade]` with links where public.
6. External profiles: `[LinkedIn]`, `[professional body profile]`, `[publications]`.
7. List of their articles on the site (automatic).
8. How to contact or correct: link to the contact and corrections pages.

Person JSON-LD for the author page (only include fields that are visible on the page):

```json
{
  "@context": "https://schema.org",
  "@type": "ProfilePage",
  "mainEntity": {
    "@type": "Person",
    "@id": "https://[domain]/authors/[first-last]/#person",
    "name": "[Full Name]",
    "url": "https://[domain]/authors/[first-last]/",
    "image": "https://[domain]/images/authors/[first-last].jpg",
    "jobTitle": "[Real job title]",
    "worksFor": { "@id": "https://[domain]/#organization" },
    "knowsAbout": ["[Topic 1]", "[Topic 2]"],
    "sameAs": [
      "[https://link-to-real-professional-profile]",
      "[https://link-to-licence-registry-entry]"
    ]
  }
}
```

Article markup referencing the author (fill from the CMS, never by hand-typing dates):

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "[Article headline as shown in the H1]",
  "datePublished": "[YYYY-MM-DDThh:mm:ss+zone]",
  "dateModified": "[YYYY-MM-DDThh:mm:ss+zone]",
  "author": {
    "@type": "Person",
    "@id": "https://[domain]/authors/[first-last]/#person",
    "name": "[Full Name]",
    "url": "https://[domain]/authors/[first-last]/"
  },
  "publisher": { "@id": "https://[domain]/#organization" }
}
```

### Reviewer workflow (EP3, EP5, EX7)

Recipe EP5:
1. Decide which categories need review (all YMYL content).
2. Recruit a reviewer whose credential matches the topic and can be verified (registry link).
3. Give them a checklist: every claim sourced, nothing outdated, safety warnings present, "when to see a professional" present.
4. Record reviewer name, date and what they changed in the CMS.
5. Show the "Reviewed by" line only after a real review, with the review date.
6. Re-review on a schedule (rule of thumb: every 12 months, or sooner when guidelines or laws change).

### About and contact (TR1, TR2)

Recipe TR1, About page outline:
1. H1: `About [Business or Site Name]`
2. Who we are: `[Business name] is run by [names] in [city/region]. We have [true description of what you do] since [year].`
3. Who does the work or writes the content: team list with photos, roles, links to author pages.
4. Why you can trust us: licences or registrations with numbers and registry links, memberships, insurance (only real ones).
5. How we make money: `We earn money from [services / products / advertising / affiliate commissions].` Link the disclosure page.
6. How we create content: link the editorial policy.
7. Contact: address (for local or YMYL businesses), phone, email, hours; link the contact page.
8. Legal details where required in your country (company name, registration number).

Contact page minimum: two working methods, response time you can actually meet, physical address for local or YMYL businesses, links to returns/refund policy for shops.

### Disclosure wording (TR5)

Recipe TR5:
1. Find every page with affiliate or sponsored links (search outbound links for affiliate parameters or network domains).
2. Add a disclosure the reader sees before the first recommendation, in normal text size, not hidden behind a link or tooltip.
3. Keep a short reminder right next to buy buttons if they are far from the top.
4. Add `rel="sponsored"` (or `rel="nofollow"`) to paid and affiliate links [source](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links).
5. For videos and social posts, disclose in the content itself, not only in a description [source](https://www.ftc.gov/business-guidance/resources/ftcs-endorsement-guides-what-people-are-asking).

Templates (adjust to the real relationship):
- Affiliate, top of article: `We earn a commission if you buy through links on this page, at no extra cost to you. This does not change which products we recommend. [Link: How we make money]`
- Short label next to a link or button: `Paid link` (the FTC calls "paid link" next to the link adequate; "affiliate link" alone may not be understood).
- Free product received: `[Brand] sent us this [product] for free to test. They did not review or approve this article.`
- Sponsored article: `Sponsored by [Brand]. [Brand] paid for this article. [State whether the sponsor reviewed or approved it.]`
- Own product: `[Product] is made by us, [Business name].`

These are general templates, not legal advice; rules differ by country (US: FTC Endorsement Guides, revised 2023).

### Accuracy and sources (TR7, TR8, EP7)

Recipe TR7:
1. List the 5-10 most important checkable claims on the page.
2. For each, find the primary source (law text, official agency, manufacturer, original study).
3. Fix wrong claims. Replace "studies show" with: `According to [organization]'s [document title] ([year]), [claim]. [link]`
4. Add a dated change note at the end: `Updated [Month D, YYYY]: corrected [what], based on [source].`
5. Update the visible "Last updated" date and `dateModified` only now.

### Editorial and corrections policy (TR10)

Recipe TR10, page outline:
1. Who writes our content (staff, freelancers, guest authors) and how they are chosen.
2. How we research: source hierarchy (primary sources first), how many sources for key claims.
3. Expert review: which topics get reviewed, by whom (link reviewers), how often.
4. Use of AI tools: `[Describe honestly how AI is or is not used, and what human review happens before publishing.]`
5. Testing (for review sites): link the methodology page.
6. Independence: how advertising and affiliate income are kept separate from recommendations.
7. Updates: how often content is reviewed; what triggers an update.
8. Corrections: how to report an error (email or form), how fast you respond, and how corrections are labelled on the page.

### Disclaimers (TR11)

Template, placed right before or after the advice:
`This article is general information, not [medical / financial / legal] advice for your situation. [Specific "when to get help" sentence, e.g. "If you have [warning sign], contact [type of professional or emergency number] now."]`

### Experience evidence (EX1, EX3, EX6)

Recipe EX1, intro rewrite:
- Before: `Choosing the right [product] can be hard. There are many options on the market. In this guide we look at the best ones.`
- After: `We [used/tested] [number] [products] for [real period] [in real conditions]. [One specific, true result with a number.] Below is what we found, including [one honest drawback].`

Methodology box (recipe EX6):
```
How we tested
- Products tested: [list or count], bought by us / provided by [brand] (see disclosure)
- Test period: [dates]
- What we measured: [criteria 1], [criteria 2], [criteria 3], using [tool or method]
- Who tested: [linked author name]
- What we did not test: [limits]
```

### Reputation and recognition (TR13, AU5)

Recipe AU5: click every "as featured in" logo and award. Keep only ones that link to real coverage. Remove the rest today. Fabricated claims trigger the lowest cap in the rubric.

Recipe TR13: search `[brand] reviews`, `[brand] complaints`, `[brand] scam`, and the regulator's register. Answer public complaints politely with what was fixed. Fix the root cause before asking happy customers for reviews. Never fake reviews. In the US, the FTC rule in effect since 21 October 2024 prohibits fake or AI-generated reviews, paying for reviews that must be positive or negative, and undisclosed reviews by staff or insiders; civil penalties can apply ([source](https://www.ftc.gov/business-guidance/resources/consumer-reviews-testimonials-rule-questions-answers)). This is a summary, not legal advice.

---

## Scoring rubric (0-100)

This rubric, its weights and its caps are this skill's own convention for prioritizing fixes, not a Google formula. Score each sub-criterion, sum to 100, then apply the YMYL modifier. Weights favor Trust because the guidelines put Trust at the center.

### Base weights (non-YMYL)

| Dimension | Weight | Sub-criteria (points) |
|---|---|---|
| Trust | 35 | Accuracy and sourcing TR7-TR8 (10); transparency: ownership, contact, policies, HTTPS TR1-TR4 (8); disclosures and ad experience TR5-TR6 (6); dates and editorial/corrections policy TR9-TR10 (5); reputation and reviews TR12-TR13 (4); honest limitations TR14 and disclaimers TR11 (2) |
| Experience | 25 | First-person specific narration EX1-EX2 (8); original visuals EX3 (6); problems, duration, methodology EX4-EX6 (8); before/after or quantified outcomes (3) |
| Expertise | 22 | Byline and author page EP1-EP2 (7); relevant, verifiable credentials or reviewer EP3-EP5 (7); depth, accuracy of terminology, edge cases, currency EP6-EP7 (8) |
| Authoritativeness | 18 | Topical cluster AU1 (6); independent mentions and citations AU2-AU3 (7); entity consistency and verified recognition AU4-AU5 (3); schema linking AS1-AS6 (2) |
| Total | 100 | |

Scoring each sub-criterion: full points = clearly present and verifiable; about half = present but weak or unverifiable; zero = absent or contradicted.

### YMYL modifier

Apply when the page is YMYL. It reweights and adds gates; it does not add points.

| Dimension | YMYL weight | Why |
|---|---|---|
| Trust | 40 | Accuracy, sourcing, and disclaimers are non-negotiable |
| Expertise | 28 | Credentials must match the field and be verifiable |
| Experience | 17 | Still valued, but cannot substitute for expertise |
| Authoritativeness | 15 | Site needs a defensible position in the vertical |

Rescale each dimension's sub-criteria proportionally to the new weight. Then apply gates:
- Any factual error in advice (TR7 fail): cap at 39.
- No identifiable author or reviewer with relevant credentials (EP1 or EP3 fail): cap at 49.
- Undisclosed affiliate or sponsored relationship (TR5 fail): cap at 49.
- Missing disclaimer where advice could cause harm (TR11 fail), or no update date on time-sensitive guidance (TR9 fail): subtract 10.
- Unaddressed fraud, safety, or regulator complaints (TR13 fail): cap at 29.
- Deceptive design, fake reviews, fabricated credentials or awards (TR12, AU5 fabricated): cap at 19 on any page, YMYL or not.

### Score bands

| Score | Non-YMYL meaning | YMYL meaning |
|---|---|---|
| 85-100 | Exceptional: recognized, transparent, first-hand | Publish-ready |
| 70-84 | Strong: minor gaps | Publishable after Trust fixes |
| 50-69 | Moderate: visible gaps in one or two dimensions | Revise before publishing or promoting |
| 30-49 | Weak: few signals | Major rewrite; assign qualified author/reviewer |
| 0-29 | Very low or untrustworthy | Do not publish; may harm readers and site reputation |

Report: the score per dimension with evidence quoted from the page, the YMYL decision and why, any caps applied, then fixes ordered by severity and effort. For each fix give Evidence, Why it matters (one plain sentence), Fix (exact wording, HTML or markup), How to verify. State which claims could not be verified rather than asserting accuracy.

---

## Fastest E-E-A-T wins (under about 30 minutes each)

Pick by current weakness: if Experience is near zero, start there (a page with no sign of first-hand work fails the first read); if Experience is fair but Trust leaks, fix Trust; if both are solid, work on Authoritativeness.

1. Replace a generic intro with a specific first-hand moment (what was done, what happened, a number). Experience.
2. Turn every "studies show" into a named source, year, and link to the primary document. Trust and Expertise.
3. Add visible "Published" and "Last updated" dates and sync them with schema. Trust.
4. Move or add the affiliate/sponsorship disclosure to the top of the page, before the first recommendation. Trust.
5. Link the author bio to external verifiable profiles and license registries. Expertise and Authoritativeness.
6. Add a short "How we tested" or "How we researched this" box. Experience and Trust.
7. Swap one stock image for an original screenshot, photo, or chart from real work. Experience.
8. Add one failure story with its cause. Experience.
9. Add a "Who this is not for / when to see a professional" section. Expertise and Trust.
10. Add 2-3 contextual links to the pillar page and sibling articles. Authoritativeness.
11. Add Person author markup with `url` and `sameAs`, matching the visible bio. Implementation support.
12. Add "Reviewed by [qualified name], [credential], [date]" on YMYL pages, but only when a real review happened.
13. Remove any "as featured in" logo you cannot link to real coverage. Trust.

Expertise is the one dimension quick fixes cannot fake: if the author does not know the subject, assign one who does or add a genuine expert reviewer.

## Structural improvements (longer term)

- Author program: one profile page per writer, topic assignments matched to credentials, reviewer roster for YMYL.
- Editorial standards page covering research, sourcing hierarchy, AI assistance and human review, conflicts of interest, update cadence, corrections log.
- Original research or data on a regular schedule; it earns citations (Authoritativeness) and proves Experience.
- Trust pages: About with real team, contact with multiple methods, returns/refund and shipping for stores, licensing and registration numbers for regulated businesses.
- Reputation management: claim review profiles, answer complaints, keep entity details consistent everywhere.
- Content pruning: merge or remove pages written outside the site's expertise; they dilute topical trust.
- Third-party and partner content: if the site hosts content from others (coupons, sponsored sections, freelance networks), make sure it is authored, edited and integrated, or move it off the site, to stay clear of the site reputation policy.

## What not to do

- Do not invent credentials, reviewers, testimonials, awards, or "as seen in" logos. This is deceptive, is among the clearest low-quality signals in the guidelines, and the FTC rule prohibits fake reviews and testimonials in the US.
- Do not bump dates without real updates.
- Do not mass-produce pages (by AI or templates) mainly to rank; that is scaled content abuse.
- Do not buy an expired domain to borrow its old reputation for unrelated content (expired domain abuse).
- Do not add generic "add an author bio" advice as the main finding; tie each recommendation to a specific gap on the page.
- Do not treat schema as a substitute for visible evidence.
- Do not claim specific ranking gains from E-E-A-T fixes; describe them as quality and trust improvements that align with what Google's systems aim to reward.

## Verifying in code or a CMS

- Content model has fields for author (reference to a person entity, not free text), reviewer, reviewed date, published date, updated date, sources list, and disclosure flag; article templates render all of them visibly.
- Person entities in the CMS hold bio, photo, credentials, license numbers with registry URLs, and external profile URLs; the author page template and Person JSON-LD both read from these, so visible text and markup cannot drift apart.
- Affiliate link component adds `rel="sponsored"` and the page template inserts the disclosure automatically whenever such a link appears.
- Footer and header templates link About, Contact, Privacy, Terms, Editorial policy; a test fails the build if any link 404s.
- Organization JSON-LD is emitted once in the site layout with a stable `@id`; article templates reference it as `publisher`.
- YMYL categories are tagged in the CMS so reviewer and disclaimer requirements can be enforced before publishing.
- "Last updated" is set only by an explicit editor action, never by every save.

Organization pattern (declare once, reference by `@id`; fill with real data):

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": "https://[domain]/#organization",
  "name": "[Legal or trading name]",
  "url": "https://[domain]/",
  "logo": "https://[domain]/[logo-file].png",
  "sameAs": ["[https://real-profile-1]", "[https://real-profile-2]"],
  "contactPoint": { "@type": "ContactPoint", "contactType": "customer support", "email": "[real support email]" }
}
```

## How raters frame page quality (context for reports)

These are quality-rater concepts, useful for explaining findings, not ranking formulas:
- Raters first identify the page's purpose; a page with a harmful or deceptive purpose is rated Lowest regardless of polish.
- They then assess the main content's effort, originality, talent or skill, and the E-E-A-T of the creator and site, plus the reputation of both from independent sources.
- Lowest-quality markers include deception about who is responsible, fabricated or misleading information, scaled or copied content with little effort, and untrustworthy YMYL pages.
- High and Highest markers include very high E-E-A-T for the topic, a positive reputation, substantial original effort, and a satisfying amount of main content for the purpose.
- Raters research reputation outside the site; what a site says about itself is weighed less than what others say.
- The December 2026 update reportedly adds guidance on out-of-date pages (old pages are not automatically low quality; fake dates that make old content look new are) and on mildly misleading content. These details come from secondary reports; confirm in the PDF before quoting.

## Evidence collection workflow

1. Classify the topic: YMYL or not, and which YMYL category. Record the reason.
2. Read the page as a user: byline, dates, intro, images, sources, disclosures, conclusion.
3. Follow the byline to the author page, then to external profiles and registries; note what verified and what did not.
4. Open About, Contact, policies, and editorial pages from the footer.
5. Search independently for the brand and author reputation (reviews, complaints, regulator actions, press).
6. Inspect JSON-LD for Article, Person, Organization; compare with visible content.
7. Spot-check 5-10 factual claims against primary sources.
8. Score, apply YMYL modifier and caps, write fixes with exact wording or markup where possible.

Quote evidence for every score ("The test photo in the second section shows the author's own device with a dated receipt") so the owner can see why a point was awarded or withheld.

## Worked example (report format)

Page: `/best-home-blood-pressure-monitors/` on a small health-products review site. YMYL decision: yes, YMYL Health or Safety, because readers may rely on readings to manage a medical condition.

Score summary (Estimated, from page review): Trust 14/40, Expertise 9/28, Experience 8/17, Authoritativeness 5/15 = 36. Gates: TR5 fail (cap 49), EP3 fail (cap 49). Final: 36, band "Weak: major rewrite; assign qualified author/reviewer".

Finding 1. TR5 Undisclosed affiliate links. Severity: Critical.
- Evidence: 9 outbound "Check price" buttons contain an affiliate tag (Measured, link inspection). The only disclosure is a footer link labelled "Disclosure". None of the buttons have `rel="sponsored"` or `rel="nofollow"`.
- Why it matters: readers cannot tell the site is paid when they buy, which breaks trust and goes against FTC guidance that disclosures sit close to the recommendation.
- Fix: add above the first product: `We earn a commission if you buy through links on this page, at no extra cost to you. This does not change which monitors we recommend. How we make money.` Add `Paid link` text next to each button. Add `rel="sponsored"` to all 9 links via the button component.
- How to verify: view the page on a phone; the disclosure is visible before the first product. Inspect a button: `rel="sponsored"` present.

Finding 2. EP3 / EP5 No qualified author or reviewer on a medical topic. Severity: Critical (YMYL).
- Evidence: byline "By Admin"; no author page; no reviewer label. The article advises on cuff size and when readings are "dangerous".
- Why it matters: medical guidance from an unnamed, unqualified source is exactly what raters are told to rate low, and readers could act on wrong thresholds.
- Fix: assign a named author with a real author page (author kit above). Have a clinician whose licence can be verified review the safety and threshold sections; then add `Reviewed by [Reviewer Full Name], [verifiable credential], on [date]`. Link each threshold to the primary clinical guideline used. Add the disclaimer template with a "when to get help" sentence.
- How to verify: byline links to an author page; reviewer page links to a public registry entry; every threshold sentence has a primary-source link; Rich Results Test shows `author` as a Person with `url`.

Finding 3. EX3 No original testing evidence. Severity: High.
- Evidence: all 9 images are manufacturer product shots (reverse image search matches retailer listings). No "How we tested" section.
- Why it matters: a "best" list with no sign anyone used the products reads as a rewrite of retailer pages.
- Fix: only if testing really happens, add the methodology box and original photos of the monitors in use. If no testing is possible, retitle the page as a research-based comparison and say so plainly.
- How to verify: page shows a methodology box with dates; at least two original images tied to specific claims.

Not verified: the brand's off-site reputation (no regulator search done in this pass); the accuracy of each product spec.

## Sources (checked 2026-12-12)

- Google Search Central, Creating helpful, reliable, people-first content (E-E-A-T, raters, YMYL, Who/How/Why): https://developers.google.com/search/docs/fundamentals/creating-helpful-content
- Google Search Quality Rater Guidelines (current PDF): https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf
- Google Search Central Blog, Our latest update to the quality rater guidelines: E-A-T gets an extra E for Experience (December 15, 2022): https://developers.google.com/search/blog/2022/12/google-raters-guidelines-e-e-a-t
- Google Search Central, Spam policies for Google web search: https://developers.google.com/search/docs/essentials/spam-policies
- Google Search Central Blog, March 2024 core update and new spam policies: https://developers.google.com/search/blog/2024/03/core-update-spam-policies
- Google Search Central, Latest documentation updates: https://developers.google.com/search/updates
- Google Search Central, Write high quality reviews: https://developers.google.com/search/docs/specialty/ecommerce/write-high-quality-reviews
- Google Search Central, Article structured data (author best practices): https://developers.google.com/search/docs/appearance/structured-data/article
- Google Search Central, Organization structured data: https://developers.google.com/search/docs/appearance/structured-data/organization
- Google Search Central, Review snippet structured data: https://developers.google.com/search/docs/appearance/structured-data/review-snippet
- Google Search Central, Influence your byline dates: https://developers.google.com/search/docs/appearance/publication-dates
- Google Search Central, Qualify your outbound links: https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links
- FTC, Endorsement Guides: What People Are Asking: https://www.ftc.gov/business-guidance/resources/ftcs-endorsement-guides-what-people-are-asking
- FTC, Consumer Reviews and Testimonials Rule: Questions and Answers: https://www.ftc.gov/business-guidance/resources/consumer-reviews-testimonials-rule-questions-answers
- schema.org: https://schema.org/Person, https://schema.org/reviewedBy, https://schema.org/hasCredential
- Secondary reports on rater guideline versions (no official changelog page outside the PDF): https://www.seroundtable.com/google-search-quality-raters-guidelines-updated-42734.html (December 10, 2026) and https://www.seroundtable.com/google-search-quality-raters-guidelines-update-40092.html (September 11, 2025)
