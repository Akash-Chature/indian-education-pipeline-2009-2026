# Data Dictionary — UDISE+ & Official NIEPA DISE School Supply (2009–2026)

**Files Documented:** `23` CSVs | **Total Columns Documented:** `813`

## `1A2_aspirational_districts_112_did_audit.csv` (28 rows x 29 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `state_name` | `object` | 0 | No blank cells (100% populated across all rows). |
| `period` | `object` | 0 | No blank cells (100% populated across all rows). |
| `govt_schools_adp_pct_chg` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `govt_schools_nonadp_pct_chg` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `DiD_govt_schools_pp` | `float64` | 0 | No blank cells (100% populated). Negative = improvement for deficit metrics (single_tch, rte_ptr_viol, pri_to_sec); Positive = improvement for facility/transition metrics |
| `pvt_unaided_schools_adp_pct_chg` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `pvt_unaided_schools_nonadp_pct_chg` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `DiD_pvt_unaided_schools_pp` | `float64` | 0 | No blank cells (100% populated). Negative = improvement for deficit metrics (single_tch, rte_ptr_viol, pri_to_sec); Positive = improvement for facility/transition metrics |
| `single_tch_pct_adp_25` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `single_tch_pct_nonadp_25` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `DiD_single_tch_pct` | `float64` | 0 | No blank cells (100% populated). Negative = improvement for deficit metrics (single_tch, rte_ptr_viol, pri_to_sec); Positive = improvement for facility/transition metrics |
| `rte_ptr_viol_pct_adp_25` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `rte_ptr_viol_pct_nonadp_25` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `DiD_rte_ptr_viol_pct` | `float64` | 0 | No blank cells (100% populated). Negative = improvement for deficit metrics (single_tch, rte_ptr_viol, pri_to_sec); Positive = improvement for facility/transition metrics |
| `func_gt_pct_adp_25` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `func_gt_pct_nonadp_25` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `DiD_func_gt_pct` | `float64` | 0 | No blank cells (100% populated). Negative = improvement for deficit metrics (single_tch, rte_ptr_viol, pri_to_sec); Positive = improvement for facility/transition metrics |
| `internet_pct_adp_25` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `internet_pct_nonadp_25` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `DiD_internet_pct` | `float64` | 0 | No blank cells (100% populated). Negative = improvement for deficit metrics (single_tch, rte_ptr_viol, pri_to_sec); Positive = improvement for facility/transition metrics |
| `computers_pct_adp_25` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `computers_pct_nonadp_25` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `DiD_computers_pct` | `float64` | 0 | No blank cells (100% populated). Negative = improvement for deficit metrics (single_tch, rte_ptr_viol, pri_to_sec); Positive = improvement for facility/transition metrics |
| `pri_to_sec_ratio_adp_25` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `pri_to_sec_ratio_nonadp_25` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `DiD_pri_to_sec_ratio` | `float64` | 0 | No blank cells (100% populated). Negative = improvement for deficit metrics (single_tch, rte_ptr_viol, pri_to_sec); Positive = improvement for facility/transition metrics |
| `c8_to_c9_trans_pct_adp_25` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `c8_to_c9_trans_pct_nonadp_25` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `DiD_c8_to_c9_trans_pct` | `float64` | 0 | No blank cells (100% populated). Negative = improvement for deficit metrics (single_tch, rte_ptr_viol, pri_to_sec); Positive = improvement for facility/transition metrics |

## `1A2_board_medium_and_streams_stratification.csv` (34 rows x 24 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `section` | `object` | 0 | No blank cells (100% populated across all rows). |
| `wave` | `object` | 0 | No blank cells (100% populated). Unverified legacy 2009-10 & 2011-12 rows purged from all analytical tables |
| `era` | `object` | 0 | No blank cells (100% populated across all rows). |
| `board_tier` | `object` | 0 | No blank cells (100% populated). Applies strictly to schools with highclass >= 9 |
| `sec_hsec_schools` | `int64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `median_ptr` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `computers_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `internet_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `smart_class_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `science_lab_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (13 of 34 rows [38.2%] are intentionally blank). |
| `ramp_handrail_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `cctv_2025_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (27 of 34 rows [79.4%] are intentionally blank). |
| `fire_safety_2025_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (27 of 34 rows [79.4%] are intentionally blank). |
| `cyber_safety_2025_pct` | `float64` | 0 | PORTAL SCOPE CAVEAT: Populated exclusively for Government & Aided schools (52.1% State Government, 82.4% Central Government, 41.8% Aided); coded 0 for all 136,945 Private Unaided schools. Board tiers therefore reflect Government/Aided share within each board. (27 of 34 rows [79.4%] are intentionally blank). |
| `total_enr_c1_12` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `pct_general` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `pct_obc` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `pct_sc` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `pct_st` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `pct_muslim` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `pct_cwsn` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `pct_female` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `pct_rural_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `pct_english_medium_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |

## `1A2_cohort_survival_and_transition_funnel.csv` (49 rows x 226 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `wave` | `object` | 0 | No blank cells (100% populated). Unverified legacy 2009-10 & 2011-12 rows purged from all analytical tables |
| `era` | `object` | 0 | No blank cells (100% populated across all rows). |
| `cpp_b` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `cpp_g` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `sc_cpp_b` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `sc_cpp_g` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `st_cpp_b` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `st_cpp_g` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `obc_cpp_b` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `obc_cpp_g` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_cpp_b` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_cpp_g` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `cwsn_cpp_b` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `cwsn_cpp_g` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `c1_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c1_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c1_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c1_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c1_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c1_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c1_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c1_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `muslim_c1_b` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_c1_g` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `cwsn_c1_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `cwsn_c1_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c2_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c2_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c2_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c2_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c2_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c2_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c2_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c2_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `muslim_c2_b` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_c2_g` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `cwsn_c2_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `cwsn_c2_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c3_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c3_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c3_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c3_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c3_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c3_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c3_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c3_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `muslim_c3_b` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_c3_g` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `cwsn_c3_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `cwsn_c3_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c4_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c4_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c4_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c4_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c4_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c4_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c4_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c4_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `muslim_c4_b` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_c4_g` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `cwsn_c4_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `cwsn_c4_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c5_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c5_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c5_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c5_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c5_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c5_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c5_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c5_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `muslim_c5_b` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_c5_g` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `cwsn_c5_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `cwsn_c5_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c6_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c6_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c6_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c6_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c6_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c6_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c6_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c6_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `muslim_c6_b` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_c6_g` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `cwsn_c6_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `cwsn_c6_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c7_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c7_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c7_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c7_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c7_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c7_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c7_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c7_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `muslim_c7_b` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_c7_g` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `cwsn_c7_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `cwsn_c7_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c8_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c8_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c8_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c8_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c8_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c8_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c8_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c8_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `muslim_c8_b` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_c8_g` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `cwsn_c8_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `cwsn_c8_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c9_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c9_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c9_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c9_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c9_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c9_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c9_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c9_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `muslim_c9_b` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_c9_g` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `cwsn_c9_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `cwsn_c9_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c10_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c10_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c10_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c10_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c10_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c10_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c10_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c10_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `muslim_c10_b` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_c10_g` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `cwsn_c10_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `cwsn_c10_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c11_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c11_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c11_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c11_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c11_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c11_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c11_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c11_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `muslim_c11_b` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_c11_g` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `cwsn_c11_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `cwsn_c11_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c12_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `c12_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c12_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c12_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c12_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c12_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c12_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c12_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `muslim_c12_b` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_c12_g` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `cwsn_c12_b` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `cwsn_c12_g` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `demographic_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `rural_urban` | `object` | 0 | No blank cells (100% populated across all rows). |
| `all_c1` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `all_c5` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `all_c6` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `all_c8` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `all_c9` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `all_c10` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `all_c11` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `all_c12` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `all_trans_5_to_6_pct` | `float64` | 0 | No blank cells (100% populated). Validly exceeds 100% in urban areas (rural-to-urban migration into secondary schools) or small UT denominators |
| `all_trans_8_to_9_pct` | `float64` | 0 | No blank cells (100% populated). Validly exceeds 100% in urban areas (rural-to-urban migration into secondary schools) or small UT denominators |
| `all_trans_10_to_11_pct` | `float64` | 0 | No blank cells (100% populated). Validly exceeds 100% in urban areas (rural-to-urban migration into secondary schools) or small UT denominators |
| `sc_c1` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c5` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c6` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c8` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c9` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c10` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c11` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_c12` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `sc_trans_5_to_6_pct` | `float64` | 0 | No blank cells (100% populated). Validly exceeds 100% in urban areas (rural-to-urban migration into secondary schools) or small UT denominators |
| `sc_trans_8_to_9_pct` | `float64` | 0 | No blank cells (100% populated). Validly exceeds 100% in urban areas (rural-to-urban migration into secondary schools) or small UT denominators |
| `sc_trans_10_to_11_pct` | `float64` | 0 | No blank cells (100% populated). Validly exceeds 100% in urban areas (rural-to-urban migration into secondary schools) or small UT denominators |
| `st_c1` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c5` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c6` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c8` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c9` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c10` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c11` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_c12` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `st_trans_5_to_6_pct` | `float64` | 0 | No blank cells (100% populated). Validly exceeds 100% in urban areas (rural-to-urban migration into secondary schools) or small UT denominators |
| `st_trans_8_to_9_pct` | `float64` | 0 | No blank cells (100% populated). Validly exceeds 100% in urban areas (rural-to-urban migration into secondary schools) or small UT denominators |
| `st_trans_10_to_11_pct` | `float64` | 0 | No blank cells (100% populated). Validly exceeds 100% in urban areas (rural-to-urban migration into secondary schools) or small UT denominators |
| `obc_c1` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c5` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c6` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c8` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c9` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c10` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c11` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_c12` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `obc_trans_5_to_6_pct` | `float64` | 0 | No blank cells (100% populated). Validly exceeds 100% in urban areas (rural-to-urban migration into secondary schools) or small UT denominators |
| `obc_trans_8_to_9_pct` | `float64` | 0 | No blank cells (100% populated). Validly exceeds 100% in urban areas (rural-to-urban migration into secondary schools) or small UT denominators |
| `obc_trans_10_to_11_pct` | `float64` | 0 | No blank cells (100% populated). Validly exceeds 100% in urban areas (rural-to-urban migration into secondary schools) or small UT denominators |
| `muslim_c1` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_c5` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_c6` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_c8` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_c9` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_c10` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_c11` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_c12` | `float64` | 0 | Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 (9 of 49 rows [18.4%] are intentionally blank). |
| `muslim_trans_5_to_6_pct` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (9/49 rows blank). Validly exceeds 100% in urban areas (rural-to-urban migration into secondary schools) or small UT denominators |
| `muslim_trans_8_to_9_pct` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (9/49 rows blank). Validly exceeds 100% in urban areas (rural-to-urban migration into secondary schools) or small UT denominators |
| `muslim_trans_10_to_11_pct` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (9/49 rows blank). Validly exceeds 100% in urban areas (rural-to-urban migration into secondary schools) or small UT denominators |
| `cwsn_c1` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `cwsn_c5` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `cwsn_c6` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `cwsn_c8` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `cwsn_c9` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `cwsn_c10` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `cwsn_c11` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `cwsn_c12` | `float64` | 0 | No blank cells (100% populated). Pre-Primary (cpp) availability expands post-2021-22 under NEP 2020 |
| `cwsn_trans_5_to_6_pct` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (8/49 rows blank). Validly exceeds 100% in urban areas (rural-to-urban migration into secondary schools) or small UT denominators |
| `cwsn_trans_8_to_9_pct` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (9/49 rows blank). Validly exceeds 100% in urban areas (rural-to-urban migration into secondary schools) or small UT denominators |
| `cwsn_trans_10_to_11_pct` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (8/49 rows blank). Validly exceeds 100% in urban areas (rural-to-urban migration into secondary schools) or small UT denominators |

## `1A2_cwsn_full_parity_audit.csv` (2,426 rows x 41 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `wave` | `object` | 0 | No blank cells (100% populated). Unverified legacy 2009-10 & 2011-12 rows purged from all analytical tables |
| `era` | `object` | 0 | No blank cells (100% populated across all rows). |
| `state_name` | `object` | 0 | No blank cells (100% populated across all rows). |
| `zone` | `object` | 0 | No blank cells (100% populated across all rows). |
| `demographic_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `rural_urban` | `object` | 0 | No blank cells (100% populated across all rows). |
| `mgmt_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `cwsn_school_cohort` | `object` | 0 | No blank cells (100% populated across all rows). |
| `schools` | `int64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `tot_boys` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `tot_girls` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `cwsn_boys` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `cwsn_girls` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `cwsn_pri_b` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `cwsn_pri_g` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `tot_pri` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `cwsn_upr_b` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `cwsn_upr_g` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `tot_upr` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `cwsn_sec_b` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `cwsn_sec_g` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `tot_sec` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `cwsn_hsec_b` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `cwsn_hsec_g` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `tot_hsec` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `sch_with_ramp` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `sch_with_ramp_handrail` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (495/2,426 rows blank). |
| `sch_with_cwsn_toilet` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (495/2,426 rows blank). |
| `sch_with_spl_ed_dedicated` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (987/2,426 rows blank). |
| `sch_with_spl_ed_any` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (987/2,426 rows blank). |
| `sch_with_cwsn_trained_tch` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (495/2,426 rows blank). |
| `tot_enr` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `cwsn_tot` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `cwsn_share_of_enr_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (2 of 2,426 rows [0.1%] are intentionally blank). |
| `cwsn_female_share_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (1,230 of 2,426 rows [50.7%] are intentionally blank). |
| `ramp_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `ramp_handrail_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (495 of 2,426 rows [20.4%] are intentionally blank). |
| `cwsn_toilet_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (495 of 2,426 rows [20.4%] are intentionally blank). |
| `spl_ed_dedicated_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (987 of 2,426 rows [40.7%] are intentionally blank). |
| `spl_ed_any_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (987 of 2,426 rows [40.7%] are intentionally blank). |
| `cwsn_trained_tch_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (495 of 2,426 rows [20.4%] are intentionally blank). |

