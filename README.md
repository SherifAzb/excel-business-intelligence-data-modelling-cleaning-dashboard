# Automotive Sales Business Intelligence Dashboard

One Excel workbook that models a car dealership's sales as a star schema, cleans and prepares the data with Power Query, and reports it through pivot tables, 28 charts and a dashboard sheet.

The business is an Egyptian dealership: amounts are in Egyptian pounds, the four branches are Cairo, Alexandria, Giza and Mansoura, and the brands in the reports are Toyota, Nissan, Hyundai, Kia, Honda, MG, Chevrolet and Chery.

## The model

`FactSales` holds one row per sale: sale ID and date, car, customer, salesperson, branch and payment method keys, quantity, base price, discount percentage and amount, selling price, trade-in value and net revenue. The pivot fields also show commission rate, commission amount, delivery days and sale status.

Dimensions: `DimCar` (brand, model, body type, fuel type), `DimBranch` (branch name), `DimCustomer` (customer type), `DimSalesPer` (salesperson name) and `DimPayMeth` (payment type).

## What it reports

Net revenue by branch, from the `Pivots` sheet: Cairo 82,654,150, Alexandria 58,040,750, Giza 40,908,350, Mansoura 23,099,900, a total of 204,703,150 EGP. The same sheet breaks net revenue down by brand (Toyota 62,076,500, Nissan 51,162,500, Hyundai 24,817,800, Kia 20,250,800, Honda 16,640,100, MG 13,726,600, Chevrolet 8,018,850, Chery 8,010,000), counts sales by model, and totals discounts and commission by salesperson.

The `Dashboard` sheet carries three charts: net revenue by branch, base price against selling price by brand, and units sold by fuel type.

The `Charts` sheet carries 25 charts, kept as the working gallery: revenue by branch, by brand, by body type and by payment method; units sold by model, by body type and by fuel type; discounts and commission by salesperson; revenue against commission by branch; corporate against individual revenue by branch; monthly trends for revenue, units sold, discounts and commission; sales status breakdown; and four scatter plots pairing selling price with discount percentage, delivery days, trade-in value and commission rate.

## State of the workbook

The `FactSales` sheet and the five dimension sheets are empty in the committed file, and the pivot caches hold no records. The numbers survive as values on the `Pivots` sheet and the charts point at those ranges, so the workbook opens and the dashboard reads, but nothing can be refreshed or rebuilt from this file alone. Two sheets, `Sheet4` and `Sheet2`, hold short drill-through extracts of `FactSales` (31 and 55 rows).

## Files

| Sheet | What it is |
| --- | --- |
| `Dashboard` | Three headline charts |
| `Charts` | 25-chart gallery |
| `Pivots` | Pivot summaries the charts read from |
| `Sheet4`, `Sheet2` | Drill-through extracts of `FactSales` |
| `FactSales`, `DimCar`, `DimBranch`, `DimCustomer`, `DimSalesPer`, `DimPayMeth` | Empty model sheets, kept for structure |

## How to open it

Excel. Keep macros off; there are none. To rebuild the model you need the original `FactSales` and dimension tables, loaded through Power Query into the empty sheets.
