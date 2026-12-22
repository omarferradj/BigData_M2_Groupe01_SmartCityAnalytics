# Smart City Analytics - NYC 311 Service Requests

Execution results of `Smart_City_Analytics_Fixed.ipynb` (latest run).

> Figures were rendered by the notebook but are images; only printed values are recorded here.

---

## 1. Environment

| Setting | Value |
|---|---|
| Engine | PySpark / Spark 4.2.1 |
| Platform | Google Colab (`/content` working directory) |
| Parallelism | 2 cores |
| Machine RAM | about 12.7 GB |
| Driver memory | 7 GB |
| Shuffle partitions | 16 (default for the run) |
| Session settings | UTC time zone, ANSI mode disabled |
| Python / Java | version numbers not printed by this run |

---

## 2. Dataset

| Element | Value |
|---|---|
| Name | 311 Service Requests from 2020 to Present (NYC Open Data, `erm2-nwe9`) |
| URL | https://data.cityofnewyork.us/d/erm2-nwe9 |
| API used | https://data.cityofnewyork.us/resource/erm2-nwe9.csv |
| Period | 2020-01-01 (inclusive) to 2026-12-01 (exclusive) |
| Latest record in the sample | 2026-11-30 23:59:33 |
| Source records in the period | 23,342,092 |
| Sampled records loaded | 4,668,166 (20.00 %); expected about 4,668,418 |
| Target sample size | 3,000,000 (exceeded because the rate is rounded up to 20 %) |
| Sampling | deterministic, `unique_key` ending in 0 or 1 |
| Files | 83 monthly CSV downloads (acquisition finished in about 328 s) |
| Columns | 15 requested |

**Limitation:** only the expected and loaded row counts were compared. This does not demonstrate that the sample is representative. All counts below are sample counts, not citywide totals.

---

## 3. Loading and Cleaning

| Metric | Value |
|---|---|
| Raw | 4,668,166 rows x 15 columns |
| Clean | 4,668,166 rows x 23 columns (0 rows removed) |
| Fully identical duplicate rows | 0 |
| Repeated `unique_key` | 0 (raw and clean) |
| Rows dropped (null key, unusable or out-of-period creation date) | 0 |
| Clean data written to Parquet | 155.6 s |

### Missing / blank values (raw; % of 4,668,166)

| Column | Count | % |
|---|---|---|
| `location_type` | 601,784 | 12.89 % |
| `city` | 245,652 | 5.26 % |
| `latitude`/`longitude` | 86,811 | 1.86 % |
| `closed_date` | 86,360 | 1.85 % |
| `incident_zip` | 64,674 | 1.39 % |
| `descriptor` | 31,707 | 0.68 % |
| `borough` | 7,724 | 0.17 % (replaced by `UNSPECIFIED`) |
| Other columns | none missing | - |

### Inconsistencies (raw rows)

| Inconsistency | Count |
|---|---|
| Closing date before creation (any status) | 9,441 |
| &nbsp;&nbsp;&nbsp;&nbsp;of which status `CLOSED` | 449 |
| &nbsp;&nbsp;&nbsp;&nbsp;of which status not `CLOSED` | 8,992 |
| `CLOSED` without `closed_date` | 10,843 |
| Status not `CLOSED` but has a `closed_date` | 15,397 |
| Malformed ZIP code | 3 |
| Unparseable/out-of-period creation dates | 0 |
| Closing date in the future | 0 |
| Coordinates outside NYC | 0 |

Keeping a row does not mean every field in it is valid.

### Resolution state (denominator: all 4,668,166 cleaned rows)

| Resolution state | Count | % |
|---|---|---|
| `CLOSED_VALID` | 4,565,960 | 97.81 % |
| `UNRESOLVED` | 90,322 | 1.93 % |
| `CLOSED_NO_DATE` | 10,843 | 0.23 % |
| `OTHER_STATUS` | 592 | 0.01 % |
| `CLOSED_INVALID_DATE` | 449 | 0.01 % |

---

## 4. Exploration and Filtering (% of all cleaned rows)

| Filter | Count | % |
|---|---|---|
| Borough = BROOKLYN | 1,403,250 | 30.06 % |
| Agency NYPD or HPD | 2,973,434 | 63.70 % |
| Created 2022-2023 | 1,278,664 | 27.39 % |
| Type contains NOISE | 1,057,808 | 22.66 % |
| Night (hour >= 22 or <= 4) | 928,430 | 19.89 % |
| Resolved in more than 7 days | 835,965 | 17.91 % |
| Type starts with HEAT | 345,652 | 7.40 % |
| Created June-August 2024 | 177,996 | 3.81 % |
| Status not `CLOSED` | 90,914 | 1.95 % |
| Coordinates missing | 86,811 | 1.86 % |
| Weekend and `CLOSED_VALID` (SQL filter) | 1,226,736 | - |
| Noise, Brooklyn/Queens, since 2022, >24 h, not DOT | 28,719 | - |

