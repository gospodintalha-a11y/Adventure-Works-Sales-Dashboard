# AdventureWorks Sales Dashboard

An interactive Power BI dashboard showing sales performance across three fiscal years.

![Dashboard](Adventure%20Works%20Sales%20Dashboard.png)

## What it shows
- **Total Sales:** $110M across about 121,000 order lines
- **Sales by Month:** how sales grew from 2017 to 2020
- **Sales by Category:** Bikes bring in most of the revenue
- **Fiscal Year slicer:** filters the whole page by year

## What I did
- Loaded 7 tables from Excel and connected them with one-to-many relationships (a star schema)
- Used a Date table so months sort in fiscal order (July to June)
- Built a card, line chart, bar chart and slicer, and styled them with a custom layout

## Tools
Power BI Desktop, Excel

## Data
Microsoft's AdventureWorks sample data, from the [Power BI samples repository](https://github.com/microsoft/powerbi-desktop-samples).

## Files
- `AdventureWorks Sales Dashboard.pbix`: the Power BI file (open it in Power BI Desktop)
- `dashboard.png`: a screenshot
