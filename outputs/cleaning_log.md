# Data Cleaning Log
### Project: Retail Order Data — Business Data Cleaning & Validation
**Analyst:** Jyoti Tomar  
**Dataset:** raw_orders.xlsx (932 rows, 21 columns)  
**Cleaning Output:** cleaned_orders.xlsx  
**Log Date:** June 2026

---

## 1. Issues Found in Raw Data

### 1.1 Text Field Issues
| Field | Issues Observed |
|---|---|
| `segment` | Extra internal spaces ("Small  Business"), mixed case |
| `region` | 26 blank/null values; one instance of "  North " with leading/trailing spaces; "NORTH" all-caps |
| `ship_mode` | 22 null values; "STANDARD CLASS" all-caps; "Standard  Class" double space; "FIRST CLASS" all-caps |
| `sub_category` | "storage" (all lowercase), "LABELS" (all-caps) |
| `category` | "  Furniture " with surrounding spaces, "Technology " trailing space |
| `customer_name` | "Vikram  Iyer" double space; "Ananya Rao " trailing space |
| `payment_status` | "Paid " trailing space |
| `order_status` | "Completed " trailing space |

### 1.2 Date Field Issues
| Issue | Count |
|---|---|
| Mixed date formats in raw data | Multiple formats detected (DD Mon YYYY, YYYY-MM-DD, MM/DD/YYYY, DD-MM-YYYY, DD/MM/YYYY) |
| Ship date before order date | 22 records |
| Unparseable / missing dates | 0 (all dates parsed successfully) |

### 1.3 Discount Issues
| Issue | Count |
|---|---|
| Negative discount values | 16 records |
| Discount expressed as percentage string ("70%") | 1 record |
| Missing discount values | 11 records |
| Discount > 1.0 (100%) | 0 records after "70%" corrected |

### 1.4 Duplicate Records
| Type | Count |
|---|---|
| Exact duplicate rows (identical in all columns) | 20 records |
| Duplicate `order_id` values with conflicting data | 24 records (12 ID pairs) |

### 1.5 Missing Values
| Column | Missing Count |
|---|---|
| `region` | 26 |
| `ship_mode` | 22 |
| `discount` | 11 |

### 1.6 Order Status Concerns
- Cancelled orders exist with non-zero sales values (not included in completed-sales summaries)
- Failed payment orders exist and are excluded from sales summaries
- Returned orders are separately summarised

---

## 2. Cleaning Actions Performed

### 2.1 Text Standardisation
- Applied `TRIM` equivalent (Python `.str.strip()`) to all text columns to remove leading/trailing spaces
- Replaced multiple internal spaces with single space using regex `\s+` → ` `
- Applied Title Case normalisation to: `segment`, `region`, `state`, `city`, `category`, `sub_category`, `ship_mode`, `payment_status`, `order_status`
- Corrected "Small  Business" → "Small Business"

### 2.2 Date Handling
- Built a multi-format date parser supporting: `%d %b %Y`, `%Y-%m-%d`, `%m/%d/%Y`, `%d/%m/%Y`, `%d-%m-%Y`, `%m-%d-%Y`, `%d-%b-%Y`
- All 932 order and ship dates were successfully parsed
- Created `shipping_delay_days` = `ship_date_parsed - order_date_parsed` in calendar days
- Records where `shipping_delay_days < 0` were flagged `SHIP_BEFORE_ORDER`

### 2.3 Discount Cleaning
- The value `70%` (string) was converted to `0.70` (numeric)
- Negative discounts: retained in `discount` column but set to `NaN` in `cleaned_discount`; flagged `NEGATIVE_DISCOUNT`
- Missing discounts: set to `0` in `cleaned_discount` where `quantity`, `unit_price`, and `sales` were all valid; otherwise flagged
- Valid range for `cleaned_discount` is [0, 1]

### 2.4 Missing Value Resolution
- `region` (26 nulls): filled with `"Unknown"` per business rule; flagged in quality report
- `ship_mode` (22 nulls): filled with `"Unknown"` per business rule; flagged in quality report
- `discount` (11 nulls): set to 0 where all other sales fields were present and valid

