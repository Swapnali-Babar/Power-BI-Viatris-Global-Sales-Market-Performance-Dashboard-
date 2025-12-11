# Power-BI-Viatris-Global-Sales-Market-Performance-Dashboard-
This project delivers a complete Power BI analytics solution built to analyze global sales, market share, and product performance for Viatris. It replaces manual Excel-based reporting and provides leadership teams with real-time, interactive insights.

Business Objective: 
To centralize sales and market performance data from multiple sources and deliver actionable insights through an optimized, secure Power BI dashboard.

Data Sources
The dashboard integrates data from:
SAP (sales data), SQL Server tables (product & market data), Excel files (manual submissions, mapping tables)

Data Modeling: 
A clean star schema was designed including:
Fact Table - FactSales (SalesAmount, UnitsSold, MarketShare, Timestamps)
Dimension Tables - DimProduct, DimCustomer, DimRegion, DimDate, DimCategory

Key Dashboard Features:
KPI Cards, Total Sales, YTD Sales Growth, Market Share %, Month-over-Month Change
Trend Visuals:
Sales over time, Product category performance, Market share trends
Geographical Insights:
Sales by Country & Region, Market Penetration Maps
Top-N Analysis: 
Top 10 Products, Top Performing Regions, High-value customers

Security & Optimization:
Implemented Row-Level Security (RLS) to control region-level access,
Aggregation tables for high-volume data optimization,
Incremental Refresh applied to reduce refresh time,
Model size optimized by removing unused columns & relationships.

Automation:
Power BI Service Gateway Refresh scheduled daily,
Automated updates from SAP, SQL Server, and Excel

Impact:
Enabled leadership to identify product & regional performance gaps,
Reduced manual reporting time by 80%,
Improved decision-making with accurate and timely insights
