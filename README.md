# World Bank Loan Portfolio & Disbursement Analytics

**Project by:** Ajay\
**Project started:** December 2026\
**Project type:** Data Analysis & Business Intelligence\
**Tool:** Microsoft Power BI

## Project Overview

This project analyzes World Bank loan-related data with the aim of
understanding loan approvals, disbursements, repayments, cancellations,
and regional distribution. The data is prepared and explored to build an
interactive Power BI dashboard that presents key information in a clear
and understandable way.

## Objectives

-   Analyze World Bank loan records and financial amounts.
-   Understand approved, disbursed, undisbursed, repaid, and cancelled
    loan amounts.
-   Explore loan distribution across regions and projects.
-   Identify useful patterns and potential areas of concern.
-   Present the analysis through an interactive, multi-page dashboard.

## Tools & Technologies

-   **Microsoft Power BI** -- data modeling, DAX measures, and dashboard
    development.
-   **Power Query** -- data cleaning and transformation.
-   **DAX** -- calculations and analytical measures.
-   **Microsoft Excel** -- dataset inspection and preparation.
-   **MySQL** -- optional data storage and SQL practice, where
    applicable.

## Dataset

The project uses World Bank loan-related data. The working project
contains multiple related tables (8 tables in the current model).

The dataset includes fields relating to loan identifiers, project names,
regions, loan types, fiscal/calendar years, approved principal,
disbursement, undisbursed balances, repayments, and cancellations.

> Note: The original dataset should be obtained from its source. It is
> not included in this repository unless separately added.

## Data Preparation

The following preparation activities were carried out or considered
during the project:

1.  Imported the source tables into Power BI.
2.  Reviewed column names and data types.
3.  Renamed fields where clearer business-friendly names were needed.
4.  Checked missing, blank, zero, and duplicate values.
5.  Reviewed loan identifiers and key columns before creating
    relationships.
6.  Created an index-based identifier where a suitable unique key was
    required.
7.  Built relationships between the relevant tables in Model view.
8.  Created DAX measures for dashboard calculations.

**Important:** Zero and blank values should not automatically be treated
as the same. A zero can represent an actual numeric value, while a blank
may indicate missing or unavailable information. Their meaning should be
checked against the source data.

## Data Model

The Power BI model contains 8 related data tables. Relationships are
created using appropriate key fields after checking uniqueness and
matching values.

A separate measures table may be used to organize DAX measures. It does
not need a relationship with the other tables when it is only used as a
container for measures.

## Dashboard Pages

The report is planned as a three-page interactive dashboard:

### 1. Loan Overview

-   Overall loan summary
-   Key financial indicators
-   Loan amount and cancellation overview
-   High-level loan distribution

### 2. Loan Disbursement Analysis

-   Disbursed and undisbursed amounts
-   Loan trends across available years
-   Repayment-related analysis
-   Comparisons across relevant categories

### 3. Regional / Project Analysis

-   Loan distribution by region
-   Project-level analysis
-   Loan type comparisons
-   Interactive filters and slicers

The final visuals and page names may be adjusted to match the completed
report.

## Key Measures

The report can include measures such as:

-   Total Approved Loan Amount
-   Total Disbursed Amount
-   Total Undisbursed Amount
-   Total Cancelled Amount
-   Total Repaid Amount
-   Average Loan Amount
-   Median Loan Amount
-   Number of Loans / Projects

Measure definitions should follow the exact fields and business meaning
in the source dataset.

## How to View the Project

1.  Download or clone this repository.
2.  Locate the Power BI report file (`.pbix`) if it has been included.
3.  Open the `.pbix` file using Microsoft Power BI Desktop.
4.  If Power BI requests the source data, connect it to the dataset in
    the correct location.
5.  Refresh the data to load the latest available records.

## Repository Structure

``` text
World-Bank-Loan-Analysis/
│
├── README.md
├── dataset/              # Add source data here, if permitted
├── powerbi/              # Add the Power BI .pbix report here
└── screenshots/          # Add dashboard screenshots here
```

*The folders above are a suggested structure. Add them to the repository
when the corresponding files are available.*

## Insights

Use this section to record verified findings from the completed
dashboard. Examples of areas to investigate:

-   Which region has the largest loan allocation?
-   How do disbursement levels compare with approved amounts?
-   Which projects have comparatively high cancelled or undisbursed
    balances?
-   How do loan amounts change over the available years?

Only add numerical conclusions after confirming them in the report.

## Future Improvements

-   Add more validated DAX measures.
-   Improve data documentation and model relationships.
-   Add dashboard screenshots to this repository.
-   Include verified findings and recommendations.
-   Publish the report securely where sharing is permitted.

## Author

**Ajay**\
Aspiring Data Analyst

------------------------------------------------------------------------

If you find this project useful, feel free to explore the report and
share constructive feedback.
