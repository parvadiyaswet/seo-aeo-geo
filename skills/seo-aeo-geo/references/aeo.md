# AEO: Answer Engine Optimization

Purpose: shape pages so search and answer surfaces (featured snippets, People Also Ask, knowledge panels, local packs, voice assistants and AI summaries) can lift a correct, complete answer from them.

## Scope and evidence

AEO overlaps with GEO (see `geo.md`). AEO is about the answer format on the page and the SERP features that show it; GEO is about AI systems that retrieve and cite. Most checks here help both.

Evidence tags used below:

- **[Documented]**: in Google's or Bing's own documentation, or directly testable.
- **[Heuristic]**: practitioner observation. Useful defaults, not rules.

Answer lengths such as "40-60 words" come from observed featured-snippet lengths (paragraph snippets typically show roughly 40-60 words or about 300 characters). They are a good default, not a Google requirement.

## Key current facts about Google features [Documented, verify before each audit]

- **FAQ rich results**: limited to authoritative government and health sites from August 2023, then retired for all sites on 7 May 2026. Google still reads `FAQPage` markup to understand a page, but it no longer produces a rich result for anyone. Never promise FAQ rich results. See `schema.md` for the full list of retired rich-result types.
- **HowTo rich results**: removed (mobile and desktop) in 2023. The schema type is still valid vocabulary but produces no Google rich result.
- **QAPage**: still supported for pages where users submit answers to one question (forums, community Q&A). Not for publisher-written FAQs.
- **Speakable**: beta, limited to news content and specific regions and languages. Not a general voice-search lever.
- **Featured snippets**: a page in the featured snippet is not repeated as a regular result on page one (deduplication since 2020). Opt-out via `nosnippet`, `data-nosnippet`, `max-snippet`.
- Visible FAQ sections remain useful content even without rich results. Keep `FAQPage` markup only where it accurately describes visible content; there is no need to rip out valid markup, and no SERP reason to add it.

## Checklist

Each check: what, how to verify, pass/fail, fix, severity.

### A. Answer-first formatting

1. **Direct answer under every question heading**
   - Verify: on the live page or in the source, read the first paragraph after each H2/H3 phrased as a question.
   - Pass: the first sentence answers the question; the first paragraph is a complete answer of roughly 40-60 words. Fail: background first, answer later, or the heading's question is never answered explicitly.
   - Fix: write a short answer block first, then detail, examples and caveats.
   - Severity: High.

2. **Answer restates the question's subject**
   - Verify: does the answer start with the subject ("A Roth IRA is...", "To reset a router, ...") rather than "It is..." or "Yes."?
   - Pass: answer reads correctly when lifted out alone. Fail: depends on the heading for meaning.
   - Fix: restate the entity in the first clause.
   - Severity: Medium.

3. **Definition pattern for "what is" queries**
   - Verify: a single sentence of the form "X is a [category] that [distinguishing feature]".
   - Pass: present near the top. Fail: definition spread over several paragraphs.
   - Severity: Medium.

4. **Summary at the top of long pages**
   - Verify: long guides (over about 1,500 words) have a TL;DR or key-takeaways block above the fold.
   - Pass: 3-5 factual bullets or a short paragraph. Fail: none.
   - Severity: Low.

5. **Readability**
   - Verify: short sentences, plain words, jargon defined. A readability tool is a rough check only.
   - Pass: a non-expert can understand the answer block. Fail: dense, jargon-heavy answer.
   - Severity: Low.

### B. Question-based headings and structure

6. **Headings mirror real questions**
   - Verify: compare H2/H3s with the questions collected in section F (PAA, autocomplete, forums, support tickets).
   - Pass: key headings use the searcher's wording ("How long does X take?"). Fail: clever or vague headings ("The journey begins").
   - Fix: rename headings to the question; keep one question per section.
   - Severity: Medium.

