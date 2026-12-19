# Example — Technical SEO Expert, Worked End to End

> **SAMPLE DATA — READ THIS FIRST**
>
> Everything in this file is fictional sample data: the
> store, the domain, every count, score and date. It
> exists to show the shape of a good run — what data to
> fill, how `technical-seo-master` routes the work, how
> findings cite evidence, and how outcomes are stated
> honestly. None of these numbers come from a real site,
> and none of them are results. When you run the pack on
> a real site, your numbers come from your GSC exports,
> your crawl and your logs, dated and sourced — or they
> are marked "not checked".

Better Data. Better Skills. Better Rankings.

## The sample site

**Sample store:** "Northwind Trail Supply" (fictional),
at `sample-northwind.example` (fictional domain). A
mid-size outdoor-gear e-commerce site: category pages,
product pages, a blog, and faceted filters (size, colour,
brand, price) on category listings. Single language
(English), sells in one country. Sample platform: a
hosted commerce CMS with a theme the owner can edit and
apps the owner can install; no direct server access, so
no server logs. That limitation is recorded up front,
not discovered in week 4.

The owner’s complaint, in sample words: "New products
take forever to show in Google, and the category pages
feel slow on phones." Two symptoms. The pack's job is to
turn them into evidenced findings, not to agree with the
diagnosis in advance.

## Step 1 — Data filled first (sample)

Before any analysis, `data/site.json` and the data sheets
are filled with sample facts, each with a sample date and
source. In a real run these come from exports; here they
are invented for illustration and labelled sample.

Sample `data/site.json` (abridged):

```json
{
  "site_name": "Northwind Trail Supply (SAMPLE)",
  "domain": "sample-northwind.example",
  "platform": "Hosted commerce CMS (sample)",
  "languages": ["en"],
  "countries": ["sample single country"],
  "key_templates": [
    { "name": "category", "url_pattern": "/collections/{slug}" },
    { "name": "product", "url_pattern": "/products/{slug}" },
    { "name": "blog article", "url_pattern": "/blogs/journal/{slug}" }
  ],
  "sitemaps": ["https://sample-northwind.example/sitemap.xml (SAMPLE)"],
  "log_access": "none - hosted platform (sample limitation)",
  "deploy_access": "theme editor and app settings; no server config (sample)",
  "notes": "SAMPLE DATA ONLY - fictional store for illustration"
}
```

Sample evidence filed in `data/`:

- **GSC Pages report (sample export, sample date):**
  sample counts — 1,240 indexed pages; not-indexed
  groups include "Alternate page with proper canonical
  tag" (sample: 3,860 URLs), "Crawled - currently not
  indexed" (sample: 612 URLs, mostly product and filter
  URLs), "Discovered - currently not indexed" (sample:
  188 URLs), "Excluded by noindex tag" (sample: 96 URLs),
  "Soft 404" (sample: 41 URLs). These are sample numbers
  showing how groups are recorded, not real counts.
- **GSC Performance (sample, 28-day window):** category
  and product pages carry most sample impressions; blog
  articles bring sample long-tail clicks. Recorded by
  page and query so a same-window comparison is possible
  later.
- **GSC Core Web Vitals (sample):** product template
  flagged "poor" for LCP on mobile in sample field data;
  category template "needs improvement" for CLS in sample
  field data; blog template passing in sample field data.
  Desktop sample field data mostly passing. Recorded per
  template, per device — not as one site-wide score.
- **Crawl export (sample crawl, rendering on, sample
  date):** sample total 6,930 URLs crawled. Sample
  findings in the export: filter combinations make up
  most crawled URLs; 214 sample product URLs have no
  internal links (orphans); 57 sample URLs redirect in
  chains of two or more hops; product pages carry a
  self-referencing canonical in the sample crawl, but
  many filter URLs canonicalise to the base category.
- **Live checks (sample):** robots.txt fetched and filed;
  it blocks `/search` and checkout paths in the sample,
  and — important sample detail — also blocks a
  `/collections/*?` pattern the owner added years ago.
  Sitemap fetched: sample sitemap lists category, product
  and blog URLs, including 63 sample URLs that redirect.
- **Not checked (sample, recorded honestly):** server
  logs (no access on the sample platform), INP causes
  (field data flags the template; lab diagnosis not yet
  run), hreflang (single-language sample site — recorded
  as not applicable, with the reason).

Notice what is *not* in the data: no invented traffic
figures, no ranking positions presented without a query
set and window, no "typical" scores borrowed from other
stores. Gaps are labelled, so the master skill can route
around them.

