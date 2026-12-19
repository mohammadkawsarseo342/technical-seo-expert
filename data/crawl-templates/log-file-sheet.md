# Log File Analysis Sheet

Use one copy of this sheet per log analysis. Fill it only from real server
access logs (or a CDN / hosting log export) supplied by the site owner or
developer. Record the source, the exact period covered, and how bots were
verified. If something was not measured, write **not checked** — never
estimate bot activity and never invent request counts.

---

## Log identification

| Field | Value |
|---|---|
| Site / domain | |
| Log source (server, CDN, hosting panel, tool) | |
| Period covered (start date – end date, with timezone) | |
| Total log lines / requests in the file | |
| Fields available in the log (IP, user-agent, status, bytes, referrer, etc.) | |
| Who supplied the logs | |
| Date analysed | |

## Bot segments

Segment by verified bot where possible, not by user-agent string alone —
user-agents can be spoofed. Record the verification method for each segment.

| Segment | Requests | Unique URLs requested | Verification method (reverse DNS, published IP ranges, user-agent only, not verified) |
|---|---|---|---|
| Googlebot (desktop) | | | |
| Googlebot (smartphone) | | | |
| Other Google crawlers (list them) | | | |
| Bingbot | | | |
| AI crawlers allowed by policy (list them) | | | |
| AI crawlers blocked by policy (list them) | | | |
| Other named bots (list them) | | | |
| Unverified / unknown bots | | | |
| Human traffic (if included in the log) | | | |

## Requests by site section

Use the site's real URL sections. Add or remove rows to match the site;
do not keep example sections that the site does not have.

| Site section (URL pattern) | Bot requests | Share of bot requests (only if calculated from the log) | Notes |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

## Requests by status code

| Status code | Bot requests | Example URLs (real, from the log) | Notes |
|---|---|---|---|
| 200 | | | |
| 301 / 302 / other redirect | | | |
| 404 | | | |
| 410 | | | |
| 5xx | | | |
| 304 (not modified) | | | |

## Wasted crawl patterns

Record only patterns actually seen in the log. For each one, cite real
example URLs from the log.

| Pattern | Requests | Example URLs (real, from the log) | Why it wastes crawl | Suggested handling |
|---|---|---|---|---|
| Parameter / faceted URLs | | | | |
| Internal search results | | | | |
| Calendar / date archives with no value | | | | |
| Session IDs or tracking parameters | | | | |
| Redirect chains hit by bots | | | | |
| 404s hit repeatedly | | | | |
| Non-indexable pages crawled repeatedly | | | | |
| Other (describe) | | | | |

## Important pages and crawl frequency

| Important URL / section | Last bot request in period | Requests in period | Notes |
|---|---|---|---|
| | | | |

If an important page never appears in the log period, say so plainly and
state the period — do not claim it is "never crawled" beyond that period.

## Verification method

Describe exactly how bot identity was verified for this analysis:

- [ ] Reverse DNS lookup (hostname ends with the search engine's domain,
      then forward-confirmed)
- [ ] Published IP ranges from the search engine / crawler operator
- [ ] User-agent string only (weak — mark affected rows "not verified")
- [ ] Not verified — all bot figures must be labelled unverified

Notes on verification:

## Not checked in this analysis

- [ ] Full period requested vs period actually supplied — gaps:
- [ ] Bots with no log access (for example, crawlers that do not appear):
- [ ] Comparison with crawl export — not checked / checked
- [ ] Comparison with Google Search Console — not checked / checked
- [ ] Other gaps:

## Rules

1. Every count comes from the log file named above, for the period named
   above. No source and period, no number.
2. Example URLs are copied from the log, never invented.
3. Unverified bots are labelled unverified. A user-agent string alone is
   not proof of identity.
4. Blank or unknown means **not checked** — write those words.
5. Do not recommend blocking a crawler the site owner has not decided on;
   record the owner's AI crawler policy from `data/site.json` first.
