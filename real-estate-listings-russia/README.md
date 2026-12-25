# Property listings data for Russia

Russian property portals publish unusually rich listings: beyond price and area, a typical flat carries the nearest metro station and walking time, floor and building height, the residential complex name for new builds, and whether the seller is an owner, agent or developer. This guide covers what a listing record contains, what people build with it, and the ways to collect it.

## Contents

- [What fields you can get](#what-fields-you-can-get)
- [What people build with it](#what-people-build-with-it)
- [Options](#options)
- [Legal and etiquette notes](#legal-and-etiquette-notes)
- [Example record shape (mock)](#example-record-shape-mock)
- [Analysis tips](#analysis-tips)

## What fields you can get

A listing on a Russian property portal or classifieds site typically carries:

- **The deal**: sale or rent, asking price in RUB, price per square metre, and sometimes a price-change marker
- **The flat**: rooms (with studios as their own case), total, living and kitchen area, floor and number of floors, ceiling height, building material and year
- **Location**: city, district, street address, coordinates, and the nearest metro station with walking or driving minutes
- **New builds**: residential complex (ZhK) name, developer flag, completion date
- **The seller**: owner, agent, agency or developer, with a profile link
- **Media and text**: photos, floor plans, description, and posting date

Three fields need care. **Rooms and area are counted differently by portal**: some count a studio as 0 rooms, others as 1, and kitchen area may or may not be included in living area. **The same flat is often listed several times**, by the owner and by one or more agents, so deduplicate on address, floor and area before counting supply. **Posting dates get refreshed** when listings are bumped, so the visible date is not a reliable time on market.

## What people build with it

- **Asking-price indices** per district or metro station
- **Rent-to-price ratios** for yield estimates
- **New-build tracking**: supply and prices per residential complex
- **Time-on-market and price-cut tracking** from your own daily snapshots
- **Metro-distance premiums**: how much each walking minute costs

## Options

| Approach | Good for | Trade-off |
| --- | --- | --- |
| **[Rosstat](https://rosstat.gov.ru/)** housing price statistics (free) | Official quarterly price indices for primary and secondary markets | Regional aggregates, not individual listings |
| **[Rosreestr](https://rosreestr.gov.ru/)** registry data | Registered transactions and ownership records | Per-object requests, not a bulk feed of asking prices |
| **Portal analytics pages** | Quick market overviews by city | No export, methodology not always published |
| **Your own scraper** ([Crawlee](https://crawlee.dev/), Scrapy, Playwright) | Full control | Large portals rate-limit and change markup, so expect maintenance |
| **A hosted scraper** such as [Cian RU Scraper](https://apify.com/abotapi/cian-ru-scraper?utm_source=github&utm_medium=web-scraping-guides&utm_campaign=content) or [Avito Real Estate Listings Scraper](https://apify.com/abotapi/avito-real-estate-listings-scraper?utm_source=github&utm_medium=web-scraping-guides&utm_campaign=content) | JSON/CSV of listings by search filters or URL, no code or a few lines of Python | Pay per use |

Use Rosstat for the long-run official picture and listing data for what sellers ask today, street by street.

## Legal and etiquette notes

- Read the site's terms and robots.txt, and decide with that in mind. This is not legal advice.
- Collect public listing data only, at a modest rate.
- Seller names and phone numbers are personal data under Russia's Federal Law 152-FZ and similar regimes. Drop or hash them unless you have a lawful reason to keep them.
- Keep the source URL and a timestamp on every record.

## Example record shape (mock)

An illustrative, simplified shape with made-up values. Field names vary by source.

```json
{
  "id": 100000001,
  "url": "https://example.com/flat/100000001",
  "dealType": "sale",
  "title": "Example 2-room flat, 54 m²",
  "priceValue": 15900000,
  "pricePerMeter": 294444,
  "currency": "RUB",
  "roomsCount": 2,
  "totalArea": 54.0,
  "kitchenArea": 9,
  "floorNumber": 7,
  "floorsCount": 17,
  "address": "Example street, 1, Example city",
  "district": "Example district",
  "metro": "Example station",
  "metroTime": 8,
  "jkName": "Example residential complex",
  "isFromDeveloper": false,
  "sellerType": "agent",
  "latitude": 55.0,
  "longitude": 37.0,
  "imageUrls": ["https://example.com/img/1.jpg"],
  "postedAt": "2026-01-15T10:00:00Z"
}
```

## Analysis tips

- Compare price per square metre, not price, across flats of different sizes.
- Deduplicate on normalised address plus floor plus area before counting listings.
- Treat studios separately: their price per metre runs well above larger flats.
- Bucket metro distance (0-5, 6-10, 11-20, 20+ minutes) instead of fitting a straight line.
- Build time on market from your own snapshots rather than the displayed posting date.

---

<sub>Mentions scrapers maintained by [abotapi](https://abotapi.com/?utm_source=github&utm_medium=web-scraping-guides&utm_campaign=content) as one option among several.</sub>