7. **Logical heading hierarchy**
   - Verify: one H1, H2s for main questions, H3s for sub-questions; inspect the DOM, not visual styling.
   - Pass: clean outline. Fail: skipped levels, headings used for styling, questions in bold `<p>` instead of headings.
   - Severity: Medium.

8. **Semantic HTML for answers**
   - Verify: steps use `<ol>`, unordered sets use `<ul>`, comparisons use `<table>` with header cells; content is in the server HTML, not injected only by JS, not inside images.
   - Pass: as described. Fail: steps as paragraphs, tables as images or div grids.
   - Severity: Medium.

9. **Answers not hidden**
   - Verify: content inside accordions/tabs is in the HTML on load (Google indexes it; content loaded only on click may not be).
   - Pass: present in initial HTML. Fail: fetched on interaction.
   - Severity: Medium.

### C. Featured snippets and People Also Ask

Snippet types and their format:

| Type | Triggered by | Format that tends to win [Heuristic] |
|---|---|---|
| Paragraph | what / why / who / definition | 40-60 word answer directly under the question heading |
| List | how to / steps / best / types | `<ol>` or `<ul>` of 4-8 items, each item starting with a verb or the item name, under a matching heading |
| Table | compare / prices / specs / vs | HTML `<table>`, 3-5 columns, clear header row, consistent units |
| Video | how-to with visual steps | YouTube video with chapters and an accurate transcript |

10. **Snippet opportunities identified**
    - Verify: for target queries, check the live SERP (or a rank tracker) for an existing snippet and its owner; note format and length.
    - Pass: each priority query has a noted snippet type and target page. Fail: not analysed.
    - Severity: Medium.

11. **Page matches the snippet format**
    - Verify: compare the target page's answer block with the current snippet's format.
    - Pass: same format, more precise or more current. Fail: paragraph answer for a list snippet, or no block at all.
    - Fix: rewrite the block in the right format; keep it accurate and complete within the visible length (lists truncate after about 8 items, so put a "more" item count in the heading).
    - Severity: High for queries ranking 1-10; Medium otherwise (snippets are almost always taken from page-one results).

12. **People Also Ask coverage**
    - Verify: expand PAA for the head query, collect 10-20 questions; check whether the page or cluster answers each.
    - Pass: important PAA questions answered by a heading plus a concise answer. Fail: gaps.
    - Fix: add sections to the main page for close questions; create supporting pages for distinct ones.
    - Severity: Medium.

### D. FAQ and HowTo usage

13. **FAQ sections earn their place**
    - Verify: FAQ answers are real customer questions, not keyword lists; answers are specific; questions are not duplicated across many pages.
    - Pass: unique, useful Q&A. Fail: boilerplate FAQs repeated sitewide or thin one-line answers.
    - Severity: Medium.

14. **FAQPage / HowTo markup is honest and current**
    - Verify: JSON-LD matches visible text exactly; only one FAQPage block per page; validate with the Rich Results Test and the Schema.org validator.
    - Pass: valid and matching, with no claim to the client that it will produce rich results. Fail: markup describing hidden content, or recommendations built on retired rich results.
    - Fix: keep accurate markup if harmless; for user-generated Q&A use `QAPage`; for steps rely on clean `<ol>` structure.
    - Severity: Low (Medium if markup contradicts the page, which risks a manual action for spammy structured data).

### E. Voice search

Voice assistants read a single answer, often from a featured snippet, a knowledge panel or a local listing [Heuristic for snippets, Documented for local listings in Google Assistant and Maps].

15. **Conversational long-tail questions covered**
    - Verify: query set includes full-sentence questions ("what time does X close on Sunday", "how do I...").
    - Pass: these have short answer blocks of one or two spoken sentences. Fail: only head terms targeted.
    - Severity: Low.

16. **Answers survive being read aloud**
    - Verify: read the answer block aloud; it should make sense without visuals, tables or "see below".
    - Pass: clear in about 20-30 seconds. Fail: depends on a chart or link.
    - Severity: Low.

