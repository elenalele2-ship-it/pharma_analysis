# Pharma Analysis — SQL & Data Cleaning Portfolio Project

[![Visual summary of the project](preview.png)](https://elenalele2-ship-it.github.io/pharma_analysis/)

**[Open the interactive summary](https://elenalele2-ship-it.github.io/pharma_analysis/)**

*SQL queries and analysis by me, with Claude as a mentor and reviewer. Visual page made with Claude.*

A SQL and Python data analysis project anonymized real-world pharmaceutical dataset, covering data modeling, budget vs actual analysis, and inventory risk analysis.

Built as a first portfolio project to demonstrate SQL skills (CTEs, CASE, aggregations, multi-table joins), data cleaning in Python (pandas, wide-to-long transformations), and analytical reasoning applied to a realistic business scenario.

## Note on the dataset

The data used in this project comes from the Kaggle dataset
[Warehouse Cost Optimization Pharmaceutical Company](https://www.kaggle.com/datasets/kacperjarosik1/warehouse-cost-optimization-pharmaceutical-company)
by Kacper Jarosik, licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
It contains anonymized data from a real business case proposed by
Fresenius Kabi Polska for the "Hack na Zdrowie" hackathon. It was downloaded
in August 2026. The files were modified for this project (see "Changes made to the original data").

Technical note: the original files distinguished 2023-2024 sales (train) from 2025 (test),
a naming typical of datasets designed for forecasting exercises. In this project, all three years
are treated as continuous historical data for a budget vs actual analysis, which does not involve forecasting.

This is my first portfolio project, built to demonstrate SQL skills (CTEs, CASE, aggregations,
multi-table handling) on a realistic business case.

## Changes made to the original data

The original files were modified for this project, as required by the CC BY 4.0 license:

- **Wide → long format:** sales and inventory were converted from one column per month to one row per product per month (`ProductID, date, quantity`).
- **`financial_plan` restructured:** converted from wide to long format (`ProductID, Year, PLN, units`) using `melt` and `pivot` in Python (Google Colab).
- **Split by period:** data separated into 2023-2024 and 2025 files.
- **Sales and inventory separated:** each measure stored in its own table.
- **Normalization:** `Product_name` and `Price_PLN_per_unit` removed from the fact tables and kept only in `products_parameters`.
- **Renamed columns and files:** e.g. `quantity_sales_2025` → `quantity_sales`; `sales_test_2025` → `sales_train_2025_long`.

No values were altered.

## Business context

The data comes from a manufacturer of medicinal products for the hospital segment, with a catalogue of 250 products. Sales planning relies on manual calculations: the annual financial plan is prepared by experts and is not systematically compared with actual sales. At the same time, the company has to control storage costs, avoid stockouts, and prevent waste from products that exceed their shelf life.

This project answers two business questions with SQL:
- **Budget vs Actual:** how far do actual sales deviate from the financial plan, by product and by year?
- **Inventory Risk:** which products are at risk of stockout or expiry, considering lead time, safety stock, shelf life and storage cost?

## Tech stack

- **Database:** PostgreSQL
- **SQL editor:** VS Code
- **Data cleaning:** Python (pandas), Google Colab
- **Charts:** Excel, Claude (AI-assisted)
- **Version control:** GitHub
---

## Project structure

| Folder | Contents |
|---|---|
| [`data_cleaning/`](./data_cleaning/README.md) | Python/Colab notebooks that transform the raw Kaggle CSVs into the clean, modeled dataset. Documents the star-schema design decisions and issues found and fixed during cleaning. |
| [`data/clean/`](./data/clean) | Final cleaned CSV files, ready to load into a database. |
| [`sql_analysis/budget_vs_actual/`](./sql_analysis/budget_vs_actual/README.md) | Comparison between planned budget and actual sales, by product, year, and price tier — investigates why the PLN gap changes even when the unit gap stays similar. |
| [`sql_analysis/inventory_risk/`](./sql_analysis/inventory_risk/README.md) | Stockout risk, lead time vs. safety stock configuration issues, shelf life / expiration risk, and related storage costs. |
| [`charts/`](./charts) | Supporting charts referenced in the analysis READMEs. |

---

## Highlights

- **Data modeling:** raw wide-format CSVs (with duplicated attributes across tables) redesigned into a star schema — one dimension table (`products_parameters`) and three fact tables (`financial_plan`, `sales`, `inventory`), with an explicit normalization rationale documented in `data_cleaning/README.md`.
- **Budget vs Actual:** a similar unit gap between 2023 and 2024 hides an 11% difference in PLN — traced to a mix-shift between high- and low-price products, confirmed at the price-tier level, then re-tested against 2025 data.
- **Inventory Risk:** 100% of "latent risk" product-months (adequate safety stock, but insufficient lead time coverage) share one deterministic cause — `lead_time_months > safety_stock_months` — pointing to a systematic parameter configuration issue rather than demand variability.

See each linked README for full methodology, SQL queries, and detailed findings.
