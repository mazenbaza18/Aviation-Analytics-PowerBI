# AEROLYTICS — Global Aviation Intelligence
## Graduation Project Technical & Analytical Report

- **Power BI Deliverable:** `Graduation project V2.pbix` (`15.5 MB`)
- **Requirements Specification:** `Final Project.pdf`
- **Model Validation Status:** `ALL CHECKS PASSED` (`Validation Errors = 0`)

---

## 1. Executive Summary

**AEROLYTICS** is an end-to-end Business Intelligence and Aviation Analytics platform built in **Microsoft Power BI Desktop**, uniting **five cleaned Excel datasets** into a **26-table Star Schema**, powered by **240 explicit analytical DAX measures**, **84 `Design HTML` visual measures**, **9 live What-If & Field parameters**, and a custom **8-second 3-act First-Class HTML/CSS/SVG opening sequence** (`HTML_P00_Intro`).

The report answers strategic operational, commercial, customer-experience, and risk questions across **three analytical lenses**:
1. **Network Reach & Connectivity** (`59,627` routes · `2,983` airports · `222` countries/territories · `158` aircraft types).
2. **Passenger Reputation & Service Pillars** (`20,815` Skytrax reviews · `19,876` matched reviews · `7` category sub-scores).
3. **Aviation Safety & Carrier Lifecycle** (`919` recorded events from `2000–Sep 2026*` · `8,940` fatalities · `478` hull losses · `1930–2026` survival timeline).

| Analytical Lens | Key Metric | Value | Scope / Context Note |
| :--- | :--- | ---: | :--- |
| **Registry** | Airlines Tracked | **12,188** | `2,545` Active (`20.9%`) · `9,643` Defunct (`79.1%`) |
| **Overlap** | Carriers in All 3 Lenses | **90** | `350` Routes · `426` Reviews · `558` Safety · `220` Routes+Reviews |
| **Network** | Active Flight Routes | **59,627** | `31,348` International (`53.0%`) · `27,806` Domestic (`47.0%`) |
| **Geography** | Airports & Countries | **2,983 / 222** | `17,552` unique bidirectional city pairs |
| **Sentiment** | Avg Rating (1–10) | **5.01 / 10** | `18,419` rated · `43.4%` Recommend · `31.1%` Verified |
| **Safety** | Safety Events | **919** | `394` Fatal (`42.9%`) · `8,940` Deaths · `478` Hull Losses (`52.0%`) |
| **Governance** | Automated Control Checks | **0 Errors** | `ALL CHECKS PASSED` across all control totals |

---

## 2. Data Sources & Power Query (M) ETL Pipeline

| Source Workbook | Size | Model Table(s) Loaded | Row Count |
| :--- | ---: | :--- | ---: |
| `airlines_clean.xlsx` | 611.6 KB | `Dim_Airline` | `12,188` |
| `routes_enriched.xlsx` | 3.61 MB | `Fact_Routes`, `Bridge_Route_Equipment`, `Dim_Aircraft`, `Dim_Airport` | `59,627` / `84,040` / `158` / `2,983` |
| `skytrax_reviews.xlsx` | 9.25 MB | `Fact_Reviews`, `Fact_ReviewScores`, `Review_Words` | `20,815` / `145,705` / `2,579,193` |
| `accidents_events_clean.xlsx` | 85.8 KB | `Fact_Accidents` | `919` |
| `airline_safety_summary.xlsx` | 41.2 KB | `Safety_Summary` | `558` (Reconciliation Audit) |

### Key Power Query Transformations
- **`airlines_clean`, `Country_List`, `Country_Mapping`**: Cleans carrier registry, status (`Active` / `Defunct`), lifecycle dates (`start_year`, `end_year`, `years_active`), and standardizes country geography into `Country (Valid)` (`DataCategory = "Country"`) and `Continent`.
- **`routes_enriched`, `Origin_Airports`, `Destination_Airports`**: Deduplicates origin and destination airport entities into `Dim_Airport` (`City`, `Country`, `Airport Label`), calculates route attributes (`Distance Band`, `Pair Key`, `Aircraft Count`), and splits multi-code `equipment` strings into `Bridge_Route_Equipment` + `Dim_Aircraft`.
- **`skytrax_reviews`**: Preserves transparent imputation auditing (`*_real` non-imputed shadow columns, `n_imputed`, `imputed_cols`, `title_is_generic`, `Is Matched`, `Rating Band`, `Lag Days`), unpivots category scores into `Fact_ReviewScores`, and tokenizes review text into `Review_Words`.
- **`accidents_events_clean` & `airline_safety_summary`**: Standardizes severity flags (`Is Fatal`, `Is Hull Loss`, `Is Shared`), `Event Type Label`, `date_precision`, and carrier age at event.
- **Temporal Dimensions**: Dedicated `Dim_Date` (`8,766` rows, marked Date table) and `Dim_Year` (`97` rows `1930–2026`).