### Unresolved requests by age (denominator: 90,322; reference 2026-11-30)

| Age band | Count | % |
|---|---|---|
| 0-90 days | 15,747 | 17.43 % |
| 91-180 days | 8,627 | 9.55 % |
| 181-365 days | 12,276 | 13.59 % |
| 1-2 years | 9,639 | 10.67 % |
| Over 2 years | 44,033 | 48.75 % |

### Extreme values (% of all rows)

| Extreme value | Count | % |
|---|---|---|
| Zero duration | 101,610 | 2.177 % |
| Valid but under 1 minute | 112,780 | 2.416 % |
| Valid and over 1 year | 56,784 | 1.216 % |
| Valid and over 2 years | 29,728 | 0.637 % |

---

## 5. Aggregations and Statistics

246 complaint types, 21 agencies.

### Complaints by borough (% of all rows)

| Borough | Count | % |
|---|---|---|
| BROOKLYN | 1,403,250 | 30.06 % |
| QUEENS | 1,122,629 | 24.05 % |
| BRONX | 990,267 | 21.21 % |
| MANHATTAN | 941,281 | 20.16 % |
| STATEN ISLAND | 194,648 | 4.17 % |
| UNSPECIFIED | 16,091 | 0.34 % |

### Top agencies (% of all rows)

| Agency | Count | % |
|---|---|---|
| NYPD | 2,041,935 | 43.74 % |
| HPD | 931,499 | 19.95 % |
| DSNY | 517,364 | 11.08 % |
| DOT | 312,305 | 6.69 % |
| DEP | 248,821 | 5.33 % |

### Top complaint types (% of all rows)

| Complaint type | Count | % |
|---|---|---|
| Illegal Parking | 612,946 | 13.13 % |
| Noise - Residential | 527,345 | 11.30 % |
| Heat/Hot Water | 345,652 | 7.40 % |
| Noise - Street/Sidewalk | 240,201 | 5.15 % |
| Blocked Driveway | 223,015 | 4.78 % |

### Resolution time, `CLOSED_VALID` only (n = 4,565,960), hours

| Statistic | Value |
|---|---|
| Mean | 458.26 |
| Median | 7.91 |
| Std | 2,516.28 |
| Skewness | 10.03 |
| Min | 0.0 |
| P25 | 0.87 |
| P75 | 91.32 |
| P90 | 501.96 |
| Max | 60,311.0 |

Percentiles are approximate (`percentile_approx`).

### Resolution time by borough (hours)

| Borough | n | Mean | Median | P90 |
|---|---|---|---|---|
| BRONX | 977,576 | 270.9 | 10.5 | 445.6 |
| BROOKLYN | 1,376,390 | 463.2 | 8.2 | 496.3 |
| MANHATTAN | 913,572 | 588.3 | 7.9 | 712.9 |
| QUEENS | 1,093,965 | 494.3 | 5.0 | 415.1 |
| STATEN ISLAND | 190,102 | 522.5 | 23.6 | 452.8 |
| UNSPECIFIED | 14,355 | 870.4 | 23.7 | 1,130.2 |

---

## 6. Joins

Second source: New York City Population by Borough (`xywu-7bv9`), 2020 column.

Join key: `borough` (uniqueness checked). Broadcast hash join.

- Rows before / after left join: 4,668,166 / 4,668,166 (no duplication)
- Aggregated inner join: 5 rows; left join: 6 rows.
- Unmatched (`left_anti`): `UNSPECIFIED` only, 16,091 complaints.

### Complaints per 1,000 residents (cumulative 2020 - Nov 2026, sample)

| Borough | Population | Complaints | Per 1,000 | Index (100 = avg) |
|---|---|---|---|---|
| BRONX | 1,446,788 | 990,267 | 684.46 | 125.8 |
| MANHATTAN | 1,638,281 | 941,281 | 574.55 | 105.6 |
| BROOKLYN | 2,648,452 | 1,403,250 | 529.84 | 97.4 |
| QUEENS | 2,330,295 | 1,122,629 | 481.75 | 88.6 |
| STATEN ISLAND | 487,155 | 194,648 | 399.56 | 73.4 |

---

## 7. Spark SQL

Views: `complaints`, `population`. Six queries executed.

- Q1 Borough share (window aggregate): Brooklyn 30.06 %.
- Q2 Slowest types (created 2021+, at least 5,000 resolved), median hours:
  - New Tree Request: 9,430.4
  - Food Establishment: 4,192.3
  - Root/Sewer/Sidewalk Condition: 3,388.3
