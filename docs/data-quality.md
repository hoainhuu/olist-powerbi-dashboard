---

## Ghi vào `data-quality.md`

```markdown
# Data Quality Assessment

## Orders

### Dataset Profile

- Total orders: **99,441**
- Duplicate `Order ID`: **0**
- Invalid `Order ID`: **0**
- Missing `Purchase Date`: **0**
- Missing `Estimated Delivery Date`: **0**
- `Order Status`: **8 distinct values with no missing values**

Some lifecycle timestamps contain missing values:

- `Approved Date`: less than 1% missing
- `Carrier Handover Date`: approximately 2% missing
- `Delivered Date`: approximately 3% missing

Missing lifecycle timestamps were not automatically removed because they may be valid for orders that were canceled, unavailable, processing, shipped, or otherwise had not completed the delivery lifecycle.

---

### Issue 1 — Delivered Orders Without Delivery Timestamp

**Rule**

`Order Status = delivered` AND `Delivered Date = null`

**Affected records:** 8

These records contain a business-rule inconsistency because an order marked as delivered is expected to have an actual delivery timestamp.

**Treatment**

Records were preserved rather than deleted because other order attributes remain usable.

The affected records are flagged as:

`Missing Delivered Date`

They should be excluded from calculations that require an actual delivery timestamp.

---

### Issue 2 — Carrier Handover Before Approval

**Rule**

`Carrier Handover Date < Approved Date`

**Affected records:** 1,359

The time discrepancies range from very small timestamp differences to substantial gaps exceeding several days.

The discrepancies were classified into:

- `≤ 1 Hour`
- `1–24 Hours`
- `1–7 Days`
- `> 7 Days`

**Treatment**

Orders were preserved, but the inconsistent timestamps should not be used directly in metrics that calculate processing time between approval and carrier handover.

---

### Issue 3 — Delivery Before Carrier Handover

**Rule**

`Delivered Date < Carrier Handover Date`

**Affected records:** 23

Severity distribution:

| Severity   | Records |
| ---------- | ------: |
| ≤ 1 Hour   |       2 |
| 1–24 Hours |       5 |
| 1–7 Days   |      13 |
| > 7 Days   |       3 |
| **Total**  |  **23** |

The majority of these inconsistencies exceed one day, indicating that they cannot be explained solely as small timestamp-ordering differences.

**Treatment**

Records were preserved for analyses where the affected timestamps are not required.

They should be excluded from metrics based on the duration between carrier handover and customer delivery.

---

## Data Quality Strategy

The project follows a preserve-and-flag strategy rather than blindly removing anomalous records.

Records are removed only when the entire observation is considered unusable. When an issue affects only a specific attribute or business metric, the record is retained and the inconsistency is explicitly flagged.

This approach preserves usable information while preventing unreliable fields from contaminating downstream KPI calculations.

## OrderItems

### Dataset Profile

- Total records: **112,650**
- Grain: one row per item within an order
- Logical composite key: `Order ID + Order Item ID`
- Duplicate composite keys: **0**
- Missing required values: **0**
- Transformation errors: **0**

The table showed a high level of structural completeness and consistency.

---

### Composite Key Validation

Because a single order can contain multiple products, `Order ID` alone is not unique in the `OrderItems` table.

The expected logical key is:

`Order ID + Order Item ID`

A temporary composite key was generated and profiled.

Results:

- Count: **112,650**
- Distinct: **112,650**
- Unique: **112,650**
- Empty: **0**
- Error: **0**

Therefore, no duplicate records were identified at the intended table grain.

**Status:** PASS

---

### Product Price Validation

Business rule:

`Product Price > 0`

Results:

- Minimum price: `0.85`
- Maximum price: `6,735`
- Zero-price records: `0`
- Negative-price records: `0`

No invalid product prices were identified.

The maximum price was treated as a potential statistical outlier but not as a data-quality error because high price alone is insufficient evidence of incorrect data.

**Status:** PASS

---

### Freight Value Validation

Business rule:

`Freight Value >= 0`

Results:

- Minimum freight value: `0`
- Maximum freight value: `409.68`
- Negative freight values: `0`
- Zero freight values: **383**

The 383 zero-freight records were investigated.

No missing identifiers, missing product prices, or other structural anomalies were identified within this group.

Zero freight values were therefore retained.

**Treatment:** Preserve

---

### Freight-to-Price Ratio Investigation

A temporary ratio was calculated as:

`Freight Value / Product Price`

A total of **4,124 records** had freight costs greater than their corresponding product prices.

The maximum observed ratio was approximately:

`26.24`

High ratios were not automatically classified as invalid because the ratio can become very large when the underlying product price is very low.

Additional investigation considered:

- product weight;
- product dimensions;
- seller state;
- customer state.

Among the 4,124 records:

| Shipping Scope |   Records |    Share |
| -------------- | --------: | -------: |
| Cross State    |     3,554 |      86% |
| Same State     |       570 |      14% |
| **Total**      | **4,124** | **100%** |

Most high-ratio shipments occurred across state boundaries.

This provides reasonable logistics context for higher freight costs, although state-level geography alone does not fully explain shipping distance.

No records were removed based solely on the freight-to-price ratio.

**Treatment:** Preserve and document

---

### Referential Integrity

Foreign-key consistency was validated using Left Anti joins.

| Relationship                                    | Unmatched Records | Status |
| ----------------------------------------------- | ----------------: | ------ |
| `OrderItems[Order ID] → Orders[Order ID]`       |                 0 | PASS   |
| `OrderItems[Product ID] → Products[Product ID]` |                 0 | PASS   |
| `OrderItems[Seller ID] → Sellers[Seller ID]`    |                 0 | PASS   |

No orphan references were detected.

---

### Cleaning Decision

No records were removed from the `OrderItems` table.

The investigation followed a preserve-first approach:

- valid zero freight values were retained;
- high freight-to-price ratios were investigated rather than automatically treated as errors;
- statistical outliers were not removed without evidence of invalid business data;
- foreign-key integrity was confirmed before loading the final dataset.

Temporary profiling fields such as the composite key and freight-to-price ratio were used for investigation and can be removed from the final semantic model when they are not required for reporting.

## Payments

### Dataset Profile

- Total records: **103,886**
- Grain: one row per payment record within an order
- Logical composite key: `Order ID + Payment Sequence`
- Duplicate composite keys: **0**
- Missing values: **0**
- Transformation errors: **0**

---

### Composite Key Validation

`Order ID` alone is not unique because an order may contain multiple payment records.

The combination:

```text
Order ID + Payment Sequence
```

was validated using a temporary composite key.

Results:

- Count: **103,886**
- Distinct: **103,886**
- Unique: **103,886**
- Empty: **0**
- Error: **0**

**Status:** PASS

---

### Payment Type Quality

Five payment categories were present:

- `credit_card`
- `boleto`
- `voucher`
- `debit_card`
- `not_defined`

Three records contained `not_defined`.

All three records had:

- `Payment Value = 0`
- corresponding `Order Status = canceled`

These records were considered explainable by order cancellation and were retained.

**Treatment:** Preserve

---

### Payment Installment Anomalies

Two records contained:

```text
Payment Installment = 0
```

Both records had:

- `Payment Type = credit_card`
- positive `Payment Value`
- `Payment Sequence = 2`

No corresponding sequence `1` payment record was found for these orders.

These records were classified as **payment metadata anomalies**.

Because the intended installment count and missing payment sequence could not be reliably reconstructed, no correction was applied.

**Anomaly count:** 2

**Treatment:** Preserve and document

---

### Payment Value Validation

Business rule:

```text
Payment Value >= 0
```

Results:

- Minimum: `0`
- Maximum: `13,664.08`
- Negative values: `0`
- Zero-value payments: **9**

Zero-value payments consisted of:

| Payment Type  | Interpretation                                                                   |
| ------------- | -------------------------------------------------------------------------------- |
| `not_defined` | Associated with canceled orders                                                  |
| `voucher`     | Retained because zero-value voucher records may represent valid payment behavior |

No records were removed based solely on a zero payment value.

**Status:** PASS with documented edge cases

---

### Referential Integrity

The relationship:

```text
Payments[Order ID] → Orders[Order ID]
```

was tested using a Left Anti join.

Result:

```text
Unmatched records = 0
```

No orphan payment records were detected.

**Status:** PASS

---

### Cleaning Decision

No rows were removed from the `Payments` table.

The cleaning strategy prioritized preservation of source data when no reliable correction rule was available.

Documented edge cases included:

- 3 canceled orders with `Payment Type = not_defined`
- 2 payment metadata anomalies with `Payment Installment = 0`
- 9 zero-value payment records

All values were retained unless a clear data-quality violation could be proven.

## Reviews

### Dataset Profile

- Total records: **99,224**
- Grain: one row per review record associated with an order
- Logical composite key: `Review ID + Order ID`
- Duplicate composite keys: **0**
- Transformation errors: **0**

---

### Composite Key Validation

`Review ID` alone was not unique:

```text
Count    = 99,224
Distinct = 98,410
Unique   = 97,621
```

`Order ID` was also not unique:

```text
Count    = 99,224
Distinct = 98,673
Unique   = 98,126
```

The combination:

```text
Review ID + Order ID
```

was therefore tested as the logical composite key.

Results:

```text
Count    = 99,224
Distinct = 99,224
Unique   = 99,224
Empty    = 0
Error    = 0
```

No duplicate composite keys were detected.

**Status:** PASS

---

### Review Score Quality

Business rule:

```text
1 <= Review Score <= 5
```

Results:

- Minimum: `1`
- Maximum: `5`
- Distinct score values: `5`
- Missing values: `0`
- Errors: `0`
- Average: approximately `4.09`

All review scores satisfied the expected rating range.

**Status:** PASS

---

### Review Text Completeness

Written review fields are optional.

`Review Title` contained a high proportion of missing text:

- approximately **88%** missing
- 87,656 values were originally represented as empty strings

`Review Comment` also contained a substantial proportion of missing text:

- approximately **59%** missing

These values were not considered data-quality violations because customers may submit a review score without providing written comments.

Empty strings were standardized to `null` to create a consistent missing-value representation.

**Treatment:** Standardize empty strings to `null`; preserve all records.

---

### Review Date Sequence Validation

Business rule:

```text
Review Creation Date <= Review Answer Date
```

A validation rule was applied to identify any review answer timestamp occurring before its creation timestamp.

Result:

```text
Valid                  = 99,224
Answer Before Creation = 0
```

No date-sequence inconsistencies were detected.

**Status:** PASS

---

### Referential Integrity

The relationship:

```text
Reviews[Order ID] → Orders[Order ID]
```

was tested using a Left Anti join.

Result:

```text
Unmatched records = 0
```

No orphan review records were detected.

**Status:** PASS

---

### Cleaning Decision

No rows were removed from the `Reviews` table.

The final data-quality treatment included:

- preserving all valid review scores;
- preserving reviews without optional written feedback;
- standardizing empty review text strings to `null`;
- retaining all valid review timestamps;
- confirming that every review references an existing order.

Temporary validation columns and joins were removed after profiling and quality checks.

## Products

### Dataset Profile

- Total records: **32,951**
- Grain: one row per product
- Logical key: `Product ID`
- Duplicate Product IDs: **0**
- Empty Product IDs: **0**
- Product ID errors: **0**

---

### Product Key Validation

`Product ID` was evaluated as the logical key.

Results:

```text
Count    = 32,951
Distinct = 32,951
Unique   = 32,951
Empty    = 0
Error    = 0
```

Every product record has a distinct and unique identifier.

**Status:** PASS

---

### Product Metadata Completeness

`Product Category` contained **610 missing values**, originally represented as empty strings.

The same group of products also lacked:

- `Product Name Length`
- `Product Description Length`
- `Product Photos Qty`

These records were not removed because the products remained identifiable and generally retained physical product attributes.

Empty category strings were standardized to `null`.

No category or descriptive metadata was imputed.

**Treatment:** Preserve records and standardize missing-value representation.

---

### Product Weight Quality

Initial validation identified:

```text
Missing = 2
Zero    = 4
```

The four zero-weight records contained non-zero product dimensions and therefore represented implausible physical measurements.

Because no reliable replacement weight could be derived, the following cleaning rule was applied:

```text
Product Weight = 0
        →
