# Data Dictionary — Shipments Data Modeling

This document describes every table, column, relationship, measure and source lineage in `Modeling.pbix`.

- **Source workbook:** `raw_tables.xlsx`
- **Model file:** `Modeling.pbix`
- **Naming convention:** `snake_case` for all tables and columns
- **Key convention:** surrogate integer keys are generated with an index column inside Power Query and named `<entity>_key` (or `*_id` where the source already provided a business key)

---

## 1. Model Summary

| Layer | Table | Type | Grain | Rows |
|---|---|---|---|---:|
| Dimension | `dim_customer` | Dimension | One row per customer | 60 |
| Dimension | `dim_products` | Dimension | One row per product | 60 |
| Dimension | `dim_order_flags` | Dimension (junk) | One row per channel × status × priority | 14 |
| Dimension | `dim_geo` | Dimension | One row per city | 20 |
| Dimension | `dim_campaign` | Dimension | One row per campaign | 6 |
| Dimension | `dim_date` | Date dimension (calculated) | One row per calendar day | 730 |
| Fact | `fact_sales` | Fact | One row per order line item | 200 |
| Fact | `fact_order_process` | Fact (process) | One row per order *(currently duplicated — see note)* | 97 |
| Fact | `fact_inventory` | Fact (monthly snapshot) | One row per product × month | 288 |
| Fact | `fact_campaign_spend` | Fact | One row per campaign × day | 140 |
| Fact | `fact_promotion_coverage` | Fact (bridge) | One row per campaign × promoted SKU | 30 |
| Fact | `fact_sales_targets` | Fact | One row per monthly target | 20 |
| Support | `security` | Support | One row per authorised user | 5 |
| Measures | `_measures` | Measure table | — | — |

---

## 2. Dimension Tables

### `dim_customer`

One row per customer, enriched with primary contact, credit details, address and region.

| Column | Type | Key | Description | Source |
|---|---|---|---|---|
| `customer_id` | Whole number | PK | Business customer identifier | `CUST_MASTER.CustomerID` (test ID `9999` removed) |
| `customer_name` | Text | | Customer / company name | `CUST_MASTER.CustomerName` |
| `segment` | Text | | Customer segment (`SMB`, `Mid-Market`, `Enterprise`) | `CUST_MASTER.Segment` |
| `account_manager` | Text | | Assigned account manager | `CUST_MASTER.AccountManager` |
| `payment_terms` | Text | | Payment terms (`Prepaid`, `Net 15`, `Net 30`, `Net 60`) | `CUST_MASTER.PaymentTerms` |
| `contact_name` | Text | | Primary contact name | `customer_contacts.ContactName` where `IsPrimary = true` |
| `contact_email` | Text | | Primary contact email | `customer_contacts.Email` where `IsPrimary = true` |
| `credit_limit` | Whole number | | Customer credit limit | `user_details.CreditLimit` |
| `phone` | Text | | Customer phone number | `user_details.Phone` |
| `street` | Text | | Street address | `Address.Street` |
| `city` | Text | | Customer city | `Address.CityName` |
| `region` | Text | | Sales region (`North America`, `Europe`, `Asia Pacific`, `Latin America`, `Middle East`) | `cities.RegionName` |

**Cleaning notes**

- Removed `CUST_MASTER` row `CustomerID = 9999`, `CustomerName = "TEST ACCOUNT"` (no address or hash/source keys).
- `customer_contacts` was filtered to `IsPrimary = true` before joining → exactly one primary contact per customer.
- Dropped `AddressID`, `hash_key`, `source_id`, `IsPrimary`.

---

### `dim_products`

One row per valid catalogue product.

| Column | Type | Key | Description | Source |
|---|---|---|---|---|
| `product_key` | Whole number | PK | Surrogate product key (index after filtering) | Added in Power Query |
| `product_code` | Text | | Natural product code (e.g. `ELE-001`) | `products.ProductCode` |
| `product_name` | Text | | Product name (e.g. `Laptops M001`) | `products.ProductName` |
| `brand` | Text | | Brand name | `products.Brand` |
| `subcategory` | Text | | Subcategory (e.g. `Laptops`, `Phones`) | `products.SubcategoryName` |
| `category` | Text | | Top-level category (`Electronics`, `Apparel`, `Home`, `Sports`, `Beauty`, `Industrial`) | Split from `subcategories.CategorySubcategory` (`category\|subcategory`) |
| `price` | Decimal number | | List unit price | `products.UnitPrice` |
| `primary_supplier` | Text | | Primary supplier name | `products.PrimarySupplier` |

