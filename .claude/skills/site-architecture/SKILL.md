---
name: site-architecture
description: Design or audit site structure: hubs, hierarchy, URL patterns, pagination, facets, and redirects. Use when the user asks about site structure, URL structure, category hierarchy, pagination, faceted navigation, or a redesign or migration plan.
---

# Site Architecture

Architecture decides how easily crawlers and users can find every important
page, and how clearly the site explains what belongs together. Structure
decisions are cheap before a build and expensive after one, so evidence and
URL discipline matter.

## When to use it
- The user is planning a new site, redesign, migration, or restructure.
- Categories, hubs, or URL patterns have grown messy or inconsistent.
- Important pages are buried, orphaned, or competing with near-duplicates.
- Pagination or faceted navigation is generating uncontrolled URL sets.
- Redirect chains and loops from past restructures need cleaning up.
- Pure link-count or anchor-text analysis of the current site belongs to
  internal-linking-audit; this skill owns the structure those links express.

## Inputs needed — do not guess
- Read `data/site.json` for domain, platform, site type, and planned changes.
- A dated crawl export in `data/crawl-templates/crawl-data-sheet.md` showing
  URLs, status codes, canonicals, depth, and inlinks for the current site.
- Indexation evidence from `data/gsc-templates/gsc-technical-sheet.md` with
  export date, to see which sections Google actually indexes.
- The business's priority sections and pages, from the user. Architecture
  without stated priorities would be guessing what matters.
- If no crawl exists, current structure is "not checked"; design from the
  stated requirements only and label existing-state claims as unknown.
- Never invent page counts, traffic, or depth figures. Empty fields are
  questions to ask; sample data stays labeled as sample.
- For migrations, the full old URL list and any existing redirect map, with
  dates, so nothing important is dropped silently.

## Exact steps
1. Map the current structure from the crawl: sections, URL patterns, depth
   distribution, orphan pages, and where canonicals point. Date the map.
2. Design hub-and-spoke structure for priority topics: a hub page that owns
   the topic, spoke pages that cover subtopics, and crawlable links both
   ways so the relationship is explicit to crawlers and users.
3. Keep important pages reachable in few clicks from the homepage and from
   their hub. Treat click depth as a practitioner heuristic for findability,
   not as a Google rule, and say so when recommending a target.
4. Set URL patterns per page type: short, descriptive, consistent, one URL
   per page. Parameters are reserved for genuine state, not for content that
   deserves its own indexable URL.
5. Add breadcrumbs that mirror the hierarchy with crawlable links, and make
   sure breadcrumb trails match the canonical structure rather than inventing
   a second, conflicting hierarchy.
6. Handle pagination deliberately: each paginated page self-canonicals, with
   crawlable next and previous links in the page. Note that rel next and
   prev are no longer used by Google, so do not rely on them.
7. Control faceted navigation: decide which filter combinations deserve
   indexable URLs and which must not be generated, linked, or crawled.
   Block non-indexable combinations in robots.txt or stop generating them,
   and keep canonicals pointing at the chosen base or facet URL.
8. Consolidate duplicates into the chosen URL with redirects and canonicals
   that agree, and keep the sitemap limited to canonical indexable URLs.
9. Fix redirect chains and loops to land on the final 200 URL in one hop.
   Log every chain found in `data/audit-templates/site-error-log.md` with
   example URLs from the crawl data.
10. For migrations, build the redirect map URL by URL from the old list,
    test it before launch, and record actions and re-checks in
    `data/reporting-templates/fix-tracker.md` with dates.

## Output
- A current-state map from dated crawl data, or "not checked" where no crawl
  was supplied, with depth, orphan, and pattern findings.
- A proposed structure: hubs, spokes, URL patterns per type, breadcrumb
  logic, and how priority pages stay within easy click reach.
- Pagination and faceted-navigation rules: what is indexable, what is
  blocked or not generated, and the canonical rule for each case.
- A redirect cleanup or migration map with chains resolved to final URLs.
- No invented numbers or statistics; every count traces to the dated crawl
  or export named beside it.
- No ranking guarantee is made; good architecture makes pages findable and
  understandable, it does not promise positions.
- Never recommend cloaking, doorway pages, or hidden text as structure, and
  flag any existing doorway-style pages for consolidation or removal.

## Quality bar
- Every structural claim about the current site cites the crawl or export it
  came from, with its date; proposals are labeled as proposals.
- Click-depth targets are presented as heuristics, never as Google rules.
- Pagination advice reflects current reality: self-canonical pages and
  crawlable links, no reliance on rel next or prev.
- Facet rules cover generation, linking, crawling, and canonicals together,
  not just a robots.txt line in isolation.

## Failure fixes
- Important pages are orphaned or buried: link them from their hub and from
  relevant spokes with descriptive anchors, add them to the sitemap if
  canonical, and re-crawl to confirm depth and inlinks improved.
- Facets exploded the URL count: stop generating or linking non-indexable
  combinations, block them in robots.txt where needed, consolidate signals
  to chosen URLs, and monitor crawl data for the waste shrinking.
- Pagination pages compete or vanish: confirm self-canonicals, crawlable
  next and previous links, and that paginated pages are not noindexed or
  canonicalised to page one by a plugin default.
- Migration lost pages: compare old and new URL lists, find unmapped URLs
  in the error log, add one-hop redirects to the closest equivalent page,
  and re-check indexation with a fresh dated export.
- Two sections target the same topic: merge into one hub with spokes, or
  differentiate intent clearly, then consolidate duplicates with redirects.
- User wants a structure copied from a competitor: adapt principles to this
  site's priorities and data instead of cloning another site's hierarchy.
