# company-data-crawler

**A Python library to collect and structure company data from public sources.**

[![Python versions](https://img.shields.io/badge/python-3.10+-blue.svg)](https://pypi.org/project/company-data-crawler/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/shaikhsajid1111/company-data-crawler/blob/main/LICENSE)
[![Status](https://img.shields.io/badge/Status-Beta-blue)](https://pypi.org/project/company-data-crawler/)

company-data-crawler searches for companies on supported data sources (Craft.co and Owler today, Crunchbase pluggable), scrapes their public company pages, and returns the result as a fully typed, validated `CompanyData` model — funding rounds, employee counts, office locations, key executives, industries, income statements and more.

## Disclaimer & privacy

> **⚠️ This project is just code — the person using it is solely responsible for every action taken with it.**

- company-data-crawler accesses **only publicly available, unauthenticated web pages**. It does not log in anywhere, does not ask for or use credentials, and does not access, collect, or process any private, personal, or authenticated data. Anything behind logins, paywalls, or API keys is out of scope **by design**.
- The software is provided **"AS IS", WITHOUT WARRANTY OF ANY KIND** (see the [MIT license](https://github.com/shaikhsajid1111/company-data-crawler/blob/main/LICENSE)). The authors and contributors are **not liable** for any claim, damages, or other liability arising from its use or misuse — including how you collect, store, process, share, resell, or publish any data obtained with it.
- **You** are solely responsible for making sure your use complies with all applicable laws and regulations — including copyright, data-protection and privacy laws (e.g. GDPR, CCPA), and computer-misuse laws — as well as each website's **terms of service**, **robots.txt**, and reasonable **rate limits**.
- Do not use this tool for spam, harassment, surveillance, profiling of individuals, discrimination, or any unlawful purpose. If a website owner signals (through their terms, robots directives, or otherwise) that they do not want their data collected, respect that.

## Features

- **Source-agnostic API** — choose a data source with a plain string: `source="craft"`
- **Typed & validated output** — every record is a [Pydantic](https://docs.pydantic.dev/) `CompanyData` model
- **Ticker-aware search** — resolve `MSFT` to Microsoft via Yahoo Finance, then search any source
- **Resilient scraping** — HTTP-first (`curl-cffi` browser impersonation) with an automatic SeleniumBase/UC browser fallback chain
- **Persistent caching** — resumable runs with configurable TTLs, per record type
- **Pluggable storage** — MongoDB and PostgreSQL stores included
- **Export-ready** — JSON, CSV, Excel and Parquet exporters
- **Extensible by design** — register your own source with a single decorator

## Installation

Requires **Python 3.10+**.

```bash
# with pip
pip install company-data-crawler

# or with uv (recommended)
uv add company-data-crawler
```

To also get the CSV, Excel and Parquet exporters (pandas + PyArrow + openpyxl):

```bash
pip install "company-data-crawler[export]"
```

> [!NOTE]
> On the first run that needs the browser fallback, SeleniumBase downloads a Chrome binary automatically. Pure-HTTP scraping has no browser dependency.

## Quick start

```python
from company_data_crawler import CompanyDataCrawler

crawler = CompanyDataCrawler(cache_dir="./cache")

# 1. Find a company by name
results = crawler.search_company("stripe", source="craft")
print(results[0].company_name)   # Stripe
print(results[0].source_url)     # https://craft.co/stripe

# 2. Scrape its public company page into a validated model
company = crawler.get_company_data(results[0].source_url, source="craft")

print(company.company_name)            # Stripe
print(company.company_domain)          # stripe.com
print(company.company_founded_year)    # 2010
print(company.company_funding_info)    # [CompanyFundingInfo(funding_amount=..., ...)]
print(company.company_locations)       # [CompanyLocation(city=..., is_headquarter=True), ...]
print(company.key_executives)          # [KeyExecutive(name=..., title=...), ...]
```

That's it — two calls produce a complete, typed firmographic record. Everything below is optional configuration.