---

## 3. Data Model Architecture & Hygiene

- **26 Total Tables & 12 Verified Relationships**:
  - `Fact_Routes`, `Fact_Reviews`, and `Fact_Accidents` connect via Many-to-One single-direction filters to `Dim_Airline[airline_id]`.
  - `Safety_Summary` links `1:1` (BothDirections) to `Dim_Airline[airline_id]` exclusively for reconciliation checks.
  - `Dim_Airport[IATA]` connects via **two relationships** to `Fact_Routes`: Active (`origin_iata` -> `Routes Out`) and Inactive (`dest_iata` -> `Routes In` activated dynamically via `USERELATIONSHIP`).
  - `Bridge_Route_Equipment` (`route_id`, `Aircraft Code`) links `Fact_Routes` and `Dim_Aircraft` using `CROSSFILTER(..., Both)` in fleet measures.
  - `Fact_Reviews` links `*:1` to `Dim_Date[Date]`, `Fact_ReviewScores` (`1:*`), and `Review_Words` (`1:*`).
  - `Fact_Accidents` links `*:1` to `Dim_Year[Year]`.
- **Report View & Model View Organization**:
  - Technical tables (`Bridge_Route_Equipment`, `Fact_ReviewScores`, `Review_Words`, `Safety_Summary`) are hidden from Report View (`IsHidden = true`) to keep the Data Pane clean and business-focused.
  - Non-additive numeric fields (`start_year`, `end_year`, `years_active`, `fleet_size`, `review_year`, `flown_year`, `Top N`, ratings, IDs, sort keys) are configured with `SummarizeBy = None`.
  - Model View is organized into clean, non-overlapping functional tabs (`All tables`, `Core Star Schema`, `Parameters & Measures`).

---

## 4. DAX Measures & Parameter Design (`240` Analytical + `84` Design HTML)

`DAX_Measures` are organized into **8 Display Folders**:
1. `01 · Airlines & Lifecycle`
2. `02 · Network, Airports & Geography`
3. `03 · Aircraft & Fleet`
4. `04 · Reviews & Sentiment`
5. `05 · Time & Cutoff Trends`
6. `06 · Aviation Safety`
7. `07 · Scorecard & Parameters`
8. `08 · Validation & Dynamic Labels`

Nine dynamic parameters drive interactive scenario modeling: `Cutoff Date`, `End Date`, `Min Reviews`, `Min Routes`, `Top N`, `Safety Metric`, `Weight Reputation`, `Weight Safety`, and `Weight Network`.

---

## 5. Complete 19-Page Report Inventory

