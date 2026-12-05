# Hurricane Helene Forest Disturbance Mapping Using Attention U-Net

## Project Overview

This project investigates forest disturbance following Hurricane Helene 
in September 2024 across western North Carolina using remote sensing, 
geospatial analysis, and deep learning.

The research integrates Sentinel-2 optical imagery, Sentinel-1 Synthetic 
Aperture Radar (SAR), terrain variables, historical seasonal vegetation 
changes, GEDI LiDAR observations, and NC OneMap aerial imagery to map 
and assess potential forest disturbance.

Two Attention U-Net configurations are developed to investigate different 
combinations of environmental input features for binary forest disturbance 
segmentation.

## Project Objectives

- Define the geographic study area across western North Carolina.
- Acquire and preprocess pre- and post-hurricane satellite imagery.
- Analyze vegetation changes using spectral vegetation indices.
- Develop threshold-derived forest disturbance labels.
- Investigate historical seasonal vegetation changes.
- Develop 15-band and 24-band Attention U-Net segmentation models.
- Examine the spatial relationship between predicted disturbance, 
  terrain, and radar backscatter.
- Assess potential forest disturbance using GEDI and aerial imagery.
- Generate a regional forest disturbance map.

## Repository Structure

### Folders

| Folder | Description |
|---|---|
| `01_Study_Area_and_Exploratory_Analysis/` | Initial study area development, exploratory satellite imagery analysis, vegetation change analysis, and disturbance threshold development. |
| `All_Imagery_Collection/` | Collection of imagery, maps, and visualizations associated with the forest disturbance analysis. |
| `GEDI_Validation/` | GEDI LiDAR data processing and analysis of pre- and post-hurricane forest canopy height changes. |
| `Hurricane_Helene_Sentinel2_Forest_Disturbance/` | Organized Sentinel-2 preprocessing, vegetation change analysis, forest disturbance label generation, seasonal analysis, and geospatial data preparation workflow. |

### Jupyter Notebooks

#### `00_study_area_boundary_creation.ipynb`

Defines and creates the western North Carolina study area boundary.

The notebook includes:

- Geographic boundary preparation.
- County selection and spatial processing.
- Study area visualization.
- Exporting the study area as a GeoJSON file.

#### `sentinel2_data_analysis.ipynb`

Contains the initial Sentinel-2 satellite data acquisition and 
exploratory analysis.

The notebook includes:

- Google Earth Engine initialization.
- Sentinel-2 surface reflectance imagery acquisition.
- Satellite imagery availability analysis.
- Cloud masking and imagery preprocessing.
- Monthly satellite imagery composites.
- Vegetation index calculations.
- Temporal vegetation change analysis.

#### `sentinel2_earthimg_analysis.ipynb`

