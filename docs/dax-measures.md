# DAX Measures

## Operations & Logistics

This page evaluates delivery performance, identifies geographic concentrations of late deliveries, and separates delays occurring before and after seller handover.

---

### Total Orders

```DAX
Total Orders =
DISTINCTCOUNT(Orders[Order ID])
```

**Purpose:** Counts the total number of orders.

**Used in:** KPI card – `Total Orders`

Expected dashboard result:

```text
99,441
```

---

### Delivered Orders

```DAX
Delivered Orders =
CALCULATE(
    [Total Orders],
    FILTER(
        Orders,
        NOT ISBLANK(Orders[Delivered Date])
    )
)
```

**Purpose:** Counts orders that have an actual customer delivery date.

This measure is used as the denominator when calculating the late delivery rate.

---

### Late Orders

```DAX
Late Orders =
CALCULATE(
    [Total Orders],
    FILTER(
        Orders,
        NOT ISBLANK(Orders[Delivered Date]) &&
        NOT ISBLANK(Orders[Estimated Delivery Date]) &&
        Orders[Delivered Date] > Orders[Estimated Delivery Date]
    )
)
```

An order is considered late when:

```text
Delivered Date > Estimated Delivery Date
```

---

### Late Delivery Rate

```DAX
Late Delivery Rate =
DIVIDE(
    [Late Orders],
    [Delivered Orders],
    0
)
```

**Purpose:** Measures the percentage of completed deliveries that arrived later than the estimated delivery date.

**Used in:**

- KPI card – `Late Delivery Rate`
- Geographic Distribution of Late Delivery Rate
- Top 10 States by Late Delivery Rate

Expected overall result:

```text
8.11%
```

---

### Average Delivery Time

```DAX
Avg. Delivery Time =
AVERAGEX(
    FILTER(
        Orders,
        NOT ISBLANK(Orders[Purchase Date]) &&
        NOT ISBLANK(Orders[Delivered Date])
    ),
    DATEDIFF(
        Orders[Purchase Date],
        Orders[Delivered Date],
        DAY
    )
)
```

**Purpose:** Calculates the average number of days from order purchase to customer delivery.

```text
Purchase Date
      ↓
Delivered Date
```

**Used in:** KPI card – `Avg. Delivery Time`

Expected dashboard result:

```text
12.50 days
```

---

### Average Seller Processing Days

```DAX
Avg. Seller Processing Days =
AVERAGEX(
    FILTER(
        Orders,
        NOT ISBLANK(Orders[Approved Date]) &&
        NOT ISBLANK(Orders[Carrier Handover Date])
    ),
    DATEDIFF(
        Orders[Approved Date],
        Orders[Carrier Handover Date],
        DAY
    )
)
```

**Purpose:** Measures how long the seller takes to process an approved order and hand it over to the logistics carrier.

```text
Approved Date
      ↓
Carrier Handover Date
```

**Used in:** KPI card – `Avg. Seller Processing Days`

Expected dashboard result:

```text
2.75 days
```

---

### Average Post-Handover Time

```DAX
Avg. Post-Handover Time =
AVERAGEX(
    FILTER(
        Orders,
        NOT ISBLANK(Orders[Carrier Handover Date]) &&
        NOT ISBLANK(Orders[Delivered Date])
    ),
    DATEDIFF(
        Orders[Carrier Handover Date],
        Orders[Delivered Date],
        DAY
    )
)
```

**Purpose:** Measures the average time required for logistics delivery after the seller has handed the order to the carrier.

```text
Carrier Handover Date
        ↓
Delivered Date
```

**Used in:** KPI card – `Avg. Post-Handover Time`

Expected dashboard result:

```text
9.29 days
```

---

## Delay Stage Classification

The dashboard separates late orders into two delay stages:

```text
Late Seller Handover
Delay After Seller Handover
```

A calculated column can be used:

```DAX
Delay Stage =
IF(
    NOT ISBLANK(Orders[Delivered Date]) &&
    NOT ISBLANK(Orders[Estimated Delivery Date]) &&
    Orders[Delivered Date] > Orders[Estimated Delivery Date],

    IF(
        NOT ISBLANK(Orders[Carrier Handover Date]) &&
        Orders[Carrier Handover Date] > Orders[Estimated Delivery Date],

        "Late Seller Handover",
        "Delay After Seller Handover"
    ),

    BLANK()
)
```

The classification interprets late orders as follows:

```text
Carrier Handover > Estimated Delivery
        →
Late Seller Handover

Carrier Handover <= Estimated Delivery
but Delivered > Estimated Delivery
        →
Delay After Seller Handover
```

**Used in:** `Delay Timing Among Late Orders by State`

---

## Visual Configuration

### Geographic Distribution of Late Delivery Rate

```text
Location:
Customers[Customer State]

Value:
[Late Delivery Rate]
```

This visual identifies geographic concentrations of delivery delays.

