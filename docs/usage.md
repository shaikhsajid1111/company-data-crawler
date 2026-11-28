# Usage & Storage

## Searching for companies

`search_company()` returns a list of `ISearchResponse` suggestions — company name, canonical page URL, slug and logo:

```python
results = crawler.search_company("airbnb", source="craft")

for result in results:
    print(result.company_name, "->", result.source_url)

first = results[0]
first.company_name   # 'Airbnb'
first.source_url     # 'https://craft.co/airbnb'
first.slug           # 'airbnb'
first.logo_url       # 'https://...'
```

If nothing matches, an empty list is returned.

## Scraping a company page

```python
company = crawler.get_company_data("https://craft.co/airbnb", source="craft")
```

Returns `CompanyData` (see [Data Models](models.md)), or `None` when the page could not be parsed.

## Search + scrape in one call

```python
company = crawler.get_company_data_by_name("airbnb", source="craft")
```

## Searching by stock symbol

`search_company_by_symbol()` first resolves the ticker to a company name via Yahoo Finance, then runs the source's normal name search:

```python
results = crawler.search_company_by_symbol("MSFT", source="craft")
print(results[0].company_name)   # Microsoft

# resolve + search + scrape in one call
company = crawler.get_company_data_by_symbol("MSFT", source="craft")
```

This works with every registered source: the ticker resolution lives on the shared `SourceProvider` base class, so new sources get it for free.

Ticker resolutions (`MSFT` -> `Microsoft Corporation`) are also **cached on disk** under `<cache_dir>/TickerResolution/` with the `search_cache_expiry_time_days` TTL, so repeated symbol lookups skip the Yahoo Finance round-trip. Pass `ICrawlerConfig(force_rescrape=True)` to refresh a stale resolution.

## Working with results

`CompanyData` is a standard Pydantic model, so it composes with the rest of your stack:

```python
company.model_dump(mode="json")        # plain dict (JSON-safe)
company.model_dump_json(indent=2)      # pretty JSON string
company.company_industries             # ['travel', 'hospitality', ...]

for executive in company.key_executives:
    print(executive.name, "-", executive.title)
## `ICrawlerConfig`

Pass a config to the crawler (applies to every call) or per call:

```python
from company_data_crawler import ICrawlerConfig

config = ICrawlerConfig(
    proxy="user:pass@proxy-host:8080",   # HTTP proxy for scraping
    headless=True,                       # run the fallback browser headless
    request_timeout=45.0,                # seconds per request / page load
    company_cache_expiry_time_days=30,   # TTL for scraped company pages
    search_cache_expiry_time_days=7,     # TTL for search results
    force_rescrape=False,                # True = ignore the cache completely
)

crawler = CompanyDataCrawler(config=config, cache_dir="./cache")
# or one-off:
company = crawler.get_company_data(url, source="craft", config=config)
```

| Field | Type | Default | Description |
| ----- | ---- | ------- | ----------- |
| `request_timeout` | `float` | `30.0` | Timeout for HTTP requests and browser page loads (must be > 0). |
| `user_agent` | `str` | `""` | Custom User-Agent header for HTTP requests. |
| `proxy` | `str \| None` | `None` | HTTP proxy as `host:port` or `user:pass@host:port`. |
| `headless` | `bool` | `True` | Run the fallback browser headless. |
| `uc` | `bool` | `True` | SeleniumBase UC (undetected) mode for bot-protected pages. |
| `company_cache_expiry_time_days` | `int` | `90` | Days a scraped company record stays fresh. |
| `search_cache_expiry_time_days` | `int` | `90` | Days search results stay fresh. |
| `force_rescrape` | `bool` | `False` | Bypass all caches and scrape live. |

## `IQuery` — search queries

```python
from company_data_crawler import IQuery

