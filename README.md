# Aswak Al-Waha: retail sales dashboard in Excel

A fictional supermarket chain, built to answer one question: can a single Excel workbook take a year of messy branch sales and give a manager the page a BI tool would?

All the data is synthetic. There is no real company, branch or brand in this workbook, and nothing in it comes from my employer.

## The data
- 7 branches, 90 products in 10 categories
- 365 days of daily sales, December 2025 to November 2026
- 110,936 raw rows, deliberately messy; 109,402 rows after cleaning

## The five pages

The preview PDF is five pages, and the workbook has one sheet behind each of them so every number can be traced.

| Page | What it answers | Sheet behind it |
| --- | --- | --- |
| 1. Summary | Six KPI cards, the monthly sales chart, and four lines on what the numbers say | Summary |
| 2. Branches | Every branch in fixed alphabetical order, sales, share, units and the change against the prior 90 days, as a table and a chart, strongest green and weakest red | Branches |
| 3. Products and categories | Top ten, bottom ten, category contribution, and a Pareto of all 90 SKUs with the running share of sales | Products |
| 4. Time | Monthly trend on a zero-based axis, month-on-month change in percent, and the weekday pattern | Time |
| 5. Method | Source and licence, the cleaning steps in order, the calculation rules, the tools, and what the sample does not claim | Method |

The workbook also keeps `Clean_Data` (109,402 rows, filterable), `Raw_Data` (the export as it arrived, 110,936 rows) and `Product_Catalog` (the 90 products).

## The cleaning
The raw file behaves like a real branch export: dates in three formats plus Excel serial numbers, branch names in capitals or with a stray leading space or a " Super" suffix, product names with extra spaces, 1,200 blank rows, 300 repeated header rows, report trailers, and a few lines whose sales value did not equal quantity times price. The Method page lists all nine steps with the row counts, and keeps return lines as negatives instead of deleting them.

## The numbers
- Net sales: 98.0M EGP
- Gross profit: 20.4M EGP, a 20.8% margin
- Units sold: 2.82M
- Returns rate: 1.6%
- Last month against the month before: +1.5%
- The biggest 18 SKUs, 20% of the catalogue, carry 42.6% of net sales

## Files
- Aswak-Al-Waha-Sales-Workbook-EN.xlsx: the workbook, 8 sheets, opens on Summary.
- Aswak-Al-Waha-Dashboard-Preview-EN.pdf: the five pages on their own, A4 landscape.

## Using it
Open the workbook and start on Summary. The Method sheet is the method: on a real dataset, those are the steps you would write as Power Query transformations. Branch order is fixed alphabetically in every table and chart, the strongest branch is green and the weakest red, and growth is read from percentages rather than absolute deltas.

Two things the sample is honest about: the 20.8% margin is applied to every line, so the profit view is flat by construction, and the branch sizes are set in the generator, so the ranking is built in rather than discovered. The Method page says both.
