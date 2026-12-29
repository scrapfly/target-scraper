<p align="center">
  <a href="https://scrapfly.io/scrapers/target"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Target Scraper for Python. Products and store availability." width="100%">
  </picture></a>
</p>

# Target Scraper for Python

Use `scrape_product` for a product page. To check availability, pass Target item numbers (TCINs) to `scrape_availability`.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-target-com) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/target-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [target.py](target.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_availability` | `tcins`, `store_id`, `zip_code` | None |
| `scrape_product` | `url` | None |
| `scrape_search` | `keyword` | `max_pages` |
| `scrape_store_locations` | `store_ids` | None |
| `scrape_store_locations_sitemap` | `url` | None |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_product '{"url": "URL"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_product`

```json
{
  "type": "object",
  "properties": {
    "tcin": {"type": ["string", "null"]},
    "title": {"type": ["string", "null"]},
    "rating": {"type": ["number", "null"]},
    "review_count": {"type": ["integer", "null"]},
    "variants": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "tcin": {"type": ["string", "null"]},
          "free_shipping": {"type": "boolean"},
          "in_stock": {"type": "boolean"}
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_availability</code> · tcin, in_stock</summary>

Each key is a product ID. Read `in_stock` on its value.

```json
{
  "type": "object",
  "additionalProperties": {
    "type": "object",
    "properties": {"tcin": {"type": "string"}, "in_stock": {"type": "boolean"}}
  }
}
```

</details>

<details>
<summary><code>scrape_search</code> · tcin, url, title</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "tcin": {"type": "string"},
      "url": {"type": "string"},
      "title": {"type": ["string", "null"]}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_store_locations</code> · store_id, location_name</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "store_id": {"type": "string"},
      "location_name": {"type": "string"}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_store_locations_sitemap</code> · url, slug, store_id</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "url": {"type": "string"},
      "slug": {"type": "string"},
      "store_id": {"type": "string"}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/target-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
