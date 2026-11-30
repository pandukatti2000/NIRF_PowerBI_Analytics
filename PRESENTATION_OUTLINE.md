# Executive Presentation Outline: "Is That College Worth the Fees?"
## A Value-for-Money Analytics Framework for Top 100 NIRF Engineering Colleges

**Author:** Panduranga Katti  
**PowerPoint File:** [`NIRF_PowerBI_Presentation.pptx`](NIRF_PowerBI_Presentation.pptx)  
**Target Duration:** 2 Minutes  
**Presentation Format:** 6-Slide Executive Deck

---

### Slide 1: Title & Framing
* **Title:** Is That College Worth the Fees?
* **Subtitle:** A Value-for-Money Analytics Framework for Top 100 NIRF Engineering Colleges
* **Author:** By: Panduranga Katti
* **Executive Context:**
  - Stakeholder: Middle-Class Indian Families deciding on 4-year engineering admissions.
  - Core Decision: Balancing 4-Year Tuition Exposure Against Verified Placement Return.
  - Deliverables: 5-Page Interactive Power BI Report, DAX Engine, and Audited Fee Dataset.

### Slide 2: Core Metric: Evaluating 4-Year Academic Fees Against Median Salary
* **Metric:** $\text{Fee-to-Salary Ratio} = \frac{\text{Total 4-Year Mandatory Academic Fees}}{\text{Annual Median Placement Salary}}$ (Cohort Average: 0.90 Years / ~11 Months).
* **Public Subsidy Benchmark: Jadavpur University (NIRF #18):**
  - 4-Year Fees: ₹14,110 (₹2,400/yr tuition) | Median Salary: ₹10.50 LPA
  - Recovery Ratio: 0.013 Years (~5 Days of gross pay) | Placement Rate: 91.01%
  - Peers: Jamia Millia (0.048 yrs / 18 days), Anna Univ (0.166 yrs / 2 months).
* **Private Tuition Exposure: SRM IST (NIRF #14):**
  - 4-Year Fees: ₹18.10 Lakhs | Median Salary: ₹6.20 LPA
  - Recovery Ratio: 2.919 Years (35 Months of gross pay)
  - Disparity Factor: Takes 224.5× longer to recover fees than Jadavpur despite holding a higher NIRF rank.
  - Peers: Vignan's (2.887 yrs), UPES (2.585 yrs), Graphic Era (2.560 yrs).

### Slide 3: Rank Band Analysis: Academic Fees and Placement Trends Across Tiers
* **Visual:** Embedded Combo Chart (`assets/mid_tier_trap.png`)
* **Rank Band Comparisons:**
  - **Band 1 (Ranks 1–25):** Mean Fee ₹8.63L | Mean Salary ₹15.05 LPA | Recovery 0.68 yrs | 79.72% Placed.
  - **Band 2 (Ranks 26–50):** Mean Fee jumps to ₹9.22L (+6.8%) | Mean Salary drops to ₹10.76 LPA (-28.5%) | Recovery 0.99 yrs.
  - **Band 3 (Ranks 51–75):** Mean Fee remains ₹9.10L | Mean Salary drops to ₹10.40 LPA (-30.9%) | Recovery 0.97 yrs.
  - **Band 4 (Ranks 76–100):** Mean Fee drops to ₹6.75L | Mean Salary ₹8.17 LPA | Recovery 0.98 yrs | 64.27% Placed.
* **Core Takeaway:** Colleges ranked 26–75 cost ₹50,000–₹60,000 more on average than top 25 colleges, yet deliver ₹4.3L–₹4.6L lower annual salaries.

### Slide 4: Geographic Distribution: State-Level Fee Recovery and Placements
* **Visual:** Embedded Power BI Dashboard Screenshot (`assets/geographic_roi_screenshot.png`)
* **High-Return Hotspots:**
  - West Bengal (4 Colleges): Avg Fee ₹5.20L | Avg Salary ₹12.50 LPA | Recovery: 0.420 Years (~5.0 Months).
  - Madhya Pradesh (3 Colleges): Avg Fee ₹7.26L | Avg Salary ₹17.49 LPA | Recovery: 0.437 Years.
  - Delhi (6 Colleges): Avg Fee ₹9.86L | Avg Salary ₹16.08 LPA (Highest in India) | Recovery: 0.602 Years (7.2 Months).
* **Capital Exposure States:**
  - Uttarakhand (3 Colleges): Avg Fee ₹12.83L | Avg Salary ₹9.50 LPA | Recovery: 1.889 Years (22.7 Months).
  - Karnataka (6 Colleges): Avg Fee ₹10.69L | Avg Salary ₹9.03 LPA | Recovery: 1.339 Years.
  - Tamil Nadu (14 Colleges): Divergence between Anna Univ (0.16 yrs) vs SRM (2.92 yrs) and Vel Tech (2.50 yrs).

### Slide 5: Placement Reliability vs. Total Academic Fee Exposure
* **Visual:** Embedded 4-Quadrant Risk Matrix (`assets/placement_risk_matrix.png`)
* **The Denominator Reality:** NIRF median salaries count only placed students; unplaced graduates earn ₹0.
* **Danger Zone Examples:**
  - **KIIT Bhubaneswar (NIRF #36):** ₹16.35L fees | ₹7.40 LPA salary | 34.9% placement (Over 65% unplaced).
  - **Vignan's Foundation (NIRF #80):** ₹9.70L fees | ₹3.36 LPA salary | 43.4% placement | 2.89 years recovery.
  - **Graphic Era (NIRF #52):** ₹12.80L fees | ₹5.00 LPA salary | 49.3% placement | 2.56 years recovery.

### Slide 6: Strategic Recommendations & Decision Framework for Families
1. **Rule 1 (Unconditional Accept):** If admitted to an IIT, top 10 NIT, or premier State University (Jadavpur, Anna Univ, DTU): Accept unconditionally. Subsidized fees (<₹8.8L) and median salaries >₹12 LPA ensure payback in under 9 months.
2. **Rule 2 (The Mid-Tier Private Veto):** If choosing between a private college (Ranks 26–75) costing >₹15 Lakhs and an accredited regional government college costing <₹4 Lakhs: Decline the private college unless confirmed in Computer Science/IT with documented >85% branch placement.
3. **Rule 3 (Realistic Payback & Living Overhead):** Real-world debt recovery takes ~2.5× the gross ratio (accounting for 35% savings rate after taxes and rent). Adding ₹1.2L–₹2.2L/yr for residential hostels pushes total private college cost past ₹25 Lakhs.
