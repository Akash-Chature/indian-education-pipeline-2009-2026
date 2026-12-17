# Tertiary Capacity, Labour Conversion & Closed-Loop Education Pipeline (`2009–2026`)

Public, pre-aggregated cross-institutional synthesis uniting **AISHE (`2011–12` to `2023–24`)**, **PLFS / NSSO (`2009–10` to `2025`, Visit-1 weighted)**, **UDISE+ (`2009–26`, strict `C1–12` denominators)**, **NSSO 71st Round (`2014`)**, and **Union Budget & RBI State Finances (`2009–26`, 31 legislature States/UTs)**.

* **Files:** `10` certified CSV datasets + paired [`1B2_DATA_DICTIONARY.md`](1B2_DATA_DICTIONARY.md) & [`1B2_DATA_DICTIONARY.csv`](1B2_DATA_DICTIONARY.csv) (`379` documented columns).
* **Methodological Guardrails:** Zero cross-border placement-rate ratios; Regular-Only GER reported alongside Total GER; importing/HQ hubs (`Delhi`, `Chandigarh`, `Puducherry`, `Goa`) flagged explicitly; all PLFS metrics pair Usual Principal Status (`PS`) and Usual Status (`PS+SS`) with `NCO`/`NIC` anchored strictly on `PS` workers; `n < 30` thin cells masked in district feeds; zero state-duplicated RBI or `2023–24` AISHE figures broadcast onto district rows.

## Dataset Manifest

| File | Scope & Analytical Focus |
| :--- | :--- |
| `1B2_01_four_tier_hei_fiscal_subsidy_and_capacity.csv` | 4-Tier HEI hierarchy (`2011–24`), federal subsidy gap (`₹3,40,988`/INI student vs. `₹91.84` Central RUSA/PM-USHA per State Public student), and 31-state CapEx vs. Private/ODL spillover correlations. |
| `1B2_02_major_and_minor_streams_gender_evolution_2011_24.csv` | Complete major programmes (`T-11`/`T-34`) and all UG/PG/Ph.D. leaf sub-disciplines (`T-12`/`T-13`/`T-35`/`T-36`), female stream concentration (`Top-3`/`Top-5`/`HHI`), and out-turn efficiency. |
| `1B2_03_degree_track_to_labour_conversion_and_state_roi.csv` | 7-track PLFS credential conversion (`2009–25`, 4-tier NCO + 6-sector NIC) and 36-state stream specialization vs. strict `C1–12` fiscal absorption audit. |
| `1B2_04_public_queueing_vs_private_absorption_age_scarring.csv` | Age-cohort (`20–24` → `35–44`) public-sector queueing index (`NIC 84–88 ÷ Private Modern Services`), prolonged studying (Code `91`), and late-20s to early-30s scarring deltas. |
| `1B2_05_rural_urban_social_gender_equity_cradle_to_career.csv` | Rural vs. Urban × Social Group × Gender graduate stratification, female GPI-to-salaried conversion cliff (`31.24%` GER / `1.08` GPI vs. `6.85%` salaried WPR), and Minority/Caste/PwD disappearance funnel. |
| `1B2_06_vocational_roi_vs_supply_and_gig_orange_absorption.csv` | MSDE fiscal proxy, UDISE+ NSQF school supply, controlled Formal Vocational ROI (`+19.64 pp` salaried lift inside Sec/HSec; `+13.89 pp` inside Grad+), and Gig/Orange economy shares. |
| `1B2_07_closed_loop_36state_pipeline_bottleneck_scorecard.csv` | 4-node closed-loop stress z-score scorecard across all 36 States/UTs, 6 Zones, and 4 Typologies assigning each state's binding pipeline bottleneck. |
| `1B2_08_four_agency_district_cradle_to_career_adp_audit.csv` | Public 4-agency district overlap (`UDISE+ 2025–26` × `NSSO 71st 2014` × `AISHE 2011–12 T-40` × `PLFS 2025`) isolating `3+/4` failing districts outside the 112 Aspirational Districts Programme (`9/18` excluded). |
| `1B2_09a_dashboard2_state_36_pipeline_feed.csv` | BI-ready State × Wave longitudinal master feed aligned 1:1 with `1B2_07`, `1B2_01`, and strict `C1–12` fiscal benchmarks. |
| `1B2_09b_dashboard2_district_pipeline_feed.csv` | Strictly district-grain BI companion feed (`n < 30` masked; zero state-duplicated RBI or `2023–24` AISHE rows). |
