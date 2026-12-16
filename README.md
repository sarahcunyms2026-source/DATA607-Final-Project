# GeoAI ChargeWise: EV Charging Gaps in New York City
DATA 607 Final Project, Fall 2026 · Sarah Abdelrahman

**Research question:** Can EV registrations, household income, and public charging access identify current charging gaps and priority areas for new public EV chargers across NYC ZIP codes?

**Published report (RPubs):** https://rpubs.com/SarahMSDS/geoai-chargewise

**Project write-up:** [GeoAI_ChargeWise_Writeup.pdf](GeoAI_ChargeWise_Writeup.pdf)

**Presentation slides:** [GeoAI_ChargeWise_Presentation.pdf](GeoAI_ChargeWise_Presentation.pdf)

## Data sources
- NY State DMV vehicle registrations (data.ny.gov Socrata API, CSV)
- DOE/NREL Alternative Fuel Stations API (JSON), with data.ny.gov fallback
- U.S. Census ACS 5-year API (median income, population by ZIP), with Census summary-file fallback

## Methods
Data cleaning and joins by ZIP, pivot to long format, exploratory plots, Leaflet station map, linear regression (income vs. EV adoption), Spearman correlation (EVs vs. ports), Random Forest vs. linear model (MAE/RMSE), priority-ZIP ranking.

## Key results
- Income strongly predicts EV adoption (coefficient 0.98, p < 0.001, R² = 0.48)
- Public chargers only weakly follow EVs (Spearman ρ = 0.21)
- Random Forest beat linear regression (MAE 3.60 vs 3.77)
- Top priority ZIPs: 11208 (Brooklyn), 10312 and 10306 (Staten Island)

## Reproduce
1. `install.packages(c("tidyverse","jsonlite","randomForest","leaflet"))`
2. Open `geoai_chargewise_final.Rmd` in RStudio and Knit to HTML. No API keys are needed; a Census key is optional.

## Files
- `geoai_chargewise_final.Rmd`: **final source code** (matches the RPubs report)
- `geoai_chargewise_final.html`: **final knitted report**
- `GeoAI_ChargeWise_Writeup.pdf`: project write-up
- `GeoAI_ChargeWise_Presentation.pdf` / `.pptx`: final presentation slides (script in speaker notes)
- `GeoAI_ChargeWise_Slides_with_Transcript.pdf`: slides with the presentation transcript
- `geoai_chargewise.Rmd` / `.html`: earlier Dec 14 version, kept for reference
