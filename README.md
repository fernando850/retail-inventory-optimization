# Retail Inventory Optimization

## Project Overview

This project develops a store-level inventory optimization model using historical retail sales and inventory data. Its objective is to support replenishment decisions, prioritize SKUs and recommend maximum stock levels based on demand patterns and inventory policies.

## Tools & Technologies

- Microsoft Excel
- Power Query
- Pivot Tables
- Advanced Excel Formulas

## Dataset

- 284,755 inventory records
- 125,751 sales records
- 2,326 unique products
- 40 retail stores
- 30 suppliers

The replenishment model focuses on store STR-1006, using sales data from August 2025 to March 2026.

## Methodology

1. **Data Quality Assessment:** Evaluated composite keys, duplicate records, missing values, inventory period gaps and overlaps.
2. **Sales Aggregation:** Consolidated historical sales into monthly SKU-level demand.
3. **ABC Classification:** Segmented products based on their contribution to cost of goods sold (COGS).
4. **Demand Estimation:** Combined recent and historical sales averages to estimate expected daily demand.
5. **Inventory Optimization:** Calculated recommended maximum stock levels using class-specific replenishment policies.
6. **Executive Dashboard:** Presented SKU classifications, key metrics and stock-level recommendations.

## Inventory Policy

| Class | Lead Time | Review Interval | Safety Stock Coverage |
|-------|-----------|-----------------|-----------------------|
| A     | 7 days    | 7 days          | 14 days               |
| B     | 7 days    | 14 days         | 7 days                |
| C     | 7 days    | 28 days         | 3 days                |

## Key Findings

- **8,607** gaps and zero overlapping inventory periods identified.
- **1,605** SKUs analyzed at the selected store.
- Maximum stock recommendations generated for **1,577** SKUs.
- **28** SKUs flagged for further review.
