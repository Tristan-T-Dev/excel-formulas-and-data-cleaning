# Excel Foundations: Formulas and Cleaning

**Aling Nena's Grocery Store** · Day 2
DICT SPARK Scholar Program · CALABARZON (Region 4A), Philippines

**Author:** Tristan Jay B. Triñanes

---

## Overview

This repository holds my Day 2 workbook: cleaning a messy sales extract for a neighborhood grocery store so it can support a better weekly ordering plan. I imported the raw data, protected customer privacy, fixed data-quality problems, calculated sales measures and checked my results.

## The Data

| | |
|---|---|
| **Original lines** | 3,036 sale lines |
| **Exact duplicates removed** | 30 |
| **Placeholder lines excluded** | 6 |
| **Valid sale lines** | 3,000 |
| **Baskets** | 1,000 (3 item lines each) |
| **Products / categories** | 36 products, 9 categories |

One row is one sale line, not one basket, so `TransactionID` repeats by design.

## What I Did

1. **Imported the CSV text** with Text to Columns, keeping addresses with commas in one field and preserving blank payment values.
2. **Removed duplicates** across all 17 original fields, without deduplicating by basket ID.
3. **Protected privacy** by deleting the customer ID, name and address columns, since the analysis does not need them.
4. **Standardised text** in product, category, cashier and payment labels using TRIM, PROPER and find-and-replace.
5. **Converted types** by turning text dates into real dates and text quantities and prices into numbers.
6. **Calculated measures** with formulas for gross sales, net sales, cost of goods, gross profit, month and weekday/weekend.
7. **Added safeguards** with a payment dropdown and highlighting for unknown values.
8. **Discovered 10 further issues on my own** and logged each with a before/after example, for example:
   - Mixed-case or spaced product keys
   - Negative quantities and discounts
   - Discounts stored as text percentages
   - A "PHP" prefix on costs
   - Channel and barangay label variants
   - Missing barangay values
9. **Verified results** with 12 exercise answers and a checks sheet that reconciles totals.

## Key Results

| Check | Result |
|---|---|
| Net sales | ₱426,625.65 |
| Gross profit | ₱99,837.83 |
| Units sold | 9,096 |
| Unknown payment method | 50 lines (labelled "Not recorded") |
| Unknown barangay | 12 lines (labelled "Not recorded") |

## Excel Skills Practised

`ROUND` · `TRIM` · `PROPER` · `VALUE` · `SUBSTITUTE` · `DATE` · `WEEKDAY` · `IF` · `VLOOKUP` · `COUNTIF` · `SUMIF` · `SUMPRODUCT` · `UNIQUE` · tables · data validation · conditional formatting · Remove Duplicates · Text to Columns

## Privacy

The original extract contained customer names and addresses. Those fields were removed in the analysis table, and the restricted source sheet is **not included** in this repository.

## Files

| File | Description |
|---|---|
| [`Aling-Nena-Excel-Data-Cleaning.xlsx`](Aling-Nena-Excel-Data-Cleaning.xlsx) | Cleaned data, discovery notes, cleaning log, exercises and checks |

**Workbook sheets:** `HA1_Clean_Data` · `HA2_Discovery` · `HA3_Cleaning_Log` · `HA4_Exercises` · `HA5_Checks`, plus the reference sheets `Start_Here`, `Business_Rules`, `Formula_Guide`, `Products`, `Data_Dictionary` and `Resources`.

## Notes

- The store and its data are a learning scenario from the program. No real customer data is included.
- The `UNIQUE` basket-count check needs a recent version of Excel (Microsoft 365 or Excel 2021 and later).
- One repair (restoring product prices from the Products master) was marked for instructor review in my discovery notes.

## About the Program

Completed as part of Day 2 of the DICT SPARK Scholar Program (Data Analytics and Visualisation).