**Cleaning notes**

- Removed test product `ZZZ-000` (`DO NOT USE`).
- Removed two rows with missing `Brand`, `UnitPrice`, `PrimarySupplier`: `ELE-901 Audio M020` and `HOM-902 Kitchen M006`. Both duplicated the names of valid products (`ELE-020 Audio M020`, `HOM-006 Kitchen M006`) and had no usable attributes.
- Split `subcategories` on `|` into `category` and `subcategory`, and capitalised category names (`Text.Proper`).
- Dropped `ProductDescription`, `hash_key`, `source_id` (descriptive/technical columns not needed for analysis).

---

### `dim_order_flags`

Junk dimension combining order channel, status and priority. One row per distinct combination found in the two order sheets (14 combinations).

| Column | Type | Key | Description | Source |
|---|---|---|---|---|
| `flag_key` | Whole number | PK | Surrogate key | Added in Power Query (index after distinct) |
| `channel` | Text | | Readable order channel | `channels.channel_name` (hard-coded lookup) |
| `status` | Text | | Order status (`Delivered`, `Shipped`, `Processing`) | `ORDERS_2025` / `ORDERS_2026` `Status` |
| `priority` | Text | | Priority (`Standard`, `Express`) | `ORDERS_2025` / `ORDERS_2026` `Priority` |
| `channel_code` | Whole number | | Source channel code (`10`, `20`, `30`, `40`) | `ORDERS_2025` / `ORDERS_2026` `OrderChannel` |

**Channel mapping**

| Code | Channel |
|---:|---|
| 10 | Online Store |
| 20 | Retail Partener *(typo in hard-coded query — should be "Retail Partner")* |
| 30 | Wholesale |
| 40 | Field Sale |

**Cleaning notes**

- Built from `Table.Combine({ORDERS_2025, ORDERS_2026})` after dropping order-level columns, then `Table.Distinct`.
- Channel name is mapped from a **hard-coded** `channels` query (`Table.FromRows`), not from the Excel workbook.

---

### `dim_geo`

One row per city with its region.

| Column | Type | Key | Description | Source |
|---|---|---|---|---|
| `geo_key` | Whole number | PK | Surrogate city key | Added in Power Query (index) |
| `city` | Text | | City name | `cities.CityName` |
| `region` | Text | | Region name | `cities.RegionName` |

**Cleaning notes:** removed duplicate `CityName` rows before adding the index key. Used for both ship-to and bill-to roles on `fact_sales`.

---

### `dim_campaign`

One row per marketing campaign.

| Column | Type | Key | Description | Source |
|---|---|---|---|---|
| `campaign_key` | Whole number | PK | Surrogate campaign key | Added in Power Query (index) |
| `campaign_name` | Text | | Campaign name | `CAMPAIGN_LOG.CampaignName` |
| `channel` | Text | | Campaign channel (`Email`, `Social`, `Display`, `Paid Search`) | `CAMPAIGN_LOG.Channel` |
| `start_date` | Date | | Campaign start date | `CAMPAIGN_LOG.StartDate` |
| `end_date` | Date | | Campaign end date | `CAMPAIGN_LOG.EndDate` |
| `budget` | Whole number | | Campaign budget | `CAMPAIGN_LOG.Budget` |

**Campaigns in the model**

| Key | Campaign | Channel | Start | End | Budget |
|---:|---|---|---|---|---:|
| 1 | Spring Launch | Email | 2025-03-01 | 2025-03-31 | 8,000 |
| 2 | Summer Sale | Social | 2025-06-15 | 2025-07-15 | 15,000 |
| 3 | Back to School | Display | 2025-08-20 | 2025-09-10 | 9,000 |
| 4 | Black Friday | Paid Search | 2025-11-25 | 2025-11-30 | 30,000 |
| 5 | New Year Clearance | Email | 2026-01-02 | 2026-01-20 | 7,000 |
| 6 | Spring Launch 2026 | Social | 2026-03-01 | 2026-03-31 | 12,000 |

Dropped the daily metric columns (`Date`, `Impressions`, `Clicks`, `Spend`) because they live in `fact_campaign_spend`.

---

### `dim_date`

Calculated date dimension created with `CALENDARAUTO()`.

| Column | Type | Key | Description | Expression |
|---|---|---|---|---|
| `Date` | Date | PK | Calendar date, 2025-01-01 → 2026-12-31 (730 rows) | `CALENDARAUTO()` |
| `year` | Whole number | | Calendar year | `YEAR(dim_date[Date])` |
| `month` | Whole number | | Month number (1–12) | `MONTH(dim_date[Date])` |

