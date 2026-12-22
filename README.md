# Two Decades of the Indian Education Pipeline (2009–2026)

**Structural Policy Shifts, Public Finance Realities, Foundational Outcomes, and Labor-Market Absorption**

**Author:** Akash Kumar Chature | **Publication:** *State & Signal* ([statesignal.substack.com](https://statesignal.substack.com))  
**Repository Scope:** Open-science research architecture, canonical multi-agency schemas, reproducible methodology documentation, and compliance-verified aggregated benchmarks.  
**Live Interactive Dashboard:** [Indian Education System — Public Fiscal, Supply & Demand Explorer (Looker Studio)](https://datastudio.google.com/reporting/d4ae31b2-a33a-4bd0-9962-27d71ad3c40f/page/ThxEG)

---

## 1. Project Overview

Indian education and human-capital debates rarely suffer from a shortage of opinions; they suffer from fragmented data. Treasury budgets track rupees allocated, administrative school censuses record physical inputs and registers, household surveys capture private spending and school distance, and labour surveys summarize headline workforce participation—yet these datasets are almost never examined within a single analytical system.

This longitudinal study harmonizes **20M+ official records** across **six national datasets** (`2009–2026`) in a local DuckDB and Parquet analytical architecture, evaluated across **four chronological policy eras**:

1. **RTE Era (`2009–2014`):** Universal access expansion under the Right to Education Act and society-routed Centrally Sponsored Schemes.
2. **Pre-COVID Benchmark (`2014–2019`):** State-treasury grant routing (`3601`), Plan/Non-Plan budget merger, and private unaided expansion.
3. **Post-COVID & Pre-NEP (`2020–2023`):** Pandemic disruption, temporary public-school return, and student-registry deduplication.
4. **Post-NEP Era (`2024–2026`):** School consolidation, foundational learning recovery, tertiary massification, and current labour-market realities.

For the full conceptual blueprint, institutional blind-spot matrix, and cross-agency transmission chains, see [`docs/research_framework.md`](docs/research_framework.md).

---

## 2. Six-Dataset Architecture & Publication Status

### Single-Agency Baseline Audits

| # | Dataset / Institutional Source | Coverage & Scope | Repository Status | Directory & Documentation |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **Macro-Financial** (Union Budget 4-Ministry SBE + RBI State Finances) | FY `2009–10` to `2025–26` (10 waves; 31 States/UTs; 4-ministry R&D/skilling through `2026–27` BE) | **Available** (`10` CSVs + Dictionary) | [`data_aggregated/1A_1_Macro_Financial/`](data_aggregated/1A_1_Macro_Financial/) |
| **2** | **UDISE+ / Official DISE** (Ministry of Education & NIEPA School Census) | FY `2009–14` (Official DISE Elem. DRCs + `2010–14` Sec. Flash) + `2014–15` to `2025–26` (K–12; `12.1M+` school records) | **Available** (`23` CSVs + Dictionary) | [`data_aggregated/1A_2_UDISE_Supply/`](data_aggregated/1A_2_UDISE_Supply/) |
| **3** | **ASER Rural Microdata** (ASER Centre Research MoU) | `2009–2024` (6 rural waves; 3.50M household/child/school audit records) | **Pending Institutional Review** | Held offline pending formal ASER Centre pre-publication clearance |
| **4** | **NSSO 71st Round** (MoSPI Schedule 25.2: Education) | Jan–Jun `2014` Cross-Section (`470,266` records: `65.9k` households, `93.5k` students, `639` districts) | **Available** (`12` CSVs + Dictionary) | [`data_aggregated/1A_4_NSSO71_Demand/`](data_aggregated/1A_4_NSSO71_Demand/) |
| **5** | **AISHE** (Ministry of Education Higher Education Census) | FY `2011–12` to `2023–24` (7 waves across 8 canonical tables; `279,599` records) | **Available** (`12` CSVs + Dictionary) | [`data_aggregated/1A_5_AISHE_HigherEd/`](data_aggregated/1A_5_AISHE_HigherEd/) |
| **6** | **PLFS & NSSO** (MoSPI 66th/68th Rounds + PLFS) | `2009–10` to `2025` (6 waves; `4,111,292` records: `778k` households, `3.33M` individuals) | **Available** (`12` CSVs + Dictionary) | [`data_aggregated/1A_6_PLFS_Labour/`](data_aggregated/1A_6_PLFS_Labour/) |

### Cross-Institutional Synthesis Modules

| Module | Integrated Public Sources | Analytical Scope | Repository Status | Directory & Documentation |
| :---: | :--- | :--- | :--- | :--- |
| **1B.1** | **RBI State Finances × UDISE+/DISE × NSSO 71st** | Unit-cost inflation, 612-district NITI Aayog closure audit, shadow household substitution & `2025–26` CPI floors, Grades `8–10` leakage typology, equity & weighted gender dropouts, and Looker Studio feeds | **Available** (`8` CSVs + Dictionary) | [`data_aggregated/1B_1_Fiscal_Supply_Demand_Synthesis/`](data_aggregated/1B_1_Fiscal_Supply_Demand_Synthesis/) |
| **1B.2** | **AISHE × PLFS / NSSO × UDISE+ × RBI** | 4-Tier HEI subsidy inversion, major/minor streams, 7-track credential conversion, public-sector queueing, vocational ROI, 36-state closed-loop bottlenecks & 4-agency district ADP audit (`2009–2026`) | **Available** (`10` CSVs + Dictionary) | [`data_aggregated/1B_2_Tertiary_Labour_Pipeline/`](data_aggregated/1B_2_Tertiary_Labour_Pipeline/) |
| **1B.3** | **MCA Section 135 CSR × RBI × UDISE+ × 4-Agency Audit** | 11-year CSR Learning Cluster evolution (`2014–25`), scale vs. State `4202` CapEx, corporate-HQ vs. Youthful EAG/ADP/CWSN misallocation & deprivation rank tests | **Available** (`4` CSVs + Dictionary) | [`data_aggregated/1B_3_CSR_Education_Overlay/`](data_aggregated/1B_3_CSR_Education_Overlay/) |

---

## 3. Published Aggregated Benchmarks (91 CSVs & 8 Data Dictionaries)

Universal column naming rules, unit conventions, and cross-dataset usage guidelines are documented in [`docs/output_dictionary_index.md`](docs/output_dictionary_index.md).

### A. Public Finance & Education Expenditure — [`data_aggregated/1A_1_Macro_Financial/`](data_aggregated/1A_1_Macro_Financial/)
*Manifest:* [`README.md`](data_aggregated/1A_1_Macro_Financial/README.md) | *Dictionary:* [`1A1_DATA_DICTIONARY.md`](data_aggregated/1A_1_Macro_Financial/1A1_DATA_DICTIONARY.md)
- **Stagnant GDP Effort vs. NEP 2020's 6% Target:** Consolidated net public education expenditure (Union Ministry of Education plus 31 States/UTs with Legislatures, strictly netting out Central Grants-in-Aid under Major Heads `3601 + 3602`) peaked at **3.23% of published GDP** in `FY 2011–12` and stood at **2.76%** in `FY 2023–24` Actual (`2.84%` in `FY 2025–26` RE/BE).
- **Nominal Expansion vs. Real Purchasing Power:** Nominal consolidated spending grew **4.02x** (`₹1,98,426 Cr` in `FY 2009–10` to `₹7,98,469 Cr` in `FY 2023–24` Actual), whereas constant-price (`2011–12` base) purchasing power expanded **1.98x** using the spliced GDP deflator and **1.70x** using CPI-Combined.
- **State Social-Sector Crowding Out:** Across all 31 States/UTs, education's share of State Social Sector budgets fell **-6.48 pp** in audited actuals (`46.08%` in `FY 2009–10` to `39.60%` in `FY 2023–24`) and **-10.19 pp** into `FY 2025–26` BE (`35.89%`).
- **Four-Ministry Innovation, Skilling & R&D Squeeze:** Across Ministry of Education Digital/NEP/R&D, MSDE, NITI Aayog AIM, and DST, combined real audited actual outlays declined **-4.34%** between `FY 2018–19` (`₹6,309.8 Cr`) and `FY 2024–25` (`₹6,036.0 Cr`, constant `2011–12` prices), masked by `₹46,940.1 Cr` (`FY 2026–27` BE) headline estimates amid steep mid-year Revised Estimate cuts.

### B. School Supply, Infrastructure & Consolidation (`FY 2009–10` to `2025–26`) — [`data_aggregated/1A_2_UDISE_Supply/`](data_aggregated/1A_2_UDISE_Supply/)
*Manifest:* [`README.md`](data_aggregated/1A_2_UDISE_Supply/README.md) | *Dictionary:* [`1A2_DATA_DICTIONARY.md`](data_aggregated/1A_2_UDISE_Supply/1A2_DATA_DICTIONARY.md)
- **Net Public Contraction vs. Private Unaided Expansion (`2014–15` → `2025–26`):** Verified unit-level K–12 UDISE+ microdata tracks **-98,112 net Government schools** (`1,106,879` to `1,008,767`) alongside **+45,994 net Private Unaided schools** (`295,695` to `341,689`). Youthful EAG states accounted for `-70,998` Government closures while adding `+39,493` Private Unaided schools.
- **Seventeen-Year Elementary-to-K–12 Arc:** Restored Official NIEPA DISE Elementary baselines (`1,303,812` schools / `188.04M` `C1–8` enrolment in `2009–10`; `1,412,178` schools / `199.05M` in `2011–12`) connect seamlessly into K–12 UDISE+ (`256.62M` in `2014–15` to `232.31M` in `2025–26` following `2023–24` SDMS/PEN deduplication), with Government K–12 enrolment share declining from **55.35%** to **50.02%**.
- **Paper Compliance vs. Secondary Repeater Cliff & CWSN Exclusion:** Paper functional girls' toilets rose from **58.93%** (`2009–10`) to **94.60%** (`2025–26`) and electricity from **46.76%** (`2011–12`) to **93.52%**. Following the `2019` RTE Section 16 amendment, Class `9–10` repeaters rose to **5.12%** overall (**8.03%** in Government schools). Private Unaided schools show a **+6.23 pp** pro-male enrolment gap and enroll CWSN at a **4.71x** lower share than Government schools, while **32.91%** of schools enrolling CWSN still lack ramps with handrails.
- **112 Aspirational Districts (`2018–26` Within-State DiD):** ADP districts achieved **+7.14 pp** faster internet catch-up than same-state peers, but experienced **-1.44 pp** steeper Government school contraction and **+1.35 pp** wider RTE PTR violation gaps.

### C. Household Education Demand & Costs (`2014` Cross-Section) — [`data_aggregated/1A_4_NSSO71_Demand/`](data_aggregated/1A_4_NSSO71_Demand/)
*Manifest:* [`README.md`](data_aggregated/1A_4_NSSO71_Demand/README.md) | *Dictionary:* [`1A4_DATA_DICTIONARY.md`](data_aggregated/1A_4_NSSO71_Demand/1A4_DATA_DICTIONARY.md)
- **Household Wallet Burden & Private Cost Shock:** Across `49,170` student households (`wgt_combined`-weighted), families allocated **17.39%** of total annual household consumption to education (`13.35%` Rural, `22.94%` Urban). Moving from Government-only (`7.18%`, `₹5,544`) to Any Private Unaided (`25.51%`, `₹32,933`) multiplied wallet share **3.55x**; **99.87%** of government students reporting free education still incurred positive out-of-pocket costs (`₹1,807`/year mean).
- **Remedial Shadow Coaching & Hidden Markets:** **25.92%** of students took paid private coaching (**89.17%** citing *"Augmenting basic education"*, peaking at `56.22%` in East Zone); **11.33%** of General Private Unaided students (`30.47%` East) attended unrecognized schools; English-medium schooling carried a **6.30x** fee differential (`₹24,743` vs. `₹3,926` for home-language vernacular).
- **Distance Decay & Intra-Household Gender Allocation:** Secondary school distance (`< 1 km` to `>= 5 km`) lowered Rural Female (`14–17`) attendance by **-12.81 pp** (`76.95%` to `64.14%`). Within-household fixed effects across same-stage Classes 1–12 mixed-gender homes (`n = 13,275`) reveal **+14.79%** (`+₹819`/year) higher spending on sons (`+20.32%` across all mixed-gender student households; `Youthful EAG +35.40%`).

### D. Higher Education Capacity & Equity (`FY 2011–12` to `2023–24`) — [`data_aggregated/1A_5_AISHE_HigherEd/`](data_aggregated/1A_5_AISHE_HigherEd/)
*Manifest:* [`README.md`](data_aggregated/1A_5_AISHE_HigherEd/README.md) | *Dictionary:* [`1A5_DATA_DICTIONARY.md`](data_aggregated/1A_5_AISHE_HigherEd/1A5_DATA_DICTIONARY.md)
- **Institutional Privatization Shift:** Total enrolment grew from **2.92 Cr** to **4.50 Cr** (`GER 20.80` to `30.02`, `GPI 0.88` to `1.08`), while State Private Universities (**464**) overtook State Public Universities (**462**) and Private Unaided Colleges reached **32,513** (**78.46%** of new colleges in `2023–24`) at less than half the average student scale of government colleges (`486` vs. `1,119`).
- **Distance Learning & Discipline Sorting:** Open & Distance Learning (`4.40M`) accounted for **40.56%** of university-level enrolment, inflating Delhi's headline GER by **+31.36 pp**. Broad STEM female representation (**46.13%**) reflects high shares in Medical (**57.40%**) and Pure Science (**55.41%**) alongside **31.26%** in Engineering & Technology, while `B.A.` enrolment expanded to **13.30M**.
- **Premier Institutions & Faculty Glass Ceiling:** Across Institutes of National Importance (`159` campuses), female student share rose **+10.52 pp** (`19.64%` to `30.16%`), while implied PTR widened (`14.04` to `17.79`), Full Professor share fell **-9.28 pp**, and national Ph.D. share fell to **13.39%**. Nationally, the female Professor-minus-Assistant Professor gap remained unchanged across 12 years (`-14.06 pp` to `-14.04 pp`).

### E. Labour-Market Absorption (`2009–10` to `2025`) — [`data_aggregated/1A_6_PLFS_Labour/`](data_aggregated/1A_6_PLFS_Labour/)
*Manifest:* [`README.md`](data_aggregated/1A_6_PLFS_Labour/README.md) | *Dictionary:* [`1A6_DATA_DICTIONARY.md`](data_aggregated/1A_6_PLFS_Labour/1A6_DATA_DICTIONARY.md)
- **Headline Expansion vs. Job Quality:** Between `2018–19` and `2025`, Age 15+ Usual Status (`PS+SS`) WPR climbed **+10.12 pp** (`47.31%` to `57.43%`) and UR declined to **3.11%**, yet Regular Salaried employment share remained flat (`23.81%` to `23.64%`). **79.39%** of the `+15.53 pp` female WPR surge derived from Own-Account and Unpaid Family work (`84.40%` in Rural India), whereas Diploma-holding women posted the highest salaried conversion (`69.1%` of post-2018 gains).
- **Graduate Over-Qualification & Vocational Payoff:** Unemployment peaks among Graduates (**11.18%**), and **30.52%** of employed Graduates (`+5.85 pp` since `2018–19`) work in low-skill occupations (`NCO 6–9`), led by Uttar Pradesh (`50.35%`) and Bihar (`43.10%`). Holding general education constant in `2025`, Formal Vocational Training lifts Secondary/Higher Secondary regular salaried share by **+17.99 pp** and reduces Diploma/Graduate+ unemployment by **-6.72 pp**.
- **Youth NEET, Working Students & Modern Services:** Youth (`15–29`) NEET stood at **25.85%** in `2025` (dominated by Domestic Duties for young women and Unemployed Searching for young men). Working youth students rose `2.54x` since `2018–19` to **4.16M** (`87.22%` unpaid family helpers in Rural `Q1` vs. `45.6%–45.7%` regular salaried in Urban `Q4–Q5`). Non-salaried gig-exposed proxy workers reached **21.24M** alongside **5.99M** in the Orange/Creative Economy.

### F. Cross-Institutional Synthesis: Fiscal, Supply & Demand (`2009–2026`) — [`data_aggregated/1B_1_Fiscal_Supply_Demand_Synthesis/`](data_aggregated/1B_1_Fiscal_Supply_Demand_Synthesis/)
*Manifest:* [`README.md`](data_aggregated/1B_1_Fiscal_Supply_Demand_Synthesis/README.md) | *Dictionary:* [`1B1_DATA_DICTIONARY.md`](data_aggregated/1B_1_Fiscal_Supply_Demand_Synthesis/1B1_DATA_DICTIONARY.md)
- **Four-Quadrant District Closure Audit (`612` Matched Districts, `2014–15` → `2025–26`):** **50.33%** (`308` districts) experienced **Q1: Structural Abandonment** (*Government schools down while Private Unaided schools expanded simultaneously*) versus **30.23%** (`185`) in **Q2: Fertility / Contraction**. The pattern inverts sharply across demographic regimes: Youthful EAG states are **62.74% Q1** (`165/263` districts; **9.46x** pre-closure NSSO 71st Govt→Private exodus ratio), whereas Ageing South + Goa is **52.73% Q2** (`58/110` districts; **2.61x** exodus ratio).
- **Unit-Cost Inflation Trap & Treasury Choke (`2014–15` → `2023–24` Actuals):** Public enrolment shrinkage inflated real revenue spend per remaining Government+Aided student far faster than per-all-student spend across **27 of 31 RBI states** (national wedge **+7.71 pp**; median **₹34,297/student**), peaking at **+71.96 pp** in Nagaland, **+43.71 pp** in Arunachal Pradesh, **+35.18 pp** in Sikkim, **+24.53 pp** in Tamil Nadu, and **+23.15 pp** in Uttarakhand (with **+21.23 pp** in Telangana and **+18.48 pp** in Bihar; only 4 states negative, led by Uttar Pradesh at **-14.04 pp** and Kerala at **-8.74 pp**), while **205,576** government schools received **₹0** composite grants and **₹1,539.32 Cr** (~25% of received volume) sat unspent in `2025–26`.
- **Defensive Household Tax & `2025–26` Constant CPI Floor:** Scaling `2014` NSSO 71st out-of-pocket costs by the spliced CPI (`1.6652x`) yields conservative `2025–26` floors of **₹7,471 Rural** and **₹21,488 Urban**—sitting below MoSPI's NSS 80th Round CMS:E (`2025`) actuals (`₹8,382` Rural / `₹23,470` Urban). Higher state real `2202`/Govt-student spend correlates negatively with private coaching incidence (`Spearman rho = -0.448`, `n = 31`), while district RTE PTR violations correlate positively with paid coaching (`rho = +0.284`, `n = 511`).
- **Secondary Leakage & Weighted ADP Gender Dropout Penalty:** Across `510` qualified districts, **231 (`45.3%`)** fail simultaneously on supply distance, household cost/work, and academic repeater walls (*Multi-Failure*). Weighted NSSO 71st Age `14–17` ever-enrolled dropouts total **161.98 Lakh** (`19.70%` Male / `19.82%` Female); inside the `112` ADP districts, female secondary dropout rises to **25.47%** (`+3.59 pp` above ADP boys vs. `+1.15 pp` in same-state non-ADP peers; ADP overall OOS `28.65%` vs. `23.07%`).


### G. Cross-Institutional Synthesis: Tertiary Capacity, Labour Conversion & Closed-Loop Pipeline (`2009–2026`) — [`data_aggregated/1B_2_Tertiary_Labour_Pipeline/`](data_aggregated/1B_2_Tertiary_Labour_Pipeline/)
*Manifest:* [`README.md`](data_aggregated/1B_2_Tertiary_Labour_Pipeline/README.md) | *Dictionary:* [`1B2_DATA_DICTIONARY.md`](data_aggregated/1B_2_Tertiary_Labour_Pipeline/1B2_DATA_DICTIONARY.md)
- **Four-Tier HEI Federal Subsidy Inversion (`2023–24`):** Central nominal funding concentrates **₹3,40,988/student** on Premier INIs (`0.93%` of HE enrolment) and **₹1,57,586/student** on Central Universities (`4.65%`), versus **₹91.84/student** in Central RUSA/PM-USHA grants across State Public Universities & Govt/Aided Colleges (`45.02%` of HE enrolment), while Private/Deemed institutions hold **42.67%** of enrolment and **36.67%** of all Ph.D. seats.
- **Credential-to-Labour Conversion, Public Queueing & Vocational ROI (`2025` PLFS):** Engineering (`81.52%` salaried, `70.32%` NCO 1–2) and Medicine (`70.69%` NCO 1–2, `7.25%` UR) contrast sharply with General Graduates (`47.58%` salaried, `35.38%` NCO 6–9 over-qualified; **48.91%** among Rural Graduates). By age `30–34`, public-sector queueing indices (`NIC 84–88 ÷ Private Modern Services`) stay high in North-East & Hill (`2.94`), Rural India (`1.87`), and Youthful EAG (`1.73`) vs. Ageing South + Goa (`0.59`). Controlled Formal Vocational training lifts regular salaried shares by **+19.64 pp** inside Sec/HSec and **+13.89 pp** inside Graduate+.
- **Gender & Social Disappearance Funnel:** Despite Female GER reaching **31.24%** (`GPI = 1.08`), Female `15+` regular salaried WPR sits at **6.85%** (`3.37%` in Youthful EAG), with **79.40%** of the `2018–25` female WPR rise coming from unpaid/own-account work. K–12 to HE survival ratios drop sharply for **Muslim** (`16.12% → 5.01%`, `0.31x`) and **CWSN/PwD** (`0.93% → 0.12%`, `0.13x`) learners.
- **Closed-Loop 36-State Bottlenecks & 4-Agency District ADP Exclusion:** Five states sit in a **Multi-Node Structural Trap** (`Jharkhand`, `Bihar`, `Uttar Pradesh`, `Assam`, `Odisha`), while **9 of 18 (`50.0%`)** districts failing `3+/4` public agencies (`UDISE+ × NSSO 71st × AISHE T-40 × PLFS 2025`) sit outside NITI Aayog's 112 Aspirational Districts list, led by `4/4` East Garo Hills (Meghalaya).


### H. Cross-Institutional Overlay: Corporate Social Responsibility (`MCA Section 135`, `FY 2014–25`) — [`data_aggregated/1B_3_CSR_Education_Overlay/`](data_aggregated/1B_3_CSR_Education_Overlay/)
*Manifest:* [`README.md`](data_aggregated/1B_3_CSR_Education_Overlay/README.md) | *Dictionary:* [`1B3_DATA_DICTIONARY.md`](data_aggregated/1B_3_CSR_Education_Overlay/1B3_DATA_DICTIONARY.md)
- **Scale & Disclosure Evolution (`FY 2014–15` → `2024–25`):** Cumulative Learning Cluster CSR (Education `₹80,554.50 Cr`, Vocational Skills `₹9,883.24 Cr`, Special Education `₹2,417.45 Cr`) totaled **₹92,855.19 Cr** (`35.35%` of `₹2,62,655.35 Cr` All-Sector CSR), growing **3.75x in constant `2011–12` rupees** (`₹2,455.39 Cr` to `₹9,207.66 Cr`; nominal `₹16,245.94 Cr` in `FY 2024–25`). Geographic disclosure tightened sharply in `FY 2024–25`, with state-unallocated (`Pan-India`) shares falling from `24.33%` (`FY 2023–24`) to **2.14%** and district-unclassified shares dropping from `35.34%` to **8.79%** (11-year average `48.05%`).
- **Macro Rounding Error vs. State Capital Outlay Rival (`FY 2023–24` Audited Actuals):** Nationally across 31 RBI states, state-allocated Learning Cluster CSR (`₹10,819.88 Cr`) equals just **1.51%** of total state education expenditure (`2.00%` incl. Pan-India)—confirming CSR cannot substitute for public teacher payrolls—yet reaches **30.18%** of combined state Major Head `4202` capital outlay (`40.03%` incl. Pan-India). In capital-starved industrial hubs, CSR rivals or dwarfs state CapEx: **Maharashtra `562.56%`** (`₹2,634.36 Cr` CSR vs. `₹468.28 Cr` state `4202` CapEx), **Manipur `109.50%`**, **Delhi `101.01%`**, **Karnataka `94.67%`**, and **Tamil Nadu `88.59%`**.
- **Corporate-HQ Misallocation vs. Educational Need & CWSN Exclusion:** Top-5 Corporate-HQ states (`Maharashtra`, `Karnataka`, `Gujarat`, `Tamil Nadu`, `Delhi`) absorbed **59.59%** (`₹42,648.35 Cr`) of all state-allocated Learning Cluster CSR while educating just **25.23%** of India's `C1–12` students (**₹7,278/student**, `2.36x` equity ratio). By contrast, all 8 Youthful EAG states combined (`48.30%` of students) received **19.95%** (`₹14,279.05 Cr`, **₹1,273/student**—`5.72x` less per student, and less in aggregate than Maharashtra alone at `₹18,339.93 Cr`). Across matched districts, CSR correlates negatively with multi-agency deprivation (`Spearman rho = -0.24`, `p < 0.001`, `n = 822`) and PLFS labour stress (`rho = -0.19`, `p < 0.001`, `n = 753`): the 112 Aspirational Districts received **₹908/student** vs. **₹1,756/student** in same-state non-ADP peers, the Bottom-100 most deprived districts received just **1.15%** (`₹1,070.28 Cr`) of national Learning Cluster CSR, and the 9 excluded non-ADP `3+/4` failing districts received **₹33.13 Cr (`0.04%`)** over 11 years. Special Education CSR (`2.60%` of Learning Cluster) ranged from **₹45,273/CWSN student** in Haryana to **₹331/CWSN student** in Bihar (`136.8x` gap). *(Caveat: MCA Section 135 reflects self-reported corporate disbursements rather than audited learning outcomes.)*

---

## 4. Repository Structure

```text
indian-education-pipeline-2009-2026/
├── briefs_and_outputs/
│   └── Policy_Audit1.pdf
├── dashboards/
│   ├── assets/  # 11 files
│   │   ├── dashboard1_page_1.png
│   │   ├── dashboard1_page_2.png
│   │   ├── dashboard1_page_3.png
│   │   ├── dashboard1_page_4.png
│   │   ├── dashboard1_page_5.png
│   │   ├── dashboard2_page1_hei_subsidy_ger.png
│   │   ├── dashboard2_page2_labour_arc_degree_roi.png
│   │   ├── dashboard2_page3_pipeline_stress_coaching.png
│   │   ├── dashboard2_page4_district_4agency_adp.png
│   │   ├── dashboard2_page5_csr_capex_equity.png
│   │   └── dashboard2_page6_methodology_guardrails.png
│   ├── dashboard1_fiscal_supply_demand_2009_2026.pdf
│   ├── Dashboard2_Higher_Education_Labour_CSR_2009_2025.pdf
│   └── README.md
├── data_aggregated/
│   ├── 1A_1_Macro_Financial/  # 10 CSVs + paired Data Dictionary (.csv/.md)
│   ├── 1A_2_UDISE_Supply/  # 23 CSVs + paired Data Dictionary (.csv/.md)
│   ├── 1A_4_NSSO71_Demand/  # 12 CSVs + paired Data Dictionary (.csv/.md)
│   ├── 1A_5_AISHE_HigherEd/  # 12 CSVs + paired Data Dictionary (.csv/.md)
│   ├── 1A_6_PLFS_Labour/  # 12 CSVs + paired Data Dictionary (.csv/.md)
│   ├── 1B_1_Fiscal_Supply_Demand_Synthesis/  # 8 CSVs + paired Data Dictionary (.csv/.md)
│   ├── 1B_2_Tertiary_Labour_Pipeline/  # 10 CSVs + paired Data Dictionary (.csv/.md)
│   └── 1B_3_CSR_Education_Overlay/  # 4 CSVs + paired Data Dictionary (.csv/.md)
├── docs/
│   ├── data_dictionary.md
│   ├── output_dictionary_index.md
│   └── research_framework.md
├── sql/
│   ├── stage_1a_baselines/  # 0 files
│   └── stage_1b_cross_modules/  # 0 files
├── DATA_GOVERNANCE_AND_MOU.md
├── LICENSE
└── README.md
```

---

## 5. Data Governance, MoU Compliance & Methodological Disclosures

Full licensing, attribution, and privacy rules are documented in [`DATA_GOVERNANCE_AND_MOU.md`](DATA_GOVERNANCE_AND_MOU.md). **No unit-level microdata (ASER, NSSO, PLFS) or raw `.duckdb`/`.parquet` database files are stored or redistributed in this repository.**

- **Macro-Financial Accounting (`1A_1_Macro_Financial`):** Union totals are strictly Net-of-Recoveries (deducting PSK/MUSK reserve-fund double-counting), consolidated national series net out intergovernmental grants (`3601 + 3602`), and every table retains explicit `Actual` / `RE` / `BE` accounting-basis columns.
- **School Supply & Historical Scope (`1A_2_UDISE_Supply`):** Combines verified Official NIEPA DISE Elementary (`2009–10`, `2011–12`, `Classes 1–8` combined Private) baselines with unit-level K–12 UDISE+ (`2014–15` to `2025–26`); all K–12 consolidation deltas are anchored strictly on `2014–26`, and pre/post-SDMS (`2023–24`) enrolment changes are separated explicitly.
- **NSSO 71st Round Safeguards (`1A_4_NSSO71_Demand`):** Strictly a January–June `2014` cross-section. `hostel_exp` (`1–35`) records the Hostel Destination State/UT code (excluded from rupee wallet burden and used for inter-state migration); `nature_inst` was canvassed strictly for General Private Unaided students (dual denominators reported); `402` of `639` districts meet the `n >= 30` ranking gate.
- **AISHE Provenance & Population Break (`1A_5_AISHE_HigherEd`):** Each metric draws from a single authoritative `(source_table, response_type)` excluding multi-year retrospective series (`T-40..T-52`). From `2021–22` onward, GER denominators incorporate MoE's revised `2020` `18–23` population projection (`+10.12M` step, explicitly flagged); raw `Tamilnadu` spellings are normalized to `Tamil Nadu`; mode disaggregation for Foreign Students and Out-turn and tuition fees are not canvassed in AISHE.
- **PLFS / NSSO Frame & Activity Rules (`1A_6_PLFS_Labour`):** Uses First-Visit (`V1`) schedules weighted by `final_weight`. Calendar Year `2025` reflects MoSPI's expanded `270,472`-household / `764`-district frame (`revamped_2025_sample_flag = 1`). Occupation (`NCO`) and industry (`NIC`) shares anchor on Principal Status (`PS`) workers while five-bucket job quality covers `100%` of `PS+SS` workers. Gig-exposed and Orange Economy figures are reproducible `NIC-2008` (`2011–25`) structural proxies.
- **Cross-Institutional Synthesis & Ecological Discipline (`1B_1_Fiscal_Supply_Demand_Synthesis`):** Combines strictly public datasets (zero private-MoU data). RBI fiscal metrics remain strictly at `31`-State/Zone/Typology grain (never duplicated onto districts); `2025–26` CPI floors are conservative inflation adjustments rather than observed `2026` spending; district-gender cells with `n < 30` are masked to `NULL`.
- **Rural Ground-Truth Governance (ASER):** Rural learning and school observation aggregates (`ASER`, `2009–2024`) are governed by a formal ASER Centre Research MoU and remain strictly offline pending written pre-publication review.

---

*Contact: Akash Kumar Chature | [LinkedIn](https://www.linkedin.com/in/akash-chature-b77869168) | [State & Signal (Substack)](https://statesignal.substack.com)*

## Interactive Dashboards

* **Dashboard #1 — India's Public Schooling & Fiscal Architecture (`2009–2026`):** [Interactive Looker Studio Dashboard](https://datastudio.google.com/reporting/d4ae31b2-a33a-4bd0-9962-27d71ad3c40f/page/ThxEG) | [Dashboard Docs](dashboards/README.md)
* **Dashboard #2 — India's Higher Education, Labour Pipeline & CSR Architecture (`2009–2025`):** [Interactive Looker Studio Dashboard](https://datastudio.google.com/s/gG6i5MlGjYI) | [Flattened PDF Archive](dashboards/Dashboard2_Higher_Education_Labour_CSR_2009_2025.pdf) | [Full Page Previews & Notes](dashboards/README.md)
