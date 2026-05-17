# House Sales & Price Analysis Dashboard

## Project Overview
This project is an interactive Power BI dashboard built using a real-estate housing dataset containing over 21,000 records. The dashboard provides insights into house pricing trends, property conditions, location-based analysis, and factors affecting house prices.

The goal of this project is to help users analyze:
- House price distribution
- Average pricing trends
- Property characteristics
- Geographic pricing patterns
- Market insights through interactive visualizations

---

# Tools & Technologies Used
- Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Excel/CSV Dataset

---

# Key KPIs

The dashboard includes the following KPI cards:

- Total Houses Sold
- Average House Price
- Maximum House Price
- Average Sqft Living Area
- Average Bedrooms

---

# DAX Measures

```DAX
Total Houses = COUNT(HousePrices[ID])

Average Price = AVERAGE(HousePrices[Price])

Max Price = MAX(HousePrices[Price])

Average Sqft Living = AVERAGE(HousePrices[Sqft_living])

Average Bedrooms = AVERAGE(HousePrices[Bedrooms])
