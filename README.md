# NIRF 2025 Engineering College Value-for-Money (VFM) Power BI Analytics

> **AccioJob · Spin Build Pitch · Data Analytics · Project DA-16**  
> *"Is that college worth the fees?" — A Comprehensive 5-Page Power BI Analytics & Reporting Solution*

[![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Dashboard File](https://img.shields.io/badge/Report-NIRF__Engineering__VFM__Analytics.pbix-orange.svg)](NIRF_Engineering_VFM_Analytics.pbix)
[![Dataset](https://img.shields.io/badge/Dataset-colleges__final.csv-blue.svg)](data/colleges_final.csv)
[![Presentation](https://img.shields.io/badge/PowerPoint-6--Slide_Deck-D24726?logo=microsoftpowerpoint&logoColor=white)](NIRF_PowerBI_Presentation.pptx)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](#license)

---

## 1. Project Overview & Stakeholder Decision

* **The Stakeholder:** A prospective Indian engineering student and their family evaluating admission offers across top NIRF-ranked institutions.
* **The Decision:** Determining which engineering institution delivers the highest financial return relative to mandatory four-year academic fees, balancing brand prestige against family capital outlays and educational loan burdens.
* **The Core Value Metric:**
  $$\text{Fee-to-Salary Ratio} = \frac{\text{Total 4-Year Mandatory Academic Fees (General Category)}}{\text{Annual Median Placement Salary}}$$
  *(Represents the equivalent years of gross first-year median salary required to pay back total 4-year tuition and academic dues. Lower values represent superior financial value.)*

---

## 2. Key Visual Findings

### Finding 1: The "Mid-Tier Trap" (Ranks 26–75)
Moving from Rank Band 1 (Ranks 1–25) to Bands 2 & 3 (Ranks 26–75) causes tuition fees to **increase** while median salaries **plunge by 29%**, creating a mid-tier debt trap for middle-class families.

![The Mid-Tier Trap](assets/mid_tier_trap.png)

* **Band 1 (Ranks 1–25):** Mean Fee **₹8.63L** | Mean Salary **₹15.05 LPA** | Recovery **0.68 yrs** (8.2 mo) | Placed **79.72%**
* **Band 2 (Ranks 26–50):** Mean Fee jumps to **₹9.22L** (+6.8%) | Mean Salary drops to **₹10.76 LPA** (-28.5%) | Recovery **0.99 yrs**
* **Band 3 (Ranks 51–75):** Mean Fee remains **₹9.10L** | Mean Salary drops to **₹10.40 LPA** (-30.9%) | Recovery **0.97 yrs**
* **Band 4 (Ranks 76–100):** Mean Fee drops to **₹6.75L** | Mean Salary **₹8.17 LPA** | Recovery **0.98 yrs** | Placed **64.27%**

---

### Finding 2: Capital Exposure vs. Placement Reliability
NIRF median salaries only count students who actually received campus offers; unemployed graduates earn ₹0. In our 4-quadrant risk matrix, high-fee private institutions appear in the upper-left **Danger Zone** with high fees and sub-50% placement success.

![Placement Risk Matrix](assets/placement_risk_matrix.png)

* **Jadavpur University (NIRF #18 - Safe Haven):** ₹14,110 fees vs ₹10.50 LPA salary $\rightarrow$ **0.013 years** recovery (~5 days of work; 91.01% placed).
* **SRM IST (NIRF #14 - Capital Burden):** ₹18.10L fees vs ₹6.20 LPA salary $\rightarrow$ **2.919 years** recovery (35 months), **224.5× longer** than Jadavpur despite holding a higher NIRF ranking.
* **KIIT Bhubaneswar (NIRF #36 - Danger Zone):** ₹16.35L fees with only **34.9% placement** (over 65% of the graduating cohort received ₹0 campus offers).

---

## 3. Power BI Dashboard Architecture (`.pbix`)

The interactive dashboard file is **`NIRF_Engineering_VFM_Analytics.pbix`** (1920×1080 Widescreen). It contains **5 purpose-built analytical pages** designed with maximum clarity and 2 to 4 high-impact visuals per page:

```text
├── Page 1: Executive Overview (3 Visuals)
│   ├── Top Multi-Row Card: 97 Eligible Colleges, ₹8.43L Avg Fees, ₹11.14 LPA Avg Salary, 0.90 yrs Avg Recovery
│   ├── Scatter Bubble Plot: Fees vs. Salary (Sized by Placed Volume, colored by Institution Type, with State Play Axis)
│   └── Clustered Bar Chart: Highlighting the 224× recovery disparity (Jadavpur 0.013 yrs vs SRM 2.919 yrs)
│
├── Page 2: The Mid-Tier Trap (4 Visuals)
│   ├── Multi-Row Card: Rank Band Performance Metrics
│   ├── City Slicer: Interactive dropdown for tech hubs (Pune, Chennai, Delhi, etc.)
│   ├── Dual-Axis Combo Line/Column Chart: Columns show Fees & Salary; Line shows Recovery Years across Rank Bands
│   └── Rank Band Matrix Table: Drill-down from Rank Band to individual institutions
│
├── Page 3: Geographic ROI (3 Visuals)
│   ├── Custom India Shape Map: Colored by Fee-Salary Ratio gradient using embedded TopoJSON map
│   ├── Clustered Horizontal Bar Chart: States ranked ascending by Recovery Time (West Bengal 5.0 mo vs Uttarakhand 22.7 mo)
│   └── Decomposition Tree: Interactive root-cause breakdown (Avg Ratio → State → Institution Type → College)
│
├── Page 4: Capital Risk & Placement (3 Visuals)
│   ├── 4-Quadrant Scatter Plot: Placement % (0–100%) vs 4-Year Fees (0–22 Lakhs)
│   ├── Donut Chart: Breakdown of ranked colleges by Institution Type
│   └── Watchlist Table: Pinpointing high-risk colleges like KIIT (34.9% placed) and Graphic Era (49.3% placed)
│
└── Page 5: College Explorer (2 Visuals)
    ├── Multi-Hierarchy Slicer: Filter dynamically by Rank Band and State
    └── Full-Width Master Table (1920px): Searchable grid displaying Rank, College, City, State, Fees, Salary, Ratio, and Placement %
```

---

## 4. Primary Dataset & DAX Engine

### Master Table: `data/colleges_final.csv` (100 Rows)
Joins NIRF DCS placement figures (AY 2023–24) with audited mandatory 4-year academic dues.

### Core DAX Measures (`_Measures` table)
```dax
Eligible_Colleges = 
CALCULATE(COUNTROWS(colleges_final), colleges_final[placement_extraction_status] = "SUCCESS")

Avg_4Yr_Fees_Lakhs = 
CALCULATE(AVERAGE(colleges_final[total_4yr_academic_fees_lpa]), colleges_final[placement_extraction_status] = "SUCCESS")

Avg_Median_Salary_LPA = 
CALCULATE(AVERAGE(colleges_final[median_salary_lpa]), colleges_final[placement_extraction_status] = "SUCCESS")

Avg_Fee_Salary_Ratio = 
CALCULATE(AVERAGE(colleges_final[fee_salary_ratio]), colleges_final[placement_extraction_status] = "SUCCESS")

Avg_Recovery_Months = [Avg_Fee_Salary_Ratio] * 12

Avg_Placement_Rate = 
CALCULATE(AVERAGE(colleges_final[placement_percentage]), colleges_final[placement_extraction_status] = "SUCCESS")
```

---

## 5. Executive Presentation Deck (`NIRF_PowerBI_Presentation.pptx`)

The presentation deck is streamlined into **strictly 6 widescreen slides** designed for a fast-paced 2-minute pitch:
1. **Slide 1 — The Hook:** *"Do Higher NIRF Ranks Guarantee Better Placements? Think Again."* (By: Panduranga Katti)
2. **Slide 2 — The Core Metric:** $\text{Fee-to-Salary Ratio}$ with the 224× disparity shock (Jadavpur vs. SRM IST).
3. **Slide 3 — The Mid-Tier Trap:** Visualizing fee escalation and salary drop across Rank Bands 1 to 4.
4. **Slide 4 — Geographic ROI:** State-level recovery times featuring the India TopoJSON shape map visual.
5. **Slide 5 — Placement Reliability:** The 4-quadrant scatter chart exposing danger-zone institutions.
6. **Slide 6 — The Final Decision:** 3 actionable golden rules for families choosing colleges.

---

## 6. Repository Artifacts

* **Power BI File:** [`NIRF_Engineering_VFM_Analytics.pbix`](NIRF_Engineering_VFM_Analytics.pbix) (Widescreen 1080p 5-page report).
* **PowerPoint Presentation:** [`NIRF_PowerBI_Presentation.pptx`](NIRF_PowerBI_Presentation.pptx) (Strictly 6 widescreen slides).
* **Slide Notes & Outline:** [`PRESENTATION_OUTLINE.md`](PRESENTATION_OUTLINE.md).
* **Visualization Blueprint:** [`POWERBI_BLUEPRINT.md`](POWERBI_BLUEPRINT.md) (Complete field mappings and DAX library).
* **Source Citations Log:** [`fee_sources.md`](fee_sources.md) (Audited references for all 100 institutions).
* **India TopoJSON Map:** [`india_states_powerbi.topojson`](india_states_powerbi.topojson) (Boundary definitions for India state visual).
* **Assets Directory:** [`assets/`](assets/) (High-resolution chart visuals embedded in PPT and README).

---

## License

This project is licensed under the MIT License. Academic data sources belong to the Ministry of Education (NIRF) and respective universities.
