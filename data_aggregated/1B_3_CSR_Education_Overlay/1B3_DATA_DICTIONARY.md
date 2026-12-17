# Data Dictionary — MCA Section 135 Corporate Social Responsibility (CSR) Education Overlay (FY 2014–15 to 2024–25)

**Datasets Documented:** `4` CSV files | **Columns Documented:** `98` | **Currency & Deflation Standard:** `₹ Crores` (Constant `2011–12` via MoSPI Spliced GDP Deflator) | **K–12 Denominator Standard:** Strict Classes 1–12 (`C1–12`)

> **Mandatory Accounting Caveat:** MCA Section 135 records self-reported corporate CSR disbursements (historically skewed toward visible hardware, buildings, scholarships, and infrastructure assets) rather than independently audited counterfactual learning outcomes. Geographic shares also reflect substantial unallocated reporting (Pan-India state entries and district-unclassified entries), which are preserved explicitly so zero rupees drop.

## `1B3_01_csr_national_sector_and_psu_evolution_2014_25.csv` (15 rows × 29 columns)

| Column | Plain-English Name | Type | Unit | Nulls | Blank-Cell Note |
| :--- | :--- | :--- | :--- | :---: | :--- |
| `row_type` | Row Type | `object` | Categorical / Label | 0 | No blank cells (100% populated across all rows). |
| `academic_year` | Academic Year | `object` | Categorical / Label | 0 | No blank cells (100% populated across all rows). |
| `era` | Era | `object` | Categorical / Label | 0 | No blank cells (100% populated across all rows). |
| `gdp_deflator_2011base` | GDP Deflator Constant 2011-12 Base | `float64` | Ratio / Index | 4 | 4 blank cells (26.7%) due to multi-section layout or uncollected wave scope (never treat as zero). |
| `all_csr_companies_count` | All Corporate Social Responsibility (MCA Section 135) Companies Count | `float64` | Count | 4 | 4 blank cells (26.7%) due to multi-section layout or uncollected wave scope (never treat as zero). |
| `learning_cluster_companies_count` | Learning Cluster Companies Count | `float64` | Count | 4 | 4 blank cells (26.7%) due to multi-section layout or uncollected wave scope (never treat as zero). |
| `nominal_education_csr_cr` | Nominal Education Corporate Social Responsibility (MCA Section 135) Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `nominal_vocational_csr_cr` | Nominal Vocational Corporate Social Responsibility (MCA Section 135) Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `nominal_special_ed_csr_cr` | Nominal Special Education Corporate Social Responsibility (MCA Section 135) Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `nominal_learning_cluster_csr_cr` | Nominal Learning Cluster Corporate Social Responsibility (MCA Section 135) Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `nominal_all_sectors_csr_cr` | Nominal All Sectors Corporate Social Responsibility (MCA Section 135) Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `real_education_csr_2011base_cr` | Real Education Corporate Social Responsibility (MCA Section 135) Constant 2011-12 Base Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `real_vocational_csr_2011base_cr` | Real Vocational Corporate Social Responsibility (MCA Section 135) Constant 2011-12 Base Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `real_special_ed_csr_2011base_cr` | Real Special Education Corporate Social Responsibility (MCA Section 135) Constant 2011-12 Base Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `real_learning_cluster_csr_2011base_cr` | Real Learning Cluster Corporate Social Responsibility (MCA Section 135) Constant 2011-12 Base Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `real_all_sectors_csr_2011base_cr` | Real All Sectors Corporate Social Responsibility (MCA Section 135) Constant 2011-12 Base Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `education_share_of_all_csr_pct` | Education Share Of All Corporate Social Responsibility (MCA Section 135) Percentage (%) | `float64` | Percent (%) | 0 | No blank cells (100% populated across all rows). |
| `learning_cluster_share_of_all_csr_pct` | Learning Cluster Share Of All Corporate Social Responsibility (MCA Section 135) Percentage (%) | `float64` | Percent (%) | 0 | No blank cells (100% populated across all rows). |
| `vocational_share_of_lc_pct` | Vocational Share Of Learning Cluster (Ed+Voc+SpEd) Percentage (%) | `float64` | Percent (%) | 0 | No blank cells (100% populated across all rows). |
| `special_ed_share_of_lc_pct` | Special Education Share Of Learning Cluster (Ed+Voc+SpEd) Percentage (%) | `float64` | Percent (%) | 0 | No blank cells (100% populated across all rows). |
| `all_csr_psu_cr` | All Corporate Social Responsibility (MCA Section 135) Public Sector Undertaking (PSU) Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `all_csr_non_psu_cr` | All Corporate Social Responsibility (MCA Section 135) Non Public Sector Undertaking (PSU) Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `all_csr_psu_share_pct` | All Corporate Social Responsibility (MCA Section 135) Public Sector Undertaking (PSU) Share Percentage (%) | `float64` | Percent (%) | 0 | No blank cells (100% populated across all rows). |
| `lc_psu_cr` | Learning Cluster (Ed+Voc+SpEd) Public Sector Undertaking (PSU) Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `lc_non_psu_cr` | Learning Cluster (Ed+Voc+SpEd) Non Public Sector Undertaking (PSU) Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `lc_psu_share_pct` | Learning Cluster (Ed+Voc+SpEd) Public Sector Undertaking (PSU) Share Percentage (%) | `float64` | Percent (%) | 0 | No blank cells (100% populated across all rows). |
| `all_csr_state_unallocated_share_pct` | All Corporate Social Responsibility (MCA Section 135) State Geographically Unallocated Share Percentage (%) | `float64` | Percent (%) | 0 | No blank cells (100% populated across all rows). |
| `lc_state_unallocated_share_pct` | Learning Cluster (Ed+Voc+SpEd) State Geographically Unallocated Share Percentage (%) | `float64` | Percent (%) | 0 | No blank cells (100% populated across all rows). |
| `lc_district_unallocated_share_pct` | Learning Cluster (Ed+Voc+SpEd) District Geographically Unallocated Share Percentage (%) | `float64` | Percent (%) | 0 | No blank cells (100% populated across all rows). |

