# Data Dictionary — Cross-Institutional Fiscal, Supply & Demand Synthesis (2009–2026)

**Files Documented:** `8` CSVs | **Total Columns Documented:** `260`

## `1B1_real_per_govt_student_fiscal_panel.csv` (375 rows x 42 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `geo_level` | `object` | 0 | Standardized geographic aggregation tier (National, Zone, Typology, State, District, or ADP_Comparison). |
| `academic_year` | `object` | 0 | Indian Financial/Academic Year (April to March, 2009-10 through 2025-26). |
| `era` | `object` | 0 | Four-era analytical classification: RTE Era (2009-2014), Pre-Covid Benchmark (2014-2019), Post-Covid & Pre-NEP (2020-2023), or Post-NEP Era (2024-2026). |
| `data_basis` | `object` | 0 | Budget accounting stage: Actual (audited state accounts), RE (Revised Estimate), or BE (Budget Estimate). |
| `scope_flag` | `object` | 0 | Distinguishes 2009-10 and 2011-12 Official DISE Elementary-only (Classes 1-8) baselines from 2014-15 to 2025-26 full K-12 UDISE+ waves. |
| `geo_name` | `object` | 0 | Canonical name of the Nation, Zone, Demographic Typology, State/UT, or State / District entity. |
| `zone` | `object` | 0 | Six-zone geographic classification: North, Central, East, West, South, or North-East. |
| `demographic_group` | `object` | 0 | Five-tier structural state classification: Youthful / High-Fertility EAG, Ageing / Low-TFR South + Goa, North-East & Hill Special Category, High-GSDP Industrial / Metro & Other, or UT (Non-Legislature). |
| `real_rev_2202_cr` | `float64` | 0 | Inflation-adjusted RBI State Education expenditure in constant 2011-12 prices (GDP-deflated): Real Revenue 2202. |
| `real_cap_4202_cr` | `float64` | 0 | Inflation-adjusted RBI State Education expenditure in constant 2011-12 prices (GDP-deflated): Real Capital Outlay 4202. |
| `nominal_rev_2202_cr` | `float64` | 0 | Harmonized public education indicator measuring Nominal Revenue 2202. |
| `nominal_cap_4202_cr` | `float64` | 0 | Harmonized public education indicator measuring Nominal Capital Outlay 4202. |
| `govt_schools` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Government Schools. |
| `all_recog_enr` | `float64` | 0 | Harmonized public education indicator measuring All Recognized Enrolment. |
| `govt_plus_aided_enr` | `float64` | 0 | Harmonized public education indicator measuring Government Plus Aided Enrolment. |
| `govt_enr` | `float64` | 0 | Harmonized public education indicator measuring Government Enrolment. |
| `pri_to_sec_ratio` | `float64` | 0 | Harmonized public education indicator measuring Primary To Secondary Ratio. |
| `real_rev_2202_per_all_student_rs` | `float64` | 0 | Inflation-adjusted RBI State Education expenditure in constant 2011-12 prices (GDP-deflated): Real Revenue 2202 Per All Student. |
| `real_rev_2202_per_govt_aided_student_rs` | `float64` | 0 | Inflation-adjusted RBI State Education expenditure in constant 2011-12 prices (GDP-deflated): Real Revenue 2202 Per Government Aided Student. |
| `real_cap_4202_per_all_student_rs` | `float64` | 0 | Inflation-adjusted RBI State Education expenditure in constant 2011-12 prices (GDP-deflated): Real Capital Outlay 4202 Per All Student. |
| `real_cap_4202_per_govt_aided_student_rs` | `float64` | 0 | Inflation-adjusted RBI State Education expenditure in constant 2011-12 prices (GDP-deflated): Real Capital Outlay 4202 Per Government Aided Student. |
| `govt_aided_enr_share_pct` | `float64` | 0 | Harmonized public education indicator measuring Government Aided Enrolment Share. |
| `unit_cost_growth_govt_aided_14_to_23_actual_pct` | `float64` | 0 | Harmonized public education indicator measuring Unit Cost Growth Government Aided 14 To 23 Actual. |
| `unit_cost_growth_all_stu_14_to_23_actual_pct` | `float64` | 0 | Harmonized public education indicator measuring Unit Cost Growth All Student 14 To 23 Actual. |
| `unit_cost_inflation_wedge_14_to_23_pp` | `float64` | 0 | Percentage-point gap between real per-Government+Aided-student revenue growth and real per-all-student revenue growth (2014-15 to 2023-24 audited Actuals), measuring unit-cost inflation caused by public enrolment shrinkage. |
| `cum_real_cap_4202_2018_24_actual_cr` | `float64` | 0 | Cumulative inflation-adjusted RBI Major Head 4202 Education Capital Outlay across audited Actual waves (2018-19 to 2023-24, constant 2011-12 prices): Cumulative Real Capital Outlay 4202 2018 24 Actual. |
| `pri_to_sec_ratio_2025_26` | `float64` | 0 | Harmonized public education indicator measuring Primary To Secondary Ratio 2025 26. |
| `unspent_school_grant_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Unspent School Grant 2025 26. |
| `zero_grant_govt_school_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Zero Grant Government School 2025 26. |
| `internet_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Internet 2025 26. |
| `internet_gain_18_to_25_pp` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Internet Gain 18 To 25. |
| `computers_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Computers 2025 26. |
| `computers_gain_18_to_25_pp` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Computers Gain 18 To 25. |
| `smart_class_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Smart Class 2025 26. |
| `smart_class_gain_18_to_25_pp` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Smart Class Gain 18 To 25. |
| `ict_lab_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring ICT Lab 2025 26. |
| `ict_lab_gain_18_to_25_pp` | `float64` | 0 | UDISE+ administrative school-census indicator measuring ICT Lab Gain 18 To 25. |
| `sec_sci_lab_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Secondary Science Lab 2025 26. |
| `sec_sci_lab_gain_23_to_25_pp` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Secondary Science Lab Gain 23 To 25. |
| `cum_real_cap_4202_per_govt_school_2018_24_rs` | `float64` | 0 | Cumulative inflation-adjusted RBI Major Head 4202 Education Capital Outlay across audited Actual waves (2018-19 to 2023-24, constant 2011-12 prices): Cumulative Real Capital Outlay 4202 Per Government School 2018 24. |
| `cum_real_cap_4202_per_govt_aided_student_2018_24_rs` | `float64` | 0 | Cumulative inflation-adjusted RBI Major Head 4202 Education Capital Outlay across audited Actual waves (2018-19 to 2023-24, constant 2011-12 prices): Cumulative Real Capital Outlay 4202 Per Government Aided Student 2018 24. |
| `nsso71_hh_sec_dist_ge3km_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Household Secondary Distance (>=3 km). |