17. **Fast, mobile-friendly pages**
    - Verify: Core Web Vitals and mobile usability (see the performance reference).
    - Severity: Medium.

### F. Keyword and question intent mapping

18. **Question inventory**
    - Collect questions from: PAA, autocomplete, related searches, Search Console queries containing who/what/why/how/can/does/vs, Reddit and forum threads, support tickets, sales-call notes, on-site search logs.
    - Pass: an inventory of at least 30-100 questions for the topic with source noted. Fail: keywords only.
    - Severity: Medium.

19. **Each question classified and mapped**
    - Classify intent: informational, comparative/commercial, transactional, navigational, local. Assign one target URL and the answer format (paragraph, list, table, video, tool).
    - Pass: one primary page per question cluster; no two pages competing for the same question. Fail: cannibalisation (verify with Search Console: multiple URLs alternating for one query).
    - Fix: merge or differentiate pages; redirect duplicates.
    - Severity: Medium (High when cannibalisation splits a page-one query).

20. **Format matches intent**
    - Verify: check what the live SERP shows for the query (snippet type, video, local pack, product grid) and whether the mapped page matches.
    - Pass: page type matches the dominant result type. Fail: a blog post targeting a query where Google shows only product or local results.
    - Severity: High.

### G. Entity and knowledge-panel optimization

21. **Entity is unambiguous**
    - Verify: Organization or Person JSON-LD with `name`, `url`, `logo`, `sameAs` (official social profiles, Wikidata, Wikipedia, Crunchbase, LinkedIn); a clear About page stating who, what, where, since when.
    - Pass: consistent facts across site, schema and profiles. Fail: conflicting names, addresses or descriptions.
    - Severity: Medium.

22. **Knowledge panel state**
    - Verify: search the brand or person name; check whether a knowledge panel appears and whether facts are right. If it appears, claim it through Google's verification flow.
    - Pass: correct, claimed panel. Fail: wrong facts or no panel where one would be expected.
    - Fix: correct sources (Wikidata, Wikipedia via talk-page requests, official site, major profiles); use "suggest edits" on a claimed panel. No direct way to create a panel exists.
    - Severity: Medium.

23. **Entity mentions within content**
    - Verify: pages name related entities explicitly (people, products, places, standards) and link to authoritative pages about them.
    - Pass: precise entity naming. Fail: vague references ("the platform", "this method").
    - Severity: Low.

### H. Google Business Profile and local answers

