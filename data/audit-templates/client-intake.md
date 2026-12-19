# Client Intake — Technical SEO

Ask these questions before starting a technical audit. Record the client's
answers in their own words where possible. If the client does not know, write
**unknown** — do not fill gaps with assumptions, and do not promise outcomes
during intake.

Site: ______________________  Date: ____________  Answered by: ____________

---

## 1. The site and the business

- What is the site for, and what does a successful visit look like
  (sale, lead, booking, sign-up, read)?
- Which pages or sections matter most to the business?
- Which countries and languages does the site target?
- Who are the main competitors, in the client's view?

## 2. Site history

- When did the site launch, and on what platform?
- Has the site ever moved domain, changed URL structure, or been redesigned?
  When, and what happened to traffic afterwards (client's account — label it
  as reported, not measured, unless data is supplied)?
- Has the site ever had a manual action, security incident, or hack?
- Has any previous SEO work been done? By whom, and what was changed?
- Are there old domains or subdomains that should redirect here?

## 3. Platform and development

- CMS / platform and version:
- Theme / framework, and is it custom or off-the-shelf?
- Key plugins or apps that affect URLs, redirects, sitemaps, or schema:
- Who develops and deploys changes, and how often?
- Is there a staging site? URL:
- How are changes tested before going live?

## 4. Access available

Tick what is actually available now — not what might be arranged later.
Anything unticked is a limit on the audit and must be named as not checked
in the report.

- [ ] Google Search Console (property: ____________, access level: ______ )
- [ ] Google Analytics or other analytics (which: ____________ )
- [ ] Server / CDN log files (period available: ____________ )
- [ ] Staging site access
- [ ] CMS admin access (read-only is enough for an audit)
- [ ] Hosting / server configuration access
- [ ] Previous crawl exports or audit reports
- [ ] None of the above yet — audit is limited to public checks

## 5. Known problems

- What problems has the client already noticed (indexing, speed, errors,
  traffic drops)? When were they first noticed?
- Are there pages the client believes should rank or be indexed but are not?
- Any error messages, warnings, or emails from Google?
- Anything recently broken or recently fixed?

## 6. Recent and planned changes

- What changed on the site in the last few months (releases, content,
  redirects, robots.txt, sitemap, tracking)?
- What changes are planned during the audit period?
- Is a migration, redesign, or replatform planned? When?

## 7. Policies and decisions

- AI crawler policy: which AI crawlers, if any, should be allowed or blocked?
  Who decides? (Record the answer in `data/site.json`.)
- Are there sections that must stay out of search (private, legal, test)?
- Brand or legal constraints on titles, schema, or content?
- Who approves technical changes, and who implements them?

## 8. Business priorities

- If only three technical fixes could be done first, what would the client
  choose, and why?
- Deadlines or peak seasons the work must respect:
- How will the client judge whether the work helped? (Agree this now, in
  measurable terms the available data can actually show.)

---

## Honesty notes for whoever runs the intake

1. Record answers as reported. A client's memory of a traffic drop is a lead
   to investigate, not a measured fact — label it "client-reported".
2. Unknown stays unknown. Write it down; it becomes a not-checked item or a
   question for the developer, never a guessed answer.
3. Do not promise rankings, traffic, or timelines during intake. Explain
   what a technical audit can and cannot establish.
4. Confirm access by actually opening it. "We have GSC" is not the same as
   access granted and working.
5. Transfer confirmed facts into `data/site.json`; leave everything else blank.
