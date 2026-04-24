# Nike-Sales-Performance-Dashboard

## Objective  
To analyze and model Nike retail sales data into a multi-page Power BI dashboard. The project aims to uncover actionable insights across revenue performance, product profitability, geographic trends, and discount strategy to support better business decision-making.

## Dataset  
**Source:** Nike Sales Dataset (Excel)  

**Number of rows/columns:**  
The dataset contains transaction-level sales records including product, pricing, cost, discount, and date attributes, enabling multi-dimensional analysis.

**Key columns:**  
sales_id, product, retailer, state, gender, units_sold, total_sales, discount_amount, net_sales, total_cost, date  


## Folder Structure  
│
├── BRD/
├── FRD/
├── Data/
├── Visuals/
├── PowerBI/
├── Reports/
├── Scripts/
└── README.md

## Steps to Reproduce  
1. Assess and clean dataset using Power Query  
2. Perform data transformation and validation  
3. Build star schema data model  
4. Create DAX measures for KPIs  
5. Develop Power BI dashboard (4 pages)  
6. Export reports and prepare analysis report  


## Key Insights / Learnings  

- **Profit vs Revenue Gap:**  
Revenue shows consistent growth, but profit does not increase at the same rate, indicating margin inefficiencies.  

- **Product Dependency:**  
Women’s Apparel is the top-performing category, contributing the majority of revenue and profit, making the business highly dependent on a single segment.  

- **Geographic Concentration:**  
Revenue is heavily concentrated in one region (New York), with significantly lower contributions from other regions, highlighting expansion opportunities.  

- **Retailer Dependency:**  
A small number of retailers contribute a large portion of total sales volume, creating potential business risk.  

- **Discount Impact on Profitability:**  
Higher discount levels negatively impact profit. A critical threshold is observed around **30% discount**, beyond which profitability drops sharply.  
