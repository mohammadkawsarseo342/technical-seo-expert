# Glossary — Technical SEO in Plain English

Better Data. Better Skills. Better Rankings.

Plain-English definitions for the terms used in this
pack. Where a term has a precise technical meaning, the
definition keeps it; where people commonly misuse a term,
that is called out. If a definition here and a live
search-engine document disagree, trust the live document
and note the date you checked.

## Crawling and indexation

**Crawler (bot, spider).** A program a search engine uses
to fetch pages, following links and sitemaps. Google's
main crawler is Googlebot. A crawler fetching a page does
not mean the page will be indexed or ranked.

**Crawl budget.** The amount of crawling a search engine
is willing and able to do on your site in a given period.
It is not a fixed number you can look up; it depends on
the site's size, health, popularity and server responses.
It mainly matters for large sites: if crawl is wasted on
junk URLs, important pages get visited less often. Small
sites usually do not have a crawl-budget problem; they
have a "pages not worth indexing" or "signals unclear"
problem instead.

**Crawl waste.** Crawler visits spent on URLs that should
not be indexed or do not matter: filter combinations,
parameter duplicates, internal search results, endless
calendar pages, error pages. Reducing waste is the point
of `crawl-optimization`.

**Indexation (indexing).** A search engine storing a page
in its index so it can be shown in results. Crawled is
not indexed, and indexed is not ranked. GSC's Pages report
shows indexed pages and reasons pages are not indexed.

**Indexable.** A page that is allowed and able to be
indexed: reachable, returns a success status, not blocked
from indexing by noindex, and not canonicalised to a
different URL. "Indexable" describes the page's signals;
the search engine still decides.

**Noindex.** A directive (meta tag or HTTP header) telling
search engines not to index a page. The page must be
crawlable for the directive to be seen — blocking a
noindexed page in robots.txt can prevent the noindex from
ever being read. Noindex is for pages users may visit but
search results should not show (thank-you pages, internal
search, account pages).

**Robots.txt.** A file at the site root telling crawlers
which paths they may or may not fetch. It controls
crawling, not indexation: a blocked URL can still appear
in results (without a description) if other pages link to
it. Use noindex to keep a page out of the index; use
robots.txt to stop wasteful fetching.

**XML sitemap.** A file listing URLs you want search
engines to know about. It is a hint, not an order:
listing a URL does not get it indexed, and unlisted URLs
can still be indexed. A good sitemap lists only canonical,
indexable, live URLs — anything else teaches search
engines to trust it less.

**Canonical URL / canonical tag.** When several URLs show
the same or near-same content, the canonical is the one
you want indexed and ranked. The `rel="canonical"` tag
declares it. It is a strong hint, not a command: if
internal links, sitemaps and redirects point at the
duplicate instead, search engines may choose differently.
GSC shows the canonical Google chose when it differs.

**Duplicate content.** The same or very similar content at
multiple URLs (parameters, trailing slashes, print
versions, copied product descriptions). The usual risk is
not a penalty; it is split signals and the wrong URL
ranking. Fix with canonicals, redirects and consistent
internal links.

**Redirect.** A server response sending visitors and
crawlers from one URL to another. A 301 is permanent
(use for moved pages; signals consolidate to the target),
a 302/307 is temporary. A redirect chain is A → B → C:
slow, fragile, and a sign of layered migrations. Aim for
one hop, straight to the final URL.

**Soft 404.** A page that says "not found" to the user but
returns a success (200) status, or an empty/thin page a
search engine treats as effectively missing. Soft 404s
waste crawl and confuse indexation reports. Real missing
pages should return a real 404 (or 410 if deliberately
removed for good).

**Status codes.** The server's answer for a URL: 200 OK,
301 permanent redirect, 404 not found, 410 gone, 5xx
server error. A 5xx on key templates is an emergency;
5xx responses to crawlers can drop pages from the index
if they persist.

**Orphan page.** A page with no internal links pointing to
it. Users and crawlers can only find it via sitemap or
external links. Important orphan pages are an architecture
bug; unimportant ones may be candidates for removal.

**Faceted navigation.** Filter systems on listing pages
(size, colour, price, brand) that generate a URL per
combination. Useful for shoppers, dangerous for crawl:
combinations multiply into huge numbers of near-duplicate
URLs. Manage which facets are crawlable/indexable and
canonicalise or block the rest deliberately.

**Rendering.** Turning a page's code (HTML, CSS,
JavaScript) into the page a user sees. Search engines
render pages too, but in stages: initial HTML first,
JavaScript execution later, sometimes much later. Content
or links that only exist after JavaScript runs — or only
after a click or scroll — may be seen late or not at all.

**JavaScript SEO.** Making sure content, links, titles,
canonicals and structured data are present in what a
crawler can render, not only in what a browser eventually
shows a user. The test is rendered output vs user
experience on real templates.

