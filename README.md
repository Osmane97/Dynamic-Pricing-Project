# Amazon GPU Price Tracker

An end-to-end data pipeline that tracks the prices of best-selling graphics cards on Amazon UK. A Python scraper runs every 6 hours, loads the results into BigQuery, dbt turns the raw scrapes into a dimension and a fact table, and a Power BI dashboard shows prices, price drops and price history.

**Why:** GPU prices move often, and sellers list the same card at very different prices. The pipeline answers three questions for a buyer or a pricing analyst: what does each card cost now, what is the lowest it has been, and which cards just dropped in price. It is the same pattern a retailer uses for competitor price monitoring.

**Stack:** Python · Selenium · GitHub Actions · BigQuery · dbt · Power BI · Workload Identity Federation

**[Live data toolkit](https://osmane97.github.io/Dynamic-Pricing-Project/)**: architecture, lineage, call graph, data model, data quality and catalog, generated from the running pipeline.

![Power BI dashboard](docs/dashboard.png)

## Architecture

```mermaid
flowchart LR
    A[Amazon UK<br/>best sellers] -->|Selenium, every 6 h<br/>GitHub Actions| B[(BigQuery<br/>amazon_raw.gpu_scrapes)]
    B -->|dbt Cloud, daily 07:00 UTC| C[(BigQuery<br/>dbt_prod)]
    C -->|Import| D[Power BI<br/>dashboard]
```

| Stage | Tool | What it does |
|---|---|---|
| Extract | Python, Selenium | Collects product IDs (ASINs) from the first 5 pages of the best-seller list, then opens each product page and reads price, discount, rating, reviews, sales and specs |
| Load | BigQuery load jobs | Appends each run to `amazon_raw.gpu_scrapes`, partitioned by day and clustered by `asin` |
| Schedule | GitHub Actions | Runs the scraper every 6 hours and authenticates to Google Cloud with Workload Identity Federation, so no key file is stored in the repo |
| Transform | dbt Cloud | Cleans the raw data and builds `dim_product` and `fct_prices`, with 9 data tests, in a daily production job |
| Visualise | Power BI | KPI cards, a product table and a price history chart, filtered by currency, brand, GPU and date |

## Data model

**`stg_gpu_scrapes`** (view): cleans the raw rows. It turns the scraper's `unknown` placeholder into NULL, standardises the currency code (`£` → `GBP`) and converts graphics memory from GB or MB text into a number of GB.

**`dim_product`** (table): one row per GPU (`asin`) with its most recent known specs, plus when it was first and last seen and how many times it was scraped.

**`fct_prices`** (table): one row per product per scrape, with the price, original price, discount, rating, reviews and sales.

Tests cover unique and non-null keys, the relationship from `fct_prices` to `dim_product`, non-null prices and the accepted currency codes.

## Dashboard measures

| Measure | Meaning |
|---|---|
| GPUs Tracked | Number of distinct products in the current filter |
| Average Price | Average of each product's latest price |
| Price Drops (≥1%) | Products whose latest price is at least 1% below their highest recorded price |
| Last Scrape (UTC) | Time of the most recent scrape |
| Latest / Lowest Price | Per product, in the product table |

The dashboard is saved as a Power BI Project (PBIP), so the report and the semantic model, including the DAX measures, are plain text files that can be read and diffed in git.

## Design decisions

| Decision | Why | Trade-off |
|---|---|---|
| ELT: load raw data, transform in dbt | Raw rows are never lost, so a parsing mistake is fixed in a dbt model and everything is rebuilt; the transformations are tested, versioned SQL | Raw values are messy, so nobody queries the raw table directly |
| Load jobs with append, partitioned by day and clustered by `asin` | Free in the sandbox, one atomic batch per run, and queries by date or product scan less data | Not real-time, which is fine at four runs a day |
| Star schema: `dim_product` + `fct_prices` | Specs change rarely and prices change every run; Power BI works best with a star | `dim_product` keeps only the latest specs (Type 1) |
| Keyless authentication (Workload Identity Federation) | No long-lived key file that could leak | Harder to set up than a service-account key |
| Dashboard saved as PBIP | Report and DAX measures are text files that can be reviewed in Git | Import mode: data is as fresh as the last refresh |

**From ETL to ELT.** The first version transformed the data in Python and wrote it to a MySQL container inside the GitHub runner. Every run finished green, but the runner is deleted after each job, so none of the data survived. Rebuilding it as ELT on BigQuery fixed that, and taught the main lesson of the project: monitor the data, not only the job status.

## Project structure

```
.github/workflows/scheduled-run.yml   scheduled scraper run (every 6 hours)
src/
  main.py                             entry point: scrape, then load
  config.py                           reads settings from environment variables
  scraper/amazon.py                   Selenium scraper
  load/bigquery_loader.py             loads rows into BigQuery
dbt/
  dbt_project.yml
  models/staging/                     source definition and stg_gpu_scrapes
  models/marts/                       dim_product, fct_prices and their tests
dashboards/
  GPU_Price_Tracker.pbip              open this in Power BI Desktop
  GPU_Price_Tracker.Report/           report pages and visuals
  GPU_Price_Tracker.SemanticModel/    tables, relationship and DAX measures
docs/index.html                       data toolkit site (generated, served by GitHub Pages)
docs/dashboard.png                    dashboard screenshot
```

## Running it locally

Requirements: Python 3.11+, Google Chrome, the [Google Cloud CLI](https://cloud.google.com/sdk/docs/install) and a Google Cloud project with BigQuery.

1. Install the dependencies:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate          # on macOS/Linux: source .venv/bin/activate
   pip install -r requirements.txt
   ```
2. Copy `.env.example` to `.env` and fill in `GCP_PROJECT_ID` and `AMAZON_LISTING_URL`.
3. Sign in to Google Cloud so the BigQuery client can find your credentials:
   ```bash
   gcloud auth application-default login
   ```
4. Run the pipeline from the project root:
   ```bash
   python -m src.main
   ```

The dbt project lives in `dbt/` and runs in dbt Cloud. The dashboard opens from `dashboards/GPU_Price_Tracker.pbip`; it uses Import mode, so click **Refresh** to load the latest data.

## Data toolkit

`toolkit/build.py` generates a [one-page site](https://osmane97.github.io/Dynamic-Pricing-Project/) that documents the pipeline from what actually exists and runs, so it never drifts from reality:

| Tab | Built from |
|---|---|
| Architecture | BigQuery's job log (which account wrote or read each table), the GitHub Actions workflow and run history, the Power BI data sources |
| Lineage | The loader's target table, dbt `source()` / `ref()`, Power BI table sources, DAX references and the fields each visual uses; click any node for its upstream and downstream |
| Call graph | The Python syntax tree of `src/` |
| Data model | dbt key tests and the Power BI relationships |
| Data quality | The dbt tests re-run against `dbt_prod`, plus freshness, volume, completeness, documentation and job-failure monitors |
| Catalog | Every BigQuery table and column with its dbt description, profile, sample values and lineage |

```bash
pip install -r toolkit/requirements.txt
python toolkit/build.py        # writes docs/index.html
```

## Notes and limitations

- **Currency:** Amazon shows prices in the visitor's currency. GitHub's runners are in the US, so scheduled runs usually record USD, while local runs record GBP. Every row keeps its `currency`, and the dashboard filters by it so prices in different currencies are never mixed.
- **Free tier:** the project runs in the BigQuery sandbox, so daily partitions expire after 60 days and data is loaded with load jobs instead of streaming inserts.
- **Product names:** sellers write the same GPU in different ways (for example "NVIDIA GeForce RTX 5080" and "GeForce RTX 5080"), and names are shown as Amazon lists them.
- **Scraping:** Amazon changes its page layout from time to time, which can break the CSS selectors in `src/scraper/amazon.py`.

## Next steps

- Make `fct_prices` incremental on `scrape_time` (blocked in the sandbox, which does not allow DML).
- Trigger the dbt build after a successful load instead of on a separate schedule, so a failed scrape never leads to a silent dbt run.
- Add a CI workflow that runs lint and tests on every pull request.
- Convert prices to one currency with a daily exchange-rate table.
