# Sales Analysis Project

## Background Overview

This project analyzes sales data for an electronics retailer over the year 2019.
The dataset consists of monthly sales records from January to December,
including details such as order ID, product, quantity ordered, price per unit,
order date, and purchase address. The goal is to derive actionable insights into
sales performance, product trends, geographic patterns, customer behavior, and
operational efficiencies to support strategic business decisions.

The analysis was conducted using Python programming language with libraries like
Pandas for data manipulation, and visualizations were created in Jupyter
Notebook. Additionally, Power BI was utilized for interactive dashboards to
present key findings.

## Executive Summary

The analysis reveals a total revenue of approximately $34.5 million generated in
2019, with significant month-over-month growth peaking in December. Key products
like MacBook Pro Laptop and iPhone X drive the highest revenue, while
accessories such as AAA Batteries contribute to volume. Geographic insights
highlight San Francisco and Los Angeles as top markets, with Boston showing a
bias towards headphones. Customer segmentation identifies premium buyers
focusing on high-ticket items, and operational analysis uncovers peak sales
hours and potential fraud patterns. Overall, the business demonstrates strong
performance with opportunities for targeted marketing and pricing strategies.

## Insights Deep Dive

### Sales Performance

- **Total Revenue and Growth**: $34.5 million in revenue, with month-over-month
  growth rates showing peaks in holiday months (e.g., December at 20% growth).
- **Peak Hours and Days**: Sales spike between 11 AM - 1 PM and 6 PM - 8 PM,
  with higher revenue on weekdays compared to weekends.
- **Projected Revenue**: Based on current trends, next quarter revenue is
  projected at $10.2 million, assuming linear growth.

### Product Insights

- **Top Products**: MacBook Pro Laptop leads in revenue ($8.0M), while AAA
  Batteries (4-pack) tops in volume (31,017 units).
- **Price Elasticity**: Negative correlation between price and quantity;
  higher-priced items sell fewer units but contribute more to revenue.
- **Frequently Bought Together**: iPhone and Lightning Charging Cable are often
  purchased as bundles (Market Basket Analysis using Apriori algorithm).
- **Seasonal Trends**: Wired Headphones peak in November-December, while
  monitors see steady sales year-round.
- **Category Contribution**: Low-cost accessories (e.g., cables) account for 60%
  of volume but only 20% of revenue, versus high-ticket items (phones, laptops)
  at 40% volume and 70% revenue.

### Geographic Analysis

- **Top Markets**: San Francisco generates $8.2M (24% of total), followed by Los
  Angeles ($5.5M).
- **Geographic Bias**: Boston customers prefer headphones (15% above average),
  while Dallas leans towards monitors.
- **Customer Segmentation**: RFM analysis segments customers into Champion
  (VIP), Loyal, At Risk, and Lost categories; premium customers (top 20%)
  account for 50% of revenue; budget segment focuses on accessories.
- **Storefront Opportunities**: Clustering analysis suggests potential new
  stores in high-density areas like Portland and Austin.

### Operational Insights

- **Purchase Time Impact**: Multi-item orders are 30% more likely during peak
  hours (11 AM - 1 PM).
- **Price Increase Impact**: A 10% price hike on top 3 products (MacBook,
  iPhone, ThinkPad) could increase revenue by $2.1M but reduce volume by 5%.
- **Fraud Detection**: 2% of orders show duplicate Order IDs, indicating
  potential fraud.
- **Unique Customers**: Approximately 75,000 unique customers based on address
  proxies.

## Recommendations

1. **Optimize Pricing and Promotions**: Implement dynamic pricing for
   high-ticket items during peak months, and bundle low-cost accessories with
   premium products to boost revenue.
2. **Targeted Marketing**: Focus campaigns on top markets (San Francisco, Los
   Angeles) and product biases (e.g., promote headphones in Boston).
3. **Expand Operations**: Open new stores in Portland and Austin based on
   clustering insights, and enhance weekend promotions to balance
   weekday/weekend sales.
4. **Customer Retention**: Develop loyalty programs for premium customers and
   re-engagement strategies for at-risk segments.
5. **Fraud Prevention**: Integrate Order ID validation and monitoring systems to
   reduce fraudulent activities.
6. **Inventory Management**: Stock seasonal products (e.g., headphones in Q4)
   and monitor price elasticity to maintain optimal inventory levels.

## Tools Used

- **Python**: Core programming language for data processing and analysis.
- **Pandas**: Library for data manipulation and cleaning.
- **Jupyter Notebook**: Interactive environment for code execution and
  visualization.
- **Power BI**: Tool for creating interactive dashboards and advanced
  visualizations.

## Dashboards

To visualize the insights interactively, three Power BI dashboards were
developed:

- **Main Dashboard**: An overview dashboard summarizing key metrics such as
  total revenue, month-over-month growth, top products, and geographic
  performance.
- **Drill-Through by Product**: Allows users to dive deeper into
  product-specific data, including sales volume, revenue contribution, seasonal
  trends, and price elasticity for individual products.
- **Drill-Through by City**: Enables exploration of city-level insights, such as
  market value, geographic biases, customer segmentation, and potential
  storefront opportunities.

Screenshots of the dashboards are available in the `images/` folder
(Dashboard_image_1.png, Dashboard_image_2.png, Dashboard_image_3.png).

For detailed code and visualizations, refer to the `Yearly_sales_analysis.ipynb`
notebook.
