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
2. Add a free Census API key in the census chunk.
3. Open `geoai_chargewise.Rmd` in RStudio and Knit to HTML.

## Files
- `geoai_chargewise.Rmd`: source code
- `geoai_chargewise.html`: knitted report
