# Inventory & Supply Chain Analysis (2023–2025)

## Overview
This project analyzes purchase order fulfillment, lead times, supplier concentration, warehouse spend, and international sourcing lanes across **2023–2025**. It identifies operational bottlenecks—including partial shipments, late deliveries past expected dates, and regional lead-time gaps—and outlines practical steps for procurement and inventory control.

## Tools & Methodology

### Tech Stack
* **Microsoft Excel ,  Power Query , AI assisted macros :** Data cleaning, standardization, filtering out incomplete records, and exploratory pivot analysis , using ai assisted macros formatted all values in short forms B/M .

* **Power BI:** Interactive dashboarding for regional lead times, fulfillment rates, vendor concentration, and international trade lanes.

### Data Preparation & Analysis Workflow
1. **Data Cleaning & Filtering:** Audited raw purchase order records and excluded **873** open or cancelled orders lacking valid delivery dates, resulting in a clean dataset of **17,128** completed purchase orders.
2. **Feature Engineering:** Calculated actual lead times (order date to receipt date), fulfillment percentages (received quantity vs. ordered quantity), delivery variance against expected dates, and order-line complexity tiers.
3. **Segmentation & Root-Cause Analysis:** Evaluated performance across six warehouse regions, **250** active suppliers, international shipping corridors, and single-line vs. multi-line order structures.

## Executive KPI Summary

| Metric | Value | Notes |
| :--- | :--- | :--- |
| Cleaned purchase orders | 17,128 | After excluding 873 open or cancelled orders lacking delivery dates |
| Total inventory spend | 6.67 billion | Across six warehouse regions |
| Average fulfillment rate | 96.18% | Share of ordered quantity received |
| Average lead time | 37 days | Elapsed time from order date to receipt date |

## Key Findings & Recommendations

| Area | Key Finding | Recommended Action |
| :--- | :--- | :--- |
| **Fulfillment & shortages** | Overall fulfillment is **96.18%**; **Vietnam** leads at **96.72%** while **Poland** is lowest at **95.80%** | Set reorder alerts for lower-performing vendors and review service terms where fulfillment falls below **90%** |
| **Regional lead times** | Average lead time is **37.0 days**; **Midwest** is slowest (**37.4 days**) and **Canada** is fastest (**36.6 days**) | Add **2–3 buffer days** to Midwest safety-stock planning to reduce stockout risk |
| **Regional spend** | **Northeast** has the highest spend at **1.13 billion** (**17.0%** of the **6.67 billion** total) | Run weekly stock counts and tighter inventory checks in Northeast warehouses |
| **Partial orders** | Out of **17,127** orders in the status breakdown, **15,801** (**92.26%**) arrived complete and **1,326** (**7.74%**) were partial | Track all **1,326** partial orders on a follow-up log until remaining items arrive |
| **Supplier concentration** | **250** active suppliers, with the top **10** accounting for **5.80%** of total spend | Maintain a multi-supplier pool to limit single-vendor dependency |
| **Schedule delays** | Lead times span **2 to 74 days**, with **13,326** orders arriving after their expected delivery date | Recalibrate expected delivery dates using realistic supplier and transport baselines |
| **Multi-line orders** | Partial delivery rates are **7.88%** for single-line orders vs. **8.21%** for five-line orders | Encourage shipment consolidation on multi-line orders where practical |
| **International lanes** | **Germany to Canada** is the top international route at **189.32 million** | Negotiate bulk freight rates and faster customs handling on Germany-to-Canada shipments |

## Action Priorities
1. Close out and track pending items across the **1,326** partial orders.
2. Update expected delivery date logic and add lead-time buffer in slower regions such as the **Midwest**.
3. Maintain regular cycle counts on high-value stock in **Northeast** warehouses.
4. Keep supplier risk diversified while improving freight and customs efficiency on the **Germany-to-Canada** route.


## Dashboard Preview

![inventory and stock management systemm](assets/executive_overview.png)

## Data Notes & Caveats
* The order-status breakdown evaluates **17,127** orders compared to **17,128** cleaned purchase orders in the headline summary, and **13,326** orders are reported past their expected delivery date.
* Figures omit currency symbols where the source data does not specify a currency code.

Data Notes & Caveats
* The order-status breakdown evaluates **17,127** orders compared to **17,128** cleaned purchase orders in the headline summary, and **13,326** orders are reported past their expected delivery date.
* Figures omit currency symbols where the source data does not specify a currency code.

## Repository Structure
```text
├── Excel workbook/         # excel workbook , sheets inside , overview , insights , Power Query transformations and pivot workbooks (.xlsm)
datasets ai assisted macros , analysis
├── Power bi dashboard/         # Power BI dash board (.pbix)
├──word report/          # word report (.docx)
├── dashboards/    # dashboard screenshot
└── README.md      # Project documentation
