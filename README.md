# Restaurant Inspection Violations: Pittsburgh (2014-2025)

> Analysis of over 400,000 inspection records to identify spatial hotspots, temporal trends, and structural drivers of food-safety non-compliance across Pittsburgh's restaurant sector.


## Table of Contents
1. [Background and Overview](#1-background-and-overview)
2. [Data Overview](#2-data-overview)
3. [Executive Summary](#3-executive-summary)
4. [Key Findings](#4-key-findings)
5. [Recommendations](#5-recommendations)
6. [Project Structure and Quickstart](#6-project-structure-and-quickstart)
7. [Limitations and Caveats](#7-limitations-and-caveats)


## 1. Background and Overview

Restaurant inspections are a core mechanism for protecting public health, yet their results are rarely visible to the residents most affected by them. Beyond occasional news stories or temporary closure signs, few resources help diners see the broader landscape of food-safety performance across Pittsburgh's neighborhoods, or understand whether conditions are improving or worsening over time.

This project converts raw inspection records into clear, accessible visualizations to answer three questions:

1. Do food-safety violations cluster in particular neighborhoods, and what factors characterize these areas?
2. How have violation trends changed over time, and do restaurants improve after being cited?
3. Is there a relationship between the age of a restaurant and its food-safety performance?

The goal is to surface patterns that empower residents to make more informed decisions about where to eat, and to give public-health officials and city managers the evidence base needed to prioritize targeted interventions.


## 2. Data Overview

**Primary source:** [Allegheny County Food Facility / Restaurant Inspection Violations](https://data.wprdc.org/dataset/allegheny-county-restaurant-food-facility-inspection-violations) via the Western Pennsylvania Regional Data Center (WPRDC).

**Supplemental sources:**
- [Allegheny County Geocoded Food Facilities](https://data.wprdc.org/dataset/allegheny-county-restaurant-food-facility-inspection-violations/resource/112a3821-334d-4f3f-ab40-4de1220b1a0a): geographic coordinates for each facility.
- [City of Pittsburgh Neighborhoods GeoJSON](https://spcgis-spc.hub.arcgis.com/datasets/city-of-pittsburgh-neighborhoods/explore): neighborhood boundary polygons.

### Dataset Structure

| Field | Description |
|---|---|
| `facility_name` | Name of the food facility |
| `bus_st_date` | Business start date (used to calculate facility age) |
| `description` | Facility type (e.g., Restaurant with Liquor, Chain Restaurant) |
| `description_new` | Violation category (e.g., Cleaning and Sanitization, Pest Management) |
| `low`, `medium`, `high` | Binary flags for violation severity level |
| `inspect_dt` | Inspection date |
| `rating` | Overall inspection rating |

Raw size: 405,474 rows, 22 columns across all facility types (2014-2025).

### Preprocessing Steps

- Filtered to Pittsburgh city boundaries and to restaurant facility types only (Restaurant with/without Liquor, Chain Restaurant with/without Liquor).
- Joined inspection records to geocoded facilities on `facility_name`, `bus_st_date`, `street`, and `zip`; spatially joined to neighborhood polygons to assign each record a neighborhood.
- Dropped records missing neighborhood assignment after spatial join.
- Computed a severity score per inspection: low = 1, medium = 2, high = 3; summed to a total severity points field per encounter.
- Aggregated inspection rows into encounter-level records for temporal and cohort analysis.
- Calculated facility age at time of each inspection from `bus_st_date` and `inspect_dt`; binned into four age groups: 0-3y, 3-7y, 7-15y, 15y+.
- Filtered neighborhood-level comparisons to neighborhoods with at least 30 restaurants to ensure meaningful comparisons.


## 3. Executive Summary

Pittsburgh restaurant inspection data reveals persistent geographic concentration of violations, limited improvement after citations, and a structural relationship between facility age and compliance.

In absolute terms, violation counts are highest in commercial dining cores: Central Business District, North and Central Oakland, Squirrel Hill South, and South Side Flats, largely driven by restaurant density and inspection frequency rather than per-restaurant performance. Normalized by restaurant count, a different set of neighborhoods emerges: Chateau, Central Lawrenceville, Lower Lawrenceville, and Shadyside show disproportionately high shares of cited establishments, pointing to localized structural and environmental contributors.

Post-citation improvement is limited. Among 16,364 consecutive inspection pairs, 48.1% of restaurants worsened after a prior citation, 43.6% improved, and 8.3% showed no change, with no clear upward trend over time. Facility age compounds the problem: restaurants aged 15 years or more record the highest mean severity scores (7.46 points per encounter), compared to 6.80 for the youngest cohort (0-3 years), suggesting that aging infrastructure is a structural driver independent of operator behavior.

Temporally, violation counts and severity peaked around 2015-2016, eased through 2018-2019, dropped sharply in 2020, and have been climbing again through 2023-2025, now approaching mid-decade peak levels.


## 4. Key Findings

### 4.1 Spatial Distribution of Violations

Choropleth mapping reveals two distinct pictures depending on how violations are measured.

**By absolute count,** commercial dining cores accumulate the most recorded violations: Central Business District, North and Central Oakland, Squirrel Hill South, and South Side Flats. This largely reflects restaurant density and inspection frequency rather than worse per-restaurant performance.

<p>
<img src="images/choropleth_total_violations.png" width="800" alt="Choropleth: total violations by neighborhood">
</p>

**Normalized by restaurant count,** a different set of priority neighborhoods emerges: Chateau, Central Lawrenceville, Lower Lawrenceville, and Shadyside each have disproportionately high shares of cited establishments. Violation types in these areas lean toward pest management and facility-condition issues such as floors, walls, and ceilings, suggesting environmental and structural factors are recurring contributors.

<p>
<img src="images/choropleth_pct_restaurants_with_violations.png" width="800" alt="Choropleth: percent of restaurants cited by neighborhood">
</p>

**Within hotspot neighborhoods,** violations concentrate further at the establishment level. The top five offenders in the Central Business District report over five times the neighborhood average, making operator-level intervention more cost-effective than broad neighborhood campaigns. Cleaning and sanitization, maintenance, temperature control, and handwashing account for the large majority of issues across all neighborhoods.

<p>
<img src="images/top5_Central_Business_District.png" width="800" alt="Top 5 violators: Central Business District">
</p>

<p>
<img src="images/pie_violation_categories.png" width="800" alt="Violation category breakdown">
</p>

### 4.2 Temporal Trends and Post-Citation Improvement

Monthly violation counts and severity scores follow a consistent multi-phase pattern:

- **2014-2016:** coverage ramps up and both series peak, reflecting either intensified inspection activity or elevated non-compliance during that period.
- **2017-2019:** gradual easing in counts and severity, suggesting some normalization before the pandemic.
- **2020:** a sharp trough consistent with COVID-19 disruptions to inspections and restaurant operations.
- **2021-2025:** a sustained rebound approaching mid-decade peak levels, warranting closer review of whether this reflects increased enforcement activity or a genuine rise in non-compliance.

<p>
<img src="images/monthly_violations_count.png" width="800" alt="Monthly violation count (2014-2025)">
</p>

<p>
<img src="images/monthly_total_severity.png" width="800" alt="Monthly total severity points (2014-2025)">
</p>

Post-citation improvement is limited and inconsistent. Among 16,364 consecutive inspection pairs for the same facility, 48.1% worsened, 43.6% improved, and 8.3% showed no change. There is no clear upward trend in improvement rates over time, suggesting that inspection enforcement and operator responsiveness remain inconsistent across the sector.

| Outcome | Share of Pairs |
|---|---|
| Worsened | 48.1% |
| Improved | 43.6% |
| No change | 8.3% |

### 4.3 Facility Age and Compliance

Compliance tends to erode with facility age. The youngest establishments (0-3 years) average 4.60 violations and 6.80 severity points per encounter, the lowest across all cohorts. Both metrics rise through the 3-7 year and 7-15 year groups, and the oldest facilities (15+ years) record the highest severity (7.46 points) with comparable violation counts (4.96). The pattern is non-linear but directionally consistent, pointing to aging infrastructure and procedural fatigue as structural contributors rather than purely behavioral ones.

| Age Group | Mean Violations | Mean Severity Points |
|---|---|---|
| 0-3 years | 4.60 | 6.80 |
| 3-7 years | 4.95 | 7.10 |
| 7-15 years | 4.88 | 7.54 |
| 15+ years | 4.96 | 7.46 |

<p>
<img src="images/agegroup_mean_violations.png" width="800" alt="Mean violations by facility age group">
</p>

Chain operators perform slightly better on average than independent restaurants, though the gap fluctuates across years and neighborhoods. This suggests that standardized operating procedures rather than ownership type per se are the operative factor.

<p>
<img src="images/avg_violations_chain_nonchain.png" width="800" alt="Mean violations: chain vs. non-chain">
</p>


## 5. Recommendations

Based on the findings above, the following recommendations are proposed for public-health officials and city managers.

**Q1: Spatial Clustering and Where to Focus Resources**
- Prioritize operator-level interventions in the Central Business District, North and Central Oakland, and South Side Flats, where the top five offenders per neighborhood account for a disproportionate share of total violations.
- Schedule targeted re-inspections in Chateau, Central Lawrenceville, Lower Lawrenceville, and Shadyside based on normalized citation rates rather than absolute counts alone.
- Publish a neighborhood dashboard with monthly violation counts, share of restaurants cited, and top repeat offenders to create public accountability and inform residents.

**Q2: Temporal Trends and Improving Post-Citation Compliance**
- Require automatic follow-up inspections within 30 days for any establishment cited for cleaning and sanitization violations, the most common category across all neighborhoods.
- Track the share of consecutive inspection pairs showing improvement year over year as the primary KPI. The current baseline of 43.6% improved against 48.1% worsened is the benchmark to beat.

**Q3: Facility Age and Addressing Structural Drivers**
- Offer a small conditional maintenance grant and technical-assistance visits for restaurants aged 15 years or more, particularly in neighborhoods with recurring pest management or facility-condition violations.
- Formalize a best-practices program drawing on chain-operator protocols to raise the compliance baseline for independent restaurants, which consistently underperform chains on average severity.


## 6. Project Structure and Quickstart

```
Project/
├── requirements.txt              # Python dependencies
├── FinalReport_final.ipynb       # Notebook: preprocessing, visualization, analysis
├── images/                       # Exported figures referenced in this README
│   ├── agegroup_mean_severity.png
│   ├── agegroup_mean_violations.png
│   ├── avg_severity_chain_nonchain.png
│   ├── avg_violations_chain_nonchain.png
│   ├── choropleth_pct_restaurants_with_violations.png
│   ├── choropleth_total_violations.png
│   ├── diff_avg_severity.png
│   ├── diff_avg_violations.png
│   ├── monthly_total_severity.png
│   ├── monthly_violations_count.png
│   ├── pie_Central_Lawrenceville.png
│   ├── pie_Central_Oakland.png
│   ├── pie_Chateau.png
│   ├── pie_Lower_Lawrenceville.png
│   ├── pie_Shadyside.png
│   ├── pie_violation_categories.png
│   ├── share_improved_worsened_nochange_by_year.png
│   ├── top5_Central_Business_District.png
│   ├── top5_Central_Oakland.png
│   ├── top5_North_Oakland.png
│   ├── top5_South_Side_Flats.png
│   └── top5_Squirrel_Hill_South.png
├── violations.csv                # Filtered violation records (Pittsburgh restaurants only)
├── geo.csv                       # Geocoded facility locations
└── neighborhood.geojson          # Pittsburgh neighborhood boundary polygons
```

**1. Install dependencies**
```bash
pip install -r requirements.txt
```

**2. Place data files**

Download `violations.csv` and `geo.csv` from the [WPRDC link above](#2-data-overview) and `neighborhood.geojson` from the Pittsburgh neighborhoods source. Place all three in the project root.

**3. Run the notebook**
```bash
jupyter notebook FinalReport_final.ipynb
```

The notebook runs in order: package imports, geographic preprocessing, violation filtering and joining, neighborhood-level aggregation, choropleth mapping, top-restaurant bar charts, violation-category pie charts, monthly time-series analysis, post-citation improvement analysis, and facility age cohort analysis.


## 7. Limitations and Caveats

| Issue | Note |
|---|---|
| Geocoding coverage | Some records lack precise coordinates or fall outside neighborhood polygon boundaries; these were excluded from spatial maps and may slightly undercount violations in affected areas. |
| Inspection frequency bias | High-traffic commercial areas receive more frequent inspections, inflating absolute violation counts; normalized metrics (percent cited) partially address this but do not fully eliminate reporting bias. |
| Encounter-level aggregation | Analyses treat inspection encounters independently; repeated visits per operator are tracked for the post-citation improvement analysis but not for all other analyses. |
| Violation category granularity | The `description_new` field varies in specificity across records; grouping into broader categories required manual curation and may obscure finer distinctions within categories. |
| Chain classification | Chain vs. non-chain classification is inferred from facility type descriptions rather than a verified operator registry, which may introduce some misclassification. |


*For academic and research purposes only.*