# AEO: Answer Engine Optimization

Purpose: shape pages so search and answer surfaces (featured snippets, People Also Ask, knowledge panels, local packs, voice assistants and AI summaries) can lift a correct, complete answer from them.

Plain-English glossary (used throughout this file):

- **SERP**: the search engine results page, everything Google or Bing shows after a search.
- **Featured snippet**: the boxed answer at the top of some Google results, quoted from one web page with a link.
- **People Also Ask (PAA)**: the expandable box of related questions in Google results.
- **Knowledge panel**: the fact box about a business, person or thing, usually on the right on desktop.
- **Local pack / map pack**: the map with three businesses shown for local searches.
- **Structured data / schema / JSON-LD**: code in the page that labels facts (business name, opening hours, questions and answers) for machines.
- **Rich result**: a search result with extra display (stars, prices, images) that comes from structured data.

## Scope and evidence

AEO overlaps with GEO (see `geo.md`). AEO is about the answer format on the page and the SERP features that show it; GEO is about AI systems that retrieve and cite. Most checks here help both.

Evidence tags used below:

- **[Documented]**: in Google's or Bing's own documentation, or directly testable. A [source] link is given next to key claims.
- **[Heuristic]**: practitioner observation. Useful defaults, not rules. Every number in a heuristic is a **(rule of thumb)**.

