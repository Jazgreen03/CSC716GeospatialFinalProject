# Hurricane Helene – Sentinel-2 Forest Disturbance Analysis

This workflow uses Sentinel-2 imagery to identify potential forest disturbance following Hurricane Helene across 17 counties in Western North Carolina. It includes satellite imagery preprocessing, vegetation-change analysis, disturbance label generation, seasonal filtering, and training data preparation.

## 1. Setup

Install the required Python libraries:

```python
%pip install -r requirements.txt
```
OR

```bash
python -m pip install -r requirements.txt
```

Authenticate and initialize Google Earth Engine:
```python
import ee
ee.Authenticate()
ee.Initialize(project="geospatialfinalproject")
```
## Google Earth Engine Access

The research assets are stored in the following Google Earth Engine project:

- Project ID: `geospatialfinalproject`
- Asset folder: `Hurricane_Helene_BA`
- Asset path: `projects/geospatialfinalproject/assets/Hurricane_Helene_BA/`

### Access Permissions

Access has been granted to the following NC State accounts:

- rrvatsav@ncsu.edu
- rjain29@ncsu.edu
- kpaudel@ncsu.edu

### Access Instructions

1. Open the notebooks in the desired coding space.
2. Install the required Python libraries.
3. Run the existing Google Earth Engine authentication and initialization cells.
4. Authenticate using your authorized NC State email address.
5. Run the notebooks in the specified execution order.

No changes to the existing project ID or asset input paths are required.

Existing Earth Engine assets can be reused. Skip asset-creation
export cells if the assets already exist, as additional write
permissions are required to regenerate them.

Public sharing is restricted by organizational policies.
Additional users may request access from the repository owner.



### Earth Engine assets and access for terrain data and Sentinel 1- SAR data

The 24-band notebook (`02_attention_unet_24band.ipynb`) needs 12 bands that are **not** stored in the `.npz` patches. It downloads them for each patch from these Earth Engine assets:

| Bands | Earth Engine asset | Owner |
|---|---|---|
| `elevation`, `slope`, `aspect_sin`, `aspect_cos` (SRTM terrain) | `projects/gediexploration/assets/helene_topo_sar_inputs` | Kabita Paudel (kpaudel@ncsu.edu) |
| `pre_VV`, `pre_VH`, `post_VV`, `post_VH`, `dVV`, `dVH` (Sentinel-1) | `projects/gediexploration/assets/helene_topo_sar_inputs` | Kabita Paudel (kpaudel@ncsu.edu) |
| `typical_NDVI_change`, `typical_NBR_change` (2020–2022 fall history) | `projects/geospatialfinalproject/assets/Hurricane_Helene_BA/helene_fall_history_2020_2022` | Jazmin Green |

The terrain and Sentinel-1 asset lives in Kabita's GEDI Cloud project (`gediexploration`), not in the main project, so you need read access to both.

**How to get access**

1. Email kpaudel@ncsu.edu with the Google account you use for Earth Engine. That account will be added as a reader on `helene_topo_sar_inputs`. Rishabh Jain (rjain29@ncsu.edu) and Ranga Vatsavai (rrvatsav@ncsu.edu) already have access.
2. Authenticate once:
   ```python
   import ee
   ee.Authenticate()
   ```
3. The notebook calls `ee.Initialize(project="geospatialfinalproject")`. If your account isn't a member of that Cloud project, change it to your own Earth Engine-enabled project, for example `ee.Initialize(project="your-project-id")`. Reading the shared assets works from any project.
4. Check your access before running the notebook:
   ```python
   print(ee.Image("projects/gediexploration/assets/helene_topo_sar_inputs").bandNames().getInfo())
   ```
   You should see these 10 bands: `elevation, slope, aspect_sin, aspect_cos, pre_VV, pre_VH, post_VV, post_VH, dVV, dVH`. A "permission denied" or "not found" error means the asset hasn't been shared with your account yet.

**Local cache:** the first run of the *Prepare and check aligned inputs* section downloads each patch's extra bands into `helene_partner_terrain_patches/`, `helene_radar_patches/` and `helene_history_patches/`. Later runs read from these folders and skip Earth Engine for this step.


## 2. Required Inputs

