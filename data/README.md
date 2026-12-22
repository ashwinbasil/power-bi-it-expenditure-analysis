# Dataset Documentation

## Source Dataset

The project uses an Excel workbook named `IT Expenditure dataset.xlsx`.

The workbook contains two worksheets:

| Worksheet | Records | Description |
|---|---:|---|
| Data | 81,610 | Actual, Forecast and Plan expenditure |
| Future Data | 12,119 | Additional Actual expenditure |

## Data Availability

The original Excel workbook is not included in this repository.

The Power BI report and project documentation are provided separately.

## Data Preparation

The source data was processed using Power Query:

- Standardised column names and data types.
- Cleaned descriptive fields.
- Restructured expenditure scenarios into a Scenario and Amount format.
- Removed records with null expenditure amounts.
- Retained zero and negative expenditure values.
- Appended the two worksheets into a consolidated dataset.

## Important Limitations

- Financial year is not specified.
- Currency is not identified.
- Alignment of the additional Actual data with the main dataset has not been independently confirmed.

These limitations are documented in the Power BI report.
