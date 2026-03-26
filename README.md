# Serving Up Insights: Restaurant Violations in Pittsburgh

An exploratory data analysis project visualizing spatial and temporal patterns in restaurant food-safety violations across Pittsburgh neighborhoods.

## Overview

Restaurant inspection results are rarely visible to the people most affected by them. This project transforms Allegheny County inspection records into clear, accessible visualizations, helping Pittsburgh diners understand where and when violations occur, and whether food-safety conditions are improving over time.

## Research Questions

**Q1. Do food-safety violations cluster in particular neighborhoods?**
Identify geographic hotspots and characterize the types of violations most common in high-risk areas.

**Q2. How have violation trends changed over time, and do restaurants improve after being cited?**
Track violation counts and severity across years, and evaluate whether inspections lead to lasting compliance.

**Q3. Is there a relationship between a restaurant's age and its food-safety performance?**
Compare violation counts and severity across restaurants of different ages to uncover whether newer or older establishments perform better.

## Key Findings

**Q1. Spatial patterns**
- The top 5 neighborhoods with the most violations are Pittsburgh's main commercial and dining hubs: Central Business District, North and Central Oakland, Squirrel Hill South, and South Side Flats — driven by high restaurant density and customer traffic.
- Within these areas, the top 5 highest-violation restaurants report violation counts over 5× the neighborhood average.
- Neighborhoods like Chateau, Central Lawrenceville, and Shadyside show a higher *proportion* of restaurants cited despite lower total counts, with pest management and structural issues (floors, walls, ceilings) as recurring themes.
- The most common violation categories citywide are Cleaning and Sanitization, Fabrication/Design/Maintenance, Contamination Prevention, Cold Holding Temperatures, and Handwashing Facilities.

**Q2. Trends over time and post-citation improvement**
- Violation counts and severity peaked around 2015–2016, gradually eased through 2019, then dropped sharply in 2020 due to COVID-19 before rebounding from 2021 onward.
- By 2023–2025, both counts and severity show a renewed increase approaching mid-decade levels, signaling either intensified enforcement or rising non-compliance.
- Among 16,364 consecutive inspection pairs, only 43.6% of restaurants improved after being cited, while 48.1% worsened, suggesting limited persistence of corrective actions.

**Q3. Restaurant age and food-safety performance**
- Newest restaurants (0–3 years) show the strongest compliance, averaging 4.6 violations and 6.8 severity points.
- Violations and severity increase with age, peaking in the 15+ year group (4.96 violations, 7.46 severity points), likely due to aging infrastructure and procedural fatigue.
- The pattern is non-linear but generally upward, suggesting older establishments require stronger oversight and ongoing staff retraining.

## Data Sources

All datasets are publicly available:

- [Allegheny County Restaurant Inspection Violations](https://data.wprdc.org/dataset/allegheny-county-restaurant-food-facility-inspection-violations) (WPRDC, 2014–2025) — 405,474 rows, 22 columns
- [Allegheny Geocoded Food Facilities](https://data.wprdc.org/dataset/allegheny-county-restaurant-food-facility-inspection-violations/resource/112a3821-334d-4f3f-ab40-4de1220b1a0a) — geographic coordinates per facility
- [City of Pittsburgh Neighborhoods GeoJSON](https://spcgis-spc.hub.arcgis.com/datasets/city-of-pittsburgh-neighborhoods/explore) — neighborhood boundary polygons

## Project Structure

```
Project/
└── FinalReport_final.ipynb    # End-to-end notebook: data preprocessing, analysis, and visualizations
```

## Quickstart

**1. Install dependencies**
```bash
pip install -r requirements.txt
```

**2. Open the notebook**
```bash
jupyter notebook FinalReport_final.ipynb
```

The notebook covers data preprocessing, geographic joining, and analyses for all three research questions in order.

## Methodology

- Filtered the full dataset to Pittsburgh restaurant records only
- Spatially joined inspection data with geocoded facility coordinates and neighborhood boundary polygons
- Aggregated violations at the neighborhood level for choropleth mapping
- Used time-series analysis to track trends and evaluate post-citation improvement
- Calculated restaurant age from `bus_st_date` to compare compliance across age groups


*For academic and research purposes only.*