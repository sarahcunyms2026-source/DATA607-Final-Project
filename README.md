# GeoAI ChargeWise: EV Charging Gaps in New York City
**DATA 607 Final Project, Fall 2026**

**Author:** Sarah Abdelrahman

**Instructor:** Professor Darwhin Gomez

**Research question:** Can EV registrations, household income, and public charging access identify current charging gaps and priority areas for new public EV chargers across NYC ZIP codes?

**Interactive report (GitHub Pages):** [geoai_chargewise.html](https://sarahcunyms2026-source.github.io/DATA607-Final-Project/geoai_chargewise.html)

**Published report (RPubs):** [rpubs.com/SarahMSDS/geoai-chargewise](https://rpubs.com/SarahMSDS/geoai-chargewise)

**Final R Markdown source:** [geoai_chargewise.Rmd](geoai_chargewise.Rmd)

**Project write-up:** [GeoAI_ChargeWise_Writeup.pdf](GeoAI_ChargeWise_Writeup.pdf)

**Presentation slides:** [GeoAI_ChargeWise_Presentation.pdf](GeoAI_ChargeWise_Presentation.pdf)

## Data sources
- [NY State DMV vehicle registrations](https://data.ny.gov/d/w4pv-hbkt) (data.ny.gov Socrata API, CSV)
- [DOE/NREL Alternative Fuel Stations API](https://developer.nrel.gov/docs/transportation/alt-fuel-stations-v1/) (JSON), with [data.ny.gov fallback](https://data.ny.gov/d/7rrd-248n)
- [U.S. Census ACS 5-year API](https://www.census.gov/data/developers/data-sets/acs-5year.html) (median income, population by ZIP), with Census summary-file fallback
- [NYC ZIP Code Tabulation Area boundaries](https://github.com/fedhere/PUI2015_EC) (GeoJSON)

## Methods
Data cleaning and joins by ZIP, pivot to long format, exploratory plots, linear regression (income vs. EV adoption), Spearman correlation (EVs vs. ports), Random Forest vs. linear model (MAE/RMSE), and priority-ZIP ranking.

**GIS maps:** an interactive charger map (Level 2 vs. DC fast layers), an interactive gap map with switchable layers (charging gap, priority score, EV adoption, income, borough boundaries, top 15 ZIPs), and a static top-10 priority map. All maps have legends, a scale bar and a north arrow, and use keyless Esri basemaps (street, light grey, satellite, topographic).

## Key results
- Income strongly predicts EV adoption (coefficient 0.98, p < 0.001, R² = 0.48)
- Public chargers only weakly follow EVs (Spearman ρ = 0.23, p = 0.002)
- Random Forest beat linear regression (MAE 3.63 vs 3.78; RMSE 9.52 vs 9.93)
- Top priority ZIPs: 11208 (Brooklyn), 10312 and 10306 (Staten Island)

## Reproduce
1. `install.packages(c("tidyverse","jsonlite","randomForest","leaflet","sf","ggspatial","ggrepel","rosm","prettymapr"))`
2. Open [geoai_chargewise.Rmd](geoai_chargewise.Rmd) in RStudio and Knit to HTML. No API keys are needed; a Census key is optional.

## Files
- [geoai_chargewise.Rmd](geoai_chargewise.Rmd): **final source code** (with GIS maps)
- [geoai_chargewise.html](geoai_chargewise.html): **final knitted report** (also served on [GitHub Pages](https://sarahcunyms2026-source.github.io/DATA607-Final-Project/geoai_chargewise.html))
- [GeoAI_ChargeWise_Writeup.pdf](GeoAI_ChargeWise_Writeup.pdf): project write-up
- [GeoAI_ChargeWise_Presentation.pdf](GeoAI_ChargeWise_Presentation.pdf) / [.pptx](GeoAI_ChargeWise_Presentation.pptx): presentation slides (script in speaker notes)
- [geoai_chargewise_final.Rmd](geoai_chargewise_final.Rmd) / [.html](geoai_chargewise_final.html): Dec 14 version before the GIS maps, kept for reference
