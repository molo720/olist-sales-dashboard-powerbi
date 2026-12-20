# Olist E-commerce Sales Dashboard (Power BI)

![Dashboard](dashboard.png)

## Questions
1. How has revenue changed over time?
2. Which product categories sell the most items, and which earn the most?
3. Do late deliveries lead to worse customer reviews?

## Data
Brazilian E-Commerce Public Dataset by Olist (Kaggle): 99,441 orders, analysed in Power BI Desktop. Tables used: orders, order items, products, category translations (Portuguese to English) and order reviews, joined through `order_id`, `product_id` and `product_category_name`.

## Method
- Loaded six CSV files into Power BI and fixed the header row of the translation table.
- Built relationships between the tables (one order to many items, one product to many items).
- Created two calculated columns on the orders table:
  - `Delivery Delay Days`: delivered date minus promised date (positive means late).
  - `Delivery Status`: "Late" if the delay is above 0, otherwise "On time".
- Built six visuals: revenue card, monthly revenue line chart, category bar charts (revenue, items sold, average price), a late vs on-time donut chart, and a review score comparison.

## Findings
- Total product revenue is about 13.59 million (Brazilian reais, item prices only, excluding delivery fees).
- Monthly revenue grew steadily from late 2016 through 2017, reached about 1.0 million in November 2017, and stayed between roughly 0.85 and 1.0 million a month from January to August 2018.
- **health_beauty** earned the most revenue (about 1.25 million), followed by watches_gifts (about 1.2 million) and bed_bath_table (about 1.0 million).
- **bed_bath_table** sold the most items (about 11,000), ahead of health_beauty (about 9,600) and sports_leisure (about 8,600).
- **watches_gifts** has the highest average item price (about 200). It earns a lot from fewer sales, ranking second for revenue but only seventh for items sold.
- About 6.8% of delivered orders arrive late (6.57% of all orders). Late orders average a review score of **2.27**, compared with **4.29** for on-time orders, a gap of **2.02 points** on a 5-point scale.

## Recommendations
1. **Focus on the late orders, not on delivery in general.** Only about 7% of orders arrive late, but they lose about 2 review points. Find which sellers and regions cause most of the late deliveries and fix those first.
2. **Warn customers early.** Contact customers whose orders are running late before they leave a review, with an updated date or a small apology.
3. **Treat "best category" as two questions.** Promote health_beauty, which ranks well on revenue, items sold and price, and consider whether high-priced categories such as watches_gifts deserve extra marketing since each sale is worth more.

## Limitations
- The data thins out after August 2018 (mostly canceled orders), so the final drop in monthly revenue is not a real sales collapse.
- Revenue uses item prices only and does not include delivery fees.
- The data shows that late delivery and low review scores go together. It does not prove that one causes the other.
- The category charts show the 10 categories with the most items sold, not all categories.

## Files
- `olist-sales-dashboard.pbix`: the Power BI report
- `dashboard.png`: screenshot of the dashboard