## `1A2_district_deprivation_bottom100.csv` (100 rows x 14 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `deprivation_rank` | `int64` | 0 | No blank cells (100% populated across all rows). |
| `state_name` | `object` | 0 | No blank cells (100% populated across all rows). |
| `district_name` | `object` | 0 | No blank cells (100% populated across all rows). |
| `demographic_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `adp_flag` | `object` | 0 | No blank cells (100% populated). Used to quantify ADP targeting blind spots |
| `total_schools` | `int64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `deprivation_index_z` | `float64` | 0 | No blank cells (100% populated). deprivation_rank = 1 is most supply-deprived district in 2025-26 |
| `single_tch_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `rte_ptr_viol_pct` | `float64` | 0 | No blank cells (100% populated). Lower is better |
| `no_func_gt_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `no_internet_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `no_computers_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `pri_to_sec_ratio` | `float64` | 0 | No blank cells (100% populated). Higher values = fewer local secondary seats |
| `no_cwsn_ramp_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |

## `1A2_english_medium_flight_2018_26.csv` (198 rows x 13 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `section` | `object` | 0 | No blank cells (100% populated across all rows). |
| `wave` | `object` | 0 | No blank cells (100% populated). Unverified legacy 2009-10 & 2011-12 rows purged from all analytical tables |
| `era` | `object` | 0 | No blank cells (100% populated across all rows). |
| `demographic_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `rural_urban` | `object` | 0 | No blank cells (100% populated across all rows). |
| `mgmt_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `total_schools` | `int64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `eng_primary_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `eng_any_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `total_enr` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `eng_primary_enr` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `eng_primary_school_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `eng_primary_enr_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (1 of 198 rows [0.5%] are intentionally blank). |

## `1A2_four_era_policy_scorecard.csv` (108 rows x 21 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `rollup_type` | `object` | 0 | No blank cells (100% populated across all 2009-10 to 2025-26 waves; 2009-10 and 2011-12 reflect Official DISE Elementary Classes 1-8). |
| `group_name` | `object` | 0 | No blank cells (100% populated across all 2009-10 to 2025-26 waves; 2009-10 and 2011-12 reflect Official DISE Elementary Classes 1-8). |
| `wave` | `object` | 0 | No blank cells (100% populated across all 2009-10 to 2025-26 waves; 2009-10 and 2011-12 reflect Official DISE Elementary Classes 1-8). |
| `era` | `object` | 0 | No blank cells (100% populated across all 2009-10 to 2025-26 waves; 2009-10 and 2011-12 reflect Official DISE Elementary Classes 1-8). |
| `coverage_scope` | `object` | 0 | No blank cells (100% populated across all 2009-10 to 2025-26 waves; 2009-10 and 2011-12 reflect Official DISE Elementary Classes 1-8). |
| `govt_schools` | `float64` | 0 | No blank cells (100% populated across all 2009-10 to 2025-26 waves; 2009-10 and 2011-12 reflect Official DISE Elementary Classes 1-8). |
| `pvt_unaided_schools` | `float64` | 0 | No blank cells (100% populated across all 2009-10 to 2025-26 waves; 2009-10 and 2011-12 reflect Official DISE Elementary Classes 1-8). |
| `enr_c1_8` | `float64` | 0 | No blank cells (100% populated across all 2009-10 to 2025-26 waves; 2009-10 and 2011-12 reflect Official DISE Elementary Classes 1-8). |
| `enr_c1_12` | `float64` | 0 | Blank (NULL) where the metric was not reported in legacy 2009-12 Elementary DISE or 2018-19 public UDISE+ waves; do not treat blanks as zero. (24/96 rows blank). |
| `govt_enr_share_pct` | `float64` | 0 | No blank cells (100% populated across all 2009-10 to 2025-26 waves; 2009-10 and 2011-12 reflect Official DISE Elementary Classes 1-8). |
| `govt_killzone_le30_pct` | `float64` | 0 | Blank (NULL) where the metric was not reported in legacy 2009-12 Elementary DISE or 2018-19 public UDISE+ waves; do not treat blanks as zero. (24/96 rows blank). |
| `govt_single_teacher_pct` | `float64` | 0 | Blank (NULL) where the metric was not reported in legacy 2009-12 Elementary DISE or 2018-19 public UDISE+ waves; do not treat blanks as zero. (24/96 rows blank). |
| `elem_rte_ptr_viol_pct` | `float64` | 0 | Blank (NULL) where the metric was not reported in legacy 2009-12 Elementary DISE or 2018-19 public UDISE+ waves; do not treat blanks as zero. (24/96 rows blank). |
| `func_girls_toilet_pct` | `float64` | 0 | No blank cells (100% populated across all 2009-10 to 2025-26 waves; 2009-10 and 2011-12 reflect Official DISE Elementary Classes 1-8). |
| `electricity_pct` | `float64` | 0 | Blank (NULL) where the metric was not reported in legacy 2009-12 Elementary DISE or 2018-19 public UDISE+ waves; do not treat blanks as zero. (12/96 rows blank). |
| `internet_pct` | `float64` | 0 | Blank (NULL) where the metric was not reported in legacy 2009-12 Elementary DISE or 2018-19 public UDISE+ waves; do not treat blanks as zero. (36/96 rows blank). |
| `trans_c8_to_c9_pct` | `float64` | 0 | Blank (NULL) where the metric was not reported in legacy 2009-12 Elementary DISE or 2018-19 public UDISE+ waves; do not treat blanks as zero. (24/96 rows blank). |
| `rep_rate_c1_8_pct` | `float64` | 0 | Blank (NULL) where the metric was not reported in legacy 2009-12 Elementary DISE or 2018-19 public UDISE+ waves; do not treat blanks as zero. (12/96 rows blank). |
| `rep_rate_c5_pct` | `float64` | 0 | Blank (NULL) where the metric was not reported in legacy 2009-12 Elementary DISE or 2018-19 public UDISE+ waves; do not treat blanks as zero. (12/96 rows blank). |
| `rep_rate_c8_pct` | `float64` | 0 | Blank (NULL) where the metric was not reported in legacy 2009-12 Elementary DISE or 2018-19 public UDISE+ waves; do not treat blanks as zero. (12/96 rows blank). |
| `rep_rate_c9_10_pct` | `float64` | 0 | Blank (NULL) where the metric was not reported in legacy 2009-12 Elementary DISE or 2018-19 public UDISE+ waves; do not treat blanks as zero. (36/96 rows blank). |

