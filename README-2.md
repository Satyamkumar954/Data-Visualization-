# Project 4: Data Visualization — Boardroom-Ready Insights
**DecodeLabs Data Analytics Internship (Batch 2026)**

## Overview
This project applies the "Choose with Purpose → Edit with Precision → Tell a Story" framework to a 2025 Indian retail sales dataset, turning raw numbers into decision-ready visuals for a non-technical audience.

## Dataset
`sales_visualization_dataset.csv` — 240 rows, simulated FY2025 sales.
| Column | Description |
|---|---|
| Date | Month (2025-01 to 2025-12) |
| Region | North / South / East / West / Central |
| Category | Electronics / Apparel / Home & Kitchen / Groceries |
| Customer_Segment | Retail / Wholesale / Online |
| Sales_Amount | Monthly sales value (₹) |
| Units_Sold | Units sold |
| Profit | Monthly profit (₹) |

## Charts & Principles Applied
1. **Sales by Region** — horizontal bar, zero-baseline axis, direct labels, no legend.
2. **Monthly Trend** — line chart, muted context color + single spotlight highlight on the festive peak.
3. **Category Composition by Quarter** — stacked bar instead of a cluttered pie (strict no-pie rule respected).
4. **Sales vs. Profit Margin** — scatter plot revealing that top-line sales and margin don't always align.

Every chart uses an **action title** (states the conclusion, not the topic), minimizes chartjunk, and maximizes data-ink ratio per Tufte's principles from the brief.

## Data Story (SCR Framework)
- **Situation:** Steady 2025 growth, led by West region and Electronics category.
- **Complication:** Sales volume and profit margin don't move together; festive demand is concentrated in a narrow window.
- **Resolution:** Shift promotional spend toward high-margin combinations and front-load festive-season inventory by September.

## Files
- `project4_data_visualization.ipynb` — full analysis and chart code
- `sales_visualization_dataset.csv` — dataset
- `charts/` — exported PNG charts

## Tools
Python, Pandas, NumPy, Matplotlib
