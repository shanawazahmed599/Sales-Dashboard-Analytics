<div align="center">

# Sales Performance Analysis Dashboard

**An end-to-end Power BI solution for sales, profitability and customer satisfaction analytics**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query%20(M)-217346?style=for-the-badge)
![Excel](https://img.shields.io/badge/Excel-1D6F42?style=for-the-badge&logo=microsoftexcel&logoColor=white)

[**Live Dashboard**](https://app.powerbi.com/view?r=eyJrIjoiNTQ0YTllMGItMjUxNi00ZDdiLThmZmUtMGQxNWI4ODdkMGExIiwidCI6IjY3NmQ5MDg1LTQzMjMtNDc2NS1iZTVjLWNjMDdlMTEyMTA5MiJ9) · [**Architecture**](#architecture) · [**DAX**](#dax-engineering) · [**Insights**](#key-insights) · [**Setup**](#getting-started)

<img src="Icons%20%26%20Screenshots/Dashboard.gif" alt="Sales Performance Dashboard demo" width="900">

</div>

---

## Executive Summary

This project turns **15,000 retail transactions (2019–2023)** into an interactive decision-support dashboard, prepared for **Primedsoft Limited**. It covers data preparation, dimensional modelling, time intelligence in DAX and report design.

| Total Sales | Total Profit | Profit Margin | Units Sold | Avg. Satisfaction |
|:---:|:---:|:---:|:---:|:---:|
| **₦76.9M** | **₦23.0M** | **29.9%** | **837,842** | **3.99 / 5** |

> **2023 vs 2022:** Sales −1.1% · Profit −1.0% · Units −1.3%

## Business Objectives

| # | Business question | Metrics |
|---|---|---|
| 1 | Which products drive volume and revenue? | Units, Sales |
| 2 | Which regions lead or lag? | Sales and Profit by Region |
| 3 | Where are margins strongest? | Profit Margin |
| 4 | How satisfied are customers? | Satisfaction Score |
| 5 | Is the business growing? | Year-over-Year Growth |

---

## Architecture

```mermaid
flowchart LR
    subgraph Source
        A[("Excel Workbook")]
    end
    subgraph ETL["Power Query"]
        B["Type casting"] --> C["Column cleanup"] --> D["Calendar generation"]
    end
    subgraph Model["Semantic Model"]
        E["Star-style schema"] --> F["DAX measures"]
    end
    subgraph Delivery
        G["Interactive report"] --> H["Power BI Service"]
    end
    A --> B
    D --> E
    F --> G
```

| Layer | Technology | Responsibility |
|---|---|---|
| Source | Excel | Transactions and subcategory lookup |
| Transformation | Power Query (M) | Data types, `Hour` column, calendar table |
| Model | Power BI | Relationships between fact, dimension and calendar |
| Calculation | DAX | KPIs, time intelligence, correlation |
| Presentation | Power BI report | Cards, matrices, charts, slicers, bookmarks |
| Delivery | Power BI Service | Public web view |

---

## Data Model

```mermaid
erDiagram
    DimensionTable ||--o{ FactTable : "Subcategory"
    CalendarTable ||--o{ FactTable : "Date = DateTime"
    DimensionTable {
        text Subcategory
        text Category
        int Overall_Sales
    }
    FactTable {
        text Category
        text Subcategory
        text Region
        date DateTime
        int Sales
        decimal Profit
        number Units_Sold
        number Customer_Satisfaction
        int Hour
    }
    CalendarTable {
        date Date
        int Year
        int Month
        text Quarter
        text Year_Month
    }
```

<details>
<summary><b>Data dictionary</b></summary>

| Column | Description |
|---|---|
| `Category` / `Subcategory` | Product hierarchy |
| `Region` | North, South, East or West |
| `DateTime` | Transaction date |
| `Sales` | Transaction sales value |
| `Profit` | Transaction profit |
| `Units Sold` | Quantity sold |
| `Customer Satisfaction` | Rating on a 5-point scale |
| `Hour` | Hour of transaction, derived in Power Query |

</details>

---

## Report Design

One page, four bookmark-driven views, with **Year** and **Month** slicers.

| View | Purpose |
|---|---|
| **Units** | Volume by region, category and subcategory |
| **Sales** | Revenue performance |
| **Profit** | Profit, margin and regional profitability |
| **Customer** | Satisfaction and its relationship with sales and profit |

---

## DAX Engineering

Measures are organised into four tables: `Measures_Sales`, `Measures_Profit`, `Measures_Unit` and `Measures_Customers`.

<details>
<summary><b>Rolling 12-month YoY growth</b></summary>

```dax
Gross Sales YoY% Dynamic =
VAR _LatestVisiblePeriod = MAX(CalendarTable[Year-Month])
VAR _CurrentMonthStart =
    CALCULATE(
        MIN(CalendarTable[Date]),
        CalendarTable[Year-Month] = _LatestVisiblePeriod
    )
VAR _Previous =
    CALCULATE(
        [Total Sales],
        REMOVEFILTERS(CalendarTable),
        DATESBETWEEN(
            CalendarTable[Date],
            EOMONTH(_CurrentMonthStart, -24) + 1,
            EOMONTH(_CurrentMonthStart, -12)
        )
    )
VAR _Current =
    CALCULATE(
        [Total Sales],
        REMOVEFILTERS(CalendarTable),
        DATESBETWEEN(
            CalendarTable[Date],
            EOMONTH(_CurrentMonthStart, -12) + 1,
            EOMONTH(_CurrentMonthStart, 0)
        )
    )
RETURN
    IF(_Previous > 0, DIVIDE(_Current - _Previous, _Previous))
```
</details>

<details>
<summary><b>Executive YoY (ignores date slicers)</b></summary>

```dax
Executive YoY% Dynamic =
VAR _LatestYear = CALCULATE(MAX(CalendarTable[Year]), ALL(CalendarTable))
VAR _Current =
    CALCULATE([Total Sales], REMOVEFILTERS(CalendarTable), CalendarTable[Year] = _LatestYear)
VAR _Previous =
    CALCULATE([Total Sales], REMOVEFILTERS(CalendarTable), CalendarTable[Year] = _LatestYear - 1)
RETURN
    IF(NOT ISBLANK(_Current), DIVIDE(_Current - _Previous, _Previous))
```
</details>

<details>
<summary><b>Satisfaction vs. Sales correlation</b></summary>

```dax
Satisfaction vs. Sales Correlation =
VAR SalesStd = STDEV.P(FactTable[Sales])
VAR SatStd = STDEV.P(FactTable[Customer Satisfaction])
VAR SalesMean = AVERAGE(FactTable[Sales])
VAR SatMean = AVERAGE(FactTable[Customer Satisfaction])
RETURN
    DIVIDE(
        SUMX(
            FactTable,
            (FactTable[Sales] - SalesMean) * (FactTable[Customer Satisfaction] - SatMean)
        ),
        COUNTROWS(FactTable) * SalesStd * SatStd
    )
```
</details>

---

## Key Insights

### Regional performance

| Rank | Region | Sales | Profit | Units | Satisfaction |
|:---:|---|---:|---:|---:|---:|
| 1 | South | ₦19.76M | ₦5.92M | 216,670 | 4.00 |
| 2 | East | ₦19.36M | ₦5.82M | 210,965 | 4.01 |
| 3 | West | ₦19.09M | ₦5.68M | 208,338 | 4.00 |
| 4 | North | ₦18.67M | ₦5.60M | 201,869 | 3.97 |

### Product performance

- **Sports & Outdoors** leads categories with ₦15.7M sales and ₦4.7M profit.
- **Accessories** is the top subcategory name (₦6.3M across two categories).
- **Clothing** has the highest margin (30.6%); **Shoes** the lowest (29.2%).

### Recommendations

1. Investigate North, which trails on sales and satisfaction by a small margin.
2. Protect stock availability for top-selling subcategories.
3. Test product bundles to raise profit per transaction.
4. Analyse the 2022–2023 decline month by month.

---

## Engineering Standards

| Area | Practice |
|---|---|
| Modelling | Dedicated calendar and measure tables |
| DAX | `VAR` for readability, `DIVIDE()` for safe division |
| UX | Bookmarks to reduce clutter, consistent KPI cards |
| Data quality | 85 zero-sales records (0.57%) identified for review |

## Roadmap

- [ ] Parameterise the data source path
- [ ] Use a `Category + Subcategory` composite key
- [ ] Correct table YoY growth when no year is selected
- [ ] Disable Auto date/time
- [ ] Configure scheduled refresh and row-level security

---

## Getting Started

**Prerequisite:** Power BI Desktop

```bash
git clone https://github.com/<your-username>/Power-BI-Mastery-Dynamic-Dashboards-Advanced-DAX.git
```

1. Open `Sales_Performance_Analysis_dashboard1.pbix`.
2. Go to **Transform data → Data source settings → Change Source**.
3. Select your copy of `Retail_Dataset.xlsx`.
4. Click **Refresh**.

## Repository Structure

```text
├── Data/                  Retail_Dataset.xlsx
├── PowerBI/               Sales_Performance_Analysis_dashboard1.pbix
├── DAX/                   MoM_YoY_Measures.zip (reference templates)
├── Reports/               Sales_Performance_Analysis_Report.docx
├── Icons & Screenshots/   Dashboard.gif
└── README.md
```

---

<div align="center">

**Connect**

[LinkedIn](https://www.linkedin.com/in/shanawazahmed599/) · [Portfolio](https://portfolio-self-omega-fyy4tm25dn.vercel.app/) · shanawazahmed599@gmail.com

If this project helped you, consider giving it a ⭐

</div>