---

### Top 10 States by Late Delivery Rate

```text
Axis:
Customers[Customer State]

Value:
[Late Delivery Rate]

Visual Filter:
Top N = 10
By value = [Late Delivery Rate]
```

This visual ranks the states with the highest proportion of late deliveries.

---

### Delay Timing Among Late Orders by State

Use a **100% Stacked Bar Chart**.

```text
Y-axis:
Customers[Customer State]

Legend:
Orders[Delay Stage]

Values:
[Late Orders]
```

The visual compares the proportion of late orders attributable to:

```text
Delay After Seller Handover
vs.
Late Seller Handover
```

## The dashboard indicates that approximately **74%–85% of late deliveries among the top affected states occur after seller handover**, suggesting that downstream logistics is the dominant source of delay.

## Seller Performance

This dashboard evaluates seller participation, seller activity, order-volume distribution, and the concentration of GMV among top-performing sellers.

The page answers the following business question:

> **Is Olist overly dependent on major sellers, and how active is its seller network?**

---

### Total Sellers

```DAX
Total Sellers =
DISTINCTCOUNT(OrderItems[Seller ID])
```

**Purpose:** Counts the number of sellers that actually generated at least one order in the marketplace.

The measure is calculated from `OrderItems` rather than the `Sellers` master table because the dashboard focuses on sellers with transactional activity.

**Used in:** KPI card – `Total Sellers`

Expected dashboard result:

```text
3,053
```

---

### Total GMV

```DAX
Total GMV =
SUM(OrderItems[Price])
```

**Purpose:** Calculates the total merchandise value generated by products sold through the marketplace.

Freight charges are excluded because this dashboard uses product sales value as GMV.

**Used in:**

- KPI card – `Total GMV`
- Top 50 Sellers: GMV and Cumulative Contribution

Expected dashboard result:

```text
13.49M
```

---

## Seller Order Volume

### Sellers with 1–5 Orders

```DAX
Sellers with 1-5 Orders =
VAR SellerOrders =
    ADDCOLUMNS(
        VALUES(OrderItems[Seller ID]),
        "OrderCount",
            CALCULATE(
                DISTINCTCOUNT(OrderItems[Order ID])
            )
    )
RETURN
COUNTROWS(
    FILTER(
        SellerOrders,
        [OrderCount] >= 1 &&
        [OrderCount] <= 5
    )
)
```

**Purpose:** Counts sellers that generated between one and five distinct orders during the dataset period.

**Used in:** KPI card – `Sellers with 1–5 Orders`

Expected dashboard result:

```text
1,411
```

---

### Sellers with 1–5 Orders %

```DAX
Sellers with 1-5 Orders % =
DIVIDE(
    [Sellers with 1-5 Orders],
    [Total Sellers],
    0
)
```

**Purpose:** Measures the share of transactional sellers that generated only one to five orders.

Expected dashboard result:

```text
46.2%
```

---

### Sellers with 1–5 Orders Display

```DAX
Sellers with 1-5 Orders Display =
FORMAT(
    [Sellers with 1-5 Orders],
    "#,0"
)
&
" (" &
FORMAT(
    [Sellers with 1-5 Orders %],
    "0.0%"
)
& ")"
```

**Purpose:** Combines the seller count and seller percentage into a single text measure for the KPI card.

Expected dashboard result:

```text
1,411 (46.2%)
```

---

## Seller Distribution by Order Volume

A disconnected helper table is used to define the seller order-volume bands.

### Seller Order Band

```DAX
Seller Order Band =
DATATABLE(
    "Order Band", STRING,
    "Sort Order", INTEGER,
    {
        {"1–5 orders", 1},
        {"6–20 orders", 2},
        {"21–50 orders", 3},
        {"More than 50", 4}
    }
)
```

`Sort Order` should be used to sort `Order Band` in the intended sequence.

---

### Sellers by Order Band

```DAX
Sellers by Order Band =
VAR SelectedBand =
    SELECTEDVALUE(
        'Seller Order Band'[Order Band]
    )

VAR SellerOrders =
    ADDCOLUMNS(
        VALUES(OrderItems[Seller ID]),
        "OrderCount",
            CALCULATE(
                DISTINCTCOUNT(OrderItems[Order ID])
            )
    )

RETURN
COUNTROWS(
    FILTER(
        SellerOrders,

        SWITCH(
            SelectedBand,

            "1–5 orders",
                [OrderCount] >= 1 &&
                [OrderCount] <= 5,

            "6–20 orders",
                [OrderCount] >= 6 &&
                [OrderCount] <= 20,

            "21–50 orders",
                [OrderCount] >= 21 &&
                [OrderCount] <= 50,

            "More than 50",
                [OrderCount] > 50,

            FALSE()
        )
    )
)
```

**Purpose:** Counts sellers within the currently selected order-volume band.

**Used in:** `Seller Distribution by Order Volume`

