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
- Phase 6 (04_validation.ipynb): threshold moved 2 dB each way (-19.39 and -15.39 dB), as in course slide S06_B slide 13.
- Histogram 13 September: two peaks. Water around -24 dB, land around -12 dB. Otsu (-17.39 dB) sits in the dip between them.
- Flooded area 13 September: 119.0 / 131.8 / 182.6 km2 at -19.39 / -17.39 / -15.39 dB (-10% / +39%). 30 December: 90.0 / 95.9 / 121.9 km2.
- Asymmetric: -19.39 sits at the bottom of the dip, so a stricter cut loses little. -15.39 cuts into the land peak, so a looser cut adds many land pixels.
- Cropland stays the longest-flooded land class at all three thresholds. At -15.39 dB only WorldCover "Permanent water bodies" (4.4 km2, reservoir edge) ranks above it.
- Smoothing check: 25 m radius instead of 50 m gives 140.8 vs 131.8 km2 on 13 September (+6.8%) and 99.6 vs 95.9 km2 on 30 December (+3.9%). Kept 50 m radius (about 100 m across): small effect, flood covers large flat fields, results counted at 20 m.
- There is a Sentinel-1 image on 18 December 2023, the same day as the EMSN184 map.
- EMSN184 check: Copernicus EMS Risk and Recovery Mapping, P04 Flood Delineation 18/12/2023, AOI01 Karla Lake (500 km2, report p.6). Map PDF: https://mapping.emergency.copernicus.eu/download/EMSN184/EMSN184_01KarlaLake_P040FLDEL01_00OVERVIEW_v1.pdf . Report: https://civilprotection.gov.gr/sites/default/files/2024-01/EMSN184_Technical_Report_v01.pdf
- EMSN184 input: Sentinel-1A, 18/12/2023 04:31 UTC (report p.10 and p.12). Same day and same satellite as our 18 December image, so very likely the same image. This checks our method, not our data.
- EMSN184 flooded area 18/12/2023: 9815.4 ha = 98.2 km2 in their 500 km2 AOI (report p.17, Table 4-1). Ours: 101.2 km2 in our 1542 km2 study area. Different areas, so an order-of-magnitude check: about 3% apart.
- By eye: same flooded band from about Agia down to Karla reservoir, same patch east of the reservoir, same dry island in the middle. Both leave out the reservoir. Ours has small scattered specks in the north of the study area that EMSN does not show.
- EMSN184 map made by a semi-automatic approach, thematic accuracy 97.5% (map PDF, Map Information box).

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
- Flooded area depends on the threshold (+39% with a 2 dB looser cut), so areas are an order of magnitude, not a measurement.
- The 50 m radius filter removes flooded features narrower than about 100 m (channels, roads).
- In 02, the notebook text says "50 m circle" but the code uses a 50 m radius (about 100 m across). Fix the wording in the final notebook.
- EMSN184 used the same Sentinel-1A image date, so it is not fully independent data. It checks the method, not the satellite data.
- EMSN184 compared by eye and by total area only. Their AOI (500 km2) is smaller than our study area (1542 km2).

## AI log notes for section 7
- Used Claude to frame the project (exercise A chat), choose data and plan the steps.
- Claude wrote the Sentinel-1 availability notebook (01_sentinel1_availability.ipynb). I set the project ID, ran it and checked the study area on the map.
- Claude's first study area (HydroSHEDS level 8) was a guess, not a verified Karla boundary. I checked it on the map: it covers the Karla area but is larger.
- Checked Claude's dataset claims on the Earth Engine pages: Sentinel-1 GRD and WorldCover v200 links were real and the facts matched.
- Setup problem: Python SSL certificate error on Mac blocked the Earth Engine login. Fixed by running "Install Certificates.command" for Python 3.14.
- Claude Code (in PyCharm) wrote and ran 02_flood_maps.ipynb in about 3 minutes. It flagged itself that two values (50 m smoothing, 50% JRC) were its own choice, and that 25 September looks like an image problem. I checked both maps by eye.
- Asked Claude Code (read only) what speckle filter 02 uses. It found a 50 m radius, not a 50 m wide circle as the text said. I decided to test it instead of changing it.
- Claude Code built and ran 04_validation.ipynb (thresholds +/-2 dB, 25 m smoothing check, 18 December map). It checked the scale bar itself (50 m per pixel). I checked the histogram peaks by eye and that 02, 03 and NOTES.md were not changed (git status).