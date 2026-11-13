# Marketplace price data for South Korea

Korea is one of the most developed e-commerce markets in the world, with a few very large marketplaces (Coupang, Naver Shopping, Gmarket, 11st) and fast, cheap delivery as a baseline expectation. This guide covers what price data exists, where to get it officially, and where scraping fits.

## Contents

- [What the data looks like](#what-the-data-looks-like)
- [What people build with it](#what-people-build-with-it)
- [Options](#options)
- [Legal and etiquette notes](#legal-and-etiquette-notes)
- [Example record shape (mock)](#example-record-shape-mock)
- [Practical tips](#practical-tips)

## What the data looks like

| Field | Notes |
| --- | --- |
| **Title** | Usually Korean, often long and stuffed with model, year and colour |
| **Price and original price** | Whole KRW (no decimals); the struck-through price is often a list price that is rarely charged |
| **Delivery promise** | Next-day or dawn delivery is a headline feature on some marketplaces and affects conversion more than a small price gap |
| **Seller type** | First-party/direct sale versus third-party marketplace sellers |
| **Rating and review count** | Review volume is a useful popularity proxy |
| **Product vs. offer ID** | One product page can have several seller offers, each with its own ID, so keep both |

Prices change during the day on promotion events, so store the timestamp with every observation.

## What people build with it

- Price-tracking and alert tools for cross-border shoppers
- Brand monitoring: is an authorised price being undercut?
- Assortment and share-of-shelf analysis per category
- Reseller research for K-beauty, electronics and fashion
- Review-volume trend charts for new product launches

## Options

**Official and public sources:**

- **[Naver Developers: Search API (Shopping)](https://developers.naver.com/docs/serviceapi/search/shopping/shopping.md)** - Returns product search results with lowest price, mall name and category over REST, with a free quota. Good for price comparison, but it is a search API rather than full product detail
- **[Korea Consumer Agency price portal (Chambit)](https://www.price.go.kr/)** - Government-run retail price information for daily-use goods and services
- **[Public Data Portal (data.go.kr)](https://www.data.go.kr/)** - Open datasets and APIs from Korean public bodies, including e-commerce statistics
- **[KOSTAT online shopping trends](https://kostat.go.kr/)** - Monthly statistics on online shopping volumes by product group

**Scraping:**

| Approach | Good for | Trade-off |
| --- | --- | --- |
| Your own scraper ([Crawlee](https://crawlee.dev/), Playwright) | Exactly the fields you want | Large marketplaces use bot protection and may restrict non-Korean IPs, so reliability costs time |
| A hosted scraper such as [Coupang Scraper](https://apify.com/abotapi/coupang-scraper?utm_source=github&utm_medium=web-scraping-guides&utm_campaign=content) ([code & samples](https://github.com/abotapi/coupang-scraper)) | Search results and product data as JSON/CSV without maintaining anything | Pay per use |
| Commercial price-intelligence vendors | Managed coverage, SLAs and dashboards | Subscription pricing |

## Legal and etiquette notes

- Check the marketplace's terms of use; many forbid automated collection of site content.
- Prices and product facts are generally less protected than photos and descriptions, but copying images or review text raises copyright and personal-data questions.
- Korea's Personal Information Protection Act applies to seller and reviewer names that identify a person; avoid storing them if you do not need them.
- Keep request rates low and cache results. This is not legal advice.

## Example record shape (mock)

All values are made up.

```json
{
  "productId": "1000000001",
  "vendorItemId": "2000000001",
  "title": "Mock Brand Wireless Earbuds Black",
  "price": 39900,
  "originalPrice": 59000,
  "currency": "KRW",
  "rating": 4.5,
  "reviewCount": 1280,
  "fastDelivery": true,
  "url": "https://www.example.com/products/1000000001"
}
```

## Practical tips

- Store `price` as an integer and convert currencies at analysis time.
- Key your price history on the offer ID, not the product ID, or seller switches will look like price moves.
- Track list price and sale price separately; the gap tells you how aggressive promotions are.
- Compare against the Naver lowest price to see whether a marketplace is actually cheapest.
