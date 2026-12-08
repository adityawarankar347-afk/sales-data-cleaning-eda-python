An end-to-end Python data cleaning, financial reconciliation, and exploratory data analysis (EDA) project built in JupyterLab using a messy 2,000-row retail sales dataset (`Messy_Sales_Dataset_2000Rows.xlsx`).

![Project Wrap-Up Summary](mini_summary_card.png)

## Project Overview
Raw operational exports frequently contain duplicate order IDs, inconsistent date strings, sentinel text values, currency-formatted strings, and broken revenue/profit formulas. This project builds a reproducible cleaning pipeline and interactive 3D exploration workflow to prepare reliable business metrics.

## Key Results & Business Findings
* **Data Retention & Hygiene:** Audited **2,000 raw records** and reconciled **1,643 clean orders** (**82.2% retention**) with **0 nulls** remaining in `cleaned_sales_data.csv`.
* **Reconciled Financial Totals:** Captured **₹54.54M** in total net sales and **₹10.11M** in total profit across the cleaned dataset.
* **Top-Performing Category:** **Electronics** leads revenue at **₹42.2M**, followed by **Furniture** (**₹8.8M**), **Home & Kitchen** (**₹3.8M**), **Office Supplies** (**₹0.4M**), and **Other** (**₹0.1M**).
* **Regional Performance:** **West** leads all regions at **₹26.1M**, followed by **South** (**₹13.8M**), **North** (**₹7.4M**), **East** (**₹4.1M**), and **Unknown** (**₹3.1M**).

## Cleaning & Feature Engineering Pipeline
1. **Deduplication:** Removed duplicate `Order_ID` records while retaining the first valid entry.
2. **Date Standardization:** Parsed mixed date formats (`YYYY-MM-DD`, `DD/MM/YYYY`, `MM-DD-YYYY`, `DD-Mon-YYYY`) and removed missing or unparseable dates.
3. **Text & Sentinel Normalization:** Trimmed whitespace, standardized casing, mapped city aliases (`Bangalore` → `Bengaluru`), and converted sentinel strings (`UNKNOWN`, `ERROR`, `N/A`) into standardized categories.
4. **Numeric Hygiene & Financial Reconciliation:** Stripped currency symbols (`₹`) and commas from `Unit_Price`, filtered out non-positive quantities/prices, clipped invalid discount percentages to `[0.0, 0.50]`, imputed missing `Unit_Cost` via category medians, and recalculated mismatched `Gross_Sales`, `Net_Sales`, and `Profit` values.
5. **Rating Validation & Feature Engineering:** Replaced out-of-range customer ratings (`< 1.0` or `> 5.0`) using category medians and engineered `Order_YearMonth`, `Order_DayOfWeek`, `Discount_Amount`, and `Profit_Margin_Pct`.

## Repository Files
* `Sales_Data_Cleaning_and_EDA.ipynb` — Complete JupyterLab notebook covering data profiling, cleaning rules, EDA, and an interactive 3D Plotly chart.
* `Messy_Sales_Dataset_2000Rows.xlsx` — Raw 2,000-row input dataset.
* `cleaned_sales_data.csv` — Final reconciled dataset (1,643 rows, 0 nulls).
* `mini_summary_card.png` — Executive wrap-up visual summarizing net sales by category and region.
* `charts/` — Exported EDA visualizations.

## Tools Used
* **Python:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`
* **Environment:** JupyterLab