Contains the extended geospatial analysis and preparation of forest 
disturbance data for deep learning (Broken up in `01_Study_Area_and_Exploratory_Analysis')

The notebook includes:

- Pre- and post-hurricane Sentinel-2 imagery comparisons.
- NDVI, NDMI, and NBR change calculations.
- Forest mask generation using ESA WorldCover.
- Vegetation change threshold development.
- NC OneMap aerial imagery acquisition and visual comparisons.
- Threshold-derived forest disturbance label generation.
- Historical seasonal vegetation change analysis.
- Seasonal disturbance filtering.
- Geospatial raster preparation and exports.
- Preparation of imagery and labels for model training.

#### `01_attention_unet_15band.ipynb`

Implements the 15-band optical Attention U-Net model for binary forest 
disturbance segmentation.

The model uses the following input features:

| Input Category | Number of Bands |
|---|---:|
| Pre-hurricane Sentinel-2 surface reflectance | 6 |
| Post-hurricane Sentinel-2 surface reflectance | 6 |
| Vegetation index changes | 3 |
| **Total** | **15** |

The notebook includes:

- Satellite imagery patch preparation.
- Input feature selection.
- Spatial training, validation, and testing partitions.
- Data normalization.
- Attention U-Net architecture.
- Model training and evaluation.
- Threshold-only baseline comparison.
- Forest disturbance prediction visualization.

#### `02_attention_unet_24band (1).ipynb`

Implements the multimodal 24-band Attention U-Net model by integrating 
optical satellite imagery with terrain, historical seasonal vegetation 
changes, and radar backscatter.

| Input Category | Number of Bands |
|---|---:|
| Pre-hurricane Sentinel-2 surface reflectance | 6 |
| Post-hurricane Sentinel-2 surface reflectance | 6 |
| Terrain features | 4 |
| Historical seasonal vegetation changes | 2 |
| Sentinel-1 radar features | 6 |
| **Total** | **24** |

The notebook includes:

- Multimodal input feature preparation.
- Spatial data alignment and normalization.
- Attention U-Net model training.
- Model evaluation and threshold-only baseline comparison.
- Historical seasonal input sensitivity analysis.
- Disturbance probability threshold analysis.
- Terrain and forest disturbance spatial analysis.
- Sentinel-1 radar backscatter comparisons.
- Aerial imagery comparisons.
- Forest disturbance prediction visualization.

### Data and Geospatial Files

| File | Description |
|---|---|
| `helene_patch_summary.csv` | Summary information associated with the imagery patches prepared for forest disturbance segmentation. |
| `helene_unet_2024_full_study_area_10m.tif` | Georeferenced forest disturbance prediction raster covering the study area at a spatial resolution of 10 meters. |
| `western_nc_helene.geojson` | Geographic boundary of the western North Carolina study area used for satellite imagery acquisition, spatial analysis, and mapping. |

## Data Sources

| Data Source | Purpose |
|---|---|
| [Sentinel-2](https://dataspace.copernicus.eu/) | Optical surface reflectance imagery and vegetation change analysis. |
| [Sentinel-1](https://dataspace.copernicus.eu/) | Radar backscatter and potential forest structural change analysis. |
| [ESA WorldCover](https://esa-worldcover.org/) | Forest land cover identification and forest mask generation. |
| [SRTM Digital Elevation Model](https://www.earthdata.nasa.gov/) | Elevation, slope, and slope direction information. |
| [GEDI LiDAR](https://gedi.umd.edu/) | Forest canopy height and structural change assessment. |
| [NC OneMap](https://www.nconemap.gov/) | Pre- and post-hurricane aerial imagery for visual assessment. |
| [Google Earth Engine](https://earthengine.google.com/) | Satellite imagery acquisition, geospatial processing, and data exports. |

## Vegetation Indices

The following vegetation indices are used to examine changes in forest 
conditions before and after Hurricane Helene.

| Index | Full Name | Purpose |
|---|---|---|
| NDVI | Normalized Difference Vegetation Index | Measures vegetation greenness. |
| NDMI | Normalized Difference Moisture Index | Examines vegetation moisture conditions. |
| NBR | Normalized Burn Ratio | Examines spectral changes associated with vegetation disturbance. |

Historical September-to-October vegetation changes from 2020–2022 are 
also used to provide seasonal context for the observed changes in 2024.

## Research Workflow

1. Study area boundary creation.
2. Satellite imagery acquisition and preprocessing.
3. Vegetation index calculation and change detection.
4. Forest mask generation.
5. Disturbance threshold development and aerial imagery inspection.
6. Threshold-derived reference label generation.
7. Historical seasonal vegetation analysis.
8. Terrain and Sentinel-1 radar feature preparation.
9. Spatial patch generation and dataset partitioning.
10. Attention U-Net model development and training.
11. Model evaluation and threshold-only baseline comparison.
12. GEDI and aerial imagery assessment.
13. Regional forest disturbance mapping.

## Technologies and Libraries

- Python
- Jupyter Notebook
- Google Earth Engine
- TensorFlow and Keras
- NumPy
- Pandas
- GeoPandas
- Rasterio
- Matplotlib
- Scikit-learn
- Geemap
- Shapely
- PyProj

## Getting Started

Clone the repository and install the required Python libraries.

```bash
pip install earthengine-api geemap geopandas rasterio numpy pandas \
matplotlib scikit-learn tensorflow shapely pyproj jupyter
```

Google Earth Engine authentication and an authorized Google Cloud 
project are required for satellite imagery acquisition and processing.

```python
import ee

ee.Authenticate()
ee.Initialize(project="your-google-cloud-project")
```

Open the Jupyter notebooks to explore the individual stages of the 
research workflow.

Some notebooks require externally downloaded satellite imagery, 
GeoTIFF files, model weights, or Google Earth Engine assets. Update 
local file paths and Earth Engine project information as necessary 
before executing the notebooks.

## Research Notes

The forest disturbance reference labels are generated using spectral 
vegetation change thresholds. These labels represent potential forest 
disturbance rather than independently verified hurricane damage.

GEDI LiDAR observations and NC OneMap aerial imagery are used as 
supplementary sources of information for assessing forest disturbance.

## Authors

- Jazmin Green — M.S. Computer Science, North Carolina State University
- Kabita Paudel — Ph.D. Geospatial AI, North Carolina State University

## Academic Project

CSC 716 — Geospatial Artificial Intelligence  
North Carolina State University  
Fall 2026
