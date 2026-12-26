# Power BI E-Commerce Sales & Profitability Analytics

Power BI e-commerce analytics project covering sales, profitability, data validation, DAX and interactive dashboards.

## Project Overview

This portfolio project uses Microsoft Power BI to analyse e-commerce sales, gross profitability, regional performance and transaction data quality for January–September 2026.

The project builds on an Excel-based e-commerce analysis and demonstrates Power Query, data modelling, DAX measures, financial reconciliation and interactive dashboard development.

**Tools:** Power BI Desktop, Power Query, DAX, Microsoft Excel

**Analysis Period:** January–September 2026

## Dashboard Preview

### 1. E-Commerce Executive Dashboard

![E-Commerce Executive Dashboard](Executive_dashboard.png)

Displays validated sales, gross profit, gross profit margin, sales requiring review, monthly trends, regional performance, profitability and data-quality indicators.

### 2. Business Performance and Data Validation

![Business Performance and Data Validation](Data_Validation_Dashboard.png)

Displays validated sales by region, profitability comparisons, review-record percentages and reconciliation of total sales against validated and review-required sales.

## Key Results

| Metric | Result |
|---|---:|
| Validated Net Sales | £19,852.05 |
| Validated Gross Profit | £12,156.05 |
| Gross Profit Margin | 61.23% |
| Total Sales | £19,974.55 |
| Sales Requiring Review | £122.50 |
| Total Records | 263 |
| Valid Records | 256 |
| Review-Required Records | 7 |
| Review Record Percentage | 2.66% |
| Sales Reconciliation Difference | £0.00 |

The financial KPIs were reconciled with the completed Excel E-Commerce Project 2.

## Business Questions

1. How much validated sales revenue and gross profit did the business generate?
2. How did sales and profitability vary by month and region?
3. Which transactions require investigation before inclusion in validated reporting?
4. How much sales value is associated with review-required records?
5. Do the total, validated and review-required sales figures reconcile?

## Data Sources and Model

The report uses an Excel workbook containing order, customer, product and return tables.

Tables in the model:

- OrderTable617
- CustomerTable7
- ProductsTable8
- ReturnsTable9
- DateTable

The DateTable supports time-based reporting. The remaining tables provide transaction, customer, product and return data.

## Power Query and Data Preparation

- Connected Power BI to an Excel e-commerce source workbook.
- Reviewed source-table navigation and column data types.
- Used quality-status fields to distinguish validated transactions from those requiring investigation.
- Examined potential duplicate transactions and retained unresolved records for review.
- Reviewed missing or invalid prices, quantities and reference matches.
- Corrected the source workbook path using Power Query Advanced Editor.
- Refreshed the model and reconciled Power BI results against the final Excel project.

Potential duplicate transactions were not automatically deleted because repeated records may represent legitimate separate transactions.

## DAX and Analytical Measures

The report includes calculations for:

- Total Sales
- Validated Net Sales
- Validated Gross Profit
- Gross Profit Margin
- Sales Requiring Review
- Valid and Review-Required Record Counts
- Review Record Percentage
- Sales Reconciliation

### Example: Sales Requiring Review

```dax
RevReq_NetSales =
CALCULATE(
    SUM(OrderTable617[Net_Sales]),
    OrderTable617[Overall_status] = "Review Required"
)
```

This measure calculates sales associated with review-required transactions while respecting the report filter context, including the selected region.

### Financial Reconciliation

```text
Total Sales = Validated Sales + Sales Requiring Review

£19,974.55 = £19,852.05 + £122.50

Reconciliation Difference = £0.00
```

## Dashboard Features

- Interactive Region slicer
- KPI cards for validated revenue and profitability
- Monthly sales trend
- Regional sales and gross profit comparisons
- Data-quality summary
- Sales reconciliation
- Separate executive and data-validation report pages

## Business Findings

- Validated net sales totalled £19,852.05.
- Validated gross profit was £12,156.05, representing a 61.23% gross profit margin.
- Midlands generated the highest validated net sales among the three reported regions.
- Seven of 263 records required further review.
- Sales associated with review-required transactions totalled £122.50.
- Total sales reconciled with validated and review-required sales, with a £0.00 difference.

## Data Quality and Reporting Limitations

This project uses a practice e-commerce dataset for portfolio learning.

Transactions with unresolved issues were flagged for investigation rather than being deleted or corrected without supporting evidence.

The Power BI report is connected to a local Excel workbook. Anyone downloading the PBIX file may need to update the source path to their own local copy of the workbook before refreshing.

## Project Files

- [Download Power BI Report](Ecommerce_PowerBI_Verified_Dec2026.pbix)
- [Executive Dashboard Screenshot](Executive_dashboard.png)
- [Data Validation Dashboard Screenshot](Data_Validation_Dashboard.png)

## Related Portfolio Projects

- [Excel Data Analytics Portfolio](https://github.com/AnsuSiju/Excel-Data-Analytics-Portfolio)
- [Oracle SQL E-Commerce Analytics](https://github.com/AnsuSiju/Ecommerce-SQL-Portfolio)

## Skills Demonstrated

Power BI | Power Query | DAX | Data Modelling | Data Cleaning | KPI Development | Financial Reconciliation | Data Validation | Dashboard Design | Business Analysis
