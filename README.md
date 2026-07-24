# UrbanKart Sales Data Cleaning — 6-Month E-Commerce Export

Cleaned a real-world, messy 6-month sales export (5,150 rows) for **UrbanKart**, a Delhi NCR–based e-commerce company that had just migrated from legacy billing software to a new order management system. The migration introduced duplicate orders, three different date formats, inconsistent city/product naming, revenue stored as text, and missing values — all of which had to be resolved before any downstream analysis could run.

**Result:** 100/100 — cleaning accuracy verified against a known error list, plus a data quality write-up for stakeholders.

---

## Problem

UrbanKart's leadership had a board meeting pending and every planned analysis was blocked on this file. The brief came with one non-negotiable finance rule: **rows with a blank quantity or blank revenue could not be recomputed or guessed — they had to be dropped**, since they were flagged "unverified" during migration.

## Dataset

| | |
|---|---|
| Rows (raw) | 5,150 |
| Rows (clean) | 4,820 |
| Columns | 11 (order_id, order_date, region, city, product_name, category, quantity, unit_price, total_revenue, customer_id, sales_channel) |
| Period | Jan – Jun 2026 |

## Cleaning Steps (in order)

1. **Deduplication** — removed 150 exact duplicate rows, exported twice during migration.
2. **Date standardization** — normalized 3 mixed formats (`DD/MM/YYYY`, `Mon D, YYYY`, `DD-MM-YY`) to `YYYY-MM-DD` across 200 rows.
3. **City standardization** — mapped 136 rows of inconsistent naming (Bombay, GGN, BLR, ALL CAPS, etc.) to UrbanKart's official 20-city list.
4. **Revenue text-to-number** — stripped ₹ symbols, "INR" suffixes, and thousands separators from 97 values.
5. **Missing value handling** — dropped 120 rows with blank quantity/revenue per the finance rule; backfilled 60 blank regions using a city→region lookup.
6. **Invalid quantity removal** — dropped 60 rows with zero/negative quantity (known system errors).
7. **Whitespace & casing fixes** — corrected 31 product-name rows against the official spelling list, *without* blanket title-casing (preserving deliberate casing like `43-inch Smart TV`, `Power Bank 20000mAh`).

## Validation

Every surviving row satisfies:
```
quantity × unit_price = total_revenue
```
**0 mismatches** across all 4,820 rows in the final dataset — the file is fully analysis-ready.

## Data Quality Note (delivered to stakeholders)

> Cleaned UrbanKart's 6-month sales export (Jan–Jun 2026), 5,150 → 4,820 rows.
>
> **Main issues found:**
> 1. Duplicate exports — 150 exact duplicate rows, likely double-pushed during migration.
> 2. Inconsistent formatting — dates in 3 formats affecting ~200 rows; city names in 5+ variants affecting 136 rows; revenue stored as text in 97 rows; product names in mixed case in 31 rows.
> 3. Data integrity gaps — 120 rows had blank quantity/revenue (dropped per finance policy, not recomputed); 60 rows had zero/negative quantity (dropped); 60 rows had blank region (backfilled from city).
>
> **Rows dropped:** 330 total (150 dupes + 120 unverified + 60 invalid qty), retaining 93.6% of the original data.
>
> **Verdict:** Data is now analysis-ready — every row validated against `quantity × unit_price = total_revenue`, zero nulls, fully standardized.

## Tech Stack

- **Python** — Pandas for cleaning, validation, and transformation
- Regex-based parsing for mixed date formats and currency text
- Lookup-table mapping for city and product name standardization

## Files

- `clean_urbankart_sales.py` — full cleaning script
- `urbankart_sales_clean.csv` — final cleaned dataset
- `urbankart_sales_messy.csv` — original raw export (for reference)

## How to Run

```bash
python clean_urbankart_sales.py
```

---

*Part of my Data Analyst portfolio — see more projects at [akshatkesharwani-info.github.io](https://akshatkesharwani-info.github.io/)*