## `1A2_four_era_policy_transitions.csv` (60 rows x 21 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `rollup_type` | `object` | 0 | No blank cells (100% populated across all rows). |
| `group_name` | `object` | 0 | No blank cells (100% populated across all rows). |
| `wave` | `object` | 0 | No blank cells (100% populated). Unverified legacy 2009-10 & 2011-12 rows purged from all analytical tables |
| `era` | `object` | 0 | No blank cells (100% populated across all rows). |
| `coverage_scope` | `object` | 0 | No blank cells (100% populated). Prevents mixing Classes 1–8 with Classes 1–12 |
| `delta_govt_schools` | `float64` | 0 | No blank cells (100% populated). Isolated in 1A2_four_era_policy_transitions.csv so deltas never share columns with wave headcounts |
| `delta_pvt_unaided_schools` | `float64` | 0 | No blank cells (100% populated). Isolated in 1A2_four_era_policy_transitions.csv so deltas never share columns with wave headcounts |
| `enr_c1_8_cagr_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if start/end period missing |
| `enr_c1_12_cagr_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if start/end period missing |
| `delta_govt_enr_share_pp` | `float64` | 0 | No blank cells (100% populated). Isolated in 1A2_four_era_policy_transitions.csv so deltas never share columns with wave headcounts |
| `delta_govt_killzone_le30_pp` | `float64` | 0 | No blank cells (100% populated). Isolated in 1A2_four_era_policy_transitions.csv so deltas never share columns with wave headcounts |
| `delta_govt_single_teacher_pp` | `float64` | 0 | No blank cells (100% populated). Isolated in 1A2_four_era_policy_transitions.csv so deltas never share columns with wave headcounts |
| `delta_elem_rte_ptr_viol_pp` | `float64` | 0 | No blank cells (100% populated). Isolated in 1A2_four_era_policy_transitions.csv so deltas never share columns with wave headcounts |
| `delta_func_girls_toilet_pp` | `float64` | 0 | No blank cells (100% populated). Isolated in 1A2_four_era_policy_transitions.csv so deltas never share columns with wave headcounts |
| `delta_electricity_pp` | `float64` | 0 | No blank cells (100% populated). Isolated in 1A2_four_era_policy_transitions.csv so deltas never share columns with wave headcounts |
| `delta_internet_pp` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (24/60 rows blank). Isolated in 1A2_four_era_policy_transitions.csv so deltas never share columns with wave headcounts |
| `delta_trans_c8_to_c9_pp` | `float64` | 0 | No blank cells (100% populated). Isolated in 1A2_four_era_policy_transitions.csv so deltas never share columns with wave headcounts |
| `delta_rep_rate_c1_8_pp` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (24/60 rows blank). Isolated in 1A2_four_era_policy_transitions.csv so deltas never share columns with wave headcounts |
| `delta_rep_rate_c5_pp` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (24/60 rows blank). Isolated in 1A2_four_era_policy_transitions.csv so deltas never share columns with wave headcounts |
| `delta_rep_rate_c8_pp` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (24/60 rows blank). Isolated in 1A2_four_era_policy_transitions.csv so deltas never share columns with wave headcounts |
| `delta_rep_rate_c9_10_pp` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (24/60 rows blank). Isolated in 1A2_four_era_policy_transitions.csv so deltas never share columns with wave headcounts |

## `1A2_govt_submanagement_audit.csv` (230 rows x 14 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `wave` | `object` | 0 | No blank cells (100% populated). Unverified legacy 2009-10 & 2011-12 rows purged from all analytical tables |
| `era` | `object` | 0 | No blank cells (100% populated across all rows). |
| `demographic_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `sub_management` | `object` | 0 | No blank cells (100% populated across all rows). |
| `schools` | `int64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `enr_c1_12` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `teachers` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `avg_ptr` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `single_teacher_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `zero_teacher_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `girls_toilet_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `electricity_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `st_enr_share_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `sc_enr_share_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |

## `1A2_hsec_streams_school_gatekeeping_2018_19.csv` (39 rows x 11 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `section` | `object` | 0 | No blank cells (100% populated across all rows). |
| `wave` | `object` | 0 | No blank cells (100% populated). Unverified legacy 2009-10 & 2011-12 rows purged from all analytical tables |
| `demographic_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `rural_urban` | `object` | 0 | No blank cells (100% populated across all rows). |
| `mgmt_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `hsec_schools_with_streams` | `int64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `arts_only_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `offers_science_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `offers_commerce_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `all_3_streams_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `offers_vocational_stream_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |

## `1A2_hsec_streams_student_sociology_2018_19.csv` (1,502 rows x 12 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `section` | `object` | 0 | No blank cells (100% populated across all rows). |
| `wave` | `object` | 0 | No blank cells (100% populated). Unverified legacy 2009-10 & 2011-12 rows purged from all analytical tables |
| `demographic_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `rural_urban` | `object` | 0 | No blank cells (100% populated across all rows). |
| `mgmt_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `stream` | `object` | 0 | No blank cells (100% populated across all rows). |
| `caste` | `object` | 0 | Blank (NULL) on rows belonging to other sub-sections of this multi-part table (or where the subgroup denominator is absent/masked); filter by 'section' before charting. (130/1,502 rows blank). |
| `boys_enr` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `girls_enr` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `total_enr` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `social_category` | `object` | 0 | Blank (NULL) on rows belonging to other sub-sections of this multi-part table (or where the subgroup denominator is absent/masked); filter by 'section' before charting. (130/1,502 rows blank). |
| `category_axis` | `object` | 0 | No blank cells (100% populated). CRITICAL: Never sum Core Social and Minority rows together (double-counts students) |