## Step 2 — technical-seo-master routes the work (sample)

The master skill audits completeness first, then orders
by blocker severity:

1. **Data check.** GSC, crawl, robots.txt and sitemap
   present and dated (sample). Logs unavailable —
   recorded limitation; `log-file-analysis` will use GSC
   crawl stats as a labelled partial substitute. Field
   CWV data present per template. Good enough to start.
2. **Blockers before polish.** The sample symptoms
   (slow indexing of new products, slow category pages)
   are not taken at face value. Indexation blockers route
   first: `indexation-diagnosis`, then
   `crawl-optimization`, `robots-txt-management`,
   `canonical-duplicate-management` and
   `xml-sitemap-optimization`. Performance routes second:
   `core-web-vitals`, then `site-speed-optimization`.
   `javascript-seo`, `structured-data-schema`,
   `https-security-check`, `site-architecture` and
   `internal-linking-audit` fill the middle.
   `hreflang-international-seo` is recorded not
   applicable (sample single-language site).
   `technical-audit-reporting` closes the run.
3. **Priority URL sets.** Product and category templates
   first (they carry the sample business), blog second,
   filter URLs as a crawl-management problem — not as
   pages anyone wants indexed.

## Step 3 — Findings with evidence (sample)

Each finding names the template or URL set, the evidence
and its sample source, and the severity. Sample numbers
below are the sample data from step 1, reused — in a real
run, every number traces to a dated export.

### Finding 1 — Filter URLs are eating the crawl (blocker, sample)

Evidence: sample crawl of 6,930 URLs is dominated by
filter combinations; sample GSC shows 3,860 URLs as
"Alternate page with proper canonical tag" and 612 as
"Crawled - currently not indexed", mostly product and
filter URLs. Interpretation: Google is spending crawl on
near-duplicate filter views while new product pages sit
in "Discovered - currently not indexed" (sample: 188
URLs). The canonicals on filter URLs are doing their job
(they point at the base category), but crawl is still
being spent fetching them. Skills: `crawl-optimization`,
`canonical-duplicate-management`, `robots-txt-management`.

### Finding 2 — An old robots.txt rule blocks category parameters (sample)

Evidence: sample live robots.txt blocks
`/collections/*?`. That stops filter crawling — partly
helpful — but it also means Google cannot fetch those
URLs to see their canonical tags, and the rule was added
for a forgotten reason with no note. It also does nothing
for filter URLs already indexed. Decision needed with
evidence, not habit: keep, narrow or remove, in step with
Finding 1's fix so signals stay consistent. Skill:
`robots-txt-management`.

### Finding 3 — Orphan product pages (sample)

Evidence: sample crawl finds 214 product URLs with no
internal links; they appear in the sitemap and some in
GSC, but no category or related-product module links to
them (sample cause: products added to the catalogue
without being added to a collection). Orphans are slow
to discover, slow to recrawl and weak in internal-link
signals — a direct match for the owner's "new products
take forever" symptom. Skills: `internal-linking-audit`,
`site-architecture`.

### Finding 4 — Sitemap lists redirecting URLs (sample)

Evidence: 63 sample sitemap URLs redirect (old product
slugs). A sitemap should list only canonical, indexable,
live URLs; redirect entries waste crawl and erode trust
in the file. Skill: `xml-sitemap-optimization`.

### Finding 5 — Product template LCP is poor on mobile (sample field data)

Evidence: sample GSC Core Web Vitals field data flags
the product template "poor" for LCP on mobile; sample
lab test on a representative product URL points at the
hero image (large, uncompressed, lazy-loaded — lazy
loading the largest element delays it) plus a
render-blocking app script. Field data is the record;
the lab run is the diagnosis. Skills: `core-web-vitals`,
`site-speed-optimization`.

### Finding 6 — Category template CLS needs improvement (sample field data)

Evidence: sample field data flags category pages for
CLS; sample lab trace shows product-card images without
dimensions and a promo banner injected above the grid
after load. Skills: `core-web-vitals`,
`site-speed-optimization`.

### Finding 7 — Smaller, real, not urgent (sample)

- 57 sample redirect chains of two or more hops (old
  blog URLs). Fix to one hop. Skill:
  `canonical-duplicate-management` / `site-architecture`.
- 41 sample soft 404s: empty filter results returning
  200 with "no products match". Should return a proper
  not-found or be blocked from crawling/indexing
  deliberately. Skill: `indexation-diagnosis`.