---

## Seller Activity in the Final 90 Days

The end of the observation period is determined dynamically from the latest purchase date in the dataset.

### Dataset Max Purchase Date

```DAX
Dataset Max Purchase Date =
CALCULATE(
    MAX(Orders[Purchase Date]),
    ALL(Orders)
)
```

**Purpose:** Returns the latest purchase date available in the complete dataset.

This date acts as the reference point for the final 90-day activity window.

---

### Active Sellers in Last 90 Days

```DAX
Active Sellers in Last 90 Days =
VAR MaxDate =
    [Dataset Max Purchase Date]

VAR StartDate =
    MaxDate - 89

RETURN
CALCULATE(
    DISTINCTCOUNT(OrderItems[Seller ID]),

    FILTER(
        ALL(Orders[Purchase Date]),
        Orders[Purchase Date] >= StartDate &&
        Orders[Purchase Date] <= MaxDate
    )
)
```

**Purpose:** Counts sellers that generated at least one order during the final 90 days of the dataset.

Expected dashboard result:

```text
1,471
```

---

### Inactive Sellers – Final 90 Days

```DAX
Inactive Sellers - Final 90 Days =
[Total Sellers]
-
[Active Sellers in Last 90 Days]
```

**Purpose:** Counts sellers that had historical transactional activity but generated no orders during the final 90 days of the dataset.

Expected dashboard result:

```text
1,582
```

---

### Inactive Sellers – Final 90 Days %

```DAX
Inactive Sellers - Final 90 Days % =
DIVIDE(
    [Inactive Sellers - Final 90 Days],
    [Total Sellers],
    0
)
```

Expected dashboard result:

```text
51.8%
```

---

### Inactive Sellers – Final 90 Days Display

```DAX
Inactive Sellers - Final 90 Days Display =
FORMAT(
    [Inactive Sellers - Final 90 Days],
    "#,0"
)
&
" (" &
FORMAT(
    [Inactive Sellers - Final 90 Days %],
    "0.0%"
)
& ")"
```

**Used in:** KPI card – `Inactive Sellers – Final 90 Days`

Expected dashboard result:

```text
1,582 (51.8%)
```

---

## Seller Activity Status

A disconnected helper table is used to display active and inactive seller counts in the same visual.

### Seller Activity Status

```DAX
Seller Activity Status =
DATATABLE(
    "Activity Status", STRING,
    "Sort Order", INTEGER,
    {
        {"Inactive 90+ days", 1},
        {"Active in last 90 days", 2}
    }
)
```

---

### Sellers by Activity Status

```DAX
Sellers by Activity Status =
SWITCH(
    SELECTEDVALUE(
        'Seller Activity Status'[Activity Status]
    ),

    "Active in last 90 days",
        [Active Sellers in Last 90 Days],

    "Inactive 90+ days",
        [Inactive Sellers - Final 90 Days]
)
```

**Purpose:** Returns the appropriate seller count according to the activity-status category selected by the visual.

**Used in:** `Seller Activity in the Final 90 Days`

---

## Seller GMV Analysis

### Seller GMV

```DAX
Seller GMV =
SUM(OrderItems[Price])
```

**Purpose:** Calculates GMV generated by the seller currently in filter context.

---

### Seller GMV Rank

```DAX
Seller GMV Rank =
RANKX(
    ALLSELECTED(OrderItems[Seller ID]),
    [Seller GMV],
    ,
    DESC,
    DENSE
)
```

**Purpose:** Ranks sellers from highest to lowest GMV while respecting report-level selections.

---

### Show Top 50 Seller

```DAX
Show Top 50 Seller =
IF(
    [Seller GMV Rank] <= 50,
    1,
    0
)
```

**Purpose:** Provides a visual-level filter for displaying only the top 50 sellers by GMV.

The visual should be filtered using:

```text
Show Top 50 Seller = 1
```

---

## Cumulative Seller GMV

### Cumulative Seller GMV

```DAX
Cumulative Seller GMV =
VAR CurrentSellerGMV =
    [Seller GMV]

RETURN
CALCULATE(
    [Total GMV],

    FILTER(
        ALLSELECTED(OrderItems[Seller ID]),
        [Seller GMV] >= CurrentSellerGMV
    )
)
```

**Purpose:** Calculates cumulative GMV from the highest-GMV seller down to the current seller.

---

### Cumulative Seller GMV %

```DAX
Cumulative Seller GMV % =
DIVIDE(
    [Cumulative Seller GMV],

    CALCULATE(
        [Total GMV],
        ALLSELECTED(OrderItems[Seller ID])
    ),

    0
)
```

**Purpose:** Calculates the cumulative percentage of total GMV contributed by sellers ranked from highest to lowest GMV.

**Used in:** Line component of `Top 50 Sellers: GMV and Cumulative Contribution`

The dashboard indicates that the top 50 sellers contribute approximately:

