---
name: technical-audit-reporting
description: "Turn technical SEO findings into a prioritised, evidence-backed audit report and fix tracker. Use when the user asks for a technical SEO audit report, client-ready findings, prioritising fixes by impact and effort, an audit summary, or tracking implementation and results."
---

## When to use it

Use this skill when findings from any technical check must become decisions and tracked work.

- The user asks for a full technical SEO audit report for a client, manager, or developer.
- Findings from crawl, GSC, logs, sitemap, robots, canonical, schema, or HTTPS checks need ordering.
- A fix list must be prioritised by impact, effort, and strength of evidence.
- Implementation is under way and progress, verification, and results need tracking.
- Stakeholders need plain-language explanations without scare tactics or inflated claims.
- Do not use reporting to pad thin findings; a short honest report beats a long invented one.

## Inputs needed — do not guess

Every finding in the report must trace back to dated evidence.

- `data/site.json`: site, owner, markets, CMS, audit scope, and previous audit dates.
- Completed checks with sources: crawl export, GSC data, log analysis, and live fetches, all dated.
- `data/audit-templates/technical-audit-checklist.md` showing what was checked and what was not.
- `data/audit-templates/site-error-log.md` for known issues, history, and prior decisions.
- `data/reporting-templates/audit-report-template.md` for the report structure to follow.
- `data/reporting-templates/fix-tracker.md` for owners, status, and verification tracking.
- `data/gsc-templates/gsc-technical-sheet.md` for GSC figures recorded with date and source.
- Stakeholder context: who reads the report, technical level, budget, and implementation capacity.
- Honesty rule: no invented numbers or statistics; every figure carries date and source.
- Honesty rule: unchecked areas are labelled "not checked", never implied to be clean.
- Honesty rule: an empty field means ask; sample findings used as examples are labelled sample data.

## Exact steps

1. Confirm scope: sections, templates, markets, and checks included, plus explicit exclusions.
2. Inventory evidence per finding: data source, date, affected URLs or templates, and severity basis.
3. Discard or downgrade findings that rest on assumption rather than crawl, GSC, log, or live data.
4. Group findings by theme: crawl access, indexation, canonicals, sitemap, schema, HTTPS, performance.
5. Score each finding on likely impact, implementation effort, and evidence strength.
6. Prioritise by impact, effort, and evidence together; quick proven wins before speculative projects.
7. Separate critical blockers (blocked crawling, noindex errors, hacked content) from improvements.
8. Write each finding as: what is wrong, evidence, why it matters, exact fix, and how to verify.
9. Use client-safe language: plain words, no jargon without explanation, no penalty scare tactics.
10. Quantify affected scope from real counts only, such as URLs in the dated crawl export.
11. Never promise rankings, traffic, or recovery dates; timelines describe work, not outcomes.
12. Give honest timelines: implementation effort and re-crawl/indexing lag are outside anyone's control.
13. State that fixes remove obstacles and create eligibility, with no guarantee of ranking improvement.
14. Include a "not checked" section listing every area outside scope or missing data.
15. Build the before/after measurement plan before fixes ship: metrics, sources, and dates.
16. Define baselines from dated GSC, crawl, and log data so change can be measured honestly.
17. Load every accepted finding into `data/reporting-templates/fix-tracker.md` with an owner.
18. Set tracker fields: finding, priority, owner, status, due date, verification method, result.
19. Update the tracker as work ships; mark verified only after a re-crawl or live check confirms it.
20. Record verification evidence with date and source for each closed item.
21. Report progress against the tracker, not against memory or optimistic status meetings.
22. Compare after-data with the baseline using like-for-like periods and identical definitions.
23. Attribute change cautiously; note other launches, seasonality, or algorithm updates in the window.
24. Never recommend cloaking, doorway pages, hidden text, or fake reviews/ratings in any finding.
25. Close the report with next priorities and the date of the next scheduled re-check.
26. Archive the report, evidence exports, and tracker version together for auditability.

27. Include an implementation sequence showing dependencies, such as redirects before sitemap cleanup.
28. Flag findings needing owner decisions separately from findings ready for developers.
29. Record rejected or deferred findings with the reason, so they are not rediscovered as new.
30. Give developers acceptance criteria per finding, not only a description of the problem.
31. Summarise residual risk honestly where budget or platform limits prevent a full fix.
32. Schedule the follow-up audit date in the report itself, with scope for re-verification.

## Output

Deliver a report that drives implementation and can be checked line by line.

- Executive summary: scope, evidence dates, top blockers, and the first fixes to ship.
- Prioritised findings table: issue, impact, effort, evidence strength, owner, and status.
- Detailed findings using `data/reporting-templates/audit-report-template.md`, one section each.
- Evidence appendix: source, date, and affected URL counts for every material claim.
- "Not checked" list naming excluded areas and missing data, with how to close each gap.
- Before/after measurement plan: baselines, metrics, sources, and review dates.
- Updated `data/reporting-templates/fix-tracker.md` covering every accepted finding.
- Honest timeline note covering implementation time and search-engine lag, without outcome promises.

## Quality bar

- Every finding is tied to a named data source and date; none rests on invented statistics.
- Priorities reflect impact, effort, and evidence, and the reasoning is visible to the reader.
- Language is client-safe and accurate; risks are explained without exaggeration or fear.
- Timelines cover work and verification only; no fixed recovery or ranking promises appear.
- The fix tracker matches the report exactly, with owners and verification methods assigned.
- Before/after measurement uses like-for-like data and cautious attribution of change.
- Unchecked areas say "not checked"; sample material is labelled sample data.
- No guarantee language except negations, and no manipulative tactics recommended anywhere.
- Implementation order respects dependencies between redirects, canonicals, and sitemaps.
- Owner-decision items are separated from developer-ready tasks with clear asks.
- Deferred findings carry a recorded reason and a revisit date.
- Every developer task has acceptance criteria that verification can test.
- Residual risk from platform or budget limits is stated, not hidden.
- The follow-up re-verification date and scope are agreed before the report closes.

## Failure fixes

- Findings lack evidence: downgrade to "not checked", gather crawl/GSC/log data, then reissue.
- Report overwhelms the client: lead with blockers and first fixes; move detail to the appendix.
- Developer disputes a finding: show the dated source data and reproduce the issue live together.
- Fixes ship but nothing changes: verify implementation first, then allow realistic re-crawl lag.
- Tracker drifts from reality: reconcile weekly against live checks and mark only verified items done.
- Results claimed without baselines: rebuild the before picture from dated exports or withdraw the claim.
- Scope creep mid-audit: log new requests separately and agree additions before expanding the report.
- If key data is unavailable, state the gap plainly and request it instead of filling it with guesses.
