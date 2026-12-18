# Aswak Al-Waha: retail sales dashboard in Excel

A fictional supermarket chain, built to answer one question: can a single Excel workbook take a year of messy branch sales and give a manager the page a BI tool would?

All the data is synthetic. There is no real company, branch or brand in this workbook, and nothing in it comes from my employer.

## The data
- 7 branches, 90 products in 10 categories
- 365 days of daily sales, December 2025 to November 2026
- 110,936 raw rows, deliberately messy; 109,402 rows after cleaning

## What the workbook contains
| Sheet | What it holds |
| --- | --- |
| Dashboard | The one page: six KPI cards, a monthly sales and margin combo chart, branch ranking, top and bottom 10 products, category mix, and four written takeaways. The print area is one A4 landscape page. |
| Cleaning_Steps | The 11 cleaning steps in order, each with what it fixes and the rule used. |
| Clean_Data | The cleaned table the dashboard is built from. |
| Raw_Data | The data as it arrived, untouched. |
| Product_Catalog | The 90 products with category and unit. |
| Chart_Data | The aggregates behind every chart, so any number on the dashboard can be traced back. |

## The cleaning
The raw file behaves like a real branch export: dates in several formats, branch names spelled differently from row to row, extra spaces, duplicate headers and blank rows. Cleaning_Steps documents all 11 fixes, including the branch-name normalisation table and a totals reconciliation that proves the cleaned table ties back to the raw one before anything is charted.

## The numbers
- Sales: 98.0M EGP
- Gross profit: 20.4M EGP, a 20.8% margin
- Units sold: 2.81M
- Returns rate: 1.6%
- Last month against the month before: +1.5%

## Using it
Open the workbook and start on the Dashboard sheet. Cleaning_Steps is the method: on a real dataset, those are the steps you would write as Power Query transformations.