```text
35% of total GMV
```

This suggests that GMV is not excessively concentrated among only a small group of sellers.

---

## Visual Configuration

### Seller Distribution by Order Volume

Use a **Column Chart**.

```text
X-axis:
'Seller Order Band'[Order Band]

Y-axis:
[Sellers by Order Band]
```

Sort:

```text
Seller Order Band[Order Band]
by
Seller Order Band[Sort Order]
```

The chart groups sellers into:

```text
1–5 orders
6–20 orders
21–50 orders
More than 50 orders
```

---

### Seller Activity in the Final 90 Days

Use a **Bar Chart**.

```text
Y-axis:
'Seller Activity Status'[Activity Status]

X-axis:
[Sellers by Activity Status]
```

The chart compares:

```text
Inactive 90+ days
vs.
Active in last 90 days
```

---

### Top 50 Sellers: GMV and Cumulative Contribution

Use a **Line and Clustered Column Chart**.

```text
X-axis:
OrderItems[Seller ID]

Column Y-axis:
[Seller GMV]

Line Y-axis:
[Cumulative Seller GMV %]
```

Visual-level filter:

```text
[Show Top 50 Seller] = 1
```

Sort:

```text
[Seller GMV]
Descending
```

Format the secondary Y-axis as percentage.

---

## Seller Performance Interpretation

The dashboard shows that:

```text
46.2% of sellers generated only 1–5 orders.
51.8% of sellers generated no orders during the final 90 days.
The top 50 sellers contributed approximately 35% of total GMV.
```

These findings suggest that the primary seller-network risk is **low seller activity and retention**, rather than excessive dependence on a small number of dominant sellers.

## A large proportion of sellers either transact infrequently or become inactive toward the end of the observation period, while GMV remains relatively distributed across the broader seller network.

## GMV & Commercial Optimization

This dashboard evaluates category-level GMV contribution, category growth trends, and freight-cost pressure across products and customer locations.

The page answers the following business question:

> **Which categories drive GMV, which are growing or declining, and where are freight costs disproportionately high?**

---

### Product GMV

```DAX
Product GMV =
SUM(OrderItems[Price])
```

**Purpose:** Calculates the total merchandise value generated from product sales.

Freight cost is excluded from Product GMV.

**Used in:**

- KPI card – `Product GMV`
- Product GMV by Category
- Category growth calculations

Expected dashboard result:

```text
13.49M
```

---

## Freight Cost Measures

### Total Freight

```DAX
Total Freight =
SUM(OrderItems[Freight Value])
```

**Purpose:** Calculates the total freight cost charged across all order items.

---

### Freight-to-Price Ratio

```DAX
Freight-to-Price Ratio =
DIVIDE(
    [Total Freight],
    [Product GMV],
    0
)
```

**Purpose:** Measures freight cost relative to product value.

The metric answers:

```text
For every 1 unit of product value,
how much additional freight cost is charged?
```

Formula:

```text
Freight-to-Price Ratio
=
Freight / Product Price
```

**Used in:**

- KPI card – `Freight-to-Price Ratio`
- Freight-to-Price Ratio by Category
- Freight-to-Price Ratio by State

Expected dashboard result:

```text
16.61%
```

---

### Total Customer Spend

```DAX
Total Customer Spend =
[Product GMV]
+
[Total Freight]
```

**Purpose:** Represents the total amount paid by customers for products and freight.

---

### Freight Share of Customer Spend

```DAX
Freight Share of Customer Spend =
DIVIDE(
    [Total Freight],
    [Total Customer Spend],
    0
)
```

**Purpose:** Measures how much of total customer spending is attributable to freight cost.

Formula:

```text
Freight
-------------------
Price + Freight
```

**Used in:** KPI card – `Freight Share of Customer Spend`

Expected dashboard result:

```text
14.24%
```

---

## High-Freight Items

### Items with Freight Ratio Above 50%

```DAX
Items with Freight Ratio Above 50% =
COUNTROWS(
    FILTER(
        OrderItems,
        DIVIDE(
            OrderItems[Freight Value],
            OrderItems[Price],
            0
        ) > 0.5
    )
)
```

**Purpose:** Counts order items where freight cost exceeds 50% of the product price.

The item-level rule is:

```text
Freight Value / Price > 50%
```

**Used in:** KPI card – `Items with Freight Ratio Above 50%`

Expected dashboard result:

```text
18.859K
```

This metric highlights products for which logistics cost is disproportionately high relative to merchandise value.

---

## Product GMV by Category

The existing `[Product GMV]` measure is evaluated under Product Category filter context.

### Visual Configuration

Use a **Bar Chart**.

```text
Y-axis:
Product Category

X-axis:
[Product GMV]
```

Sort:

```text
[Product GMV]
Descending
```

The visual identifies the categories contributing the largest absolute GMV.

The dashboard shows major GMV contributors including:

