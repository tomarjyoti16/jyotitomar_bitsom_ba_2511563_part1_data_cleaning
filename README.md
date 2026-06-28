# Part 1 — Business Data Cleaning, Validation & Excel Reporting

**Analyst:** Jyoti Tomar  
**Domain:** Retail Sales Analytics  
**Toolset:** Python (pandas, openpyxl), Excel (output format)

---

## Problem Summary

A retail company exports order-level sales data from multiple internal systems. The exported dataset suffers from a range of quality problems including inconsistent text formatting, mixed date formats, duplicate records, missing values, invalid discount entries, and order status inconsistencies. The objective is to produce a clean, validated, analysis-ready dataset along with structured quality reports and business pivot summaries.

---

## Dataset Description

| Attribute | Detail |
|---|---|
| Source File | `raw_orders.xlsx` (sheet: `raw_orders`) |
| Raw Records | 932 rows |
| Columns | 21 (order metadata, customer info, product info, financials, status) |
| Date Range | 2024–2025 |
| Key Fields | `order_id`, `order_date`, `ship_date`, `customer_name`, `segment`, `region`, `category`, `ship_mode`, `quantity`, `unit_price`, `discount`, `sales`, `cost`, `profit`, `payment_status`, `order_status` |

---

## Tools Used

- **Python 3.12** — data processing and file generation
- **pandas** — data manipulation, aggregation, type parsing
- **openpyxl** — Excel workbook creation with formatting, styles, and auto-filters
- **matplotlib** — screenshot chart generation

---

## Cleaning Steps Performed

### Step 1 — Raw Data Preservation
The original file `raw_orders.xlsx` was not modified. All transformations were applied to a working copy and saved to `cleaned_orders.xlsx`.

### Step 2 — Text Field Standardisation
All text fields (`customer_name`, `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status`) were:
- Stripped of leading/trailing spaces
- Normalised to Title Case
- Deduplicated of internal multiple spaces

### Step 3 — Date Parsing & Validation
A multi-format date parser resolved the following formats found in the raw data: `DD Mon YYYY`, `YYYY-MM-DD`, `MM/DD/YYYY`, `DD/MM/YYYY`, `DD-MM-YYYY`. All 932 dates were successfully parsed. A `shipping_delay_days` column was derived.

### Step 4 — Duplicate Detection & Resolution
- **20 exact duplicate rows** were removed (first occurrence retained)
- **24 records with conflicting duplicate `order_id` values** (12 pairs) were retained and flagged `CONFLICT_DUP` for business review

### Step 5 — Missing Value Handling
- `region` (26 nulls) → filled `Unknown`
- `ship_mode` (22 nulls) → filled `Unknown`
- `discount` (11 nulls) → set to `0` where all other financial fields were valid

### Step 6 — Discount Validation
- Percentage string ("70%") converted to decimal (0.70)
- Negative discounts (16 records) → `cleaned_discount` set to NaN; flagged
- `cleaned_discount` retains valid [0, 1] values only

### Step 7 — Calculated Columns
Eight new columns were added: `cleaned_discount`, `calculated_sales`, `calculated_profit`, `profit_margin`, `shipping_delay_days`, `order_month`, `order_year`, `data_quality_flag`

### Step 8 — Quality Flagging
Each row was assigned: `CLEAN`, `WARNING`, or `INVALID` based on hard rules (invalid dates, negative discounts, ship-before-order) and soft rules (cancelled, failed, returned, sales mismatch).

---

## Business Rules Applied

| Rule Area | Applied Rule |
|---|---|
| Missing region | Filled as `Unknown`; flagged in quality report |
| Missing ship_mode | Filled as `Unknown`; flagged in quality report |
| Missing discount | Treated as 0 only if all other sales fields are valid |
| Negative discount | Flagged as invalid; excluded from `cleaned_discount` |
| Cancelled orders | Not included in completed-sales pivot summaries |
| Failed payments | Not included in completed-sales pivot summaries |
| Returned orders | Summarised separately in non-completed pivot sheet |
| Ship date before order date | Flagged as `SHIP_BEFORE_ORDER` → marked `INVALID` |
| Exact duplicates | Removed silently (first occurrence kept) |
| Conflicting duplicates | Flagged `CONFLICT_DUP` and retained for review |

---

## Summary of Data Quality Issues

| Issue Category | Count |
|---|---|
| Missing region values | 26 |
| Missing ship_mode values | 22 |
| Missing discount values | 11 |
| Negative discount values | 16 |
| Ship date before order date | 22 |
| Exact duplicate rows | 20 |
| Conflicting duplicate order IDs | 24 |
| CLEAN records (post-dedup) | 558 |
| WARNING records | 318 |
| INVALID records | 36 |

---

## Pivot Report Summary

| Sheet | Contents |
|---|---|
| `Sales by Region` | Total sales and profit by region, sorted descending by sales (completed orders only) |
| `Sales by Category` | Sales and profit margin by category and sub-category, sorted within each group |
| `Orders by Ship Mode` | Order counts and average shipping delay per shipping method |
| `Margin by Segment` | Profit margin by customer segment (Consumer, Corporate, Home Office, Small Business) |
| `Non-Completed by Region` | Count and value of returned, cancelled, and failed orders by region |
| `Monthly Sales Trend` | Month-by-month sales and profit trend for completed orders (2024–2025) |

---

## Key Business Insights

1. **Regional Performance:** Sales are unevenly distributed across regions — the pivot reveals which regions drive the highest contribution and where profit margins are strongest.

2. **Ship Mode Delays:** Average shipping delay varies by ship mode. Same Day shipments have near-zero delay while Standard Class shows the highest average delay.

3. **Segment Profitability:** Corporate and Consumer segments account for the majority of orders; profit margin analysis reveals which segment is most efficient.

4. **Category Leaders:** Technology and Furniture categories drive the largest sales volumes. Office Supplies leads in order count but may differ in per-order value.

5. **Non-Completed Impact:** A meaningful proportion of orders across most regions are cancelled, returned, or have failed payments — these represent lost revenue that should be monitored.

6. **Monthly Trend:** The monthly sales trend highlights peak and trough months across 2024–2025, supporting inventory and staffing planning.

---

## Assumptions and Limitations

- Date format ambiguities were resolved by prioritising `MM/DD/YYYY` over `DD/MM/YYYY`
- `cost` field was taken as-is without independent validation
- `product_name` was not normalised (no reference catalogue provided)
- Invalid `cleaned_discount` values were defaulted to 0 for `calculated_sales` computation
- Conflicting duplicate records are flagged but not auto-resolved; business judgment is required

---

## Screenshots Included

| File | Description |
|---|---|
| `raw_data_preview.png` | First 12 rows of the raw dataset before any cleaning |
| `cleaned_data_preview.png` | Cleaned dataset showing new calculated columns and quality flags |
| `pivot_summary_1.png` | Bar chart — Sales and Profit by Region |
| `pivot_summary_2.png` | Line chart — Monthly Sales and Profit Trend |

---

## Repository Structure

```
part1_data_cleaning/
├── data/
│   ├── raw_orders.xlsx          ← original, untouched
│   └── cleaned_orders.xlsx      ← cleaned + calculated columns
├── outputs/
│   ├── data_quality_report.xlsx ← 8-sheet quality report
│   ├── pivot_summary.xlsx       ← 6-sheet business pivot report
│   └── cleaning_log.md          ← issue log + decisions
├── screenshots/
│   ├── raw_data_preview.png
│   ├── cleaned_data_preview.png
│   ├── pivot_summary_1.png
│   └── pivot_summary_2.png
└── README.md
```
