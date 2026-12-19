# Google Search Console — Technical Sheet

Record Google Search Console (GSC) technical data here, with the date each
figure was read. GSC data changes over time and some reports lag; an undated
count is not usable evidence. If a report was not opened, write
**not checked** — never fill in a count from memory or from another site.

Site: ______________________  GSC property: ______________________
Recorded by: ____________  Date recorded: ____________

---

## Page Indexing report

Copy each reason exactly as GSC names it, with its count and the date read.
Add rows for reasons not listed; delete nothing silently — a reason absent
from GSC should be recorded as "not present in report on [date]".

| Page Indexing reason (exact GSC wording) | Count | Date read | Example URLs checked (real, from GSC) | Notes |
|---|---|---|---|---|
| Indexed | | | | |
| Alternate page with proper canonical tag | | | | |
| Blocked by robots.txt | | | | |
| Blocked due to access forbidden (403) | | | | |
| Blocked due to other 4xx issue | | | | |
| Blocked due to unauthorized request (401) | | | | |
| Crawled — currently not indexed | | | | |
| Discovered — currently not indexed | | | | |
| Duplicate without user-selected canonical | | | | |
| Duplicate, Google chose different canonical than user | | | | |
| Excluded by 'noindex' tag | | | | |
| Not found (404) | | | | |
| Page with redirect | | | | |
| Server error (5xx) | | | | |
| Soft 404 | | | | |
| Other (exact wording) | | | | |

Validation status per reason, if validation was started (date started,
status): ____________________________________________________________

## Core Web Vitals report

Field data from real users, as reported by GSC. Record the report date —
GSC field data covers a trailing period, so note that when quoting it.

| Device | Status group (Good / Needs improvement / Poor, as GSC labels them) | URLs in group | Failing metric(s) named by GSC (LCP / INP / CLS) | Date read |
|---|---|---|---|---|
| Mobile | | | | |
| Desktop | | | | |

Example URL groups named by GSC (real, copied from the report):

- Mobile:
- Desktop:

If GSC shows "not enough data" for a device, record exactly that — do not
substitute lab scores as field data.

## HTTPS report

| Item | Value | Date read |
|---|---|---|
| HTTPS URLs (count as reported) | | |
| Non-HTTPS URLs (count as reported) | | |
| Reasons listed for non-HTTPS (exact wording) | | |
| Example URLs checked (real, from GSC) | | |

## Manual actions

| Item | Value |
|---|---|
| Manual actions report checked? (yes + date, or not checked) | |
| Result (exact wording, e.g. "No issues detected", or the action named) | |
| Affected URLs / scope, if any | |
| Review status, if a review was requested | |

## Security issues

| Item | Value |
|---|---|
| Security issues report checked? (yes + date, or not checked) | |
| Result (exact wording) | |
| Issue types listed, if any | |
| Example URLs, if any (real, from GSC) | |

## Sitemaps

One row per submitted sitemap.

| Sitemap URL | Submitted date (as shown in GSC) | Last read date | Status (Success / errors, exact wording) | Discovered URLs | Discovered pages/videos if shown |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |

## URL Inspection spot checks

Record each important URL actually inspected. Do not generalise from one
URL to the whole site.

| URL inspected | Date | Indexed? (exact GSC wording) | User-declared canonical | Google-selected canonical | Rendering / mobile notes |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |

## Not checked in GSC

- [ ] Page Indexing — not checked / checked on: ______
- [ ] Core Web Vitals — not checked / checked on: ______
- [ ] HTTPS — not checked / checked on: ______
- [ ] Manual actions — not checked / checked on: ______
- [ ] Security issues — not checked / checked on: ______
- [ ] Sitemaps — not checked / checked on: ______
- [ ] Enhancement reports (schema) — not checked / checked on: ______
- [ ] No GSC access at all — state this in the audit report as a limit.

## Rules

1. Every count carries the date it was read. Re-read before quoting old data.
2. Reason names and statuses are copied exactly as GSC words them.
3. Example URLs come from the report itself, never invented.
4. Absence of a report or of data is recorded as such, not as a pass.
