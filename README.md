<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mediamarkt-scraper"><img src="images/banner.png" alt="MediaMarkt Scraper API by Piloterr – scrape MediaMarkt data as JSON" width="100%"></a>
</p>

# MediaMarkt Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=mediamarkt-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr MediaMarkt Scraper API** lets you extract public data from MediaMarkt as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **MediaMarkt Product API** — Get one MediaMarkt product by URL or article number: price, EAN, availability, delivery, specifications and photos.
- **MediaMarkt Search API** — Search a MediaMarkt or MediaWorld shop by keyword or listing URL and get products with prices, ratings, delivery and EAN.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [MediaMarkt Product API](#mediamarkt-product-api) | `/v2/mediamarkt/product` | 200 | Get one MediaMarkt product by URL or article number |
| [MediaMarkt Search API](#mediamarkt-search-api) | `/v2/mediamarkt/search` | 200 | Search a MediaMarkt or MediaWorld shop by keyword or listing URL and get products with prices, ratings, delivery and EAN. |

## Table of contents

- [How it works](#how-it-works)
- [MediaMarkt Product API](#mediamarkt-product-api)
- [MediaMarkt Search API](#mediamarkt-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=mediamarkt-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## MediaMarkt Product API

Get one MediaMarkt product by URL or article number: price, EAN, availability, delivery, specifications and photos.

`GET | POST https://api.piloterr.com/v2/mediamarkt/product` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Product page URL on MediaMarkt or MediaWorld, or article number. |
| `region` | string | — | Shop used with an article number: ch-fr (default), ch-de, ch-it, de, at, es, nl, be-nl, be-fr, pl, hu or it. A URL sets the shop itself. |
| `return_page_source` | boolean | — | When true, return the page HTML as {"result": "..."} instead of parsed fields. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/mediamarkt/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.mediamarkt.ch/fr/product/_apple-iphone-15-2203371.html",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type MediamarktProduct = {
  id?: string;
  ean?: string;
  sku?: string;
  url?: string;
  name?: string;
  brand?: string;
  image?: string;
  price?: number;
  badges?: {
    name?: string;
    type?: string;
  }[];
  images?: {
    alt?: string;
    url?: string;
  }[];
  locale?: string;
  rating?: number;
  region?: string;
  brand_id?: string;
  currency?: string;
  services?: {
    name?: string;
    price?: number;
    currency?: string;
    service_type?: string;
    price_display?: string;
  }[];
  variants?: {
    url?: string;
    name?: string;
    group?: string;
    image?: string;
    value?: string;
    selected?: boolean;
    product_id?: string;
  }[];
  vat_rate?: number;
  condition?: string;
  financing?: {
    total_price?: number;
    installments?: number;
    interest_rate?: number;
    monthly_price?: number;
    monthly_price_display?: string;
  };
  raw_title?: string;
  price_note?: unknown;
  breadcrumbs?: {
    url?: string;
    name?: string;
  }[];
  description?: string;
  released_at?: string;
  [key: string]: unknown;
};

const params = new URLSearchParams({
  "query": "https://www.mediamarkt.ch/fr/product/_apple-iphone-15-2203371.html",
});

const response = await fetch(`https://api.piloterr.com/v2/mediamarkt/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as MediamarktProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/mediamarkt/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.mediamarkt.ch/fr/product/_apple-iphone-15-2203371.html"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "2283853",
  "ean": "0195950643503",
  "sku": "2283853",
  "url": "https://www.mediamarkt.ch/fr/product/_apple-iphone-17-256-gb-black-dual-sim-2283853.html",
  "name": "APPLE iPhone 17 256 GB Black Dual SIM",
  "brand": "APPLE",
  "image": "https://assets.mmsrg.com/isr/166325/c1/-/ASSET_MMS_161515504",
  "price": 849,
  "badges": [
    {
      "name": "De notre publicité",
      "type": "MARKETING"
    },
    {
      "name": "Apple Days",
      "type": "MARKETING"
    }
  ],
  "images": [
    {
      "alt": "Smartphone gris foncé avec double caméra et logo Apple. L'écran affiche un motif floral.",
      "url": "https://assets.mmsrg.com/isr/166325/c1/-/ASSET_MMS_161515504"
    },
    {
      "alt": "Smartphone avec un cadre noir et un écran affichant un motif en forme de pétales. Fond blanc.",
      "url": "https://assets.mmsrg.com/isr/166325/c1/-/ASSET_MMS_161515585"
    }
  ],
  "locale": "fr-CH",
  "rating": 4.72,
  "region": "ch-fr",
  "brand_id": "1676",
  "currency": "CHF",
  "services": [
    {
      "name": "incl. protection d’écran avec Service Renew",
      "price": 49.95,
      "currency": "CHF",
      "service_type": "READY_TO_USE_SERVICE",
      "price_display": "CHF 49.95"
    },
    {
      "name": "incl. protection display montée",
      "price": 34.95,
      "currency": "CHF",
      "service_type": "SCREEN_PROTECTION_SERVICE",
      "price_display": "CHF 34.95"
    }
  ],
  "variants": [
    {
      "url": "https://www.mediamarkt.ch/fr/product/_apple-iphone-17-256-gb-black-dual-sim-2283853.html",
      "name": "APPLE iPhone 17 256 GB Black Dual SIM",
      "group": "Couleur",
      "image": "https://assets.mmsrg.com/isr/166325/c1/-/ASSET_MMS_161515504",
      "value": "Black",
      "selected": true,
      "product_id": "2283853"
    },
    {
      "url": "https://www.mediamarkt.ch/fr/product/_apple-iphone-17-256-gb-white-dual-sim-2283854.html",
      "name": "APPLE iPhone 17 256 GB White Dual SIM",
      "group": "Couleur",
      "image": "https://assets.mmsrg.com/isr/166325/c1/-/ASSET_MMS_161515652",
      "value": "White",
      "selected": false,
      "product_id": "2283854"
    }
  ],
  "vat_rate": 0.08,
  "condition": "new",
  "financing": {
    "total_price": 990,
    "installments": 33,
    "interest_rate": 11.9,
    "monthly_price": 30,
    "monthly_price_display": "CHF 30.00"
  },
  "raw_title": "IPHONE 17 256GB BLACK",
  "price_note": null,
  "breadcrumbs": [
    {
      "url": "https://www.mediamarkt.ch/fr/",
      "name": "home"
    },
    {
      "url": "https://www.mediamarkt.ch/fr/category/smartphones-t%C3%A9l%C3%A9phonie-et-navigation-680760.html",
      "name": "Smartphones, Téléphonie et navigation"
    }
  ],
  "description": "Puissant, résistant, irrésistible. iPhone 17. Puissant, résistant, irrésistible. Écran ProMotion de 6,3 pouces[1], Ceramic Shield 2, camé…",
  "released_at": "2025-09-19T00:00:00.000Z"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Article number. |
| `ean` | string | EAN barcode. |
| `sku` | string | Same as id. |
| `url` | string | Product page URL. |
| `name` | string | Product name. |
| `brand` | string | Manufacturer. |
| `image` | string | Main photo URL. |
| `price` | integer | Current price. |
| `badges[]` | object[] | Labels shown on the product. |
| `badges[].name` | string |  |
| `badges[].type` | string |  |
| `images[]` | object[] | Photos with their alternative text. |
| `images[].alt` | string |  |
| `images[].url` | string |  |
| `locale` | string | Page locale. |
| `rating` | number | Average review score. |
| `region` | string | Shop code. |
| `brand_id` | string | Manufacturer identifier. |
| `currency` | string | Currency code. |
| `services[]` | object[] | Paid add-ons such as warranty or screen protection. |
| `services[].name` | string |  |
| `services[].price` | number |  |
| `services[].currency` | string |  |
| `services[].service_type` | string |  |
| `services[].price_display` | string |  |

## MediaMarkt Search API

Search a MediaMarkt or MediaWorld shop by keyword or listing URL and get products with prices, ratings, delivery and EAN.

`GET | POST https://api.piloterr.com/v2/mediamarkt/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword, or a MediaMarkt search, category or promotion list URL. A product URL is rejected. |
| `region` | string | — | Shop code: ch-fr (default), ch-de, ch-it, de, at, es, nl, be-nl, be-fr, pl, hu or it. Ignored when query is a URL. |
| `page` | number | — | Page number, from 1. |
| `return_page_source` | boolean | — | When true, return the page HTML under result instead of parsed data. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/mediamarkt/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "iphone",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type MediamarktSearch = {
  results?: {
    id?: string;
    ean?: string;
    url?: string;
    name?: string;
    brand?: string;
    image?: string;
    price?: number;
    badges?: {
      name?: string;
      type?: string;
    }[];
    locale?: string;
    rating?: number;
    region?: string;
    seller?: unknown;
    currency?: string;
    position?: number;
    financing?: {
      total_price?: number;
      installments?: number;
      interest_rate?: number;
      monthly_price?: number;
      monthly_price_display?: string;
    };
    price_note?: unknown;
    availability?: string;
    energy_class?: string;
    review_count?: number;
    strike_price?: unknown;
    datasheet_url?: string;
    price_display?: string;
    shipping_cost?: number;
    is_marketplace?: boolean;
    specifications?: {
      name?: string;
      value?: string;
    }[];
    [key: string]: unknown;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "iphone",
});

const response = await fetch(`https://api.piloterr.com/v2/mediamarkt/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as MediamarktSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/mediamarkt/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "iphone"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "2283853",
      "ean": "0195950643503",
      "url": "https://www.mediamarkt.ch/fr/product/_apple-iphone-17-256-gb-black-dual-sim-2283853.html",
      "name": "APPLE iPhone 17 256 GB Black Dual SIM",
      "brand": "APPLE",
      "image": "https://assets.mmsrg.com/isr/166325/c1/-/ASSET_MMS_161515504",
      "price": 849,
      "badges": [
        {},
        {}
      ],
      "locale": "fr-CH",
      "rating": 4.72,
      "region": "ch-fr",
      "seller": null,
      "currency": "CHF",
      "position": 1,
      "financing": {
        "total_price": 990,
        "installments": 33,
        "interest_rate": 11.9,
        "monthly_price": 30,
        "monthly_price_display": "CHF 30.00"
      },
      "price_note": null,
      "availability": "available",
      "energy_class": "A",
      "review_count": 597,
      "strike_price": null,
      "datasheet_url": "https://assets.mmsrg.com/isr/166325/c1/-/ASSET_MMS_161515493/feecms_948_x_png",
      "price_display": "CHF 849.00",
      "shipping_cost": 0,
      "is_marketplace": false,
      "specifications": [
        {},
        {}
      ]
    },
    {
      "id": "2289051",
      "ean": "0195951030524",
      "url": "https://www.mediamarkt.ch/fr/product/_apple-iphone-17e-256-gb-black-dual-sim-2289051.html",
      "name": "APPLE iPhone 17e 256 GB Black Dual SIM",
      "brand": "APPLE",
      "image": "https://assets.mmsrg.com/isr/166325/c1/-/ASSET_MMS_172160770",
      "price": 699,
      "badges": [
        {}
      ],
      "locale": "fr-CH",
      "rating": 4.76,
      "region": "ch-fr",
      "seller": null,
      "currency": "CHF",
      "position": 2,
      "financing": {
        "total_price": 789.1,
        "installments": 26,
        "interest_rate": 11.9,
        "monthly_price": 30.35,
        "monthly_price_display": "CHF 30.35"
      },
      "price_note": null,
      "availability": "available",
      "energy_class": "A",
      "review_count": 80,
      "strike_price": null,
      "datasheet_url": null,
      "price_display": "CHF 699.00",
      "shipping_cost": 0,
      "is_marketplace": false,
      "specifications": [
        {},
        {}
      ]
    }
  ],
  "pagination": {
    "next": "https://www.mediamarkt.ch/fr/category/apple-iphones-789083.html?page=2",
    "page": 1,
    "per_page": 12,
    "total_pages": 31,
    "total_results": 371
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Products of the page: id, name, brand, url, image, prices, rating, badges, specifications, availability, delivery, EAN, financing and position. |
| `results[].id` | string |  |
| `results[].ean` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].brand` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].badges[]` | object[] |  |
| `results[].locale` | string |  |
| `results[].rating` | number |  |
| `results[].region` | string |  |
| `results[].seller` | null |  |
| `results[].currency` | string |  |
| `results[].position` | integer |  |
| `results[].financing` | object |  |
| `results[].price_note` | null |  |
| `results[].availability` | string |  |
| `results[].energy_class` | string |  |
| `results[].review_count` | integer |  |
| `results[].strike_price` | null |  |
| `results[].datasheet_url` | string |  |
| `results[].price_display` | string |  |
| `results[].shipping_cost` | integer |  |
| `results[].is_marketplace` | boolean |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — MediaMarkt plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=mediamarkt-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape MediaMarkt?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/mediamarkt/product` **200**, `/v2/mediamarkt/search` **200**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=mediamarkt-scraper) for plans.

### What data does the MediaMarkt API return?

Each endpoint returns structured JSON: **MediaMarkt Product** — `id`, `ean`, `sku`, `url`, `name`, `brand`; **MediaMarkt Search** — `results[]`, `results[].id`, `results[].ean`, `results[].url`, `results[].name`, `results[].brand`.

### How do I paginate MediaMarkt results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I target a specific country or language?

Yes, use `region` — see the parameter tables above for accepted values.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=mediamarkt-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=mediamarkt-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mediamarkt-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=mediamarkt-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>MediaMarkt is a trademark of its respective owner. This repository is not affiliated with or endorsed by MediaMarkt. Examples are released under the MIT license.</sub>