1. **`00 Intro` (`1920×1080`)**: 8-second 3-act First-Class opening sequence (`HTML_P00_Intro`) built with pure HTML/CSS/SVG + SMIL (zero JavaScript): self-drawing Winged Horus crest, 3D rotating NASA night-lights Earth globe with 11 Cyber-Map laser trajectories & live DAX reach KPIs, and Golden-Hour Widebody finale with 4 frosted-glass live KPI cards + aligned `ENTER DASHBOARD` and `SKIP` overlays.
2. **`P00 Home` (`1920×1080`)**: Global Aviation Command Center with `Status_All` / `Status_Active` / `Status_Defunct` context bookmarks and 15 interactive module launch cards.
3. **`P01 Executive Summary`**: Cross-lens executive KPIs & market overview (`Year`, `Status`, `Country (Valid)`).
4. **`P02 Reviews By Date`**: Historical rating trends & `Cutoff Date` vs `End Date` Old/New delta comparison.
5. **`P03 Network Overview`**: Top airline route rankings, distance bands, bundled Geo Map, `Top N` & `Status`.
6. **`P04 Country Summary`**: Home-market country concentration & carrier rating benchmarking (`Min Reviews`).
7. **`P05 Reviews Analysis`**: Rating histogram, 7 service category scores, review word insights (`cabin`, `Year`, `Status`).
8. **`P06 Safety Analysis`**: Event-type Pareto, 5-year trends (`2000–Sep 2026*`), outcome Sankey, mandatory Safety Record disclaimer.
9. **`P07 Airline Scorecard`**: Multi-criteria carrier qualification leaderboard (`Min Routes`, `Min Reviews`, `Status`).
10. **`P08 Airline Profile`**: **Drill-through** carrier detail profile across network, reviews, and safety (`airline`, `Year`).
11. **`P09 Airport Explorer`**: Dual-relationship hub connectivity (`Routes Out + Routes In`), airport balance, longest stages (`Airport Label`, `Status`).
12. **`P10 Aircraft & Equipment`**: M:N fleet analysis across 158 aircraft codes, OEM & accident equipment shares (`Aircraft Code`, `Status`).
13. **`P11 Traveller & Cabin`**: Segment satisfaction stacks, Traveller × Cabin matrix, monthly seasonality, cabin rating spread, `Verified %`.
14. **`P12 Airline Lifecycle`**: 97-year (`1930–2026`) started/ended/operating timeline, cohort survival, exposure bias by age, `Net Airline Change`.
15. **`P13 Safety Deep Dive`**: Event type, hull loss, fatality severity & airline age exploration (`Safety Metric`, `Event Type Label`, `Status`).
16. **`P14 Risk vs Reputation`**: Configurable weighted 3-lens Health Score (`Weight Reputation`, `Weight Safety`, `Weight Network`, `Min Reviews`, `Status`).
17. **`P15 Data Quality & Docs`**: Live control-total reconciliation status (`ALL CHECKS PASSED`), imputation diagnostics & methodology documentation.
18. **`T1 Airline Trend`**: Airline trend spotlight view (`airline`, `Status`).
19. **`T2 Airport Hub`**: Airport hub connectivity spotlight view (`Airport Label`, `Status`).

---

## 6. Key Verified Analytical Findings

- **Ecosystem Churn & Early Exit**: `79.1%` (`9,643`) of tracked airlines are Defunct vs `20.9%` (`2,545`) Active. Defunct carriers show a **median lifespan of 5.0 years** (overall average `11.7` yrs). Operating counts represent lower bounds because `2,406` airlines lack `start_year`.
- **Network Concentration**: The **United States (`12,784`)**, **China (`7,061`)**, and **Ireland (`2,740`)** generate **`38.5%`** of global routes. **Ryanair** leads total routes (**`2,484`**, `89.1%` international), ahead of **American Airlines (`2,354`)** and **United Airlines (`2,180`)**. **ATL - Atlanta** is the #1 connected airport (`1,814` connections: `909` Out / `905` In); **Airbus A320 (`320`)** is the top equipment code across `158` types.
- **Polarized Sentiment & Post-2020 Drop**: Matched reviews average **`5.01 / 10`** (`Median = 5`, `P25 = 1`, `P75 = 8`, `Std Dev = 3.44`), with `48.5%` Dissatisfied vs `34.5%` Satisfied. Average ratings fell from **`5.60`** pre-2020 to **`3.32`** in `2020+` (`-2.00` drop after `2024-01-01` cutoff). **Cabin Staff Service (`3.05/5`)** scores highest, **Wi-Fi Connectivity (`2.22/5`)** and **Ground Service (`2.45/5`)** lowest, and Business/First cabins average **`+1.32`** points above Economy.
- **Safety Concentration & Fair Normalization**: `919` recorded events include `394` fatal events (`42.9%`), `8,940` fatalities, and `478` hull losses (`52.0%`). **Crash** accounts for `335` events and **`5,739` deaths (`64.2%`)**, followed by **Runway Overrun / Excursion** (`111` events, `824` deaths). Exposure-fair benchmarks stand at **`4.44` accidents per 1,000 routes** and **`0.08` accidents per 10 airline-years**.
- **Critical Governance Disclaimer**: Zero recorded accidents in the `2000–Sep 2026*` file does **not** prove an airline is safe; the `2025–2026*` period is partial through September 2026.

---

## 7. Strategic Recommendations

1. Focus customer-experience investments on **Wi-Fi reliability (`2.22`)** and **ground service speed (`2.45`)** where friction is highest.
2. Root-cause post-2020 operational declines responsible for the **`-2.00`** post-cutoff rating drop.
3. Combine flight-crew safety programs with **runway excursion prevention** targeting the #2 fatality category (`824` deaths).
4. Institutionalize exposure-normalized risk benchmarking (`Accidents per 1,000 Routes` and `Accidents per 10 Airline-Years`) rather than raw incident counts.
