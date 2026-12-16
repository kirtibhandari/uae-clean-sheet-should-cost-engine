## UAE CapEx Procurement: Automated Clean-Sheet "Should-Cost" Engine 

![Automated Clean-Sheet Should-Cost Model](should\_cost\_dashboard\_preview.png) 

## 📌 Executive Summary
In high-value infrastructure, technology, and CapEx procurement across the UAE, relying solely on competitive bidding often leaves millions of Dirhams on the table. Contractors frequently submit padded cost breakdowns featuring inflated material distributor markups, non-standard labor rates, conservative duty buffers, and profit margins exceeding regional norms. 

This project delivers a zero-based **Parametric Clean-Sheet Should-Cost Model** engineered to deconstruct supplier quotes into fundamental labor, material, logistics, overhead, and margin drivers. During an ** 2.40M substation IT power distribution package ** evaluation in Abu Dhabi, this model mathematically uncovered **AED 380,000 to AED 400,000 (15.8% to 16.7%) in unearned contractor padding**, establishing a defensible counter-offer baseline of **AED 2,020,000**. 

---

## 🎯 Business Challenge &amp; Commercial Context
* **Scenario:** A commercial contractor submitted a single-source tender bid of **AED 2,400,000** for a high-availability IT power distribution package.
* **The Problem:** Accepting the quote at face value would result in paying a **22.0% contractor margin**, un-indexed raw copper prices, unverified labor hourly rates, and a 5.6% customs duty buffer.
* **The Procurement Objective:** Build an audit-defensible, parametric cost model to negotiate price reductions without compromising technical quality, SLA readiness, or regulatory compliance.

---

## Parametric Cost Breakdown & Methodology
The model decomposes contractor pricing across 4 core cost pillars: 
| Cost Category | Supplier Quoted (AED) | Clean-Sheet Target (AED) | Defensible Variance (AED) | Primary Commercial Negotiation Lever | 
| :--- | :--- | :--- | :--- | :--- | 
| **1\. Direct Materials & Equipment** | AED 1,400,000 (58.3%) | AED 1,240,000 (62.0%) | **-AED 160,000 (-11.4%)** | LME spot copper indexing & OEM volume distributor rebates. | 
| **\. Direct Labor & Engineering** | AED 390,000 (16.3%) | AED 310,000 (15.5%) | \**-AED 80,000 (-20.5%)\*\* | MOHRE / UAE mainland trade rate benchmarks &amp; productivity hours adjustment. | | \*\*3\. GCC Logistics &amp; Customs Duties\*\* | AED 160,000 (6.7%) | AED 120,000 (6.0%) | \*\*-AED 40,000 (-25.0%)\*\* | Re-calculation of GCC Customs Tariff from 5.6% contingency to 5.0% actual. | | \*\*4\. Overhead &amp; Site Enablement\*\* | AED 120,000 (5.0%) | AED 120,000 (6.0%) | \*\*AED 0 (0.0%)\*\* | Accepted in full as standard pass-through site enablement cost. | | \*\*5\. Contractor Profit &amp; Margin\*\* | AED 330,000 (13.8%) | AED 210,000 (10.5%) | \*\*-AED 120,000 (-36.4%)\*\* | Capped margin from 22.0% markup to regional benchmark ceiling of 11.6% (12.0% max). | | \*\*TOTAL CONTRACT VALUE\*\* | \*\*AED 2,400,000 (100%)\*\* | \*\*AED 2,000,000 (100%)\*\* | \*\*-AED 400,000 (-16.7%)\*\* | \*\*Target Counter-Offer: AED 2,020,000 (15.8% Net Savings)\*\* | --- ## 💡 Key Quantified Results &amp; Impact \* \*\*AED 380K – AED 400K Cost Avoidance:\*\* Identified verifiable cost reductions prior to contract award. \* \*\*Commercial Negotiation Readiness:\*\* Provided the Tender Committee with an itemized cost schedule and factual negotiation levers for vendor meetings. \* \*\*Margin Governance:\*\* Successfully protected project ROI while establishing a repeatable zero-based costing standard for future infrastructure procurement. --- ## 📁 Repository Structure \`\`\`text ├── Automated\_Should\_Cost\_Model.xlsx # Master financial model with dynamic formulas &amp; KPI summary ├── should\_cost\_data.csv # Raw parametric cost breakdown dataset for BI dashboards ├── should\_cost\_dashboard\_preview.png # High-res visual waterfall chart preview └── UAE\_Should\_Cost\_Model\_Project\_Guide.docx # Executive commercial case study &amp; negotiation guide

##  Tools &amp; Technologies Used

* **Excel (openpyxl):** Dynamic `=SUMIF()`, parametric cost formulas, and structured financial architecture.
* **Python (data-craft / house):** Custom publication-quality waterfall visualizer for cost variance analysis.
* **Looker Studio:** Interactive executive dashboard for multi-category procurement spend tracking.