## `1B1_niti_aayog_closure_audit_district_panel.csv` (660 rows x 37 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `geo_level` | `object` | 0 | Standardized geographic aggregation tier (National, Zone, Typology, State, District, or ADP_Comparison). |
| `geo_name` | `object` | 0 | Canonical name of the Nation, Zone, Demographic Typology, State/UT, or State / District entity. |
| `state_name` | `object` | 0 | Harmonized Indian State or Union Territory name aligned across RBI State Finances, UDISE+, and NSSO 71st Round. |
| `district_name` | `object` | 0 | Canonical district name qualified by state_name to prevent cross-state collisions. |
| `zone` | `object` | 0 | Six-zone geographic classification: North, Central, East, West, South, or North-East. |
| `demographic_group` | `object` | 0 | Five-tier structural state classification: Youthful / High-Fertility EAG, Ageing / Low-TFR South + Goa, North-East & Hill Special Category, High-GSDP Industrial / Metro & Other, or UT (Non-Legislature). |
| `is_adp_112` | `float64` | 0 | Equal to 1 if the district is designated under NITI Aayog's 112 Aspirational Districts Programme (2018), else 0. |
| `govt_schools_2014_15` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Government Schools 2014 15. |
| `govt_schools_2025_26` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Government Schools 2025 26. |
| `net_govt_school_chg_14_to_25` | `float64` | 0 | Harmonized public education indicator measuring Net Government School Change 14 To 25. |
| `pvt_unaided_schools_2014_15` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Private Unaided Schools 2014 15. |
| `pvt_unaided_schools_2025_26` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Private Unaided Schools 2025 26. |
| `net_pvt_unaided_school_chg_14_to_25` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Net Private Unaided School Change 14 To 25. |
| `total_enr_2014_15` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Total Enrolment 2014 15. |
| `total_enr_2021_22` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Total Enrolment 2021 22. |
| `total_enr_2025_26` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Total Enrolment 2025 26. |
| `pre_sdms_enr_chg_14_to_21_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Pre SDMS Enrolment Change 14 To 21. |
| `post_sdms_enr_chg_21_to_25_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Post SDMS Enrolment Change 21 To 25. |
| `govt_enr_share_chg_14_to_25_pp` | `float64` | 0 | Harmonized public education indicator measuring Government Enrolment Share Change 14 To 25. |
| `govt_killzone_le30_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Government Sub-Viable (<=30 Enrolment) (<=30 Students) 2025 26. |
| `govt_single_teacher_2025_26_pct` | `float64` | 0 | Harmonized public education indicator measuring Government Single Teacher 2025 26. |
| `govt_rte_ptr_viol_2025_26_pct` | `float64` | 0 | Harmonized public education indicator measuring Government Right to Education (RTE) Pupil-Teacher Ratio (PTR) Violation 2025 26. |
| `consolidation_quadrant` | `object` | 0 | Deterministic classification crossing 2014-15 to 2025-26 net Government school closures against simultaneous Private Unaided school additions (Q1 Structural Abandonment, Q2 Fertility/Contraction, Q3 Dual Expansion, Q4 Public Recovery). |
| `matched_districts_14_to_25` | `float64` | 0 | Harmonized public education indicator measuring Matched Districts 14 To 25. |
| `q1_structural_abandonment_cnt` | `float64` | 0 | Harmonized public education indicator measuring Quadrant 1 Structural Abandonment Count. |
| `q1_structural_abandonment_share_pct` | `float64` | 0 | Harmonized public education indicator measuring Quadrant 1 Structural Abandonment Share. |
| `q2_fertility_contraction_cnt` | `float64` | 0 | Harmonized public education indicator measuring Quadrant 2 Fertility Contraction Count. |
| `q2_fertility_contraction_share_pct` | `float64` | 0 | Harmonized public education indicator measuring Quadrant 2 Fertility Contraction Share. |
| `q3_dual_expansion_cnt` | `float64` | 0 | Harmonized public education indicator measuring Quadrant 3 Dual Expansion Count. |
| `q4_public_recovery_cnt` | `float64` | 0 | Harmonized public education indicator measuring Quadrant 4 Public Recovery Count. |
| `nsso71_n_students` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Sample Count Students. |
| `nsso71_govt_to_pvt_switch_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Government To Private Switch. |
| `nsso71_pvt_to_govt_switch_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Private To Government Switch. |
| `nsso71_exodus_ratio_govt_to_pvt_vs_reverse` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Exodus Ratio Government To Private Vs Reverse. |
| `nsso71_pvt_quality_motive_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Private Quality Motive. |
| `nsso71_unrec_share_gen_pvt_unaided_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring NSSO 71st Round (2014) Unrecognized Share General Education Private Unaided. |
| `nsso71_low_n_flag` | `float64` | 0 | Survey reliability indicator equal to 1 when unweighted NSSO 71st sample size is below 30 observations, and 0 otherwise. |

## `1B1_household_oop_coaching_and_fiscal_substitution.csv` (680 rows x 32 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `geo_level` | `object` | 0 | Standardized geographic aggregation tier (National, Zone, Typology, State, District, or ADP_Comparison). |
| `geo_name` | `object` | 0 | Canonical name of the Nation, Zone, Demographic Typology, State/UT, or State / District entity. |
| `slice_scope` | `object` | 0 | Defines whether the row covers All (Rural+Urban), Rural/Urban split, or Qualified Districts (unweighted sample >= 30). |
| `nsso71_n_students` | `int64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Sample Count Students. |
| `nsso71_low_n_flag` | `int64` | 0 | Survey reliability indicator equal to 1 when unweighted NSSO 71st sample size is below 30 observations, and 0 otherwise. |
| `nsso71_hh_wallet_burden_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Household Wallet Burden. |
| `nsso71_gen_mean_tot_exp_2014_rs` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) General Education Mean Total Expenditure 2014. |
| `nsso71_voc_mean_tot_exp_2014_rs` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Vocational Education Mean Total Expenditure 2014. |
| `nsso71_tech_mean_tot_exp_2014_rs` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Technical/Professional Education Mean Total Expenditure 2014. |
| `nsso71_all_mean_tot_exp_2014_rs` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) All Mean Total Expenditure 2014. |
| `mean_tot_exp_2025_26_cpi_floor_rs` | `float64` | 0 | 2014 NSSO 71st Round Mean Total Expenditure 2025 26 CPI Floor scaled by the spliced 2014-15 to 2025-26 Consumer Price Index (1.6652x) as a conservative 2025-26 constant-rupee floor (not observed 2026 spending). |
| `mean_tot_exp_2025_26_gdp_defl_floor_rs` | `float64` | 0 | 2014 NSSO 71st Round Mean Total Expenditure 2025 26 GDP Deflator Floor scaled by the spliced 2014-15 to 2025-26 GDP Deflator (1.5056x) as a macro-inflation sensitivity floor. |
| `voc_mean_tot_exp_2025_26_cpi_floor_rs` | `float64` | 0 | 2014 NSSO 71st Round Vocational Education Mean Total Expenditure 2025 26 CPI Floor scaled by the spliced 2014-15 to 2025-26 Consumer Price Index (1.6652x) as a conservative 2025-26 constant-rupee floor (not observed 2026 spending). |
| `tech_mean_tot_exp_2025_26_cpi_floor_rs` | `float64` | 0 | 2014 NSSO 71st Round Technical/Professional Education Mean Total Expenditure 2025 26 CPI Floor scaled by the spliced 2014-15 to 2025-26 Consumer Price Index (1.6652x) as a conservative 2025-26 constant-rupee floor (not observed 2026 spending). |
| `nsso71_coaching_incidence_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Coaching Incidence. |
| `nsso71_coaching_share_of_oop_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Coaching Share Of Out-of-Pocket Expenditure. |
| `nsso71_coaching_augment_basic_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Coaching Augment Basic. |
| `nsso71_coaching_cond_mean_2014_rs` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Coaching Conditional Mean 2014. |
| `coaching_cond_mean_2025_26_cpi_floor_rs` | `float64` | 0 | 2014 NSSO 71st Round Coaching Conditional Mean 2025 26 CPI Floor scaled by the spliced 2014-15 to 2025-26 Consumer Price Index (1.6652x) as a conservative 2025-26 constant-rupee floor (not observed 2026 spending). |
| `coaching_cond_mean_2025_26_gdp_defl_floor_rs` | `float64` | 0 | 2014 NSSO 71st Round Coaching Conditional Mean 2025 26 GDP Deflator Floor scaled by the spliced 2014-15 to 2025-26 GDP Deflator (1.5056x) as a macro-inflation sensitivity floor. |
| `nsso71_govt_to_pvt_switch_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Government To Private Switch. |
| `nsso71_exodus_ratio` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Exodus Ratio. |
| `nss80_2025_benchmark_note` | `object` | 0 | Explicit methodological note labeling CPI-adjusted columns as conservative 2025-26 inflation floors and citing MoSPI NSS 80th Round CMS:E (2025) actuals. |
| `rbi_real_2202_per_govt_stu_2014_15_rs` | `float64` | 0 | Harmonized public education indicator measuring RBI Real 2202 Per Government Student 2014 15. |
| `rbi_real_2202_per_govt_stu_2023_24_rs` | `float64` | 0 | Harmonized public education indicator measuring RBI Real 2202 Per Government Student 2023 24. |
| `rbi_real_2202_per_govt_stu_growth_14_to_23_pct` | `float64` | 0 | Harmonized public education indicator measuring RBI Real 2202 Per Government Student Growth 14 To 23. |
| `udise_govt_single_teacher_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Government Single Teacher 2025 26. |
| `udise_govt_rte_ptr_viol_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Government Right to Education (RTE) Pupil-Teacher Ratio (PTR) Violation 2025 26. |
| `udise_govt_trained_teacher_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Government Trained Teacher 2025 26. |
| `udise_govt_c9_10_repeater_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Government Class 9 10 Repeater 2025 26. |
| `udise_govt_english_med_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Government English Medium 2025 26. |
| `udise_govt_enr_share_chg_14_to_25_pp` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Government Enrolment Share Change 14 To 25. |