- Q3 Unresolved rate by agency (denominator: known status, all ages):
  - TLC: 24.161 % | EDC: 21.102 % | DPR: 13.216 % | DOHMH: 6.555 % | DOT: 5.139 %
- Q4 Population join: Bronx 684.46 per 1,000.
- Q5 Monthly trend from 2023: highest of the 40 months displayed is 2026-01 with 69,683.
- Q6 Weekend share by borough (CTE, 2 of 7 days = 28.6 %):
  - Bronx 28.23 | Queens 27.33 | Manhattan 26.93 | Brooklyn 25.49 | Staten Island 24.13 (%)

Q2 and Q3 SQL results equal the DataFrame results: `True`.

---

## 8. Temporal Analysis

- Data span: 83 calendar months (2020-01 to 2026-11), no incomplete month.
- Seasonality uses complete years 2020-2025.
- Overall demand peaks in July and is lowest in February.
- Charts produced: yearly, seasonal index, weekday, resolution buckets, resolution by year, weekday x hour heatmap, monthly evolution.

---

## 9. Window Functions and Rankings

`row_number`, `rank` and `dense_rank`; running total, year-to-date total, 3-month moving average, month-over-month change (lag).

### Top complaint type per borough (% of the borough's complaints)

| Borough | Top type | % |
|---|---|---|
| BRONX | Noise - Residential | 19.23 % |
| BROOKLYN | Illegal Parking | 16.48 % |
| MANHATTAN | Noise - Residential | 9.57 % |
| QUEENS | Illegal Parking | 16.77 % |
| STATEN ISLAND | Illegal Parking | 9.30 % |

### Volume rank vs per-capita rate rank

| Borough | Volume rank | Per-capita rate rank |
|---|---|---|
| Brooklyn | 1 | 3 |
| Queens | 2 | 4 |
| Bronx | 3 | 1 |
| Manhattan | 4 | 2 |
| Staten Island | 5 | 5 |

- Final cumulative total = 4,668,166 (matches the row count).
- May 2020 vs April 2020: +47.1 %.

---

## 10. Performance Experiments

Protocol: 1 warm-up + 3 timed runs, AQE off, 2 cores (one-off cache timings excepted). E1-E3 use the full data; E4-E7 use a deterministic 25 % subset (1,165,428 rows, 7 columns). Times in seconds.

### Experiment results

| Experiment / variant | Data | Runs | Mean | Std |
|---|---|---|---|---|
| E1 DataFrame API | full | 1.51, 1.89, 1.69 | 1.70 | 0.19 |
| E1 Spark SQL | full | 1.99, 1.81, 1.53 | 1.78 | 0.23 |
| E2 Window `rank()` | full | 2.21, 1.60, 1.85 | 1.88 | 0.31 |
| E2 `groupBy` max + join | full | 2.22, 3.55, 2.59 | 2.78 | 0.69 |
| E3 Broadcast hash join | full | 2.57, 1.93, 1.48 | 1.99 | 0.54 |
| E3 Sort-merge join | full | 5.84, 4.56, 4.14 | 4.85 | 0.88 |
| E4 2 shuffle partitions | 25 % | 0.63, 0.88, 0.59 | 0.70 | 0.16 |
| E4 8 shuffle partitions | 25 % | 0.56, 0.56, 0.59 | 0.57 | 0.02 |
| E4 16 shuffle partitions | 25 % | 0.62, 0.55, 0.71 | 0.62 | 0.08 |
| E4 32 shuffle partitions | 25 % | 1.01, 0.87, 0.68 | 0.86 | 0.17 |
| E4 200 shuffle partitions | 25 % | 1.52, 1.62, 3.49 | 2.21 | 1.11 |
| E5 No cache, repeated runs | 25 % | 1.32, 1.80, 0.98 | 1.37 | 0.41 |
| E5 Cached, repeated runs | 25 % | 2.92, 2.62, 1.28 | 2.27 | 0.87 |
| E6 CSV, explicit schema | 25 % | 2.91, 2.81, 6.71 | 4.15 | 2.23 |
| E6 CSV, `inferSchema` | 25 % | 8.02, 5.87, 7.55 | 7.15 | 1.14 |
| E6 Parquet | 25 % | 0.81, 0.82, 0.61 | 0.75 | 0.12 |
| E7 Flat, Jun-Aug 2024 | 25 % | 1.23, 0.80, 0.85 | 0.96 | 0.24 |
| E7 Partitioned, Jun-Aug 2024 | 25 % | 0.40, 0.40, 0.40 | 0.40 | 0.00 |
| E7 Flat, full scan | 25 % | 0.69, 0.86, 0.58 | 0.71 | 0.14 |
| E7 Partitioned, full scan | 25 % | 1.28, 1.40, 1.36 | 1.35 | 0.06 |

