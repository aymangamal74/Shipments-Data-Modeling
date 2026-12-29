# Shipments Data Modeling — Power BI

An end-to-end **Power BI data modeling** project that turns a raw, multi-sheet Excel workbook (23 sheets) into a clean, documented **star schema** for analyzing sales, shipments, order-to-pay processing, inventory, campaigns, promotions and targets.

<p>
  <img alt="Power BI" src="https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black">
  <img alt="Power Query" src="https://img.shields.io/badge/Power%20Query-M%20%2F%20ETL-217346?logo=microsoft-excel&logoColor=white">
  <img alt="DAX" src="https://img.shields.io/badge/DAX-Measures-512BD4">
  <img alt="Excel" src="https://img.shields.io/badge/Source-Excel-217346?logo=microsoftexcel&logoColor=white">
</p>

---

## Table of Contents

- [Overview](#overview)
- [Repository Structure](#repository-structure)
- [Source Data](#source-data)
- [Data Model](#data-model)
- [Power Query / ETL Work](#power-query--etl-work)
- [DAX Measures](#dax-measures)
- [Date Table](#date-table)
- [Row-Level Security](#row-level-security)
- [Report](#report)
- [Validation & Data Quality Checks](#validation--data-quality-checks)
- [Known Issues & Improvement Roadmap](#known-issues--improvement-roadmap)
- [How to Open & Refresh](#how-to-open--refresh)
- [Skills Demonstrated](#skills-demonstrated)

---

## Overview

The source workbook (`raw_tables.xlsx`) contains operational data exported from several systems: customers and contacts, products, orders split across two yearly files, order line items, shipments, invoices, payments, campaign logs, inventory in a pivoted layout, targets and a security mapping table.

The Power BI model (`Modeling.pbix`) consolidates these sources into:

- **6 dimensions** — `dim_customer`, `dim_products`, `dim_order_flags`, `dim_geo`, `dim_campaign`, `dim_date`
- **6 fact tables** — `fact_sales`, `fact_order_process`, `fact_inventory`, `fact_campaign_spend`, `fact_promotion_coverage`, `fact_sales_targets`
- **1 support table** — `security` (used for row-level security)
- **1 measure table** — `_measures` with dedicated DAX measures

All transformations are implemented in **Power Query (M)** using a staged, layered approach. The model is organised into query groups (`01_Stage`, `02_Dimensions`, `03_Facts`, `04_Support`) so raw imports stay separate from dimension and fact loading queries.

---

## Repository Structure

```text
Shipments-Data-Modeling/
├── README.md                      # Project overview (this file)
├── Modeling.pbix                  # Power BI report + semantic model
├── raw_tables.xlsx                # Raw source workbook (23 sheets)
└── docs/
    └── DATA_DICTIONARY.md         # Table, column, relationship and lineage reference
```

---

## Source Data

`raw_tables.xlsx` contains 23 worksheets. Not every sheet is loaded — duplicates and unused extracts were intentionally kept out of the model.

| Sheet | Rows | Used in model | Role / Notes |
|---|---:|---|---|
| `CUST_MASTER` | 61 | ✅ | Customer master → `dim_customer` (test account `9999` removed) |
| `customer_contacts` | 153 | ✅ | Filtered to `IsPrimary = true` (60 rows) and merged into `dim_customer` |
| `user_details` | 60 | ✅ | Credit limit & phone merged into `dim_customer` |
| `Address` | 70 | ✅ | Street & city merged into `dim_customer` |
| `cities` | 20 | ✅ | City → region mapping for `dim_geo` and `dim_customer` |
| `products` | 63 | ✅ | Product master → `dim_products` (3 invalid/placeholder rows removed) |
| `subcategories` | 18 | ✅ | `category|subcategory` split and joined to products |
| `ORDERS_2025` | 40 | ✅ | Combined with `ORDERS_2026` into staging query `order` |
| `ORDERS_2026` | 40 | ✅ | Combined into `order`; both years share 80 unique OrderIDs |
| `order_line_items` | 200 | ✅ | Line-level sales → `fact_sales` |
| `shipments` | 85 | ✅ | Ship/delivery dates joined into `fact_order_process` |
| `INVOICES` | 68 | ✅ | Invoice dates joined into `fact_order_process` |
| `payments` | 65 | ✅ | Payment dates joined into `fact_order_process` |
| `CAMPAIGN_LOG` | 140 | ✅ | Split into `dim_campaign` (6 campaigns) and `fact_campaign_spend` (140 daily rows) |
| `campaign_skus` | 6 | ✅ | Comma-separated SKU lists split into `fact_promotion_coverage` (30 rows) |
| `inventory` | 24 × 12 | ✅ | Unpivoted month columns → `fact_inventory` (288 product-month rows) |
| `sales_targets` | 20 | ✅ | Monthly revenue targets → `fact_sales_targets` |
| `security` | 5 | ✅ | User email → region mapping for RLS |
| `Sheet1` | 85 | ❌ | Exact duplicate of `shipments` — ignored |
| `dim_order` | 80 | ❌ | Redundant list of OrderIDs already in the orders sheets — ignored |
| `regions` | 5 | ❌ | Redundant with `cities[RegionName]` — staged only |
| `exchange_rates` | 12 | ❌ | Staged only; no currency column exists in the fact sources |
| `invoice_lines` | 164 | ❌ | Staged only; invoice totals already reconcile with order totals |

---

## Data Model

Clean star schema with dimensions filtering fact tables on single-direction, many-to-one relationships.

```mermaid
erDiagram
    dim_customer ||--o{ fact_sales : "customer_id"
    dim_products ||--o{ fact_sales : "product_key"
    dim_order_flags ||--o{ fact_sales : "flag_key"
    dim_geo ||--o{ fact_sales : "ship_to_city_key (active)"
    dim_geo ||--o{ fact_sales : "bill_to_city_key (inactive)"
    dim_date ||--o{ fact_sales : "order_date"

    dim_products ||--o{ fact_inventory : "product_key"
    dim_date ||--o{ fact_inventory : "month"

    dim_campaign ||--o{ fact_campaign_spend : "campaign_key"
    dim_date ||--o{ fact_campaign_spend : "date"

    dim_campaign ||--o{ fact_promotion_coverage : "campaign_key"
    dim_products ||--o{ fact_promotion_coverage : "product_key"

    dim_customer ||--o{ fact_order_process : "customer_id"
    dim_date ||--o{ fact_order_process : "order_date (+ 4 inactive date roles)"

    dim_date ||--o{ fact_sales_targets : "date"

    security ||--o{ dim_customer : "region (RLS helper)"

    dim_customer {
        int customer_id PK
        string customer_name
        string segment
        string account_manager
        string payment_terms
        string contact_name
        string contact_email
        int credit_limit
        string phone
        string street
        string city
        string region
    }

    dim_products {
        int product_key PK
        string product_code
        string product_name
        string brand
        string subcategory
        string category
        decimal price
        string primary_supplier
    }

    dim_order_flags {
        int flag_key PK
        string channel
        string status
        string priority
        int channel_code
    }

    dim_geo {
        int geo_key PK
        string city
        string region
    }

    dim_campaign {
        int campaign_key PK
        string campaign_name
        string channel
        date start_date
        date end_date
        int budget
    }

    dim_date {
        date Date PK
        int year
        int month
    }

    fact_sales {
        string line_id
        string order_id
        int product_key FK
        int customer_id FK
        int bill_to_city_key FK
        int ship_to_city_key FK
        int flag_key FK
        datetime order_date FK
        int quantity
        decimal price
        decimal cost
        decimal discount
        decimal line_total
    }

    fact_inventory {
        int product_key FK
        date month FK
        int units
    }

    fact_campaign_spend {
        int campaign_key FK
        date date FK
        int impressions
        int clicks
        decimal spend
    }

    fact_promotion_coverage {
        int campaign_key FK
        int product_key FK
    }

    fact_order_process {
        string order_id
        int customer_id FK
        datetime order_date FK
        date ship_date
        date delivery_date
        date invoice_date
        date payment_date
        int order_to_date
    }

    fact_sales_targets {
        date date FK
        int target_revenue
    }
```

### Tables at a glance

| Table | Type | Grain | Rows |
|---|---|---|---:|
| `dim_customer` | Dimension | One row per customer | 60 |
| `dim_products` | Dimension | One row per product | 60 |
| `dim_order_flags` | Dimension | One row per channel / status / priority combination | 14 |
| `dim_geo` | Dimension | One row per city | 20 |
| `dim_campaign` | Dimension | One row per campaign | 6 |
| `dim_date` | Date dimension | One row per calendar day (2025-01-01 → 2026-12-31) | 730 |
| `fact_sales` | Fact | One row per order line item | 200 |
| `fact_order_process` | Fact (process) | Intended: one row per order — currently 97 rows for 80 orders (see roadmap) | 97 |
| `fact_inventory` | Fact (snapshot) | One row per product × month | 288 |
| `fact_campaign_spend` | Fact | One row per campaign × day | 140 |
| `fact_promotion_coverage` | Fact / bridge | One row per campaign × promoted SKU | 30 |
| `fact_sales_targets` | Fact | One row per monthly target | 20 |
| `security` | Support | One row per authorised user → region | 5 |
| `_measures` | Measure table | — | — |

**Design highlights**

- Surrogate integer keys (`product_key`, `flag_key`, `geo_key`, `campaign_key`) keep dimension relationships stable and compact.
- `fact_sales` holds **two roles** for geography: `ship_to_city_key` is the active relationship to `dim_geo`, while `bill_to_city_key` is inactive and can be activated with `USERELATIONSHIP`.
- `fact_order_process` holds **five date roles** against `dim_date` (`order_date` active; ship, delivery, invoice and payment dates inactive) for flexible process analysis.
- `dim_order_flags` collapses order channel, status and priority into one junk dimension.
- `fact_promotion_coverage` resolves the many-to-many relationship between campaigns and products (a campaign promotes many SKUs, a SKU can appear in several campaigns).
- `fact_inventory` was unpivoted from a 12-column wide sheet into tidy product-month rows ready for time-based analysis.

The full column-level reference is in [`docs/DATA_DICTIONARY.md`](docs/DATA_DICTIONARY.md).

---

## Power Query / ETL Work

### Layered query design

- **`01_Stage`** — raw Excel sheets and helper queries. Imports the workbook once per sheet, promotes headers, applies data types and prepares reusable clean tables (`order`, `channels`, `subcategories` split work, etc.).
- **`02_Dimensions`** — `dim_customer`, `dim_products`, `dim_order_flags`, `dim_geo`, `dim_campaign`.
- **`03_Facts`** — `fact_sales`, `fact_inventory`, `fact_campaign_spend`, `fact_promotion_coverage`, `fact_order_process`, `fact_sales_targets`.
- **`04_Support`** — `security` for row-level security.

### Source → model transformations

| Target table | Source(s) | Transformation summary |
|---|---|---|
| `dim_customer` | `CUST_MASTER`, `customer_contacts`, `user_details`, `Address`, `cities` | Removed test account `CustomerID = 9999`; kept `IsPrimary = true` contact; left-joined contact, credit/phone, street/city and region; removed `AddressID`, `hash_key`, `source_id`, `IsPrimary`; renamed to snake_case |
| `dim_products` | `products`, `subcategories` | Removed `ZZZ-000 DO NOT USE` and rows with null `Brand` (two placeholder duplicates of valid products); split `category\|subcategory`; joined category; added `product_key` index; capitalised category names; dropped description/hash/source fields |
| `dim_order_flags` | `ORDERS_2025`, `ORDERS_2026` + `channels` | Combined orders, dropped order-level columns, kept distinct channel/status/priority combinations, added `flag_key`, mapped channel code to readable channel name |
| `dim_geo` | `cities` | Removed duplicate city names, added `geo_key`, renamed columns |
| `dim_campaign` | `CAMPAIGN_LOG` | Kept campaign attributes only, removed daily metrics, deduplicated, added `campaign_key` |
| `fact_sales` | `order_line_items` + `order` + dimensions | Left-joined order header, looked up customer key by name, product key by name, order-flag key by channel/status/priority, ship-to and bill-to geo keys; removed all denormalised names and redundant totals; line grain preserved (200 rows) |
| `fact_inventory` | `inventory` | Unpivoted 12 month columns (`2025-01` … `2025-12`) to rows, converted attribute to date (`yyyy-MM-01`), looked up `product_key` |
| `fact_campaign_spend` | `CAMPAIGN_LOG` | Looked up `campaign_key` on campaign name, channel, start/end date and budget; kept date, impressions, clicks, spend |
| `fact_promotion_coverage` | `campaign_skus` | Split comma-separated SKU list into rows, trimmed values, looked up campaign and product keys |
| `fact_order_process` | `order` + `shipments` + `INVOICES` + `payments` | Removed order attributes, looked up customer key, merged shipment dates, invoice ID/date, payment date by invoice; calculated `order_to_date = DATEDIFF(order_date, payment_date, DAY)` |
| `fact_sales_targets` | `sales_targets` | Converted `Period` to date, renamed to `date` / `target_revenue` |
| `security` | `security` | Renamed `UserEmail` / `Region` to `user_email` / `region` |

### Cleaning rules applied

- Removed non-business rows: customer `9999 TEST ACCOUNT`, product `ZZZ-000 DO NOT USE`, and two null-attribute placeholder products.
- Reduced multi-row contacts to the single primary contact per customer.
- Standardised column names to `snake_case` across every loaded table.
- Converted text dates/times to proper Date / DateTime data types.
- Dropped technical columns (`hash_key`, `source_id`, `LegacyRef`, `SourceFile`, `OrderNotes`, `GiftMessage`) that are not needed for analytics.
- Kept staging queries separate from model tables so refreshes only load curated outputs.

---

## DAX Measures

The model ships with a dedicated hidden-style `_measures` table for report measures.

| Measure | DAX expression | Description | Format |
|---|---|---|---|
| `total_sales` | `SUM(fact_sales[line_total])` | Total sales value at order-line grain | `#,0` |
| `total_orders` | `DISTINCTCOUNT(fact_sales[order_id])` | Number of unique orders with sales lines | `0` |
| `total_active_customer` | `DISTINCTCOUNT(fact_sales[customer_id])` | Number of unique purchasing customers | `0` |
| `average_order_to_pay` | `AVERAGE(fact_order_process[order_to_date])` | Average days from order date to payment date (ignores unpaid orders) | — |

---

## Date Table

- `dim_date` is a calculated table using `CALENDARAUTO()`.
- Covers **2025-01-01 → 2026-12-31** (730 continuous days) — enough for all order, shipment, invoice, payment, campaign and target dates.
- Columns: `Date`, `year = YEAR(dim_date[Date])`, `month = MONTH(dim_date[Date])`.
- Related to `fact_sales`, `fact_inventory`, `fact_order_process` (order date active), `fact_campaign_spend` and `fact_sales_targets`.

> Auto date/time is still enabled in the `.pbix`, which creates hidden local date tables for some date columns. Turning it off and marking `dim_date` as the official date table is on the improvement roadmap.

---

## Row-Level Security

A role named **`Regional Access`** is defined on `dim_customer`:

```dax
[region] =
LOOKUPVALUE (
    security[region],
    security[user_email],
    USERPRINCIPALNAME ()
)
```

- Each user email in `security` is mapped to exactly one region:
  `nora.adel@arka.com` → North America, `hans.weber@arka.com` → Europe, `kenji.sato@arka.com` → Asia Pacific, `diego.ramos@arka.com` → Latin America, `omar.farouk@arka.com` → Middle East.
- `dim_customer[region]` has a many-to-one relationship to `security[region]`.
- Users whose email is not listed resolve to blank and see no customer data (default deny).
- The role has no members stored in the `.pbix`; assign users/groups to the role in the Power BI service after publishing.

---

## Report

`Modeling.pbix` includes a starter page (`Page 1`) that demonstrates the model:

- **KPI cards** — `total_sales`, `total_orders`, `average_order_to_pay`
- **Date-level table** — `dim_date` hierarchy (Year / Quarter / Month) with `Sum(fact_sales.line_total)`, `Sum(fact_sales_targets.target_revenue)` and `Sum(fact_inventory.units)`
- **Region table** — `dim_customer[region]`

The report page is intentionally lightweight; the main deliverable of this project is the semantic model and ETL layer.

---

## Validation & Data Quality Checks

The model was reconciled against `raw_tables.xlsx` after building it.

### Checks that pass ✅

| Check | Result |
|---|---|
| Customer dimension completeness | 60 customers; 60/60 matched primary contact, user details, address and city/region — 0 nulls |
| Product dimension completeness | 60 products; 60/60 subcategory matches, prices match `fact_sales[price]` on all lines |
| Order header uniqueness | 80 orders from 2025 + 2026; 0 duplicate OrderIDs |
| Order → line reconciliation | All 80 `OrderTotal` values equal the sum of their line items |
| Sales dimension lookups | 0 mismatches for customer, flag, ship-to city and bill-to city on all 200 lines |
| Sales total reconciliation | `fact_sales[line_total]` total = **526,643.91** = Excel total |
| Inventory reconciliation | 288 unpivoted rows; total units = **73,922** = Excel total |
| Campaign reconciliation | 140 rows; spend **78,840.65**, impressions **7,019,888**, clicks **223,744** all tie to Excel; all dates inside campaign windows |
| Campaign → spend mapping | 0 null `campaign_key`; 6/6 campaigns found |
| Categorical consistency | No whitespace/case issues in names, statuses, priorities or cities |
| Unused / duplicate sheets | `Sheet1` (copy of `shipments`) and `dim_order` (OrderID list) correctly excluded |

### Checks flagged for improvement ⚠️

| Check | Finding |
|---|---|
| Discount applied to line total | All 99 discounted lines store `LineTotal = Quantity × UnitPrice` (gross). Net revenue would be **501,786.79** — a difference of **24,857.12 (4.95%)** from the modeled total |
| Unmatched products in sales | 3 of 200 lines reference products not in the catalogue (`Legacy Widget X9`, `Old Model A0`, `Retired Cable Z1`) → `product_key` null, **687.50** revenue |
| Unmatched promoted SKU | `DSC-001` in Black Friday does not exist in `products` → 1 null `product_key` in `fact_promotion_coverage` |
| `fact_order_process` row grain | 97 rows instead of 80: 10 orders have 2 shipments, 5 invoices have 2 payments, 2 orders have both → 11 orders duplicated ×2 and 2 orders ×4. `average_order_to_pay` = **32.84** vs **30.63** once deduplicated to order grain |
| Date relationships | `fact_campaign_spend[date] → dim_date` and `fact_sales_targets[date] → dim_date` are configured as **1:1 bidirectional** instead of many-to-one single direction |
| Date table readiness | Auto date/time is enabled (3 hidden local date tables + template); `dim_date` is not marked as date table and lacks month name/quarter columns |
| Security hardening | `security` table is visible and related to `dim_customer`; RLS role has no members assigned in the file; RLS filters customer region only |
| Channel label typo | Hard-coded `channels` query contains `Retail Partener` (should be `Retail Partner`) |
| Inventory coverage | Only 24 of 60 products have inventory rows (36 products show blank inventory) |

---

## Known Issues & Improvement Roadmap

| # | Area | Issue | Impact | Planned fix |
|---|---|---|---|---|
| 1 | `fact_order_process` grain | Fan-out from 1-to-many joins to shipments and payments | High — inflated counts & biased averages | Aggregate shipments and payments to one row per order before merging (or split into separate fact tables); define whether order-to-pay uses first or last payment |
| 2 | Revenue definition | `LineTotal` stores gross value (discount column ignored) | High — revenue overstated ~5% if discounts should reduce sales | Decide gross vs net reporting; fix `LineTotal` in Power Query or add a net-sales measure using `quantity × price × (1 - discount)` |
| 3 | Referential integrity | 3 sales lines + 1 promotion row have null `product_key` | Medium — blank product in visuals; product totals don’t sum to grand total | Add an `Unknown / Legacy` product member, fix `DSC-001` mapping, add a refresh-time exception check |
| 4 | Relationships | Two date relationships are 1:1 bidirectional | Medium — unintended filter propagation | Change to many-to-one single direction |
| 5 | Date model | Auto date/time on; `dim_date` not marked; only year & numeric month | Medium — hidden tables & limited time intelligence | Disable auto date/time, delete local date tables, mark `dim_date`, add Month Name, Quarter, Month-Year and sort column |
| 6 | Security | `security` visible; redundant relationship; role unassigned; geo not region-scoped | Medium | Hide `security`, drop unnecessary relationship, assign and test role in service, confirm if `dim_geo` must also be filtered |
| 7 | Data source path | M queries hard-code the author’s local Excel path | Medium — refresh fails on another machine | Replace with a `SourcePath` Power Query parameter |
| 8 | Channel mapping | Hard-coded channel lookup with typo `Retail Partener` | Low — incorrect label in visuals | Correct to `Retail Partner` or source mapping from a table |
| 9 | Measure hygiene | Dummy `Column` visible in `_measures`; `average_order_to_pay` has no format string | Low | Hide table/column; set decimal format; add documented folders/descriptions |
| 10 | Staging cleanup | Unused staged queries `regions`, `exchange_rates`, `invoice_lines` | Low — refresh overhead/clutter | Remove or document as deliberately excluded |
| 11 | Inventory coverage | 36 of 60 products have no inventory rows | Low / data availability | Confirm source scope or fill with zero-stock records |

---

## How to Open & Refresh

1. Download or clone this repository.
2. Open `Modeling.pbix` in **Power BI Desktop**.
3. Update the Excel source path — every staging query currently points to the original local path:
   ```m
   Source = Excel.Workbook(File.Contents("D:\Data Engineering\...\raw_tables.xlsx"), null, true)
   ```
   Go to **Home → Transform data → Data source settings** and change the file path to your local copy of `raw_tables.xlsx`, or edit the `Source` step in the staging queries.
4. Click **Refresh**. All 12 model tables and 4 measures should load without errors.
5. Explore the model in **Model view** and the starter page in **Report view**.

> Requires a Power BI Desktop version that supports the file format (saved with a recent 2026 release). No external databases or services are needed — the only data source is `raw_tables.xlsx`.

---

## Skills Demonstrated

- **Data preparation & ETL** — Power Query (M) across 23 raw Excel sheets: combining, filtering, deduplicating, splitting delimited columns, unpivoting, type conversion, joins and renames.
- **Dimensional modeling** — star schema design, grain definition, surrogate keys, junk dimension (`dim_order_flags`), bridge-style fact (`fact_promotion_coverage`), role-playing dimensions (`dim_geo`, `dim_date`), inactive relationships.
- **DAX** — base measures in a dedicated measure table.
- **Security** — row-level security pattern with a security mapping table and `USERPRINCIPALNAME()`.
- **Data validation** — reconciliation of row counts and totals against source and referential-integrity checks on every relationship.
- **Documentation** — query-group architecture, table/column lineage and a full data dictionary.

---

## Author

**Ayman Gamal**
GitHub: [@aymangamal74](https://github.com/aymangamal74)

Built as a hands-on Power BI data modeling project. Feedback and suggestions are welcome via GitHub Issues.