```text
Health & Beauty
Watches & Gifts
Bed, Bath & Table
Sports & Leisure
Computers & Accessories
Furniture & Decor
```

---

## Category GMV Growth

Category performance is evaluated using month-over-month GMV growth.

The intended time sequence is chronological:

```text
2016-09
→ ...
→
2018-08
```

---

### Previous Month GMV

```DAX
Previous Month GMV =
VAR CurrentMaxDate =
    MAX(Orders[Purchase Date])

VAR CurrentMonthStart =
    DATE(
        YEAR(CurrentMaxDate),
        MONTH(CurrentMaxDate),
        1
    )

VAR PreviousMonthStart =
    EDATE(
        CurrentMonthStart,
        -1
    )

VAR PreviousMonthEnd =
    CurrentMonthStart - 1

RETURN
CALCULATE(
    [Product GMV],

    FILTER(
        ALL(Orders[Purchase Date]),
        Orders[Purchase Date] >= PreviousMonthStart &&
        Orders[Purchase Date] <= PreviousMonthEnd
    )
)
```

**Purpose:** Returns GMV from the month immediately preceding the current month context.

---

### Current Month GMV

```DAX
Current Month GMV =
VAR CurrentMaxDate =
    MAX(Orders[Purchase Date])

VAR CurrentMonthStart =
    DATE(
        YEAR(CurrentMaxDate),
        MONTH(CurrentMaxDate),
        1
    )

VAR CurrentMonthEnd =
    EOMONTH(
        CurrentMaxDate,
        0
    )

RETURN
CALCULATE(
    [Product GMV],

    FILTER(
        ALL(Orders[Purchase Date]),
        Orders[Purchase Date] >= CurrentMonthStart &&
        Orders[Purchase Date] <= CurrentMonthEnd
    )
)
```

---

### GMV Growth MoM %

```DAX
GMV Growth MoM % =
DIVIDE(
    [Current Month GMV]
        -
    [Previous Month GMV],

    [Previous Month GMV],

    0
)
```

Formula:

```text
Current Month GMV - Previous Month GMV
--------------------------------------
          Previous Month GMV
```

**Purpose:** Measures month-over-month GMV growth for the current product category.

Positive values indicate category growth.

Negative values indicate category decline.

**Used in:** `Fastest-Growing and Declining Categories`

---

## Fastest-Growing and Declining Categories

Use a **Bar Chart**.

```text
Y-axis:
Product Category

X-axis:
[GMV Growth MoM %]
```

The visual can be filtered to the categories with the strongest positive and negative growth rates.

Interpretation:

```text
Positive value
→ GMV increased from the previous month

Negative value
→ GMV declined from the previous month
```

Examples shown in the dashboard include strong growth in categories such as:

```text
Construction Tools
Home Appliances
Home Appliances 2
Books / General Interest
Pet Shop
```

while categories with negative values indicate declining GMV.

---

## Freight-to-Price Ratio by Category

The existing `[Freight-to-Price Ratio]` measure is evaluated under Product Category filter context.

### Visual Configuration

Use a **Bar Chart**.

```text
Y-axis:
Product Category

X-axis:
[Freight-to-Price Ratio]
```

Sort:

```text
[Freight-to-Price Ratio]
Descending
```

This visual identifies categories where freight costs are high relative to product value.

Examples from the dashboard include:

```text
Home Comfort 2
Flowers
Furniture / Mattress and Upholstery
Christmas Supplies
Diapers and Hygiene
```

The highest displayed category has a freight-to-price ratio above:

```text
50%
```

indicating that freight can represent more than half of the product value.

---

## Freight-to-Price Ratio by State

The same `[Freight-to-Price Ratio]` measure is evaluated under customer-state filter context.

### Visual Configuration

Use a **Bar Chart**.

```text
Y-axis:
Customer State

X-axis:
[Freight-to-Price Ratio]
```

Sort:

```text
[Freight-to-Price Ratio]
Descending
```

The visual highlights customer regions where logistics costs are disproportionately high.

Examples shown in the dashboard include:

```text
Roraima
Maranhão
Rondônia
Amazonas
Piauí
```

These states exhibit higher freight burden relative to product value than the overall marketplace average.

---

## GMV & Commercial Optimization Interpretation

The dashboard indicates that:

```text
Product GMV = 13.49M
Freight-to-Price Ratio = 16.61%
Freight Share of Customer Spend = 14.24%
Items with Freight Ratio Above 50% = 18.859K
```

Core GMV is concentrated in major categories such as:

```text
Health & Beauty
Watches & Gifts
Bed, Bath & Table
Sports & Leisure
```

At the same time, selected categories show rapid month-over-month growth while others are declining.

Freight analysis also reveals that logistics pressure is not evenly distributed.

Certain product categories and customer states have significantly higher freight-to-price ratios than the marketplace average.

The main commercial implication is that growth opportunities should be evaluated together with logistics efficiency:

```text
High GMV + Strong Growth
→ commercial opportunity

High GMV + High Freight Ratio
→ margin / customer-cost risk

Low GMV + High Freight Ratio
→ potential optimization priority
```

## This allows category growth decisions to consider both revenue contribution and fulfillment cost.

## Customer Experience

This dashboard evaluates customer satisfaction, the relationship between delivery delays and review scores, customer retention, major complaint reasons, and product categories with elevated low-rating risk.

The page answers the following business question:

> **What drives 1–2-star ratings, and how much does late delivery contribute?**

---

## Review Measures

### Average Review Score

```DAX
Average Review Score =
AVERAGE(Reviews[Review Score])
```

**Purpose:** Calculates the average review score across all reviewed orders.

**Used in:**

- KPI card – `Average Review Score`
- Low Rating Rate and Average Review Score by Delivery Delay Band

Expected dashboard result:

```text
4.09
```

---

### Reviewed Orders

```DAX
Reviewed Orders =
DISTINCTCOUNT(Reviews[Order ID])
```

**Purpose:** Counts the number of distinct orders that received a customer review.

**Used in:** KPI card – `Reviewed Orders`

Expected dashboard result:

```text
Approximately 99K
```

---

### Low Rating Orders

```DAX
Low Rating Orders =
CALCULATE(
    [Reviewed Orders],
    Reviews[Review Score] <= 2
)
```

An order is classified as a low-rating order when:

```text
Review Score = 1 or 2
```

**Purpose:** Counts reviewed orders that received a one-star or two-star rating.

**Used in:**

- KPI card – `Low Rating Orders`
- Low Rating Rate calculations
- Complaint-reason analysis

Expected dashboard result:

```text
Approximately 15K
```

---

### Low Rating Rate

```DAX
Low Rating Rate =
DIVIDE(
    [Low Rating Orders],
    [Reviewed Orders],
    0
)
```

**Purpose:** Measures the proportion of reviewed orders receiving a one-star or two-star rating.

Formula:

```text
Low Rating Orders
-----------------
 Reviewed Orders
```

**Used in:**

- KPI card – `Low Rating Rate`
- Low Rating Rate by Delivery Delay Band

Expected dashboard result:

```text
14.7%
```

---

## Late Delivery and Customer Satisfaction

### Late Delivered Orders

The late-order logic is shared with the Operations & Logistics dashboard.

```DAX
Late Delivered Orders =
[Late Orders]
```

Where `[Late Orders]` identifies orders satisfying:

```text
Delivered Date > Estimated Delivery Date
```

**Purpose:** Counts customer orders that were delivered later than the promised delivery date.

**Used in:** KPI card – `Late Delivered Orders`

Expected dashboard result:

```text
Approximately 7K
```

---

## Delivery Delay Classification

To analyze review behavior by delivery performance, each delivered order is assigned to a delivery-delay band.

### Delivery Delay Days

Create the following calculated column in `Orders`:

```DAX
Delivery Delay Days =
IF(
    NOT ISBLANK(Orders[Delivered Date]) &&
    NOT ISBLANK(Orders[Estimated Delivery Date]),

    DATEDIFF(
        Orders[Estimated Delivery Date],
        Orders[Delivered Date],
        DAY
    ),

    BLANK()
)
```

Interpretation:

```text
Negative or 0
→ Delivered on time or early

Positive
→ Delivered late
```

---

### Delivery Delay Band

Create the following calculated column in `Orders`:

```DAX
Delivery Delay Band =
VAR DelayDays =
    Orders[Delivery Delay Days]

RETURN
SWITCH(
    TRUE(),

    ISBLANK(DelayDays),
        BLANK(),

    DelayDays <= 0,
        "On time or early",

    DelayDays <= 3,
        "Late 1–3 days",

    DelayDays <= 7,
        "Late 4–7 days",

    DelayDays <= 14,
        "Late 8–14 days",

    "Late over 14 days"
)
```

The resulting groups are:

```text
On time or early
Late 1–3 days
Late 4–7 days
Late 8–14 days
Late over 14 days
```

---

### Delivery Delay Band Sort

To preserve the correct chronological order, create:

```DAX
Delivery Delay Band Sort =
SWITCH(
    Orders[Delivery Delay Band],

    "On time or early", 1,
    "Late 1–3 days", 2,
    "Late 4–7 days", 3,
    "Late 8–14 days", 4,
    "Late over 14 days", 5
)
```

Then configure:

```text
Orders[Delivery Delay Band]

Sort by column

Orders[Delivery Delay Band Sort]
```

---

## Low Rating Rate and Average Review Score by Delivery Delay Band

Use a **Line and Clustered Column Chart**.

```text
X-axis:
Orders[Delivery Delay Band]

Column Y-axis:
[Low Rating Rate]

Line Y-axis:
[Average Review Score]
```

The dashboard shows a strong deterioration in customer satisfaction as delivery delay increases.