IQuery(company_name="stripe")   # used internally by search_company()
IQuery(stock_ticket="CRWD")     # at least one field must be non-empty
```

> Stock-symbol lookups go through the dedicated crawler methods `search_company_by_symbol()` / `get_company_data_by_symbol()`. The query model's `stock_ticket` field is accepted for custom integrations but is not wired into the built-in search flows.
## Caching

Every source caches scraped pages and search results on disk ([diskcache](https://pypi.org/project/diskcache/)), so repeated runs are fast and gentle on the target site:

- Records live under `<cache_dir>/<ModelName>/` — `CompanyData/` for company pages, `ISearchResponse/` for search results and `TickerResolution/` for the `MSFT -> Microsoft` ticker-to-name lookups (see [Searching by stock symbol](#searching-by-stock-symbol)).
- Cache entries are **namespaced per source**: search results are stored under `<source>:<query>` (e.g. `craft:apple`, `owler:apple`), so the same query on different sources never serves the other's cached suggestions. Company pages are keyed by their full URL, which already contains the source's domain.
- `cache_dir` defaults to the current working directory; pass `CompanyDataCrawler(cache_dir=...)` to control it.
- Entries expire after `company_cache_expiry_time_days` / `search_cache_expiry_time_days`.
- Set `force_rescrape=True` to ignore cached data for a run.

```python
from company_data_crawler import CompanyData
from company_data_crawler.storage import DiskCache

cache = DiskCache(CompanyData, base_dir="./cache")   # ./cache/CompanyData
cache.delete("https://craft.co/stripe")              # drop one entry
cache.clear()                                        # drop the whole model's cache
```

## Exporting data

```python
from company_data_crawler.services import (
    CSVExporter,
    ExcelExporter,
    JSONExporter,
    ParquetExporter,
)

company = crawler.get_company_data_by_name("stripe")

JSONExporter().export_data(company, filepath="stripe.json")     # no pandas needed
CSVExporter().export_data(company, filepath="stripe.csv")       # requires [export] extra
ExcelExporter().export_data(company, filepath="stripe.xlsx")    # requires [export] extra
ParquetExporter().export_data(company, filepath="stripe.parquet")
```

JSON works out of the box. CSV, Excel and Parquet flatten nested fields via `pandas.json_normalize` and require the `[export]` extra.

## Storing data

Both stores upsert a whole `CompanyData` document keyed by `company_domain`, so re-running a crawler simply refreshes the existing rows/documents.

### PostgreSQL (JSONB)

```python
from company_data_crawler.interfaces.iconfig import IDatabaseConfig
from company_data_crawler.storage import PostgreSQLStorage

config = IDatabaseConfig(
    driver="postgresql",
    name="companies",
    host="localhost",
    user="postgres",
    password="secret",
    table="company_data",       # optional extra: table name
)

store = PostgreSQLStorage(config)
store.connect()                 # creates the table if missing
store.store_data(company)       # upsert keyed by company_domain
```

### MongoDB

```python
from company_data_crawler.storage import MongoDBStorage

store = MongoDBStorage(
    IDatabaseConfig(
        driver="mongodb+srv",
        name="companies",
        host="cluster0.abc123.mongodb.net",
        user="crawler",
        password="secret",
    )
)
store.connect()
store.store_data(company)       # upsert into the "company_data" collection
```

### Configuration via environment variables

`IDatabaseConfig` is a pydantic-settings model with the `DB_` prefix, so credentials can stay out of your code:

```bash
export DB_DRIVER=postgresql
export DB_NAME=companies
export DB_HOST=localhost
export DB_USER=postgres
export DB_PASSWORD=secret
```

```python
config = IDatabaseConfig()      # reads DB_* from the environment
```

| Variable | Field | Notes |
| -------- | ----- | ----- |
| `DB_DRIVER` | `driver` | `postgresql`, `mongodb`, `mongodb+srv`, ... |
| `DB_NAME` | `name` | Database name. |
| `DB_HOST` | `host` | Default `localhost`. |
| `DB_PORT` | `port` | Optional; sensible defaults per driver. |
| `DB_USER` / `DB_PASSWORD` | `user` / `password` | Optional credentials. |
```