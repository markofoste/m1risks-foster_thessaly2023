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

## Limitations to write in section 6
- Study area is a HydroSHEDS watershed, not an official Karla basin boundary.
- WorldCover is from 2021, not 2023.
- Only Sentinel-1A in 2023 (Sentinel-1B no longer working), so about 12 days between images on one track. Flooded days are approximate.
- Simple threshold can miss flooded vegetation and flooded built-up areas (radar double bounce).
- Pixels still flooded on the last image in December: real duration is longer than measured.
- One image every 12 days on the chosen track, so flooded days are counted in steps of about 12 days.

## AI log notes for section 7
- Used Claude to frame the project (exercise A chat), choose data and plan the steps.
- Claude wrote the Sentinel-1 availability notebook (01_sentinel1_availability.ipynb). I set the project ID, ran it and checked the study area on the map.
- Claude's first study area (HydroSHEDS level 8) was a guess, not a verified Karla boundary. I checked it on the map: it covers the Karla area but is larger.
- Checked Claude's dataset claims on the Earth Engine pages: Sentinel-1 GRD and WorldCover v200 links were real and the facts matched.
- Setup problem: Python SSL certificate error on Mac blocked the Earth Engine login. Fixed by running "Install Certificates.command" for Python 3.14.