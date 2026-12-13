# Storm Daniel in the Thessaly plain (2023)

Final project, GIS programming, M1 RISKS (IMREDD, Université Côte d'Azur). Marko Foster.

![Flooded days per pixel after Storm Daniel, 13 September to 30 December 2023](figures/fig5_flooded_days.png)

## My question
Which land-cover types on the Thessaly plain stayed flooded longest after Storm Daniel, based on a Sentinel-1 time series (September–December 2023) and ESA WorldCover?

## Hypothesis
Cropland in the low-lying area around the former Lake Karla stayed flooded longest, because it is flat and the water had nowhere to drain.

## Answer in short
Cropland stayed flooded longest of the land types: 127.2 km2 flooded, 73.8 days on average, median 86 days. The ranking holds when the threshold moves by 2 dB, with a smaller smoothing window, and without the doubtful 25 September image. Durations are minimums: 95.9 km2 was still flooded on 30 December 2023, the last image.

## Data
- Sentinel-1 GRD radar images (Earth Engine, COPERNICUS/S1_GRD), August-December 2023
- ESA WorldCover 2021 land cover (Earth Engine, ESA/WorldCover/v200)
- JRC Global Surface Water, to remove permanent water like the Karla reservoir
- Checks: SRTM DEM (USGS/SRTMGL1_003) and ERA5-Land hourly wind (ECMWF/ERA5_LAND/HOURLY)

## How I checked my answer
I compared my flood map with the Copernicus EMS map EMSN184 (18 December 2023): 101.2 km2 flooded in my map against 98.2 km2 in EMSN184, about 3 % apart, with different areas of interest, and the same flooded band by eye.

## How to run
1. Open `FOSTER_Marko_Project.ipynb` in Google Colab (File > Open notebook > GitHub, paste the link of this repository).
2. You need a Google Cloud project registered for Earth Engine. In the setup cell, replace `thessaly-flood` in `EE_PROJECT` with your own project ID.
3. Click *Runtime > Run all*. The first cell asks you to log in to Google Earth Engine.

All data come from Earth Engine; no local files are needed. Figures are saved in `figures/`. A full run takes about 12 minutes.
To run locally (PyCharm): `pip install -r requirements.txt`, then open the notebook and run all cells.

## Notebooks
- `FOSTER_Marko_Project.ipynb`: **final hand-in notebook** (question, data, method, results, limits and validation). Runs on its own.
- `01_sentinel1_availability.ipynb`: Sentinel-1 images over the Karla basin, choice of track (DESC orbit 7).
- `02_flood_maps.ipynb`: flood maps for 10 dates, Otsu threshold, flooded days per pixel.
- `03_results.ipynb`: flooded days per WorldCover class.
- `04_validation.ipynb`: threshold +/-2 dB, smoothing check, 18 December map for EMSN184.
- `NOTES.md`: decisions, numbers and limitations.

## Use of AI
Claude (Anthropic) and Claude Code were used in this project. What they did, and how I checked it, is declared in the notebook: section 0, the AI log, and the writing declaration above the sources (section 7).