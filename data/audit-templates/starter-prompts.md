# Starter Prompts

One ready-to-copy prompt per skill, plus three follow-up prompts. Copy a
prompt, replace the bracketed parts with real details, and paste it to Claude
with this skill pack available.

Every prompt follows the same honesty rules: use only real, sourced, dated
data; never invent numbers or URLs; mark anything missing or unmeasured as
**not checked**. Before using any prompt, fill in `data/site.json` from real
facts only (leave unknown fields blank) — never copy values from
`data/site-example.json`, which is sample data.

---

## 1. technical-seo-master

```text
Use the technical-seo-master skill. Read data/site.json first and treat any
blank field as unknown. I want an overall technical SEO assessment of
[site/domain] and a prioritised plan of what to check and fix first.
Use only evidence I provide or that is in the data/ files
(data/crawl-templates/, data/gsc-templates/, data/audit-templates/).
Do not invent numbers, URLs, or findings. Mark anything you cannot verify
as "not checked" and list what data you would need to check it.
End with: top priorities, quick wins, and honest limits of this assessment.
```

## 2. crawl-optimization

```text
Use the crawl-optimization skill. Read data/site.json and
data/crawl-templates/crawl-data-sheet.md (and
data/crawl-templates/log-file-sheet.md if log data is filled in).
Analyse crawl efficiency for [site/domain]: wasted crawl patterns, redirect
chains, parameter URLs, and important pages that are hard to reach.
Base every count on the dated crawl/log data in those files; if a sheet is
blank or missing, say so and mark the affected checks "not checked".
Do not estimate counts. Give fixes in priority order with a verification
step for each.
```

## 3. indexation-diagnosis

```text
Use the indexation-diagnosis skill. Read data/site.json and
data/gsc-templates/gsc-technical-sheet.md. Diagnose why pages on
[site/domain] are not indexed, using the Page Indexing reasons and counts
recorded there with their date. Separate confirmed causes (evidence cited)
from possible causes (labelled as unconfirmed). If GSC data is missing or
undated, mark indexation status "not checked" and tell me exactly what to
export from Google Search Console. Do not invent counts or reasons.
```

## 4. core-web-vitals

```text
Use the core-web-vitals skill. Read data/site.json and the Core Web Vitals
section of data/gsc-templates/gsc-technical-sheet.md. Assess LCP, INP, and
CLS for [site/domain] on mobile and desktop from the field data recorded
there, with its date. Clearly separate field data from any lab data I
provide, and label lab results as lab data. If field data is missing, mark
that metric "not checked" — do not substitute a lab score as if it were
real-user data. Give prioritised fixes tied to the failing metric.
```

## 5. site-speed-optimization

```text
Use the site-speed-optimization skill. Read data/site.json. I will provide
[speed test results / crawl data / page URLs to discuss]. Identify the
biggest speed problems for [site/domain] — server response, images,
render-blocking resources, unused JS/CSS — using only the evidence provided.
State the source and date of every measurement. Anything not measured is
"not checked"; do not quote generic statistics. Give fixes in order of
likely impact, note any risk to functionality, and say how to re-measure.
```

## 6. javascript-seo

```text
Use the javascript-seo skill. Read data/site.json (especially platform_cms).
Assess JavaScript rendering risks for [site/domain] from the evidence I
provide: [raw vs rendered HTML comparison / GSC URL Inspection results /
crawl with rendering on and off]. Check whether main content, links, titles,
canonicals, and structured data survive rendering. If no rendered evidence
is provided, mark rendering checks "not checked" and list exactly what to
capture. Do not assume the framework's behaviour without evidence.
```

## 7. site-architecture

```text
Use the site-architecture skill. Read data/site.json and
data/crawl-templates/crawl-data-sheet.md (depth and orphan sections).
Review the architecture of [site/domain]: click depth of important pages,
orphan pages, URL structure, pagination, and faceted navigation. Use only
the dated crawl data in the sheet; if depth or orphan data is missing, mark
it "not checked" instead of guessing the structure. Recommend structural
changes in priority order and flag any that would change URLs.
```

## 8. internal-linking-audit

```text
Use the internal-linking-audit skill. Read data/site.json and
data/crawl-templates/crawl-data-sheet.md. Audit internal linking on
[site/domain] from the crawl data provided: important pages with few or no
internal links, broken internal links, links to redirecting URLs, and
anchor-text patterns. Cite real example URLs from the export only. If link
data was not exported, mark those checks "not checked" and say what export
is needed. Give a prioritised list of link additions and fixes.
```

## 9. xml-sitemap-optimization

```text
Use the xml-sitemap-optimization skill. Read data/site.json (sitemap_url)
and the sitemaps section of data/gsc-templates/gsc-technical-sheet.md.
Review the sitemap(s) for [site/domain]: only canonical, indexable,
200-status URLs; accurate lastmod; submitted in GSC; referenced in
robots.txt. Base counts on the dated GSC/crawl data provided. If the
sitemap itself or GSC sitemap data is not provided, mark those checks
"not checked". List exact URLs to remove or fix only from real evidence.
```