- Sample schema check: Product schema present but
  missing fields the page actually shows, and one sample
  template emits review markup with no visible reviews.
  The first is a missed eligibility opportunity; the
  second must be removed — markup must match visible
  page facts. Skill: `structured-data-schema`.
- Sample HTTPS check: certificate valid, http redirects
  to https in one hop, no mixed content found on checked
  templates — recorded as checked on the sample date,
  not assumed forever. Skill: `https-security-check`.
- Sample JavaScript check: product content and links are
  present in rendered output; the filter UI needs
  interaction, which is fine because filter URLs are not
  meant to be indexed. Skill: `javascript-seo`.

### Explicitly not checked (sample)

Server logs (no access), INP root cause (lab diagnosis
pending), checkout templates (out of scope, owner
decision), other search engines (GSC is Google-only
evidence). Each is listed in the report as not checked,
with the reason — not silently omitted.

## Step 4 — Prioritised fixes (sample plan)

Ordered by blocker severity and effort, each with a
verification step. This is a sample plan for a fictional
store; a real plan names real owners and deploy dates.

**Fix first (indexation blockers):**

1. Stop generating crawlable filter URLs for combinations
   nobody needs indexed; canonicalise remaining filter
   views to the base category and align internal links to
   canonical URLs. Verify: re-crawl with same settings;
   filter share of crawled URLs drops; GSC not-indexed
   groups shrink over following weeks.
2. Decide the `/collections/*?` robots rule together with
   fix 1 — one consistent story across robots.txt,
   canonicals and internal links. Test rules against real
   (sample) URLs before deploy. Verify: robots.txt tester
   / live fetch; no priority path blocked.
3. Add orphan products to collections and related-product
   modules; add a monthly orphan check to the routine.
   Verify: re-crawl shows zero orphan product pages, or a
   short list with reasons.
4. Regenerate the sitemap with only canonical, indexable,
   live URLs; resubmit in GSC and record status/date.
   Verify: sitemap report clean; spot-check sample URLs
   return 200 and self-canonicalise.

**Fix next (performance, template-level):**

5. Product template: compress and correctly size the
   hero image, remove lazy loading from it, preload it,
   and defer the render-blocking app script or remove the
   app if unused. Verify: lab test improves *and* field
   data trends over the following weeks — lab alone is
   not the result.
6. Category template: add image dimensions (or aspect
   ratio) to product cards; reserve space for the promo
   banner so it cannot shift the grid. Verify as above.

**Fix after (hygiene):**

7. Collapse redirect chains to one hop; give empty filter
   results a deliberate status; complete Product schema
   from visible facts and remove the unsupported review
   markup; validate every schema type changed.

## Step 5 — Honest expected outcomes (sample)

What this sample run can honestly say, and what it
cannot:

- **Provable at deploy:** filter URLs no longer dominate
  the crawl (re-crawl diff), zero orphan products,
  sitemap clean, robots.txt consistent, hero image no
  longer lazy-loaded, layout space reserved. These are
  technical-state facts, verified on live URLs.
- **Expected, not promised:** new product pages should be
  discovered and recrawled more reliably once crawl waste
  and orphans are fixed; field LCP/CLS should trend
  better as the rolling field window refills with
  post-fix visits. Timing depends on recrawl schedules
  and traffic volume — days to weeks, read through GSC,
  not assumed.
- **Not claimed:** no ranking position, no traffic lift,
  no revenue effect is stated anywhere in this example,
  because none can be known in advance and the sample
  store is fictional. A real report measures search
  response with same-window GSC comparisons (28 days
  before vs 28 days after each deploy, same filters) and
  separates technical state, search response and business
  outcomes.
- **Still open:** log analysis (no access — revisit if
  the platform changes), INP diagnosis, and the monthly
  cycle from `WORKFLOW.md`: refresh GSC and crawl data,
  check indexation and field vitals by template, report
  honestly.

## What to copy from this example

- Fill data before analysis; label sample data; record
  "not checked" with reasons.
- Let `technical-seo-master` order the work: blockers,
  then signals, then performance, then polish.
- Every finding cites evidence: template, URL set, source
  and date.
- Every fix ships with a verification step.
- Outcomes are stated in three layers — technical state,
  search response, business outcomes — and only the first
  is claimed on day one.

And what not to copy: the numbers. They are sample data
for a fictional store. Your site's numbers come from your
exports, or they do not appear at all.
