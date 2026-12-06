# School Supply, Infrastructure & Consolidation (AY 2009–10 to AY 2025–26)

**Directory:** `data_aggregated/1A_2_UDISE_Supply/`  
**Temporal Scope:** Academic Years `2009–10`, `2011–12`, `2012–13`, and `2013–14` (Official NIEPA DISE Elementary DRCs, Classes 1–8), `2010–11`, `2012–13`, and `2013–14` (Official NIEPA Secondary Flash Statistics) and `2014–15`, `2018–19`, `2021–22`, `2023–24`, `2024–25`, and `2025–26` (Verified Unit-Level K–12 UDISE+, `12.1M+` school records across 36 States and Union Territories).  
**Primary Sources:** Ministry of Education UDISE+ School-Level Microdata (`2014–15` to `2025–26`), Official NIEPA District Report Card (`DRC 2009–10`, 635 districts) and State Report Card (`SRC 2011–12`, 35 States/UTs) Elementary archives, and NITI Aayog 112 Aspirational Districts Programme (ADP) master roster.  
**Column Definitions & Formulas:** See [`1A2_DATA_DICTIONARY.md`](1A2_DATA_DICTIONARY.md) (human-readable) or [`1A2_DATA_DICTIONARY.csv`](1A2_DATA_DICTIONARY.csv) (machine-readable).

---

## File Manifest (23 Aggregated Datasets)

