---
name: internal-linking-audit
description: Audit internal links for orphans, depth, anchor text, and hub coverage from crawl data. Use when the user asks about internal linking, orphan pages, anchor text, pages with no internal links, or linking a new page into the site.
---

# Internal Linking Audit

Internal links are how crawlers discover pages and how the site tells Google
which pages matter and what they are about. This audit works from crawl data,
not from impressions of the navigation menu.

## When to use it
- The user asks which pages have no internal links, or why a page is orphaned.
- New content is published but never linked from hubs or related pages.
- Anchor text is generic, duplicated, or mismatched to target pages.
- Important pages sit deep in the site while minor pages collect the links.
- A hub-and-spoke structure exists on paper but links do not express it.
- Restructuring sections or URL patterns belongs to site-architecture; this
  skill audits and fixes the links within the structure that exists.

## Inputs needed — do not guess
- Read `data/site.json` for domain, platform, and priority pages or sections.
- A dated crawl export in `data/crawl-templates/crawl-data-sheet.md` with
  inlink counts, click depth, anchor text, and status codes per URL. Note
  whether the crawl rendered JavaScript, since JS-only links change results.
- Indexation context from `data/gsc-templates/gsc-technical-sheet.md` with
  export date, to prioritise linking for pages Google has not indexed.
- The user's priority page list. Without it, importance ranking is a guess;
  ask rather than assuming the homepage's favourites are the business's.
- If no crawl exists, link state is "not checked"; request the export
  instead of auditing from memory or from the visible menu alone.
- Never invent inlink counts, depth figures, or anchor data. Empty fields
  are questions; sample data stays labeled as sample wherever shown.
- Sitemap URL list, to spot pages in the sitemap that no page links to.

## Exact steps
1. From the crawl sheet, list orphan pages: indexable URLs with zero or near
   zero internal inlinks. Cross-check against the sitemap and indexation
   data, and separate pages that should be linked from utility pages that
   should stay unlinked or excluded.
2. Check click depth for priority pages. Treat depth targets as a
   practitioner heuristic for findability, not a Google rule, and focus on
   whether important pages are reachable through hubs in few clicks.
3. Verify links are crawlable anchor tags with real href values. Links that
   exist only as click handlers, buttons, or script-driven menus do not pass
   discovery or context, and are logged as defects.
4. Audit anchor text: descriptive anchors that name the target topic, varied
   naturally, with generic text like "click here" replaced. Flag identical
   exact-match anchors repeated sitewide as a pattern to soften, and anchors
   that promise a topic the target page does not cover.
5. Check hub-and-spoke linking: hubs link down to every spoke, spokes link
   back to the hub and across to genuinely related spokes, and breadcrumbs
   mirror the same hierarchy with crawlable links.
6. Find links pointing at redirects, 404s, noindexed, or non-canonical URLs
   in the crawl data. Repoint them at the final canonical 200 URL so signals
   land directly instead of through chains.
7. Compare link equity distribution with priorities: pages collecting many
   inlinks that do not matter, and priority pages starved of links, both get
   named with their counts from the dated crawl.
8. Check pagination and faceted links: paginated pages need crawlable next
   and previous links and self-canonicals, and non-indexable facet
   combinations should not be linked into existence across the site.
9. Write the fix list as source page, target page, and suggested anchor for
   each new or changed link, so implementation needs no further decisions.
10. Log defects in `data/audit-templates/site-error-log.md`, actions in
    `data/reporting-templates/fix-tracker.md`, and re-crawl after changes to
    confirm orphans, depth, and inlinks actually moved, with dates.

## Output
- An orphan and weak-link list from the dated crawl: URL, inlinks, depth,
  indexation state if known, and the recommended linking fix.
- An anchor-text report: generic, duplicated, or misleading anchors with
  example source pages and replacement wording.
- A hub coverage check: hubs missing spoke links, spokes missing hub links,
  and breadcrumb mismatches, each with example URLs.
- A concrete link plan: source, target, anchor, and priority order.
- Anything without crawl data marked "not checked", with the export needed.
- No invented numbers or statistics; every count names its crawl and date.
- No ranking guarantee is made; better internal linking improves discovery
  and context, it does not promise positions for any page.
- Never recommend cloaking, doorway pages, or hidden text, including hidden
  link blocks or links styled to be invisible to users.

## Quality bar
- Orphan, depth, and inlink claims all trace to the dated crawl export, and
  the crawl's JavaScript rendering setting is stated with the findings.
- Suggested anchors describe the target honestly and vary naturally; no
  exact-match repetition plan is handed over as a tactic.
- Priority order follows the user's stated important pages and indexation
  evidence, not raw inlink counts alone.
- Every recommended link is one a user would also find useful in context.

## Failure fixes
- Page still orphaned after fixes: confirm the new links are live, crawlable
  anchors in initial HTML rather than JS-only, and that the linking pages
  are themselves indexed and crawlable; then re-crawl and compare.
- Links exist but Google ignores the target: check the target is indexable,
  self-canonical, and not blocked, and that anchors and surrounding content
  actually describe it; linking cannot fix a noindex or canonical problem.
- Anchor text looks over-optimised sitewide: vary anchors toward natural,
  descriptive wording, especially in footers and templates, and re-audit.
- Crawl and browser disagree on links: the crawl likely did not render
  JavaScript, or links are script-driven; verify with rendered HTML and fix
  non-crawlable links at the template level.
- Facet and pagination links flood the graph: stop linking non-indexable
  combinations, keep pagination links crawlable and self-canonical, and
  re-check inlink distribution after the change.
- User asks for a target inlink number per page: refuse to invent one;
  offer relative priorities from the crawl data and stated page importance.
