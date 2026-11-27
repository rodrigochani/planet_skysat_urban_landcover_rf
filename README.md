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

The Planet imagery was provided for the course and is not redistributed. The repository shows only derived classification maps, which contain class labels and no image values. See [Data credits and terms](#data-credits-and-terms).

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

*Classification maps derived from Planet imagery. Includes copyrighted material of Planet Labs PBC (Image © 2024 Planet Labs PBC). Axes are in pixels.*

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

The notebooks were cleaned for publication: paths now point to `../data/`, outputs were cleared, and bugs that stopped execution were fixed (a variable used before it was defined, an undefined name and an inconsistent helper name). Because the Planet imagery cannot be shared, they were checked end to end on synthetic rasters and polygons with the same layout. The land-surface-temperature analysis was done in Google Earth Engine and is not included.

## Data credits and terms

- **Planet SkySat and PlanetScope.** Image © 2024 Planet Labs PBC. The imagery was provided for non-commercial educational use within the course and is not redistributed here. The maps in `figures/` are derivative products that include copyrighted material of Planet Labs PBC. They contain only class labels, so the original imagery cannot be recovered from them.
- **Copernicus Urban Atlas 2018.** Generated using European Union's Copernicus Land Monitoring Service information; https://doi.org/10.2909/9911fe21-57f6-46fb-ae26-d76e7bb6378f. The authors reclassified the Urban Atlas legend into four classes, so the classes used here are a modified version of the original product. This work is not endorsed by the European Union.
- **Landsat.** Landsat 8-9 OLI/TIRS Collection 2 Level-2 data courtesy of the U.S. Geological Survey: Earth Resources Observation and Science (EROS) Center (2020), *Landsat 8-9 Operational Land Imager / Thermal Infrared Sensor Level-2, Collection 2* [dataset], https://doi.org/10.5066/P9OGBGM6.

## References

- Breiman, L. (2001). Random forests. *Machine Learning*, 45(1), 5–32. https://doi.org/10.1023/A:1010933404324
- Cohen, J. (1960). A coefficient of agreement for nominal scales. *Educational and Psychological Measurement*, 20(1), 37–46. https://doi.org/10.1177/001316446002000104
- Gorelick, N., Hancher, M., Dixon, M., Ilyushchenko, S., Thau, D., & Moore, R. (2017). Google Earth Engine: Planetary-scale geospatial analysis for everyone. *Remote Sensing of Environment*, 202, 18–27. https://doi.org/10.1016/j.rse.2017.06.031
- Pedregosa, F., et al. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research*, 12, 2825–2830.

## License

- Code written by the authors: MIT License, © 2025 the authors listed above (see `LICENSE`).
- Parts of the sample-extraction and GeoTIFF-export code follow tutorial material from the authors' coursework. Those parts remain the property of their original authors.
- Third-party data keep their own terms (see above).
