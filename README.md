# AEROLYTICS — Global Aviation Intelligence (Graduation Project)

> **End-to-End Business Intelligence & Aviation Analytics Platform in Microsoft Power BI Desktop**  
> Uniting **Global Airline Route Networks**, **Skytrax Passenger Sentiment**, and **26 Years of Exposure-Normalized Aviation Safety Analytics** inside a cohesive custom HTML5/CSS3/SVG visual architecture.

---

## Executive Summary

**AEROLYTICS** transforms five cleaned aviation datasets into a **26-table Star Schema** powered by **240 explicit DAX measures**, **84 `Design HTML` visual measures**, **9 dynamic What-If & Field parameters**, and a custom **8-second 3-act First-Class opening sequence** (`00 Intro`).

### Three Analytical Lenses

| Lens | Scope & Coverage | Headline Verified Metrics |
| :--- | :--- | :--- |
| **Airline Registry & Lifecycle** | Global carrier registry (`1930–2026`) | `12,188` Airlines (`2,545` Active · `9,643` Defunct) · `90` carriers across all 3 lenses |
| **Network Reach & Connectivity** | Global routes, airports & aircraft equipment | `59,627` Routes (`53.0%` International) · `2,983` Airports · `222` Countries · `158` Aircraft Types |
| **Passenger Experience** | Skytrax reviews & 7 service category scores | `20,815` Total Reviews (`19,876` Matched) · `5.01 / 10` Avg Rating · `43.4%` Recommend |
| **Aviation Safety** | Recorded events (`2000–Sep 2026*`) | `919` Events · `394` Fatal (`42.9%`) · `8,940` Fatalities · `478` Hull Losses (`52.0%`) |

---

## Project Structure

```text
Graduation Project/
├── Graduation project V2.pbix                     # Final Power BI Desktop & Service report (19 pages)
├── 01_Data/                                       # Cleaned source Excel workbooks (Power Query source)
│   ├── airlines_clean.xlsx                        # 12,188 airlines (Active / Defunct, lifecycle, country)
│   ├── routes_enriched.xlsx                       # 59,627 routes, 2,983 airports, 158 aircraft codes
│   ├── skytrax_reviews.xlsx                       # 20,815 passenger reviews & 7 service category scores
│   ├── accidents_events_clean.xlsx                # 919 aviation safety events (2000–Sep 2026*)
│   └── airline_safety_summary.xlsx                # 558 carrier safety reconciliation audit
├── 02_Documentation/                              # Specifications & comprehensive project reports
│   ├── Final Project.pdf                          # Original project requirements & specification
│   ├── Aviation_Analytics_Graduation_Report.docx  # Full end-to-end pipeline Word report
│   └── Project_Documentation_Report.md            # Technical & analytical markdown report
├── .gitignore                                     # Excludes temporary lock files & OS junk
└── README.md                                      # Project overview & repository guide
```

---

## Data Pipeline & Semantic Model

### 1. Power Query (M) ETL
- **Airlines & Geography (`airlines_clean`, `Country_List`, `Country_Mapping`):** Standardizes carrier status (`Active` / `Defunct`), lifecycle bounds (`start_year`, `end_year`, `years_active`), and geographic mapping (`Country (Valid)`, `Continent`).
- **Routes, Airports & Fleet (`routes_enriched`, `Origin_Airports`, `Destination_Airports`):** Deduplicates origin/destination airports into `Dim_Airport`, builds `Distance Band` and `Pair Key` attributes, and splits multi-code `equipment` strings into `Bridge_Route_Equipment` + `Dim_Aircraft`.
- **Passenger Sentiment (`skytrax_reviews`):** Preserves non-imputed shadow columns (`*_real`), imputation audit flags (`n_imputed`, `Is Matched`, `Lag Days`), unpivoted scores (`Fact_ReviewScores`), and tokenized review text (`Review_Words`).
- **Safety Events (`accidents_events_clean`, `airline_safety_summary`):** Standardizes severity flags (`Is Fatal`, `Is Hull Loss`), `Event Type Label`, and carrier age at event.

### 2. Star Schema & Model Hygiene
- **26 Tables & 12 Relationships:** `Fact_Routes`, `Fact_Reviews`, and `Fact_Accidents` filter from `Dim_Airline[airline_id]`. `Dim_Airport[IATA]` uses dual relationships (`origin_iata` active `Routes Out`; `dest_iata` inactive `Routes In` via `USERELATIONSHIP`). `Bridge_Route_Equipment` bridges `Fact_Routes` and `Dim_Aircraft` via `CROSSFILTER(..., Both)`.
- **Temporal Spines:** Dedicated `Dim_Date` (`8,766` rows, marked Date table) and `Dim_Year` (`1930–2026`).
- **DAX Organization (`240` Measures in 8 Folders):** `01 Airlines & Lifecycle`, `02 Network, Airports & Geography`, `03 Aircraft & Fleet`, `04 Reviews & Sentiment`, `05 Time & Cutoff Trends`, `06 Aviation Safety`, `07 Scorecard & Parameters`, `08 Validation & Dynamic Labels`.
- **9 Interactive Parameters:** `Cutoff Date`, `End Date`, `Min Reviews`, `Min Routes`, `Top N`, `Safety Metric`, `Weight Reputation`, `Weight Safety`, and `Weight Network`.

