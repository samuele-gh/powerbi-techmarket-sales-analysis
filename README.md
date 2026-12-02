# TechMarket Sales & Returns Analysis (2014)

Interactive sales performance report built with **Microsoft Power BI**, using multiple data sources to analyze revenue, units sold, geographic and store performance, and the financial impact of product returns.

## Tools

- **Power BI Desktop** — interactive reports, KPI cards, maps, treemaps, and bookmarks
- **Power Query** — data import, cleaning, transformation, and query merges
- **DAX** — measures for sales, units sold, average discount, returned value, and net sales
- **Excel & CSV** — source datasets

## Project Overview

This project analyzes **TechMarket S.p.A. sales data from 2014**. Monthly transaction files were combined with product, store, and geographic data to build a Power BI report that explores business performance from different perspectives.

The report contains six pages:

1. **Overview** — navigation across the report.
2. **Monthly Sales** — monthly revenue trends and total annual sales.
3. **Units Sold by City** — geographic distribution of sales volumes using a map and summary table.
4. **Product Details** — product exploration, sales by city and geographic area, KPIs, and bookmark-based navigation.
5. **Store Performance** — sales comparison across stores, with supporting KPI cards.
6. **Returns Deep Dive (Jan–Feb)** — a focused analysis of gross sales, returned value, and net sales. This page addresses a **specific requirement in the original project brief, framed as a client request**: to calculate sales excluding returns for January and February.

## Data Preparation & Modeling

- Combined monthly sales files for January–December 2014 and separate returns files for January–February.
- Cleaned and standardized source data in **Power Query**, including data types, text fields, and unnecessary columns.
- Merged transaction data with product information and used supporting store and geographic datasets.
- Built DAX measures to summarize key business metrics, including sales, units sold, discounts, returns, and net sales.
- Added interactive navigation and bookmarks to explore geographic performance.

The source files and several internal field names were originally in Italian. The portfolio-facing report was presented in English while preserving the original underlying data and transformations.

## Key Findings

- **Annual sales:** approximately **€70.43 million** in 2014.
- **Units sold:** **349,384** across the dataset.
- **Average discount:** approximately **11.81%**.
- **Highest-sales month:** **December** (approximately **€10.50 million**).
- **Lowest-sales month:** **August** (approximately **€2.35 million**).
- **Returns, January–February only:** **€518,168** in returned value against approximately **€14.54 million** in gross sales, giving approximately **€14.02 million** in net sales.
- Returned value represented approximately **3.56%** of gross sales over January–February; **February accounted for approximately 98.5%** of returned value in this two-month period.

These are descriptive results from the provided exercise data, not evidence of why particular patterns occurred.

## Report Preview

### Monthly Sales

![Monthly Sales dashboard](screenshots/monthly-sales.png)

### Product Details & Geographic Analysis

![Product Details dashboard](screenshots/product-details.png)

### Sales & Returns Deep Dive

![Sales and Returns dashboard](screenshots/returns-analysis.png)

Additional views: [Units Sold by City](screenshots/units-sold-by-city.png) · [Store Performance](screenshots/store-performance.png)

## How to Explore

1. Download the `.pbix` file from this repository.
2. Open it using **Power BI Desktop**.
3. Navigate between report pages and explore the visuals, filters, and bookmarks.

The report was built from local Excel and CSV files. **Refreshing the queries may require reconnecting the original source paths** in Power BI Desktop. Existing report visuals can be explored using the data saved in the `.pbix`, where available.

## Limitations

- The dataset represents **2014**, and the analysis is an educational case study rather than a view of current business performance.
- **Returns data is available only for January and February.** Net sales and return-related findings must not be extrapolated to the full year.
- The report shows observed patterns and comparisons; it does not establish causal explanations.

## Data Sources

The project uses the course-provided sales, returns, products, stores, and Italian geographic datasets.
