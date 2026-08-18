## Orders

### Overview

The `Orders` table represents the order lifecycle in the Olist e-commerce dataset.

**Grain:** One row per order.

**Logical Key:** `Order ID`

The table contains **99,441 orders**, with 99,441 distinct and unique `Order ID` values, confirming that each row represents a single order.

---

### Schema Standardization

Column names were standardized for readability and consistency.

| Source Column                   | Standardized Column       | Data Type |
| ------------------------------- | ------------------------- | --------- |
| `order_id`                      | `Order ID`                | Text      |
| `customer_id`                   | `Customer ID`             | Text      |
| `order_status`                  | `Order Status`            | Text      |
| `order_purchase_timestamp`      | `Purchase Date`           | Date/Time |
| `order_approved_at`             | `Approved Date`           | Date/Time |
| `order_delivered_carrier_date`  | `Carrier Handover Date`   | Date/Time |
| `order_delivered_customer_date` | `Delivered Date`          | Date/Time |
| `order_estimated_delivery_date` | `Estimated Delivery Date` | Date/Time |

---

### Order Lifecycle Validation

The expected lifecycle was defined as:

`Purchase → Approval → Carrier Handover → Customer Delivery`

Business-rule checks were implemented in Power Query to identify timestamp inconsistencies.

#### Delivery Data Quality

Orders marked as `delivered` are expected to contain an actual delivery timestamp.

```powerquery
if [Order Status] = "delivered" and [Delivered Date] = null
then "Missing Delivered Date"
else "Valid"
```

#### Date Sequence Quality

The order lifecycle timestamps were validated against the expected sequence:

`Purchase → Approval → Carrier Handover → Customer Delivery`

A quality flag was created to identify lifecycle inconsistencies.

```powerquery
if [Approved Date] <> null
    and [Approved Date] < [Purchase Date]
then "Approved Before Purchase"

else if [Carrier Handover Date] <> null
    and [Approved Date] <> null
    and [Carrier Handover Date] < [Approved Date]
then "Handover Before Approval"

else if [Delivered Date] <> null
    and [Carrier Handover Date] <> null
    and [Delivered Date] < [Carrier Handover Date]
then "Delivered Before Handover"

else if [Delivered Date] <> null
    and [Delivered Date] < [Purchase Date]
then "Delivered Before Purchase"

else "Valid"
```

### Anomaly Severity Classification

For inconsistent lifecycle timestamps, temporary hour-gap columns were calculated to quantify the magnitude of the discrepancy.

The anomalies were classified into four severity levels:

- `≤ 1 Hour`
- `1–24 Hours`
- `1–7 Days`
- `> 7 Days`

Two final quality attributes were retained:

- `Handover-Approval Gap Severity`
- `Delivery-Handover Gap Severity`

The temporary numeric gap columns were removed after the severity classifications were generated because they were only required during profiling and validation.

### Final Orders Schema

The final `Orders` query retains the original business attributes together with four data-quality attributes:

- `Delivery Data Quality`
- `Date Sequence Quality`
- `Handover-Approval Gap Severity`
- `Delivery-Handover Gap Severity`

Temporary filtering and sorting steps used during profiling were removed before loading the final dataset.

## OrderItems

### Overview

The `OrderItems` table represents individual products purchased within each order.

**Grain:** One row per item within an order.

**Logical Composite Key:** `Order ID` + `Order Item ID`

The table contains **112,650 order-item records**.

A temporary composite key was created during profiling by concatenating `Order ID` and `Order Item ID`.

The resulting key contained:

- 112,650 records
- 112,650 distinct values
- 112,650 unique values
- 0 empty values
- 0 errors

This confirmed that the combination of `Order ID` and `Order Item ID` uniquely identifies each record.

The temporary composite key was removed after validation.

---

### Schema Standardization

Column names and data types were standardized for readability and analytical consistency.

