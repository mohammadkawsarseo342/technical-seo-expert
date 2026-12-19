# Technical SEO When Claude Is an Expert

Better Data. Better Skills. Better Rankings.

Claude already knows technical SEO in general. What it does
not know is *your site's* technical reality: what Google
Search Console (GSC) actually recorded for your pages, what
a crawl of your site actually found, which URLs return
errors, which templates are slow for real visitors, what
your server logs show Googlebot doing, and which pages
Google chose to index — or chose not to. Generic prompts
get generic checklists because the data is missing.

This pack fixes that. It has 16 skills in `.claude/skills/`
and a `data/` folder holding your site's real facts and
dated data sheets: `data/site.json` plus crawl, audit, GSC,
reporting and schema templates. Skills plus real technical
data — GSC data, crawl exports, log files and the site's
actual errors — equal expert answers: decisions about this
site, this template and this URL set, from evidence you can
point to.

The honesty rule runs through everything: **Claude never
invents the data.** No invented crawl counts, indexation
numbers, Core Web Vitals scores, error rates, traffic or
results. Data is recorded only from what was actually
checked, with date and source. Untested means "not
checked". An empty field means ask, never invent. Sample
data is labelled sample. And this pack makes no ranking
guarantees and no traffic guarantees: search engines decide
what to crawl, index and rank, and fixing technical
problems removes obstacles — it does not compel a search
engine to rank any page in any position. Anyone who
promises otherwise is guessing with your budget.

"Better Rankings" in the tagline is a direction of work,
not a promise of outcome. A site that can be crawled,
rendered, indexed and understood, and that loads well for
real visitors, has removed the technical reasons to be
held back. What happens after that also depends on content,
relevance, competition and links — none of which this pack
controls.

## The 16 skills

| # | Skill | What it does |
| --- | --- | --- |
| 1 | `technical-seo-master` | Orchestrator: audits data completeness, finds blockers first, routes to skills. |
| 2 | `crawl-optimization` | Make important pages easy to crawl; stop wasting crawl on junk URLs. |
| 3 | `indexation-diagnosis` | Diagnose why pages are not indexed, using GSC evidence per URL set. |
| 4 | `core-web-vitals` | Diagnose LCP, INP and CLS from field data first, lab data second. |
| 5 | `site-speed-optimization` | Turn speed findings into prioritised, template-level fixes. |
| 6 | `javascript-seo` | Check rendering: what search engines see vs what users see. |
| 7 | `site-architecture` | Fix site structure, depth and URL patterns so key pages are reachable. |
| 8 | `internal-linking-audit` | Find orphan and under-linked pages; plan internal links with purpose. |
| 9 | `xml-sitemap-optimization` | Sitemaps that list only canonical, indexable, live URLs. |
| 10 | `robots-txt-management` | robots.txt rules that block junk without blocking what matters. |
| 11 | `canonical-duplicate-management` | Canonicals and duplicate URL sets, resolved with consistent signals. |
| 12 | `structured-data-schema` | Schema from real page facts, valid and eligible — never invented. |
| 13 | `hreflang-international-seo` | Hreflang clusters that are complete, reciprocal and self-referencing. |
| 14 | `https-security-check` | HTTPS, certificates, mixed content and security basics that affect trust. |
| 15 | `log-file-analysis` | Read server logs to see what crawlers actually did, not what you hoped. |
| 16 | `technical-audit-reporting` | Turn findings into an honest, prioritised audit and monthly report. |

## Architecture

```text
technical-seo-expert/
  .claude/skills/
    technical-seo-master/SKILL.md
    crawl-optimization/SKILL.md
    indexation-diagnosis/SKILL.md
    core-web-vitals/SKILL.md
    site-speed-optimization/SKILL.md
    javascript-seo/SKILL.md
    site-architecture/SKILL.md
    internal-linking-audit/SKILL.md
    xml-sitemap-optimization/SKILL.md
    robots-txt-management/SKILL.md
    canonical-duplicate-management/SKILL.md
    structured-data-schema/SKILL.md
    hreflang-international-seo/SKILL.md
    https-security-check/SKILL.md
    log-file-analysis/SKILL.md
    technical-audit-reporting/SKILL.md
  data/
    site.json
    site-example.json
    crawl-templates/
    audit-templates/
    gsc-templates/
    reporting-templates/
    schema-templates/
  examples/
    technical-seo-expert-example.md
  WORKFLOW.md
  GLOSSARY.md
  README.md
  LICENSE
```

