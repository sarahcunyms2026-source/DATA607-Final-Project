# GeoAI ChargeWise: EV Charging Gaps in New York City
DATA 607 Final Project, Fall 2026 · Sarah Abdelrahman

**Research question:** Can EV registrations, household income, and public charging access identify current charging gaps and priority areas for new public EV chargers across NYC ZIP codes?

**Published report (RPubs):** https://rpubs.com/SarahMSDS/geoai-chargewise

## Data sources
- NY State DMV vehicle registrations (data.ny.gov Socrata API, CSV)
- DOE/NREL Alternative Fuel Stations API (JSON), with data.ny.gov fallback
- U.S. Census ACS 5-year API (median income, population by ZIP)

## Methods
Data cleaning and joins by ZIP, pivot to long format, exploratory plots, Leaflet station map, linear regression (income vs. EV adoption), Random Forest vs. linear model (MAE/RMSE), priority-ZIP ranking.

## Reproduce
1. `install.packages(c("tidyverse","jsonlite","randomForest","leaflet"))`
2. Open `geoai_chargewise_final.Rmd` in RStudio and Knit to HTML. No API keys are needed; a Census key is optional.

## Files
- `geoai_chargewise_final.Rmd`: **final source code** (matches the RPubs report)
- `geoai_chargewise_final.html`: **final knitted report**
- `geoai_chargewise.Rmd` / `.html`: earlier Dec 14 version, kept for reference
