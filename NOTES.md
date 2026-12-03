# Project notes (decisions and limitations)

## Decisions
- Event: Storm Daniel floods, Thessaly, Greece (September 2023).
- Question: which land-cover types stayed flooded longest (total flooded days per pixel, September-December 2023).
- Study area: HydroSHEDS level 8 watershed around the former Lake Karla, 1542 km2. Includes Larissa city and land toward Farsala. Kept level 8 to save time.
- Period: August-December 2023 (August = dry reference before the storm, rainfall started 4 September).
- Data: Sentinel-1 GRD (COPERNICUS/S1_GRD), VV band; ESA WorldCover v200 (2021); JRC Global Surface Water to mask permanent water (Karla reservoir).
- Independent check: Copernicus EMS map EMSN184 (still flooded near Lake Karla on 18 December 2023).
- Tools: Python in PyCharm, Google Earth Engine (project thessaly-flood, noncommercial Community tier), GitHub.
- Scope kept simple to fit time: one orbit track, one threshold for all dates, WorldCover only (no CORINE), EMSN184 compared by eye, threshold tested at +/-1 dB.
- Sentinel-1 availability (Aug-Dec 2023): 52 images from 4 tracks (ASC 102, ASC 175, DESC 7, DESC 80).
- Chosen track: DESCENDING orbit 7. Full coverage of the study area (1.00), 3 images before and 10 after the storm, 12 days between images.
- Not combining tracks (would give about 6 days between images, but different viewing angles). Kept one track to keep the method simple.
- Phase 4 (02_flood_maps.ipynb): dry reference = median of the 2 August images (DESC orbit 7). 10 flood maps from 13 September to 30 December 2023.
- Permanent water: JRC Global Surface Water v1.4, water at least 50% of the time (removes 36.1 km2, mostly the Karla reservoir).
- Threshold: Otsu on the most flooded date (13 September) = -17.39 dB, used for all dates. A pixel is flooded if below the threshold, darker than August, and not permanent water.
- Speckle smoothing: 50 m radius (chosen by Claude Code, not from a source).
- Flooded area: 131.8 km2 on 13 September, 95.9 km2 on 30 December.
- Flooded days: pixels flooded at least once were flooded 70.8 days on average, 109 days at most. Longest near the Karla reservoir.
- Phase 5 (03_results.ipynb): flooded days per ESA WorldCover class, 20 m scale. Classes with less than 1 km2 flooded treated as weak (min 1 km2 chosen by Claude Code).
- Result: Cropland stayed flooded longest among classes with real flooded area: 127.2 km2 flooded (16.1% of cropland), mean 73.8 days, median 86 days. Grassland 15.8 km2, mean 56.3 days. Tree cover 2.3 km2, mean 19.5 days. Built-up 1.2 km2, mean 58.1 days.
- Herbaceous wetland has the highest mean (80.3 days) but only 0.6 km2 flooded, too small to trust.
- Hypothesis (cropland near Karla stayed flooded longest) is supported.

## Limitations to write in section 6
- Study area is a HydroSHEDS watershed, not an official Karla basin boundary.
- WorldCover is from 2021, not 2023.
- Only Sentinel-1A in 2023 (Sentinel-1B no longer working), so about 12 days between images on one track. Flooded days are approximate.
- Simple threshold can miss flooded vegetation and flooded built-up areas (radar double bounce).
- Pixels still flooded on the last image in December: real duration is longer than measured.
- One image every 12 days on the chosen track, so flooded days are counted in steps of about 12 days.
- 25 September image shows only 74.6 km2 flooded, much less than the dates around it. Probably wind roughening the water (looks brighter on radar), not real drying.
- 50 m smoothing and the 50% JRC cut-off were chosen, not taken from a source.
- Medians bunch around 85-86 days because days are counted in 12-day steps.
- About 3.8 km2 labelled "Permanent water bodies" by WorldCover sits on the reservoir edge, outside the JRC mask.

## AI log notes for section 7
- Used Claude to frame the project (exercise A chat), choose data and plan the steps.
- Claude wrote the Sentinel-1 availability notebook (01_sentinel1_availability.ipynb). I set the project ID, ran it and checked the study area on the map.
- Claude's first study area (HydroSHEDS level 8) was a guess, not a verified Karla boundary. I checked it on the map: it covers the Karla area but is larger.
- Checked Claude's dataset claims on the Earth Engine pages: Sentinel-1 GRD and WorldCover v200 links were real and the facts matched.
- Setup problem: Python SSL certificate error on Mac blocked the Earth Engine login. Fixed by running "Install Certificates.command" for Python 3.14.
- Claude Code (in PyCharm) wrote and ran 02_flood_maps.ipynb in about 3 minutes. It flagged itself that two values (50 m smoothing, 50% JRC) were its own choice, and that 25 September looks like an image problem. I checked both maps by eye.