Product Weight = null
```

After cleaning:

```text
Missing = 6
Zero    = 0
Minimum valid weight = 2 g
Maximum valid weight = 40,425 g
```

No negative values or transformation errors were identified.

**Treatment:** Convert implausible zero-weight values to `null`.

---

### Product Dimension Quality

Business rules:

```text
Product Length > 0
Product Height > 0
Product Width > 0
```

Results:

| Attribute      | Missing | Zero |  Min |    Max | Status |
| -------------- | ------: | ---: | ---: | -----: | ------ |
| Product Length |       2 |    0 | 7 cm | 105 cm | PASS   |
| Product Height |       2 |    0 | 2 cm | 105 cm | PASS   |
| Product Width  |       2 |    0 | 6 cm | 118 cm | PASS   |

No invalid zero or negative dimensions were detected.

**Status:** PASS

---

### Category Translation Coverage

The product-category values were compared with the `CategoryTranslation` lookup using a Left Anti join.

After excluding products with missing category values, two categories were found without translation mappings:

```text
pc_gamer
portateis_cozinha_e_preparadores_de_alimentos
```

These two unmapped categories affected:

```text
13 products
```

This was classified as a lookup-table coverage issue rather than an invalid product-data issue.

The affected products were retained.

**Status:** PASS with documented lookup coverage gap

---

### Referential Integrity

The relationship:

```text
OrderItems[Product ID] → Products[Product ID]
```

was tested using a Left Anti join.

Result:

```text
Unmatched Product IDs = 0
```

No orphan product references were detected.

**Status:** PASS

---

### Cleaning Decision

No rows were removed from the `Products` table.

The final data-quality treatment included:

- preserving all 32,951 product records;
- standardizing missing product categories from empty strings to `null`;
- preserving missing catalog metadata rather than imputing unsupported values;
- converting four implausible zero-weight values to `null`;
- preserving valid product dimensions;
- documenting two category values missing from the translation lookup;
- confirming valid Product ID references from `OrderItems`.

The cleaning strategy prioritizes source-data preservation while correcting only values that can be confidently identified as invalid.

## Sellers

### Dataset Profile

- Total records: **3,095**
- Grain: one row per seller
- Logical key: `Seller ID`
- Duplicate Seller IDs: **0**
- Missing Seller IDs: **0**
- Seller ID errors: **0**

---

### Seller Key Validation

`Seller ID` was evaluated as the logical key.

Results:

```text
Count    = 3,095
Distinct = 3,095
Unique   = 3,095
Empty    = 0
Error    = 0
```

Every seller record has a distinct and unique identifier.

**Status:** PASS

---

### Seller Location Completeness

The following location attributes were evaluated:

```text
Seller Zip Code
Seller City
Seller State
```

All three fields contained:

- 0 missing values
- 0 transformation errors

No location fields required imputation or removal.

**Status:** PASS

---

### Geolocation ZIP Coverage

Seller ZIP codes were compared with the `Geolocation` lookup table using a `Left Anti` join.

Initial result:

```text
Unmatched sellers = 7
```

A five-character normalized ZIP key was then created to test whether the mismatch was caused by missing leading zeros.

Examples:

```text
2285 → 02285
7412 → 07412
```

After normalization:

```text
Unmatched sellers = 7
```

Therefore, leading-zero formatting was not the cause of the mismatch.

---

### City-State Consistency Check

The seven unmatched ZIP records were subsequently compared with the `Geolocation` table using:

```text
Seller City + Seller State
```

Result:

```text
Unmatched City-State combinations = 0
```

All seven sellers belong to city-state combinations that exist in `Geolocation`.

This indicates that the issue is limited to ZIP-level lookup coverage.

The seller records themselves remain geographically consistent at the city-state level.

**Classification:** Geolocation ZIP coverage gap

**Treatment:** Preserve seller records and original ZIP values.

---

### Seller Referential Integrity

The relationship:

```text
OrderItems[Seller ID] → Sellers[Seller ID]
```

was validated using a `Left Anti` join.

Result:

```text
Unmatched Seller IDs = 0
```

No orphan seller references were detected.

**Status:** PASS

---

### Cleaning Decision

No rows were removed from the `Sellers` table.

The final data-quality assessment concluded that:

- all Seller IDs are unique;
- all seller location fields are populated;
- all seller references from `OrderItems` are valid;
- seven seller ZIP codes are not covered by the `Geolocation` lookup;
- the seven affected sellers still have valid City-State combinations;
- the ZIP mismatch is therefore treated as a lookup coverage issue rather than invalid seller data.

No ZIP values were replaced or inferred because a reliable correction could not be determined from the available dataset.

## Customers

### Dataset Profile

- Total records: **99,441**
- Grain: one customer record associated with an order
- Logical key: `Customer ID`
- Distinct physical customers: **96,096** based on `Customer Unique ID`
- Missing Customer IDs: **0**
- Customer ID errors: **0**

---

### Customer ID Validation

`Customer ID` was evaluated as the logical key.

Results:

```text
Count    = 99,441
Distinct = 99,441
Unique   = 99,441
Empty    = 0
Error    = 0
```

Every customer record has a unique `Customer ID`.

**Status:** PASS

---

### Customer Unique ID Validation

`Customer Unique ID` represents the same underlying customer across potentially multiple orders.

Results:

```text
Count    = 99,441
Distinct = 96,096
Unique   = 93,099
Empty    = 0
Error    = 0
```

Because `Distinct < Count`, some customers appear in more than one order.

This is expected behavior and was not classified as duplicate data.

For distinct-customer analysis, `Customer Unique ID` should be used instead of `Customer ID`.

**Status:** PASS

---

### Customer Location Completeness

The following fields were checked:

```text
Customer Zip Code
Customer City
Customer State
```

All location fields contained:

```text
Missing = 0
Error   = 0
```

**Status:** PASS

---

### Order-Customer Referential Integrity

The relationship:

```text
Orders[Customer ID] → Customers[Customer ID]
```

was tested using a `Left Anti` join.

Result:

```text
Unmatched Customer IDs = 0
```

No orphan customer references were detected in `Orders`.

**Status:** PASS

---

### ZIP-Level Geolocation Coverage

Customer ZIP codes were compared with the `Geolocation` lookup table.

To eliminate formatting differences caused by leading zeros, both ZIP fields were temporarily normalized to five-character text values.

Example:

```text
7729 → 07729
8980 → 08980
```

After normalization:

```text
Customer records unmatched at ZIP level = 278
```

The same records remained unmatched after ZIP formatting normalization, indicating that leading-zero formatting was not sufficient to resolve the issue.

**Classification:** Geolocation ZIP coverage gap

---

### City-State Geolocation Validation

The 278 ZIP-unmatched customer records were subsequently tested using:

```text
Customer City + Customer State
```

Results:

```text
ZIP-unmatched records                = 278
Matched at City-State level          = 221
Still unmatched at City-State level  = 57
```

The remaining 57 records represented:

```text
50 distinct City-State combinations
```

Therefore:

```text
221 records
→ valid City-State coverage
→ ZIP-level lookup gap only

