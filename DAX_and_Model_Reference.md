# DAX Measures & Star Schema Reference

Core DAX measures and data modeling patterns for `Sujit_Kumar_PowerBI_Task.pbix`.

## 1. Core Financial Measures
```dax
Total Sales =
SUMX(
    Fact_Sales,
    Fact_Sales[Quantity] * Fact_Sales[Unit Price]
)

Total Cost =
SUMX(
    Fact_Sales,
    Fact_Sales[Quantity] * Fact_Sales[unit Cost]
)

Total Profit =
[Total Sales] - [Total Cost]

Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0)
```

## 2. Category Share & Time Intelligence Measures
```dax
Category Sales Share % =
DIVIDE(
    [Total Sales],
    CALCULATE([Total Sales], ALL(Dim_Products[Category])),
    0
)

MoM Sales Growth % =
VAR PrevMonthSales =
    CALCULATE([Total Sales], DATEADD('Calendar'[Date], -1, MONTH))
RETURN
    DIVIDE([Total Sales] - PrevMonthSales, PrevMonthSales, 0)
```

## 3. Customer Concentration (`Top 5 Customers`)
```dax
Customer Revenue Rank =
RANKX(
    ALL(Dim_Customers[CustomerName]),
    [Total Sales],
    ,
    DESC,
    DENSE
)
```