**Server-side rendering (SSR) / prerendering.** Building
the page's HTML on the server (or ahead of time) so
crawlers and browsers get complete content immediately,
instead of an empty shell that JavaScript must fill in.

**Log file.** The server's record of every request: URL,
time, status code, user-agent (who asked), and more.
Analysing logs shows what crawlers actually fetched —
as opposed to what your sitemap hoped they would fetch.
Verify a bot's identity (reverse DNS or published IP
ranges) before trusting its user-agent label; labels can
be faked.

**User-agent.** The name a browser or crawler gives when
requesting a page (for example Googlebot). Robots.txt
rules can target specific user-agents.

## Site structure

**Site architecture.** How pages are organised and linked:
sections, categories, URL patterns and depth. Good
architecture puts important pages close to the homepage
and reachable through logical hubs; bad architecture
buries them under layers of clicks or scatters them with
no hub at all.

**Click depth.** How many clicks from the homepage a page
sits. Depth is a rough signal of importance to crawlers
and users alike. Priority pages buried deep usually means
the architecture, not the page, needs fixing.

**Internal link.** A link from one page of your site to
another. Internal links help discovery, show which pages
matter, and pass context through anchor text. They should
point at canonical URLs and exist because they help a
user, not only because a tool suggested them.

**Anchor text.** The clickable words of a link. Honest,
descriptive anchor text helps users and search engines
understand the target page. Repeated exact-match keyword
anchors everywhere look manipulative because they are.

**Breadcrumb.** The trail showing where a page sits in the
site (Home → Category → Product), shown to users and
often marked up as structured data. Breadcrumbs reflect
architecture; they do not fix a broken one.

**Template.** The shared layout/code behind a class of
pages (all product pages, all articles). Technical
problems usually live in templates, so findings and fixes
should name the template and the affected URL set, not
just one example URL.

**URL parameters.** The `?key=value` part of a URL, used
for filters, sorting, tracking and sessions. Parameters
create duplicate URL sets unless managed with canonicals,
robots rules or parameter handling decisions.

**Pagination.** Splitting a long list across pages
(page 1, 2, 3…). Each paginated page should be crawlable
and link onward; deep pagination is a common place for
products or articles to become effectively orphaned.

## Performance

**Core Web Vitals.** Google's three user-experience
metrics: LCP, INP and CLS (below). They are measured on
real visits in field data and can be estimated in lab
tests. Passing them is good for users; it is one ranking
consideration among many, not a ranking switch.

**LCP (Largest Contentful Paint).** How long until the
largest visible element (often a hero image or headline)
renders. Google's "good" threshold is 2.5 seconds or
less. Slow LCP usually means a heavy hero image, slow
server response, or render-blocking resources.

**INP (Interaction to Next Paint).** How quickly the page
visibly responds to interactions (taps, clicks, key
presses) across the visit. Google's "good" threshold is
200 milliseconds or less. Poor INP usually means heavy
JavaScript keeping the browser busy.

**CLS (Cumulative Layout Shift).** How much visible
content unexpectedly moves around while loading.
Google's "good" threshold is 0.1 or less. Common causes:
images without dimensions, late-loading fonts, banners
or embeds injected above content.

**Field data.** Measurements from real visitors' browsers
(for example Chrome UX Report data shown in GSC and
PageSpeed Insights), collected over a rolling window.
Field data is the record of what users experienced; it
lags behind fixes because the window includes older
visits. Templates with too little traffic may have no
field data — that means "not checked", not "fast".

**Lab data.** Measurements from a controlled test
(Lighthouse, PageSpeed Insights lab run) on a simulated
device and network. Lab data is for diagnosing causes and
comparing before/after in a controlled way. A good lab
score with bad field data means real users still have a
problem.

**TTFB (Time to First Byte).** How long the server takes
to start responding. Slow TTFB delays everything after
it and often points at hosting, caching or heavy
server-side work.

**Render-blocking resource.** CSS or JavaScript the
browser must load before it can paint the page. Necessary
for styling, harmful when bloated or loaded for features
below the fold.

**Lazy loading.** Deferring images or embeds until they
are near the viewport. Good for speed below the fold;
harmful when applied to the hero image (delays LCP) or
when lazy-loaded content is invisible to crawlers.

## Structured data and international

**Structured data (schema markup).** Machine-readable
labels in a page's code (usually JSON-LD) describing what
the page is about: a product, an article, an organisation,
a breadcrumb trail. It must describe content actually on
the page. Markup for reviews, prices or answers that are
not visible on the page is deceptive and can lose
eligibility.

**Schema.org.** The shared vocabulary structured data
uses (Product, Article, LocalBusiness, FAQPage and so
on). Search engines support a subset of types for rich
results; valid schema does not entitle a page to a rich
result — eligibility and display are the search engine's
decision.

**Rich result.** An enhanced search listing (stars, price,
FAQ expansion, breadcrumb trail) that structured data can
make a page eligible for. Eligible is not entitled: no
markup guarantees a rich result will show.