**Notes**

- Covers every full year touched by the model dates.
- Not currently marked as the official date table and Auto date/time is still enabled — hidden `LocalDateTable_*` tables exist in the model (see roadmap).
- Suggested enrichments: month name, quarter, month-year, week number, sort-by column.

---

## 3. Fact Tables

### `fact_sales`

Order-line grain sales fact. One row per `order_line_items` line (200 rows).

| Column | Type | Key | Description | Source |
|---|---|---|---|---|
| `line_id` | Text | PK | Order line identifier | `order_line_items.LineID` |
| `order_id` | Text | | Order identifier | `order_line_items.OrderID` |
| `product_key` | Whole number | FK → `dim_products` | Product key (null on 3 unmatched legacy product names) | Lookup by `ProductName` |
| `customer_id` | Whole number | FK → `dim_customer` | Customer key | Lookup via order `CustomerName` |
| `bill_to_city_key` | Whole number | FK → `dim_geo` *(inactive)* | Bill-to city key | Lookup via order `BillToCity` |
| `ship_to_city_key` | Whole number | FK → `dim_geo` *(active)* | Ship-to city key | Lookup via order `ShipToCity` |
| `flag_key` | Whole number | FK → `dim_order_flags` | Channel/status/priority key | Lookup on `OrderChannel`, `Status`, `Priority` |
| `order_date` | Date/Time | FK → `dim_date` *(active)* | Order timestamp | `order.OrderDate` |
| `quantity` | Whole number | | Units ordered | `order_line_items.Quantity` |
| `price` | Decimal number | | Unit selling price | `order_line_items.UnitPrice` |
| `cost` | Decimal number | | Unit cost | `order_line_items.UnitCost` |
| `discount` | Decimal number | | Discount rate (0, 0.05, 0.10, 0.15) | `order_line_items.DiscountPct` |
| `line_total` | Decimal number | | Line sales amount | `order_line_items.LineTotal` |

**Notes**

- Dropped denormalised order columns after lookup (`CustomerName`, `CustomerCity`, `RegionName`, `ShipToCity`, `BillToCity`, `OrderChannel`, `Status`, `Priority`, `OrderTotal`, `ProductName`).
- `line_total` currently equals `quantity × price` in the source (discount is not applied). See the README validation section.
- 3 lines with product names not present in `dim_products` (`Legacy Widget X9`, `Old Model A0`, `Retired Cable Z1`) have a null `product_key`.

---

### `fact_order_process`

Order fulfilment and order-to-cash process dates. Intended grain: one row per order.

| Column | Type | Key | Description | Source |
|---|---|---|---|---|
| `order_id` | Text | | Order identifier | `order.OrderID` |
| `customer_id` | Whole number | FK → `dim_customer` | Customer key | Lookup via `CustomerName` |
| `order_date` | Date/Time | FK → `dim_date` *(active)* | Order date/time | `order.OrderDate` |
| `ship_date` | Date | | Ship date | `shipments.ShipDate` |
| `delivery_date` | Date | | Delivery date | `shipments.DeliveryDate` |
| `invoice_date` | Date | | Invoice date | `INVOICES.InvoiceDate` |
| `payment_date` | Date | | Payment date | `payments.PayDate` |
| `order_to_date` | Whole number | | Days from order date to payment date | `DATEDIFF(fact_order_process[order_date], fact_order_process[payment_date], DAY)` |

**Notes**

- Four additional inactive relationships exist between this table and `dim_date` for `ship_date`, `delivery_date`, `invoice_date` and `payment_date` (role-playing dates; use `USERELATIONSHIP` in measures).
- Carrier-level columns from `shipments` (`ShipmentID`, `ShipMode`), invoice/payment keys and amounts were dropped in the merge.
- Current row count is **97 rows for 80 orders** because sequential left joins to multiple shipments per order (10 orders) and multiple payments per invoice (5 invoices) multiplied rows. This is a known grain issue to be resolved by aggregating child tables to order level before merging.
- 22 rows have no payment date (`order_to_date` blank) because the corresponding orders are not yet paid/invoiced.

---

### `fact_inventory`

Monthly inventory snapshot, unpivoted from the wide `inventory` sheet.

| Column | Type | Key | Description | Source |
|---|---|---|---|---|
| `product_key` | Whole number | FK → `dim_products` | Product key | Lookup via `inventory.ProductName` |
| `month` | Date | FK → `dim_date` *(active)* | First day of the inventory month (2025-01-01 → 2025-12-01) | Unpivoted column headers `2025-01` … `2025-12` converted to date |
| `units` | Whole number | | Units on hand for that product and month | Unpivoted values |

