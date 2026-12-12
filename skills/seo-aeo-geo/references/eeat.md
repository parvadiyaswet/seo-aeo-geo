# E-E-A-T Reference (Experience, Expertise, Authoritativeness, Trust)

Purpose: audit a page and its site for the credibility signals described in Google's Search Quality Rater Guidelines, score them 0-100 with a stricter YMYL modifier, and list the fixes that matter most.

## What E-E-A-T is, and what it is not

- E-E-A-T is a concept from Google's Search Quality Rater Guidelines (QRG; current major revision September 2025). Human raters use it to judge result quality; their ratings are used to evaluate ranking changes, not to rank individual pages.
- It is not a single ranking factor or score. Google says its systems use a mix of signals that tend to align with E-E-A-T. Treat every check below as "evidence a rater or user would look for", and say so in reports. Do not claim a check directly moves rankings.
- Trust is the center. The QRG calls Trust the most important member of the family; Experience, Expertise and Authoritativeness support it. A page can have strong credentials and still be untrustworthy (deceptive, inaccurate, undisclosed ads).
- Experience was added in December 2022: first-hand use, visit, or lived experience of the topic.
- How much E-E-A-T is needed depends on the topic. YMYL (Your Money or Your Life) topics need the highest level. Informal topics (hobbies, humor) need less; everyday experience can be enough.
- Demonstrated beats declared. A bio paragraph is table stakes. What matters is whether the content shows the author has done the thing and whether claims can be checked.
- Schema without substance does nothing useful. Person markup on a page with no visible author, or with fabricated credentials, is worse than none.

### YMYL scope

Treat a page as YMYL if a wrong or misleading answer could significantly harm a person's health, safety, financial stability, legal standing, or society. When unsure, treat it as YMYL.
- Health and safety: conditions, symptoms, drugs and dosages, mental health, pregnancy, nutrition for a condition, DIY electrical/gas, child safety, food safety.
- Finance: investing, tax, loans, mortgages, credit, insurance, retirement, crypto, bankruptcy; large purchases (car, SaaS contract, mattress) where a bad choice materially hurts.
- Legal: contracts, immigration, family, criminal, employment, tenancy, wills.
- Government, civics and society: elections and voting procedures, public benefits, public-health guidance, news on important events, content about groups of people.

A $5 kitchen gadget review is not YMYL; a mortgage comparison is.

---

## Checklist

Severity: Critical (harmful, deceptive, or blocks trust entirely), High (strong negative signal), Medium (clear gap), Low (polish). For YMYL pages, raise High to Critical where noted.

### 1. Trust (site and page level)

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| TR1 | Clear site ownership: who runs the site is stated | About page, footer, legal notice; Organization schema in code | Pass: named organization or person with real details. Fail: no owner identifiable | Add an About page naming the business/person, location, founding year, team | High (Critical YMYL) |
| TR2 | Contact information is easy to find and real | Contact page linked site-wide; check for at least two methods (email, phone, address, form) | Pass: two or more working methods; physical address for local or YMYL businesses. Fail: form only, or none | Add a contact page linked in header/footer; for stores, add returns and customer service info | High |
| TR3 | Privacy policy and terms are present and current | Footer links; date on policy | Pass: present. Fail: missing on a site that collects data or sells | Publish policies; keep dated | Medium (High for e-commerce) |
| TR4 | HTTPS site-wide with no mixed content or browser warnings | Load pages; check console for mixed content | Pass: clean. Fail: warnings | Fix certificates and mixed resources | High |
| TR5 | Affiliate, sponsored, and material-connection disclosures appear near the top, before the first affiliate link | Read the top of the page; inspect links for affiliate parameters; in code, check link components add `rel="sponsored"` | Pass: clear, plain-language disclosure near top. Fail: missing or buried in footer | Add a one-line disclosure above the content and qualify paid links | Critical when affiliate links exist without disclosure |
| TR6 | Ads and monetization do not dominate or disguise the main content | Mobile screenshot; ads vs content above the fold; native ads labeled | Pass: content leads; ads labeled. Fail: ads interrupt main content, disguised as content, aggressive interstitials | Reduce ad density, label sponsored units | High |
| TR7 | Factual accuracy: checkable claims are correct | Spot-check 5-10 claims against primary sources; record which could not be verified | Pass: no errors found. Fail: any error (YMYL: a single error is disqualifying) | Correct, cite, and note the correction | Critical YMYL, High otherwise |
| TR8 | Sources are cited and linked, primary first | Count citations; check source type (government, peer-reviewed, official docs, original data vs blog-citing-blog) | Pass: key claims link to primary sources; rough guide one citation per 500 words on fact-heavy pages. Fail: "studies show" with no link | Replace vague attributions with named source, year, and link | High (Critical YMYL) |
| TR9 | Visible published and last-updated dates, consistent with schema | Visible byline area; `datePublished`/`dateModified` in JSON-LD | Pass: present and consistent. Fail: missing on time-sensitive content, or dates bumped without changes | Show dates; only update when content changes | Medium (High YMYL) |
| TR10 | Editorial policy and corrections policy are published | Look for editorial standards, fact-checking, AI-use, and corrections pages linked from articles or About | Pass: present and specific. Fail: absent on a publisher, review, or YMYL site | Publish how content is researched, reviewed, updated, and corrected | Medium (High YMYL) |
| TR11 | Required disclaimers appear where content could be misused | YMYL pages: "not medical/financial/legal advice; consult a professional" plus when to seek help | Pass: visible, specific. Fail: missing or hidden | Add a short, specific disclaimer near the advice, not only in the footer | High YMYL, Low otherwise |
| TR12 | Reviews and testimonials look authentic | Check for full names or verified-buyer labels, dates, mixed ratings, links to third-party platforms | Pass: verifiable and balanced. Fail: all five-star, anonymous, or copied; self-serving review markup on own business | Use real, attributed reviews; link to independent review platforms; do not mark up self-written reviews | High |
| TR13 | Reputation is not negative on independent sources | Search the brand plus "reviews", "complaints", "scam"; check BBB/Trustpilot/industry regulators; search the author's name | Pass: neutral or positive, or issues answered. Fail: unaddressed fraud or safety complaints | Address complaints publicly; fix underlying problems. Raters weigh independent reputation over what a site says about itself | High (Critical YMYL) |
| TR14 | Honest framing: limitations and alternatives stated | Read conclusions and product picks | Pass: says what did not work, who should not buy, names alternatives. Fail: one-sided sales copy posing as review | Add limitations and "who this is not for" | Medium |

