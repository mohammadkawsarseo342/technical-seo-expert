---
name: structured-data-schema
description: "Add, audit, and validate structured data that matches visible page content. Use when the user asks for schema markup, rich results, Product or LocalBusiness schema, FAQ or HowTo markup, review stars, or fixing structured data errors in Google Search Console."
---

## When to use it

Use this skill when structured data is planned, broken, outdated, or misunderstood.

- The user asks to add schema for products, articles, events, jobs, recipes, videos, or a business.
- GSC enhancement reports show structured data errors, warnings, or invalid items.
- Existing markup uses retired types and the owner expects rich results from it.
- Ratings, prices, availability, or event details in markup may not match the visible page.
- A template change requires schema to be generated from real page data at scale.
- Do not use it to manufacture ratings, reviews, prices, or eligibility the page has not earned.

## Inputs needed — do not guess

Schema must describe the real page, so collect the page and its data first.

- `data/site.json`: business name, domain, logo, contact details, and social profiles as verified.
- The live pages to mark up, fetched with date, including the visible content users actually see.
- `data/schema-templates/schema-examples.md` for approved patterns to adapt, never copy blindly.
- GSC enhancement reports and Rich Results Test results, exported or captured with dates.
- `data/gsc-templates/gsc-technical-sheet.md` for recording validation evidence with source.
- `data/audit-templates/technical-audit-checklist.md` and `data/audit-templates/site-error-log.md`.
- Source-of-truth data feeds: product prices, stock, event dates, job details, review sources.
- Honesty rule: every schema value must come from the visible page or a verified data source.
- Honesty rule: an empty field means ask or omit the property; never invent a rating, price, or date.
- Honesty rule: untested templates are labelled "not checked"; example markup is labelled sample data.
- If reviews exist, confirm who wrote them, where they are shown, and whether they are first-party.

## Exact steps

1. Inventory existing structured data per template: types, format, and where it is injected.
2. Prefer JSON-LD in the page head or body; keep one coherent graph per page where practical.
3. Match markup to visible content exactly: names, prices, dates, availability, and ratings shown.
4. Check the type is still supported before building: consult the current rich results gallery status.
5. Supported examples include Organization, WebSite for site names, Article, and BreadcrumbList.
6. Note BreadcrumbList rich results have been desktop-only since January 2025.
7. Product, LocalBusiness, Event, JobPosting, VideoObject, Recipe, and Q&A remain supported.
8. ProfilePage, SoftwareApplication, and Review snippet (with restrictions) also remain supported.
9. Treat HowTo as retired since September 2023; do not promise HowTo rich results.
10. Treat sitelinks search box/SearchAction as retired since November 2024.
11. Course Info, ClaimReview, Estimated Salary, Learning Video, Special Announcement, and Vehicle Listing retired September 2025.
12. Practice Problem retired January 2026; FAQ rich results ended for all sites on 7 May 2026.
13. Explain that leaving retired markup is harmless but earns nothing; removal is optional cleanup.
14. Never add fake or self-serving ratings; self-serving AggregateRating is ineligible for rich results.
15. Only mark up reviews genuinely collected, visible on the page, and about the marked-up entity.
16. Use stable @id values for Organization/WebSite so templates reference one consistent entity.
17. Generate schema from the same data that renders the page, so values cannot drift apart.
18. Validate each template with the Rich Results Test and record result, URL, and date.
19. Cross-check GSC enhancement reports for errors, warnings, and valid-item counts over time.
20. Fix errors at the template/feed level, then revalidate a representative set of URLs.
21. Explain AI Overviews need no special schema; indexed and snippet-eligible is the bar.
22. Note llms.txt is not required by Google; do not sell it as a structured-data requirement.
23. Never use cloaking, doorway pages, hidden text, or fake reviews/ratings alongside schema.
24. Document which types are live per template in `data/schema-templates/schema-examples.md`.
25. Log validation dates and outcomes in `data/gsc-templates/gsc-technical-sheet.md`.
26. Recheck support status periodically, because rich result types continue to retire.

27. Check for duplicate or conflicting markup injected by themes, plugins, and tag managers.
28. Confirm dates use ISO 8601 with timezone where the type requires event or article dates.
29. Verify image URLs in markup are live, crawlable, and representative of the page.
30. Test templates after CMS or plugin updates, since schema output often changes silently.
31. Keep a change log of types added or removed, with validation date for each change.
32. Review GSC enhancement reports monthly for new errors on previously valid templates.

## Output

Deliver validated markup plus an honest statement of what it can and cannot earn.

- Inventory table: template, schema types present, format, status, and validation date.
- Ready-to-deploy JSON-LD per template, generated from real page fields with placeholders named.
- A field map showing each schema property and the visible page element or feed it comes from.
- Validation evidence: Rich Results Test outcome and GSC enhancement status, dated and sourced.
- Retired-type list found on the site, with keep-or-remove recommendation and reasoning.
- Eligibility notes per type, including restrictions on reviews and self-serving ratings.
- A plain statement that valid schema creates eligibility, with no guarantee of rich results or ranking.
- Updates to `data/schema-templates/schema-examples.md` and the site error log.

## Quality bar

- Markup matches visible content word-for-word on names, prices, dates, and availability.
- Only currently supported types are presented as capable of earning rich results.
- No fake, purchased, or self-serving ratings; every review is real, visible, and attributable.
- JSON-LD parses cleanly, uses absolute URLs, and passes the Rich Results Test per template.
- Schema is generated from page data, so a price or date change updates markup automatically.
- Every validation claim carries a date and source; untested templates say "not checked".
- No invented eligibility statistics and no ranking guarantee; guarantee appears only in negations.
- Retired markup is never sold as an active opportunity to the client.
- No theme, plugin, or tag manager injects a second conflicting version of the same entity.
- Dates, prices, and availability formats match the specification for each type used.
- Image and logo URLs in markup resolve live and are not blocked from crawling.
- Schema output is revalidated after CMS, theme, and plugin updates.
- A dated change log records every type added, changed, or removed per template.
- Enhancement-report monitoring has a named owner and a monthly review date.

## Failure fixes

- Rich Results Test errors: fix missing required properties at the template, then retest sample URLs.
- Markup valid but no rich result: check eligibility, quality, and competition; validity is not entitlement.
- Price or stock mismatch warnings: regenerate schema from the live feed and purge cached pages.
- Review stars disappeared: check for self-serving ratings or reviews not visible on the page.
- FAQ/HowTo markup earns nothing: explain the retirement dates and redirect effort to supported types.
- Duplicate conflicting entities: consolidate Organization/WebSite into one @id graph per page.
- Plugin injects wrong types site-wide: restrict types to correct templates or replace the plugin output.
- If source data is missing, omit the property and mark it "not checked" instead of inventing values.