Approximate results:

```text
Delivery Band          Low Rating Rate     Avg. Review Score

On time or early            9.3%                  4.3
Late 1–3 days              32.2%                  3.3
Late 4–7 days              67.7%                  2.1
Late 8–14 days             80.2%                  1.7
Late over 14 days          78.4%                  1.7
```

This indicates a strong relationship between delivery reliability and customer satisfaction.

---

## Customer Retention

`Customer ID` identifies an order-level customer record, while `Customer Unique ID` identifies the underlying customer across multiple purchases.

Therefore, customer retention should be evaluated using:

```text
Customer Unique ID
```

rather than:

```text
Customer ID
```

---

### Total Unique Customers

```DAX
Total Unique Customers =
DISTINCTCOUNT(
    Customers[Customer Unique ID]
)
```

Expected result:

```text
96,096
```

---

### One-Time Customers

```DAX
One-Time Customers =
VAR CustomerFrequency =
    ADDCOLUMNS(
        VALUES(
            Customers[Customer Unique ID]
        ),

        "OrderCount",
            CALCULATE(
                COUNTROWS(Customers)
            )
    )

RETURN
COUNTROWS(
    FILTER(
        CustomerFrequency,
        [OrderCount] = 1
    )
)
```

**Purpose:** Counts customers that appear only once in the dataset.

Expected dashboard result:

```text
Approximately 93K
```

More specifically, the customer profiling indicates approximately:

```text
93,099 customers
```

---

### Repeat Customers

```DAX
Repeat Customers =
VAR CustomerFrequency =
    ADDCOLUMNS(
        VALUES(
            Customers[Customer Unique ID]
        ),

        "OrderCount",
            CALCULATE(
                COUNTROWS(Customers)
            )
    )

RETURN
COUNTROWS(
    FILTER(
        CustomerFrequency,
        [OrderCount] > 1
    )
)
```

**Purpose:** Counts customers associated with more than one purchase.

Expected dashboard result:

```text
Approximately 3K
```

---

### One-Time Customer Rate

```DAX
One-Time Customer Rate =
DIVIDE(
    [One-Time Customers],
    [Total Unique Customers],
    0
)
```

Expected dashboard result:

```text
96.88%
```

---

### Repeat Customer Rate

```DAX
Repeat Customer Rate =
DIVIDE(
    [Repeat Customers],
    [Total Unique Customers],
    0
)
```

Expected dashboard result:

```text
3.12%
```

---

## Customer Type

Create a disconnected helper table:

```DAX
Customer Type =
DATATABLE(
    "Customer Type", STRING,
    "Sort Order", INTEGER,
    {
        {"One-Time Customers", 1},
        {"Repeat Customers", 2}
    }
)
```

---

### Customers by Customer Type

```DAX
Customers by Customer Type =
SWITCH(
    SELECTEDVALUE(
        'Customer Type'[Customer Type]
    ),

    "One-Time Customers",
        [One-Time Customers],

    "Repeat Customers",
        [Repeat Customers]
)
```

**Used in:** `Customer Retention Overview`

---

### Customer Retention Overview

Use a **Donut Chart**.

```text
Legend:
'Customer Type'[Customer Type]

Values:
[Customers by Customer Type]
```

The dashboard shows approximately:

```text
One-Time Customers
93K
96.88%

Repeat Customers
3K
3.12%
```

The result indicates that repeat purchasing is relatively limited within the observation period.

---

## Complaint Reason Classification

Low-rating review comments can be grouped into major complaint themes.

The dashboard uses the following categories:

```text
Delivery delay
Product quality
Wrong or missing item
Damaged product
Customer service
Seller communication
```

A calculated column can be created in `Reviews`.

### Complaint Reason

```DAX
Complaint Reason =
VAR CommentText =
    LOWER(
        COALESCE(
            Reviews[Review Comment],
            ""
        )
    )

RETURN
IF(
    Reviews[Review Score] > 2 ||
    CommentText = "",

    BLANK(),

    SWITCH(
        TRUE(),

        CONTAINSSTRING(CommentText, "atras") ||
        CONTAINSSTRING(CommentText, "demor") ||
        CONTAINSSTRING(CommentText, "prazo") ||
        CONTAINSSTRING(CommentText, "entrega"),
            "Delivery delay",

        CONTAINSSTRING(CommentText, "quebrad") ||
        CONTAINSSTRING(CommentText, "danific") ||
        CONTAINSSTRING(CommentText, "avari"),
            "Damaged product",

        CONTAINSSTRING(CommentText, "errad") ||
        CONTAINSSTRING(CommentText, "falt") ||
        CONTAINSSTRING(CommentText, "diferente"),
            "Wrong or missing item",

        CONTAINSSTRING(CommentText, "qualidade") ||
        CONTAINSSTRING(CommentText, "defeito") ||
        CONTAINSSTRING(CommentText, "ruim"),
            "Product quality",

        CONTAINSSTRING(CommentText, "atendimento") ||
        CONTAINSSTRING(CommentText, "suporte"),
            "Customer service",

        CONTAINSSTRING(CommentText, "vendedor") ||
        CONTAINSSTRING(CommentText, "comunic"),
            "Seller communication",

        BLANK()
    )
)
```