## `1B3_02_csr_vs_state_treasuries_31state_scale_audit.csv` (294 rows × 29 columns)

| Column | Plain-English Name | Type | Unit | Nulls | Blank-Cell Note |
| :--- | :--- | :--- | :--- | :---: | :--- |
| `section` | Section | `object` | Categorical / Label | 0 | No blank cells (100% populated across all rows). |
| `geo_level` | Geographic Level | `object` | Categorical / Label | 0 | No blank cells (100% populated across all rows). |
| `geo_name` | Geographic Name | `object` | Categorical / Label | 0 | No blank cells (100% populated across all rows). |
| `zone` | Zone | `object` | Categorical / Label | 0 | No blank cells (100% populated across all rows). |
| `demographic_group` | Demographic Group | `object` | Categorical / Label | 0 | No blank cells (100% populated across all rows). |
| `academic_year` | Academic Year | `object` | Categorical / Label | 0 | No blank cells (100% populated across all rows). |
| `rbi_data_basis` | RBI State Finances Data Basis | `object` | Categorical / Label | 0 | No blank cells (100% populated across all rows). |
| `state_revenue_ed_cr` | State Revenue Education Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `state_capital_ed_cr` | State Capital Education Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `nominal_total_state_ed_cr` | Nominal Total State Education Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `real_rev_2202_cr` | Real Revenue Expenditure Major Head 2202 Revenue Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `real_cap_4202_cr` | Real Capital Outlay Major Head 4202 Capital Outlay Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `real_total_state_ed_cr` | Real Total State Education Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `nominal_csr_ed_cr` | Nominal Corporate Social Responsibility (MCA Section 135) Education Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `nominal_csr_lc_cr` | Nominal Corporate Social Responsibility (MCA Section 135) Learning Cluster (Ed+Voc+SpEd) Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `real_csr_ed_cr` | Real Corporate Social Responsibility (MCA Section 135) Education Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `real_csr_lc_cr` | Real Corporate Social Responsibility (MCA Section 135) Learning Cluster (Ed+Voc+SpEd) Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `govt_plus_aided_enr` | Government Plus Aided Enrolment | `float64` | Count | 84 | 84 blank cells (28.6%) because metric applies only to its corresponding geographic grain or multi-section audit block (never treat as zero). |
| `all_recog_enr` | All Recognized Enrolment | `float64` | Count | 84 | 84 blank cells (28.6%) because metric applies only to its corresponding geographic grain or multi-section audit block (never treat as zero). |
| `state_capex_share_pct` | State Capital Outlay Share Percentage (%) | `float64` | Percent (%) | 0 | No blank cells (100% populated across all rows). |
| `csr_ed_pct_of_4202_capex` | Corporate Social Responsibility (MCA Section 135) Education Percentage (%) Of Major Head 4202 Capital Outlay Capital Outlay | `float64` | Numeric | 1 | 1 blank cells (0.3%) by design: RBI state fiscal data is never broadcast onto District rows, Pan-India unallocated rows, or the 5 non-legislature UTs and Ladakh (never treat as zero). |
| `csr_lc_pct_of_4202_capex` | Corporate Social Responsibility (MCA Section 135) Learning Cluster (Ed+Voc+SpEd) Percentage (%) Of Major Head 4202 Capital Outlay Capital Outlay | `float64` | Numeric | 1 | 1 blank cells (0.3%) by design: RBI state fiscal data is never broadcast onto District rows, Pan-India unallocated rows, or the 5 non-legislature UTs and Ladakh (never treat as zero). |
| `csr_ed_pct_of_2202_rev` | Corporate Social Responsibility (MCA Section 135) Education Percentage (%) Of Major Head 2202 Revenue Revenue Expenditure | `float64` | Numeric | 0 | No blank cells (100% populated across all rows). |
| `csr_ed_pct_of_total_state_ed` | Corporate Social Responsibility (MCA Section 135) Education Percentage (%) Of Total State Education | `float64` | Numeric | 0 | No blank cells (100% populated across all rows). |
| `csr_lc_pct_of_total_state_ed` | Corporate Social Responsibility (MCA Section 135) Learning Cluster (Ed+Voc+SpEd) Percentage (%) Of Total State Education | `float64` | Numeric | 0 | No blank cells (100% populated across all rows). |
| `real_csr_ed_per_govt_aided_rs` | Real Corporate Social Responsibility (MCA Section 135) Education Per Government Aided Rupees (₹) | `float64` | ₹ (Rupees) | 84 | 84 blank cells (28.6%) because metric applies only to its corresponding geographic grain or multi-section audit block (never treat as zero). |
| `real_csr_lc_per_govt_aided_rs` | Real Corporate Social Responsibility (MCA Section 135) Learning Cluster (Ed+Voc+SpEd) Per Government Aided Rupees (₹) | `float64` | ₹ (Rupees) | 84 | 84 blank cells (28.6%) because metric applies only to its corresponding geographic grain or multi-section audit block (never treat as zero). |
| `real_rev_2202_per_govt_aided_rs` | Real Revenue Expenditure Major Head 2202 Revenue Per Government Aided Rupees (₹) | `float64` | ₹ (Rupees) | 84 | 84 blank cells (28.6%) by design: RBI state fiscal data is never broadcast onto District rows, Pan-India unallocated rows, or the 5 non-legislature UTs and Ladakh (never treat as zero). |
| `real_cap_4202_per_govt_aided_rs` | Real Capital Outlay Major Head 4202 Capital Outlay Per Government Aided Rupees (₹) | `float64` | ₹ (Rupees) | 84 | 84 blank cells (28.6%) by design: RBI state fiscal data is never broadcast onto District rows, Pan-India unallocated rows, or the 5 non-legislature UTs and Ladakh (never treat as zero). |

