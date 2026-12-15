# DAX Measures Reference

Core financial measures reflected in the `Sujit_Kumar_PowerBI_Task.pdf` dashboard visuals (`Total Sales`, `Total Profit`, `Profit Margin %`):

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