## 10. robots-txt-management

```text
Use the robots-txt-management skill. Read data/site.json (robots_txt_url
and ai_crawler_policy). Review the robots.txt for [site/domain] that I
provide below / at the URL in site.json. Check for accidentally blocked
sections, blocked rendering resources, and whether the rules match the
owner's AI crawler policy recorded in site.json. If no policy is recorded,
flag it as a decision needed — do not decide it for the owner. If the
current file is not provided, mark the review "not checked". Show any
proposed file in full, with a line-by-line explanation and risks.
```

## 11. canonical-duplicate-management

```text
Use the canonical-duplicate-management skill. Read data/site.json and the
canonical sections of data/crawl-templates/crawl-data-sheet.md. Diagnose
canonical and duplicate-URL problems on [site/domain]: canonicals pointing
to redirects, non-indexable or error URLs; conflicting signals between
canonicals, sitemap, internal links, and hreflang; www/non-www, http/https,
trailing-slash, and parameter duplicates. Use only dated crawl/GSC evidence
provided; mark anything unmeasured "not checked". Do not invent example
URLs. Give fixes that make all signals agree.
```

## 12. structured-data-schema

```text
Use the structured-data-schema skill. Read data/site.json and
data/schema-templates/schema-examples.md. Recommend and draft JSON-LD for
[page type / URL] on [site/domain] using only content visible on the page.
Mark every placeholder clearly; never fill placeholders with sample data
from data/site-example.json. No fake or self-serving ratings. Do not use
retired rich-result types listed in the schema examples file. If the page
content is not provided, mark content-matching "not checked" and ask for
the page. End with validation steps (Rich Results Test) before publishing.
```

## 13. hreflang-international-seo

```text
Use the hreflang-international-seo skill. Read data/site.json
(target_countries_languages). Audit hreflang for [site/domain] from the
evidence I provide: [crawl export / page source / sitemap]. Check return
tags, valid language/region codes, canonical and indexable hreflang URLs,
and x-default. If the site has one language/region version, say hreflang
is not applicable and why. If no evidence is provided, mark checks
"not checked". Cite real URLs only; do not invent language versions.
```

## 14. https-security-check

```text
Use the https-security-check skill. Read data/site.json and the HTTPS
section of data/gsc-templates/gsc-technical-sheet.md. Check HTTPS and
basic security signals for [site/domain] from the evidence provided:
certificate validity, http-to-https redirects, mixed content, HSTS, and
the GSC HTTPS and security reports with their dates. Anything not evidenced
is "not checked" — do not declare the site secure from a homepage glance.
List fixes in priority order with verification steps.
```

## 15. log-file-analysis

```text
Use the log-file-analysis skill. Read data/site.json and
data/crawl-templates/log-file-sheet.md. Analyse the log data recorded there
for [site/domain]: bot segments, requests by section and status, wasted
crawl patterns, and crawl frequency of important pages. Respect the period
and verification method recorded in the sheet; label unverified bots as
unverified. If the sheet is blank or the period is missing, mark the
analysis "not checked" and specify the log export needed. Never estimate
request counts.
```

## 16. technical-audit-reporting

```text
Use the technical-audit-reporting skill. Read data/site.json,
data/audit-templates/technical-audit-checklist.md,
data/audit-templates/site-error-log.md, and
data/reporting-templates/audit-report-template.md. Turn the completed
checklist and error log for [site/domain] into a client audit report:
summary, evidence, findings by priority, fixes, measurement plan, and
honest limits. Every number must trace to a dated source in the data/
files. Every "not checked" checklist item must appear in the honest-limits
section. No guarantees of rankings or traffic. Also update
data/reporting-templates/fix-tracker.md rows for agreed fixes.
```

---

## Follow-up prompts

### Follow-up 1 — Verify a fix

```text
The fix for [issue] on [URL/pattern] is now live. Using
data/reporting-templates/fix-tracker.md and
data/audit-templates/site-error-log.md, tell me exactly how to verify it
(re-crawl, GSC URL Inspection, live check), what result counts as fixed,
and what to record in the tracker. Do not mark it verified until I provide
the verification evidence; until then it stays "not checked".
```

### Follow-up 2 — Prioritise the fix list

```text
Here is the current fix list from data/reporting-templates/fix-tracker.md
for [site/domain]. Re-prioritise it by impact on indexation and important
pages first, then effort, using only the evidence recorded in the tracker
and data/audit-templates/site-error-log.md. Flag any item whose evidence
is missing or undated as "not checked" rather than ranking it on
assumptions. Explain the order in plain language for the client.
```

### Follow-up 3 — Quality-check this output

```text
Run data/audit-templates/output-quality-checklist.md over the output above.
Check line by line: every number sourced and dated, no invented statistics
or URLs, missing data marked "not checked", fixes prioritised, no
guarantees, and no cloaking, doorway, hidden-text, or fake-rating advice.
List every item that fails, quote the offending line, and give the corrected
version. If everything passes, say so item by item — do not just say "looks
good".
```
