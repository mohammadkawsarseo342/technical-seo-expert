# Output Quality Checklist

Run this checklist over any output produced with this skill pack — an audit,
a diagnosis, a fix list, a report, a schema block, a robots.txt draft —
before it reaches the client or goes live. Every box must be ticked, or the
output goes back for correction. If a box cannot be ticked because data is
missing, the output itself must say so.

Output checked: ______________________  Date: ____________  Checker: ____________

---

## Evidence and honesty

- [ ] Every number in the output is sourced and dated (tool / report + date).
- [ ] No invented statistics, percentages, counts, or benchmarks anywhere.
- [ ] Example URLs are real URLs copied from an export, report, or live check
      — none are made up.
- [ ] Anything not measured is marked **not checked** in the output itself,
      not silently omitted.
- [ ] Sample data from `data/site-example.json` appears nowhere in the output.
- [ ] Client-reported claims are labelled as reported, not presented as measured.
- [ ] Lab data (for example PageSpeed Insights) is labelled lab data and not
      presented as real-user field data.
- [ ] Blank fields in `data/site.json` were treated as unknown, not filled
      by assumption.

## Diagnosis quality

- [ ] Each finding states the evidence behind it, not just the conclusion.
- [ ] Causes are distinguished from symptoms (for example, "not indexed
      because canonical points elsewhere" vs "not indexed").
- [ ] Alternative explanations were considered where the evidence is ambiguous,
      and uncertainty is stated plainly.
- [ ] Severity reflects impact on important pages and indexation, not fix effort.
- [ ] Findings are prioritised (fix first / fix next / monitor), with a reason
      for the order.
- [ ] Duplicate or pattern-level issues are grouped, not repeated per URL.

## Recommendations

- [ ] Every fix is specific enough for a developer to implement without guessing.
- [ ] Fixes do not conflict with each other (canonical vs sitemap vs hreflang
      vs internal links all agree).
- [ ] No recommendation involves cloaking, doorway pages, hidden text or
      links, fake reviews/ratings, or any other deceptive practice.
- [ ] No ranking, traffic, or revenue guarantees are made or implied.
- [ ] Expected effects are described honestly ("removes a barrier to
      indexing"), not as promised outcomes.
- [ ] Risks and side effects of each significant change are stated
      (for example, redirect or robots.txt changes).
- [ ] A verification step is given for each fix (re-crawl, GSC check, live test).
- [ ] Anything needing the site owner's decision (for example AI crawler
      policy) is flagged as a decision, not decided unilaterally.

## Structured data (if included)

- [ ] Markup matches visible page content exactly.
- [ ] No fake or self-serving ratings/reviews.
- [ ] No retired rich-result types are recommended (see
      `data/schema-templates/schema-examples.md`).
- [ ] Placeholders are clearly marked and none were left filled with sample data.
- [ ] Validation in the Rich Results Test / Schema Markup Validator is
      instructed or already done and dated.

## Presentation

- [ ] The output is readable by its intended audience (client vs developer).
- [ ] Honest limits are stated: what was not checked and why
      (no access, no logs, no field data).
- [ ] Dates are on the output, and stale data is not presented as current.
- [ ] Next steps name an owner, or state plainly that ownership is unassigned.

## Sign-off

- [ ] All boxes above are ticked, or every unticked box is explained here:

Notes:
