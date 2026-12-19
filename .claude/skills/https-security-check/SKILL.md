---
name: https-security-check
description: "Audit HTTPS, certificates, mixed content, redirects, HSTS, and site security signals affecting search. Use when the user asks about SSL or HTTPS errors, not-secure warnings, mixed content, security headers, a hacked site, or Google Search Console security issues and manual actions."
---

## When to use it

Use this skill when transport security or a security incident may affect users or search visibility.

- The browser shows not-secure, certificate, or mixed-content warnings on any page.
- An http-to-https migration is planned, half-finished, or producing redirect chains.
- GSC reports HTTPS issues, security issues, or a manual action.
- The site shows signs of hacking: injected pages, spam links, defacement, or strange redirects.
- The owner asks about HSTS or security headers and what they actually do.
- Do not use this skill as a full penetration test; escalate suspected breaches to security specialists.

## Inputs needed — do not guess

Security claims need live checks and dated evidence, not assumptions.

- `data/site.json`: domain, subdomains, host/CDN, CMS, certificate provider, and admin contacts.
- Live fetches of http and https homepages and key templates, with status codes and dates.
- A dated crawl export flagging mixed content, insecure resources, and redirect chains.
- GSC HTTPS report, security issues report, and manual actions report, captured with dates.
- `data/gsc-templates/gsc-technical-sheet.md` for recording GSC evidence with source and date.
- `data/audit-templates/technical-audit-checklist.md` and `data/audit-templates/site-error-log.md`.
- Certificate details: issuer, expiry, covered hostnames, and auto-renewal status.
- Backup status and CMS/plugin/theme versions, plus who can deploy server configuration.
- Honesty rule: report only checks actually run, with date and tool; the rest is "not checked".
- Honesty rule: an empty field means ask the owner or host; never invent expiry dates or versions.
- Honesty rule: sample URLs used to illustrate an issue are labelled sample data.

## Exact steps

1. Fetch the https homepage and key templates; confirm a valid certificate with no browser warnings.
2. Verify the certificate covers every hostname in use, including www, subdomains, and CDN hosts.
3. Record issuer and expiry; confirm auto-renewal is enabled and monitored before expiry.
4. Fetch the http version and confirm a single-hop 301 redirect to the https canonical URL.
5. Test www/non-www and trailing-slash variants; each must land on the preferred form in one hop.
6. Crawl for mixed content: http images, scripts, stylesheets, fonts, iframes, and form actions.
7. Fix mixed content at the source URL or template; do not rely on browser auto-upgrading alone.
8. Update internal links, canonicals, sitemap, hreflang, and structured data to https URLs.
9. Check the GSC HTTPS report for pages Google considers not served over https.
10. Review security headers as hygiene: HSTS, X-Content-Type-Options, Referrer-Policy, frame controls.
11. Present headers honestly as good practice, never as ranking promises or traffic levers.
12. Enable HSTS only after confirming every subdomain is ready to serve https permanently.
13. Start HSTS with a modest max-age, monitor, then extend once the rollout is proven stable.
14. Check GSC manual actions and security issues reports; record status, date, and exact wording.
15. If hacked: preserve evidence, take backups, identify injected files/pages, and clean at the source.
16. Remove spam pages and injected links, patch the entry point, and reset credentials and keys.
17. Request review in GSC only after cleanup is verified by a fresh crawl and manual checks.
18. Keep CMS, plugins, themes, and server software updated; remove unused extensions entirely.
19. Enforce strong unique passwords and two-factor authentication for admin and hosting accounts.
20. Confirm automated backups exist, are stored off-server, and have been test-restored.
21. Limit admin accounts to people who need them; review user lists and file permissions.
22. Never use cloaking, doorway pages, hidden text, or fake reviews/ratings, hacked or otherwise.
23. Re-crawl after fixes: status codes, mixed content, canonicals, and redirect hops.
24. Monitor certificate expiry, GSC security reports, and uptime on a named schedule.
25. Log incidents, fixes, and verification dates in `data/audit-templates/site-error-log.md`.
26. State plainly what was not tested, such as penetration testing, as "not checked".

27. Check cookie flags on session and admin cookies: Secure, HttpOnly, and SameSite where suitable.
28. Verify password-reset, login, checkout, and form pages force https without exception.
29. Review third-party scripts and embeds for insecure sources or abandoned providers.
30. Confirm error pages and maintenance pages do not leak server versions or stack traces.
31. Test the site after certificate renewal to confirm the new chain serves correctly everywhere.
32. Document an incident contact list so a future compromise is escalated within hours, not days.

## Output

Deliver a security posture summary with fixes ordered by user risk, not by SEO fashion.

- Certificate summary: hostnames covered, issuer, expiry, renewal method, and check date.
- Redirect map: http, www, and slash variants with hop counts and final canonical targets.
- Mixed-content list grouped by template and resource type, with the source fix for each.
- GSC evidence: HTTPS, security issues, and manual actions status, dated and quoted accurately.
- Header review table: present/missing, recommended value, and an honest hygiene-only framing.
- HSTS readiness verdict per subdomain, with rollout steps if and only if all are ready.
- Hardening checklist: updates, accounts, two-factor authentication, backups, and monitoring.
- A plain statement that these fixes protect users and trust, with no guarantee of ranking change.

## Quality bar

- Every public hostname serves a valid certificate and a warning-free https experience.
- All http and host variants redirect in a single 301 hop to the https canonical form.
- Zero mixed-content resources remain on crawled templates, verified by a dated re-crawl.
- Internal links, canonicals, sitemap, hreflang, and schema all use https URLs consistently.
- HSTS is enabled only when all subdomains are confirmed ready, with a staged rollout.
- GSC security and manual action status is reported from dated evidence, never assumed clean.
- Untested areas are marked "not checked"; no invented breach statistics or risk percentages.
- No ranking guarantee language; guarantee appears only in negations.
- Session and admin cookies carry Secure and HttpOnly flags, with SameSite set deliberately.
- Login, checkout, reset, and form pages are https-only with no insecure fallback.
- Third-party scripts and embeds are inventoried, current, and served over https.
- Error and maintenance pages expose no version details or debug output.
- Post-renewal certificate serving was verified live on every hostname.
- An incident contact and escalation path is documented in `data/site.json`.

## Failure fixes

- Certificate expired or mismatched: renew/reissue for all hostnames and verify in a fresh browser check.
- Mixed content persists: search templates, uploads, and third-party embeds for hard-coded http URLs.
- Redirect chains or loops: consolidate rules so each variant reaches the final URL in one hop.
- HSTS broke a subdomain: fix that subdomain's https immediately; prevention is the readiness check.
- GSC flags hacked content: clean injected material, patch the hole, then request review with evidence.
- Manual action present: address the exact violation named, document the cleanup, and request review.
- Updates keep breaking the site: stage updates, back up first, and test key templates before release.
- If access or evidence is missing, report "not checked" and request it instead of guessing.
