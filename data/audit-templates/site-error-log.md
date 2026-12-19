# Site Error Log

One row per distinct error or error pattern. Record only errors actually
observed, with the evidence source that showed them. An error with no
evidence source is a suspicion — label it as such or leave it out.

Site: ______________________  Log started: ____________  Owner: ____________

## Error log

| Date found | URL / pattern | Error type | Evidence source (tool / report + date) | Severity (high / medium / low) | Owner | Fix | Date fixed | Verified (method + date, or not checked) |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |
| | | | | | | | | |
| | | | | | | | | |
| | | | | | | | | |
| | | | | | | | | |
| | | | | | | | | |
| | | | | | | | | |
| | | | | | | | | |
| | | | | | | | | |
| | | | | | | | | |

## How to fill each column

- **Date found** — the date the error was observed, not the date it may have started.
- **URL / pattern** — one real example URL, plus the pattern if it affects many
  URLs (for example, a URL section). State the affected count only if a tool
  counted it, and name that tool in the evidence column.
- **Error type** — plain words: redirect chain, canonical to 404, blocked by
  robots.txt, soft 404, missing title, mixed content, and so on.
- **Evidence source** — the crawl export, GSC report, log file, or live check
  that showed it, with its date. "Seen in the crawl of [date]" is evidence;
  "probably broken" is not.
- **Severity** — judge by impact on important pages and indexation, not by
  how easy the fix is. If severity cannot be judged yet, write "not assessed".
- **Owner** — the named person or team responsible for the fix. Blank means
  unassigned; say so rather than assuming.
- **Fix** — what will be / was changed, in plain words.
- **Date fixed** — only when the fix is live on production. A staging fix is
  not fixed; note "on staging, not live" instead.
- **Verified** — how the fix was re-checked (re-crawl, GSC URL Inspection,
  live fetch) and the date. Until then write **not checked**.

## Rules

1. Never invent an error, a count, or a date to fill the table.
2. Do not mark a row fixed or verified on someone's say-so alone — verify,
   or record who reported it and mark verification not checked.
3. Keep resolved rows; they are the history of what broke and when.
4. Patterns matter more than single URLs: if the same error appears on many
   URLs, one pattern row with a real count beats many duplicate rows.
