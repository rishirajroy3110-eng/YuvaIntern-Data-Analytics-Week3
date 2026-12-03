# Week 3: Visualise the Data — Tamil Nadu District Rainfall Dashboard (2018–2019)

**Program:** Data Analytics Winter Internship (Yuva Intern)  
**Intern:** Rishiraj Roy  
**Tools Used:** Microsoft Excel / Google Sheets  

---

## Project Overview
This project transforms the cleaned **Tamil Nadu District Rainfall (June 2018 – May 2019)** dataset (32 districts) into **5 distinct charts**, a **Visual Encoding Matrix**, and a **single-sheet Executive Dashboard** featuring **3 key KPIs** and **data-driven drought-mitigation recommendations**.

---

## Chart Selection Guide & Visual Encoding Matrix
- **Reference Article:** [Choosing the Right Chart for Your Data — Dataquest](https://www.dataquest.io/blog/choosing-the-right-chart-for-your-data/)
- **Bar Chart:** Categorical ranking across distinct districts.
- **Line Chart:** Continuous trend and benchmark shortfall across ordered meteorological seasons.
- **Pie Chart:** Part-to-whole distribution across 3 policy tiers (summing to 100%).

| Chart # | Chart Type | Variables Plotted | Key Quantitative Finding |
| :--- | :--- | :--- | :--- |
| **Chart 1** | Horizontal Bar Chart | District vs. Total Actual (mm) + Normal Variance | The Nilgiris led at **1,516.7 mm** (`-0.4%`); Coimbatore hit **+51.1%** surplus |
| **Chart 2** | Line Chart | 4 Seasons vs. Actual & Normal Mean (mm) | NE Monsoon had the largest volume shortfall (**351.8** vs. **468.0 mm**, `-24.8%`) |
| **Chart 3** | Pie Chart | District Share by Rainfall Status (`N = 32`) | **59.4%** (19 districts) in Severe Deficit (`-38.6%` avg); **9.4%** (3) in Surplus |
| **Chart 4** | Clustered Column | Dominant Monsoon Group vs. SW & NE Means | SW-dominant districts (13) averaged **738.5 mm** vs. **671.6 mm** for NE (19) |
| **Chart 5** | Scatter Plot | Total Normal (`X`) vs. Total Actual (`Y`) | Positive correlation (**r = 0.676**), yet **29 of 32 districts** fell below normal |

---

## Executive Dashboard KPIs
- **Average Annual Actual Rainfall:** `698.8 mm` (vs. `960.0 mm` normal; Median: `637.2 mm`)
- **Statewide Rainfall Deficit:** `-27.2%` (`-261.2 mm` per district; 29 of 32 below normal)
- **Severe Deficit Districts:** `19 of 32` (`59.4%` below `-30%` threshold)

---

## Actionable Recommendations
1. **Target Drought Relief to Severe-Deficit Interior Districts:** Prioritize micro-irrigation and groundwater recharge in Tiruchirappalli (`-53.2%`), Dharmapuri (`-51.8%`), Karur (`-46.5%`), and Perambalur (`-43.6%`).
2. **Strengthen Urban Water Buffering in Coastal NE-Monsoon Hubs:** Expand rainwater harvesting and storage buffers in Chennai (`-574.4 mm` absolute shortfall; `0.0 mm` Hot Weather rain).
3. **Optimize Inter-Basin Capture in Western Surplus Districts:** Leverage catchment storage in Coimbatore (`+352.2 mm`), Theni (`+182.5 mm`), and Tirunelveli (`+123.8 mm`) to stabilize dry-belt supply.

---

## Repository Contents
| File | Description |
| :--- | :--- |
| `Week3_Rainfall_Visualisation_Dashboard_v2.xlsx` | 4-tab Excel workbook (`Executive_Dashboard`, `Chart_Data_Prep`, `Chart_Selection_&_Insights`, `Cleaned_Data`) |
| `Week3_Visualise_the_Data_Report_v2.docx` | Full Week 3 submission report with chart guide, 5 contextualized charts, dashboard snapshot, and recommendations |

---

## Links
- **Dataset Source:** [data.gov.in — Rainfall by Districts : SHB 2020](https://www.data.gov.in/resource/rainfall-districts-shb-2020)
- **Chart Selection Guide:** [Dataquest — Choosing the Right Chart for Your Data](https://www.dataquest.io/blog/choosing-the-right-chart-for-your-data/)
- **Week 3 Dashboard Sheet:** [View Executive Dashboard Sheet](#paste-your-google-sheets-link-here)
