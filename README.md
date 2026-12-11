# Vendor Performance Dashboard

A Power BI dashboard built on top of my [vendor performance data warehouse](https://github.com/DhanushRathnashekar/vendor-performance-warehouse). It answers: which vendors do we spend the most with, how fast do they deliver, how fast do we pay them, and which ones deserve a closer look?

*Completed as an assigned analysis task during my volunteer Supply Chain Analyst role at Community Dreams Foundation (Oct 2025 – Oct 2026).*

![Dashboard](dashboard.png)

## What it shows

- **Four headline cards:** total spend ($321.90M), average days to pay (35.47), average lead time (7.62 days) and freight as a share of invoices (0.51%).
- **Top 10 vendors by spend:** Diageo leads at about $51M, roughly 16% of all spend.
- **Monthly spend trend** across 2016.
- **Spend vs lead time scatter plot:** vendors with at least 10,000 purchase lines, with a line at the 7.6-day average.
- **Vendor table with a Watch flag:** a vendor is flagged when spend is over $5M and average lead time is over 7.6 days. Eight vendors are flagged, about $108.7M or 34% of spend. This matches the supplier risk SQL query in the warehouse repo.
- **Vendor slicer** that filters every visual on the page.

## How it was built

1. Built a star-schema warehouse in SQLite (`vendor-performance-warehouse`).
2. `export_for_powerbi.py` summarises the data by vendor and month into three small CSV files. It exports totals rather than averages, so Power BI can calculate true weighted averages.
3. In Power BI, `dim_vendor` connects to both monthly tables with one-to-many relationships.
4. Measures (DAX): Total Spend, Avg Lead Days, Avg Days to Pay, Freight % of Invoices, Purchase Lines, Watch List.
5. Checked the dashboard against the SQL results: total spend, Diageo, Ultra Beverage (8.41 days) and Martignetti (37.15 days to pay) all match.

## Files

- `vendor-performance-dashboard.pbix`: the Power BI report
- `dashboard.png`: screenshot of the report
- `data/`: the three CSV files the report loads