# HomeNest Furniture — Retail BI Dashboard

A full Business Intelligence solution for a fictional luxury furniture retail chain operating across physical stores and an online channel in the US — built as a final project for a Business Intelligence course.

---

## Business Challenge

HomeNest Furniture is experiencing a profitability decline in 2025 despite stable overall sales. The analysis investigates whether the drop stems from rising returns in specific categories, performance gaps between online and physical channels, or profitability differences across branches.

---

## Data Model

Star-schema design with 6 related tables:

| Table | Description |
|---|---|
| `Orders` | Order header: date, branch, channel, payment method |
| `OrderDetails` | Line items: quantity, unit price, sales, profit, discount |
| `Products` | Product catalog with category linkage |
| `Categories` | Furniture category list (Bookcases, Bedding, Dining Room, etc.) |
| `Branches` | Physical store locations across US cities |
| `Returns` | Return records: refund amount, return reason, channel |

**Data period:** 2024–2025 (Orders_2024 + Orders_2025 appended via Power Query)

---

## Tools & Stack

| Layer | Technology |
|---|---|
| Data modeling & ETL | Power Query (Append, Merge, type fixes, custom columns) |
| DAX measures | Power BI Desktop |
| Visualizations | Power BI (8 analytical reports) |
| Advanced analysis | Excel — Goal Seek, sensitivity tables, VBA |

---

## Power Query Transformations

- **Append:** Orders_2024 + Orders_2025 → unified `Orders` table
- **Merge:** Categories into Products (CategoryName lookup)
- **Data fixes:** NYC → New York City normalization; Online orders payment mode correction (Cash → Online); date column type conversion
- **Custom column:** `OrderValueLevel` — classifies orders as High / Medium / Low by sales value
- **Discount fix:** `Discount_Corrected` column — divides raw integer discounts by 100, fills nulls with 0

---

## Analytical Reports (Power BI)

1. **Top 10 branches by order volume** — with gradient color encoding and channel filter (Store only)
2. **Online vs. store performance** — sales and profit comparison by channel
3. **Branch profitability + YoY trend** — Profit Margin %, Profit YoY measure
4. **Category sales vs. profit** — correlation between revenue and profit contribution
5. **Category performance by branch** — cross-analysis of categories across locations
6. **YoY growth by category** — monthly trend with seasonality patterns
7. **Returns analysis** — top return categories, top return products, root cause breakdown
8. **Operational recommendations** — data-driven action plan to reduce return costs

---

## Excel Analysis (Advanced)

- **Goal Seek:** Computed the return rate required to reach a $670M post-return revenue target
- **1-variable sensitivity table:** Revenue impact of return rate changes (0%–50%), with conditional formatting (green = safe zone, red = risk zone)
- **2-variable sensitivity table:** Combined effect of total sales level + return rate on net revenue
- **VBA dynamic simulator:** Button-driven tool that lets users input a base sales figure and return rate, then generates a custom sensitivity range — designed for executive-level scenario planning

---

## Project Structure

```
homenest-bi-dashboard/
├── מטלה_גמר.pbix                        # Power BI report file
├── סעיף_2-קובץ_עבודה-שאילתות_וחיבורים.xlsm  # Excel — Power Query connections
├── סעיף_5_-מטלת_גמר_ניתוחים.xlsm        # Excel — sensitivity analysis + Goal Seek
├── סעיף_7-פרוקיט_סיום.xlsm              # Excel — VBA simulator
├── data/
│   ├── Orders_2024.csv
│   ├── Orders_2025.csv
│   ├── OrderDetails.xlsx
│   ├── Products.csv
│   ├── Categories.csv
│   └── Returns.csv
├── תיעוד_עבודה_בינה_עסקית.docx           # Full project documentation (Hebrew)
└── README.md
```

---

## Key Findings

- Online channel generates significantly higher sales but with higher discount levels — profitability per unit is lower than physical stores
- Los Angeles and New York branches show YoY profit decline; Houston shows stable growth
- `Bedding & Home Textiles` has the highest return volume; top return reasons are Damaged and Wrong Item
- Monthly-contract equivalent analysis shows clear correlation between contract length and customer value

---

*Orli Bitau · Business Administration & Information Systems · Kiryat Ono Academic College*