| Source Column         | Standardized Column   | Data Type      |
| --------------------- | --------------------- | -------------- |
| `order_id`            | `Order ID`            | Text           |
| `order_item_id`       | `Order Item ID`       | Whole Number   |
| `product_id`          | `Product ID`          | Text           |
| `seller_id`           | `Seller ID`           | Text           |
| `shipping_limit_date` | `Shipping Limit Date` | Date/Time      |
| `price`               | `Product Price`       | Decimal Number |
| `freight_value`       | `Freight Value`       | Decimal Number |

---

### Completeness Validation

All seven final columns were evaluated using Power Query column profiling.

No missing values or transformation errors were identified in:

- `Order ID`
- `Order Item ID`
- `Product ID`
- `Seller ID`
- `Shipping Limit Date`
- `Product Price`
- `Freight Value`

Therefore, no null-value imputation or row removal was required.

---

### Product Price Validation

The following business rule was evaluated:

`Product Price > 0`

The `Product Price` column contained:

- Minimum value: `0.85`
- Maximum value: `6,735`
- Zero values: `0`
- Negative values: `0`

All records passed the basic price validity rule.

High product prices were treated as potential outliers for profiling purposes but were not modified because a high value alone does not indicate incorrect data.

---

### Freight Value Validation

The following business rule was evaluated:

`Freight Value >= 0`

The column contained:

- Minimum value: `0`
- Maximum value: `409.68`
- Zero freight records: **383**
- Negative values: `0`

Zero freight records were investigated separately.

The corresponding order-item records contained valid identifiers, positive product prices, valid sellers, products, and shipping timestamps.

Because no additional quality issue was identified, zero freight values were preserved.

---

### Freight-to-Price Investigation

A temporary analytical feature was created to evaluate unusually high shipping costs relative to product prices.

```powerquery
if [Product Price] <> null and [Product Price] > 0
then [Freight Value] / [Product Price]
else null
```

The resulting metric was named:

`Freight-to-Price Ratio`

A ratio greater than `1` indicates that the freight cost exceeded the product price.

A total of **4,124 order-item records** had:

`Freight-to-Price Ratio > 1`

These records were investigated rather than automatically classified as erroneous.

The highest observed ratio was approximately:

`26.24`

Further analysis showed that extremely high ratios were often driven by very low product prices.

---

### Product Characteristics Investigation

The freight-analysis dataset was enriched with product attributes from the `Products` table:

- Product Weight
- Product Length
- Product Height
- Product Width

This investigation showed that some high freight-cost records involved large or heavy products.

However, some high freight-to-price ratios also occurred for small and lightweight products.

Therefore, product dimensions alone could not fully explain freight variation.

---

### Shipping Scope Investigation

To further investigate freight behavior, seller and customer locations were added through the following relationships:

`OrderItems → Orders → Customers`

and:

`OrderItems → Sellers`

A temporary classification was created:

```powerquery
if [Customers.Customer State] = [Sellers.Seller State]
then "Same State"
else "Cross State"
```

Among the **4,124 records** where freight exceeded product price:

- **3,554 records (86%)** were shipped across states.
- **570 records (14%)** were shipped within the same state.

The dominance of cross-state shipments provided additional business context for higher freight costs.

However, shipping scope was treated as explanatory context rather than a strict data-quality rule.

---

### Referential Integrity Validation

Foreign-key relationships were validated using `Left Anti` joins.

The following relationships were checked:

`OrderItems[Order ID] → Orders[Order ID]`

`OrderItems[Product ID] → Products[Product ID]`

`OrderItems[Seller ID] → Sellers[Seller ID]`

All three checks returned zero unmatched records.

Therefore:

- Missing Order references: `0`
- Missing Product references: `0`
- Missing Seller references: `0`

Referential integrity was successfully validated.

---

### Final Cleaning Decision

No order-item records were removed.

The original business attributes were preserved because:

- no duplicate composite keys were identified;
- no required values were missing;
- no numeric parsing errors occurred;
- no negative product prices were found;
- no negative freight values were found;
- zero freight values did not show evidence of invalid records;
- high freight-to-price ratios could not be classified as incorrect based on available business context;
- all foreign-key references were valid.

Temporary helper columns and analytical queries used exclusively for profiling were excluded from the final semantic model when they were no longer required.

## Payments

### Overview

The `Payments` table represents payment records associated with customer orders.

**Grain:** One row per payment record within an order.

**Logical Composite Key:** `Order ID` + `Payment Sequence`

The table contains **103,886 payment records**.

Because a single order may contain multiple payment records, `Order ID` alone is not unique.

A temporary composite key was created using:

```powerquery
[Order ID] & "-" & Text.From([Payment Sequence])
```

The resulting key contained:

- 103,886 records
- 103,886 distinct values
- 103,886 unique values
- 0 empty values
- 0 errors

This confirmed that the combination of `Order ID` and `Payment Sequence` uniquely identifies each payment record.

The temporary `Payment Key` column was removed after validation.

---

### Schema Standardization

Column names and data types were standardized for readability and analytical consistency.

| Source Column          | Standardized Column   | Data Type      |
| ---------------------- | --------------------- | -------------- |
| `order_id`             | `Order ID`            | Text           |
| `payment_sequential`   | `Payment Sequence`    | Whole Number   |
| `payment_type`         | `Payment Type`        | Text           |
| `payment_installments` | `Payment Installment` | Whole Number   |
| `payment_value`        | `Payment Value`       | Decimal Number |

---

### Completeness Validation

All payment columns were profiled using Power Query.

The table contained:

- 0 missing values
- 0 transformation errors

No null-value imputation or row removal was required.

---

### Payment Type Validation

Five payment types were identified:

- `credit_card`
- `boleto`
- `voucher`
- `debit_card`
- `not_defined`

Three records contained:

```text
Payment Type = not_defined
Payment Value = 0
```

These records were investigated by joining with the `Orders` table.

All three corresponding orders had:

```text
Order Status = canceled
```

The `not_defined` values were therefore retained because they were consistent with canceled orders that did not generate an actual payment.

---

### Payment Installment Validation

The `Payment Installment` column contained values ranging from:

```text
0 to 24
```

Two records contained:

```text
Payment Installment = 0
```

Both records were:

- `Payment Type = credit_card`
- `Payment Sequence = 2`
- `Payment Value > 0`

Further inspection showed that no corresponding `Payment Sequence = 1` records were present for these orders.

Because the source data did not provide sufficient information to determine the intended installment value or payment sequence, the records were retained without modification and documented as metadata anomalies.

---

### Payment Value Validation

The following business rule was evaluated:

```text
Payment Value >= 0
```

Results:

- Minimum value: `0`
- Maximum value: `13,664.08`
- Negative values: `0`
- Zero-value records: `9`

The nine zero-value payment records consisted of:

- 3 `not_defined` payments associated with canceled orders
- 6 `voucher` payment records

No evidence was identified that justified removing or modifying these records.

Zero payment values were therefore preserved.

---

### Referential Integrity Validation

The relationship:

```text
Payments[Order ID] → Orders[Order ID]
```

was validated using a `Left Anti` join.

The check returned:

```text
0 unmatched records
```

Therefore, every payment record references an existing order.

---

### Final Cleaning Decision

No payment records were removed.

The original values were preserved because:

- no duplicate composite keys were identified;
- no required values were missing;
- no transformation errors occurred;
- no negative payment values were found;
- `not_defined` payment types were explainable through canceled orders;
- zero payment values had plausible business context;
- two installment-related anomalies could not be corrected reliably from the available data;
- all `Order ID` references were valid.

Temporary profiling fields and investigative joins were removed from the final `Payments` query.

## Reviews

### Overview

The `Reviews` table contains customer review records associated with orders.

**Grain:** One row per review record associated with an order.

