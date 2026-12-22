# Interactive Policy Dashboards — Indian Education Pipeline (2009–2026)

This directory contains GitHub-ready flattened PDF archives, high-resolution page previews, and documentation for the two companion Looker Studio dashboards accompanying **Two Decades of the Indian Education Pipeline: Structural Policy Shifts, Foundational Realities, and Labor Market Outcomes (2009–2026)**.

All visualizations are built strictly on verified, aggregated public government datasets (zero ASER unit-level microdata; full adherence to ecological boundary and thin-cell masking guardrails).

---

## Dashboard Suite Overview

| Dashboard | Scope & Analytical Focus | Time Horizon | Live Interactive Link | Flattened PDF Archive |
| :--- | :--- | :---: | :--- | :--- |
| **Dashboard #1** | **India's Public Schooling & Fiscal Architecture** — State Revenue (`2202`) vs. Capital Outlay (`4202`), Unit-Cost Inflation, Two-Stage School Grant Choke, K–12 School Consolidation (`612` Districts), and Secondary Leakage | `2009–2026` | [Open Dashboard #1](https://datastudio.google.com/reporting/d4ae31b2-a33a-4bd0-9962-27d71ad3c40f/page/ThxEG) | [`dashboard1_fiscal_supply_demand_2009_2026.pdf`](dashboard1_fiscal_supply_demand_2009_2026.pdf) |
| **Dashboard #2** | **India's Higher Education, Labour Pipeline & CSR Architecture** — 4-Tier HEI Subsidy Pyramid, Regular vs. ODL GER, 16-Year Graduate Labour Arc (`PS` vs. `PS+SS`), 7-Track Degree ROI, 4-Node Pipeline Stress & Shadow Coaching, 822-District 4-Agency Deprivation, and MCA Section 135 CSR Equity | `2009–2025` | [Open Dashboard #2](https://datastudio.google.com/s/gG6i5MlGjYI) | [`Dashboard2_Higher_Education_Labour_CSR_2009_2025.pdf`](Dashboard2_Higher_Education_Labour_CSR_2009_2025.pdf) |

---

## Dashboard #2: Higher Education, Labour Pipeline & CSR Architecture (2009–2025)

