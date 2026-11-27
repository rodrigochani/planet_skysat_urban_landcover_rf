# Urban heat island in Milan and Berlin: land-cover mapping with Random Forest and Landsat LST

Final group project of the **[Machine Learning for Earth Observation and Data Fusion](https://en.unipv.it/en/node/1412)** Blended Intensive Programme (University of Pavia, 2025). The project characterises the urban heat island in **Milan** and **Berlin** by combining a Random Forest land-cover classification of very high resolution imagery (Planet SkySat and PlanetScope) with Landsat land surface temperature (LST).

**Authors:** Anahí Bianco, Bernardita Rivera, Camilo Barra, Guadalupe Escalante, Julieta Motter, Manuel Zeballos, Rodrigo José Chani, Silvana Palavecino and Sofía Paná.

## Assigned activities

1. Design a method to select training and validation samples from the **Copernicus Urban Atlas** land use / land cover legend.
2. Train and run a machine-learning model for each city separately.
3. Explore how land surface temperature relates to the land-cover classes at different spatial resolutions.

## Data

| Source | Resolution | Dates (2024) |
|---|---|---|
| Planet SkySat, pansharpened | 0.5 m | July or August |
| PlanetScope (3 scenes, stacked) | 3 m | January, July/August, December |
| Landsat Collection 2 Level-2, surface temperature band | 30 m (thermal sensor at 100 m) | same months |
| Copernicus Urban Atlas 2018 (EEA) | vector | — |

The Planet imagery was provided for the course and is not redistributed. Only derived classification maps are shown.

## Method

**Training samples.** The team reclassified the Urban Atlas legend into four classes: *water*, *bare soil*, *urban* and *green areas*. Sample sites came from polygon centroids with a 5 m buffer, 30 sites per class, each checked against high-resolution satellite basemaps. After the first classification, the team enlarged the training set: more pixels per class and new training areas in shaded built-up zones.

**Classification.** A pixel-based **Random Forest** (scikit-learn) was trained per city and sensor. Tree depth, and in some runs the number of trees, was chosen with **5-fold stratified cross-validation** maximising **Cohen's kappa**. The best model then classified the full scene, which was exported as a GeoTIFF.

**Temperature.** LST was derived from the Landsat Collection 2 surface temperature band (scale 0.00341802, offset 149 K) in Google Earth Engine, for dates in different seasons. Per-class LST statistics were computed for each sensor's classification. An urban-density index, the share of urban pixels in an 80 × 80 px moving window (240 m on PlanetScope), was correlated with LST.

## Results

| City | Sensor | Training pixels | Trees | Best depth | Kappa (5-fold CV) |
|---|---|---:|---:|---:|---:|
| Milan | PlanetScope | 294,454 | 50 | 19 | 0.415 |
| Milan | SkySat | 10,295,519 | 20 | 19 | 0.369 |
| Berlin | PlanetScope | 462,268 | 100 | 25 | 0.551 |
| Berlin | SkySat | 16,308,030 | 100 | 20 | 0.549 |

Values are from the team's metrics report. The final slides list the two Berlin kappas in the opposite order (0.549 for PlanetScope, 0.551 for SkySat); either way both sensors score about 0.55 in Berlin.

![Random Forest land-cover maps](figures/landcover_maps_rf.png)

*Classification maps derived from Planet imagery (© Planet Labs PBC). Axes are in pixels.*

![Kappa vs tree depth, Milan](figures/kappa_vs_depth_milan.png)

**Findings**
- Both cities have a large share of urban land cover.
- Every class is warmer in summer, a seasonal effect, and temperatures vary more within classes in summer.
- Milan reaches higher maximum temperatures than Berlin.
- In Berlin, mean LST by class ranks bare soil > urban > vegetation > water.
- Class differences in LST show up more clearly with the PlanetScope classification than with SkySat, because the 0.5 m SkySat pixels are far smaller than the Landsat thermal pixel.

## Limitations and next steps

- Cross-validation folds were drawn at random from pixels of the same polygons, so neighbouring, highly correlated pixels end up in both training and test folds. The kappas are therefore optimistic. Grouping folds by polygon or by spatial block would give a more realistic estimate.
- The thermal data (100 m native, 30 m product) are much coarser than the classifications, which limits the class-level temperature analysis.
- Planned improvements: add DEM and vegetation indices (NDVI, SAVI, EVI) as features, test SVM and CNN classifiers, use weather-station data, and analyse objects (homogeneous patches) and phenology across seasons.

## Repository structure

```text
.
├─ notebooks/
│  ├─ 01_urban_atlas_rest_api.ipynb       # EEA Urban Atlas 2018 REST service: layers, city boundary, raster export
│  ├─ 02_urban_landcover_RF_milan.ipynb   # samples, RF tuning, full-scene classification (PlanetScope, SkySat)
│  └─ 03_urban_landcover_RF_berlin.ipynb  # same workflow for Berlin
├─ figures/                               # maps and tuning curves shown above
├─ requirements.txt
└─ LICENSE
```

Expected local data layout (not tracked):

```text
data/
├─ raw/      stack_milan_planet_scope.tif, skysat_milan.tif
├─ vector/   Poligonos_Milan_32632.gpkg
├─ berlin/   Poligonos_Berlin.gpkg, Planetscope/*.tif, SkySat/*.tif
└─ proc/     classified GeoTIFFs
```

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab notebooks/
```

The notebooks were cleaned for publication: paths were made relative, outputs were cleared, and bugs that would stop execution were fixed (a variable used before it was defined and an undefined name). They were not re-run afterwards because the Planet imagery cannot be shared. The land-surface-temperature analysis was done in Google Earth Engine and is not included.

## Credits and license

- Copernicus Urban Atlas 2018 © European Union, Copernicus Land Monitoring Service, European Environment Agency (EEA). Landsat data courtesy of the U.S. Geological Survey. Planet imagery © Planet Labs PBC.
- Code: MIT License, © 2025 the authors listed above.