---

## Complete 19-Page Report Inventory

| # | Page | Focus & Key Capabilities |
| :---: | :--- | :--- |
| `00` | **Intro** | 8-second 3-act First-Class HTML/CSS/SVG sequence (Winged Horus crest, 3D night Earth with 11 Cyber-Map laser routes, Golden-Hour Widebody finale + live DAX KPIs) |
| `P00` | **Home** | Global Aviation Command Center with `All` / `Active` / `Defunct` status bookmarks & 15 module launch cards |
| `P01` | **Executive Summary** | Cross-lens KPIs & global market overview |
| `P02` | **Reviews By Date** | Historical rating trends & `Cutoff Date` vs `End Date` comparison |
| `P03` | **Network Overview** | Top airline route rankings, distance bands & interactive Geo Map |
| `P04` | **Country Summary** | Home-market concentration & carrier rating benchmarking |
| `P05` | **Reviews Analysis** | Rating distribution, 7 service category scores & review word insights |
| `P06` | **Safety Analysis** | Event-type Pareto, 5-year trends, outcome Sankey & safety disclaimer |
| `P07` | **Airline Scorecard** | Multi-criteria carrier qualification leaderboard |
| `P08` | **Airline Profile** | Drill-through carrier profile across network, reviews & safety |
| `P09` | **Airport Explorer** | Dual-relationship hub connectivity (`Routes Out + Routes In`) & stage lengths |
| `P10` | **Aircraft & Equipment** | Many-to-Many fleet analysis across `158` aircraft codes |
| `P11` | **Traveller & Cabin** | Segment satisfaction, Traveller × Cabin matrix, seasonality & `Verified %` |
| `P12` | **Airline Lifecycle** | 97-year (`1930–2026`) survival timeline, cohort churn & exposure bias |
| `P13` | **Safety Deep Dive** | Event type, hull loss, fatality severity & airline age exploration |
| `P14` | **Risk vs Reputation** | Configurable weighted 3-lens Health Score (`40 / 40 / 20` default) |
| `P15` | **Data Quality & Docs** | Live control-total reconciliation (`ALL CHECKS PASSED`) & imputation diagnostics |
| `T1` | **Airline Trend** | Airline trend spotlight tooltip view |
| `T2` | **Airport Hub** | Airport hub connectivity spotlight tooltip view |

---

## Key Analytical Findings

- **Ecosystem Churn:** `79.1%` (`9,643`) of tracked airlines are Defunct vs `20.9%` (`2,545`) Active, with a **median lifespan of 5.0 years** for defunct carriers.
- **Network Concentration:** **United States (`12,784`)**, **China (`7,061`)**, and **Ireland (`2,740`)** generate **`38.5%`** of global routes. **Ryanair** leads total routes (`2,484`, `89.1%` international); **ATL - Atlanta** is the top connected hub (`1,814` connections); **Airbus A320 (`320`)** is the #1 equipment code.
- **Post-2020 Sentiment Shift:** Matched reviews average **`5.01 / 10`** (`48.5%` Dissatisfied vs `34.5%` Satisfied), dropping from **`5.60`** pre-2020 to **`3.32`** in `2020+` (`-2.00` after `2024-01-01`). **Cabin Staff (`3.05/5`)** leads while **Wi-Fi (`2.22/5`)** and **Ground Service (`2.45/5`)** lag.
- **Safety Normalization:** **Crash** accounts for `335` events and **`5,739` fatalities (`64.2%`)**, followed by **Runway Overrun / Excursion** (`111` events, `824` fatalities). Exposure-normalized benchmarks sit at **`4.44` accidents per 1,000 routes** and **`0.08` accidents per 10 airline-years**. *(Note: Zero recorded accidents in `2000–Sep 2026*` does not prove an airline is accident-free; `2025–2026*` is partial through September 2026.)*

---

## How to Open & Refresh

1. Download or clone this repository and open **`Graduation project V2.pbix`** in **Microsoft Power BI Desktop**.
2. Power Query points to the Excel workbooks inside **`01_Data/`**. If you move the folder, update the source path in **Transform data → Data source settings**.
3. Full technical and pipeline documentation is available in **`02_Documentation/Aviation_Analytics_Graduation_Report.docx`** and **`02_Documentation/Project_Documentation_Report.md`**.