**Logical Composite Key:** `Review ID` + `Order ID`

The table contains **99,224 review records**.

Neither `Review ID` nor `Order ID` is individually unique:

- `Review ID`: 98,410 distinct values
- `Order ID`: 98,673 distinct values

A temporary composite key was therefore created using:

```powerquery
[Review ID] & "-" & [Order ID]
```

The resulting `Review Key` contained:

- 99,224 records
- 99,224 distinct values
- 99,224 unique values
- 0 empty values
- 0 errors

This confirmed that the combination of `Review ID` and `Order ID` uniquely identifies each review record.

The temporary `Review Key` column was removed after validation.

---

### Schema Standardization

Column names and data types were standardized for readability and analytical consistency.

| Source Column             | Standardized Column    | Data Type    |
| ------------------------- | ---------------------- | ------------ |
| `review_id`               | `Review ID`            | Text         |
| `order_id`                | `Order ID`             | Text         |
| `review_score`            | `Review Score`         | Whole Number |
| `review_comment_title`    | `Review Title`         | Text         |
| `review_comment_message`  | `Review Comment`       | Text         |
| `review_creation_date`    | `Review Creation Date` | Date/Time    |
| `review_answer_timestamp` | `Review Answer Date`   | Date/Time    |

---

### Review Score Validation

Customer review scores were validated using the expected rating scale:

```text
1 <= Review Score <= 5
```

Results:

- Minimum score: `1`
- Maximum score: `5`
- Distinct values: `5`
- Missing values: `0`
- Errors: `0`
- Average score: approximately `4.09`

All review scores were within the expected 1–5 range.

No transformation was required.

---

### Optional Review Text Standardization

`Review Title` and `Review Comment` are optional customer-provided fields.

A large proportion of the records contained no written review text:

- approximately **88%** of `Review Title` values were blank;
- approximately **59%** of `Review Comment` values were blank.

These values were not treated as data-quality errors because customers may submit a rating without providing written feedback.

The source represented missing text values as empty strings (`""`).

To standardize missing-value representation, empty strings were converted to `null`:

```powerquery
Table.ReplaceValue(
    PreviousStep,
    "",
    null,
    Replacer.ReplaceValue,
    {"Review Title", "Review Comment"}
)
```

No review records were removed as a result of missing title or comment text.

---

### Review Date Validation

The expected review timestamp sequence was defined as:

```text
Review Creation Date <= Review Answer Date
```

A temporary validation column was created:

```powerquery
if [Review Creation Date] <> null
    and [Review Answer Date] <> null
    and [Review Answer Date] < [Review Creation Date]
then "Answer Before Creation"
else "Valid"
```

Results:

- Total records: 99,224
- Valid records: 99,224
- Date-sequence violations: 0
- Errors: 0

All review answer timestamps occurred on or after the corresponding review creation timestamps.

The temporary validation column was removed after the check.

---

### Referential Integrity Validation

The relationship:

```text
Reviews[Order ID] → Orders[Order ID]
```

was validated using a `Left Anti` join.

The validation returned:

```text
0 unmatched records
```

Therefore, every review record references an existing order.

---

### Final Cleaning Decision

No review records were removed.

The following transformations were retained in the final query:

- standardized column names;
- standardized data types;
- conversion of empty review title/comment strings to `null`.

Temporary fields and investigative joins used for:

- composite-key validation;
- review date validation;
- referential-integrity validation

were removed after the checks were completed.

## Products

### Overview

The `Products` table contains product-level catalog and physical attribute information.

**Grain:** One row per product.

**Logical Key:** `Product ID`

The table contains **32,951 products**.

`Product ID` was validated as the logical key:

- Count: 32,951
- Distinct: 32,951
- Unique: 32,951
- Empty: 0
- Error: 0

This confirms that each row represents a single product.

---

### Schema Standardization

Column names and data types were standardized for readability and analytical consistency.