## How to use

New here? Read `examples/technical-seo-expert-example.md`
once to see the full workflow before starting. Beginners:
follow the 30-day plan in `WORKFLOW.md`. Unfamiliar term?
Check `GLOSSARY.md` — it is written in plain English.

### 1. Clone or copy the pack into a project

Clone this repository, or copy the whole
`technical-seo-expert/` folder into your project, so
`.claude/skills/` sits at the project root. With Claude
Code, the skills then work directly: open the project,
describe the task ("audit indexation for the product
pages"), and Claude loads the matching skill. Keep the
`data/` folder beside the skills — the skills read it.

One pack per site works best. If you run several sites or
clients, keep a separate copy per site so one site's data
never leaks into another site's answers.

### 2. Or use it as a Claude.ai Project

No Claude Code? Create a Project in Claude.ai, upload the
`SKILL.md` files you need plus your filled `data/` sheets
as project knowledge, and paste the relevant skill's
instructions at the start of a chat when you want that
workflow followed exactly. The skills are plain Markdown,
so they travel. What does not travel automatically is
file access: in Claude.ai you attach exports (GSC, crawl,
logs) to the chat yourself, and you save updated data
sheets back to your own copy.

### 3. Fill the data first — with real facts

Before asking for analysis, fill `data/site.json` and the
data sheets in `data/` with real, dated facts:

- `data/site.json` — domain, platform/CMS, languages and
  countries served, key templates and URL patterns,
  sitemap locations, known constraints (who can deploy,
  staging access, release cadence). See
  `data/site-example.json` for the shape; every value in
  the example is sample data, not yours.
- GSC exports in `data/gsc-templates/` — indexation
  (Pages report), performance by page and query, Core Web
  Vitals report, sitemap status. Record the export date
  and the date range covered.
- Crawl exports in `data/crawl-templates/` — status codes,
  titles, canonicals, indexability, depth, inlinks. Record
  the crawler, its settings and the crawl date; a crawl
  with JavaScript rendering off answers different questions
  than one with it on.
- Log extracts, error lists and audit notes in
  `data/audit-templates/` — server errors, redirect chains,
  blocked resources, anything already known.
- Reporting and schema sheets in
  `data/reporting-templates/` and `data/schema-templates/`
  as you reach those steps.

If a field is unknown, leave it empty or write
"not checked". An honest gap produces a question; an
invented value produces a confident wrong answer.

### 4. Start with technical-seo-master

Always start with `technical-seo-master`. It checks whether
the data is complete enough to answer, surfaces blockers
first (pages that cannot be crawled or indexed at all beat
pages that are merely slow), and routes you to the right
skill in the right order. Skipping it is how people spend
a week on schema for pages Google cannot index.

Then work skill by skill, saving each finding — with its
evidence, date and source — back into `data/`, so the next
session starts from facts, not from memory.

## Rules

These rules bind every skill in the pack. If an answer
breaks one, the answer is wrong, however confident it
sounds.

1. **Real data only.** Every number, URL status, error and
   score comes from GSC, a crawl, a log file, a test you
   ran, or the live site — recorded with date and source.
   Nothing is estimated into existence.
2. **"Not checked" is a valid answer.** If it was not
   measured, say so. Never fill a gap with a plausible
   value, a typical value, or last year's value.
3. **No guarantees.** No skill here guarantees rankings,
   traffic, indexation or rich results, and no honest
   reading of the data can. Fixes remove obstacles; search
   engines decide outcomes.
4. **No deceptive techniques.** No cloaking (showing
   crawlers different content than users), no doorway
   pages, no hidden text or hidden links, no fake schema
   (markup for content, reviews or offers that are not on
   the page), and no sneaky redirects. If a fix only works
   when nobody looks at it, it is not a fix.
5. **Consistent signals.** Canonical, sitemap, internal
   links, redirects and hreflang must agree. One strong
   signal contradicted by three others is a suggestion
   search engines may ignore.
6. **Fix templates, not just URLs.** A problem found on
   one product page usually lives in the product template.
   Report the pattern, the affected URL set and the
   evidence, then fix the source.
7. **Measure honestly.** Compare like with like: same
   GSC date-window length, same query/page filters, noted
   seasonality and known algorithm or site changes. A
   shorter window, a cherry-picked query set or an
   unlabelled sample is not a result.
8. **AI crawler access is the owner's choice.** Whether
   to allow or block AI crawlers (training, search and
   user-triggered fetchers are different things — see
   `GLOSSARY.md`) is a business and rights decision for
   the site owner. The skills explain the trade-offs and
   implement the choice correctly in robots.txt; they do
   not make the choice for you, and blocking or allowing
   a crawler is never presented as a ranking tactic.
9. **Do not break the site.** Every change ships with a
   check: what to verify after deploy, what could regress,
   and how to roll back. robots.txt, canonical and
   redirect changes get extra care — a small typo can
   deindex a site.

## FAQ

### Will this rank me #1?

No. Nothing in this pack guarantees a #1 ranking, or any
ranking. Technical SEO makes sure search engines can
crawl, render, index and understand your pages, and that
visitors get a fast, secure experience. Rankings also
depend on content quality and relevance, competition,
links and search-engine judgement. What this pack is
built to do is tie recommendations to your site's real
data instead of generic advice. If a technical blocker is
holding pages back, removing it is necessary work; it is
never, by itself, a promised position.

### Do I need Claude Code?

No. Claude Code is the smoothest route because
`.claude/skills/` loads automatically and Claude can read
your `data/` folder and exports directly. But the skills
are plain Markdown: use them in a Claude.ai Project (see
"How to use" above), or paste a skill into any Claude chat
along with your data. What you cannot skip is the data —
without GSC exports, a crawl or logs, any setup gives
generic answers.

### Can I use this for clients?

Yes. The pack is MIT-licensed (see `LICENSE`), so you may
use it commercially, including for client work, and modify
it. Keep one copy of `data/` per client, never mix client
data between copies, and report to clients under the same
honesty rules: evidence, dates, "not checked" where true,
and no promised rankings.

### Where does the data come from?

From you. Claude does not have access to your Google
Search Console, your server logs or your analytics unless
you provide them. The pack tells you exactly what to
export — GSC Pages and Performance reports, Core Web
Vitals report, a crawl export from your crawler of choice,
server access logs, and live checks of robots.txt,
sitemaps and key URLs — and the `data/` templates give
each export a dated home. If a source is unavailable (for
example, no log access on shared hosting), record that as
a known limitation and work from the sources you have.

### How long until results?

Honestly: it depends, and anyone who gives you a fixed
number of days is guessing. Some fixes show in GSC within
days of Google recrawling the affected URLs; indexation
and performance changes often take weeks to read reliably,
and large sites recrawl slowly. Core Web Vitals field data
is collected over a rolling window, so even an instant fix
takes time to fully show. Use `WORKFLOW.md`: fix blockers
first, note deploy dates, then compare same-length GSC
windows before and after. Judge trends over weeks, not
day-to-day wiggles.

### What about AI Overviews and AI crawlers?

Two separate questions. For AI Overviews and similar
answer features, there is no special schema and no
separate submission: the practical bar is the same as for
search — pages must be indexed and eligible to show a
snippet, with clear, accurate content that answers the
question. Technical work that helps is the ordinary kind:
indexable pages, consistent canonicals, fast templates,
honest structured data. Nothing here guarantees inclusion
in an AI Overview, and be wary of anyone selling a markup
trick for it.

For AI crawlers: training crawlers, AI search crawlers
and user-triggered fetchers are different agents with
different purposes (see `GLOSSARY.md`). Allowing or
blocking each is the site owner's choice, made for
business, licensing and traffic reasons — not because a
skill says so. `robots-txt-management` helps you express
that choice correctly and check that you have not
accidentally blocked search crawlers you meant to allow.

## Licence

MIT. See `LICENSE`. Copyright (c) 2026 Mohammad Kawsar.
