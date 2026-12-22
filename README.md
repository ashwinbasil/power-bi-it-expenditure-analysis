# IT Expenditure Analysis | Power BI

## Project Overview

An interactive Power BI dashboard for analysing IT expenditure across business areas, geographical regions, IT functions and cost elements.

The project consolidates Actual, Forecast and Plan expenditure data into a structured analytical model to support expenditure monitoring, scenario comparison, budget variance analysis and cost-driver identification.

## Business Objectives

- Monitor IT expenditure across business areas and geographical regions.
- Compare Actual expenditure against Forecast and Plan.
- Identify major IT cost drivers and expenditure concentrations.
- Analyse monthly expenditure patterns and scenario variances.
- Enable interactive analysis through report filters and slicers.

## Dashboard Preview

### 1. Executive Overview
![Executive Overview](screenshots/executive-overview.png)

### 2. Regional & Business Analysis
![Regional and Business Analysis](screenshots/regional-business-analysis.png)

### 3. Cost Driver Analysis
![Cost Driver Analysis](screenshots/cost-driver-analysis.png)

### 4. Trend & Forecast Analysis
![Trend and Forecast Analysis](screenshots/trend-forecast-analysis.png)

### 5. Methodology & Data Limitations
![Methodology and Data Limitations](screenshots/methodology-data-limitations.png)

## Dataset Overview

**Source:** `IT Expenditure dataset.xlsx`

| Worksheet | Records | Description |
|---|---:|---|
| Data | 81,610 | Actual, Forecast and Plan expenditure |
| Future Data | 12,119 | Additional Actual expenditure |
| Consolidated dataset | 93,729 | Combined analytical fact table |

The source workbook does not explicitly specify the financial year or currency.

## Technical Implementation

**Tools:** Microsoft Power BI, Power Query, DAX, Microsoft Excel.

### Data Preparation

- Standardised column names and data types.
- Cleaned descriptive fields using Trim and Clean.
- Unpivoted scenario columns into a unified Scenario and Amount structure.
- Removed null expenditure amounts while retaining zero and negative values.
- Appended the two worksheets into a consolidated fact table.

### Data Modelling

Implemented a star schema consisting of:

- One central expenditure fact table.
- Five dimension tables: Business Area, Geography, IT Area, Cost Element and Month.
- Five active one-to-many relationships using single-direction filtering.

### DAX Measures

Created measures for:

- Actual, Forecast and Plan Expenditure.
- Actual vs Forecast Variance.
- Actual vs Plan Variance.
- Forecast vs Plan Variance.
- Variance percentages.
- Plan Utilisation.
- Highest Cost Element.
- Distinct Cost Element Count.

## Initial Analytical Findings

| Metric | Value |
|---|---:|
| Actual Expenditure | 866.41 million |
| Forecast Expenditure | 890.54 million |
| Plan Expenditure | 900.40 million |
| Actual vs Forecast Variance | -24.13 million |
| Actual vs Forecast Variance % | -2.71% |

Additional finding: Software is the highest individual cost element by Actual expenditure.

These aggregate scenario comparisons require caution because the reporting-year and period alignment of the source worksheets have not been independently confirmed.

## Data Validation

Validation activities included:

- Record-count reconciliation.
- Scenario-level expenditure reconciliation.
- Dimension-key uniqueness checks.
- Fact-to-dimension matching checks.
- Relationship validation.
- KPI and chart reconciliation.
- Slicer interaction testing.

## Data Limitations

- The financial year is not specified in the source workbook.
- The alignment of Future Data with the main dataset has not been independently confirmed.
- Currency is not explicitly identified.
- Year-over-year analysis is therefore not included.
- Aggregate scenario comparisons require confirmation of reporting-period alignment.
- Negative and adjustment records were retained rather than removed.

## Project Files

- [Power BI Report](powerbi/itexpenditure.pbix)
- [Power BI Documentation](powerbi/README.md)
- [Dashboard Screenshots](screenshots/)

## Skills Demonstrated

Power BI | Power Query | DAX | Data Cleaning | Star Schema | Data Modelling | KPI Development | Variance Analysis | Data Validation | Business Intelligence