## `1A2_infrastructure_digital_and_safety_audit.csv` (1,509 rows x 42 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `wave` | `object` | 0 | No blank cells (100% populated). Unverified legacy 2009-10 & 2011-12 rows purged from all analytical tables |
| `era` | `object` | 0 | No blank cells (100% populated across all rows). |
| `state_name` | `object` | 0 | No blank cells (100% populated across all rows). |
| `zone` | `object` | 0 | No blank cells (100% populated across all rows). |
| `demographic_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `rural_urban` | `object` | 0 | No blank cells (100% populated across all rows). |
| `mgmt_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `schools` | `int64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `sec_hsec_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `gt_avail_cnt` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `gt_func_cnt` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (255/1,509 rows blank). 0 IEEE-754 float noise; verified waves only |
| `dw_avail_cnt` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `dw_func_cnt` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (255/1,509 rows blank). 0 IEEE-754 float noise; verified waves only |
| `elec_cnt` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `comp_cnt` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (255/1,509 rows blank). 0 IEEE-754 float noise; verified waves only |
| `inet_cnt` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (255/1,509 rows blank). 0 IEEE-754 float noise; verified waves only |
| `smart_cnt` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (255/1,509 rows blank). 0 IEEE-754 float noise; verified waves only |
| `ict_lab_cnt` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (255/1,509 rows blank). 0 IEEE-754 float noise; verified waves only |
| `sec_any_sci_lab_cnt` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (797/1,509 rows blank). 0 IEEE-754 float noise; verified waves only |
| `hsec_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `hsec_phy_lab_cnt` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (839/1,509 rows blank). 0 IEEE-754 float noise; verified waves only |
| `cctv_cnt` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (1,264/1,509 rows blank). 0 IEEE-754 float noise; verified waves only |
| `fire_cnt` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (1,264/1,509 rows blank). 0 IEEE-754 float noise; verified waves only |
| `sdmp_disaster_cnt` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (1,264/1,509 rows blank). 0 IEEE-754 float noise; verified waves only |
| `self_defense_cnt` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (1,264/1,509 rows blank). 0 IEEE-754 float noise; verified waves only |
| `struct_safety_audit_cnt` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (1,264/1,509 rows blank). 0 IEEE-754 float noise; verified waves only |
| `gt_avail_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `gt_func_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (255 of 1,509 rows [16.9%] are intentionally blank). |
| `gt_nonfunc_gap_pp` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (255/1,509 rows blank). Measures 'paper infrastructure' gap |
| `dw_avail_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `dw_func_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (255 of 1,509 rows [16.9%] are intentionally blank). |
| `dw_nonfunc_gap_pp` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (255/1,509 rows blank). Slight negative values (down to -4.56 pp) reflect raw portal entries checking functional without checking available |
| `electricity_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `computers_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (255 of 1,509 rows [16.9%] are intentionally blank). |
| `internet_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (255 of 1,509 rows [16.9%] are intentionally blank). |
| `smart_class_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (255 of 1,509 rows [16.9%] are intentionally blank). |
| `ict_lab_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (255 of 1,509 rows [16.9%] are intentionally blank). |
| `sec_sci_lab_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (797 of 1,509 rows [52.8%] are intentionally blank). |
| `cctv_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (1,264 of 1,509 rows [83.8%] are intentionally blank). |
| `fire_safety_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (1,264 of 1,509 rows [83.8%] are intentionally blank). |
| `disaster_plan_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (1,264 of 1,509 rows [83.8%] are intentionally blank). |
| `self_defense_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (1,264 of 1,509 rows [83.8%] are intentionally blank). |

## `1A2_national_state_consolidation_closures.csv` (222 rows x 58 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `wave` | `object` | 0 | No blank cells (100% populated). Unverified legacy 2009-10 & 2011-12 rows purged from all analytical tables |
| `era` | `object` | 0 | No blank cells (100% populated across all rows). |
| `wave_note` | `object` | 0 | No blank cells (100% populated). Crucial for interpreting 2021-22 -> 2023-24 enrolment drops |
| `total_schools` | `int64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `govt_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `pvt_aided_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `pvt_unaided_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `other_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rural_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `urban_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rural_govt_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rural_pvt_unaided_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `total_enr_pp_12` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `total_enr_c1_12` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `total_enr_pp` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; check sign convention in section header |
| `govt_enr` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `pvt_aided_enr` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `pvt_unaided_enr` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `other_enr` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `govt_killzone_0_enr` | `float64` | 0 | No blank cells (100% populated). Part of <=30 consolidation pool |
| `govt_killzone_1_10` | `float64` | 0 | No blank cells (100% populated). Part of <=30 consolidation pool |
| `govt_killzone_11_20` | `float64` | 0 | No blank cells (100% populated). Part of <=30 consolidation pool |
| `govt_killzone_21_30` | `float64` | 0 | No blank cells (100% populated). Part of <=30 consolidation pool |
| `schools_with_primary` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `schools_with_secondary` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `girls_only_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `boys_only_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `coed_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `govt_awc_colocated_cnt` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (37/222 rows blank). 0 IEEE-754 float noise; verified waves only |
| `govt_balvatika_cnt` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (111/222 rows blank). 0 IEEE-754 float noise; verified waves only |
| `total_teachers` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `govt_single_teacher_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `govt_zero_teacher_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `schools_with_internet` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (37/222 rows blank). 0 IEEE-754 float noise; verified waves only |
| `govt_grants_receipt_rs` | `float64` | 0 | NULL in 2021-22 (unreported in public wave; previously zero-coded, now patched to NULL) (74 of 222 rows [33.3%] are intentionally blank). |
| `govt_grants_expend_rs` | `float64` | 0 | Rounded to 2 decimals; 2021-22 school grants set to NULL (37 of 222 rows [16.7%] are intentionally blank). |
| `state_name` | `object` | 0 | No blank cells (100% populated across all rows). |
| `zone` | `object` | 0 | No blank cells (100% populated across all rows). |
| `demographic_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `govt_school_share_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `pvt_unaided_school_share_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `govt_enr_share_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `pvt_unaided_enr_share_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `govt_killzone_le30_pct` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `primary_to_secondary_supply_ratio` | `float64` | 0 | No blank cells (100% populated). Higher values = steeper secondary supply funnel |
| `girls_only_school_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `govt_awc_colocated_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (37 of 222 rows [16.7%] are intentionally blank). |
| `govt_balvatika_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (111 of 222 rows [50.0%] are intentionally blank). |
| `avg_ptr_all` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `net_govt_chg_2014_15_to_2024_25` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (12/222 rows blank). |
| `net_govt_chg_2014_15_to_2025_26` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (12/222 rows blank). |
| `net_govt_chg_2018_19_to_2025_26` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (12/222 rows blank). |
| `net_pvt_unaided_chg_2014_15_to_2024_25` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (12/222 rows blank). |
| `net_pvt_unaided_chg_2014_15_to_2025_26` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (12/222 rows blank). |
| `net_pvt_unaided_chg_2018_19_to_2025_26` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (12/222 rows blank). |
| `cagr_enr_pre_sdms_2014_15_to_2021_22_pct` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (12/222 rows blank). Pre-deduplication regime |
| `cagr_enr_post_sdms_2021_22_to_2025_26_pct` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (4/222 rows blank). Reflects both demographic shift and duplicate-ID purge |
| `booklet_t27_unrecognized_block_enr` | `float64` | 0 | NULL in waves where booklet Table 27 is absent (219 of 222 rows [98.6%] are intentionally blank). |

