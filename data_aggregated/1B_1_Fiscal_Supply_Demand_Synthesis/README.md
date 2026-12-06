# Cross-Institutional Synthesis: Public Finance, School Supply & Household Demand (2009–2026)

**Directory:** `data_aggregated/1B_1_Fiscal_Supply_Demand_Synthesis/`  
**Interactive Public Dashboard:** [View Live Public Dashboard (Looker Studio)](https://datastudio.google.com/reporting/d4ae31b2-a33a-4bd0-9962-27d71ad3c40f/page/ThxEG)  
**Temporal Scope:** Longitudinal fiscal and school-supply panel (`2009–10` to `2025–26`) triangulated with `2014` weighted household education demand benchmarks and constant-price (`2025–26`) CPI inflation floors.  
**Primary Sources:** Strictly public Government of India datasets — RBI *State Finances* (`31` States/UTs with Legislatures), Union Budget & MoSPI National Accounts/CPI deflators, Official NIEPA DISE (`2009–12`) & UDISE+ (`2014–26`), and NSSO 71st Round (`2014`, Schedule 25.2).  
**Column Definitions & Formulas:** See [`1B1_DATA_DICTIONARY.md`](1B1_DATA_DICTIONARY.md) (human-readable) or [`1B1_DATA_DICTIONARY.csv`](1B1_DATA_DICTIONARY.csv) (machine-readable).

---

## File Manifest (8 Cross-Institutional Datasets)

| # | Filename | Analytical Scope |
| :---: | :--- | :--- |
| 1 | `1B1_real_per_govt_student_fiscal_panel.csv` | Five-tier (`National`, `Zone`, `Typology`, `State`) panel crossing real RBI `2202` Revenue & `4202` Capital outlays against both all-recognized and Government+Aided student denominators (`2009–26`), quantifying the `2014–23` Unit-Cost Inflation Wedge, `2025–26` unspent/zero school grants, and cumulative `2018–24` real `4202` capital outlays against digital/lab gains and secondary school distance. |
| 2 | `1B1_niti_aayog_closure_audit_district_panel.csv` | National, Zone, Typology, State, and 612-district consolidation audit (`2014–15` to `2025–26`) classifying every district into a deterministic Four-Quadrant Matrix (`Q1` Structural Abandonment vs. `Q2` Fertility/Contraction vs. `Q3` Dual Expansion vs. `Q4` Public Recovery) alongside pre/post-SDMS enrolment decomposition and NSSO 71st pre-closure exodus ratios. |
| 3 | `1B1_household_oop_coaching_and_fiscal_substitution.csv` | Multi-tier fiscal-to-household substitution panel pairing real `2202` per-Government-student spending and UDISE+ public school quality indicators against NSSO 71st wallet burden, shadow coaching incidence, and `2014 → 2025–26` Constant CPI (`1.6652x`) and GDP-Deflator (`1.5056x`) out-of-pocket floors contrasted with MoSPI NSS 80th Round (`2025`) actuals. |
| 4 | `1B1_secondary_leakage_supply_vs_demand_typology.csv` | Grades `8–10` attrition diagnosis across all 36 States/UTs and 510 qualified districts combining UDISE+ Primary-to-Secondary supply ratios, `C8 → C9` transition proxies, Government `C9–10` repeater cliffs, rural Arts-only gatekeeping, NSSO 71st distance decay (`>= 3 km` / `>= 5 km`), and Block 7 dropout motives into five deterministic failure typologies. |
| 5 | `1B1_gender_caste_cwsn_equity_triangulation.csv` | Multi-tier equity triangulation linking UDISE+ pro-male Private Unaided enrolment gaps (`+6.23 pp` nationally), SC/ST/Muslim Government concentration, and CWSN private rejection (`4.71x`) and ramp/toilet deficits with NSSO 71st within-household brother-versus-sister rupee (`+20.32%` India; `+35.40%` EAG), private-school, and English-medium gaps. |
| 6 | `1B1_nsso71_weighted_gender_dropouts_5tier_adp.csv` | Survey-weighted (`wgt_combined`) Male, Female, Total, and Female-minus-Male gap ever-enrolled dropout rates, overall out-of-school rates, and estimated dropout headcounts (in Lakhs) for Age `6–17` and Age `14–17` across all five geographic tiers plus within-state 112 ADP versus same-state non-ADP peers (`n < 30` district-gender cells masked to blank). |
| 7 | `1B1_dashboard_state_36_master_feed.csv` | Flat, BI-ready 36-State × 9-Wave master feed (`321` rows × `45` columns) uniting RBI fiscal series (`31` legislature states), UDISE+ consolidation & compliance indicators, and NSSO 71st demand & CPI-floor benchmarks. |
| 8 | `1B1_dashboard_district_companion_feed.csv` | Flat, BI-ready 612-district companion feed (`36` columns) enabling National → Zone → State → District drill-down across consolidation quadrants, UDISE+ compliance, and NSSO 71st demand metrics with zero state-duplicated fiscal rows. |

---

## Methodological & Accounting Notes

- **Ecological Boundary Discipline:** RBI fiscal metrics (`2202` Revenue, `4202` Capital, NSDP shares, social-sector crowding out) are joined strictly at `National`, `Zone`, `Typology`, and `State` (`31` States/UTs with Legislatures) grain. District-level files (`1B1_dashboard_district_companion_feed.csv`, district rows of `1B1_niti_aayog_closure_audit_district_panel.csv`) never duplicate state fiscal figures onto districts; non-legislature UTs and Ladakh remain cleanly blank (`NULL`) on RBI fiscal fields.
- **Explicit Basis & Structural-Break Isolation:** All longitudinal fiscal growth rates and unit-cost inflation wedges are computed strictly on audited `Actual` waves (`2014–15` to `2023–24`), keeping `2024–25 RE` and `2025–26 BE` explicitly tagged.
- **Constant CPI Floor Interpretation (`2014 → 2025–26`):** Columns ending in `_2025_26_cpi_floor_rs` scale `2014` NSSO 71st household out-of-pocket costs by the spliced Consumer Price Index (`1.6652x`) strictly as a conservative inflation-adjusted baseline—never as observed `2026` expenditure. Nationally, these conservative floors (`₹7,471` Rural / `₹21,488` Urban) sit below MoSPI's published NSS 80th Round CMS:E (`2025`) actuals (`₹8,382` Rural / `₹23,470` Urban), confirming real education cost escalation above general inflation.
- **Geographic Harmonization & Thin-Cell Masking:** Pre-2019 NSSO 71st `Jammu & Kashmir (Undivided)` is harmonized to `Jammu & Kashmir` for state-level joins, pre-2020 `Dadra & Nagar Haveli` and `Daman & Diu` are aggregated to `Dadra & Nagar Haveli and Daman & Diu` on `2025–26` overlays, and composite `(state_name, canonical_district_key)` matching prevents cross-state same-name district collisions (e.g., Bijapur, Bilaspur, Raigarh). District × Gender dropout cells with unweighted `n < 30` are masked to `NULL` (`low_n_flag = 1`).

---

## Data Verification

All 8 CSV files passed 14-gate pre-release certification confirming zero duplicate rows, zero bad headers, zero all-null columns, zero out-of-range percentages, zero non-canonical state labels, zero floating-point noise, strict separation from private-MoU datasets, and 100% live disk-verified parity with `1B1_DATA_DICTIONARY.md` and `1B1_DATA_DICTIONARY.csv`.