**JSON-LD.** The most common structured-data format: a
script block of labelled facts in the page. Preferred by
Google for most types and easier to keep consistent than
markup scattered through HTML.

**Hreflang.** An annotation telling search engines which
language/region version of a page to show which audience
(`en-gb`, `fr-fr` and so on). Rules that matter: every
version lists itself and all alternates (reciprocal),
codes must be valid, and canonicals must not contradict
the cluster. Hreflang helps the right version rank in the
right place; it is not a ranking boost by itself.

**x-default.** The hreflang value for the fallback version
shown when no language/region matches — often a language
selector or the main international page. Optional, but
useful on multi-region sites.

**International targeting.** The combination of hreflang,
URL structure (subdirectories, subdomains or country
domains), language, currency and local details that tells
search engines and users which version is for them. Mixed
signals (French content, US prices, `en-us` hreflang)
confuse both.

## Security and trust

**HTTPS.** The encrypted version of HTTP, using a TLS
certificate. Every page, form and resource should load
over HTTPS; http versions should redirect to https in one
hop. Browsers warn users about insecure pages, especially
with forms.

**Mixed content.** An HTTPS page loading some resources
(images, scripts) over plain HTTP. It weakens security,
triggers browser warnings and can block the insecure
resources entirely.

**HSTS.** A header telling browsers to only ever use HTTPS
for the site. Good hardening once HTTPS is fully working;
risky to enable before it is, because browsers will refuse
the http fallback.

**Cloaking.** Showing crawlers different content or URLs
than users see, to manipulate rankings. A policy
violation. Legitimate rendering differences (responsive
layout, bot-verified prerendering of the same content)
are not cloaking; different substance is.

**Doorway page.** A page created mainly to rank for a
query and funnel visitors elsewhere, with little unique
value of its own (for example near-identical location
pages with the town name swapped). A policy violation
when done at scale for search engines rather than users.

**Hidden text / hidden links.** Content or links made
invisible to users but visible to crawlers (same-colour
text, off-screen positioning, zero-size fonts) to
manipulate rankings. A policy violation. Accessibility
techniques that screen readers use are a different thing
and should be implemented as such.

## AI search and AI crawlers

**AI Overview / answer feature.** A generated summary in
search results, built from indexed sources. There is no
special schema or submission for inclusion: pages need to
be indexed and eligible to show a snippet, with clear
accurate content. Inclusion is the search engine's
decision and is never something a markup trick can
promise.

**Snippet eligibility.** Whether a page may be quoted or
summarised in results. Directives like `nosnippet` or
`max-snippet` limit it; blocking snippet eligibility also
removes a page from answer features that rely on
snippets. Indexed plus snippet-eligible is the practical
bar for AI answer features.

**AI crawler types.** Three different things are often
lumped together:
- **Training crawlers** fetch pages to build or improve
  AI models.
- **AI search crawlers** fetch pages so an AI search
  product can index and cite them.
- **User-triggered fetchers** fetch a specific page
  because a user asked the AI product about it, in real
  time.
Each has its own user-agent names, and robots.txt can
allow or block them separately. Which to allow is the
site owner's business and rights decision — the skills
explain trade-offs and implement the choice correctly.
Blocking a training crawler does not remove a site from
search, and allowing one does not improve rankings.

**llms.txt.** A proposed (not standardised) file some
sites publish to summarise content for AI systems. No
major search engine requires it for indexing or ranking.
Publishing one is harmless if kept accurate; treating it
as a ranking requirement is not supported by evidence.

## Measurement

**Google Search Console (GSC).** Google's free reporting
on how a site appears in Google Search: indexation
reasons, performance by query and page, Core Web Vitals
field data, sitemap status and manual actions. It shows
Google's view, sampled and delayed — evidence, not a
live feed, and not a record of other search engines.

**Impressions, clicks, CTR, average position.** GSC
performance terms: impressions (times a result was
shown), clicks, click-through rate (clicks divided by
impressions), and average position (mean ranking where
shown). All four move with query mix and seasonality, so
compare same-length windows with the same filters before
claiming a change.

**Baseline.** The dated "before" measurement every later
claim is compared against: GSC exports, crawl export,
field metrics, all filed with dates and settings. Without
a baseline, "improved" is an opinion.

**Same-window comparison.** Comparing equal-length periods
(for example 28 days before vs 28 days after a deploy)
with identical filters, noting seasonality and outside
changes. The honest alternative to cherry-picked dates.

**Sample data.** Fictional data used to show shape or
method, always labelled sample. Sample numbers must never
be presented as a real site's results, in reports, slides
or screenshots.

**Not checked.** The honest status for anything not yet
measured. In this pack it is a first-class answer: it
tells the next person exactly where evidence is missing,
instead of hiding the gap behind a plausible guess.
