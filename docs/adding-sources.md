# Adding a Source

The crawler is source-agnostic: each source is a **self-contained package** under `company_data_crawler.sources.<name>` that bundles its own **crawlers** (fetch pages) and **parsers** (extract `CompanyData`). The source registers a **provider** that wires these pieces into the generic orchestrators, giving you caching, exporters and storage for free.

## 1. Create the source package

```
src/company_data_crawler/sources/
  owler/
    __init__.py                  # exports OwlerSource and its crawlers/parsers
    provider.py                  # OwlerSource(SourceProvider) — wires everything
    crawlers/
      __init__.py
      http_url_crawler.py        # OwlerHttpUrlScraper(UrlScraper) — HTTP fetch
      selenium_base_url_crawler.py    # OwlerSeleniumUrlScraper(UrlScraper) — browser fallback
      url_scraper_chain.py       # OwlerUrlScraperChain — HTTP → Selenium fallback
      http_company_search_crawler.py  # OwlerCompanySearchService(CompanyNameScraper)
      selenium_base_search_crawler.py # OwlerSeleniumSearchCrawler(CompanyNameScraper)
      company_name_scraper_chain.py   # OwlerCompanyNameScraperChain — search fallback
    parsers/
      __init__.py
      company_page_parser.py     # OwlerParser(Parser)
      search_result_parser.py    # OwlerSearchParser(SearchResponseParser)
```

Implement the low-level pieces by subclassing the base contracts:

```python
# src/company_data_crawler/sources/owler/crawlers/http_url_crawler.py
from company_data_crawler.base.scraper import UrlScraper


class OwlerHttpUrlScraper(UrlScraper):
    """Fetches an Owler company page over HTTP."""

    def build_proxies(self, proxy):
        return {"http": f"http://{proxy}", "https": f"http://{proxy}"} if proxy else None

    def scrape(self, url, config=None) -> str:
        ...  # fetch https://www.owler.com/<path> and return raw HTML/JSON
```

```python
# src/company_data_crawler/sources/owler/parsers/company_page_parser.py
from company_data_crawler.base.parser import Parser
from company_data_crawler.models.company_data import CompanyData


class OwlerParser(Parser):
    """Maps the raw page onto CompanyData."""

    def parse(self, data: str) -> CompanyData | None:
        ...  # parse and return CompanyData(company_name=..., ...)
```

```python
# src/company_data_crawler/sources/owler/crawlers/http_company_search_crawler.py
from company_data_crawler.base.scraper import CompanyNameScraper


class OwlerCompanySearchService(CompanyNameScraper):
    def scrape(self, query, config=None) -> str:
        ...  # return raw search results for a company name
```

```python
# src/company_data_crawler/sources/owler/parsers/search_result_parser.py
from company_data_crawler.base.search_parser import SearchResponseParser
from company_data_crawler.interfaces.search_response import ISearchResponse


class OwlerSearchParser(SearchResponseParser):
    def parse(self, data) -> list[ISearchResponse]:
        ...  # -> [ISearchResponse(company_name=..., source_url=..., slug=...), ...]
```

## 2. Wire them together and register

```python
# src/company_data_crawler/sources/owler/provider.py
from typing import Optional

from company_data_crawler.base.searcher import CompanySearcher
from company_data_crawler.interfaces.iconfig import ICrawlerConfig, IQuery
from company_data_crawler.interfaces.search_response import ISearchResponse
from company_data_crawler.models.company_data import CompanyData
from company_data_crawler.orchestrators.scraping_orchestrator import CompanyPageScrapingService
from company_data_crawler.orchestrators.search_orchestrator import CompanySearchingService
from company_data_crawler.searchers.search_by_name import CompanySearchByName
from company_data_crawler.sources.base import SourceProvider
from company_data_crawler.sources.registry import SourceRegistry

from .crawlers.http_company_search_crawler import OwlerCompanySearchService
from .crawlers.http_url_crawler import OwlerHttpUrlScraper
from .parsers.company_page_parser import OwlerParser
from .parsers.search_result_parser import OwlerSearchParser


@SourceRegistry.register("owler")
class OwlerSource(SourceProvider):
    """owler.com provider: company search + firmographic page scraping."""

    source_name = "owler"

    def __init__(self, cache_dir=None, **kwargs):
        self.search_service = CompanySearchingService(
            searcher=CompanySearchByName(
                OwlerCompanySearchService(),
                OwlerSearchParser(),
            ),
            source_name="owler",  # namespaces the search cache: <source>:<query>
            cache_dir=cache_dir,
        )
        self.scraping_service = CompanyPageScrapingService(
            page_parser=OwlerParser(),
            url_scraper=OwlerHttpUrlScraper(),
            cache_dir=cache_dir,
        )

    def search_company(self, query, config=None):
        return self.search_service.search_company(IQuery(company_name=query), config)

    def get_company_data(self, url, config=None):
        return self.scraping_service.scrape_company_page(url, config)
```

## 3. Use it like any other source

```python
from company_data_crawler import CompanyDataCrawler
import company_data_crawler.sources.owler  # noqa: F401 — registers the source on import

crawler = CompanyDataCrawler()
company = crawler.get_company_data_by_name("acme", source="owler")
```

> **Tip:** The `CompanyPageScrapingService` and `CompanySearchingService` from `company_data_crawler.orchestrators` are generic, source-agnostic services. Each source provider owns its website-specific crawlers and parsers, and plugs them into these shared orchestrators. This means adding a new source only requires implementing the website-specific pieces — caching, exports and storage come for free. Ticker search is free too: `SourceProvider.search_company_by_symbol` resolves the symbol via Yahoo Finance and reuses your `search_company()` implementation.
> **Tip:** The bundled Craft and Owler sources also show the hardened pattern — each `crawlers/` folder pairs an HTTP crawler with a SeleniumBase crawler and composes them into a `*ScraperChain` (HTTP first, browser fallback). Wiring a single plain crawler, as above, keeps a minimal source simple.