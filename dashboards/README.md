# Interactive Dashboards — Indian Education Pipeline (2009–2026)

**Directory:** `dashboards/`  
All public dashboards in this directory are powered strictly by open, compliance-verified Government of India datasets (RBI State Finances, Union Budget, Official NIEPA DISE, UDISE+, and NSSO 71st Round). Zero restricted or private-MoU microdata is connected.

---

## Dashboard Index

| # | Dashboard Title | Status | Live Interactive Link | Backing Aggregated Feeds |
| :---: | :--- | :---: | :--- | :--- |
| **1** | **Public Fiscal, School Supply & Household Demand Explorer (`2009–2026`)** | **Live** | [Open in Looker Studio](https://datastudio.google.com/reporting/d4ae31b2-a33a-4bd0-9962-27d71ad3c40f/page/ThxEG) | [`1B1_dashboard_state_36_master_feed.csv`](../data_aggregated/1B_1_Fiscal_Supply_Demand_Synthesis/1B1_dashboard_state_36_master_feed.csv)<br>[`1B1_dashboard_district_companion_feed.csv`](../data_aggregated/1B_1_Fiscal_Supply_Demand_Synthesis/1B1_dashboard_district_companion_feed.csv) |
| **2** | **Higher Education Massification & Graduate Labour-Market Explorer (`2009–2025`)** | *Forthcoming* | Scheduled upcoming release | `AISHE × PLFS / NSSO` cross-institutional feeds |

---

## Dashboard 1 Architecture: Public Fiscal, School Supply & Household Demand Explorer

- **Live Link:** [Launch Interactive Dashboard (Looker Studio)](https://datastudio.google.com/reporting/d4ae31b2-a33a-4bd0-9962-27d71ad3c40f/page/ThxEG)
- **Offline PDF Snapshot:** [`dashboard1_fiscal_supply_demand_2009_2026.pdf`](dashboard1_fiscal_supply_demand_2009_2026.pdf)
- **Geographic Grain & Ecological Guardrails:**
  - **State & National Panels (`State_Master_Feed`, `321` rows × `45` cols):** Covers all 36 States/UTs across 9 waves (`2009–10`, `2011–12`, and `2012–13` Official DISE Elementary + `2014–15` through `2025–26` unit-level K–12 UDISE+). RBI State Finance metrics (`2202` Revenue, `4202` Capital, NSDP shares, and social-sector crowding out) are strictly isolated to the `31` States/UTs with Legislatures.
  - **District Drill-Down Panels (`District_Companion_Feed`, `612` matched districts × `36` cols):** Tracks `2014–15 → 2025–26` Four-Quadrant school consolidation (`Q1` Structural Abandonment: `308` districts / `50.33%`; `Q2` Fertility/Contraction: `185` districts / `30.23%`), UDISE+ compliance (`<=30` sub-viable schools, single-teacher share, RTE PTR violations, repeater cliffs), NSSO 71st household demand benchmarks, and `112` Aspirational Districts Programme (ADP) comparisons—with zero state-duplicated fiscal rows.
- **Data Dictionary & Methodology:** Full column definitions, inflation-deflator splice factors (`1.6652x` CPI-Combined constant floor vs. MoSPI NSS 80th `2025` actuals), and `n < 30` reliability masking rules are documented in [`1B1_DATA_DICTIONARY.md`](../data_aggregated/1B_1_Fiscal_Supply_Demand_Synthesis/1B1_DATA_DICTIONARY.md).

---

## Dashboard Visual Previews

### Page 1 — State Revenue vs. Capital Outlay & Treasury Choke
![Dashboard 1 — Page 1](assets/dashboard1_page_1.png)

### Page 2 — 17-Year Enrolment Trajectory & Public School Vulnerability
![Dashboard 1 — Page 2](assets/dashboard1_page_2.png)

### Page 3 — 612-District Consolidation & Fertility-Decline Audit
![Dashboard 1 — Page 3](assets/dashboard1_page_3.png)

### Page 4 — Secondary Leakage, 2025–26 CPI Cost Floor & ADP Equity
![Dashboard 1 — Page 4](assets/dashboard1_page_4.png)

### Page 5 — Sources & Methodology
![Dashboard 1 — Page 5](assets/dashboard1_page_5.png)
