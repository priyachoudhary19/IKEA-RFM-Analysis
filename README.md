# IKEA RFM Analysis & Business Overview — Power BI Dashboard

An end-to-end data analytics project combining **Python (Pandas)** in **Jupyter Notebook** for data cleaning and preprocessing with an interactive multi-page **Power BI** dashboard to track revenue trends, customer retention, and **RFM (Recency, Frequency, Monetary) segmentation**.

## Dashboard Preview

### Page 1: Business Overview
![Business Overview](business_overview.png)

### Page 2: RFM Analysis
![RFM Analysis](rfm_analysis.png)

## Key Features & Insights
- **Data Cleaning & Preprocessing:** Handled missing values, outliers, and data transformations using Python (Pandas) in Jupyter Notebook before modeling in Power BI.
- **KPI Tracking:** Monitors total customers, total revenue, overall churn rate, and average customer value dynamically across filters.
- **RFM Segmentation:** Groups customers into actionable tiers (*Champions, Loyal, At Risk, New, Needs Attention, Lost*) to highlight top revenue-generating and churn-prone segments.
- **Trend Analysis:** Breaks down revenue and churn trends across monthly, quarterly, and yearly timeframes.
- **Interactive Navigation:** Switch seamlessly between *Customer* / *Revenue* and *Segment* / *Country* views using Bookmark Navigators, dynamic date/country/segment slicers, and a *Clear all slicers* button.

## Tools & Skills Used
- **Python & Pandas (Jupyter Notebook):** Data cleaning, preprocessing, exploratory analysis, and transformation
- **Power BI Desktop:** Data modeling, Bookmark Navigator, Selection Pane, Matrix & Conditional Formatting
- **DAX:** KPI measures, Customer Value, Churn %, and RFM averages
