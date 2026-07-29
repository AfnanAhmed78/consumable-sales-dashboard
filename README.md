# Consumable Sales Dashboard

Interactive Power BI project for analyzing consumable product sales, packaged in the
**PBIP (Power BI Project) format** — a plain-text/JSON project structure designed
specifically for Git/GitHub version control.

## ⚠️ About the file format
This repo does **not** contain a `.pbix` binary. Power BI's `.pbix` is a compiled,
proprietary file that only Power BI Desktop can produce. Instead, this project uses
**PBIP**, Microsoft's official Git-friendly equivalent:

- `Consumable Sales Dashboard.pbip` — the project entry point
- `Consumable Sales Dashboard.SemanticModel/` — the data model in **TMDL** (tables,
  columns, DAX measures), with the full 500-row dataset embedded directly in the
  Power Query source (no external file dependency)
- `Consumable Sales Dashboard.Report/` — the report shell (a blank canvas page,
  ready for visuals)

**To get a working `.pbix`:** open `Consumable Sales Dashboard.pbip` in Power BI
Desktop (Windows). Desktop will load the model and report, and you can then use
**File → Save As → Power BI file (.pbix)** to export the binary if you need one,
or just keep working in PBIP form and publish straight to the Power BI service.

## Data model
Single table **Sales** with columns:
`OrderID, Date, Product, Category, Region, Quantity, UnitPrice, Sales, Cost, Profit`

## DAX Measures
```
Total Sales         = SUM(Sales[Sales])
Total Profit         = SUM(Sales[Profit])
Orders               = COUNT(Sales[OrderID])
Profit Margin %      = DIVIDE([Total Profit],[Total Sales])
Average Order Value  = DIVIDE([Total Sales],[Orders])
```
See `DAX_Formulas.md` for the full reference.

## KPIs
- Total Sales
- Total Profit
- Total Orders
- Average Order Value

## Suggested Visuals (build these on the Overview page in Desktop)
- KPI Cards: Total Sales, Total Profit, Orders, Average Order Value
- Monthly Sales Trend (line chart, Date on axis)
- Sales by Region (bar/map)
- Sales by Category (donut/bar)
- Top 10 Products (bar, sorted by Total Sales)
- Profit by Category (bar)
- Slicers: Date, Region, Category

## Folder Structure
```
Consumable-Sales-Dashboard/
├── README.md
├── DAX_Formulas.md
├── Consumable_Sales.csv
├── Consumable_Sales.xlsx
├── Consumable Sales Dashboard.pbip
├── Consumable Sales Dashboard.Report/
│   ├── .platform
│   ├── definition.pbir
│   └── definition/
│       ├── report.json
│       └── pages/
│           ├── pages.json
│           └── ReportSection/page.json
└── Consumable Sales Dashboard.SemanticModel/
    ├── .platform
    ├── definition.pbism
    └── definition/
        ├── model.tmdl
        ├── culture/en-US.tmdl
        └── tables/Sales.tmdl
```

## Uploading to GitHub
```bash
git init
git add .
git commit -m "Initial commit: Consumable Sales Dashboard (PBIP)"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```
`.csv`/`.xlsx` and all PBIP text files diff cleanly in Git; there's nothing binary
to track unless you later add an exported `.pbix`.
