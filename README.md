# Alpha Stores Sales Analytics

A Power BI analysis of Alpha Stores' sales, profit, and returns data, exploring performance across products, regions, states, and customer segments to surface data-driven business recommendations.

## Overview

Alpha Stores sells Office Supplies, Technology, and Furniture across the US. This project analyzes four years of transactional data (2014-2017) to understand what's driving sales and profit, where performance is weak, and what actions the business should take.

## Method

- Data cleaned and modeled from the Alpha Stores dataset in Power BI
- Interactive dashboards built across product, regional, state, and customer segment dimensions
- Returns data linked to orders (via Order ID) to analyze return trends
- DAX measures used for profit rate, return rate, and year-over-year comparisons

## Key Findings

- **Technology** is the top-performing category by both sales (~$840K) and profit (~$150K, 17.4% profit rate), while **Furniture** has the weakest profit rate (2.49%) due to heavy discounting
- **West** and **East** are the strongest regions; **South** consistently underperforms
- **California, New York, and Texas** are the top revenue-generating states, mirroring major US economic hubs
- The **Consumer** segment drives the most sales and profit across all product categories and years
- Sales volume is led by low-cost, high-frequency items (e.g. Staples), while top revenue comes from higher-value Technology products (e.g. Canon imageCLASS copier)
- **Technology** products have the highest return rates, while **Office Supplies** has the highest return volume

## Files

- `data/Alpha Stores Data Set.xlsx` - the source sales, order, and returns dataset
- `powerbi/Assignment.pbix` - the interactive Power BI dashboard (open in Power BI Desktop)

## Tools

Power BI (DAX measures, interactive filtering, dashboards) · Excel

## Author

Leena Sravya Sree Perla
