# SBA-PPP-Loan-Data-Analysis-Visualization
SBA PPP Loan Data Analysis

An exploratory analysis of U.S. Small Business Administration Paycheck Protection Program (PPP) loan records, combining Python notebooks for data preparation and exploratory analysis with SQL scripts for lending summaries and a Tableau-oriented aggregate view.

## Project objective

Explore PPP loan activity by approval year and month, processing method, lender, industry sector, borrower state, borrower demographics, loan status, approval amount, and forgiveness amount. The repository includes Python EDA as well as SQL queries that calculate grouped summaries and prepare an aggregated view for downstream visualization.

## Repository contents

| File | Purpose |
|---|---|
| `SSB PPP PROJECT/Cleaning Data with Python.ipynb` | Loads SBA size-standards data, derives NAICS lookup codes and sector labels, adds a few sector mappings, and exports cleaned lookup CSVs. |
| `SSB PPP PROJECT/Exploring Data with Python (EDA).ipynb` | Loads the PPP CSV, filters records with a borrower name, derives approval and forgiveness year/month fields, and explores categorical and numerical fields with plots and summaries. |
| `SSB PPP PROJECT/Cleaning_Data_with_SQL_Part1.sql` | Builds a SQL Server lookup table from NAICS industry descriptions and adds/fixes selected sector mappings. |
| `SSB PPP PROJECT/Exploring_Data_SQL_Part1.sql` | Queries overall and annual lending, lenders, sectors, states, demographics, forgiveness, and monthly lending by processing method. |
| `SSB PPP PROJECT/Visualizing_Data_with_Tableau.sql` | Defines the `ppp_main` SQL view, aggregating loan and forgiveness metrics by sector, approval year/month, lender, state, race, gender, and ethnicity. |
| `SSB PPP PROJECT.ZIP.zip` | Archive containing the files listed above. |

## Data

The EDA notebook references a file named `public_up_to_150k_12_220102.csv`. Its saved notebook output reports **601,263 rows and 53 columns** before filtering out records with a missing `BorrowerName`; the resulting frame has **601,254 rows**. The filename indicates a public PPP extract, but the CSV itself is not included in this repository, so the analysis cannot be reproduced from the repository alone.

The NAICS-cleaning notebook references the SBA workbook `SBA Table of Size Standards_Effective Aug 19, 2019.xlsx`, also absent from the repository. SQL scripts expect source tables named `sba_public_data`, `sba_industry_standards`, and the derived `sba_naics_sector_codes_description` in a SQL Server database. Those source tables are not included.

The Python and SQL workflows appear to use different source-data paths: the notebook reads a file whose name specifies records up to $150,000, while SQL refers to a general `sba_public_data` table. The repository does not document whether those sources contain the same population.

## Tools and methods

- **Python:** pandas, NumPy, Matplotlib, and Seaborn in Jupyter notebooks.
- **SQL:** T-SQL written for SQL Server/SSMS, including joins, grouping and aggregation, CTEs, conditional logic, window functions, and a view.
- **Visualization:** The EDA notebook contains count plots, box plots, a loan-amount distribution plot, a forgiveness-versus-approval scatter plot, and a correlation heatmap. The SQL view is structured for use as a Tableau data source; no Tableau workbook or dashboard is included.

## Workflow

1. Load the SBA size-standards workbook and parse NAICS descriptions to derive lookup codes and sector names.
2. Clean selected sector labels and add mappings for manufacturing, retail trade, and transportation and warehousing.
3. Load the PPP public CSV in Python, inspect the data and nulls, filter rows without a borrower name, and derive approval and forgiveness year/month fields.
4. Explore loan records by processing method, state, status, ethnicity, business type, race, loan amount, and forgiveness amount.
5. Run SQL summaries for lending totals, lender rankings, sector and state breakdowns, borrower demographics, forgiveness, and approval timing.
6. Create the `ppp_main` SQL view to aggregate loan and forgiveness metrics for downstream Tableau visualization.

## Findings supported by saved notebook content

- The saved EDA output reports **601,263 records across 53 columns** in the loaded CSV and **601,254 records** after the borrower-name filter.
- The notebook calculates a skewness of **1.938848** and kurtosis of **3.699537** for `CurrentApprovalAmount` after filtering. This supports a positively skewed loan-amount distribution in that notebook’s dataset; it does not establish broader population conclusions.
- The notebook includes exploratory plots and crosstabs for processing method, borrower state, loan status, ethnicity, business type, race, approval amount, and forgiveness versus approval amount.
- SQL scripts contain queries for the requested lending segments, but no SQL result tables are included. Therefore, lender rankings, state or industry leaders, year-over-year differences, and forgiveness totals cannot be reported as verified numeric findings from this repository.
- No Tableau dashboard is included. The figures below are saved outputs from the EDA notebook; they are descriptive and do not establish causation.


## Figures

These figures are exported from saved outputs in the EDA notebook. They reflect that notebook's source data and code; the source CSV is not included in this repository.

### Approval amount distribution

![Approval amount distribution](figures/approval-amount-distribution.png)

The notebook plots `CurrentApprovalAmount` in thousands.

### Forgiveness amount versus approval amount

![Forgiveness amount versus approval amount](figures/forgiveness-vs-approval-amount.png)

Descriptive comparison of `ForgivenessAmount` and `CurrentApprovalAmount`; this does not imply causation.

### Loan status by borrower ethnicity

![Loan status by borrower ethnicity](figures/loan-status-by-ethnicity.png)

Loan counts grouped by `Ethnicity` and colored by `LoanStatus` in the notebook.

### Correlation heatmap

![Correlation heatmap](figures/correlation-heatmap.png)

The notebook's correlation matrix across numeric columns. Correlation does not establish causation.

## Running the project

The source data and database setup are not packaged here. To reproduce the workflows, provide the input CSV and SBA size-standards workbook expected by the notebooks, and configure the SQL Server tables referenced by the scripts. The EDA notebook uses the input filenames directly in its code. The SQL scripts also reference the `PortfolioDB` database and its `dbo` tables.

The notebooks use older Seaborn calls, including positional arguments to `countplot` and the deprecated `distplot`; a modern environment may require small compatibility updates before execution.

## Scope and interpretation

This is a descriptive analysis and visualization-preparation project. The repository does not include a predictive model, causal analysis, complete source data, SQL query outputs, or a Tableau workbook. Results should be interpreted as exploratory summaries of the referenced datasets, not as causal or population-wide claims.
