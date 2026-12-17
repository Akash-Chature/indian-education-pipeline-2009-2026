# MCA Section 135 Corporate Social Responsibility (CSR) Education Overlay (`FY 2014–15` to `2024–25`)

Public, pre-aggregated cross-institutional audit reconciling `345,211` company-project filings from the **Ministry of Corporate Affairs (MCA) National CSR Portal (`FY 2014–15` to `2024–25`)** against **RBI State Finances (`2014–25`)**, **UDISE+ (`2025–26`, strict Classes 1–12 `C1–12` denominators)**, **NITI Aayog's 112 Aspirational Districts**, and the **4-Agency Cradle-to-Career District Audit**.

* **Files:** `4` certified CSV datasets + paired [`1B3_DATA_DICTIONARY.md`](1B3_DATA_DICTIONARY.md) & [`1B3_DATA_DICTIONARY.csv`](1B3_DATA_DICTIONARY.csv) (`98` documented columns).
* **Reconciliation & Deflation Standard:** Reconciled to **`0.00 Cr`** tolerance across all 11 fiscal waves against official MCA aggregate sector, PSU, and state tables (`₹92,855.19 Cr` cumulative Learning Cluster = `₹80,554.50 Cr` Education + `₹9,883.24 Cr` Vocational Skills + `₹2,417.45 Cr` Special Education; `35.35%` of `₹2,62,655.35 Cr` All-Sector CSR). Deflated to Constant `2011–12 ₹ Crores` using MoSPI's spliced GDP Deflator.
* **Strict Ecological Boundary:** Pan-India / State-Unallocated (`₹21,282.08 Cr`, `22.92%`) and District-Unclassified (`₹44,618.48 Cr`, `48.05%`) entries are preserved explicitly so zero rupees drop. State-level RBI fiscal figures are never duplicated onto district rows.

> **Mandatory Accounting Caveat:** MCA Section 135 records self-reported corporate CSR disbursements—historically skewed toward visible hardware, school buildings, scholarships, and infrastructure assets—rather than independently audited counterfactual learning outcomes.

## Dataset Manifest

| File | Scope & Analytical Focus |
| :--- | :--- |
| `1B3_01_csr_national_sector_and_psu_evolution_2014_25.csv` | 11-year nominal & constant `2011–12 ₹ Cr` evolution of Education, Vocational Skills, Special Education, Learning Cluster, and All-Sector CSR; PSU vs. Non-PSU split; and Pan-India / district-unallocated disclosure trends (`2014–25`). |
| `1B3_02_csr_vs_state_treasuries_31state_scale_audit.csv` | 31 RBI States/UTs + Zone/Typology comparison of annual & 5-wave audited actual CSR against State Capital Outlay (`MH 4202`), State Revenue (`MH 2202`), and strict `C1–12` real per-student spending (`2024–25 RE` flagged explicitly). |
| `1B3_03_csr_hq_misallocation_vs_need_and_adp_districts.csv` | Corporate-HQ concentration (Top-5 / Top-10 states vs. Youthful EAG), 112 ADP vs. Non-ADP peers, Q1–Q4 consolidation quadrants, 4-Agency failing & excluded districts, Bottom-100 deprived districts, CWSN vs. Special Education parity, and district deprivation Spearman rank correlation tests. |
| `1B3_04_csr_state_district_dashboard_summary.csv` | Flat, BI-ready National / Zone / Typology / State / 612-District summary table (`661` rows; strict ecological boundary with `NULL` state RBI columns on all district rows). |
