# Marketplace price data for the Netherlands

Dutch online retail is concentrated on a few large marketplaces where a single product page can show several offers, a "special" price, delivery promises and review scores. That makes it a good source for price monitoring, assortment research and promotion tracking. This guide covers what a typical listing contains, what people build with it, and the ways to collect it.

## Contents

- [What fields you can get](#what-fields-you-can-get)
- [What people build with it](#what-people-build-with-it)
- [Options](#options)
- [Legal and etiquette notes](#legal-and-etiquette-notes)
- [Example record shape (mock)](#example-record-shape-mock)
- [Analysis tips](#analysis-tips)

## What fields you can get

A search-result or category listing on a Dutch marketplace typically carries:

- **The product**: title, product ID, link, main image, brand, category path
- **The price**: current price in EUR, often a struck-through list price, and sometimes a price range across several sellers
- **Promotion signals**: a "special" or deal flag, a savings amount or percentage, a promo label
- **Fulfilment signals**: delivery promise text ("morgen in huis"), whether the retailer ships it itself or a partner does
- **Social proof**: star rating, review count, sometimes a best-seller badge

Three fields need care. **The shown price may be the lowest of several offers**, so keep the seller or offer type if you want to compare like with like. **List prices are marketing**: a "was" price is not proof of a real discount, so compute your own history instead. **Delivery promises are text and depend on the time of day**, so store them with a timestamp or ignore them.

## What people build with it

- **Price monitoring:** daily price per product ID, alerts on drops
- **Promotion tracking:** share of listings on special over time, especially around Black Friday and Sinterklaas
- **Assortment research:** which brands and models appear in a category and at what price
- **Market sizing:** listing counts and price distributions per category
- **Repricing inputs:** the lowest few offers for a product you also sell

## Options

| Approach | Good for | Trade-off |
| --- | --- | --- |
| **Retailer and partner APIs** (see the [bol developer portal](https://developers.bol.com/)) | Your own offers, orders and catalog data, with sanctioned access | Scope is set by the provider, and it is built for sellers and partners, not market-wide research |
| **[CBS StatLine open data](https://opendata.cbs.nl/)** (free) | Official Dutch consumer price indices to compare your price series against | Aggregates, not product-level |
| **[Eurostat HICP](https://ec.europa.eu/eurostat)** (free) | Harmonised inflation across EU countries | Aggregates, not product-level |
| **Price-comparison sites** | Quick manual checks | No bulk export |
| **Your own scraper** ([Crawlee](https://crawlee.dev/), Scrapy, Playwright) | Full control | Large retailers change markup and use bot protection, so expect maintenance |
| **A hosted scraper** such as [Bol.com Scraper](https://apify.com/abotapi/bol-com-scraper?utm_source=github&utm_medium=web-scraping-guides&utm_campaign=content) | JSON/CSV from search results, no code or a few lines of Python | Pay per use |

## Legal and etiquette notes

- Read the site's terms and robots.txt, and decide with that in mind. This is not legal advice.
- Collect public listing data only, at a modest rate.
- Seller names can be personal data under the GDPR. If you don't need them, don't store them.
- Keep the source URL and a timestamp on every record so you can attribute and re-check it.

## Example record shape (mock)

An illustrative, simplified shape with made-up values. Field names vary by source.

```json
{
  "productId": "9200000000001",
  "title": "Example Laptop 15.6 inch 16 GB 512 GB",
  "url": "https://example.com/p/9200000000001",
  "imageUrl": "https://example.com/img/9200000000001.jpg",
  "brand": "ExampleBrand",
  "categories": ["Computer", "Laptops"],
  "price": 649.0,
  "listPrice": 799.0,
  "currency": "EUR",
  "isOnSpecial": true,
  "promoLabel": "Example deal",
  "rating": 4.4,
  "reviewCount": 128,
  "deliveryText": "Example delivery promise",
  "scrapedAt": "2026-01-15T10:00:00Z"
}
```

## Analysis tips

- Key everything on the product ID, not the title, which retailers edit often.
- Track the price over time yourself instead of trusting the list price.
- Compute a daily median per category and look at changes against that, not against single listings.
- Compare with CBS or HICP indices before calling a move "inflation".
- Flag jumps above 10x or below 0.1x of the previous value as probable parsing errors or variant swaps.

---