**Notes**

- 24 products × 12 months = 288 rows; units total 73,922.
- Only 24 of the 60 products appear in the inventory sheet; the other 36 have no inventory rows.
- Because `month` is the first day of the month, day-level filtering on `dim_date` shows inventory only for the 1st of each month.

---

### `fact_campaign_spend`

Daily campaign performance metrics.

| Column | Type | Key | Description | Source |
|---|---|---|---|---|
| `campaign_key` | Whole number | FK → `dim_campaign` | Campaign key | Lookup on campaign name, channel, start/end date, budget |
| `date` | Date | FK → `dim_date` | Metric date | `CAMPAIGN_LOG.Date` |
| `impressions` | Whole number | | Ad impressions | `CAMPAIGN_LOG.Impressions` |
| `clicks` | Whole number | | Ad clicks | `CAMPAIGN_LOG.Clicks` |
| `spend` | Decimal number | | Campaign spend | `CAMPAIGN_LOG.Spend` |

**Notes**

- 140 daily rows across 6 campaigns; spend 78,840.65; impressions 7,019,888; clicks 223,744.
- No duplicate campaign/date pairs; every date lies within its campaign start/end window.
- Relationship to `dim_date` is currently **1:1 bidirectional** in the model and should be changed to many-to-one single direction.

---

### `fact_promotion_coverage`

Bridge-style fact linking campaigns to the products they promote. Grain: one row per campaign × promoted SKU.

| Column | Type | Key | Description | Source |
|---|---|---|---|---|
| `campaign_key` | Whole number | FK → `dim_campaign` | Campaign key | Lookup via `CampaignName` |
| `product_key` | Whole number | FK → `dim_products` | Product key | Lookup via split `PromotedSKUs` → `dim_products.product_code` |

**Notes**

- Built by splitting the comma-separated `PromotedSKUs` column into rows, trimming spaces, then joining campaign and product.
- 30 campaign-SKU pairs; 29 matched. `DSC-001` (Black Friday) has no matching `product_code` → one null `product_key`.

---

### `fact_sales_targets`

Monthly revenue targets.

| Column | Type | Key | Description | Source |
|---|---|---|---|---|
| `date` | Date | FK → `dim_date` | First day of the target month (2025-02-01 → 2026-10-01) | `sales_targets.Period` (`yyyy-MM`) converted to date |
| `target_revenue` | Whole number | | Target revenue for the month | `sales_targets.TargetRevenue` |

**Notes**

- 20 monthly targets covering 2025-02 → 2026-10.
- Relationship to `dim_date` is currently **1:1 bidirectional** in the model and should be changed to many-to-one single direction.

---

## 4. Support Table

### `security`

User-to-region mapping for row-level security.

| Column | Type | Key | Description | Source |
|---|---|---|---|---|
| `user_email` | Text | | User principal name (email) used with `USERPRINCIPALNAME()` | `security.UserEmail` |
| `region` | Text | | Region the user is allowed to see | `security.Region` |

**Mapping**

| User email | Region |
|---|---|
| nora.adel@arka.com | North America |
| hans.weber@arka.com | Europe |
| kenji.sato@arka.com | Asia Pacific |
| diego.ramos@arka.com | Latin America |
| omar.farouk@arka.com | Middle East |

The table is visible in the model, related many-to-one from `dim_customer[region]` → `security[region]`. It is recommended to hide it and consider removing the relationship (the RLS expression reads it directly with `LOOKUPVALUE`).

---

## 5. Measures (`_measures`)

| Measure | Expression | Format | Description |
|---|---|---:|---|
| `total_sales` | `sum(fact_sales[line_total])` | `#,0` | Sum of line totals (currently gross of discount) |
| `total_orders` | `DISTINCTCOUNT(fact_sales[order_id])` | `0` | Distinct orders with at least one sales line |
| `total_active_customer` | `DISTINCTCOUNT(fact_sales[customer_id])` | `0` | Distinct customers with at least one sales line |
| `average_order_to_pay` | `AVERAGE(fact_order_process[order_to_date])` | — | Average days from order to payment; affected by duplicated rows in `fact_order_process` |

---

## 6. Relationships