| Source Column                | Standardized Column          | Data Type    |
| ---------------------------- | ---------------------------- | ------------ |
| `product_id`                 | `Product ID`                 | Text         |
| `product_category_name`      | `Product Category`           | Text         |
| `product_name_lenght`        | `Product Name Length`        | Whole Number |
| `product_description_lenght` | `Product Description Length` | Whole Number |
| `product_photos_qty`         | `Product Photos Qty`         | Whole Number |
| `product_weight_g`           | `Product Weight (g)`         | Whole Number |
| `product_length_cm`          | `Product Length (cm)`        | Whole Number |
| `product_height_cm`          | `Product Height (cm)`        | Whole Number |
| `product_width_cm`           | `Product Width (cm)`         | Whole Number |

---

### Product Metadata Completeness

`Product Category` contained **610 empty-string values**.

Further inspection showed that the same 610 products also lacked the following catalog metadata:

- `Product Name Length`
- `Product Description Length`
- `Product Photos Qty`

However, most of these products still contained physical measurements such as:

- product weight;
- product length;
- product height;
- product width.

This indicates that the products themselves remain valid records, while part of their catalog metadata is missing.

The records were therefore retained.

Empty category strings were standardized from:

```text
""
```

to:

```text
null
```

using Power Query.

No category values were inferred because the source data did not provide sufficient evidence for reliable reconstruction.

---

### Product Weight Validation

Product weight was validated using the business rule:

```text
Product Weight > 0
```

Initial profiling identified:

- 2 missing weight values
- 4 records with `Product Weight = 0`
- no transformation errors

The four zero-weight products contained valid physical dimensions and other product metadata, making a literal weight of `0 g` implausible.

Because the correct weight could not be reliably determined, these values were converted to `null` rather than estimated.

After cleaning:

```text
Missing Product Weight = 6
Zero Product Weight = 0
```

The remaining valid weights ranged from:

```text
2 g to 40,425 g
```

---

### Product Dimension Validation

The product dimensions were validated using the following rules:

```text
Product Length > 0
Product Height > 0
Product Width > 0
```

#### Product Length

- Missing values: 2
- Zero values: 0
- Minimum: 7 cm
- Maximum: 105 cm
- Errors: 0

#### Product Height

- Missing values: 2
- Zero values: 0
- Minimum: 2 cm
- Maximum: 105 cm
- Errors: 0

#### Product Width

- Missing values: 2
- Zero values: 0
- Minimum: 6 cm
- Maximum: 118 cm
- Errors: 0

No invalid zero or negative dimensions were identified.

No transformation was required for these three fields.

---

### Category Translation Validation

Product categories were validated against the `CategoryTranslation` lookup table.

The relationship checked was:

```text
Products[Product Category]
    →
CategoryTranslation[Product Category]
```

A `Left Anti` join was used to identify product categories without a corresponding translation.

Missing product categories (`null`) were excluded from the translation validation because they cannot be matched to a category lookup.

Two valid category values were found without translation mappings:

```text
pc_gamer
portateis_cozinha_e_preparadores_de_alimentos
```

These missing mappings affected **13 products**.

The product records were retained because the issue exists in translation coverage rather than in product identity or validity.

No category values were removed or replaced.

---

### Referential Integrity Validation

Product references from the order-item data were validated against the `Products` table.

The relationship checked was:

```text
OrderItems[Product ID] → Products[Product ID]
```

A `Left Anti` join returned no unmatched records.

Therefore, all product references contained in `OrderItems` correspond to valid records in the `Products` table.

---

### Final Cleaning Decision

No product records were removed.

The retained transformations included:

- standardized column names and data types;
- conversion of empty `Product Category` strings to `null`;
- conversion of four invalid zero-weight values to `null`.

Missing catalog metadata was preserved rather than imputed because reliable replacement values could not be derived from the available source data.

Two missing category translation mappings were documented but did not result in product removal.

## Sellers

### Overview

The `Sellers` table contains seller-level identification and location information.

