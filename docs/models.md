# Data Models

Every source returns the same schema. `CompanyData` is the top-level model; all nested models live in `company_data_crawler.models`.

## `CompanyData`

| Field | Type | Notes |
| ----- | ---- | ----- |
| `company_name` | `str` | Required. |
| `company_domain` | `str` | Registered domain, e.g. `stripe.com`. |
| `company_industries` | `list[str]` | Lower-cased industry tags. |
| `company_founded_year` | `int \| None` | |
| `company_website_url` | `str \| None` | |
| `company_funding_info` | `list[CompanyFundingInfo]` | |
| `company_logo_url` | `str \| None` | |
| `company_status` | `CurrentCompanyStatus` | Status enum + `last_updated`. |
| `company_description` | `str \| None` | |
| `key_executives` | `list[KeyExecutive]` | |
| `company_type` | `str \| None` | e.g. `private`, `public`. |
| `company_linkedin_url` | `str \| None` | |
| `company_twitter_url` | `str \| None` | |
| `company_symbol` | `str \| None` | Stock ticker, if known. |
| `company_operating_metrics` | `list[CompanyOperatingMetric]` | |
| `company_employee_counts` | `list[CompanyEmployeeCount]` | Time series. |
| `company_locations` | `list[CompanyLocation]` | `is_headquarter` flags the HQ. |
| `similar_companies` | `list[SimilarCompany]` | Competitors. |
| `other_social_media_urls` | `dict[OtherSocialMedia, str] \| None` | `instagram`, `facebook`, `crunchbase`. |
| `company_income_statements` | `list[IncomeStatement]` | |
| `last_scraped_at` | `datetime` | UTC, set automatically per record. |

## Nested models

- **`CompanyFundingInfo`** — `funding_round`, `funding_amount` (float), `funding_currency`, `funding_date`, `investors` (list of str)
- **`CompanyEmployeeCount`** — `total_employees` (int), `month`, `year`
- **`CompanyLocation`** — `city`, `state`, `country`, `country_code`, `postal_code`, `address`, `latitude`, `longitude`, `is_headquarter`
- **`KeyExecutive`** — `name`, `title`, `linkedin_url`, `twitter_url`, `other_social_media_urls`
- **`CompanyOperatingMetric`** — `company_specific_kpi`, `metric_value`, `unit_type`, `date`
- **`IncomeStatement`** — `revenue`, `currency`, `net_income`, `gross_profit_margin`, `end_date`, `period_type`, `ebitda`, `gross_profit`
- **`SimilarCompany`** — `company_name`, `company_industries`
- **`CurrentCompanyStatus`** — `status` (`CompanyStatus`: `active`, `inactive`, `acquired`, `bankrupt`, `closed`, `unknown`), `last_updated`

## Example output

Example record (abridged):

```json
{
  "company_name": "Stripe",
  "company_domain": "stripe.com",
  "company_founded_year": 2010,
  "company_funding_info": [
    {
      "funding_round": "unknown",
      "funding_amount": 9400000000.0,
      "funding_currency": "USD"
    }
  ],
  "company_locations": [
    {
      "city": "South San Francisco",
      "country": "United States",
      "is_headquarter": true
    }
  ],
  "last_scraped_at": "2026-09-08T12:00:00Z"
}
```