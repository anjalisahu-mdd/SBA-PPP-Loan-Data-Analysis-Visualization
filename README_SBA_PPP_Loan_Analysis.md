# SBA PPP Loan Data Analysis & Visualization

## Overview

This project analyzes **U.S. Small Business Administration (SBA) Paycheck Protection Program (PPP)** loan data using SQL and prepares an analytical dataset for visualization.

The analysis focuses on lending volume, lenders, industries, geography, borrower demographics, forgiveness, and approval trends over time.

## Objectives

- Summarize overall PPP lending activity.
- Compare approved lending across **2020 and 2021**.
- Identify top originating lenders.
- Analyze funding by NAICS industry sector.
- Examine state-wise lending distribution.
- Explore borrower demographics.
- Analyze loan forgiveness.
- Prepare a Tableau-ready analytical view.

## Workflow

```text
PPP Loan Data
      ↓
NAICS Data Cleaning
      ↓
Industry/Sector Mapping
      ↓
SQL Aggregation & Analysis
      ↓
Lender / Industry / State / Demographic Analysis
      ↓
Time & Forgiveness Analysis
      ↓
Tableau-Ready View
```

## Tools

- **SQL Server / T-SQL**
- **Tableau** (data visualization preparation)
- **NAICS industry classification data**

## Key SQL Analysis

### Overall Lending
Calculated:
- Number of approved loans
- Total approved amount
- Average loan size
- Number of originating lenders

The analysis includes separate summaries for 2020 and 2021.

### Lender Analysis
Identified leading originating lenders using:
- Loan count
- Total approved amount
- Average loan size

### Industry Analysis
Mapped PPP records to **NAICS sectors** and analyzed:
- Loans by sector
- Net dollars by sector
- Percentage of lending by sector

### Geographic Analysis
Analyzed PPP lending by **borrower state**, including loan counts and approved amounts.

### Demographic Analysis
Examined lending patterns by:
- Race
- Gender
- Ethnicity
- Veteran status

### Forgiveness Analysis
Analyzed loan forgiveness amounts alongside approved lending.

### Time Analysis
Grouped lending by:
- Approval year
- Approval month
- Processing method

to identify periods with higher lending activity.

## Data Preparation

The NAICS cleaning process extracts sector lookup codes and sector names from industry descriptions and adds mappings for sectors such as:

- Manufacturing
- Retail Trade
- Transportation and Warehousing

## Tableau Preparation

The project creates a SQL view named:

```sql
ppp_main
```

The view aggregates analytical fields including:

- Sector
- Approval year/month
- Originating lender
- Borrower state
- Race
- Gender
- Ethnicity
- Number of approved loans
- Current approved amount
- Average loan size
- Amount forgiven
- Initial approved amount

This view can be used as a source for Tableau dashboards.

## Skills Demonstrated

**SQL:** JOINs, CTEs, GROUP BY, aggregations, CASE logic, window functions, views

**Analytics:** KPI calculation, trend analysis, segmentation, demographic analysis

**BI:** Tableau-ready data modeling and visualization preparation

## Repository Structure

```text
SBA-PPP-Loan-Analysis/
│
├── README.md
├── sql/
│   ├── Cleaning_Data_with_SQL_Part1.sql
│   ├── Exploring_Data_SQL_Part1.sql
│   └── Visualizing_Data_with_Tableau.sql
└── data/
    └── README.md
```

## Notes

The repository should contain only datasets that you are legally permitted to redistribute. If the original dataset is not included, provide instructions for obtaining it instead.

---

## Resume Description

**SBA PPP Loan Data Analysis & Visualization**

- **Analyzed PPP lending data using SQL** to identify trends across lenders, industries, states, demographics, and loan forgiveness.
- Built **NAICS sector mappings and Tableau-ready SQL views** using joins, CTEs, aggregations, and window functions.
