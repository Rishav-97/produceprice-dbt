# ProducePrice Intelligence | dbt + DuckDB + Power BI

End-to-end analytics project that turns messy raw produce market data into clean, trusted models for pricing decisions.

Produce prices change daily by region, weather, and supplier reliability. This project builds a reproducible dbt pipeline that cleans raw CSVs, applies business logic, and produces one analytics-ready mart table for a Power BI dashboard.


## Business Problem

- Wholesale prices were in mixed currencies (GBP / USD) - not comparable
- Supplier delivery was not measured - no visibility on fulfilment
- Weather impact on prices was not linked to growing regions
- No single source of truth for reporting

## Solution

Raw CSVs to DuckDB to dbt (Staging to Marts) to Power BI

Key Business Logic:
1. Currency Normalization: All GBP prices converted to USD (rate: 1.27) for apples-to-apples comparison
2. Supplier Fulfilment Rate: delivered_qty / contracted_qty _ 100 to score supplier reliability
3. Price Index: Average price by produce_name + country for trend analysis

## Project Structure

- produceprice-dbt /
- models /
- staging / stg_market_prices.sql - Cleaned prices + USD conversion
- staging / stg_suppliers.sql - Fulfilment rate calculation
- staging / stg_weather.sql - Cleaned weather by region
- marts / fct_market_price_index.sql - Final fact for Power BI
- dbt_project.yml
- profiles.yml
- README.md

## Data Sources

- raw_market_prices: Daily wholesale prices - transaction_date, country, produce_name, wholesale_price, currency
- raw_suppliers: Supplier contracts and deliveries - supplier_name, growing_region, contracted_quantity_kg, delivered_quantity_kg
- raw_weather: Daily weather by region - weather_date, growing_region, rainfall_mm, temperature_celsius

## Models

- [stg_market_prices](models/staging/stg_market_prices.sql) (View) - Standardized prices, USD conversion
- [stg_suppliers](models/staging/stg_suppliers.sql) (View) - Supplier performance, fulfilment %
- [stg_weather](models/staging/stg_weather.sql) (View) - Clean weather data
- [fct_market_price_index](models/marts/fct_market_price_index.sql) (View) - Final mart: avg_price_usd by produce and country

## How to Run

Step 1 - Setup: pip install dbt-duckdb

Step 2 - Run dbt: dbt run --profiles-dir . --project-dir .

Step 3 - Check Results: Open produceprice.duckdb and run SELECT _ FROM main.fct_market_price_index

## Power BI Dashboard

Exported mart tables as CSV and built dashboard with:
- KPI Cards: Avg Price (USD), Total Records, Avg Fulfilment %
- Bar Chart: Avg Price by Produce
- Line Chart: Price Trend over Time
- Bar Chart: Price by Country (UK vs US)
- Slicers: Produce, Country, Region

## Key Insights (Sample)

- Berries are the most expensive produce in both UK and US
- UK prices are consistently higher than US for Avocado and Berries
- Lettuce shows lowest price volatility across regions

Note: Insights are based on sample data used for this portfolio project.

## Future Improvements

- Add dbt tests (not_null, unique, accepted_values)
- Add sources.yml with freshness checks
- Add incremental model for daily price loads
- Automate pipeline with GitHub Actions
- Add weather-to-price correlation analysis

## Tech Stack

- Transformation: dbt
- Database: DuckDB
- Development: Google Colab, Python
- Visualization: Power BI
- Version Control: Git / GitHub

## Author

Rishav Kumar - Data Analyst
GitHub: https://github.com/Rishav-97/produceprice-dbt
