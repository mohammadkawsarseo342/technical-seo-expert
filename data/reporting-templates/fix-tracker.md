# Fix Tracker

One row per agreed fix, carried over from the audit report and error log.
A fix moves to "done" only when it is live on production **and** verified.
Until verification evidence exists, the result is **not checked** — never
mark a fix verified on someone's say-so alone.

Site: ______________________  Tracker started: ____________  Owner: ____________

## Tracker

| Issue | Evidence (source + date) | Priority (1 / 2 / 3) | Owner | Status (not started / in progress / on staging / live, unverified / done, verified / blocked / wontfix) | Date fixed (live on production) | Verification method + result (with date, or not checked) |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |
| | | | | | | |

## Status definitions

- **Not started** — agreed, nobody has begun. If it also has no owner, say
  "unassigned" in the owner column.
- **In progress** — being worked on; not yet on staging or production.
- **On staging** — implemented on staging only. This is not fixed.
- **Live, unverified** — deployed to production; verification not yet done.
  Date fixed is filled, verification column still says not checked.
- **Done, verified** — live, and the verification method, result, and date
  are recorded in the last column.
- **Blocked** — waiting on access, a decision, or another fix. Name the blocker.
- **Wontfix** — deliberately not fixing. Record who decided and why.

## How to fill each column

- **Issue** — plain words, matching the audit finding / error-log row.
- **Evidence** — the original dated source that proved the issue, so the
  fix can be re-checked against the same measure.
- **Priority** — 1 fix first, 2 fix next, 3 monitor/low impact, as set in
  the audit report. If priority changes, note the date and reason.
- **Owner** — a named person or team. Blank means unassigned; write that word.
- **Date fixed** — the date the change went live on production, confirmed
  by a live check or deployment record, not the date it was promised.
- **Verification method + result** — how it was re-checked (re-crawl with
  the same tool, GSC URL Inspection, live fetch, log review), what the
  result was, and the date. Compare like with like against the evidence.

## Rules

1. No invented dates, owners, or verification results.
2. Keep completed rows — they are the record of what changed and when,
   which future audits and traffic investigations will need.
3. If a verified fix later regresses, reopen the row and note the date;
   do not delete the history.
4. Review open rows on a regular cadence agreed with the client, and report
   status honestly, including blocked and unassigned items.