## `1A2_repeaters_by_grade_1_to_12.csv` (480 rows x 15 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `wave` | `object` | 0 | No blank cells (100% populated). Unverified legacy 2009-10 & 2011-12 rows purged from all analytical tables |
| `era` | `object` | 0 | No blank cells (100% populated across all rows). |
| `class_num` | `int64` | 0 | No blank cells (100% populated across all rows). |
| `grade_label` | `object` | 0 | No blank cells (100% populated across all rows). |
| `mgmt_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `rural_urban` | `object` | 0 | No blank cells (100% populated across all rows). |
| `enr_boys` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `enr_girls` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rep_boys` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rep_girls` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `enr_tot` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rep_tot` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rep_rate_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `rep_rate_boys_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `rep_rate_girls_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |

## `1A2_repeaters_rte_section16_audit.csv` (2,173 rows x 42 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `wave` | `object` | 0 | No blank cells (100% populated). Unverified legacy 2009-10 & 2011-12 rows purged from all analytical tables |
| `era` | `object` | 0 | No blank cells (100% populated across all rows). |
| `state_name` | `object` | 0 | No blank cells (100% populated across all rows). |
| `zone` | `object` | 0 | No blank cells (100% populated across all rows). |
| `demographic_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `adp_status` | `object` | 0 | No blank cells (100% populated). Restricted to 27 ADP states for within-state DiD |
| `rural_urban` | `object` | 0 | No blank cells (100% populated across all rows). |
| `mgmt_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `enr_c1_8_b` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `enr_c1_8_g` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rep_c1_8_b` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rep_c1_8_g` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `enr_c5` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rep_c5` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `enr_c8` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rep_c8` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `enr_c9` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rep_c9` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `enr_c10` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rep_c10` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `enr_c9_10_b` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `enr_c9_10_g` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rep_c9_10_b` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rep_c9_10_g` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `enr_c11_12` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rep_c11_12` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `enr_c1_8` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rep_c1_8` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `enr_c9_10` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rep_c9_10` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rate_c1_8_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (4 of 2,173 rows [0.2%] are intentionally blank). |
| `rate_c5_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (28 of 2,173 rows [1.3%] are intentionally blank). |
| `rate_c8_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (62 of 2,173 rows [2.9%] are intentionally blank). |
| `rate_c9_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (181 of 2,173 rows [8.3%] are intentionally blank). |
| `rate_c10_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (190 of 2,173 rows [8.7%] are intentionally blank). |
| `rate_c9_10_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (179 of 2,173 rows [8.2%] are intentionally blank). |
| `rate_c11_12_pct` | `float64` | 0 | Exceeds 100% (109.5%-263.6%) on 4 legacy 2014-15 Karnataka PUC rows tagged raw_udise_rep_gt_enr_flag = 1 (321 of 2,173 rows [14.8%] are intentionally blank). |
| `rate_c1_8_boys_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (7 of 2,173 rows [0.3%] are intentionally blank). |
| `rate_c1_8_girls_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (9 of 2,173 rows [0.4%] are intentionally blank). |
| `rate_c9_10_boys_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (183 of 2,173 rows [8.4%] are intentionally blank). |
| `rate_c9_10_girls_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (188 of 2,173 rows [8.7%] are intentionally blank). |
| `raw_udise_rep_gt_enr_flag` | `int64` | 0 | No blank cells (100% populated). Preserved for raw traceability; exclude flagged rows when plotting Classes 11–12 rates |

## `1A2_repeaters_school_composition_proxy.csv` (43 rows x 16 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `wave` | `object` | 0 | No blank cells (100% populated). Unverified legacy 2009-10 & 2011-12 rows purged from all analytical tables |
| `slice_type` | `object` | 0 | No blank cells (100% populated across all rows). |
| `slice_value` | `object` | 0 | No blank cells (100% populated across all rows). |
| `schools` | `int64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `enr_c1_8` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rep_c1_8` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `enr_c5` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rep_c5` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `enr_c8` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rep_c8` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `enr_c9_10` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rep_c9_10` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rate_c1_8_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `rate_c5_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `rate_c8_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `rate_c9_10_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |

## `1A2_school_grant_execution_audit.csv` (613 rows x 18 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `wave` | `object` | 0 | No blank cells (100% populated). Unverified legacy 2009-10 & 2011-12 rows purged from all analytical tables |
| `era` | `object` | 0 | No blank cells (100% populated across all rows). |
| `state_name` | `object` | 0 | No blank cells (100% populated across all rows). |
| `zone` | `object` | 0 | No blank cells (100% populated across all rows). |
| `demographic_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `adp_status` | `object` | 0 | No blank cells (100% populated). Restricted to 27 ADP states for within-state DiD |
| `rural_urban` | `object` | 0 | No blank cells (100% populated across all rows). |
| `govt_schools` | `int64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `zero_grant_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `total_grant_receipt_rs` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; 2021-22 school grants set to NULL |
| `total_grant_expend_rs` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; 2021-22 school grants set to NULL |
| `govt_enr` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `median_grant_per_school_rs` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; 2021-22 school grants set to NULL |
| `median_grant_nonzero_rs` | `float64` | 0 | Rounded to 2 decimals; 2021-22 school grants set to NULL (139 of 613 rows [22.7%] are intentionally blank). |
| `zero_grant_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `mean_grant_per_school_rs` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; 2021-22 school grants set to NULL |
| `mean_grant_per_student_rs` | `float64` | 0 | Rounded to 2 decimals; 2021-22 school grants set to NULL (1 of 613 rows [0.2%] are intentionally blank). |
| `unspent_grant_pct` | `float64` | 0 | Negative values (down to -113.3%) indicate spending of prior-year carry-over balances; 2021-22 grants are NULL (unreported) (139 of 613 rows [22.7%] are intentionally blank). |