| Input | Description |
|---|---|
| `western_nc_helene.geojson` | Study area boundary included in this folder. |
| Sentinel-2 L2A | Accessed through Google Earth Engine. |
| ESA WorldCover 2021 | Used to identify forested areas. Accessed through Google Earth Engine. |
| NC OneMap | Online aerial imagery used for visual comparison. |
| NOAA aerial imagery | Optional input for aerial validation in Notebook 07. |

### NOAA Aerial Imagery 

The NOAA aerial imagery file is required for `07_noaa_aerial_validation.ipynb`.

**Download Instructions:**

1. Open the [NOAA Hurricane Helene October 7, 2024 Imagery Archive](https://noaa-eri-pds.s3.amazonaws.com/index.html#2024_Hurricane_Helene/20241007a_RGB/).
2. Scroll and find link saying: 20241007a_RGB and then search for the exact filename using `Ctrl + F`:
   `20241007aC0821200w360130n.tif`
3. Download the TIFF file.
4. Place the file in the notebook's working directory (`/content/` if using Google Colab).
5. Run Notebook 07 after completing Notebook 05.

Due to its large size, this file is not included in the GitHub repository. It is only required for aerial validation and is not needed for model training.


## 3. Notebook Execution Order

Run notebooks 01–06 in numerical order using a shared Python session, as later notebooks depend on variables generated in earlier notebooks.

| Notebook | Description and Outputs |
|---|---|
| `01_sentinel2_preprocessing.ipynb` | Processes Sentinel-2 imagery and generates monthly composites and vegetation indices. |
| `02_aerial_coverage_and_composites.ipynb` | Examines aerial imagery coverage and generates comparison composites. |
| `03_threshold_and_seasonal_analysis.ipynb` | Evaluates vegetation-change thresholds and historical seasonal changes. |
| `04_refined_disturbance_labels.ipynb` | Generates refined binary forest disturbance labels. |
| `05_training_data_preparation.ipynb` | Generates 21-band inputs, label rasters, training tiles, class distributions, and spatial dataset splits. |
| `06_seasonal_filtering_and_exports.ipynb` | Generates seasonal filtering maps, statistics, and historical vegetation-change features. |
| `07_noaa_aerial_validation.ipynb` | Optional visual validation using aerial imagery and disturbance mask overlays. Run after Notebook 05. |

## 4. Default Parameters

| Parameter | Value |
|---|---|
| Processed imagery cloud coverage | Less than 20% |
| Pre-hurricane imagery | September 1–25, 2024 |
| Post-hurricane imagery | October 1–24, 2024 |
| Historical baseline | 2020–2022 |
| Composite method | Median |
| Vegetation indices | NDVI, NDMI, NBR |
| Initial disturbance threshold | ΔNBR ≤ -0.10 |
| Refined disturbance threshold | ΔNDVI ≤ -0.15 and ΔNBR ≤ -0.20 |
| Stable forest threshold | ΔNDVI ≥ -0.05 and ΔNBR ≥ -0.05 |
| Spatial resolution | 10 m |
| Coordinate system | EPSG:32617 |
| Tile size | 10 km × 10 km |
| Spatial grouping | 30 km × 30 km |
| Train/validation/test split | 70% / 15% / 15% |
| Random seed | 42 |

All additional experimental parameters are included in the notebooks.

## 5. Generated Outputs

The workflow generates:

- Sentinel-2 monthly composites and vegetation indices.
- Forest disturbance maps and binary reference labels.
- Historical seasonal-change maps and statistics.
- 21-band Sentinel-2 input stack.
- Historical vegetation-change features.
- Training input and label GeoTIFFs.
- Training, validation, and testing split CSV files.
- Aerial validation visualizations.

## 6. Important Execution Notes

- Place required input files in the current working directory.
- Run notebooks 01–06 in a shared Python session to preserve variables.
- Wait for Google Earth Engine exports to finish before downloading and reading generated GeoTIFFs.
- Notebook 05 requires access to the `helene_valid_tiles` Earth Engine asset. Its original export is not included.
- Notebook 07 requires the `helene_binary_labels` asset generated in Notebook 05.
- Large generated datasets are not included in this repository.

The saved notebook outputs are provided for reference. The complete split workflow has not been tested in a fresh runtime.

The disturbance labels are threshold-derived reference labels rather than independently verified ground truth.