## `1B1_secondary_leakage_supply_vs_demand_typology.csv` (558 rows x 27 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `geo_level` | `object` | 0 | Standardized geographic aggregation tier (National, Zone, Typology, State, District, or ADP_Comparison). |
| `geo_name` | `object` | 0 | Canonical name of the Nation, Zone, Demographic Typology, State/UT, or State / District entity. |
| `state_name` | `object` | 0 | Harmonized Indian State or Union Territory name aligned across RBI State Finances, UDISE+, and NSSO 71st Round. |
| `zone` | `object` | 0 | Six-zone geographic classification: North, Central, East, West, South, or North-East. |
| `demographic_group` | `object` | 0 | Five-tier structural state classification: Youthful / High-Fertility EAG, Ageing / Low-TFR South + Goa, North-East & Hill Special Category, High-GSDP Industrial / Metro & Other, or UT (Non-Legislature). |
| `is_adp_112` | `float64` | 0 | Equal to 1 if the district is designated under NITI Aayog's 112 Aspirational Districts Programme (2018), else 0. |
| `udise_pri_to_sec_supply_ratio` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Primary To Secondary Supply Ratio. |
| `udise_c8_to_c9_transition_proxy_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Class 8 To Class 9 Transition Proxy. |
| `udise_govt_c9_10_repeater_rate_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Government Class 9 10 Repeater Rate. |
| `udise_rural_govt_arts_only_2018_19_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Rural Government Arts Only 2018 19. |
| `udise_sc_trans_8_to_9_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Scheduled Caste (SC) Transition 8 To 9. |
| `udise_st_trans_8_to_9_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Scheduled Tribe (ST) Transition 8 To 9. |
| `udise_muslim_trans_8_to_9_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Muslim Transition 8 To 9. |
| `udise_cwsn_trans_8_to_9_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Children With Special Needs (CWSN) Transition 8 To 9. |
| `nsso71_n_hh` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Sample Count Household. |
| `nsso71_sec_dist_ge3km_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Secondary Distance (>=3 km). |
| `nsso71_sec_dist_ge5km_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Secondary Distance (>=5 km). |
| `nsso71_secondary_nar_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Secondary Net Attendance Ratio (NAR). |
| `nsso71_n_sec_dropouts` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Sample Count Secondary Dropouts. |
| `b7_rsn_financial_pct` | `float64` | 0 | Weighted share of Grades 8-10 dropouts in NSSO 71st Round (2014) citing Financial as the primary reason for discontinuing education. |
| `b7_rsn_economic_work_pct` | `float64` | 0 | Weighted share of Grades 8-10 dropouts in NSSO 71st Round (2014) citing Economic Work as the primary reason for discontinuing education. |
| `b7_rsn_domestic_work_pct` | `float64` | 0 | Weighted share of Grades 8-10 dropouts in NSSO 71st Round (2014) citing Domestic Work as the primary reason for discontinuing education. |
| `b7_rsn_unable_to_cope_pct` | `float64` | 0 | Weighted share of Grades 8-10 dropouts in NSSO 71st Round (2014) citing Unable To Cope as the primary reason for discontinuing education. |
| `b7_rsn_marriage_pct` | `float64` | 0 | Weighted share of Grades 8-10 dropouts in NSSO 71st Round (2014) citing Marriage as the primary reason for discontinuing education. |
| `b7_rsn_school_far_off_pct` | `float64` | 0 | Weighted share of Grades 8-10 dropouts in NSSO 71st Round (2014) citing School Far Off as the primary reason for discontinuing education. |
| `secondary_leakage_typology` | `object` | 0 | Diagnostic classification of Grades 8-10 attrition into Supply-Starved, Demand/Cost-Driven, Academic-Wall Driven, Multi-Failure, or Low-Stress / Balanced Transition. |
| `low_n_flag` | `int64` | 0 | Survey reliability indicator equal to 1 when unweighted NSSO 71st sample size is below 30 observations, and 0 otherwise. |