| # | Filename | Analytical Scope |
| :---: | :--- | :--- |
| 1 | `1A2_four_era_policy_scorecard.csv` | Seventeen-year four-era policy scorecard across National, six Administrative Zones, and five Demographic-Fiscal Typologies combining `2009–12` Official DISE Elementary (`Classes 1–8`) baselines with `2014–26` K–12 unit-level UDISE+ metrics. |
| 2 | `1A2_four_era_policy_transitions.csv` | Wave-to-wave K–12 transition deltas and enrolment Compound Annual Growth Rates (CAGRs) strictly anchored on `2014–15` through `2025–26`. |
| 3 | `1A2_national_state_consolidation_closures.csv` | National and 36-State/UT panel (`2014–15` to `2025–26`) tracking net Government school closures, Private Unaided expansion, enrolment shares, sub-viable (`<= 30` enrolment) schools, and Primary-to-Secondary supply ratios. |
| 4 | `1A2_zone_and_typology_rollups.csv` | Longitudinal school, enrolment, and teacher supply aggregates rolled up by six Administrative Zones and five Demographic-Fiscal State Typologies. |
| 5 | `1A2_govt_submanagement_audit.csv` | Disaggregation of public schools across Department of Education, Local Body, Tribal Welfare, Ashram, Kendriya Vidyalaya, Navodaya Vidyalaya, and other Government sub-managements. |
| 6 | `1A2_teacher_deployment_and_ptr_inequality.csv` | State-by-management-by-location audit of teacher deployment, mean/median Pupil-Teacher Ratios (PTR), single-teacher schools, RTE PTR violations (`>30:1` Primary / `>35:1` Upper Primary), and professionally qualified teacher shares. |
| 7 | `1A2_infrastructure_digital_and_safety_audit.csv` | Paper availability and functionality of girls' toilets, drinking water, electricity, computers, internet, smart classrooms, ICT labs, secondary science labs, ramps with handrails, and safety infrastructure. |
| 8 | `1A2_school_grant_execution_audit.csv` | Government school composite grant receipts, reported expenditures, unspent balances, and zero-grant school shares across States, locations, and ADP status (`2018–19` to `2025–26`). |
| 9 | `1A2_cohort_survival_and_transition_funnel.csv` | Grade-by-grade enrolment funnels (`Classes 1–12`) and synthetic Class `8 → 9` transition ratios across SC, ST, OBC, Muslim, and CWSN cohorts. |
| 10 | `1A2_repeaters_by_grade_1_to_12.csv` | Grade-wise (`Classes 1–12`) enrolment and repeater rates disaggregated by school management, rural/urban location, and gender. |
| 11 | `1A2_repeaters_rte_section16_audit.csv` | State, management, and ADP audit of elementary (`C1–8`) versus secondary (`C9–10`, `C11–12`) repeater cliffs following the `2019` RTE Section 16 amendment. |
| 12 | `1A2_repeaters_school_composition_proxy.csv` | School-composition proxy comparing repeater rates across single-teacher, sub-viable (`<= 30` students), and high-PTR school cohorts. |
| 13 | `1A2_socioeconomic_category_segregation.csv` | Enrolment concentration of SC, ST, OBC, General, and Muslim students across Government versus Private Unaided schools by Demographic Typology. |
| 14 | `1A2_cwsn_full_parity_audit.csv` | Enrolment parity for Children With Special Needs (CWSN) across Government and Private Unaided schools, exact school-match ramp-with-handrail and accessible toilet coverage, and gender parity. |
| 15 | `1A2_english_medium_flight_2018_26.csv` | Growth in English-medium schools and enrolment across Government, Private Aided, and Private Unaided sectors (`2018–19` to `2025–26`). |
| 16 | `1A2_board_medium_and_streams_stratification.csv` | Secondary and higher-secondary stratification across CBSE, ICSE/CISCE, State Boards, and other boards on PTR, digital facilities, science labs, and safety metrics. |
| 17 | `1A2_hsec_streams_school_gatekeeping_2018_19.csv` | Higher-secondary (`Classes 11–12`) stream availability (`Arts Only`, `Science`, `Commerce`, `All 3 Streams`, `Vocational`) across rural/urban and Government/Private schools (`2018–19`). |
| 18 | `1A2_hsec_streams_student_sociology_2018_19.csv` | Higher-secondary student sorting by academic stream, social category, gender, and school management (`2018–19`). |
| 19 | `1A2_school_vocational_nsqf_gender_audit.csv` | National Skills Qualifications Framework (NSQF) vocational education footprint across upper-primary, secondary, and higher-secondary schools by State, management, and board tier. |
| 20 | `1A2_vocational_stream_gender_2018_19.csv` | Gender composition of higher-secondary vocational stream enrolment by Demographic Typology and rural/urban sector (`2018–19`). |
| 21 | `1A2_aspirational_districts_112_did_audit.csv` | Within-state Difference-in-Differences (DiD) comparing NITI Aayog's 112 Aspirational Districts against same-state non-designated peer districts (`2018–19` to `2025–26`). |
| 22 | `1A2_district_deprivation_bottom100.csv` | Bottom 100 most deprived districts in `2025–26` ranked by a composite standardized supply-deficit index (single-teacher share, RTE PTR violations, missing girls' toilets, internet, and computers) tagged by ADP inclusion status. |
| 23 | `1A2_secondary_rte_era_2010_14_state.csv` | Three-wave RTE-era Secondary & Higher Secondary State panel (`2010–11`, `2012–13`, `2013–14`; 35 States/UTs + printed All India) covering school supply, management shares, PTR/SCR, science labs, electricity/computers, enrolment, GER/NER, transitions, and early Higher Secondary stream shares (Arts/Science/Commerce/Vocational). |

---

## Methodological & Accounting Notes

- **Two-Regime Historical Coverage (`2009–12` vs. `2014–26`):** `2009–10` and `2011–12` rows in `1A2_four_era_policy_scorecard.csv` reflect Official NIEPA DISE Elementary (`Classes 1–8`) archives where Private Aided and Private Unaided schools are pooled together (`coverage_scope = Elementary_Only_C1_8_Pvt_Combined`). All full K–12 consolidation deltas (`-98,112` net Government schools; `+45,994` net Private Unaided schools) are strictly anchored on unit-level `2014–15` to `2025–26` UDISE+ waves.
- **Upstream NIEPA `2011–12` Archive Corrections:** Official `SRC 2011–12` contained a documented one-row upward shift in `govt_enr_4` (including the mid-sheet `INDIA` summary row) and a corrupted `2009–10` `Gtoilet Sch` summary column; both were audited and repaired against underlying component columns (`99.9999%` national enrolment parity; `0` state shares above `100%`).
- **SDMS / Permanent Education Number (PEN) Structural Break (`2023–24`):** Starting in `2023–24`, UDISE+ replaced aggregate school enrolment tallies with individual student-ID deduplication (SDMS/PEN). Longitudinal enrolment comparisons separate pre-SDMS (`2014–22`) from post-SDMS cleanup (`2021–26`).
- **Flagged Administrative Outliers:** Four `2014–15` Karnataka Pre-University College (PUC) rows in `1A2_repeaters_rte_section16_audit.csv` report repeater counts exceeding current-year Class `11–12` enrolment (`rate_c11_12_pct > 100%`) in raw UDISE+ registers and are retained with explicit documentation rather than silently truncated.
- **Management Classification Parity:** Government schools consistently include Department of Education, Tribal/Social Welfare, Local Body, Central Government, and Aided-excluded public sub-managements across all waves; Private Unaided (`code = 5`) is isolated cleanly across `2014–26`.

---

## Data Verification

All 23 CSV files passed automated pre-release verification confirming zero duplicate records, zero unaliased headers, zero all-null columns, zero IEEE-754 floating-point noise, live disk-verified blank-cell counts, and 100% column parity with `1A2_DATA_DICTIONARY.md` and `1A2_DATA_DICTIONARY.csv`.
