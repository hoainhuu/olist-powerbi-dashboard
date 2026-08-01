# Olist E-commerce Power BI Dashboard

## Project Overview

This project analyzes the Brazilian Olist e-commerce dataset using Power BI.  
The dashboard was designed to answer key business questions related to logistics performance, seller activity, GMV growth, freight costs, and customer experience.

The report contains four main dashboard pages:

1. Operations & Logistics
2. Seller Performance
3. GMV & Commercial Performance
4. Customer Experience

---

## Business Questions

This project focuses on the following questions:

- Where do delivery delays occur?
- Do delays occur before or after seller handover?
- Is Olist overly dependent on a small group of major sellers?
- How active is the seller network?
- Which product categories generate the most GMV?
- Which categories are growing or declining?
- Where are freight costs disproportionately high?
- What drives 1–2-star ratings?
- How strongly are delivery delays associated with customer satisfaction?

---

## Dashboard Pages

### 1. Operations & Logistics

This page analyzes delivery performance across the Olist marketplace.

Main metrics and analyses include:

- Total orders
- Late delivery rate
- Average delivery time
- Average seller processing time
- Average post-handover delivery time
- Late delivery rate by state
- Delay timing before and after seller handover

<img width="1127" height="637" alt="Operations   logistics" src="https://github.com/user-attachments/assets/38276527-2350-4e39-acfc-af147a84c4d2" />

#### Key Insight

The overall late delivery rate is **8.11%**, with Alagoas recording the highest rate at **23.93%**. Across the states with the highest late-delivery rates, approximately **74%–85%** of late deliveries occur after seller handover, indicating that post-handover logistics is the primary area requiring improvement.

---

### 2. Seller Performance

This page evaluates the size, activity, and GMV contribution of the seller network.

Main metrics and analyses include:

- Total sellers
- Sellers with only 1–5 orders
- Sellers inactive during the final 90 days of the dataset
- Seller distribution by order volume
- Seller activity status
- GMV contribution of the top 50 sellers

<img width="1132" height="627" alt="Seller Performance" src="https://github.com/user-attachments/assets/da86c086-9b36-441d-a1c6-30cf22f31a14" />

#### Key Insight

Approximately **46.2%** of sellers generated only 1–5 orders, while **51.8%** recorded no orders during the final 90 days of the dataset. The top 50 sellers contributed approximately **35% of total GMV**, suggesting that low seller activity—not excessive dependence on a few major sellers—is the primary seller-network risk.

> Low-volume and inactive seller groups may overlap because they are based on different conditions.

---

### 3. GMV & Commercial Performance

This page identifies the product categories driving GMV and evaluates category growth and freight-cost pressure.

Main metrics and analyses include:

- Total product GMV
- Freight-to-price ratio
- Freight share of total customer spending
- Items with freight costs exceeding 50% of product price
- Product GMV by category
- Fastest-growing and declining categories
- Freight-to-price ratio by category
- Freight-to-price ratio by state

<img width="1130" height="630" alt="GMV   Commercial Optimization" src="https://github.com/user-attachments/assets/aba0c7f8-1dec-47a9-971d-7616dc9d4afd" />

#### Key Insight

Health & Beauty and Watches & Gifts are the largest GMV contributors. Construction Tools and Home Appliances recorded strong six-month growth, while selected categories showed declining performance. Freight costs remain disproportionately high in categories such as Home Comfort 2 and Flowers, as well as in several northern and northeastern states.

Category growth was calculated by comparing the most recent six complete months with the preceding six-month period.

---

### 4. Customer Experience

This page examines the factors associated with customer dissatisfaction and low review scores.

Main metrics and analyses include:

- Average review score
- Reviewed orders
- Low-rating orders
- Low-rating rate
- Late delivered orders
- Low-rating rate by delivery delay band
- Average review score by delivery delay band
- Customer retention overview
- Complaint reasons
- Categories with the highest low-rating rates

<img width="1131" height="626" alt="Customer Experience" src="https://github.com/user-attachments/assets/276a302a-8997-43e3-9378-cacd69f81f03" />

#### Key Insight

Delivery delays are strongly associated with poor customer ratings. The low-rating rate increases from approximately **9.3%** for on-time deliveries to around **80%** for orders delayed by eight days or more. Delivery delay and product quality are the leading complaint reasons.

Low ratings are defined as reviews with a score of **1 or 2 stars**.

Category-level low-rating analysis only includes categories with a sufficient number of reviewed orders to avoid conclusions based on very small samples.

---

## Main Findings

- Olist recorded an overall late delivery rate of **8.11%**.
- Late deliveries are concentrated in selected states.
- Most delays in high-risk states occur after seller handover.
- A large proportion of sellers generate very few orders or become inactive.
- GMV is not excessively concentrated among the top 50 sellers.
- Health & Beauty and Watches & Gifts are the largest GMV contributors.
- Several categories have freight costs that are high relative to product prices.
- Delivery delays are strongly associated with lower review scores.
- Improving delivery reliability, product quality, and seller engagement should be key business priorities.

---

## Tools and Technologies

- Power BI Desktop
- Power Query
- DAX
- Data modeling
- Data cleaning
- Data transformation
- Business intelligence
- Data visualization

---

## Data Model

The dashboard uses multiple related Olist tables, including:

- Orders
- Order items
- Order reviews
- Products
- Sellers
- Customers
- Payments
- Geolocation
- Product category translation

The tables were connected through keys such as:

- `order_id`
- `product_id`
- `seller_id`
- `customer_id`
- `customer_unique_id`

---

## Repository Structure

```text
olist-powerbi-dashboard
│
├── Olist_PowerBI_Dashboard.pbix
├── README.md
└── images
    ├── operations-logistics.png
    ├── seller-performance.png
    ├── gmv-commercial.png
    └── customer-experience.png
```
