# Technical SEO Audit Report — [Site Name]

> Template: replace every bracketed placeholder with real, dated evidence
> from the data/ files, or delete the section and say why. Never leave
> placeholder text, sample data, or invented numbers in a delivered report.
> Anything not measured must be named in "Honest limits" as not checked.

**Site:** [domain]
**Audit date:** [date]
**Auditor:** [name]
**Data used:** [crawl export + date] · [GSC data + date read] ·
[log files + period, or "no log access"] · [other sources + dates]

---

## 1. Summary

[Three to six plain-language sentences: the overall technical health of the
site, the most important problems found, and the first fixes recommended.
No ranking or traffic promises. If major areas could not be checked, say so
here, not only at the end.]

Top priorities:

1. [Fix] — [one-line reason, tied to evidence]
2. [Fix] — [one-line reason, tied to evidence]
3. [Fix] — [one-line reason, tied to evidence]

## 2. Evidence base

What this audit is built on. Every number in this report traces to one of
these sources.

| Source | Detail | Date |
|---|---|---|
| Site facts | `data/site.json` as filled by [who] | |
| Crawl | [tool], [URLs crawled], export: [file] | |
| Google Search Console | [property], reports read: [list] | |
| Log files | [source, period, verification method — or "not available"] | |
| Live checks | [what was fetched/inspected] | |

Access limits: [for example, no log access, no staging access, GSC access
granted on a given date]. State plainly what could not be examined.

## 3. Findings by priority

### Priority 1 — fix first

For each finding use this structure:

#### [Finding title]

- **Evidence:** [tool/report + date, count if a tool counted it, real
  example URLs]
- **Why it matters:** [effect on crawling, indexation, or important pages —
  honest wording, no guaranteed outcomes]
- **Fix:** [specific change a developer can implement]
- **Owner:** [named person/team, or "unassigned"]
- **Verify by:** [re-crawl / GSC check / live test, and what success looks like]

### Priority 2 — fix next

[Same structure per finding.]

### Priority 3 — monitor / low impact

[Same structure per finding. Include issues that are real but minor, and
items to watch rather than fix now.]

### Checked and passing

[List significant areas checked and found in good shape, with the evidence
and date. This section proves coverage — only list what was actually checked.]

## 4. Fix plan

| # | Fix | Priority | Owner | Depends on | Verify by |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |

Track implementation in `data/reporting-templates/fix-tracker.md`. A fix is
not "done" until it is live on production and verified; staging changes are
recorded as staging changes.

## 5. Measurement plan

How improvement will be judged, using only data that actually exists:

- **Baseline (dated):** [the counts recorded in the crawl sheet / GSC sheet
  before fixes, with dates]
- **Re-measure:** [re-crawl with the same tool/settings; re-read the same
  GSC reports; compare like with like]
- **When:** [after fixes are live and verified; note that GSC reports lag,
  so early readings are partial]
- **What success looks like:** [for example, the specific error count
  falling, important pages indexed — described as observations to check,
  not outcomes guaranteed in advance]

Do not promise rankings, traffic, or revenue changes. Technical fixes remove
barriers; results also depend on content, competition, and other factors
outside this audit.

## 6. Honest limits

- Not checked: [every checklist item marked not checked, with the reason —
  no access, no data, out of scope]
- Data limits: [for example, crawl covered a stated number of URLs; log
  period was limited; GSC field data was insufficient for a device]
- Assumptions: [anything taken on the client's word, labelled as reported]
- This report describes the site as observed on the dates above. Later
  changes can invalidate findings; re-verify before acting on old reports.

## Appendix

- Completed checklist: `data/audit-templates/technical-audit-checklist.md`
- Error log: `data/audit-templates/site-error-log.md`
- Crawl sheet: `data/crawl-templates/crawl-data-sheet.md`
- GSC sheet: `data/gsc-templates/gsc-technical-sheet.md`
- Log sheet: `data/crawl-templates/log-file-sheet.md` [or "not available"]