Local answers (map pack, "near me", voice "where is the nearest") draw heavily on Google Business Profile [Documented: relevance, distance and prominence are Google's stated local ranking factors].

24. **Profile claimed, verified and complete**
    - Verify: owner checks GBP dashboard: verified status, primary category, secondary categories, hours (including holiday hours), service area or address, phone, website URL, attributes, services/products, photos.
    - Pass: complete and current. Fail: unverified, missing hours, wrong category.
    - Fix: the most specific accurate primary category matters most.
    - Severity: Critical for local businesses.

25. **NAP consistency**
    - Verify: name, address and phone match exactly across website (footer, contact page, `LocalBusiness` schema), GBP, Apple Business Connect, Bing Places, Yelp and key directories.
    - Pass: identical. Fail: old addresses, tracking numbers in some places, name variants.
    - Severity: High.

26. **Reviews and responses**
    - Verify: review count, recency and owner replies versus top local competitors.
    - Pass: steady flow of genuine reviews with replies. Fail: stale or unanswered. Never buy or gate reviews (against Google policy and consumer-protection law in many places).
    - Severity: High.

27. **Local landing pages answer local questions**
    - Verify: location or service-area pages state services, prices or ranges, hours, parking/access, areas served, with `LocalBusiness` schema matching GBP.
    - Pass: unique, useful per-location content. Fail: doorway pages with only the city name swapped.
    - Severity: Medium.

28. **GBP posts and Q&A features**
    - Verify: whether posts are current and whether the profile's Q&A feature is still offered (Google has been changing it); if offered, seed real common questions with accurate owner answers.
    - Severity: Low.

### I. Internal linking for topical authority

29. **Hub and spoke clusters**
    - Verify: crawl the site (any crawler) and map links: does each topic have a hub page linking to all supporting question pages, and does each supporting page link back to the hub and to closely related siblings?
    - Pass: complete bidirectional cluster linking. Fail: orphan pages (zero internal inlinks) or hubs missing spokes.
    - Severity: High for orphans; Medium otherwise.

30. **Descriptive anchor text**
    - Verify: inlinks to answer pages use the question or topic words, not "click here" or "read more".
    - Pass: descriptive, varied, natural anchors. Fail: generic anchors or exact-match anchors repeated hundreds of times.
    - Severity: Low.

31. **Click depth**
    - Verify: important answer pages reachable within three clicks of the home page.
    - Severity: Medium.

### J. Competitor answer-gap analysis

32. **Gap analysis done for priority topics**
    - Steps:
      1. List 20-50 priority questions from section F.
      2. For each, record who owns the featured snippet, which domains appear in PAA answers, which appear in AI Overviews or AI answers (manual checks, see `geo.md` section G), and whether your site ranks.
      3. For each competitor answer, note format, length, specificity (numbers, steps, examples), freshness and sources.
      4. Classify gaps: missing (no page), weak (page exists, answer buried or vague), format mismatch, outdated, or authority gap (answer is good but competitors have stronger links or brand).
      5. Prioritise by business value times feasibility; fix missing and weak first, they move fastest.
    - Pass: documented gap table with owner and next action per row. Fail: no comparison.
    - Severity: Medium.

### K. Content restructuring workflow

1. Pick the page and its target question cluster (from F).
2. Pull the current SERP: snippet type, PAA questions, competitor answers.
3. Outline: H1 = main question; H2s = the top sub-questions in searcher wording, ordered by intent (what, why, how, cost, compare, problems).
4. Under each H2 write the answer block first (40-60 words, or a list or table), then supporting detail, examples, data and sources.
5. Add a key-takeaways block at the top for long pages, and a short FAQ only for genuine leftover questions.
6. Add internal links to the hub and siblings; add accurate schema (`Article` with author and dates; `Organization` by `@id`).
7. Update `dateModified` only when content changed meaningfully. Request indexing in Search Console.
8. Re-check snippet, PAA and AI answer presence after 2-6 weeks and log the result.

Before:

```html
<h2>Our Thoughts on Timing</h2>
<p>Every lawn is different, and there are many things to think about.
Over our 20 years in business we have seen it all. Weather plays a role,
as does grass type. In general, many experts agree that autumn can be a
good choice for a lot of people in many regions.</p>
```

Problems: vague heading, no direct answer, no numbers, no entity, answer hedged at the end.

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

The answer paragraph is about 50 words, names the entity, gives numbers, and works when read aloud; the table serves table-snippet and comparison queries. Verify facts like these against an authoritative source (e.g. a university extension service) and cite it.

## AEO scoring (optional, 0-100)

| Area | Weight | Checks |
|---|---|---|
| Answer-first formatting | 25% | 1-5 |
| Question structure and semantic HTML | 15% | 6-9 |
| Snippet and PAA coverage | 20% | 10-12 |
| Intent mapping and gaps | 15% | 18-20, 32 |
| Entity and local (use local weights only for local businesses; otherwise fold into entity) | 15% | 21-28 |
| Internal linking | 10% | 29-31 |

FAQ/HowTo markup (13-14) and voice checks (15-17) are reported as findings but carry little weight, because their direct SERP benefit is limited or retired. Per category: Critical fail caps it at 30; High fail minus 20; Medium minus 10; Low minus 5.
