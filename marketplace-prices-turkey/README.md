# Marketplace price data for Turkey

Turkish e-commerce is one of the busiest in the region, and its marketplaces expose more than a price: listings carry campaign badges, "lowest price in N days" flags, shipping promises and seller tiers. This guide covers what a typical product record contains, what people build with it, and the ways to collect it.

## Contents

- [What fields you can get](#what-fields-you-can-get)
- [What people build with it](#what-people-build-with-it)
- [Options](#options)
- [Legal and etiquette notes](#legal-and-etiquette-notes)
- [Example record shape (mock)](#example-record-shape-mock)
- [Analysis tips](#analysis-tips)

## What fields you can get

A product on a Turkish marketplace typically carries:

- **The product**: title, brand, category, variant (size or colour), images, and a product ID shared across variants
- **The price**: current price in TRY, a struck-through original price, and often a discount percentage
- **Promotion signals**: campaign or "boutique" membership, collectable coupons, flash-sale flags, and a "lowest price in the last N days" marker
- **Delivery**: free shipping, fast or same-day delivery flags
- **The seller**: seller name and ID, plus whether it is an official brand store
- **Social proof**: star rating, rating and review counts, and review photos

Three fields need care. **High inflation makes old prices stale quickly**, so always store a timestamp and compare prices over short windows. **The struck-through "original" price is a merchandising claim**, not proof of a past sale price, so build your own history instead of trusting it. **The same product is sold by several sellers**, so key on product ID plus seller, not product alone.

## What people build with it

- **Price history tracking** for a basket of products
- **Seller comparison**: who undercuts whom on the same product
- **Discount audits**: does the "original" price ever match a real earlier price
- **Review analysis**: ratings and review text for product research
- **Assortment monitoring** by brand or category

## Options

| Approach | Good for | Trade-off |
| --- | --- | --- |
| **[TurkStat (TÜİK)](https://www.tuik.gov.tr/)** consumer price data (free) | Official inflation and price indices | Aggregates by category, not individual products |
| **Marketplace seller dashboards** | Your own listings and competitors you can see | No bulk export of other sellers |
| **Price-comparison sites** | One-off lookups | No API, limited history |
| **Your own scraper** ([Crawlee](https://crawlee.dev/), Scrapy, Playwright) | Full control | Large marketplaces change markup often and rate-limit, so expect maintenance |
| **A hosted scraper** such as [Trendyol Scraper](https://apify.com/abotapi/trendyol-scraper?utm_source=github&utm_medium=web-scraping-guides&utm_campaign=content) | JSON/CSV of products, sellers and reviews, no code or a few lines of Python | Pay per use |

Use official indices for the macro picture and product-level scraping for what individual sellers charge today.

## Legal and etiquette notes

- Read the site's terms and robots.txt, and decide with that in mind. This is not legal advice.
- Collect public product data only, at a modest rate.
- Reviewer names are personal data under many regimes (Turkey's KVKK, the EU's GDPR). Drop or hash them if you don't need them.
- Keep the source URL and a timestamp on every record.

## Example record shape (mock)

An illustrative, simplified shape with made-up values. Field names vary by source.

```json
{
  "id": 100000001,
  "url": "https://example.com/product/100000001",
  "name": "Example wireless headphones",
  "brand": "ExampleBrand",
  "category": { "id": 1, "name": "Example category" },
  "price": {
    "current": 1499.9,
    "original": 1899.9,
    "discountPercent": 21,
    "currency": "TRY"
  },
  "rating": { "score": 4.3, "totalRatings": 120, "totalComments": 45 },
  "seller": { "id": 10, "name": "Example Store", "official": true },
  "freeCargo": true,
  "fastDelivery": false,
  "hasCoupon": false,
  "lowestPriceDays": 30,
  "inStock": true
}
```

## Analysis tips

- Store prices with a timestamp and compare over windows of days, not months, when inflation is high.
- Compute discount from your own history, not from the displayed original price.
- Compare sellers on price plus shipping, since free-shipping flags change the real cost.
- Use the median across sellers as the market price for a product.
- Flag prices that drop below half the seller median as likely errors or flash sales before alerting.

---

<sub>Mentions scrapers maintained by [abotapi](https://abotapi.com/?utm_source=github&utm_medium=web-scraping-guides&utm_campaign=content) as one option among several.</sub>