57 records
→ City-State also unmatched
→ unresolved geographic naming or coverage issue
```

No automatic correction was applied because reliable replacement values could not be derived from the available dataset.

---

### Unresolved Geographic Records

The remaining 57 customer records were not removed.

Possible causes include:

- incomplete geographic coverage;
- differences in city naming;
- spelling inconsistencies;
- source-data naming variations.

Further fuzzy matching or external geographic verification was considered outside the required preprocessing scope.

**Treatment:** Preserve and document.

---

### Cleaning Decision

No rows were removed from the `Customers` table.

The final data-quality assessment concluded that:

- all 99,441 `Customer ID` values are unique;
- repeated `Customer Unique ID` values represent repeat customers and are expected;
- customer location fields are complete;
- all orders reference valid customers;
- 278 customer records lack a ZIP-level match in `Geolocation`;
- 221 of those records remain valid at City-State level;
- 57 customer records across 50 City-State combinations remain geographically unresolved;
- no location values were replaced without reliable evidence.

Temporary geolocation-validation columns, merges, filters, and grouping steps were removed from the final analytical table.

## Geolocation

### Purpose

The `Geolocation` table serves as a geographic lookup for customer and seller locations.

Primary attributes:

```text
Zip Code
Latitude
Longitude
City
State
```

The table is used to support geographic analysis such as:

- customer location analysis;
- seller location analysis;
- regional analysis;
- map visualizations;
- freight and delivery analysis.

---

### ZIP Code Characteristics

`Zip Code` should not be interpreted as a unique row-level key.

A ZIP code may correspond to multiple geographic coordinate records.

Therefore, duplicate ZIP values were not automatically classified as duplicate records.

**Treatment:** Preserve geographic records.

---

### ZIP Formatting

ZIP codes were evaluated as text-based identifiers.

A standardized five-character representation was used temporarily during validation.

Example:

```text
2285 → 02285
7412 → 07412
```

ZIP normalization did not fully resolve the geographic lookup mismatches identified in related tables.

Therefore, leading-zero formatting was not considered the primary cause of the coverage issues.

---

### Seller Geolocation Coverage

Relationship tested:

```text
Sellers[Seller Zip Code]
    →