## `1B1_gender_caste_cwsn_equity_triangulation.csv` (48 rows x 21 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `geo_level` | `object` | 0 | Standardized geographic aggregation tier (National, Zone, Typology, State, District, or ADP_Comparison). |
| `geo_name` | `object` | 0 | Canonical name of the Nation, Zone, Demographic Typology, State/UT, or State / District entity. |
| `zone` | `object` | 0 | Six-zone geographic classification: North, Central, East, West, South, or North-East. |
| `demographic_group` | `object` | 0 | Five-tier structural state classification: Youthful / High-Fertility EAG, Ageing / Low-TFR South + Goa, North-East & Hill Special Category, High-GSDP Industrial / Metro & Other, or UT (Non-Legislature). |
| `udise_pro_male_pvt_gap_2014_15_pp` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Pro Male Private Gap 2014 15. |
| `udise_pro_male_pvt_gap_2025_26_pp` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Pro Male Private Gap 2025 26. |
| `udise_pro_male_pvt_gap_chg_14_to_25_pp` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Pro Male Private Gap Change 14 To 25. |
| `udise_sc_govt_concentration_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Scheduled Caste (SC) Government Concentration 2025 26. |
| `udise_st_govt_concentration_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Scheduled Tribe (ST) Government Concentration 2025 26. |
| `udise_muslim_govt_concentration_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Muslim Government Concentration 2025 26. |
| `udise_cwsn_govt_enr_share_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Children With Special Needs (CWSN) Government Enrolment Share 2025 26. |
| `udise_cwsn_pvt_unaided_enr_share_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Children With Special Needs (CWSN) Private Unaided Enrolment Share 2025 26. |
| `udise_cwsn_govt_to_pvt_rejection_ratio` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Children With Special Needs (CWSN) Government To Private Rejection Ratio. |
| `udise_cwsn_schools_missing_ramp_handrail_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Children With Special Needs (CWSN) Schools Missing Ramp Handrail. |
| `udise_cwsn_schools_missing_cwsn_toilet_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Children With Special Needs (CWSN) Schools Missing Children With Special Needs (CWSN) Toilet. |
| `nsso71_n_mixed_gender_hhs` | `int64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Sample Count Mixed Gender Households. |
| `nsso71_brother_vs_sister_rupee_gap_rs` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Brother Vs Sister Rupee Gap. |
| `nsso71_brother_vs_sister_rupee_premium_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Brother Vs Sister Rupee Premium. |
| `nsso71_brother_vs_sister_pvt_unaided_gap_pp` | `float64` | 0 | UDISE+ administrative school-census indicator measuring NSSO 71st Round (2014) Brother Vs Sister Private Unaided Gap. |
| `nsso71_brother_vs_sister_english_med_gap_pp` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Brother Vs Sister English Medium Gap. |
| `nsso71_low_n_flag` | `int64` | 0 | Survey reliability indicator equal to 1 when unweighted NSSO 71st sample size is below 30 observations, and 0 otherwise. |

## `1B1_nsso71_weighted_gender_dropouts_5tier_adp.csv` (1,482 rows x 20 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `geo_level` | `object` | 0 | Standardized geographic aggregation tier (National, Zone, Typology, State, District, or ADP_Comparison). |
| `geo_name` | `object` | 0 | Canonical name of the Nation, Zone, Demographic Typology, State/UT, or State / District entity. |
| `state_name` | `object` | 0 | Harmonized Indian State or Union Territory name aligned across RBI State Finances, UDISE+, and NSSO 71st Round. |
| `adp_status` | `object` | 0 | Indicates whether the entity belongs to NITI Aayog's 112 Aspirational Districts, Same-State Non-ADP peers, or All. |
| `age_band` | `object` | 0 | Target youth age cohort evaluated for weighted dropouts and out-of-school rates: Age 6-17 or Age 14-17. |
| `n_unweighted_total` | `int64` | 0 | Harmonized public education indicator measuring Sample Count Unweighted Total. |
| `ever_enrolled_dropout_rate_total_pct` | `float64` | 0 | Survey-weighted share of ever-enrolled youth who have discontinued education (Ever Enrolled Dropout Rate Total) computed using NSSO 71st Round wgt_combined. |
| `overall_oos_rate_total_pct` | `float64` | 0 | Survey-weighted share of all youth in the age band currently out of school (never enrolled plus dropped out) for Overall Out-of-School Rate Total. |
| `est_dropout_headcount_total_lakhs` | `float64` | 0 | Survey-weighted estimated number of discontinued ever-enrolled youth (Estimated Dropout Headcount Total), expressed in Lakhs. |
| `n_unweighted_male` | `int64` | 0 | Harmonized public education indicator measuring Sample Count Unweighted Male. |
| `ever_enrolled_dropout_rate_male_pct` | `float64` | 0 | Survey-weighted share of ever-enrolled youth who have discontinued education (Ever Enrolled Dropout Rate Male) computed using NSSO 71st Round wgt_combined. |
| `overall_oos_rate_male_pct` | `float64` | 0 | Survey-weighted share of all youth in the age band currently out of school (never enrolled plus dropped out) for Overall Out-of-School Rate Male. |
| `est_dropout_headcount_male_lakhs` | `float64` | 0 | Survey-weighted estimated number of discontinued ever-enrolled youth (Estimated Dropout Headcount Male), expressed in Lakhs. |
| `n_unweighted_female` | `int64` | 0 | Harmonized public education indicator measuring Sample Count Unweighted Female. |
| `ever_enrolled_dropout_rate_female_pct` | `float64` | 0 | Survey-weighted share of ever-enrolled youth who have discontinued education (Ever Enrolled Dropout Rate Female) computed using NSSO 71st Round wgt_combined. |
| `overall_oos_rate_female_pct` | `float64` | 0 | Survey-weighted share of all youth in the age band currently out of school (never enrolled plus dropped out) for Overall Out-of-School Rate Female. |
| `est_dropout_headcount_female_lakhs` | `float64` | 0 | Survey-weighted estimated number of discontinued ever-enrolled youth (Estimated Dropout Headcount Female), expressed in Lakhs. |
| `female_minus_male_dropout_gap_pp` | `float64` | 0 | Harmonized public education indicator measuring Female Minus Male Dropout Gap. |
| `female_minus_male_oos_gap_pp` | `float64` | 0 | Harmonized public education indicator measuring Female Minus Male Out-of-School Gap. |
| `low_n_flag` | `int64` | 0 | Survey reliability indicator equal to 1 when unweighted NSSO 71st sample size is below 30 observations, and 0 otherwise. |

## `1B1_dashboard_state_36_master_feed.csv` (321 rows x 45 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `geo_level` | `object` | 0 | Standardized geographic aggregation tier (National, Zone, Typology, State, District, or ADP_Comparison). |
| `geo_name` | `object` | 0 | Canonical name of the Nation, Zone, Demographic Typology, State/UT, or State / District entity. |
| `wave` | `object` | 0 | Academic and fiscal reference wave spanning 2009-10 through 2025-26. |
| `era` | `object` | 0 | Four-era analytical classification: RTE Era (2009-2014), Pre-Covid Benchmark (2014-2019), Post-Covid & Pre-NEP (2020-2023), or Post-NEP Era (2024-2026). |
| `coverage_scope` | `object` | 0 | Distinguishes 2009-12 Elementary-only combined-private DISE data from 2014-26 verified K-12 unit-level UDISE+ data. |
| `state_name` | `object` | 0 | Harmonized Indian State or Union Territory name aligned across RBI State Finances, UDISE+, and NSSO 71st Round. |
| `zone` | `object` | 0 | Six-zone geographic classification: North, Central, East, West, South, or North-East. |
| `demographic_group` | `object` | 0 | Five-tier structural state classification: Youthful / High-Fertility EAG, Ageing / Low-TFR South + Goa, North-East & Hill Special Category, High-GSDP Industrial / Metro & Other, or UT (Non-Legislature). |
| `total_schools` | `int64` | 0 | Harmonized public education indicator measuring Total Schools. |
| `govt_schools` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Government Schools. |
| `pvt_unaided_schools` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Private Unaided Schools. |
| `total_enr_c1_12` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Total Enrolment Class 1 12. |
| `govt_enr` | `float64` | 0 | Harmonized public education indicator measuring Government Enrolment. |
| `govt_enr_share_pct` | `float64` | 0 | Harmonized public education indicator measuring Government Enrolment Share. |
| `govt_killzone_le30_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Government Sub-Viable (<=30 Enrolment) (<=30 Students). |
| `govt_single_teacher_pct` | `float64` | 0 | Harmonized public education indicator measuring Government Single Teacher. |
| `primary_to_secondary_supply_ratio` | `float64` | 0 | Harmonized public education indicator measuring Primary To Secondary Supply Ratio. |
| `data_basis` | `object` | 0 | Budget accounting stage: Actual (audited state accounts), RE (Revised Estimate), or BE (Budget Estimate). |
| `state_revenue_ed_cr` | `float64` | 0 | Harmonized public education indicator measuring State Revenue Education. |
| `state_capital_ed_cr` | `float64` | 0 | Harmonized public education indicator measuring State Capital Education. |
| `real_rev_ed_2011base_cr` | `float64` | 0 | Harmonized public education indicator measuring Real Revenue Education 2011base. |
| `real_cap_ed_2011base_cr` | `float64` | 0 | Harmonized public education indicator measuring Real Capital Outlay Education 2011base. |
| `capital_share_pct` | `float64` | 0 | Harmonized public education indicator measuring Capital Share. |
| `ed_spend_pct_of_nsdp` | `float64` | 0 | Harmonized public education indicator measuring Education Spend Of NSDP. |
| `ed_share_of_social_sector_pct` | `float64` | 0 | Harmonized public education indicator measuring Education Share Of Social Sector. |
| `social_sector_crowding_out_09_to_23_pp` | `float64` | 0 | Harmonized public education indicator measuring Social Sector Crowding Out 09 To 23. |
| `real_rev_2202_per_govt_aided_student_rs` | `float64` | 0 | Inflation-adjusted RBI State Education expenditure in constant 2011-12 prices (GDP-deflated): Real Revenue 2202 Per Government Aided Student. |
| `real_cap_4202_per_govt_aided_student_rs` | `float64` | 0 | Inflation-adjusted RBI State Education expenditure in constant 2011-12 prices (GDP-deflated): Real Capital Outlay 4202 Per Government Aided Student. |
| `unit_cost_inflation_wedge_14_to_23_pp` | `float64` | 0 | Percentage-point gap between real per-Government+Aided-student revenue growth and real per-all-student revenue growth (2014-15 to 2023-24 audited Actuals), measuring unit-cost inflation caused by public enrolment shrinkage. |
| `unspent_school_grant_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Unspent School Grant 2025 26. |
| `zero_grant_govt_school_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Zero Grant Government School 2025 26. |
| `net_govt_school_chg_14_to_25` | `float64` | 0 | Harmonized public education indicator measuring Net Government School Change 14 To 25. |
| `net_pvt_unaided_school_chg_14_to_25` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Net Private Unaided School Change 14 To 25. |
| `consolidation_quadrant` | `object` | 0 | Deterministic classification crossing 2014-15 to 2025-26 net Government school closures against simultaneous Private Unaided school additions (Q1 Structural Abandonment, Q2 Fertility/Contraction, Q3 Dual Expansion, Q4 Public Recovery). |
| `q1_structural_abandonment_share_pct` | `float64` | 0 | Harmonized public education indicator measuring Quadrant 1 Structural Abandonment Share. |
| `nsso71_hh_wallet_burden_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Household Wallet Burden. |
| `nsso71_gen_mean_tot_exp_2014_rs` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) General Education Mean Total Expenditure 2014. |
| `mean_tot_exp_2025_26_cpi_floor_rs` | `float64` | 0 | 2014 NSSO 71st Round Mean Total Expenditure 2025 26 CPI Floor scaled by the spliced 2014-15 to 2025-26 Consumer Price Index (1.6652x) as a conservative 2025-26 constant-rupee floor (not observed 2026 spending). |
| `nsso71_coaching_incidence_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Coaching Incidence. |
| `coaching_cond_mean_2025_26_cpi_floor_rs` | `float64` | 0 | 2014 NSSO 71st Round Coaching Conditional Mean 2025 26 CPI Floor scaled by the spliced 2014-15 to 2025-26 Consumer Price Index (1.6652x) as a conservative 2025-26 constant-rupee floor (not observed 2026 spending). |
| `nsso71_exodus_ratio` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Exodus Ratio. |
| `udise_govt_c9_10_repeater_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Government Class 9 10 Repeater 2025 26. |
| `adp_112_district_count` | `int64` | 0 | Harmonized public education indicator measuring Aspirational Districts Programme (ADP) 112 District Count. |
| `nsso71_sec_dist_ge3km_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Secondary Distance (>=3 km). |
| `secondary_leakage_typology` | `object` | 0 | Diagnostic classification of Grades 8-10 attrition into Supply-Starved, Demand/Cost-Driven, Academic-Wall Driven, Multi-Failure, or Low-Stress / Balanced Transition. |

