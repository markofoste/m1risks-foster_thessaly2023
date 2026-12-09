# Storm Daniel in the Thessaly plain (2023)

## My question
Which land-cover types on the Thessaly plain stayed flooded longest after Storm Daniel, based on a Sentinel-1 time series (September–December 2023) and ESA WorldCover?

## Hypothesis
Cropland in the low-lying area around the former Lake Karla stayed flooded longest, because it is flat and the water had nowhere to drain.

## Data
- Sentinel-1 GRD radar images (Earth Engine, COPERNICUS/S1_GRD), August-December 2023
- ESA WorldCover 2021 land cover (Earth Engine, ESA/WorldCover/v200)
- JRC Global Surface Water, to remove permanent water like the Karla reservoir
- Checks: SRTM DEM (USGS/SRTMGL1_003) and ERA5-Land hourly wind (ECMWF/ERA5_LAND/HOURLY)

## How I will check my answer
Compare my flood map with the Copernicus EMS map EMSN184, which shows the area still flooded near Lake Karla on 18 December 2023.

## How to run
1. Open `FOSTER_Marko_Project.ipynb` in Google Colab (File > Open notebook > GitHub, paste the link of this repository).
2. Click *Runtime > Run all*. The first cell asks you to log in to Google Earth Engine.
3. You need a Google Cloud project registered for Earth Engine. To use your own, change `project="thessaly-flood"` in the setup cell.

All data come from Earth Engine; no local files are needed. Figures are saved in `figures/`. A full run takes about 12 minutes.
To run locally (PyCharm): `pip install -r requirements.txt`, then open the notebook and run all cells.

## Notebooks
- `FOSTER_Marko_Project.ipynb`: **final hand-in notebook** (question, data, method, results, limits and validation). Runs on its own.
- `01_sentinel1_availability.ipynb`: Sentinel-1 images over the Karla basin, choice of track (DESC orbit 7).
- `02_flood_maps.ipynb`: flood maps for 10 dates, Otsu threshold, flooded days per pixel.
- `03_results.ipynb`: flooded days per WorldCover class.
- `04_validation.ipynb`: threshold +/-2 dB, smoothing check, 18 December map for EMSN184.
- `NOTES.md`: decisions, numbers and limitations.
