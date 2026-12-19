---
name: javascript-seo
description: Diagnose JavaScript rendering problems that hide content, links, metadata, or schema from crawlers. Use when the user asks about JavaScript SEO, React or Vue indexing, rendered HTML, SSR, hydration, or content missing from Google.
---

# JavaScript SEO

Google renders pages with an evergreen Chromium, but rendering is a second
stage: pages go through crawl, then a render queue, then indexing. Content
that only exists after JavaScript runs is found later and less reliably than
content in the initial HTML.

## When to use it
- The user runs a React, Vue, Angular, or other JS-heavy site and asks why
  content, links, or metadata are missing from Google.
- URL Inspection or a rich results test shows rendered HTML missing key text.
- The team is choosing between client-side rendering, SSR, static rendering,
  or hydration, and needs the search consequences spelled out.
- Internal links exist only as click handlers, or routing uses hash fragments.
- AI search visibility matters and the site depends on JS for main content.
- Plain crawl or indexation problems with no JS involved belong to
  crawl-optimization or indexation-diagnosis instead.

## Inputs needed — do not guess
- Read `data/site.json` for domain, framework, rendering mode if known, and
  who controls the build and deployment.
- Initial HTML versus rendered HTML for sample key URLs, captured with dates:
  view-source or fetch output for initial, URL Inspection rendered HTML or a
  rich results test for rendered. Without both, rendering state is
  "not checked"; ask for the captures instead of assuming.
- Crawl data from `data/crawl-templates/crawl-data-sheet.md`, noting whether
  the crawl rendered JavaScript, because a non-rendering crawl and a rendering
  crawl will disagree on JS sites and both views are useful.
- Indexation evidence from `data/gsc-templates/gsc-technical-sheet.md` with
  export date, to connect rendering findings to real index state.
- Never invent rendering behaviour or indexation figures. Empty fields are
  questions; sample data stays labeled as sample wherever it appears.
- Ask which content is business-critical (headings, body copy, links, prices,
  schema) so the audit checks those elements first.

## Exact steps
1. Compare initial HTML against rendered HTML for each key template. List
   what is missing before JS runs: title, meta description, canonical,
   headings, body copy, internal links, images, and structured data.
2. Check the rendered HTML Google sees in URL Inspection or the Rich Results
   Test, not only in a local browser. Errors, blocked resources, or timeouts
   in Google's render are the findings that matter.
3. Confirm critical content, links, metadata, and schema are present in the
   initial HTML wherever possible. This is the robust target: it helps
   Google's render queue and every crawler that does not render at all.
4. Note the AI crawler reality with honest attribution: industry log studies
   report that most AI crawlers do not render JavaScript. Attribute that as
   industry log-study evidence, not as a measured fact about this site.
5. Recommend rendering architecture in Google's preferred direction: server
   side rendering, static rendering, or hydration. Dynamic rendering is a
   workaround and is not recommended; present it only as a temporary measure
   with its maintenance and parity risks named.
6. Audit links: navigation and content links must be crawlable anchor tags
   with real href values. Click handlers, buttons that navigate, and
   JavaScript-only menus hide the site's structure from crawlers.
7. Audit routing: use History API routing with real URLs. Hash fragment
   routes are not separate crawlable pages and must be migrated.
8. Check resources Google needs to render: JS and CSS files must not be
   blocked in robots.txt, must return 200, and must load fast enough that
   rendering is not abandoned or truncated.
9. Verify metadata and canonicals do not depend on late JS: tags injected
   after load, or changed by client-side routing without a matching URL,
   create mismatches between what users see and what gets indexed.
10. Log confirmed gaps in `data/audit-templates/site-error-log.md` and fixes
    in `data/reporting-templates/fix-tracker.md`, then re-check rendered HTML
    in URL Inspection after deployment with the date recorded.

## Output
- A template-by-template comparison: element, present in initial HTML or
  only after rendering, evidence capture, and date checked.
- A rendering verdict per template with the Google-side evidence behind it,
  or "not checked" where captures were not supplied.
- An architecture recommendation (SSR, static, hydration, or temporary
  dynamic rendering) with trade-offs stated, not sold as the only option.
- A link and routing fix list: non-crawlable links and hash routes found,
  with example URLs from the data.
- No invented numbers or statistics; crawler behaviour claims are attributed
  to their source, and site claims trace to dated captures or exports.
- No ranking guarantee is made; rendering fixes make content discoverable
  and indexable, they do not promise positions.
- Never recommend cloaking, doorway pages, or hidden text, including serving
  different content to crawlers than to users under the name of rendering.

## Quality bar
- Initial versus rendered comparisons use the same URLs and are dated, so
  the gap shown is real and current.
- Google's rendered view is checked directly; a local browser rendering fine
  is never treated as proof Google sees the same thing.
- Dynamic rendering, if mentioned at all, carries its not-recommended status
  and parity risk every time, never a clean endorsement.
- AI crawler claims are attributed to industry log studies, with no invented
  percentages attached.

## Failure fixes
- Content renders locally but not in URL Inspection: check blocked JS or CSS
  in robots.txt, resource errors and timeouts in the test output, and
  whether content waits on user interaction or lazy triggers Google never fires.
- Pages index with wrong titles or canonicals: look for metadata set late by
  JS or left over from client-side route changes; move tags into initial HTML.
- Internal pages are undiscovered despite sitemaps: audit for click-handler
  navigation and hash routes; replace with crawlable anchor links and real URLs.
- Hydration errors leave rendered HTML incomplete: fix the hydration mismatch
  at source and re-check Google's rendered HTML, not just the browser console.
- Team proposes dynamic rendering as the permanent fix: explain Google's
  position, the parity burden, and steer to SSR, static rendering, or
  hydration, with dynamic rendering only as a dated temporary bridge.
- No captures supplied: return the exact capture list needed per template
  and mark rendering state "not checked" rather than auditing blind.
