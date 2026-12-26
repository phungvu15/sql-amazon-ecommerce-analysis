# E-commerce Delivery & Customer Analysis


[amazon e-commerce.sql](https://github.com/user-attachments/files/36856015/amazon.e-commerce.sql)


**SQL analysis of 99K e-commerce orders: how late deliveries hurt reviews, where delivery fails, and how many customers come back.**

 <img width="965" height="780" alt="dashboard" src="https://github.com/user-attachments/assets/63e5a843-cb85-4aa5-be62-c5eb35aa21fe" />


## Business problem
Head of operations at a Brazilian online marketplace: customer reviews are slipping. They suspect delivery problems and want to know where deliveries fail, how much it hurts satisfaction, and whether customers return.

## Business questions
1. How does a late delivery change the review score?
2. Which states have the worst late-delivery rates?
3. How does revenue trend month by month, and what is month-over-month growth?
4. What share of customers buy more than once?
5. Which product categories bring the most revenue?

## Dataset
- Source: [Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- ~99K orders, 2016–2018, in 9 related tables (orders, items, customers, payments, reviews, products, sellers…)

## Tools
- SQL
- Excel

## Process
1. **Install PostgreSQL and load the data** — created tables and imported the CSVs into PostgreSQL.
2. **Check data quality first** — counted rows, nulls and date ranges before analyzing.
3. **Late deliveries vs. review scores** — joined orders and reviews with a CTE and a CASE flag for late orders.
4. **Where deliveries fail** — ranked states by late-delivery rate with a minimum order count.
5. **Monthly revenue and growth** — used DATE_TRUNC and the LAG window function for month-over-month growth.
6. **Repeat customers, then present** — measured the repeat-purchase rate and charted all results in Excel.

## Key insights
- About 8% of delivered orders arrive late, and late orders average 2.57 stars vs 4.29 on time.
- Northeastern states (AL, MA, PI, CE, SE) are late 15–24% of the time vs about 6% in São Paulo.
- Revenue grew strongly through 2017, with a 53% jump in November (Black Friday).
- Only about 3% of customers place a second order.

## Recommendations
- Re-set delivery estimates or add carrier capacity for the northeastern states first.
- Proactively message customers when an order will be late; it’s cheaper than a 1-star review.
- Start a second-purchase campaign (coupon after first delivery) to lift the 3% repeat rate.

## Repository structure
```
sql-olist-ecommerce-analysis/
├── data/
│   └── README.md          # link to Kaggle (files are too big)
├── sql/
│   ├── 01_create_tables.sql
│   ├── 02_data_quality.sql
│   ├── 03_delivery_vs_reviews.sql
│   ├── 04_late_by_state.sql
│   ├── 05_monthly_revenue.sql
│   └── 06_repeat_customers.sql
├── results/               # CSV output of each query
├── images/
│   └── dashboard.png
└── README.md
```

## How to use
1. Download the dataset from the link above (or use the files in `data/`).
2. Run the files in `[amazon e-commerce.sql](https://github.com/user-attachments/files/36855993/amazon.e-commerce.sql)` in order in MySQL Order status mix

	

## Author
Phung Vu · [LinkedIn](https://www.linkedin.com/in/PhungVu) · chloevu1553@icloud.com
