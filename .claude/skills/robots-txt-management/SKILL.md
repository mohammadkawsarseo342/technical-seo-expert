---
name: robots-txt-management
description: "Audit and safely edit robots.txt crawl rules, including AI crawler choices. Use when the user asks to block or allow a crawler, fix pages blocked from crawling, review robots.txt, decide on GPTBot or other AI bots, or check why Google cannot crawl a section."
---

## When to use it

Use this skill whenever crawl access rules are created, changed, or suspected of causing harm.

- The user asks to write, review, or fix robots.txt for any crawler or site section.
- Pages are missing from search and a Disallow rule, CDN, or WAF setting may be blocking crawlers.
- The owner must decide whether AI training, AI search, or user-triggered AI bots may crawl.
- A staging, admin, search, cart, or parameter area needs crawl control.
- A migration or launch requires removing a staging block or adding a sitemap reference.
- Do not use robots.txt for privacy, security, or removing indexed pages; it does none of those.

## Inputs needed — do not guess

Gather the current rules and the owner's intent before proposing a single line.

- `data/site.json`: domain, preferred host, CMS, environment, and any recorded crawler decisions.
- The live robots.txt fetched from the exact host, with fetch date, status, and full contents.
- A dated crawl export showing blocked URLs, indexability, and sections that must stay crawlable.
- Google Search Console coverage/indexing data for blocked or excluded URLs, with date range.
- `data/audit-templates/technical-audit-checklist.md` and `data/audit-templates/site-error-log.md`.
- `data/gsc-templates/gsc-technical-sheet.md` for recording GSC evidence with source and date.
- The owner's goals for search visibility, AI answers, content licensing, and server load.
- CDN/WAF bot-management settings, since they can block crawlers silently outside robots.txt.
- Honesty rule: report only fetched rules and dated exports; untested rules are "not checked".
- Honesty rule: an empty field means ask the owner; never invent intent, traffic, or bot activity.
- Honesty rule: label example rules and sample URLs as sample data when illustrating a pattern.

## Exact steps

1. Fetch `/robots.txt` on the canonical host; confirm 200 status, plain text, and no redirect chain.
2. Parse groups: one group per crawler user-agent, with rules applying only to that group.
3. Remember Google supports user-agent, allow, disallow, and sitemap; it ignores crawl-delay and other fields.
4. Apply longest-match logic when testing: the most specific matching rule wins for Google.
5. List every Disallow and map it to real URLs from the crawl; flag rules matching important pages.
6. Check that CSS, JavaScript, images, and API resources needed for rendering are not blocked.
7. State the core limit plainly: Disallow stops crawling, not indexing.
8. Explain that a blocked URL can still appear in results without a snippet if linked elsewhere.
9. Never block a noindex page in robots.txt, because noindex requires the crawler to fetch the page.
10. For removal from the index, plan noindex, authentication, 404/410, or GSC removal instead.
11. Confirm robots.txt is not a security or access control; sensitive areas need real authentication.
12. Verify the `Sitemap:` line uses the full absolute URL of the sitemap index.
13. Separate AI crawlers into training, search, and user-triggered categories before deciding.
14. Training bots include GPTBot and ClaudeBot; Google-Extended is a token, not a crawler.
15. Note Google-Extended does not affect Search or AI Overviews inclusion or ranking.
16. Search bots include OAI-SearchBot, Claude-SearchBot, and PerplexityBot.
17. Warn that blocking AI search bots can remove the site from those AI answers.
18. User-triggered agents include ChatGPT-User and Claude-User; robots rules may not apply to them.
19. Present AI access as a business decision with trade-offs, not as an SEO requirement.
20. Record the owner's AI crawler choice and date in `data/site.json`.
21. Check CDN/WAF bot settings for silent blocks on Googlebot or chosen AI crawlers.
22. Draft the new file, then test representative URLs per rule before deploying anything.
23. Test allowed and blocked cases: homepage, key landing page, admin, search, parameters, assets.
24. Deploy, re-fetch the live file, and diff it against the approved draft.
25. Monitor GSC and server logs after release; record dates and sources for any change observed.
26. Never recommend cloaking, doorway pages, hidden text, or fake reviews/ratings as crawl tactics.

27. Check for accidental rules inherited from staging, plugins, or a previous agency's template.
28. Confirm query-string patterns do not accidentally match clean canonical URLs.
29. Verify trailing-slash and folder patterns match the intended directory, not a longer prefix.
30. Document each non-obvious rule with owner, purpose, and date added in the error log.
31. After deployment, watch GSC blocked-by-robots reporting for unexpected growth.
32. Re-test rules after CMS, plugin, CDN, or WAF changes that can rewrite the file.

## Output

Deliver rules the owner understands and a developer can deploy without interpretation.

- The current file annotated line by line: what each group and rule actually does.
- A risk list: rules blocking important pages, assets, or noindex pages, with example URLs.
- The proposed robots.txt in full, ready to deploy, with comments kept minimal and accurate.
- A test table: URL, crawler, expected result, tested result, date, and tool or method used.
- An AI crawler decision table covering training, search, and user-triggered agents separately.
- The recorded decision for `data/site.json`, plus any CDN/WAF settings that must change too.
- Clear warnings: no indexing removal, no security protection, and no guarantee of crawl behaviour.
- Update `data/audit-templates/site-error-log.md` with findings, dates, and sources.

## Quality bar

- Every rule is intentional, tested against real URLs, and mapped to an owner-approved purpose.
- Important pages and rendering assets remain crawlable by the crawlers the owner wants.
- No noindex page is blocked; no private area relies on robots.txt for protection.
- Unsupported fields such as crawl-delay are not presented as effective for Google.
- AI crawler choices are explicit per category and recorded with a date in `data/site.json`.
- The sitemap reference is present, absolute, and points to a live sitemap index.
- Claims rest on fetched files and dated exports; anything untested is marked "not checked".
- No invented bot-traffic numbers and no ranking guarantee; guarantee appears only in negations.
- Every Disallow pattern was tested against both a URL it should block and one it must not.
- No rule depends on unsupported fields for Google, and that limit is stated to the owner.
- Staging and production files differ deliberately and are never copied across blindly.
- Rule ownership is documented so future editors know what can safely change.
- CDN/WAF settings were checked, or explicitly marked "not checked" with a follow-up owner.
- The deployed live file matches the approved draft byte for byte in its rules.

## Failure fixes

- Important pages blocked: narrow the Disallow pattern or add a more specific Allow, then retest.
- Blocked URLs still indexed: remove the block, add noindex or authentication, and allow recrawl.
- Google cannot render pages: unblock required CSS/JS/images and verify with a URL inspection test.
- Rules work for one bot but not another: check for separate groups and crawler-specific handling.
- CDN/WAF blocks crawlers despite clean robots.txt: adjust bot settings and verify in server logs.
- Staging block left after launch: remove `Disallow: /`, resubmit the sitemap, and monitor GSC.
- AI answers lost after a block: revisit the search-bot decision with the owner; do not silently reverse it.
- If intent or access is unknown, stop, mark it "not checked", and ask rather than guessing.