**Grain:** One row per seller.

**Logical Key:** `Seller ID`

The table contains **3,095 sellers**.

`Seller ID` was validated as the logical key:

- Count: 3,095
- Distinct: 3,095
- Unique: 3,095
- Empty: 0
- Error: 0

This confirms that each row represents a single seller.

---

### Schema Standardization

Column names and data types were standardized for readability and analytical consistency.

| Source Column            | Standardized Column | Data Type |
| ------------------------ | ------------------- | --------- |
| `seller_id`              | `Seller ID`         | Text      |
| `seller_zip_code_prefix` | `Seller Zip Code`   | Text      |
| `seller_city`            | `Seller City`       | Text      |
| `seller_state`           | `Seller State`      | Text      |

The seller ZIP code was stored as text to preserve its categorical nature and avoid treating it as a numerical measure.

---

### Seller Location Completeness

The seller location attributes were profiled for missing values and transformation errors.

The following columns contained no missing values or errors:

```text
Seller Zip Code
Seller City
Seller State
```

All **3,095 seller records** contained location information.

No missing-value treatment was required.

---

### Seller ZIP Code Validation

Seller ZIP codes were compared with the `Geolocation` lookup table.

The relationship checked was:

```text
Sellers[Seller Zip Code]
    →
Geolocation[Zip Code]
```

A `Left Anti` join identified **7 sellers** whose ZIP codes were not present in the `Geolocation` table.

The unmatched ZIP values included both four-digit and five-digit representations.

To determine whether the issue was caused by leading-zero formatting, a temporary normalized ZIP key was created using:

```powerquery
Text.PadStart(Text.From([Seller Zip Code]), 5, "0")
```

For example:

```text
2285 → 02285
7412 → 07412
```

The same normalization was applied to the geolocation ZIP field.

After repeating the validation using the normalized ZIP keys, the same **7 sellers remained unmatched**.

This confirmed that the issue was not caused by missing leading zeros.

---

### City-State Validation for Unmatched ZIP Codes

The seven unmatched seller records were investigated further using the combination:

```text
Seller City + Seller State
```

The records were compared with:

```text
Geolocation[City] + Geolocation[State]
```

A second `Left Anti` join returned:

```text
0 unmatched records
```

Therefore, all seven sellers belonged to valid city-state combinations represented in the `Geolocation` table.

The issue was classified as a **ZIP-level geolocation coverage gap**, rather than invalid seller-location data.

No seller ZIP codes were modified or inferred because the available data did not provide sufficient evidence to determine a different correct ZIP code.

---

### Referential Integrity Validation

Seller references from `OrderItems` were validated against the `Sellers` table.

The relationship checked was:

```text
OrderItems[Seller ID] → Sellers[Seller ID]
```

A `Left Anti` join returned:

```text
0 unmatched records
```

Therefore, every seller referenced by an order item exists in the `Sellers` table.

---

### Final Cleaning Decision

No seller records were removed.

The final treatment included:

- standardized column names and data types;
- preservation of all seller location information;
- validation of seller ZIP codes against `Geolocation`;
- investigation of seven unmatched ZIP codes;
- confirmation that all seven affected sellers have valid city-state combinations;
- preservation of the original ZIP values because no reliable correction could be inferred;
- confirmation that all seller references from `OrderItems` are valid.

Temporary normalized ZIP fields and investigative merge queries were used only for validation and can be removed from the final analytical model.
## Customers

### Overview

The `Customers` table contains customer identifiers and customer location information associated with orders.

**Grain:** One row per customer record associated with an order.

**Logical Key:** `Customer ID`

The table contains **99,441 customer records**.

`Customer ID` was validated as the logical key:

- Count: 99,441
- Distinct: 99,441
- Unique: 99,441
- Empty: 0
- Error: 0

This confirms that every row has a unique `Customer ID`.

---

### Customer ID vs Customer Unique ID

The dataset contains two customer identifiers:

```text
Customer ID
Customer Unique ID
```

`Customer ID` identifies the customer record associated with a specific order.

`Customer Unique ID` represents the underlying customer across multiple purchases.

Therefore, the same `Customer Unique ID` may appear in multiple customer records when the same customer places more than one order.

Profiling results for `Customer Unique ID`:

```text
Count    = 99,441
Distinct = 96,096
Unique   = 93,099
Empty    = 0
Error    = 0
```

The repeated values are expected and were not treated as duplicates.

For customer-level analysis, `Customer Unique ID` should be used when counting distinct customers.

---

### Schema Standardization

Column names and data types were standardized for readability and analytical consistency.

| Source Column | Standardized Column | Data Type |
|---|---|---|
| `customer_id` | `Customer ID` | Text |
| `customer_unique_id` | `Customer Unique ID` | Text |
| `customer_zip_code_prefix` | `Customer Zip Code` | Text |
| `customer_city` | `Customer City` | Text |
| `customer_state` | `Customer State` | Text |

ZIP codes were stored as text because they are identifiers rather than numerical measures.

---

### Customer Location Completeness

The following customer location attributes were profiled:

```text
Customer Zip Code
Customer City
Customer State
```

All three columns contained:

- 0 missing values
- 0 transformation errors

No missing-value treatment was required.

---

### Order-Customer Referential Integrity

The relationship:

```text
Orders[Customer ID] → Customers[Customer ID]
```

was validated using a `Left Anti` join.

The validation returned:

```text
0 unmatched records
```

Therefore, every customer referenced by an order exists in the `Customers` table.

---

### Customer ZIP Code Validation

Customer ZIP codes were compared with the `Geolocation` lookup table.

The relationship checked was:

```text
Customers[Customer Zip Code]
    →
Geolocation[Zip Code]
```

A `Left Anti` join identified customer records whose ZIP codes were not represented in `Geolocation`.

Because some ZIP codes contained fewer than five characters, a temporary normalized ZIP field was created using:

```powerquery
Text.PadStart(Text.From([Customer Zip Code]), 5, "0")
```

For example:

```text
7729 → 07729
8980 → 08980
6930 → 06930
```

The same normalization was applied to the geolocation ZIP field.

After repeating the validation using the normalized ZIP values, **278 customer records remained unmatched**.

Therefore, missing leading zeros were not the primary cause of the unmatched ZIP records.

---

### City-State Validation for Unmatched ZIP Records

The 278 unmatched customer records were investigated further using:

```text
Customer City + Customer State
```

against:

```text
Geolocation[City] + Geolocation[State]
```

Results:

```text
278 records unmatched at ZIP level
221 records matched successfully at City-State level
57 records remained unmatched at City-State level
```

The 57 remaining records represented **50 distinct City-State combinations**.

This indicates two different levels of geolocation coverage issues:

1. **221 records**
   - ZIP code was not represented in `Geolocation`
   - City-State combination was valid and represented

2. **57 records**
   - ZIP code was not represented
   - City-State combination also did not match
   - These records represented 50 distinct City-State combinations

The remaining 50 City-State combinations were not investigated further because resolving them would require additional city-name normalization, fuzzy matching, or external geographic validation.

No customer records were removed or modified.

---

### Geolocation Treatment Decision

The unmatched location records were preserved because there was insufficient evidence to determine corrected ZIP codes or city names reliably.

The issue was classified as:

```text
Geolocation coverage / naming inconsistency
```

rather than invalid customer identity data.

Temporary fields and queries used for:

- ZIP normalization
- Left Anti joins
- City-State investigation
- Group By analysis

were used only for data-quality assessment and should not be retained in the final analytical table.

---

### Final Cleaning Decision

No customer records were removed.

The final retained transformations include:

- standardized column names;
- standardized data types;
- preservation of all original customer identifiers;
- preservation of original customer location values.

The investigation confirmed:

- all `Customer ID` values are unique;
- repeated `Customer Unique ID` values are expected;
- all orders reference valid customers;
- all customer location fields are populated;
- 278 customer records cannot be matched to `Geolocation` at ZIP level;
- 221 of these can still be matched at City-State level;
- 57 records across 50 City-State combinations remain unresolved.

Unresolved geographic inconsistencies were documented rather than modified without reliable supporting evidence.
## Geolocation

### Overview

The `Geolocation` table provides geographic reference information used to enrich customer and seller location data.

The table contains the following geographic attributes:

- ZIP Code
- Latitude
- Longitude
- City
- State

Unlike dimension tables such as `Customers` or `Sellers`, the ZIP code field is not assumed to be a unique key because multiple geographic coordinate records may exist for the same ZIP code.

The table is primarily used as a geographic lookup source.

---

### Schema Standardization

Column names and data types were standardized for analytical consistency.

| Source Column | Standardized Column | Data Type |
|---|---|---|
| `geolocation_zip_code_prefix` | `Zip Code` | Text |
| `geolocation_lat` | `Latitude` | Decimal Number |
| `geolocation_lng` | `Longitude` | Decimal Number |
| `geolocation_city` | `City` | Text |
| `geolocation_state` | `State` | Text |

ZIP code was stored as text because it represents a geographic identifier rather than a numerical measure.

---

### ZIP Code Standardization

Some ZIP values may contain fewer than five visible digits when interpreted numerically.

To prevent leading-zero loss during geographic validation, a temporary standardized ZIP representation was created using:

```powerquery
Text.PadStart(Text.From([Zip Code]), 5, "0")
```

For example:

```text
2285 → 02285
7412 → 07412
```

This standardized representation was used only during validation against customer and seller ZIP codes.

The original geographic information was preserved.

---

### Coordinate Validation

Latitude and longitude fields were treated as geographic coordinates.

The following business rules were considered:

```text
-90 <= Latitude <= 90
-180 <= Longitude <= 180
```

No coordinate values were modified or inferred during preprocessing.

The geographic coordinates were retained as provided by the source dataset.

---

### Relationship with Sellers

Seller ZIP codes were compared with the `Geolocation` lookup.

The validation identified:

```text
7 seller records unmatched at ZIP level
```

ZIP normalization was performed to verify whether leading-zero formatting caused the issue.

After normalization, the same seven records remained unmatched.

The affected sellers were then compared using:

```text
Seller City + Seller State
```

against:

```text
Geolocation City + State
```

All seven records successfully matched at City-State level.

Therefore, the issue was classified as a ZIP-level geolocation coverage gap rather than invalid seller-location data.

No seller or geolocation records were modified.

---

### Relationship with Customers

Customer ZIP codes were also compared with the `Geolocation` lookup.

After ZIP normalization:

```text
278 customer records remained unmatched at ZIP level
```

A second validation was performed using:

```text
Customer City + Customer State
```

Results:

```text
221 records matched at City-State level
57 records remained unmatched
```

The remaining 57 customer records represented:

```text
50 distinct City-State combinations
```

These remaining discrepancies may result from:

- incomplete geographic lookup coverage;
- city naming differences;
- spelling inconsistencies;
- source-data naming variations.

No automatic correction was applied because reliable replacement values could not be determined.

---

### Geographic Coverage Decision

The `Geolocation` table was treated as a reference dataset rather than a complete authoritative list of all ZIP codes.

Unmatched customer and seller locations were therefore preserved.

No geographic record was fabricated or inferred solely to force a match.

Location coverage issues were documented for downstream analysis.

---

### Final Cleaning Decision

The final preprocessing treatment included:

- standardized column names;
- standardized geographic data types;
- treating ZIP codes as text identifiers;
- temporary five-character ZIP normalization for validation;
- validation of geographic relationships with `Customers` and `Sellers`;
- preservation of original geographic source values.

No records were removed solely because they failed to match another table.