Answer lengths such as "40-60 words" (rule of thumb) come from observed featured-snippet lengths (paragraph snippets often show roughly 40-60 words, about 300 characters). Google publishes no required length; it only says featured snippets need "enough displayable text" [source](https://developers.google.com/search/docs/appearance/featured-snippets).

## Key current facts about Google features [Documented, checked 2026-12-12; verify before each audit]

- **FAQ rich results: retired for all sites.** Limited to well-known authoritative government and health sites from August 2023 [source](https://developers.google.com/search/blog/2023/08/howto-faq-changes), then switched off entirely: Google's FAQPage documentation states "This feature will no longer appear in Google Search starting May 7, 2026", and in June 2026 that "The FAQ rich result feature is no longer shown in Google Search results" [source](https://developers.google.com/search/docs/appearance/structured-data/faqpage). Trade press reports that the Search Console FAQ report and Rich Results Test support were removed in June 2026 and Search Console API support in August 2026 (not confirmed on a Google page we could read). The `FAQPage` vocabulary itself is still valid schema.org, and sites are not required to remove accurate markup. Never promise FAQ rich results. See `schema.md` for the full list of retired rich-result types.
- **HowTo rich results: removed in 2023.** Google stopped showing them on mobile in August 2023 and on desktop from 13 September 2023 [source](https://developers.google.com/search/blog/2023/08/howto-faq-changes). The schema type is still valid vocabulary but produces no Google rich result; it no longer appears in Google's structured data gallery [source](https://developers.google.com/search/docs/appearance/structured-data/search-gallery).
- **QAPage (Q&A)**: still in Google's gallery [source](https://developers.google.com/search/docs/appearance/structured-data/search-gallery). For pages where users submit answers to one question (forums, community Q&A). Not for publisher-written FAQs.
- **Speakable**: still listed, still **beta**. Works only for news content (marked on `Article` or `WebPage`), for users in the US with Google Home devices set to English, and for English-language publishers [source](https://developers.google.com/search/docs/appearance/structured-data/speakable). Not a general voice-search lever.
- **Featured snippets**: Google's systems choose them; you cannot mark a page as one. Clicking a featured snippet scrolls the user to the quoted passage. Opt out with `nosnippet` (removes all snippets, guaranteed) or make featured snippets less likely with a low `max-snippet`; `data-nosnippet` keeps a marked passage out [source](https://developers.google.com/search/docs/appearance/featured-snippets). Google's Search Liaison announced in January 2020 that a page shown in the featured snippet is not repeated as a regular page-one result ("deduplication"); this is not in the current documentation, so re-check the live SERP.
- **AI Overviews and AI Mode** reuse the same snippet controls: `nosnippet` and `max-snippet` also limit use as direct input for AI Overviews and AI Mode [source](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag). A separate Search Console setting can exclude a site from Google's generative AI features (details in `geo.md`, check 5).
- **People Also Ask**: Google publishes no documentation on how PAA questions or answers are chosen. Everything about PAA below is [Heuristic].
- Visible FAQ sections remain useful content even without rich results. Keep `FAQPage` markup only where it accurately describes visible content; there is no need to rip out valid markup, and no SERP reason to add it.

## Checklist

Each check: what, how to verify, pass/fail, fix, severity. Every High or Critical check has a "How to fix, step by step" block.

### A. Answer-first formatting

1. **Direct answer under every question heading**
   - Verify: on the live page or in the source, read the first paragraph after each H2/H3 phrased as a question.
   - Pass: the first sentence answers the question; the first paragraph is a complete answer of roughly 40-60 words (rule of thumb). Fail: background first, answer later, or the heading's question is never answered explicitly.
   - Severity: High.
   - How to fix, step by step:
     1. List each question heading on the page.
     2. For each one, write the shortest true answer (one sentence) before writing anything else.
     3. Expand it to 40-60 words with the single most useful detail: a number, a condition, or the main exception (rule of thumb).
     4. Put that block directly under the heading. Move history, stories and sales copy below it.
     5. Read the block aloud with the heading hidden; it should still make sense.

   Answer block template (paragraph type):

   ```
   <h2>[Question in the searcher's words]?</h2>
   <p>[Subject] [is / costs / takes / should be] [direct answer: number, range,
   yes/no, or definition] [for whom / when]. [One sentence with the main reason
   or exception]. [Optional: date or source if the fact can change].</p>
   <!-- then: detail, steps, table, examples, sources -->
   ```

   Answer block template (list type, for "how to" and "steps" questions):

   ```
   <h2>How do you [task]?</h2>
   <p>To [task], [one-sentence summary of the method]. It takes about [time].</p>
   <ol>
     <li>[Verb] [object] ...</li>
     <li>[Verb] [object] ...</li>
     <li>[Verb] [object] ...</li>
   </ol>
   ```

2. **Answer restates the question's subject**
   - Verify: does the answer start with the subject ("A Roth IRA is...", "To reset a router, ...") rather than "It is..." or "Yes."?
   - Pass: answer reads correctly when lifted out alone. Fail: depends on the heading for meaning.
   - Fix: restate the subject in the first clause.
   - Severity: Medium.

3. **Definition pattern for "what is" queries**
   - Verify: a single sentence of the form "X is a [category] that [distinguishing feature]".
   - Pass: present near the top. Fail: definition spread over several paragraphs.
   - Severity: Medium.

4. **Summary at the top of long pages**
   - Verify: long guides (over about 1,500 words, rule of thumb) have a short summary or key-takeaways block near the top.
   - Pass: 3-5 factual bullets or a short paragraph. Fail: none.
   - Severity: Low.

5. **Readability**
   - Verify: short sentences, plain words, jargon explained. A readability tool is a rough check only.
   - Pass: a non-expert can understand the answer block. Fail: dense, jargon-heavy answer.
   - Severity: Low.

### B. Question-based headings and structure

6. **Headings mirror real questions**
   - Verify: compare H2/H3s with the questions collected in section F (PAA, autocomplete, forums, support tickets).
   - Pass: key headings use the searcher's wording ("How long does X take?"). Fail: clever or vague headings ("The journey begins").
   - Fix: rename headings to the question; keep one question per section. Examples:

   | Before (vague) | After (question in searcher wording) |
   |---|---|
   | Our Thoughts on Timing | When is the best time to overseed a lawn? |
   | Pricing Philosophy | How much does a website redesign cost? |
   | The Process | How long does a kitchen remodel take? |
   | Things to Consider | Is a heat pump worth it in a cold climate? |
   | Getting Started | How do I book a first appointment? |
   | Our Coverage | Which areas of Manchester do you cover? |
   | Comparison | Invisalign vs braces: which is faster? |
   | Troubleshooting | Why is my boiler losing pressure? |

   Keep headings honest: only use a question heading if the section really answers it.
   - Severity: Medium.

7. **Logical heading hierarchy**
   - Verify: one H1, H2s for main questions, H3s for sub-questions; inspect the HTML, not the visual styling.
   - Pass: clean outline. Fail: skipped levels, headings used only for styling, questions in bold `<p>` instead of headings.
   - Severity: Medium.

8. **Semantic HTML for answers**
   - Verify: steps use `<ol>`, unordered sets use `<ul>`, comparisons use `<table>` with header cells; content is in the server HTML, not injected only by JavaScript, not inside images.
   - Pass: as described. Fail: steps as paragraphs, tables as images or `<div>` grids.
   - Severity: Medium.

9. **Answers not hidden**
   - Verify: content inside accordions/tabs is in the HTML on page load (Google indexes it; content fetched only when someone clicks may not be).
   - Pass: present in initial HTML. Fail: fetched on interaction.
   - Severity: Medium.

### C. Featured snippets and People Also Ask

Snippet types and their format:

| Type | Triggered by | Format that tends to win [Heuristic] |
|---|---|---|
| Paragraph | what / why / who / definition | 40-60 word answer directly under the question heading (rule of thumb) |
| List | how to / steps / best / types | `<ol>` or `<ul>` of 4-8 items (rule of thumb), each item starting with a verb or the item name, under a matching heading |
| Table | compare / prices / specs / vs | HTML `<table>`, 3-5 columns, clear header row, consistent units |
| Video | how-to with visual steps | YouTube video with chapters and an accurate transcript |

10. **Snippet opportunities identified**
    - Verify: for target queries, check the live SERP (or a rank tracker) for an existing snippet and its owner; note format and length.
    - Pass: each priority query has a noted snippet type and target page. Fail: not analysed.
    - Severity: Medium.

11. **Page matches the snippet format**
    - Verify: compare the target page's answer block with the current snippet's format.
    - Pass: same format, more precise or more current. Fail: paragraph answer for a list snippet, or no answer block at all.
    - Severity: High for queries ranking 1-10; Medium otherwise (snippets are almost always taken from page-one results [Heuristic]).
    - How to fix, step by step:
      1. Search the query in a private window and screenshot the snippet: type (paragraph, list, table, video), length, and which page owns it.
      2. Find the section on your page that answers the same question (or add one, with a matching question heading).
      3. Rewrite the block in the same format, using the templates in check 1. For lists, keep the steps in a real `<ol>`; for tables, a real `<table>` with a header row.
      4. Make it better than the current snippet: more precise numbers, more current date, clearer first sentence.
      5. Long lists get cut off in snippets; put the total in the heading or intro ("7 steps to...").
      6. Check that no `nosnippet`, low `max-snippet` or `data-nosnippet` blocks the section.
      7. Request indexing in Search Console and re-check the SERP after 2-6 weeks (rule of thumb).

12. **People Also Ask coverage**
    - Verify: expand PAA for the head query, collect 10-20 questions; check whether the page or cluster answers each.
    - Pass: important PAA questions answered by a heading plus a concise answer. Fail: gaps.
    - Fix: add sections to the main page for close questions; create supporting pages for clearly different ones.
    - Severity: Medium.

### D. FAQ and HowTo usage

13. **FAQ sections earn their place**
    - Verify: FAQ answers are real customer questions, not keyword lists; answers are specific; questions are not duplicated across many pages.
    - Pass: unique, useful Q&A. Fail: boilerplate FAQs repeated sitewide or thin one-line answers.
    - Severity: Medium.

14. **FAQPage / HowTo markup is honest and current**
    - Verify: JSON-LD matches visible text exactly; only one FAQPage block per page; validate with the Schema.org validator (the Rich Results Test no longer reports FAQ or HowTo results).
    - Pass: valid and matching, with no claim to the client that it will produce rich results. Fail: markup describing hidden content, or recommendations built on retired rich results.
    - Fix: keep accurate markup if harmless; for user-generated Q&A use `QAPage`; for steps rely on clean `<ol>` structure.
    - Severity: Low (Medium if markup contradicts the page: Google says a structured data issue "can result in a manual action", which removes rich-result eligibility for the page [source](https://developers.google.com/search/docs/appearance/structured-data/sd-policies)).

### E. Voice search

Voice assistants usually read a single answer, often drawn from a featured snippet, a knowledge panel or a local listing [Heuristic]. Google's only voice-specific markup, Speakable, is a beta for US English news publishers (see "Key current facts").

15. **Conversational long-tail questions covered**
    - Verify: query set includes full-sentence questions ("what time does X close on Sunday", "how do I...").
    - Pass: these have short answer blocks of one or two spoken sentences. Fail: only head terms targeted.
    - Severity: Low.

16. **Answers survive being read aloud**
    - Verify: read the answer block aloud; it should make sense without visuals, tables or "see below".
    - Pass: clear in about 20-30 seconds (rule of thumb). Fail: depends on a chart or link.
    - Severity: Low.

17. **Fast, mobile-friendly pages**
    - Verify: Core Web Vitals and mobile usability (see the performance reference).
    - Severity: Medium.

### F. Keyword and question intent mapping

18. **Question inventory**
    - Collect questions from: PAA, autocomplete, related searches, Search Console queries containing who/what/why/how/can/does/vs, Reddit and forum threads, support tickets, sales-call notes, on-site search logs.
    - Pass: an inventory of at least 30-100 questions for the topic (rule of thumb) with the source noted. Fail: keywords only.
    - Severity: Medium.

    Question inventory sheet (copy as spreadsheet columns):

    ```
    question (exact wording),source (PAA/autocomplete/GSC/Reddit/support/sales/site search),date_found,intent,format (paragraph/list/table/video/tool),target_url,status (answered/weak/missing)
    ```

    Example rows for a plumber: "how much does it cost to unblock a drain" (GSC, commercial, paragraph + table, /drain-unblocking/, weak); "why is my boiler losing pressure" (PAA, informational, list, /boiler-pressure/, missing).

19. **Each question classified and mapped**
    - Classify intent: informational (wants to learn), comparative/commercial (choosing between options), transactional (ready to buy or book), navigational (looking for a specific site), local (wants something nearby). Assign one target URL and the answer format (paragraph, list, table, video, tool).
    - Pass: one primary page per question cluster; no two pages competing for the same question. Fail: cannibalisation (two of your own pages competing; verify in Search Console: multiple URLs alternating for one query).
    - Severity: Medium (High when cannibalisation splits a page-one query).
    - How to fix, step by step (when High):
      1. In Search Console, filter Performance by the query and open the Pages tab to see which URLs get impressions.
      2. Pick the stronger page (more clicks, better links, better match to intent) as the keeper.
      3. Merge the useful content of the weaker page into the keeper.
      4. 301-redirect the weaker URL to the keeper, or rewrite it to target a clearly different question.
      5. Update internal links to point to the keeper; re-check the query after 4-8 weeks (rule of thumb).

20. **Format matches intent**
    - Verify: check what the live SERP shows for the query (snippet type, video, local pack, product grid) and whether the mapped page matches.
    - Pass: page type matches the dominant result type. Fail: a blog post targeting a query where Google shows only product or local results.
    - Severity: High.
    - How to fix, step by step:
      1. Search the query privately and note the top 10 result types (guide, product page, category page, local pack, video, tool).
      2. If most results are a different type from your page, decide: change the page type (e.g. turn the blog post into a service page with prices and a booking button) or target a different query that matches your page.
      3. Link the informational post to the commercial page (and back) so each serves its own intent.
      4. Update the mapping sheet so the query points to the right URL.

### G. Entity and knowledge-panel optimization

21. **Entity is unambiguous**
    - Verify: Organization or Person JSON-LD with `name`, `url`, `logo`, `sameAs` (official social profiles, Wikidata, Wikipedia, Crunchbase, LinkedIn); a clear About page stating who, what, where, since when.
    - Pass: consistent facts across site, schema and profiles. Fail: conflicting names, addresses or descriptions.
    - Severity: Medium.

22. **Knowledge panel state**
    - Verify: search the brand or person name; check whether a knowledge panel appears and whether facts are right. If it appears, the person or organisation can get verified with Google and then use "Suggest edits" on the panel; Google reviews feedback and may decline changes it cannot verify [source](https://support.google.com/knowledgepanel/answer/7534842).
    - Pass: correct, claimed panel. Fail: wrong facts or no panel where one would be expected.
    - Fix: correct the sources (Wikidata, Wikipedia via talk-page requests, official site, major profiles); suggest edits once verified. Google does not create or delete panels by request.
    - Severity: Medium.

23. **Entity mentions within content**
    - Verify: pages name related entities explicitly (people, products, places, standards) and link to authoritative pages about them.
    - Pass: precise naming. Fail: vague references ("the platform", "this method").
    - Severity: Low.

### H. Google Business Profile and local answers

Local answers (map pack, "near me", voice "where is the nearest") draw heavily on Google Business Profile (GBP). Google states that local results are based mainly on **relevance, distance and prominence**, that complete and accurate information, verification, reviews and photos help, and that "There's no way to request or pay for a better local ranking on Google" [Documented] [source](https://support.google.com/business/answer/7091). Google also says GBP data can help local businesses appear in its AI responses [Documented] [source](https://developers.google.com/search/docs/appearance/ai-features).

24. **Profile claimed, verified and complete**
    - Verify: the owner checks the GBP dashboard: verified status, primary category, secondary categories, hours (including holiday hours), service area or address, phone, website URL, attributes, services/products, photos.
    - Pass: complete and current. Fail: unverified, missing hours, wrong category.
    - Severity: Critical for local businesses.
    - How to fix, step by step:
      1. Sign in at business.google.com with the business owner's Google account (the owner signs in; never share passwords with an agency or tool).
      2. If the profile is unclaimed, claim it and complete verification (Google chooses the method: postcard, phone, email or video).
      3. Choose the most specific accurate primary category (e.g. "Emergency locksmith service", not "Locksmith", if that is what you mainly do); add a few relevant secondary categories.
      4. Fill in hours, holiday hours, phone, website, service areas or address, attributes, services with short descriptions, and products if eligible.
      5. Add real photos (exterior, interior, team, work examples) and keep adding a few each month (rule of thumb).
      6. Make the business name match the real-world name exactly; adding keywords to the name breaks Google's guidelines.
      7. Re-check the public profile in Google Search and Maps after a few days.

25. **NAP consistency**
    - Verify: name, address and phone (NAP) match exactly across website (footer, contact page, `LocalBusiness` schema), GBP, Apple Business Connect, Bing Places, Yelp and key directories.
    - Pass: identical. Fail: old addresses, tracking numbers in some places, name variants.
    - Severity: High.
    - How to fix, step by step:
      1. Write the one official version: exact business name, address in the same format, one main phone number.
      2. Update the website footer, contact page and `LocalBusiness` schema to match.
      3. Update GBP, Apple Business Connect, Bing Places (can import from GBP), Yelp, Facebook, and the top industry directories.
      4. Search for the old address and old phone number in quotes; fix or request removal of each listing found.
      5. Keep a sheet of every listing URL and its login owner so the next change takes one afternoon.

26. **Reviews and responses**
    - Verify: review count, recency and owner replies compared with the top local competitors.
    - Pass: steady flow of genuine reviews with replies. Fail: stale or unanswered. Never buy, fake or "gate" reviews (only asking happy customers); this breaks Google policy and consumer-protection law in many places.
    - Severity: High.
    - How to fix, step by step:
      1. Get the review link from the GBP dashboard ("Ask for reviews").
      2. Ask every customer, not just happy ones, at a natural moment (after the job, on the invoice, in a follow-up email or text).
      3. Reply to every review within a few days (rule of thumb): thank positive reviewers by name and service; answer negative ones calmly, state the facts, and offer to continue offline.
      4. Never offer discounts or gifts for reviews.
      5. Track count, average rating and reply rate monthly against two competitors.

   Review reply templates (edit to sound like you; never copy the same reply everywhere):

   ```
   Positive:
   Thanks, [first name]! We're glad the [service] at your [place/house] went well.
   [Staff name] will be pleased to hear it. See you next [season/time].

   Negative:
   Hi [first name], thank you for telling us, and sorry about [specific issue].
   [One factual sentence: what happened or what we have changed.]
   We'd like to put this right: please call [name] on [number] or email [address].

   No text, star rating only:
   Thank you for the [n]-star rating, [first name]. We appreciate you choosing [brand].
   ```

27. **Local landing pages answer local questions**
    - Verify: location or service-area pages state services, prices or ranges, hours, parking/access, areas served, with `LocalBusiness` schema matching GBP.
    - Pass: unique, useful content per location. Fail: "doorway" pages where only the city name is swapped.
    - Severity: Medium.

28. **GBP posts and customer questions**
    - Verify: whether posts are current. The GBP Q&A feature is being retired: Google discontinued the Business Profile Q&A API on 3 November 2025 [source](https://developers.google.com/my-business/content/qanda/change-log), and trade press reports that public Q&A in Maps is being replaced by an AI "Ask" feature that answers from profile details and reviews (not confirmed on a Google page we could read). So the way to "answer" common questions now is to put the facts in the profile itself (services, attributes, hours, description) and on the website.
    - Severity: Low.

### I. Internal linking for topical authority

29. **Hub and spoke clusters**
    - Verify: crawl the site (any crawler) and map links: does each topic have a hub page linking to all supporting question pages, and does each supporting page link back to the hub and to closely related siblings?
    - Pass: complete two-way cluster linking. Fail: orphan pages (no internal links pointing to them) or hubs missing spokes.
    - Severity: High for orphans; Medium otherwise.
    - How to fix, step by step (orphans):
      1. Export the crawl list of pages with zero internal inlinks, and compare with the sitemap and Search Console to find pages the crawler missed.
      2. For each orphan, decide: keep (it answers a real question), merge into a stronger page, or remove with a redirect.
      3. Link every kept page from its hub page and from 2-3 closely related pages (rule of thumb), using the question words as link text.
      4. Add a link back from the page to its hub.
      5. Re-crawl to confirm zero orphans among pages you want found.

30. **Descriptive anchor text**
    - Verify: links to answer pages use the question or topic words, not "click here" or "read more".
    - Pass: descriptive, varied, natural link text. Fail: generic link text, or the same exact-match phrase repeated hundreds of times.
    - Severity: Low.

31. **Click depth**
    - Verify: important answer pages reachable within three clicks of the home page (rule of thumb).
    - Severity: Medium.

### J. Competitor answer-gap analysis

32. **Gap analysis done for priority topics**
    - Steps:
      1. List 20-50 priority questions from section F.
      2. For each, record who owns the featured snippet, which domains appear in PAA answers, which appear in AI Overviews or AI answers (manual checks, see `geo.md` section G), and whether your site ranks.
      3. For each competitor answer, note format, length, specificity (numbers, steps, examples), freshness and sources.
      4. Classify gaps: missing (no page), weak (page exists, answer buried or vague), format mismatch, outdated, or authority gap (answer is good but competitors have stronger links or brand).
      5. Prioritise by business value times effort; fix missing and weak first, they usually move fastest.
    - Pass: documented gap table with owner and next action per row. Fail: no comparison.
    - Severity: Medium.

    Gap table columns (copy into a spreadsheet):

    ```
    question,search_volume_or_priority,snippet_owner,snippet_type,our_url,our_position,in_PAA(y/n),in_AI_answer(y/n),gap_type(missing/weak/format/outdated/authority),fix,owner,due_date,status
    ```

### K. Content restructuring workflow

1. Pick the page and its target question cluster (from F).
2. Pull the current SERP: snippet type, PAA questions, competitor answers.
3. Outline: H1 = main question; H2s = the top sub-questions in searcher wording, ordered by intent (what, why, how, cost, compare, problems).
4. Under each H2 write the answer block first (40-60 words, or a list or table; rule of thumb), then supporting detail, examples, data and sources.
5. Add a key-takeaways block at the top for long pages, and a short FAQ only for genuine leftover questions.
6. Add internal links to the hub and siblings; add accurate schema (`Article` with author and dates; `Organization` by `@id`).
7. Update `dateModified` only when content changed meaningfully. Request indexing in Search Console.
8. Re-check snippet, PAA and AI answer presence after 2-6 weeks (rule of thumb) and log the result.

Before:

```html
<h2>Our Thoughts on Timing</h2>
<p>Every lawn is different, and there are many things to think about.
Over our 20 years in business we have seen it all. Weather plays a role,
as does grass type. In general, many experts agree that autumn can be a
good choice for a lot of people in many regions.</p>
```

Problems: vague heading, no direct answer, no numbers, no named subject, answer hedged at the end.

After:

```html
<h2>When is the best time to overseed a lawn?</h2>
<p>The best time to overseed a cool-season lawn (fescue, ryegrass,
bluegrass) is early autumn, when soil is 10-18 C (50-65 F) and about
6 weeks remain before the first frost. Warm-season grasses such as
Bermuda and zoysia should be overseeded in late spring instead, once
soil stays above 18 C (65 F).</p>
<table>
  <thead><tr><th>Grass type</th><th>Best window</th><th>Soil temperature</th></tr></thead>
  <tbody>
    <tr><td>Cool-season</td><td>Late Aug - early Oct</td><td>10-18 C</td></tr>
    <tr><td>Warm-season</td><td>Late May - June</td><td>Above 18 C</td></tr>
  </tbody>
</table>
```

The answer paragraph is about 50 words, names the subject, gives numbers, and works when read aloud; the table serves table-snippet and comparison queries. The figures are illustrative: verify facts like these against an authoritative source (e.g. a university extension service) and cite it on the page.

### L. Quick-start order for a small business

If time is short, work in this order (each step links to the checks above):

1. Google Business Profile complete and verified (24), NAP consistent (25), review routine started (26). Local businesses only.
2. Fix any `noindex`, `nosnippet` or low `max-snippet` on key pages (see "Key current facts" and `geo.md` check 5).
3. Collect 30 real customer questions (18) and map each to one page (19).
4. Rewrite headings on the 5 most important pages as questions (6) and put an answer block under each (1).
5. Match the format Google already shows for your top queries: paragraph, list or table (11, 20).
6. Link every answer page from its hub page and fix orphans (29).
7. Re-check the SERP, PAA and AI answers after 4-6 weeks (rule of thumb) and log what changed.

## Worked example (report format)

**Finding AEO-1: Pricing answer buried on the main service page (High)**

- **Evidence**: Query "how much does a gutter cleaning cost in Bristol" (Search Console: 1,900 impressions in the last 3 months, average position 6.4, CTR 0.9%). The live SERP shows a paragraph featured snippet owned by a competitor ("Gutter cleaning in Bristol typically costs £60-£120..."). Our page `/gutter-cleaning-bristol/` has the H2 "Why Choose Us" followed by 220 words about company history; the price ("from £65") appears only in paragraph four. PAA shows "How often should gutters be cleaned?" and "Can I clean gutters myself?"; neither is answered on our page. No `nosnippet` or `max-snippet` restrictions found.
- **Why it matters**: Google cannot lift a clear price answer from our page, so the competitor gets the answer box and most of the clicks even though we rank on page one.
- **Fix**:
  1. Add an H2 "How much does gutter cleaning cost in Bristol?" near the top.
  2. Under it, a 45-word answer block: "Gutter cleaning in Bristol costs £65-£140 in 2026 with [brand], depending on house size: £65 for a terraced house, £90 for a semi-detached, £140 for a large detached house. The price includes downpipe flushing and before-and-after photos." (use the real prices).
  3. Add a 3-row price table (house type, price, typical time).
  4. Add H2s with short answer blocks for the two PAA questions.
  5. Request indexing in Search Console.
- **How to verify**: view source to confirm the new block is in the initial HTML; re-check the SERP weekly for 6 weeks (private window, same location); in Search Console compare CTR and position for the query (28 days before vs 28 days after); log whether our page appears in the snippet, PAA and AI Overview.

## AEO scoring (optional, 0-100)

| Area | Weight | Checks |
|---|---|---|
| Answer-first formatting | 25% | 1-5 |
| Question structure and semantic HTML | 15% | 6-9 |
| Snippet and PAA coverage | 20% | 10-12 |
| Intent mapping and gaps | 15% | 18-20, 32 |
| Entity and local (use local weights only for local businesses; otherwise fold into entity) | 15% | 21-28 |
| Internal linking | 10% | 29-31 |

FAQ/HowTo markup (13-14) and voice checks (15-17) are reported as findings but carry little weight, because their direct SERP benefit is limited or retired. Per category: a Critical fail caps it at 30; each High fail subtracts 20; Medium 10; Low 5.

## Sources (checked 2026-12-12)

- Google, FAQPage structured data (deprecation notices of May and June 2026): https://developers.google.com/search/docs/appearance/structured-data/faqpage
- Google Search Central blog, Changes to HowTo and FAQ rich results (August 2023, updated September 2023): https://developers.google.com/search/blog/2023/08/howto-faq-changes
- Google, structured data search gallery: https://developers.google.com/search/docs/appearance/structured-data/search-gallery
- Google, Speakable (beta): https://developers.google.com/search/docs/appearance/structured-data/speakable
- Google, structured data general guidelines and manual actions: https://developers.google.com/search/docs/appearance/structured-data/sd-policies
- Google, featured snippets and your website: https://developers.google.com/search/docs/appearance/featured-snippets
- Google, robots meta tag, data-nosnippet and X-Robots-Tag: https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag
- Google, AI features and your website: https://developers.google.com/search/docs/appearance/ai-features
- Google Business Profile Help, tips to improve local ranking: https://support.google.com/business/answer/7091
- Google Knowledge Panel Help, submit feedback on content about you: https://support.google.com/knowledgepanel/answer/7534842
- Google Business Profile APIs, Q&A API change log (discontinued 3 November 2025): https://developers.google.com/my-business/content/qanda/change-log
