# Blinkit Sales Analysis Dashboard

An interactive **Power BI** dashboard that analyzes Blinkit grocery sales, customer satisfaction, and outlet performance. The report turns raw item-level data into KPIs and visuals that support inventory, assortment, and store-level decisions.

![Blinkit Sales Dashboard](Blinkit-Dashboard.png)

## Project Overview

Blinkit (India's last-minute grocery app) operates a high-volume, SKU-heavy business. This dashboard tracks revenue, ratings, fat-content mix, item categories, and outlet characteristics so stakeholders can see **what sells, where it sells, and how customers rate it**.

The analysis is based on **8,523 grocery items** across multiple outlet types, sizes, and location tiers (2012–2022).

## Key Performance Indicators

| KPI | Value | Description |
| --- | --- | --- |
| **Total Sales** | **$1.20M** | Overall revenue from all items sold |
| **Average Sales** | **$141** | Average revenue per sale |
| **Number of Items** | **8,523** | Total count of items in the dataset |
| **Average Rating** | **3.9 / 5** | Mean customer rating across items |

## Dashboard Features

- **Filter panel** — slice the report by outlet location type, outlet size, and item type
- **Outlet establishment trend** — growth of outlets from 2012 to 2022
- **Fat content analysis** — sales split between Low Fat and Regular products
- **Item type distribution** — category-level sales mix (fruits & vegetables, snacks, and more)
- **Outlet size and location** — performance by store size and Tier 1 / 2 / 3 locations
- **Outlet type comparison** — Super Market vs Grocery Store on sales, item count, average sales, ratings, and visibility

## Insights

1. Overall sales exceed **$1 million**, indicating a healthy revenue base.
2. **Low-fat products** outperform regular-fat items, pointing to health-conscious demand.
3. **Fruits & vegetables** and **snack foods** are the top-selling categories.
4. **Medium-sized outlets in Tier 3 locations** show the strongest profitability.
5. **Supermarkets** drive higher sales volume; **grocery stores** score better on item visibility.

## Repository Contents

| File | Description |
| --- | --- |
| `BlinkIT Grocery Data.xlsx` | Source grocery sales dataset |
| `Blinkit-analysis.pbix` | Power BI report (open in Power BI Desktop) |
| `Blinkit Analysis.pdf` | Exported dashboard / analysis PDF |
| `Blinkit-Dashboard.png` | Dashboard screenshot |

## How to Use

1. Install [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop) (free).
2. Clone this repository:
   ```bash
   git clone https://github.com/tkhatri737-prog/Blinkit-Sales-Analysis-Dashboard.git
   ```
3. Open `Blinkit-analysis.pbix` in Power BI Desktop.
4. If the data source path breaks, reconnect it to `BlinkIT Grocery Data.xlsx` in this folder.
5. Use the filter panel to explore outlet, size, location, and item-type slices.

You can also review `Blinkit Analysis.pdf` or `Blinkit-Dashboard.png` without Power BI.

## Tools Used

- **Microsoft Power BI** — dashboard and DAX measures
- **Microsoft Excel** — source data (`BlinkIT Grocery Data.xlsx`)

## Disclaimer

This project is for **educational and portfolio purposes only**. It is not an official Blinkit report and should not be treated as company financials.

---

Inspired by the public [Blinkit Data Analysis](https://github.com/Tejassrivastava8/Blinkit-Data-Analysis) Power BI project.
