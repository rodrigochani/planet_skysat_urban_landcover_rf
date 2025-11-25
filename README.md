# planet_skysat_urban_landcover_rf

Urban land-cover classification over Berlin (and a Milan test case) using
PlanetScope and SkySat imagery with a Random Forest model.

This repository is part of a small GeoAI portfolio focused on practical
remote-sensing pipelines with reproducible Jupyter notebooks.

## Project overview

- **Goal:** classify urban land cover (e.g. vegetation, built-up, water)
  using high-resolution satellite imagery.
- **Data:**
  - PlanetScope 4-band stack over Berlin
  - SkySat pan-sharpened imagery (Berlin / Milan)
  - Manually digitized training polygons for different land-cover classes
- **Method:**
  - Feature extraction from multi-band imagery
  - Sampling of training pixels from vector polygons
  - Random Forest training and evaluation
  - Inference over the full scene and export of a classified GeoTIFF

The workflow is implemented in a single notebook:

- `notebooks/urban_landcover_RF.ipynb`

## Repository structure

```text
.
├─ README.md
├─ requirements.txt
├─ .gitignore
├─ data/
│   ├─ raw/    # PlanetScope / SkySat rasters (not tracked in git)
    ├─ vector/ # Training polygons and masks (not tracked in git)
│   └─ proc/   # Processed images     
├─ notebooks/
    └─ urban_landcover_RF_milan.ipynb

