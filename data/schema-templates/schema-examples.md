# Structured Data (Schema) Examples

JSON-LD examples for common types. Every value in `[BRACKETS]` is a
placeholder: replace it with the real value from the page, or remove the
property. Never publish placeholder text, and never fill placeholders with
sample data from `data/site-example.json`.

## Rules — read before using any example

1. **Match visible content.** Markup must describe content actually visible
   on the page. Do not mark up hidden text, content on other pages, or
   claims the page does not make.
2. **No fake or self-serving ratings.** Do not add `aggregateRating` or
   `review` markup for ratings/reviews that are not real, visible, and
   collected legitimately. A business marking up reviews of itself is
   self-serving and must not be used to chase stars.
3. **Only mark up what the page is.** One main type per page that fits the
   page's actual purpose; do not stack unrelated types to chase rich results.
4. **Validate before publishing.** Test every template in Google's Rich
   Results Test and/or the Schema Markup Validator, fix errors, and record
   the validation date. After publishing, watch the GSC enhancement reports.
   If validation was not run, say so — status is **not checked**.
5. **Keep it maintained.** When page content changes (price, date, address),
   update the markup in the same release. Stale markup is wrong markup.
6. **No guarantees.** Correct markup makes a page eligible for rich results;
   it does not guarantee they will be shown, and it is not a ranking promise.

## Retired / ended rich-result types — do not build on these

Google has retired or ended rich-result support for the following. Do not
recommend them for rich results, and remove reliance on them in audits:

- **HowTo** rich results — retired September 2023.
- **Sitelinks search box** (`WebSite` + `potentialAction` SearchAction) —
  retired November 2024. The `WebSite` type itself remains fine for basic
  site identity; do not add the search-box action expecting a rich result.
- **2025 batch of retired rich-result types** — a further set of types lost
  rich-result support during 2025. Before recommending any less-common type,
  check its current status in Google Search Central documentation and record
  the date checked; if unchecked, mark it not checked.
- **FAQ rich results** — ended 7 May 2026. Do not add `FAQPage` markup
  expecting FAQ rich results.

When auditing existing markup, flag retired types as "no longer produces a
rich result" rather than as errors, and prioritise removal only where the
markup is also inaccurate or misleading.

---

## Organization

For the homepage / about page of the organisation that runs the site.

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "[REAL ORGANISATION NAME AS SHOWN ON THE SITE]",
  "url": "[REAL HOMEPAGE URL]",
  "logo": "[REAL LOGO IMAGE URL]",
  "sameAs": [
    "[REAL OFFICIAL PROFILE URL]",
    "[REAL OFFICIAL PROFILE URL]"
  ],
  "contactPoint": {
    "@type": "ContactPoint",
    "telephone": "[REAL PHONE NUMBER AS SHOWN ON THE SITE]",
    "contactType": "[REAL CONTACT TYPE, e.g. customer service]"
  }
}
```

Remove `sameAs` or `contactPoint` if the site does not publish them.

## WebSite

Basic site identity. Note the retired sitelinks search box above: do not
add a `potentialAction` SearchAction expecting that rich result.

```json
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "[REAL SITE NAME]",
  "url": "[REAL HOMEPAGE URL]",
  "publisher": {
    "@type": "Organization",
    "name": "[REAL ORGANISATION NAME]",
    "url": "[REAL HOMEPAGE URL]"
  }
}
```

## Article

For a real article/blog post page. Dates must be the real publish/modified
dates shown or recorded for that article.

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "[REAL ARTICLE HEADLINE AS SHOWN ON THE PAGE]",
  "image": ["[REAL ARTICLE IMAGE URL]"],
  "datePublished": "[REAL PUBLISH DATE, e.g. YYYY-MM-DD]",
  "dateModified": "[REAL LAST-MODIFIED DATE, e.g. YYYY-MM-DD]",
  "author": {
    "@type": "Person",
    "name": "[REAL AUTHOR NAME AS SHOWN ON THE PAGE]",
    "url": "[REAL AUTHOR PAGE URL, IF ONE EXISTS]"
  },
  "publisher": {
    "@type": "Organization",
    "name": "[REAL ORGANISATION NAME]",
    "logo": {
      "@type": "ImageObject",
      "url": "[REAL LOGO IMAGE URL]"
    }
  },
  "mainEntityOfPage": "[REAL ARTICLE URL]"
}
```

Use `NewsArticle` or `BlogPosting` instead only when the page genuinely is
one. Do not invent an author or dates.

## BreadcrumbList

