# SuperStore Sales Analysis | Power BI

## Project Overview

This project analyzes SuperStore sales data from January 2019 to December 2020 using Microsoft Power BI and Microsoft Excel. The objective is to understand sales performance, profitability, customer segments, product categories, regional trends, payment methods, and shipping performance.

The analysis is intended to turn transaction-level sales data into business insights that can support better decisions.

## Tools & Technologies

- Microsoft Power BI
- Microsoft Excel
- DAX
- Data Visualization
- Business Intelligence

## Dataset Overview

- **Source file:** `SuperStore Sales DataSet.xlsx`
- **Records:** 5,901
- **Columns:** 23 source columns
- **Date range:** January 1, 2019 – December 31, 2020
- **Unique orders:** 3,003
- **Unique customers:** 773

The dataset contains order dates, shipping details, customer segments, locations, product categories, sales, quantity, profit, returns, and payment modes.

## Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Sales | $1,565,804.32 |
| Total Profit | $175,262.11 |
| Total Quantity Sold | 22,317 |
| Unique Orders | 3,003 |
| Unique Customers | 773 |
| Overall Profit Margin | 11.19% |
| Average Delivery Time | 3.93 days |

*Profit margin is calculated as Total Profit / Total Sales. Average delivery time is calculated from Ship Date minus Order Date across the 5,901 dataset rows.*

## Key Business Insights

### 1. Overall Sales and Profitability

The dataset records approximately **$1.57M in sales** and **$175.26K in profit**, resulting in an overall profit margin of **11.19%**.

**Business takeaway:** The business is profitable overall. However, category and product-level profitability should be reviewed to identify where margins can be improved.

### 2. Category Performance

| Category | Sales | Profit |
|---|---:|---:|
| Office Supplies | $643,707.69 | $74,797.25 |
| Technology | $470,587.99 | $90,458.25 |
| Furniture | $451,508.65 | $10,006.61 |

Office Supplies generated the highest sales, while Technology generated the highest profit. Furniture generated substantial sales but comparatively low profit.

**Business takeaway:** Review Furniture pricing, discounts, and costs. Technology is an important profit contributor and its successful product lines can be studied.

### 3. Sub-Category Profitability

- **Copiers** generated approximately **$42.77K profit**, the highest among the listed sub-categories.
- **Tables** recorded a loss of approximately **$11.09K**.
- **Supplies** recorded a loss of approximately **$1.65K**.
- **Bookcases** recorded a small loss of approximately **$342.89**.

**Business takeaway:** Investigate Tables and Supplies for discounting, pricing, and cost issues. Study the factors behind Copiers' stronger profitability before making expansion decisions.

### 4. Regional Performance

| Region | Sales | Profit |
|---|---:|---:|
| West | $522,441.05 | $67,859.96 |
| East | $450,234.67 | $53,400.42 |
| Central | $341,007.52 | $27,450.01 |
| South | $252,121.08 | $26,551.72 |

West led both sales and profit. South recorded the lowest sales, while Central had a relatively low profit compared with its sales.

**Business takeaway:** Study the product mix and sales practices in the West region. Review regional product mix, pricing, and discounting in Central and South to identify improvement opportunities.

### 5. Year-over-Year Performance

| Year | Sales | Profit |
|---|---:|---:|
| 2019 | $564,679.54 | $81,823.44 |
| 2020 | $1,001,124.79 | $93,438.66 |

Compared with 2019, sales increased by approximately **77.3%** in 2020, while profit increased by approximately **14.2%**.

**Business takeaway:** Profit did not grow at the same pace as sales. The business should investigate changes in discounting, costs, and product mix to understand the gap.

### 6. Customer Segment Analysis

| Segment | Sales |
|---|---:|
| Consumer | $753,002.13 |
| Corporate | $509,743.13 |
| Home Office | $303,059.07 |

Consumer was the largest segment, contributing approximately **48.1%** of total sales.

**Business takeaway:** Maintain the Consumer segment's performance while evaluating opportunities to grow Corporate and Home Office sales.

### 7. Payment Mode Analysis

| Payment Mode | Sales |
|---|---:|
| COD | $667,417.75 |
| Online | $553,993.46 |
| Cards | $344,393.11 |

COD contributed approximately **42.6%** of total sales, followed by Online at **35.4%** and Cards at **22.0%**.

**Business takeaway:** COD is the leading payment mode in this dataset. The business can evaluate customer preferences and ways to improve the online payment experience.

### 8. Shipping Performance

Standard Class generated the highest sales at approximately **$912.40K**. Average delivery time by shipping mode was:

| Ship Mode | Average Delivery Time |
|---|---:|
| Standard Class | 5.05 days |
| Second Class | 3.22 days |
| First Class | 2.14 days |
| Same Day | 0.05 days |

**Business takeaway:** Standard Class is the dominant shipping mode by sales. Compare shipping cost and customer experience across modes before changing the shipping mix.

### 9. Monthly Sales Trend

**December 2020** recorded the highest monthly sales in the dataset at approximately **$166.19K**. November 2020 was the second-highest month at approximately **$130.96K**.

**Business takeaway:** Review the drivers behind the strong sales in late 2020, such as product mix and seasonal demand, before using the pattern for inventory planning.

## Business Recommendations

1. Review pricing, discounting, and costs for loss-making sub-categories, especially Tables and Supplies.
2. Investigate why sales growth was much faster than profit growth in 2020.
3. Study the product mix and practices contributing to West region performance.
4. Evaluate opportunities to improve profitability in Furniture and Central region.
5. Use monthly sales trends to support demand and inventory planning.
6. Review shipping cost and delivery performance together when evaluating shipping options.

## Repository Structure

```text
SuperStore-Sales-Analysis/
│
├── Dataset/
│   └── SuperStore Sales DataSet.xlsx
│
├── PowerBI-Dashboard/
│   ├── ecommerce sales dashboards.pbix
│   └── Screenshots/
│       ├── dashboard-page-1.png
│       └── dashboard-page-2.png
│
└── README.md
```

*Update the screenshot filenames and folder structure if your uploaded files use different names.*

## Project Objective

The objective of this project is to demonstrate how Power BI can be used to analyze sales data, track key performance indicators, identify profitability issues, and communicate actionable business insights through interactive dashboards.

---

**Note:** The figures and insights above are calculated from the supplied Excel dataset. Dashboard page names and visual-specific descriptions have intentionally not been assumed.
