# Zara Scraper API

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=zara-scraper&utm_campaign=banner&groupid=877)


<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=zara-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=zara-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=zara-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Oxylabs' [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=zara-scraper&groupid=877) collects Zara product data through its Universal source, using a fast-adapting infrastructure. It combines **automated proxy management, web data access, and parsing** to collect structured data from any public website at scale. 

This brief guide explains how it works and provides code examples to get started right away.

- [What is the Zara scraper?](#what-is-the-zara-scraper)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is the Zara scraper?

Zara has no dedicated Oxylabs target of its own. What this repository shows is the Web API's
**Universal source** pointed at Zara pages — which is exactly what the code sample below does with
`'source': 'universal'`. You pass a product or category URL, and the API handles proxy selection,
rendering and retries, returning the page HTML for you to parse.

Zara's catalogue is organised per market, and its product pages build themselves in the browser, so
a plain HTTP request will not return what a shopper sees. Rendering server-side is what makes the
page arrive complete.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=zara-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=zara-scraper&groupid=877) instead.

## How it works

You can get Zara results by providing your own URLs to our service. We can return the HTML for any Zara page you like.

### Python code example

The example below illustrates how you can get HTML of Zara page.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
    'source': 'universal',
    'url': 'https://www.zara.com/ww/en/woman-blazers-l1055.html?v1=2290737'
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('user', 'pass1'),
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with the result.
pprint(response.json())
```
Find code examples for other programming languages [**here**](https://github.com/oxylabs/zara-scraper/tree/main/code%20examples)

### Output Example
```json
{
  "results": [
    {
      "content": "<!DOCTYPE html> <html> <head> <meta charset=\"utf-8\"> <meta name=\"viewport\" content=\"width=device-wid ... </html>",
      "created_at": "2023-12-18 10:37:00",
      "updated_at": "2023-12-18 10:37:02",
      "page": 1,
      "url": "https://www.zara.com/ww/en/woman-blazers-l1055.html?v1=2290737",
      "job_id": "7142462752039115777",
      "status_code": 200
    }
  ]
}
```
With our Zara Scraper, you can seamlessly gather data exclusive to Zara web pages. Take hold of crucial fashion detail, including clothing prices, user reviews, and garment descriptions, to evaluate the fashion market and stay on top of your competition. For any queries or troubleshooting guidance, feel free to connect with our support team through live chat or drop us an email at support@oxylabs.io.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Fast-fashion price tracking | Current price per item and per market |
| New-arrival monitoring | Items appearing in a category since the last run |
| Assortment comparison | What is offered in one country but not another |
| Markdown analysis | When items are discounted, and by how much |
| Product descriptions and materials | Copy and attributes from the product page |
| Availability signals | Sizes shown as in or out of stock over time |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=zara-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Is there a dedicated Zara scraper product?

No. Zara is collected with the Web API's Universal source, as the sample above shows. The
[e-commerce targets page](https://oxylabs.io/products/web-api/scrape/ecommerce?utm_source=github&utm_medium=referral&utm_content=zara-scraper&groupid=877) lists the sites
that do have dedicated sources.

### Does Universal source return parsed fields?

It returns the page. Dedicated sources return structured JSON; with Universal you parse the HTML
yourself, or supply your own parsing instructions.

### Why not just use requests?

Zara renders its product data in the browser, so a plain request returns a shell. Rendering happens
server-side here.

### How do I get prices for a specific country?

Point the request at that market's Zara URL and set a matching geo-location, so the page is fetched
from the right place.

### Is scraping Zara legal?

Collecting public product data is generally permitted; the site's terms still apply. Take legal
advice for anything commercially important.

## Learn more

- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=zara-scraper&groupid=877)
- [All e-commerce targets](https://oxylabs.io/products/web-api/scrape/ecommerce?utm_source=github&utm_medium=referral&utm_content=zara-scraper&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=zara-scraper&groupid=877)
- [Integrations and code examples](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=zara-scraper&groupid=877)
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=zara-scraper&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=zara-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
