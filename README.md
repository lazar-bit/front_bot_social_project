# FRONT_BOT_SOCIAL

**FRONT_BOT_SOCIAL** is an automated Open-Source Intelligence (OSINT) project that monitors daily territorial changes during the Russian invasion of Ukraine. The pipeline performs fully automated geospatial analysis, generates maps and statistical graphics, and publishes daily updates to Mastodon.

🔗 **Mastodon:** https://mastodon.social/@frontbot

---

# Methodology

## Overview

FRONT_BOT_SOCIAL combines publicly available geospatial datasets with automated spatial analysis to identify, quantify, and visualize day-to-day frontline changes.

The workflow is fully automated through GitHub Actions and generates:

- Daily textual summaries
- Settlement reports
- Statistical graphics
- Frontline change maps
- Automated Mastodon posts

The entire pipeline runs without manual intervention.

---

# Data Sources

The project relies exclusively on publicly available datasets.

## DeepStateMap occupied territory dataset

Daily occupied-area polygons are obtained from an automated DeepStateMap extraction pipeline.

These polygons represent the estimated extent of Russian-controlled territory for each reporting date.

FRONT_BOT_SOCIAL does not independently determine territorial control; it analyzes publicly available geospatial data.

---

## OpenStreetMap settlement database

Settlement locations are derived from the OpenStreetMap (Geofabrik Ukraine extract).

Only populated places classified as:

- city
- town
- village

are included.

Each settlement is represented by its OpenStreetMap **place node**, corresponding to the approximate geographic centre (or representative location) of the settlement rather than its administrative or built-up boundary.

Where available, the OpenStreetMap population attribute is included as an approximate pre-conflict population.

---

## Administrative boundaries

Regional statistics are calculated using the geoBoundaries ADM1 administrative boundary dataset.

These polygons are used solely for regional aggregation of territorial changes.

---

# Daily Territorial Change Calculation

For each reporting day the pipeline:

1. Loads the latest occupied-area polygons.
2. Loads the previous day's polygons.
3. Merges all polygons from each day into a single geometry.
4. Calculates the geometric differences between the two dates.

Russian territorial gains are computed as:

```
Today's occupied area
−
Yesterday's occupied area
```

Ukrainian territorial gains are computed as:

```
Yesterday's occupied area
−
Today's occupied area
```

Only day-to-day changes are analysed.

No rolling averages or multi-day smoothing are performed.

---

# Area Calculation

All geometries are projected into the Equal Earth projection (EPSG:6933) before calculating areas.

This enables territorial changes to be reported in square kilometres while minimizing projection distortion.

All reported values are approximate surface-area estimates.

---

# Settlement Detection

Settlement reporting is based on spatial intersection.

Each settlement point is tested against the daily territorial change polygons.

A settlement is reported only when its representative OpenStreetMap place node intersects a newly detected territorial change.

This approach intentionally prioritizes reproducibility over subjective interpretation.

Because OpenStreetMap represents settlements using a representative point rather than their full boundary, the reported settlement should be interpreted as indicating that the settlement's representative location lies within the detected territorial change polygon. It should **not** be interpreted as evidence that the entire settlement has changed control.

---

# Regional Statistics

Daily territorial changes are intersected with Ukraine's ADM1 administrative boundaries.

For each oblast the pipeline calculates:

- Estimated Russian territorial gains
- Estimated Ukrainian territorial gains

These statistics are visualized using:

- Bar charts
- Proportional pie charts

---

# Mapping

Generated maps display:

- Three largest estimated Russian territorial gains
- Three largest estimated Ukrainian territorial gains
- CartoDB/OpenStreetMap basemap
- Automatically generated scale bar

These maps are intended for visualization and analytical purposes only.

---

# Social Media Automation

Every daily run automatically:

- Downloads the latest datasets from Kaggle
- Performs the spatial analysis
- Generates maps and charts
- Produces a daily summary
- Detects affected settlements
- Publishes a Mastodon post with maps
- Publishes the settlement report as a threaded reply
- Archives all generated outputs to the repository

---

# Reproducibility

The analytical workflow is deterministic.

Given identical input datasets, the pipeline will always produce identical outputs.

The project is implemented entirely using open-source software, primarily:

- pandas
- GeoPandas
- Shapely
- NumPy
- Matplotlib
- Contextily
- Mastodon.py

---

# Limitations

FRONT_BOT_SOCIAL is an automated analytical tool and should not be regarded as an official source of battlefield information.

Important limitations include:

- Results depend entirely on the accuracy and update frequency of the underlying public datasets.
- Daily polygon differences may contain small geometric artefacts introduced through source data updates or corrections.
- Settlement identification relies on representative OpenStreetMap place nodes rather than settlement boundaries.
- Population figures originate from OpenStreetMap and may be incomplete, outdated, or unavailable.
- Territorial estimates are intended for analytical and visualization purposes only and should not be interpreted as official military assessments.

---

# License

This project relies exclusively on publicly available datasets and open-source software. Users should consult the individual data providers for their respective licensing terms.# front_bot_social_project
