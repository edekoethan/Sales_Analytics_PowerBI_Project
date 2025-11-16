📊 Sales Analytics Dashboard (Power BI Project)
📁 Overview

This Power BI project provides a comprehensive sales analytics dashboard built using a custom dataset.
It demonstrates essential data analytics skills including:

Data modeling

Dimensional modeling (Date table, Fact table, Lookup tables)

DAX calculations

Interactive visuals

KPI design

Geo-analysis

Trend forecasting

The report contains 4 fully interactive pages, each focusing on a different analytical perspective.

🛠️ Tools & Technologies
Tool	Purpose
Power BI Desktop	Data modeling, DAX, report creation
DAX (Data Analysis Expressions)	Custom measures, fiscal logic
Power Query (M language)	Cleaning & transforming raw data
Custom Date Table	Supports calendar & fiscal reporting

GitHub	Hosting project files
📅 Data Model


The model includes:

1. Fact Table

FactSales

SalesAmount

Quantity

UnitPrice

CustomerID

ProductID

Date

Country

Region

2. Dimension Tables

DimDate (calendar + fiscal year logic)

DimProduct

DimCustomer

DimRegion

3. Custom Fiscal Calendar (DAX)

Fiscal year starts in July.

DimDate =
ADDCOLUMNS(
    CALENDAR (DATE(2025,1,1), DATE(2026,12,31)),
    "Year", YEAR([Date]),
    "Month", FORMAT([Date], "MMMM"),
    "MonthNum", MONTH([Date]),
    "Quarter", "Q" & FORMAT([Date], "Q"),
    "YearMonth", FORMAT([Date], "yyyy-MM"),
    "Day", DAY([Date]),
    "Weekday", FORMAT([Date], "dddd"),
    "FiscalYear", YEAR([Date]) + IF(MONTH([Date]) >= 7, 1, 0),
    "FiscalMonthNum", MONTH([Date]) - 6 + IF(MONTH([Date]) < 7, 12, 0),
    "FiscalMonth",
        FORMAT(
            EDATE([Date], - (MONTH([Date]) - 7)),
            "MMMM"
        ),
    "FiscalQuarter",
        "FYQ" &
        CEILING(
            (MONTH([Date]) - 6 + IF(MONTH([Date]) < 7, 12, 0)) / 3,
            1
        )
)

📄 Report Pages
1️⃣ Overview Dashboard
![Model Visualization](images/Model_Visualization_powerBI.png)

High-level KPIs including:

Total Sales Amount

Total Unit Price

Total Unit Cost

Total Profit

Percentage Profit Margin

Profit By Product Category

Unigue Customers

Sales by Gender and Region
Preview:

![PowerBI KPI Dashboard 1 ](images/PowerBI_KPI_Dashboard_1.png)

2️⃣ Customer Insights

Customer-Trend-focused analytics:

Profit By Region

Demographic segmentation

Preview:
![PowerBI KPI Dashboard 2 ](images/PowerBI_KPI_Dashboard_2.png)

3️⃣ Product Performance

Product-level deep dive:

Best-selling Product By Country

Profitability by category

Units sold vs. revenue (scatterplot)

Prfit Margin By Age Group

Preview:
![PowerBI KPI Dashboard 3 ](images/PowerBI_KPI_Dashboard_3.png)

4️⃣ Regional Analysis

Geographical breakdown:
Profit By Region

Profit By Store

Preview:
![PowerBI KPI Dashboard 4 ](images/PowerBI_KPI_Dashboard_4.png)


📐 Key DAX Measures
Total Sales
Total Sales = SUM(FactSales[SalesAmount])

Total Quantity
Total Quantity = SUM(FactSales[Quantity])

Average Order Value
AOV = DIVIDE([Total Sales], DISTINCTCOUNT(FactSales[OrderID]))

Year-over-Year Growth
YoY Growth =
VAR CurrentYear = [Total Sales]
VAR LastYear = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(DimDate[Date]))
RETURN
DIVIDE(CurrentYear - LastYear, LastYear)

📈 Project Highlights

✔ Fully interactive dashboards
✔ Clean star-schema data model
✔ Fiscal calendar with real business logic
✔ Data storytelling through visuals
✔ Ideal as a portfolio project for Data Analyst / BI roles

📦 Files Included

SalesDashboard.pbix
![PowerBI Project](PowerBI_Project.pbix)

README.md (this file)

Data
![Project Data](Data/Sales_Data.xlsx)


🚀 How to Use

Download the repository.

Open SalesDashboard.pbix in Power BI Desktop.

Explore all 4 report pages.

Modify the dataset to fit your own organization if needed.

👤 Author

Ethan Eromosele

Data Science Student

Skilled in Power BI, Python, SQL, DAX, R, Excel

Background in pharmacy & medical research

Passionate about analytics in healthcare & business intelligence