## `1B3_03_csr_hq_misallocation_vs_need_and_adp_districts.csv` (59 rows × 19 columns)

| Column | Plain-English Name | Type | Unit | Nulls | Blank-Cell Note |
| :--- | :--- | :--- | :--- | :---: | :--- |
| `section` | Section | `object` | Categorical / Label | 0 | No blank cells (100% populated across all rows). |
| `slice_group` | Slice Group | `object` | Categorical / Label | 0 | No blank cells (100% populated across all rows). |
| `entity_count` | Entity Count | `int64` | Count | 0 | No blank cells (100% populated across all rows). |
| `csr_ed_11yr_cr` | Corporate Social Responsibility (MCA Section 135) Education 11-Year Cumulative (FY 2014-25) Crores (₹) | `float64` | ₹ Crores | 4 | 4 blank cells (6.8%) due to multi-section layout or uncollected wave scope (never treat as zero). |
| `csr_voc_11yr_cr` | Corporate Social Responsibility (MCA Section 135) Vocational Skills 11-Year Cumulative (FY 2014-25) Crores (₹) | `float64` | ₹ Crores | 4 | 4 blank cells (6.8%) due to multi-section layout or uncollected wave scope (never treat as zero). |
| `csr_sped_11yr_cr` | Corporate Social Responsibility (MCA Section 135) Special Education 11-Year Cumulative (FY 2014-25) Crores (₹) | `float64` | ₹ Crores | 4 | 4 blank cells (6.8%) due to multi-section layout or uncollected wave scope (never treat as zero). |
| `csr_lc_11yr_cr` | Corporate Social Responsibility (MCA Section 135) Learning Cluster (Ed+Voc+SpEd) 11-Year Cumulative (FY 2014-25) Crores (₹) | `float64` | ₹ Crores | 4 | 4 blank cells (6.8%) due to multi-section layout or uncollected wave scope (never treat as zero). |
| `csr_lc_fy2425_cr` | Corporate Social Responsibility (MCA Section 135) Learning Cluster (Ed+Voc+SpEd) FY 2024-25 Crores (₹) | `float64` | ₹ Crores | 4 | 4 blank cells (6.8%) due to multi-section layout or uncollected wave scope (never treat as zero). |
| `share_of_national_lc_pct` | Share Of National Learning Cluster (Ed+Voc+SpEd) Percentage (%) | `float64` | Percent (%) | 4 | 4 blank cells (6.8%) due to multi-section layout or uncollected wave scope (never treat as zero). |
| `share_of_allocated_lc_pct` | Share Of Allocated Learning Cluster (Ed+Voc+SpEd) Percentage (%) | `float64` | Percent (%) | 5 | 5 blank cells (8.5%) due to multi-section layout or uncollected wave scope (never treat as zero). |
| `total_enr_c1_12_2025_26` | Total Enrolment Class 1 Class 12 2025 26 | `float64` | Count | 9 | 9 blank cells (15.3%) because metric applies only to its corresponding geographic grain or multi-section audit block (never treat as zero). |
| `share_of_c1_12_enr_pct` | Share Of Class 1 Class 12 Enrolment Percentage (%) | `float64` | Percent (%) | 9 | 9 blank cells (15.3%) because metric applies only to its corresponding geographic grain or multi-section audit block (never treat as zero). |
| `csr_to_enr_equity_ratio` | Corporate Social Responsibility (MCA Section 135) To Enrolment Equity Ratio | `float64` | Ratio / Index | 9 | 9 blank cells (15.3%) because metric applies only to its corresponding geographic grain or multi-section audit block (never treat as zero). |
| `csr_lc_11yr_per_c1_12_rs` | Corporate Social Responsibility (MCA Section 135) Learning Cluster (Ed+Voc+SpEd) 11-Year Cumulative (FY 2014-25) Per Class 1 Class 12 Rupees (₹) | `float64` | ₹ (Rupees) | 9 | 9 blank cells (15.3%) due to multi-section layout or uncollected wave scope (never treat as zero). |
| `csr_lc_11yr_per_govt_rs` | Corporate Social Responsibility (MCA Section 135) Learning Cluster (Ed+Voc+SpEd) 11-Year Cumulative (FY 2014-25) Per Government Rupees (₹) | `float64` | ₹ (Rupees) | 16 | 16 blank cells (27.1%) because metric applies only to its corresponding geographic grain or multi-section audit block (never treat as zero). |
| `cwsn_enr_2025_26` | Children With Special Needs (CWSN) Enrolment 2025 26 | `float64` | Count | 16 | 16 blank cells (27.1%) because metric applies only to its corresponding geographic grain or multi-section audit block (never treat as zero). |
| `csr_sped_11yr_per_cwsn_rs` | Corporate Social Responsibility (MCA Section 135) Special Education 11-Year Cumulative (FY 2014-25) Per Children With Special Needs (CWSN) Rupees (₹) | `float64` | ₹ (Rupees) | 16 | 16 blank cells (27.1%) because metric applies only to its corresponding geographic grain or multi-section audit block (never treat as zero). |
| `spearman_rho` | Spearman Spearman Rank Correlation | `float64` | Correlation Coefficient (-1 to +1) | 55 | 55 blank cells (93.2%) because metric applies only to its corresponding geographic grain or multi-section audit block (never treat as zero). |
| `spearman_p` | Spearman p-Value | `float64` | Statistical p-Value (0 to 1) | 55 | 55 blank cells (93.2%) because metric applies only to its corresponding geographic grain or multi-section audit block (never treat as zero). |