Geolocation[Zip Code]
```

Result:

```text
ZIP-level unmatched seller records = 7
```

Further validation using:

```text
Seller City + Seller State
```

returned:

```text
City-State unmatched records = 0
```

Therefore, all seven sellers remained geographically valid at City-State level.

**Classification:** ZIP-level lookup coverage gap.

---

### Customer Geolocation Coverage

Relationship tested:

```text
Customers[Customer Zip Code]
    →
Geolocation[Zip Code]
```

After ZIP standardization:

```text
ZIP-level unmatched customer records = 278
```

Further City-State validation produced:

```text
Matched at City-State level         = 221
Still unmatched at City-State level = 57
```

The remaining 57 records represented:

```text
50 distinct City-State combinations
```

These records were preserved because there was insufficient evidence to determine corrected geographic values.

**Classification:** Geographic coverage / naming inconsistency.

---

### Coordinate Quality Rules

Latitude and longitude were expected to satisfy:

```text
Latitude  : -90 to 90
Longitude : -180 to 180
```

Coordinates were preserved from the source dataset and were not manually imputed.

---

### Data Quality Impact

The identified geolocation gaps do not invalidate:

- customers;
- sellers;
- orders;
- payments;
- product transactions.

However, unmatched locations may affect analyses requiring precise geographic coordinates, including:

- detailed customer maps;
- detailed seller maps;
- distance calculations;
- ZIP-level freight analysis.

City-State level analysis remains available for most affected seller and customer records.

---

### Cleaning Decision

No geolocation records were artificially created to resolve unmatched locations.

The final data-quality treatment was to:

- preserve the original geographic dataset;
- standardize ZIP representation during validation;
- document ZIP-level coverage gaps;
- validate affected locations at City-State level when possible;
- preserve unresolved locations without unsupported correction.

This approach prioritizes source-data integrity over forced geographic matching.
