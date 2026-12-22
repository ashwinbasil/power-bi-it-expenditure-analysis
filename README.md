# IT Expenditure Analysis | Power BI

## Project Overview

An interactive Power BI dashboard designed to analyse IT expenditure across business areas, geographical regions, IT functions and cost elements.

The project consolidates Actual, Forecast and Plan expenditure data into a structured analytical model to support expenditure monitoring, budget variance analysis and cost-driver identification.

## Business Objectives

- Analyse IT expenditure across business areas and geographical regions.
- Compare Actual expenditure against Forecast and Plan.
- Identify major IT cost drivers and expenditure concentrations.
- Examine monthly expenditure patterns and scenario variances.
- Enable interactive exploration through report filters and drill-down analysis.

## Dataset Overview

**Source:** `IT Expenditure dataset.xlsx`

| Worksheet | Records | Description |
|---|---:|---|
| Data | 81,610 | Actual, Forecast and Plan expenditure |
| Future Data | 12,119 | Additional Actual expenditure |
| Consolidated dataset | 93,729 | Combined analytical fact table |

The source does not explicitly specify the financial year or currency.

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
- Five active one-to-many relationships with single-direction filtering.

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

## Dashboard Structure

The report contains five pages:

1. **Executive Overview:** Overall expenditure and scenario comparison.
2. **Regional & Business Analysis:** Regional and business-area expenditure distribution and variances.
3. **Cost Driver Analysis:** Expenditure by IT area, cost element group and top 10 cost elements.
4. **Trend & Forecast Analysis:** Monthly scenario trends and variance analysis.
5. **Methodology & Data Limitations:** Data preparation, modelling, calculation definitions and analytical caveats.

## Initial Analytical Findings

- Consolidated Actual expenditure: 866.41 million.
- Forecast expenditure: 890.54 million.
- Plan expenditure: 900.40 million.
- Software is the highest individual cost element by Actual expenditure.
- Aggregate Actual expenditure is approximately 2.71% below Forecast expenditure.

The aggregate scenario comparison should be interpreted cautiously because the reporting-year and period alignment of the source worksheets have not been independently confirmed.

## Data Validation

Validation included:
- Record-count reconciliation.
- Scenario-level expenditure reconciliation.
- Dimension-key uniqueness checks.
- Fact-to-dimension matching checks.
- Relationship validation.
- KPI and chart reconciliation.
- Slicer interaction testing.

## Limitations

- The financial year is not specified in the source workbook.
- The alignment of Future Data with the main dataset has not been independently confirmed.
- Currency is not explicitly identified.
- Year-over-year analysis is therefore not included.
- Aggregate scenario comparisons require confirmation of reporting-period alignment.

## Project Files

- `itexpenditure.pbix` : Power BI report.
- `README.md` : Project documentation.

## Skills Demonstrated

Power Query | Data Cleaning | Data Modelling | Star Schema | DAX | Power BI | KPI Development | Variance Analysis | Data Validation | Business Intelligence