| # | From | To | Cardinality | Direction | Active | Notes |
|---:|---|---|---|---|---|---|
| 1 | `fact_sales.customer_id` | `dim_customer.customer_id` | Many → One | Single | ✅ | |
| 2 | `fact_sales.product_key` | `dim_products.product_key` | Many → One | Single | ✅ | Nulls possible (3 legacy product lines) |
| 3 | `fact_sales.flag_key` | `dim_order_flags.flag_key` | Many → One | Single | ✅ | |
| 4 | `fact_sales.ship_to_city_key` | `dim_geo.geo_key` | Many → One | Single | ✅ | Active geo role |
| 5 | `fact_sales.bill_to_city_key` | `dim_geo.geo_key` | Many → One | Single | ❌ | Inactive; activate with `USERELATIONSHIP` |
| 6 | `fact_sales.order_date` | `dim_date.Date` | Many → One | Single | ✅ | |
| 7 | `fact_inventory.product_key` | `dim_products.product_key` | Many → One | Single | ✅ | |
| 8 | `fact_inventory.month` | `dim_date.Date` | Many → One | Single | ✅ | Month rows land on day 1 |
| 9 | `fact_campaign_spend.campaign_key` | `dim_campaign.campaign_key` | Many → One | Single | ✅ | |
| 10 | `fact_campaign_spend.date` | `dim_date.Date` | **1:1 (should be M:1)** | **Both (should be Single)** | ✅ | ⚠️ Roadmap #4 |
| 11 | `fact_promotion_coverage.campaign_key` | `dim_campaign.campaign_key` | Many → One | Single | ✅ | |
| 12 | `fact_promotion_coverage.product_key` | `dim_products.product_key` | Many → One | Single | ✅ | Nulls possible (1 SKU) |
| 13 | `fact_order_process.customer_id` | `dim_customer.customer_id` | Many → One | Single | ✅ | |
| 14 | `fact_order_process.order_date` | `dim_date.Date` | Many → One | Single | ✅ | |
| 15 | `fact_order_process.ship_date` | `dim_date.Date` | Many → One | Single | ❌ | Inactive date role |
| 16 | `fact_order_process.delivery_date` | `dim_date.Date` | Many → One | Single | ❌ | Inactive date role |
| 17 | `fact_order_process.invoice_date` | `dim_date.Date` | Many → One | Single | ❌ | Inactive date role |
| 18 | `fact_order_process.payment_date` | `dim_date.Date` | Many → One | Single | ❌ | Inactive date role |
| 19 | `fact_sales_targets.date` | `dim_date.Date` | **1:1 (should be M:1)** | **Both (should be Single)** | ✅ | ⚠️ Roadmap #4 |
| 20 | `dim_customer.region` | `security.region` | Many → One | Single | ✅ | RLS helper relationship |
| 21–23 | `dim_campaign.start_date`, `dim_campaign.end_date`, `dim_date.Date` | Hidden `LocalDateTable_*` | Many → One | Single | ✅ | Auto date/time artifacts — remove by disabling auto date/time |

---

## 7. Row-Level Security

| Role | Table | Filter expression | Notes |
|---|---|---|---|
| `Regional Access` | `dim_customer` | `[region] = LOOKUPVALUE(security[region], security[user_email], USERPRINCIPALNAME())` | Role has no members in the `.pbix`; assign in Power BI service. Filters customer-level facts through `dim_customer`; does not scope `dim_geo`, campaigns, inventory or targets. |

---

## 8. Power Query Architecture & Staging Queries

| Query group | Queries |
|---|---|
| `01_Stage` | `Address`, `CAMPAIGN_LOG`, `campaign_skus`, `cities`, `CUST_MASTER`, `customer_contacts`, `exchange_rates`, `inventory`, `invoice_lines`, `INVOICES`, `order_line_items`, `ORDERS_2025`, `ORDERS_2026`, `payments`, `products`, `regions`, `sales_targets`, `security`, `shipments`, `subcategories`, `user_details`, plus helper queries `order` (combined orders) and `channels` (hard-coded code → name map) |
| `02_Dimensions` | `dim_products`, `dim_campaign`, `dim_geo`, `dim_order_flags`, `dim_customer` |
| `03_Facts` | `fact_inventory`, `fact_sales_targets`, `fact_campaign_spend`, `fact_order_process`, `fact_sales`, `fact_promotion_coverage` |
| `04_Support` | `security` |

**Excel source sheets not staged at all:** `Sheet1` (duplicate of `shipments`), `dim_order` (redundant OrderID list).

**Staged but not loaded:** `regions` (redundant with `cities`), `exchange_rates` (no currency column in facts), `invoice_lines` (invoice amounts already reconcile with order totals).

All Excel imports use:

```m
Source = Excel.Workbook(File.Contents("<local path>\\raw_tables.xlsx"), null, true)
```

Update this path in **Data source settings** after cloning the repository.