### 2. Experience (first-hand evidence)

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| EX1 | First-person, specific narration of having done the thing | Read the first 300-500 words for "I tested", "we ran", with concrete actions | Pass: specific moments, not generic "we love this product". Fail: summary of other sources | Add a concrete account: what was done, when, with what result | High |
| EX2 | Details only a practitioner would know: exact numbers, versions, error messages, durations, costs | Scan for precise figures ("47 characters", "19 days", "$2,438") | Pass: several precise details. Fail: only rounded or generic statements | Add measured values from real use | Medium |
| EX3 | Original visual proof: own photos, screenshots, data charts | Check image sources, EXIF where available, consistency across images; reverse image search | Pass: two or more original visuals tied to the claims. Fail: only stock or manufacturer images | Replace a key stock image with an original screenshot or photo | High for reviews and how-tos |
| EX4 | Problems encountered and how they were solved | Look for failure stories with a cause | Pass: at least one real problem with mechanism. Fail: everything went perfectly | Add what went wrong and why | Medium |
| EX5 | Duration and repetition of use | "After 6 months", "tested on 3 devices", before/after comparisons | Pass: stated and plausible. Fail: absent on a review or comparison | State test period, sample size, and conditions | Medium |
| EX6 | Methodology for reviews, rankings, and data pieces | Look for "how we tested/chose" | Pass: criteria, products tested, period, measurements. Fail: ranked list with no method | Add a methodology box near the top | High for product reviews |
| EX7 | YMYL: experience is backed by professional practice, not a single anecdote | Check for repeated cases, documented outcomes, practitioner context | Pass: multiple cases or professional track record. Fail: only "I had this once" | Pair lived experience with expert review | High YMYL |