## `1B1_dashboard_district_companion_feed.csv` (612 rows x 36 cols)

| Column | Type | Nulls | Description |
| :--- | :--- | :---: | :--- |
| `geo_level` | `object` | 0 | Standardized geographic aggregation tier (National, Zone, Typology, State, District, or ADP_Comparison). |
| `geo_name` | `object` | 0 | Canonical name of the Nation, Zone, Demographic Typology, State/UT, or State / District entity. |
| `state_name` | `object` | 0 | Harmonized Indian State or Union Territory name aligned across RBI State Finances, UDISE+, and NSSO 71st Round. |
| `district_name` | `object` | 0 | Canonical district name qualified by state_name to prevent cross-state collisions. |
| `zone` | `object` | 0 | Six-zone geographic classification: North, Central, East, West, South, or North-East. |
| `demographic_group` | `object` | 0 | Five-tier structural state classification: Youthful / High-Fertility EAG, Ageing / Low-TFR South + Goa, North-East & Hill Special Category, High-GSDP Industrial / Metro & Other, or UT (Non-Legislature). |
| `is_adp_112` | `float64` | 0 | Equal to 1 if the district is designated under NITI Aayog's 112 Aspirational Districts Programme (2018), else 0. |
| `govt_schools_2014_15` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Government Schools 2014 15. |
| `govt_schools_2025_26` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Government Schools 2025 26. |
| `net_govt_school_chg_14_to_25` | `float64` | 0 | Harmonized public education indicator measuring Net Government School Change 14 To 25. |
| `pvt_unaided_schools_2014_15` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Private Unaided Schools 2014 15. |
| `pvt_unaided_schools_2025_26` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Private Unaided Schools 2025 26. |
| `net_pvt_unaided_school_chg_14_to_25` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Net Private Unaided School Change 14 To 25. |
| `total_enr_2014_15` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Total Enrolment 2014 15. |
| `total_enr_2021_22` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Total Enrolment 2021 22. |
| `total_enr_2025_26` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Total Enrolment 2025 26. |
| `pre_sdms_enr_chg_14_to_21_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Pre SDMS Enrolment Change 14 To 21. |
| `post_sdms_enr_chg_21_to_25_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Post SDMS Enrolment Change 21 To 25. |
| `govt_enr_share_chg_14_to_25_pp` | `float64` | 0 | Harmonized public education indicator measuring Government Enrolment Share Change 14 To 25. |
| `govt_killzone_le30_2025_26_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring Government Sub-Viable (<=30 Enrolment) (<=30 Students) 2025 26. |
| `govt_single_teacher_2025_26_pct` | `float64` | 0 | Harmonized public education indicator measuring Government Single Teacher 2025 26. |
| `govt_rte_ptr_viol_2025_26_pct` | `float64` | 0 | Harmonized public education indicator measuring Government Right to Education (RTE) Pupil-Teacher Ratio (PTR) Violation 2025 26. |
| `consolidation_quadrant` | `object` | 0 | Deterministic classification crossing 2014-15 to 2025-26 net Government school closures against simultaneous Private Unaided school additions (Q1 Structural Abandonment, Q2 Fertility/Contraction, Q3 Dual Expansion, Q4 Public Recovery). |
| `nsso71_exodus_ratio_govt_to_pvt_vs_reverse` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Exodus Ratio Government To Private Vs Reverse. |
| `nsso71_unrec_share_gen_pvt_unaided_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring NSSO 71st Round (2014) Unrecognized Share General Education Private Unaided. |
| `nsso71_hh_wallet_burden_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Household Wallet Burden. |
| `mean_tot_exp_2025_26_cpi_floor_rs` | `float64` | 0 | 2014 NSSO 71st Round Mean Total Expenditure 2025 26 CPI Floor scaled by the spliced 2014-15 to 2025-26 Consumer Price Index (1.6652x) as a conservative 2025-26 constant-rupee floor (not observed 2026 spending). |
| `nsso71_coaching_incidence_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Coaching Incidence. |
| `coaching_cond_mean_2025_26_cpi_floor_rs` | `float64` | 0 | 2014 NSSO 71st Round Coaching Conditional Mean 2025 26 CPI Floor scaled by the spliced 2014-15 to 2025-26 Consumer Price Index (1.6652x) as a conservative 2025-26 constant-rupee floor (not observed 2026 spending). |
| `udise_pri_to_sec_supply_ratio` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Primary To Secondary Supply Ratio. |
| `udise_govt_c9_10_repeater_rate_pct` | `float64` | 0 | UDISE+ administrative school-census indicator measuring UDISE+ Government Class 9 10 Repeater Rate. |
| `nsso71_sec_dist_ge3km_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Secondary Distance (>=3 km). |
| `secondary_leakage_typology` | `object` | 0 | Diagnostic classification of Grades 8-10 attrition into Supply-Starved, Demand/Cost-Driven, Academic-Wall Driven, Multi-Failure, or Low-Stress / Balanced Transition. |
| `nsso71_age14_17_dropout_rate_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Age14 17 Dropout Rate. |
| `nsso71_age14_17_fem_minus_male_dropout_gap_pp` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Age14 17 Female Minus Male Dropout Gap. |
| `nsso71_age14_17_oos_rate_pct` | `float64` | 0 | NSSO 71st Round (2014) survey-weighted household demand indicator measuring NSSO 71st Round (2014) Age14 17 Out-of-School Rate. |
