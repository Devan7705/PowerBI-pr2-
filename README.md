# 🏥 Healthcare Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-2EA44F?style=for-the-badge&logo=microsoftpowerquery&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

> An end-to-end **Power BI** dashboard that analyzes hospital admissions, patient demographics, billing, and insurance data — built on a synthetic healthcare dataset cleaned and modeled entirely in Power Query.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Dashboard Preview](#-dashboard-preview)
- [Key Insights](#-key-insights)
- [Dataset](#-dataset)
- [Data Cleaning (Power Query)](#-data-cleaning-power-query)
- [Data Model](#-data-model)
- [DAX Measures](#-dax-measures)
- [Visuals Used](#-visuals-used)
- [Tools & Technologies](#-tools--technologies)
- [Project Structure](#-project-structure)
- [How to Use](#-how-to-use)
- [Author](#-author)

---

## 📊 Overview

This project transforms a raw, messy hospital records dataset into a single, decision-ready **Healthcare Analytics Dashboard**. The focus is on four areas hospital administrators care about most:

| Focus Area | Question Answered |
|---|---|
| 🧍 **Patient Volume** | How many patients, and how is that trending month over month? |
| 🩺 **Clinical Mix** | Which medical conditions and departments see the most patients? |
| 💰 **Billing** | What's the total and average billing per patient? |
| 🛡️ **Insurance & Demographics** | How are patients distributed across insurance providers, age, and gender? |

All visuals are fully cross-filterable — clicking any chart, slicer, or category instantly filters every other visual on the page.

---

## 🖼️ Dashboard Preview

![Healthcare Analytics Dashboard](./Screenshots/Dashboard.png)

**At a glance:**

| Metric | Value |
|---|---|
| 👥 Total Patients | **18,576** |
| 🛏️ Avg. Length of Stay | **~6 Days** |
| 💵 Avg. Billing per Patient | **₹25,519.50** |
| 💰 Total Billing | **₹474.05M** |

---

## 💡 Key Insights

- 📈 **Admissions grew steadily from 2019 to 2023**, peaking around 11K patients/year, before a sharp drop-off in 2024 (partial-year data).
- 🩺 **Medical conditions are evenly distributed** — Arthritis, Diabetes, Hypertension, Obesity, Cancer, and Asthma each account for roughly 16–17% of patients, suggesting no single condition dominates hospital load.
- 🏨 **Patient volume is spread across many hospitals** rather than concentrated in a few — the top hospital accounts for only 44 patients out of 18,576, pointing to a highly distributed, multi-facility dataset.
- 🛡️ **Insurance coverage is almost perfectly balanced** across Cigna, Medicare, UnitedHealthcare, Blue Cross, and Aetna (~20% each), indicating no single payer concentration risk.
- 🚨 **"Urgent" is the dominant admission type**, ahead of Elective and Emergency — useful for staffing and resource-planning conversations.

---

## 🗂️ Dataset

The source is a **single flat file** — `healthcare_dataset.csv` — containing patient-level hospital records.

| Column | Description |
|---|---|
| `Name` | Patient name |
| `Age` | Patient age |
| `Gender` | Male / Female |
| `Blood Type` | Patient blood group |
| `Medical Condition` | Diagnosed condition (Cancer, Diabetes, Asthma, etc.) |
| `Date of Admission` | Hospital admission date |
| `Doctor` | Attending doctor |
| `Hospital` | Hospital / facility name |
| `Insurance Provider` | Cigna, Medicare, UnitedHealthcare, Blue Cross, Aetna |
| `Billing Amount` | Amount billed for the visit |
| `Room Number` | Assigned room |
| `Admission Type` | Elective / Urgent / Emergency |
| `Discharge Date` | Date of discharge |
| `Medication` | Prescribed medication |
| `Test Results` | Normal / Abnormal / Inconclusive |

📌 Raw size: **~40,000+ rows** before cleaning, with messy casing, inconsistent name formatting, and duplicate/near-duplicate hospital name variants (e.g. *"Smith PLC"*, *"Smith Group"*, *"LLC Smith"*) typical of synthetic/scraped data.

---

## 🧹 Data Cleaning (Power Query)

All transformation happens in **Power Query Editor** — no manual spreadsheet edits. The applied-steps pipeline (visible below) reflects the actual transformation sequence used in this project:

![Power Query Editor](./Screenshots/Power_Query.png)

**Key cleaning & shaping steps performed:**

1. ✅ **Promoted headers** and corrected data types for every column (dates, whole numbers, text).
2. ✅ **Text standardization** — trimmed, cleaned, and capitalized name/text fields (`Capitalized Each Word`, `Trimmed Text`, `Cleaned Text`, `Uppercased Text`) to fix inconsistent casing across `Name`, `Doctor`, and `Hospital`.
3. ✅ **Custom columns added** for derived fields — including `Year`, `Month`, and `Month Name` extracted from `Date of Admission` for time-intelligence visuals.
4. ✅ **Conditional columns** added to bucket continuous/raw fields into reporting-friendly categories (e.g. `Age` → `Age_Category` buckets: *Minor / Adult / Senior*).
5. ✅ **Column renaming & pruning** — removed unused columns and renamed fields for clarity and consistent naming convention.
6. ✅ **Index column added** to guarantee a unique row key for the fact table.
7. ✅ **Lookup & summary tables built** as separate queries (rather than calculated in DAX) to keep the model lean:
   - `Condition_Dept_Lookup`
   - `Condition_Summary`
   - `Hospital_Summary`
   - `Insurance_Summary`
   - `Monthly_Admissions`
   - `Condition_Pivot`
   - `Admissions_Pre2022` / `Admissions_2022Plus` / `Admissions_Full` (split + recombined to validate year-wise admission counts)
8. ✅ **Parameter queries** (`MinAge`, `AdmissionType (Elective)`) used to validate filters and test conditional logic during model build.

> 🧠 **Lesson learned:** When a step list runs 25+ transformations deep (as above), always check **Applied Steps** in order, top to bottom, before troubleshooting — a downstream "Removed Columns" step can silently break an upstream calculated column if column names don't match exactly.

---

## 🔗 Data Model

This project uses a **star-schema-style model** — one large fact table (`healthcare_dataset`) surrounded by smaller, purpose-built summary/lookup tables for reporting performance.

```
                         ┌────────────────────────┐
                         │  Condition_Dept_Lookup  │
                         └───────────┬────────────┘
                                     │
┌──────────────────┐   ┌────────────▼────────────┐   ┌──────────────────┐
│ Hospital_Summary  │──▶│                          │◀──│ Insurance_Summary │
└──────────────────┘   │    healthcare_dataset    │   └──────────────────┘
                        │     (Fact Table)         │
┌──────────────────┐   │                          │   ┌──────────────────┐
│ Condition_Summary │──▶│                          │◀──│ Monthly_Admissions│
└──────────────────┘   └──────────────────────────┘   └──────────────────┘
```

| Table | Type | Purpose |
|---|---|---|
| `healthcare_dataset` | **Fact** | Core patient-level records — every visual ultimately traces back to this table |
| `Condition_Summary` | Summary | Pre-aggregated patient counts by `Medical Condition` |
| `Hospital_Summary` | Summary | Pre-aggregated total patients by `Hospital` |
| `Insurance_Summary` | Summary | Pre-aggregated covered patients by `Insurance Provider` |
| `Monthly_Admissions` | Summary | Admission counts grouped by `Admission_Year` for the trend line |
| `Condition_Dept_Lookup` | Lookup | Maps medical conditions to hospital departments |
| `Condition_Pivot` | Helper | Pivoted view of condition data used during model design/validation |

**Why summary tables instead of pure DAX measures?** Pre-aggregating in Power Query keeps the bar/donut/line visuals fast and the DAX layer simple — each chart queries a small, purpose-built table instead of scanning and grouping the full 40K+ row fact table at render time.

---

## 🧮 DAX Measures

Card visuals and KPIs on the dashboard are driven by the following aggregations over the fact table:

| KPI Card | Field | Aggregation |
|---|---|---|
| **Total Patients** | `healthcare_dataset[Patient_ID]` | `COUNT` (non-null) |
| **Avg Billing per Patient** | `healthcare_dataset[Billing_Amount_Fixed]` | `AVERAGE` |
| **Avg Length of Stay (Days)** | `healthcare_dataset[Length_of_Stay_Days]` | `SUM` *(displayed per-record across filtered context)* |
| **Total Billing (₹)** | `healthcare_dataset[Billing_Amount_Fixed]` | `SUM` |

Equivalent explicit DAX for the two headline financial measures:

```dax
Total Billing = SUM(healthcare_dataset[Billing_Amount_Fixed])

Avg Billing per Patient = AVERAGE(healthcare_dataset[Billing_Amount_Fixed])
```

---

## 📈 Visuals Used

| # | Visual | Type | Fields |
|---|---|---|---|
| 1 | Total Patients | Card | `Count of Patient_ID` |
| 2 | Avg Length of Stay (Days) | Card | `Length_of_Stay_Days` |
| 3 | Avg Billing per Patient | Card | `Average of Billing_Amount_Fixed` |
| 4 | Total Billing (₹) | Card | `Sum of Billing_Amount_Fixed` |
| 5 | Patients by Medical Condition | Clustered Bar Chart | `Condition_Summary[Medical Condition]`, `Patient_Count` |
| 6 | Top Hospitals by Patient Count | Clustered Bar Chart | `Hospital_Summary[Hospital]`, `Total_Patients` |
| 7 | Monthly Admission Trend | Line Chart | `Monthly_Admissions[Admission_Year]`, `Monthly_Count` |
| 8 | Patients by Insurance Provider | Donut Chart | `Insurance_Summary[Insurance Provider]`, `Covered_Patients` |
| 9 | Admission Type | Slicer | `Admission Type` (Elective / Urgent / Emergency) |
| 10 | Age Category | Slicer | `Age_Category` (Minor / Adult / Senior) |
| 11 | Department | Slicer | `Department` |
| 12 | Gender | Slicer | `Gender` |
| 13 | Title Banner | Text Box | "Healthcare Analytics Dashboard" |

All four slicers and both bar/donut charts are **fully interactive** — every visual on the page drill-filters every other visual by default.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Report building, DAX, modeling |
| **Power Query (M)** | Data cleaning, shaping, and summary-table generation |
| **DAX** | Aggregations and KPI calculations |
| **Fluent2 Theme** | Visual styling base theme |

---

## 📁 Project Structure

```
Healthcare-Analytics-Dashboard/
│
├── Hospital_Management_Dashboard.pbix     # Main Power BI report file
├── healthcare_dataset.csv                 # Raw source dataset
├── README.md                              # Project documentation (this file)
│
└── Screenshots/
    ├── Dashboard.png                      # Final dashboard preview
    └── Power_Query.png                    # Power Query / data cleaning steps
```

---

## 🚀 How to Use

1. Clone or download this repository.
2. Open `Hospital_Management_Dashboard.pbix` in **Power BI Desktop** (2023 or later recommended).
3. If prompted, point the data source to your local copy of `healthcare_dataset.csv`.
4. Click **Refresh** on the Home ribbon to load the latest data.
5. Use the slicers (Admission Type, Age Category, Department, Gender) to explore the data interactively.

---

## 👤 Author

**Devan Patel**


If you found this project useful, consider ⭐ starring the repo!

---

<p align="center">Made with 📊 Power BI</p>