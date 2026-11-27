# India E-Commerce Analytics: Revenue, Returns and Delivery Dashboard

An end-to-end data analyst portfolio project. I cleaned raw e-commerce transaction data in Python and built a three-page Power BI dashboard that shows where an online retailer makes money, loses money on returns, and misses its delivery promises.

**Reporting window:** January 2024 to May 2025 (17 months) | **Currency:** INR (₹)

---

## The Business Problem

Sales jump during festive promotions, but leadership had no single view that connects revenue, customer returns and last-mile delivery. Three problems stand out in the data:

- **Refund leakage:** ₹19M was paid out in refunds, about ₹2,066 per returned item.
- **Late deliveries:** 24.19% of delivered orders missed the promised delivery date. The rate rose to 40.06% in the October 2024 festive peak and reached 32.45% to 36.65% in Tier 3 cities.
- **Orders lost before delivery:** 4.31% of orders were cancelled and 1.33% were returned to origin (RTO). Every RTO order was a Cash on Delivery (COD) order.

## Business Questions

1. How have monthly revenue, order volume and order status changed across regions and categories?
2. Which categories and discount bands cause the most returns and refund losses, and why do customers return items?
3. What is the late delivery rate, and how does it differ by city tier, courier partner and month?
4. How are orders split across payment methods, and where are cancellations and RTO risk concentrated?
5. What practical actions can reduce Tier 3 delays, festive-season breakdowns, discount-driven returns and COD losses?

---

## Key Findings

**Revenue and orders**
- The dataset holds about 39K orders from about 10K customers, with ₹241.45M in gross sales. Gross sales include cancelled, RTO and returned items.
- Mobiles (₹107M) and Electronics (₹77M) bring in roughly three-quarters of gross sales.
- October 2024 was the peak month, with order volume about double a normal month.

**Returns and refunds**
- 20.93% of orders had at least one returned item.
- Fashion has the highest return rates: Women 27.71%, Men 24.79% and Footwear 22.85%. Mobiles is only 6.75%.
- Returns rise sharply with discounts: 2.85% with no discount, 5.70% for 1-15%, 10.43% for 16-30% and 24.13% above 30%.
- The top return reasons are "Quality not as expected", "Size too small" and "Size too large".

**Delivery**
- Tier 3 cities are late far more often (32.45% to 36.65%) than Tier 1 and Tier 2 (about 20% to 24%). The courier matters much less than the city tier.
- Late deliveries peaked at 40.06% in October 2024.
- Average delivery time is 2.8 days.

**Cancellations and RTO**
- All RTO orders came from Cash on Delivery, which has a 4.45% RTO rate. Every other payment method has none.
- UPI (16.5K orders) and COD (11.6K orders) are the two biggest payment methods.

## Recommendations

- **Tier 3 delivery:** pilot moving more Tier 3 volume to Courier C, which has the lowest Tier 3 late rate (32.45%), and review last-mile coverage in Tier 3 cities.
- **Festive season:** add 3PL capacity before Q4 so delivery does not break down during sales.
- **Returns:** limit deep discounts on fashion items and add better size guides and fit information.
- **COD risk:** add verification for high-value COD orders, and encourage prepaid payment.

---

## Tools and Skills

| Area | Tools |
| --- | --- |
| Data cleaning | Python (pandas, numpy) |
| Data modelling and measures | Power BI Desktop, DAX (DISTINCTCOUNT, CALCULATE, AVERAGEX, DIVIDE) |
| Visualisation | Power BI (3 pages, global slicers for Order Period, Region and Category) |
| Documentation | Business Requirements Document, project case study |

## Data and Method

**Dataset:** `ecommerce_clean_items`, a cleaned item-level table (about 70,900 rows and 57 columns) covering orders, customers, products, delivery, returns and refunds.

**Steps**
1. Cleaned and validated the raw data in Python: standardised column headers, parsed dates, handled missing values and checked category, region and status fields.
2. Exported the validated table and loaded it into Power BI.
3. Handled flag columns that were exported as text (for example, `is_late_delivery` as "1.0", "0.0" and "False") with explicit text comparison in DAX.
4. Wrote order-level measures using `DISTINCTCOUNT(order_id)`, so an order with several items is counted once and rates are not inflated.
5. Reconciled every visual across slicer combinations.

**Metric definitions**
- **Late Delivery %:** delivered orders that missed the promised date / all delivered orders.
- **Return Rate %:** orders with at least one returned item / all orders.
- **Cancellation Rate % and RTO Rate %:** cancelled (or RTO) orders / all distinct orders.
- **Average Refund:** total refund amount / number of returned items.

## Limitations

- 2025 contains only January to May, so do not compare annual totals for 2024 and 2025 directly.
- Findings are based on historical records only. Weather, carrier disruptions and off-platform marketing campaigns were not recorded.
- Gross sales include cancelled, RTO and returned items, so they are higher than net revenue.

## Repository Structure

```
├── data/            # ecommerce_clean_items.csv
├── notebooks/       # Python data cleaning
├── powerbi/         # .pbix dashboard file
├── docs/            # Business Requirements Document
├── images/          # Dashboard screenshots
└── README.md
```

## About Me

I am Swati Singhal, an aspiring data analyst focusing on analytics roles in E-commerce and retail. I am building a portfolio of end-to-end projects in Excel, SQL, Python and Power BI.
- LinkedIn: [swati-singhal-7749b2238]
- Email: [swatisinghal981@gmail.com]