### E5 one-off timings

| Timing | Value |
|---|---|
| First run without cache | 2.50 s |
| Cache build | 3.20 s |
| Cache size | 13.4 MB in memory |

### Storage layouts (same 1,165,428 rows)

| Layout | Files | Size MB | Write s (single run) |
|---|---|---|---|
| CSV with header | 8 | 79.1 | 12.0 |
| Parquet flat | 8 | 9.9 | 9.9 |
| Parquet by year/month | 166 | 9.2 | 7.0 |

Output checks: E1, E2, E3, E6, E7 variants gave equivalent results (decimal tolerance 0.002); every E4 setting matched an on-disk reference.

### Reading (this workload and machine only)

- E1: not distinguishable.
- E2: `rank()` faster, by a very narrow margin between run ranges.
- E3: broadcast faster.
- E4: 200 partitions slowest; 2, 8 and 16 are close.
- E5: caching did not pay off (run ranges overlap).
- E6: Parquet faster than CSV.
- E7: partitioning helped the selective query and hurt the full scan.

---

## 11. Domain-Specific Analysis

"Mature" requests: created more than 90 days before the latest record (n = 4,469,314).

### Slowest types (mature, resolved), median hours

| Type | Median hours | Mean hours | P90 hours |
|---|---|---|---|
| New Tree Request | 10,415.0 | 14,418.0 | 32,850.4 |
| Food Establishment | 6,027.3 | - | - |
| Root/Sewer/Sidewalk Condition | 3,497.6 | - | - |

### Unresolved rate by agency (mature, known status; 95 % CI half-width)

| Agency | Unresolved rate | 95 % CI half-width |
|---|---|---|
| TLC | 21.449 % | +/- 0.401 % |
| EDC | 20.493 % | +/- 0.419 % |
| DPR | 11.975 % | +/- 0.155 % |

### Seasonality strength (peak month / lowest month, 2020-2025)

| Type | Ratio (peak / lowest) |
|---|---|
| Heat/Hot Water | 18.26 |
| Noise - Street/Sidewalk | 7.12 |
| Bulky Item | 3.91 |

### Composite pressure score (volume, median time, unresolved rate)

A prioritisation indicator, not an objective measure of urgency.

| Type | Score |
|---|---|
| Noise - Helicopter | 0.833 |
| Overgrown Tree/Branches | 0.801 |
| For Hire Vehicle Complaint | 0.797 |

### Borough resolution time, mature (median / P90 hours)

| Borough | Median / P90 hours |
|---|---|
| Queens | 5.1 / 430.8 |
| Manhattan | 7.9 / 739.0 |
| Brooklyn | 8.4 / 509.1 |
| Bronx | 10.4 / 454.0 |
| Staten Island | 24.0 / 460.7 |

Chi-square borough x (closed/unresolved): 4,799.1, dof 4, Cramer's V 0.0329 (detectable with this sample size, very weak association).

- Open for more than 1 year: 53,672 (1.150 % of all requests).
- Highest share of known-status requests: EDC 15.468 %, TLC 12.904 %, DPR 8.269 %.

### Median resolution trends, 2020-2025 (46 types)

| Trend | Count |
|---|---|
| Consistent decrease | 13 |
| No material change | 13 |
| Endpoint increase | 8 |
| Endpoint decrease | 7 |
| Consistent increase | 5 |

Large drops for Food Establishment and Graffiti carry a censoring-risk flag.

### Volume change 2021 to 2025

| Borough | Change |
|---|---|
| Bronx | +26.2 % |
| Queens | +13.5 % |
| Brooklyn | +12.8 % |
| Manhattan | +11.8 % |
| Staten Island | -17.8 % |

- Volume vs median time (122 types with >= 1,000 resolutions): Spearman rho -0.01, p = 0.889.
- Distinctive types (lift): Staten Island Electronics Waste Appointment 17.95; Manhattan Lost Property 3.87; Queens Drug Activity 2.80.
- Agencies: only 18 of 246 types (10.1 % of requests) are handled by more than one agency.
- Example medians (hours): Encampment NYPD 0.8 vs DHS 23.8; Plumbing HPD 216.2 vs DOB 494.9.

---

## 12. Limitations and Cautions

- Sample, not the full dataset; representativeness not demonstrated.
- Missing values and status/date contradictions exist.
- Recent requests had less time to close (right-censoring).
- Resolution times are highly skewed: read the median with the mean.
- Population figures are one 2020 column applied to all years.
- Complaint counts reflect reporting behaviour, not all problems.
- Volume or resolution time alone does not measure severity or agency performance; agencies handle different kinds of work.
- Benchmarks: three runs on a 2-core shared machine; not universal rules.