**Purpose:** Classifies low-rating textual reviews into broad customer complaint categories using keyword matching.

> The complaint classification is a rule-based analytical categorization rather than a source-system field.

---

### Low Rating Orders by Complaint Reason

```DAX
Low Rating Orders by Complaint Reason =
CALCULATE(
    DISTINCTCOUNT(
        Reviews[Order ID]
    ),

    Reviews[Review Score] <= 2,

    NOT ISBLANK(
        Reviews[Complaint Reason]
    )
)
```

**Used in:** `Low Rating Orders by Complaint Reason`

---

### Low Rating Orders by Complaint Reason – Visual Configuration

Use a **Bar Chart**.

```text
Y-axis:
Reviews[Complaint Reason]

X-axis:
[Low Rating Orders by Complaint Reason]
```

Sort:

```text
[Low Rating Orders by Complaint Reason]
Descending
```

The dashboard identifies major complaint themes including:

```text
Delivery delay
Product quality
Wrong or missing item
Damaged product
Customer service
Seller communication
```

Delivery delay and product quality represent the largest classified complaint groups.

---

## Category Low-Rating Analysis

A review belongs to an order, while product category information is stored through `OrderItems` and `Products`.

To calculate category-specific review metrics reliably, the order IDs associated with the current category are transferred to the Reviews table.

---

### Reviewed Orders by Category

```DAX
Reviewed Orders by Category =
VAR CategoryOrders =
    CALCULATETABLE(
        VALUES(
            OrderItems[Order ID]
        )
    )

RETURN
CALCULATE(
    DISTINCTCOUNT(
        Reviews[Order ID]
    ),

    TREATAS(
        CategoryOrders,
        Reviews[Order ID]
    )
)
```

---

### Low Rating Orders by Category

```DAX
Low Rating Orders by Category =
VAR CategoryOrders =
    CALCULATETABLE(
        VALUES(
            OrderItems[Order ID]
        )
    )

RETURN
CALCULATE(
    DISTINCTCOUNT(
        Reviews[Order ID]
    ),

    Reviews[Review Score] <= 2,

    TREATAS(
        CategoryOrders,
        Reviews[Order ID]
    )
)
```

---

### Low Rating Rate by Category

```DAX
Low Rating Rate by Category =
DIVIDE(
    [Low Rating Orders by Category],
    [Reviewed Orders by Category],
    0
)
```

**Purpose:** Measures the proportion of reviewed orders associated with the current product category that received a one-star or two-star rating.

---

## Categories with the Highest Low-Rating Rates

Use a **Bar Chart**.

```text
Y-axis:
Products[Product Category]

X-axis:
[Low Rating Rate by Category]
```

Sort:

```text
[Low Rating Rate by Category]
Descending
```

A minimum reviewed-order threshold may be applied if necessary to prevent categories with very small sample sizes from dominating the ranking.

The dashboard identifies elevated low-rating rates in categories such as:

```text
Fashion Male Clothing
Office Furniture
Audio
Construction Tools
Home Comfort
Fixed Telephony
```

Examples shown in the dashboard include rates around:

```text
Fashion Male Clothing     26.1%
Office Furniture          22.8%
Audio                     21.9%
Construction Tools        20.5%
Home Comfort              19.5%
Fixed Telephony           18.7%
```

---

## Customer Experience Interpretation

The dashboard shows:

```text
Average Review Score = 4.09
Reviewed Orders ≈ 99K
Low Rating Orders ≈ 15K
Low Rating Rate = 14.7%
Late Delivered Orders ≈ 7K
```

Delivery performance is strongly associated with customer satisfaction.

Orders delivered on time or early have a low-rating rate of approximately:

```text
9.3%
```

while orders delayed by four days or more show substantially higher low-rating rates.

For orders delayed by eight days or more, approximately:

```text
78%–80%
```

receive one-star or two-star ratings.

Average review scores show the same pattern:

```text
On time or early
≈ 4.3

Late 8+ days
≈ 1.7
```

The complaint analysis further indicates that:

```text
Delivery delay
and
Product quality
```

are major drivers of negative customer feedback.

Customer retention is also relatively weak:

```text
One-Time Customers ≈ 96.88%
Repeat Customers ≈ 3.12%
```

The main customer-experience priorities are therefore:

```text
Improve delivery reliability
Reduce severe delivery delays
Improve product quality
Monitor high-risk product categories
Improve repeat-purchase retention
```

Overall, delivery reliability is one of the clearest operational factors associated with poor customer ratings.