**Live Interactive Dashboard:** [Open Dashboard #2 in Looker Studio](https://datastudio.google.com/s/gG6i5MlGjYI)  
**Static PDF Archive:** [Dashboard2_Higher_Education_Labour_CSR_2009_2025.pdf](Dashboard2_Higher_Education_Labour_CSR_2009_2025.pdf)

Built on a 5-tab public data feed (`State_Pipeline_Feed`, `National_HEI_4Tier`, `National_Degree_7Track`, `District_4Agency_Feed`, and `CSR_Equity_Overlay`) integrating **AISHE (`2011–12` to `2023–24`)**, **NSSO 66th/68th & PLFS (`2009–10` to `2025` Calendar Year; 3.33M+ unit-level person records)**, **UDISE+ (`2014–15` to `2025–26`, strict Classes 1–12)**, **NSSO 71st Round (`2014`)**, **MoSPI NSS 80th Round (`2025`) benchmarks**, **RBI State Finances (`2202`/`4202`)**, **Union Budget Demand for Grants (Net of PSK/MUSK recoveries)**, and **MCA Section 135 CSR Disclosures (`FY 2014–15` to `2024–25`)**.

### Page-by-Page Breakdown

1. **Page 1 — 4-Tier Central Subsidy Pyramid, State Regular vs. Distance (ODL) GER & Audited Fiscal Base (`2023–24`)**
   * Contrasts India's 4-tier higher education hierarchy: Tier 1 Premier INIs enroll **0.9%** of HE students yet account for **15.7%** of Ph.D. enrolment and receive **₹1,98,028** in real central subsidy per student (constant `2011–12` ₹), compared with **₹53.3** per student in Tier 3 State Public institutions (**45.0%** of enrolment).
   * Decomposes Total GER (`30.81%` state median) into Regular-Only GER (`27.07%` median) vs. Open & Distance Learning (ODL) inflation (`4.15 pp` median), highlighting metropolitan and state ODL outliers such as Delhi (`+31.4 pp`) and Puducherry (`+16.4 pp`).
   <details>
   <summary>View Page 1 Preview (<code>assets/dashboard2_page1_hei_subsidy_ger.png</code>)</summary>

   ![Dashboard #2 Page 1 — 4-Tier Subsidy Pyramid & Regular vs ODL GER](assets/dashboard2_page1_hei_subsidy_ger.png)
   </details>

2. **Page 2 — 16-Year Graduate Labour Arc (`PS` vs. `PS+SS`), 7-Track Degree ROI & Public-Sector Queueing (`2009–2025`)**
   * Tracks All-India Graduate+ Unemployment (`12.16%` PS in `2025`), Regular Salaried share (`57.01%`), Low-Skill Over-Qualification in NCO 6–9 (`26.48%`), Female 15+ Regular Salaried WPR (`6.85%`), Youth 15–29 NEET (`26.00%`), and both Usual Principal Status (`PS`) and Usual Status (`PS+SS`) unemployment trajectories.
   * Benchmarks **7 credential tracks** (`9` rows with Technical Diplomas disaggregated into All, Below-Graduate, and Graduate+): Engineering/Tech (`81.5%` salaried, `9.3%` NCO 6–9) and Medicine (`70.7%` NCO 1–2, `2.7%` NCO 6–9) vs. General Graduates (`47.6%` salaried, `35.4%` NCO 6–9) and Below-Graduate Technical Diplomas (`41.7%` NCO 6–9).
   <details>
   <summary>View Page 2 Preview (<code>assets/dashboard2_page2_labour_arc_degree_roi.png</code>)</summary>

   ![Dashboard #2 Page 2 — 16-Year Graduate Labour Arc & 7-Track Degree ROI](assets/dashboard2_page2_labour_arc_degree_roi.png)
   </details>

3. **Page 3 — 4-Node Closed-Loop Pipeline Stress, Shadow Coaching Incidence & Formal Vocational Skilling**
   * Decomposes state bottlenecks across four normalized nodes — **N1: Fiscal/K–12 Foundation**, **N2: Secondary Cliff & Stream Gate**, **N3: Tertiary/Vocational Capacity**, and **N4: Downstream Labour Absorption** — identifying Multi-Node Structural Trap states (Jharkhand `0.94`, Bihar `0.72`, Uttar Pradesh `0.69`, Assam `0.66`, Odisha `0.41`).
   * Reports state medians across paid coaching incidence (`19.2%`, `2014`), coaching cost floor (`₹6,520` in `2025–26` constant CPI ₹), formal vocational share (`4.5%`, `2025`), and the Public-Sector Queueing Index (`1.28`, `2025`), testing cross-sectional coaching incidence against `2025` graduate low-skill over-qualification across `34` matched states.
   <details>
   <summary>View Page 3 Preview (<code>assets/dashboard2_page3_pipeline_stress_coaching.png</code>)</summary>

   ![Dashboard #2 Page 3 — 4-Node Pipeline Stress & Shadow Coaching](assets/dashboard2_page3_pipeline_stress_coaching.png)
   </details>

4. **Page 4 — 4-Agency Cradle-to-Career Deprivation (`822` Districts) & The 112 ADP Blind Spot**
   * Integrates district deprivation flags across **UDISE+ `2025–26`**, **NSSO 71st (`2014`)**, **AISHE `2011–12` (T-40 tertiary-desert baseline)**, and **PLFS `2025`**.
   * Documents the **50% Aspirational Districts Programme (ADP) exclusion gap**: out of **18 districts** failing 3 or 4 agencies simultaneously, exactly **9 sit outside** the 112 ADP list (including East Garo Hills failing 4/4 agencies).
   <details>
   <summary>View Page 4 Preview (<code>assets/dashboard2_page4_district_4agency_adp.png</code>)</summary>

   ![Dashboard #2 Page 4 — 822-District 4-Agency Deprivation & ADP Blind Spot](assets/dashboard2_page4_district_4agency_adp.png)
   </details>

5. **Page 5 — MCA Section 135 Learning-Cluster CSR vs. State Capital Outlay & District Deprivation (`FY 2014–25`)**
   * Audits **₹92,855.19 Cr** in 11-year Learning-Cluster CSR (Education + Vocational Skills + Special Education; **₹16,245.94 Cr** in `FY 2024–25`; **₹21,282 Cr / 22.9%** Pan-India unallocated) across all `36` States/UTs and `612` matched districts.
   * Exposes the corporate-HQ geographic skew: High-GSDP Industrial/Metro states received **₹5,598/student** across 11 years vs. **₹1,273/student** in Youthful/High-Fertility EAG states (4.4x disparity), with `FY 2023–24` CSR exceeding State `4202` Education CapEx in Maharashtra (`563%`) and Delhi (`101%`).
   * Across `822` districts, 11-year CSR correlates **negatively** with 4-agency deprivation (**Spearman ρ = -0.242, p < 0.001**).
   <details>
   <summary>View Page 5 Preview (<code>assets/dashboard2_page5_csr_capex_equity.png</code>)</summary>

   ![Dashboard #2 Page 5 — MCA Section 135 CSR vs State CapEx & District Deprivation](assets/dashboard2_page5_csr_capex_equity.png)
   </details>

6. **Page 6 — Methodology, Guardrails & Open Data**
   * Documents `PS` vs. `PS+SS` labour definitions, the `2025` revamped Calendar Year PLFS frame boundary, `2014→2025–26` constant CPI cost floors (`1.6652x`) vs. MoSPI NSS 80th Round observed actuals (`₹8,382` Rural / `₹23,470` Urban), thin-cell masking (`n < 30`), strict ecological separation (zero state RBI fiscal columns broadcast to district visuals), importing HQ hub flags (`Delhi, Chandigarh, Goa, Puducherry`), and MCA CSR accounting caveats.
   <details>
   <summary>View Page 6 Preview (<code>assets/dashboard2_page6_methodology_guardrails.png</code>)</summary>

   ![Dashboard #2 Page 6 — Methodology, Guardrails & Open Data](assets/dashboard2_page6_methodology_guardrails.png)
   </details>


---

## Dashboard #1: Public Schooling & Fiscal Architecture (2009–2026)

* **Live Interactive Dashboard:** [Open Dashboard #1 in Looker Studio](https://datastudio.google.com/reporting/d4ae31b2-a33a-4bd0-9962-27d71ad3c40f/page/ThxEG)
* **Scope:** 5-page public K–12 & fiscal dashboard tracking RBI State Revenue (`2202`) vs. Capital Outlay (`4202`), real per-student unit-cost inflation (`2014–15` to `2023–24`), last-mile school grant execution (`2025–26`), 17-year enrolment and government share trajectories (NIEPA DISE `2009–12` + UDISE+ `2014–26`), district school consolidation quadrants (`n = 612`), and Grades 9–10 secondary leakage.
* **Static PDF Archive:** [`dashboard1_fiscal_supply_demand_2009_2026.pdf`](dashboard1_fiscal_supply_demand_2009_2026.pdf)

---

## Reproducibility & Backing Open Data

All figures and tables in both dashboards are reproducible directly from the certified aggregated CSVs and paired Data Dictionaries in [`../data_aggregated/`](../data_aggregated/):

* **Dashboard #1 Feeds:** [`../data_aggregated/1B_1_Fiscal_Supply_Demand_Synthesis/`](../data_aggregated/1B_1_Fiscal_Supply_Demand_Synthesis/)
* **Dashboard #2 Tertiary & Labour Feeds:** [`../data_aggregated/1B_2_Tertiary_Labour_Pipeline/`](../data_aggregated/1B_2_Tertiary_Labour_Pipeline/)
* **Dashboard #2 CSR Equity Feeds:** [`../data_aggregated/1B_3_CSR_Education_Overlay/`](../data_aggregated/1B_3_CSR_Education_Overlay/)

---

## Author & Companion Writing

* **Author:** Akash Kumar Chature — Independent Policy Researcher
* **Policy Essays & Empirical Audits:** [State & Signal (Substack)](https://statesignal.substack.com)