## `1A2_school_vocational_nsqf_gender_audit.csv` (1,206 rows x 18 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `wave` | `object` | 0 | No blank cells (100% populated). Unverified legacy 2009-10 & 2011-12 rows purged from all analytical tables |
| `state_name` | `object` | 0 | No blank cells (100% populated across all rows). |
| `zone` | `object` | 0 | No blank cells (100% populated across all rows). |
| `demographic_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `adp_status` | `object` | 0 | No blank cells (100% populated). Restricted to 27 ADP states for within-state DiD |
| `rural_urban` | `object` | 0 | No blank cells (100% populated across all rows). |
| `mgmt_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `board_tier` | `object` | 0 | No blank cells (100% populated). Applies strictly to schools with highclass >= 9 |
| `upr_plus_schools` | `int64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `sec_hsec_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `sec_hsec_nsqf_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `all_nsqf_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `prevoc_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `nsqf_with_ict_lab` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `nsqf_with_internet` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `nsqf_with_atl` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `nsqf_coverage_sec_hsec_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (341 of 1,206 rows [28.3%] are intentionally blank). |
| `prevoc_coverage_upr_plus_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |

## `1A2_secondary_rte_era_2010_14_state.csv` (108 rows x 81 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `wave` | `object` | 0 | nan |
| `era` | `object` | 0 | nan |
| `source_regime` | `object` | 0 | nan |
| `geo_level` | `object` | 0 | nan |
| `state_name` | `object` | 0 | nan |
| `zone` | `object` | 0 | nan |
| `demographic_group` | `object` | 0 | nan |
| `sec_schools` | `float64` | 0 | nan |
| `hsec_schools` | `float64` | 0 | nan |
| `total_sec_hsec_schools` | `float64` | 0 | nan |
| `sec_hsec_all_govt_sch_pct` | `float64` | 0 | nan |
| `sec_hsec_all_pvt_combined_sch_pct` | `float64` | 0 | nan |
| `ratio_up_to_sec` | `float64` | 0 | nan |
| `ratio_sec_to_hsec` | `float64` | 0 | nan |
| `scr_sec` | `float64` | 0 | nan |
| `scr_hsec` | `float64` | 0 | nan |
| `girls_toilet_sec_pct` | `float64` | 0 | nan |
| `girls_toilet_hsec_pct` | `float64` | 0 | nan |
| `girls_toilet_all_pct` | `float64` | 0 | nan |
| `electricity_sec_pct` | `float64` | 0 | nan |
| `electricity_hsec_pct` | `float64` | 0 | nan |
| `electricity_all_pct` | `float64` | 0 | nan |
| `computers_sec_pct` | `float64` | 0 | nan |
| `computers_hsec_pct` | `float64` | 0 | nan |
| `computers_all_pct` | `float64` | 0 | nan |
| `sec_enr_total` | `float64` | 0 | nan |
| `sec_enr_girls_pct` | `float64` | 0 | nan |
| `hsec_enr_total` | `float64` | 0 | nan |
| `hsec_enr_girls_pct` | `float64` | 0 | nan |
| `total_sec_hsec_enr` | `float64` | 0 | nan |
| `total_enr_girls_pct` | `float64` | 0 | nan |
| `sec_enr_govt_pct` | `float64` | 0 | nan |
| `sec_enr_pvt_combined_pct` | `float64` | 0 | nan |
| `hsec_enr_govt_pct` | `float64` | 0 | nan |
| `hsec_enr_pvt_combined_pct` | `float64` | 0 | nan |
| `sec_rep_rate_pct` | `float64` | 0 | nan |
| `hsec_rep_rate_pct` | `float64` | 0 | nan |
| `trans_sec_to_hsec_pct` | `float64` | 0 | nan |
| `ger_sec_pct` | `float64` | 0 | nan |
| `ger_hsec_pct` | `float64` | 0 | nan |
| `ptr_sec` | `float64` | 0 | nan |
| `ptr_hsec` | `float64` | 0 | nan |
| `ptr_all` | `float64` | 0 | nan |
| `sec_enr_sc_pct` | `float64` | 0 | nan |
| `sec_enr_st_pct` | `float64` | 0 | nan |
| `hsec_enr_sc_pct` | `float64` | 0 | nan |
| `hsec_enr_st_pct` | `float64` | 0 | nan |
| `sec_govt_sch_pct` | `float64` | 0 | nan |
| `sec_pvt_aided_sch_pct` | `float64` | 0 | nan |
| `sec_pvt_unaided_sch_pct` | `float64` | 0 | nan |
| `hsec_govt_sch_pct` | `float64` | 0 | nan |
| `hsec_pvt_aided_sch_pct` | `float64` | 0 | nan |
| `hsec_pvt_unaided_sch_pct` | `float64` | 0 | nan |
| `scr_all` | `float64` | 0 | nan |
| `sci_lab_sec_pct` | `float64` | 0 | nan |
| `comp_internet_sec_pct` | `float64` | 0 | nan |
| `comp_internet_hsec_pct` | `float64` | 0 | nan |
| `comp_internet_all_pct` | `float64` | 0 | nan |
| `sec_enr_pvt_aided_pct` | `float64` | 0 | nan |
| `sec_enr_pvt_unaided_pct` | `float64` | 0 | nan |
| `hsec_enr_pvt_aided_pct` | `float64` | 0 | nan |
| `hsec_enr_pvt_unaided_pct` | `float64` | 0 | nan |
| `hsec_avail_arts_pct` | `float64` | 0 | nan |
| `hsec_avail_science_pct` | `float64` | 0 | nan |
| `hsec_avail_commerce_pct` | `float64` | 0 | nan |
| `hsec_avail_vocational_pct` | `float64` | 0 | nan |
| `hsec_enr_arts` | `float64` | 0 | nan |
| `hsec_enr_science` | `float64` | 0 | nan |
| `hsec_enr_commerce` | `float64` | 0 | nan |
| `hsec_enr_vocational` | `float64` | 0 | nan |
| `hsec_enr_other_stream` | `float64` | 0 | nan |
| `trans_up_to_sec_pct` | `float64` | 0 | nan |
| `ner_sec_pct` | `float64` | 0 | nan |
| `ner_hsec_pct` | `float64` | 0 | nan |
| `sec_dropout_rate_pct` | `float64` | 0 | nan |
| `hsec_dropout_rate_pct` | `float64` | 0 | nan |
| `hsec_stream_enr_reported_total` | `float64` | 0 | nan |
| `hsec_stream_arts_share_pct` | `float64` | 0 | nan |
| `hsec_stream_science_share_pct` | `float64` | 0 | nan |
| `hsec_stream_commerce_share_pct` | `float64` | 0 | nan |
| `hsec_stream_vocational_share_pct` | `float64` | 0 | nan |

## `1A2_socioeconomic_category_segregation.csv` (240 rows x 15 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `section` | `object` | 0 | No blank cells (100% populated across all rows). |
| `wave` | `object` | 0 | No blank cells (100% populated). Unverified legacy 2009-10 & 2011-12 rows purged from all analytical tables |
| `era` | `object` | 0 | No blank cells (100% populated across all rows). |
| `demographic_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `category` | `object` | 0 | No blank cells (100% populated across all rows). |
| `total_boys` | `int64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `total_girls` | `int64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `total_enr` | `int64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `female_share_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `govt_concentration_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `rural_govt_concentration_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (40 of 240 rows [16.7%] are intentionally blank). |
| `pvt_unaided_share_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `male_pvt_unaided_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `female_pvt_unaided_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `pro_male_private_gap_pp` | `float64` | 0 | No blank cells (100% populated). Positive = higher male concentration in private unaided schools |

## `1A2_teacher_deployment_and_ptr_inequality.csv` (1,509 rows x 31 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `wave` | `object` | 0 | No blank cells (100% populated). Unverified legacy 2009-10 & 2011-12 rows purged from all analytical tables |
| `era` | `object` | 0 | No blank cells (100% populated across all rows). |
| `state_name` | `object` | 0 | No blank cells (100% populated across all rows). |
| `zone` | `object` | 0 | No blank cells (100% populated across all rows). |
| `demographic_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `rural_urban` | `object` | 0 | No blank cells (100% populated across all rows). |
| `mgmt_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `schools` | `int64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `total_enr` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `total_teachers` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `mean_ptr` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `median_ptr` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `p90_ptr` | `float64` | 0 | No blank cells (100% populated). High upper-tail values reflect severe teacher shortages |
| `elem_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rte_ptr_violating_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `single_teacher_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `zero_teacher_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `regular_teachers` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (255/1,509 rows blank). 0 IEEE-754 float noise; verified waves only |
| `contract_teachers` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (255/1,509 rows blank). 0 IEEE-754 float noise; verified waves only |
| `female_teachers` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `fem_tch_primary_only` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `tot_tch_primary_only` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `fem_tch_sec_hsec` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `tot_tch_sec_hsec` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `prof_qualified_teachers` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rte_ptr_violation_pct` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (58/1,509 rows blank). Computed at school level before aggregation |
| `single_teacher_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `zero_teacher_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `contract_teacher_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (255 of 1,509 rows [16.9%] are intentionally blank). |
| `female_teacher_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `prof_qualified_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |

## `1A2_vocational_stream_gender_2018_19.csv` (10 rows x 6 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `demographic_group` | `object` | 0 | No blank cells (100% populated across all rows). |
| `rural_urban` | `object` | 0 | No blank cells (100% populated across all rows). |
| `boys_enr` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `girls_enr` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `total_enr` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `female_share_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |

## `1A2_zone_and_typology_rollups.csv` (66 rows x 45 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `rollup_type` | `object` | 0 | No blank cells (100% populated across all rows). |
| `wave` | `object` | 0 | No blank cells (100% populated). Unverified legacy 2009-10 & 2011-12 rows purged from all analytical tables |
| `era` | `object` | 0 | No blank cells (100% populated across all rows). |
| `group_name` | `object` | 0 | No blank cells (100% populated across all rows). |
| `total_schools` | `int64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `govt_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `pvt_aided_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `pvt_unaided_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `other_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rural_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `urban_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rural_govt_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `rural_pvt_unaided_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `total_enr_pp_12` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `total_enr_c1_12` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `total_enr_pp` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; check sign convention in section header |
| `govt_enr` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `pvt_aided_enr` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `pvt_unaided_enr` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `other_enr` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `govt_killzone_0_enr` | `float64` | 0 | No blank cells (100% populated). Part of <=30 consolidation pool |
| `govt_killzone_1_10` | `float64` | 0 | No blank cells (100% populated). Part of <=30 consolidation pool |
| `govt_killzone_11_20` | `float64` | 0 | No blank cells (100% populated). Part of <=30 consolidation pool |
| `govt_killzone_21_30` | `float64` | 0 | No blank cells (100% populated). Part of <=30 consolidation pool |
| `schools_with_primary` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `schools_with_secondary` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `girls_only_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `boys_only_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `coed_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `govt_awc_colocated_cnt` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (11/66 rows blank). 0 IEEE-754 float noise; verified waves only |
| `govt_balvatika_cnt` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (33/66 rows blank). 0 IEEE-754 float noise; verified waves only |
| `total_teachers` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `govt_single_teacher_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `govt_zero_teacher_schools` | `float64` | 0 | No blank cells (100% populated). 0 IEEE-754 float noise; verified waves only |
| `schools_with_internet` | `float64` | 0 | Blank (NULL) where the denominator is zero, unreported in that wave, or masked due to small sample size (< 30); do not treat blanks as zero. (11/66 rows blank). 0 IEEE-754 float noise; verified waves only |
| `govt_grants_receipt_rs` | `float64` | 0 | NULL in 2021-22 (unreported in public wave; previously zero-coded, now patched to NULL) (22 of 66 rows [33.3%] are intentionally blank). |
| `govt_grants_expend_rs` | `float64` | 0 | Rounded to 2 decimals; 2021-22 school grants set to NULL (11 of 66 rows [16.7%] are intentionally blank). |
| `govt_school_share_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `pvt_unaided_school_share_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `govt_enr_share_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `pvt_unaided_enr_share_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `avg_ptr_all` | `float64` | 0 | No blank cells (100% populated across all rows). |
| `govt_single_teacher_pct` | `float64` | 0 | No blank cells (100% populated). Rounded to 2 decimals; NULL if denominator is 0 or unreported |
| `internet_pct` | `float64` | 0 | Rounded to 2 decimals; NULL if denominator is 0 or unreported (11 of 66 rows [16.7%] are intentionally blank). |
| `govt_grant_unspent_pct` | `float64` | 0 | Negative values reflect carry-over spending; 2021-22 set to NULL (unreported in public wave) (22 of 66 rows [33.3%] are intentionally blank). |