Mirror the breadcrumb trail actually shown (or the real site hierarchy for
that page). Positions start at 1.

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "[REAL SECTION NAME]",
      "item": "[REAL SECTION URL]"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "[REAL SUB-SECTION NAME]",
      "item": "[REAL SUB-SECTION URL]"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "[REAL CURRENT PAGE NAME]",
      "item": "[REAL CURRENT PAGE URL]"
    }
  ]
}
```

## Product with Offer

For a real product page. Price, currency, and availability must match the
page exactly and be kept up to date. Add `aggregateRating` / `review` only
for real, visible, legitimately collected reviews — otherwise omit them.

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "[REAL PRODUCT NAME AS SHOWN ON THE PAGE]",
  "image": ["[REAL PRODUCT IMAGE URL]"],
  "description": "[REAL PRODUCT DESCRIPTION FROM THE PAGE]",
  "sku": "[REAL SKU, IF THE PAGE SHOWS ONE]",
  "brand": {
    "@type": "Brand",
    "name": "[REAL BRAND NAME]"
  },
  "offers": {
    "@type": "Offer",
    "url": "[REAL PRODUCT PAGE URL]",
    "priceCurrency": "[REAL CURRENCY CODE, e.g. USD]",
    "price": "[REAL PRICE AS SHOWN ON THE PAGE]",
    "availability": "[REAL AVAILABILITY, e.g. https://schema.org/InStock]"
  }
}
```

## LocalBusiness

For a real local business with a physical location customers can visit.
Use the most specific subtype that genuinely fits (for example `Restaurant`
or `Dentist`) only when accurate; otherwise `LocalBusiness`. Address, phone,
and hours must match the page and the business's real details.

```json
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "[REAL BUSINESS NAME]",
  "url": "[REAL BUSINESS PAGE URL]",
  "telephone": "[REAL PHONE NUMBER AS SHOWN ON THE PAGE]",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "[REAL STREET ADDRESS]",
    "addressLocality": "[REAL CITY]",
    "addressRegion": "[REAL REGION/STATE, IF APPLICABLE]",
    "postalCode": "[REAL POSTAL CODE]",
    "addressCountry": "[REAL COUNTRY CODE]"
  },
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["[REAL OPEN DAYS]"],
      "opens": "[REAL OPENING TIME, e.g. HH:MM]",
      "closes": "[REAL CLOSING TIME, e.g. HH:MM]"
    }
  ]
}
```

Do not invent opening hours, and do not use LocalBusiness markup for an
online-only business with no visitable location.

## Event

For a real event page. Dates, location, and ticket details must match the
page; update or remove markup when the event changes or is cancelled
(using the appropriate `eventStatus`).

```json
{
  "@context": "https://schema.org",
  "@type": "Event",
  "name": "[REAL EVENT NAME AS SHOWN ON THE PAGE]",
  "startDate": "[REAL START DATE-TIME WITH TIMEZONE]",
  "endDate": "[REAL END DATE-TIME WITH TIMEZONE]",
  "eventStatus": "https://schema.org/EventScheduled",
  "location": {
    "@type": "Place",
    "name": "[REAL VENUE NAME]",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "[REAL STREET ADDRESS]",
      "addressLocality": "[REAL CITY]",
      "postalCode": "[REAL POSTAL CODE]",
      "addressCountry": "[REAL COUNTRY CODE]"
    }
  },
  "image": ["[REAL EVENT IMAGE URL]"],
  "description": "[REAL EVENT DESCRIPTION FROM THE PAGE]",
  "offers": {
    "@type": "Offer",
    "url": "[REAL TICKET/REGISTRATION URL]",
    "price": "[REAL TICKET PRICE AS SHOWN ON THE PAGE]",
    "priceCurrency": "[REAL CURRENCY CODE]",
    "availability": "[REAL AVAILABILITY, e.g. https://schema.org/InStock]"
  },
  "organizer": {
    "@type": "Organization",
    "name": "[REAL ORGANISER NAME]",
    "url": "[REAL ORGANISER URL]"
  }
}
```

For a genuinely online event, use `VirtualLocation` with the real event URL
instead of a physical `Place` — do not invent a venue.

## VideoObject

For a page whose main content includes a real, playable video. The thumbnail,
dates, and duration must be the video's real values.

```json
{
  "@context": "https://schema.org",
  "@type": "VideoObject",
  "name": "[REAL VIDEO TITLE AS SHOWN ON THE PAGE]",
  "description": "[REAL VIDEO DESCRIPTION FROM THE PAGE]",
  "thumbnailUrl": ["[REAL THUMBNAIL IMAGE URL]"],
  "uploadDate": "[REAL UPLOAD DATE, e.g. YYYY-MM-DD]",
  "duration": "[REAL DURATION IN ISO 8601 FORMAT, e.g. PT0M0S WITH REAL VALUES]",
  "contentUrl": "[REAL VIDEO FILE URL, IF AVAILABLE]",
  "embedUrl": "[REAL EMBED PLAYER URL, IF AVAILABLE]"
}
```

Include `contentUrl` or `embedUrl` only where the real URL exists; do not
guess either one.

---

## Pre-publish checklist

- [ ] Every placeholder replaced with a real value from the page, or removed.
- [ ] Markup matches visible content; nothing hidden or borrowed.
- [ ] No fake/self-serving ratings or reviews.
- [ ] No retired rich-result types relied on (HowTo, sitelinks search box,
      2025 batch, FAQ rich results).
- [ ] Validated in the Rich Results Test / Schema Markup Validator on
      [date], errors fixed — or validation is **not checked** and stated.
- [ ] A maintenance owner is named for keeping values (price, dates, hours)
      in sync with the page.