Lived experience counts in its own right (for example a patient's account of living with a condition), but on YMYL topics it does not replace expert accuracy; label it as personal experience and have it reviewed.

### 3. Expertise (author and content)

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| EP1 | Visible byline naming a real person (or clear organizational author where that is the norm) | Top of article; in code, check the article template renders author name and link | Pass: named, linked byline. Fail: "Admin", "Staff", or none | Add real bylines linked to author pages | High (Critical YMYL) |
| EP2 | Author page exists with relevant bio, photo, credentials, and other work | Follow byline link | Pass: dedicated page, bio over ~30 words, topic-relevant credentials, list of articles. Fail: no page or generic bio | Build author pages (see section 5) | High |
| EP3 | Credentials match the topic | Compare credentials to subject: MD/RN for medical, CFP/CPA for finance, licensed attorney in the jurisdiction for legal | Pass: relevant. Fail: marketing writer giving dosage advice | Assign a qualified author or add qualified reviewer | Critical YMYL, Medium otherwise |
| EP4 | Credentials are verifiable | Links to license registries (medical board, bar association, FINRA BrokerCheck), institution pages, LinkedIn, ORCID, Google Scholar | Pass: a reader can check. Fail: unlinked "Dr. Smith, MD" | Link each credential to an external verifier | High YMYL, Medium otherwise |
| EP5 | Expert review shown where needed ("Medically reviewed by", "Fact-checked by") with reviewer page | Byline area | Pass: named reviewer with credentials and date. Fail: missing on YMYL | Add a reviewer workflow and label | High YMYL |
| EP6 | Content depth shows expertise: correct terminology, edge cases, trade-offs, reasoning | Expert read; check for "when this does not apply", "we chose A over B because" | Pass: precise and nuanced. Fail: accurate but shallow, or misuses terms | Add edge cases, decision criteria, reasoning | Medium |
| EP7 | Content is current with the field | Check guidance against latest official sources (guidelines, laws, product versions) | Pass: current. Fail: outdated guidance presented as current | Update and date the change | High (Critical YMYL) |

### 4. Authoritativeness (recognition by others)

Mostly a site and entity level property; page fixes help only at the margins.

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| AU1 | Site has topical focus: a cluster of related pages on this subject, interlinked | Count related pages; check pillar and sibling links | Pass: real cluster (YMYL guide: 20+ related pages). Fail: isolated post on an unrelated site | Build the cluster or publish where the site has standing | Medium (High YMYL) |
| AU2 | Independent mentions and citations of the brand or author | Search brand and author names excluding own site; backlink tool for referring domains from relevant authorities | Pass: cited by reputable, relevant sources. Fail: none | Original research, expert commentary, digital PR, contributing to industry publications | Medium |
| AU3 | Author has an external footprint on the topic | Talks, books, papers, podcasts, professional bodies, consistent profiles | Pass: findable and consistent. Fail: no trace outside the site | Link those profiles; contribute externally | Medium |
| AU4 | Entity consistency across the web | Same name, logo, address, founders, descriptions on site, Google Business Profile, LinkedIn, Wikidata, directories | Pass: consistent. Fail: conflicting names or details | Align profiles; use `sameAs` to connect them | Medium |
| AU5 | "As featured in", awards, and partnerships are real and linked | Click each logo or claim | Pass: links to the actual coverage or award. Fail: unlinked logos or claims that cannot be found | Link to proof or remove | High if fabricated |

### 5. Author pages, bylines, and schema (implementation)

| # | Check | How to verify | Pass / Fail | Fix | Severity |
|---|---|---|---|---|---|
| AS1 | Each author has one canonical, indexable author URL | Crawl `/author/` paths; check they are not noindexed or thin tag archives | Pass: one URL per person with bio and articles. Fail: duplicate or empty archives | Consolidate to one profile page per author | Medium |
| AS2 | Article markup names the author as a Person with `name` and `url` | Rich Results Test or JSON-LD inspection; in code, check the Article template | Pass: `author` is a Person (or Organization) with `url` to the author page. Fail: author is a plain string, or missing | Output Person with `name`, `url`, `sameAs` | Medium |
| AS3 | Person markup on the author page is complete and matches visible content | Inspect JSON-LD | Pass: `name`, `url`, `image`, `jobTitle`, `worksFor`, `knowsAbout` (narrow, honest), `sameAs` to real profiles, optional `alumniOf`/`hasCredential`. Fail: missing or claims not shown on the page | Fill fields from visible bio only | Low |
| AS4 | Organization markup declared once site-wide and referenced by `@id` | Inspect homepage/site-wide JSON-LD | Pass: `name`, `url`, `logo`, `sameAs`, `contactPoint`, address where relevant. Fail: missing or inconsistent | Add one Organization block; reference it as `publisher` | Low |
| AS5 | `datePublished` and `dateModified` present and truthful | Inspect Article JSON-LD vs visible dates | Pass: matches. Fail: missing or contradicts page | Generate from CMS revision data | Medium (High YMYL) |
| AS6 | Reviewer markup where a reviewer is shown | Inspect for `reviewedBy` (on WebPage) or equivalent | Pass: present and matches visible label. Fail: label without data, or data without label | Add both or neither | Low |

Minimal author markup pattern (fill with real, visible data only):

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Page headline",
  "datePublished": "2026-01-15",
  "dateModified": "2026-06-02",
  "author": {
    "@type": "Person",
    "@id": "https://example.com/authors/jane-doe#person",
    "name": "Jane Doe",
    "url": "https://example.com/authors/jane-doe",
    "jobTitle": "Certified Financial Planner",
    "sameAs": ["https://www.linkedin.com/in/example", "https://example-registry.org/profile/123"]
  },
  "publisher": { "@id": "https://example.com/#organization" }
}
```

### 6. Content-type specific bars

| Page type | Must-have E-E-A-T evidence | Severity if missing |
|---|---|---|
| Product review / "best X" | Hands-on testing method, original photos, pros and cons, who it is not for, affiliate disclosure, comparison to alternatives | High (Critical if affiliate links undisclosed) |
| Service page (legal, medical, financial) | Named practitioners with licenses linked, jurisdiction or service area, case examples with consent, clear pricing or fee approach, contact details | High |
| Case study | Named client (or explained anonymization), starting baseline, actions taken, measured outcomes with dates, what did not work | Medium |
| Pricing page | Clear prices or ranges, what is included, cancellation/refund terms, no hidden fees | High |
| About page | Real people with photos and roles, history, mission, physical presence, credentials, press with links | High |
| Thought leadership | Named expert author, original argument backed by evidence, disclosed interests | Medium |
| Health/finance/legal article | Qualified author or reviewer, primary-source citations, dates, disclaimer, update cadence | Critical |

---

## Scoring rubric (0-100)

Score each sub-criterion, sum to 100, then apply the YMYL modifier. Weights favor Trust because the guidelines put Trust at the center.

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

Report: the score per dimension with evidence quoted from the page, the YMYL decision and why, any caps applied, then fixes ordered by severity and effort. State which claims could not be verified rather than asserting accuracy.

---

## Fastest E-E-A-T wins (under about 30 minutes each)

Pick by current weakness: if Experience is near zero, start there (a page with no sign of first-hand work fails the first read); if Experience is fair but Trust leaks, fix Trust; if both are solid, work on Authoritativeness.

1. Replace a generic intro with a specific first-hand moment (what was done, what happened, a number). Experience.
2. Turn every "studies show" into a named source, year, and link to the primary document. Trust and Expertise.
3. Add visible "Published" and "Last updated" dates and sync them with schema. Trust.
4. Move or add the affiliate/sponsorship disclosure to the top of the page. Trust.
5. Link the author bio to external verifiable profiles and license registries. Expertise and Authoritativeness.
6. Add a short "How we tested" or "How we researched this" box. Experience and Trust.
7. Swap one stock image for an original screenshot, photo, or chart from real work. Experience.
8. Add one failure story with its cause. Experience.
9. Add a "Who this is not for / when to see a professional" section. Expertise and Trust.
10. Add 2-3 contextual links to the pillar page and sibling articles. Authoritativeness.
11. Add Person author markup with `url` and `sameAs`, matching the visible bio. Implementation support.
12. Add "Reviewed by [qualified name], [credential], [date]" on YMYL pages, but only when a real review happened.

Expertise is the one dimension quick fixes cannot fake: if the author does not know the subject, assign one who does or add a genuine expert reviewer.

## Structural improvements (longer term)

- Author program: one profile page per writer, topic assignments matched to credentials, reviewer roster for YMYL.
- Editorial standards page covering research, sourcing hierarchy, AI assistance and human review, conflicts of interest, update cadence, corrections log.
- Original research or data each quarter; it earns citations (Authoritativeness) and proves Experience.
- Trust pages: About with real team, contact with multiple methods, returns/refund and shipping for stores, licensing and registration numbers for regulated businesses.
- Reputation management: claim review profiles, answer complaints, keep entity details consistent everywhere.
- Content pruning: merge or remove pages written outside the site's expertise; they dilute topical trust.

## What not to do

- Do not invent credentials, reviewers, testimonials, awards, or "as seen in" logos. This is deceptive and is the clearest low-quality signal in the guidelines.
- Do not bump dates without real updates.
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

Organization pattern (declare once, reference by `@id`):

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "@id": "https://example.com/#organization",
  "name": "Example Co",
  "url": "https://example.com",
  "logo": "https://example.com/logo.png",
  "sameAs": ["https://www.linkedin.com/company/example", "https://www.wikidata.org/wiki/Q0000000"],
  "contactPoint": { "@type": "ContactPoint", "contactType": "customer support", "email": "support@example.com" }
}
```

## How raters frame page quality (context for reports)

These are quality-rater concepts, useful for explaining findings, not ranking formulas:
- Raters first identify the page's purpose; a page with a harmful or deceptive purpose is rated Lowest regardless of polish.
- They then assess the main content's effort, originality, talent or skill, and the E-E-A-T of the creator and site, plus the reputation of both from independent sources.
- Lowest-quality markers include deception about who is responsible, fabricated or misleading information, scaled or copied content with little effort, and untrustworthy YMYL pages.
- High and Highest markers include very high E-E-A-T for the topic, a positive reputation, substantial original effort, and a satisfying amount of main content for the purpose.
- Raters research reputation outside the site; what a site says about itself is weighed less than what others say.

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