### 2.5 Duplicate Handling
- **Exact duplicates (20):** Removed — all columns identical, keeping first occurrence
- **Conflicting duplicate order IDs (24 records, 12 pairs):** Retained in cleaned file with `dup_flag = CONFLICT_DUP` for human review; not silently deleted

### 2.6 Calculated Columns Added
| Column | Formula |
|---|---|
| `cleaned_discount` | Validated discount (NaN if negative or >1) |
| `calculated_sales` | `quantity × unit_price × (1 − cleaned_discount)` |
| `calculated_profit` | `calculated_sales − cost` |
| `profit_margin` | `calculated_profit / calculated_sales` |
| `shipping_delay_days` | `ship_date − order_date` (days) |
| `order_month` | Month extracted from `order_date` |
| `order_year` | Year extracted from `order_date` |
| `data_quality_flag` | CLEAN / WARNING / INVALID |
| `dup_flag` | CONFLICT_DUP or blank |

---

## 3. Business Rules Applied

| Rule | Action Taken |
|---|---|
| Missing `region` | Filled as `Unknown`; noted in data quality report |
| Missing `ship_mode` | Filled as `Unknown`; noted in data quality report |
| Missing `discount` | Treated as `0` only where all other sales fields were valid |
| Negative `discount` | Flagged as `NEGATIVE_DISCOUNT`; set `cleaned_discount` to NaN |
| Discount > 100% | Flagged as `HIGH_DISCOUNT`; set `cleaned_discount` to NaN |
| Cancelled orders | Excluded from completed-sales pivot summaries |
| Failed payments | Excluded from completed-sales pivot summaries |
| Returned orders | Separately summarised in pivot sheet "Non-Completed by Region" |
| Ship date before order date | Flagged `SHIP_BEFORE_ORDER` → `INVALID` |
| Do not overwrite raw file | `raw_orders.xlsx` is untouched; all changes in `cleaned_orders.xlsx` |

---

## 4. Assumptions Made

1. Date parsing used a priority list of formats; ambiguous dates (e.g. `05/08/2024` which could be May 8 or Aug 5) were resolved by trying US format (`MM/DD/YYYY`) first, then DD/MM/YYYY
2. `profit_margin` is computed as `calculated_profit / calculated_sales`; records where `calculated_sales = 0` have `profit_margin = NaN`
3. Conflicting duplicate order IDs are retained (not deleted) to allow business review — a record removed without investigation could represent a legitimate order
4. The `discount` column was assumed to be a decimal fraction (0 to 1) — the "70%" string value was interpreted as 0.70 (70% off), not as a 70-unit or 70-rupee discount
5. Records where ship date equals order date (`shipping_delay_days = 0`) are treated as valid same-day deliveries
6. The `sales` mismatch comparison uses a ₹1 tolerance to account for rounding in the original system

---

## 5. Records Removed

| Action | Count |
|---|---|
| Exact duplicate rows removed | 20 |
| Total records after cleaning | 912 |

No other records were deleted. All issue rows are retained with appropriate `data_quality_flag` values.

---

## 6. Records Flagged

| Flag | Count |
|---|---|
| INVALID (hard errors) | 36 |
| WARNING (soft flags: cancelled, failed, returned, mismatch) | 318 |
| CLEAN | 558 |
| CONFLICT_DUP in `dup_flag` | 24 |

---

## 7. Limitations

- Date parsing is heuristic — ambiguous formats (where both MM/DD and DD/MM are valid calendar dates) may have been parsed incorrectly in a small number of cases
- `calculated_sales` uses `cleaned_discount`; where `cleaned_discount` was set to NaN due to invalid discount, the discount was treated as 0 for calculation purposes
- The cleaning process does not validate `customer_id` against a master customer table (no reference data was provided)
- Product names were not normalised (no reference catalogue available)
- The `cost` field was taken as-is; negative or zero cost values were not separately validated
