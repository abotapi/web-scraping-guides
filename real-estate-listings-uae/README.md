# Property listings data for the UAE

Dubai and Abu Dhabi have one of the most data-rich property markets in the Gulf: listings carry sale and rent prices, building and community names, permit numbers and agent details, and the government publishes transaction data. This guide covers what a typical listing contains, what people build with it, and the ways to collect it.

## Contents

- [What fields you can get](#what-fields-you-can-get)
- [What people build with it](#what-people-build-with-it)
- [Options](#options)
- [Legal and etiquette notes](#legal-and-etiquette-notes)
- [Example record shape (mock)](#example-record-shape-mock)
- [Analysis tips](#analysis-tips)

## What fields you can get

A listing on a UAE property portal typically carries:

- **The property**: type (apartment, villa, townhouse), bedrooms, bathrooms, size in sq ft, furnished or not, amenities
- **The location**: emirate, community, sub-community, building or tower, sometimes coordinates
- **The price**: asking price in AED for sale, yearly rent for rentals, and sometimes a payment frequency (yearly, monthly)
- **The listing**: title, description, photos, posting and refresh dates, a regulatory permit number
- **The advertiser**: agent name, brokerage, and whether the listing is verified or from a developer (off-plan)

Three fields need care. **Rent is quoted per year, not per month**, so normalise before comparing with other markets. **Off-plan listings show launch prices** and a handover date, so keep them separate from ready units. **Duplicates are common**: the same unit is often listed by several brokers, so de-duplicate on permit number, or on building, size and price.

## What people build with it

- **Price per sq ft tracking** by community and building
- **Rental yield estimates** by joining sale and rent medians for the same area
- **Inventory monitoring**: how many listings are active, how fast they turn over
- **Off-plan launch tracking** by developer
- **Lead lists** of active agents and brokerages in a niche (check privacy rules first)

## Options

| Approach | Good for | Trade-off |
| --- | --- | --- |
| **[Dubai Pulse open data](https://www.dubaipulse.gov.ae/)** (free) | Official Dubai Land Department datasets | Registered transactions, not live asking prices |
| **[Dubai Land Department](https://dubailand.gov.ae/)** reports | Verified market reports | Aggregates, published with a delay |
| **Portal alerts and saved searches** | Personal monitoring | No bulk export |
| **Your own scraper** ([Crawlee](https://crawlee.dev/), Scrapy, Playwright) | Full control | Large portals change markup and use bot protection, so expect maintenance |
| **A hosted scraper** such as [Property Finder UAE Scraper](https://apify.com/abotapi/propertyfinder-ae-scraper?utm_source=github&utm_medium=web-scraping-guides&utm_campaign=content) | JSON/CSV of listings, no code or a few lines of Python | Pay per use |

Asking prices and registered transaction prices answer different questions. Use listings for what the market is asking today, and Dubai Land Department data for what actually closed.

## Legal and etiquette notes

- Read the site's terms and robots.txt, and decide with that in mind. This is not legal advice.
- Collect public listing data only, at a modest rate.
- Agent names and phone numbers are personal data under many regimes. Don't store contact details you don't need.
- Keep the source URL and a timestamp on every record.

## Example record shape (mock)

An illustrative, simplified shape with made-up values. Field names vary by source.

```json
{
  "id": "100000001",
  "title": "Example 2BR apartment with sea view",
  "url": "https://example.com/listing/100000001",
  "offeringType": "sale",
  "propertyType": "apartment",
  "bedrooms": 2,
  "bathrooms": 2,
  "sizeSqft": 1180.0,
  "price": 1850000,
  "currency": "AED",
  "priceFrequency": null,
  "location": {
    "emirate": "Dubai",
    "community": "Example Community",
    "building": "Example Tower"
  },
  "permitNumber": "0000000000",
  "agent": { "name": "Example Agent", "brokerage": "Example Realty" },
  "postedAt": "2026-01-10T08:00:00Z"
}
```

## Analysis tips

- Convert everything to price per sq ft before comparing units.
- Use medians per building or community, not means, since luxury outliers skew averages.
- Annualise rent first, then yield = annual rent / sale price.
- Treat price drops on the same permit number as a signal of a motivated seller.
- Flag sizes under 100 sq ft or prices under AED 10,000 for sale as probable parsing errors.

---