## `1B3_04_csr_state_district_dashboard_summary.csv` (661 rows × 21 columns)

| Column | Plain-English Name | Type | Unit | Nulls | Blank-Cell Note |
| :--- | :--- | :--- | :--- | :---: | :--- |
| `geo_level` | Geographic Level | `object` | Categorical / Label | 0 | No blank cells (100% populated across all rows). |
| `geo_name` | Geographic Name | `object` | Categorical / Label | 0 | No blank cells (100% populated across all rows). |
| `state_name` | State Name | `object` | Categorical / Label | 0 | No blank cells (100% populated across all rows). |
| `zone` | Zone | `object` | Categorical / Label | 0 | No blank cells (100% populated across all rows). |
| `demographic_group` | Demographic Group | `object` | Categorical / Label | 0 | No blank cells (100% populated across all rows). |
| `is_adp_112` | Is Aspirational Districts Programme (112 ADP) 112 | `float64` | Binary Flag (0 or 1) | 49 | 49 blank cells (7.4%) because metric applies only to its corresponding geographic grain or multi-section audit block (never treat as zero). |
| `consolidation_quadrant` | Consolidation Quadrant | `object` | Categorical / Label | 0 | No blank cells (100% populated across all rows). |
| `is_bottom100_deprived` | Is Bottom-100 Deprived Districts Deprived | `float64` | Binary Flag (0 or 1) | 49 | 49 blank cells (7.4%) because metric applies only to its corresponding geographic grain or multi-section audit block (never treat as zero). |
| `four_agency_fail_count` | Four Agency Fail Count | `float64` | Count | 49 | 49 blank cells (7.4%) because metric applies only to its corresponding geographic grain or multi-section audit block (never treat as zero). |
| `csr_ed_11yr_cr` | Corporate Social Responsibility (MCA Section 135) Education 11-Year Cumulative (FY 2014-25) Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `csr_voc_11yr_cr` | Corporate Social Responsibility (MCA Section 135) Vocational Skills 11-Year Cumulative (FY 2014-25) Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `csr_sped_11yr_cr` | Corporate Social Responsibility (MCA Section 135) Special Education 11-Year Cumulative (FY 2014-25) Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `csr_lc_11yr_cr` | Corporate Social Responsibility (MCA Section 135) Learning Cluster (Ed+Voc+SpEd) 11-Year Cumulative (FY 2014-25) Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `csr_lc_real_11yr_cr` | Corporate Social Responsibility (MCA Section 135) Learning Cluster (Ed+Voc+SpEd) Real 11-Year Cumulative (FY 2014-25) Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `csr_lc_fy2324_cr` | Corporate Social Responsibility (MCA Section 135) Learning Cluster (Ed+Voc+SpEd) FY 2023-24 Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `csr_lc_fy2425_cr` | Corporate Social Responsibility (MCA Section 135) Learning Cluster (Ed+Voc+SpEd) FY 2024-25 Crores (₹) | `float64` | ₹ Crores | 0 | No blank cells (100% populated across all rows). |
| `total_enr_c1_12_2025_26` | Total Enrolment Class 1 Class 12 2025 26 | `float64` | Count | 1 | 1 blank cells (0.2%) because metric applies only to its corresponding geographic grain or multi-section audit block (never treat as zero). |
| `csr_lc_11yr_per_c1_12_rs` | Corporate Social Responsibility (MCA Section 135) Learning Cluster (Ed+Voc+SpEd) 11-Year Cumulative (FY 2014-25) Per Class 1 Class 12 Rupees (₹) | `float64` | ₹ (Rupees) | 1 | 1 blank cells (0.2%) due to multi-section layout or uncollected wave scope (never treat as zero). |
| `rbi_2023_24_cap_4202_actual_cr` | RBI State Finances 2023 24 Capital Outlay Major Head 4202 Capital Outlay Actual Crores (₹) | `float64` | ₹ Crores | 619 | 619 blank cells (93.6%) by design: RBI state fiscal data is never broadcast onto District rows, Pan-India unallocated rows, or the 5 non-legislature UTs and Ladakh (never treat as zero). |
| `rbi_2023_24_rev_2202_actual_cr` | RBI State Finances 2023 24 Revenue Expenditure Major Head 2202 Revenue Actual Crores (₹) | `float64` | ₹ Crores | 619 | 619 blank cells (93.6%) by design: RBI state fiscal data is never broadcast onto District rows, Pan-India unallocated rows, or the 5 non-legislature UTs and Ladakh (never treat as zero). |
| `csr_lc_fy2324_pct_of_4202_capex` | Corporate Social Responsibility (MCA Section 135) Learning Cluster (Ed+Voc+SpEd) FY 2023-24 Percentage (%) Of Major Head 4202 Capital Outlay Capital Outlay | `float64` | Numeric | 619 | 619 blank cells (93.6%) by design: RBI state fiscal data is never broadcast onto District rows, Pan-India unallocated rows, or the 5 non-legislature UTs and Ladakh (never treat as zero). |
