## DAX Measures

Total Sales = SUM(Sales[Sales])

Total Profit = SUM(Sales[Profit])

Orders = COUNT(Sales[OrderID])

Profit Margin % = DIVIDE([Total Profit],[Total Sales])

Average Order Value = DIVIDE([Total Sales],[Orders])
