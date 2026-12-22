# Power BI Report

## IT Expenditure Analysis

This folder contains the interactive Power BI report developed to analyse IT expenditure across business areas, geographical regions, IT functions and cost elements.

## Report File

**File:** `itexpenditure.pbix`

Open the file using Microsoft Power BI Desktop.

## Report Pages

| Page | Purpose |
|---|---|
| Executive Overview | Overall expenditure and scenario comparison |
| Regional & Business Analysis | Regional and business-area expenditure distribution and variances |
| Cost Driver Analysis | Expenditure analysis by IT area and cost element |
| Trend & Forecast Analysis | Monthly scenario trends and variance analysis |
| Methodology & Data Limitations | Data preparation, modelling and analytical limitations |

## Interactive Features

- Scenario-based expenditure analysis.
- Business area and geographical filtering.
- IT area and cost element filtering.
- Monthly expenditure analysis.
- Actual vs Forecast and Actual vs Plan comparisons.
- Variance and percentage calculations.

## Technical Details

**Platform:** Microsoft Power BI Desktop

**Data Preparation:** Power Query

**Data Modelling:** Star Schema

**Calculations:** DAX

The report uses one consolidated fact table and five dimension tables.

## Data Considerations

The source dataset does not specify the financial year or currency. The alignment of the additional Actual expenditure data has also not been independently confirmed.

Refer to the main project README and the Methodology & Data Limitations report page for further details.
