# GEDI and Sentinel-2 Validation
# GEDI Canopy-Height Labels and Sentinel-2 Validation: Hurricane Helene

These two notebooks are the GEDI lidar part of the project *Multimodal Attention U-Net Segmentation of Post-Helene Forest Disturbance in Western North Carolina*. Run them in order:

| # | Notebook | What it does | Runs in |
|---|---|---|---|
| 1 | `GEDI_Helene_Label.ipynb` | Downloads GEDI L2A lidar, filters the shots, and turns before/after canopy-height change into ~1 km damage labels | Google Colab + Google Drive |
| 2 | `gedi_sentinel2_validation.ipynb` | Compares those GEDI labels with the Sentinel-2 disturbance labels and U-Net predictions | Local Jupyter + Google Earth Engine |

Notebook 1 produces `gedi_labels_FINAL.csv` and `gedi_labels_FINAL.geojson`, and notebook 2 reads them.

---

## 1. `GEDI_Helene_Label.ipynb`: GEDI damage labels

### Purpose
GEDI measures canopy height directly. Comparing canopy height **before** and **after** Hurricane Helene (landfall 26 Sep 2024) at the same places gives an independent, structure-based signal of canopy loss. This doesn't depend on Sentinel-2 spectral indices.

### Data
| | |
|---|---|
| Product | GEDI L2A Elevation and Height Metrics, Version 002 (`GEDI02_A`), NASA LP DAAC, accessed with `earthaccess` |
| Study area | Bounding box 84.3–81.5°W, 35.0–36.6°N around the 17-county study area |
| Pre-storm window | 1 Sep 2023 – 25 Sep 2024 (52 granules, ~129 GB) |
| Post-storm window | 1 Oct 2024 – 31 Mar 2025 (59 granules, ~145 GB) |
| Key variable | `rh98`: height at which 98% of the returned laser energy is received (canopy-top height) |

### Steps
1. **Settings:** paths, study area, time windows and run switches, all in one cell.
2. **Download:** searches NASA Earthdata and downloads each granule to Google Drive one at a time. Files already on Drive are skipped.
3. **Extract and quality-filter:** keeps shots inside the study area with `quality_flag == 1`, `degrade_flag == 0`, `sensitivity > 0.90` and `0 < rh98 < 60 m`. Saves the results as parquet files.
4. **Compare before vs. after data:** height, beam sensitivity and day/night share.
5. **Matching experiments:**
   - 5a: shot-level matching (≤100 m apart, ground elevation within 30 m)
   - 5b: grid cells of ~0.5, 1 and 2 km, with all shots and with nighttime-only shots
6. **Nighttime ~1 km grid:** 0.01° cells with at least 5 nighttime shots in each period.
7. **Final labels:** ΔRH98 = mean post-storm minus mean pre-storm RH98 per cell:

   | Label | Rule | Meaning |
   |---|---|---|
   | high | Δ < −8 m | Major canopy loss |
   | moderate | −8 ≤ Δ < −2 m | Partial canopy loss |
   | none | −2 ≤ Δ ≤ +2 m | Within GEDI measurement error |
   | gain | Δ > +2 m | Not physically possible within months, so treated as noise |

8. **Checks:**
   - the ΔRH98 histogram with the label thresholds
   - the core impact zone around Asheville (83.0–82.5°W, 35.4–35.8°N) vs. the rest of the area
   - how the label counts change with other "high" thresholds
9. **Summary table.**

### Run switches
Downloading (~274 GB) and extracting take hours, and they only need to run once. Both are **off** by default:
```python
RUN_DOWNLOAD = False
RUN_EXTRACT  = False
```
With both off, the notebook starts from the saved parquet files and finishes in a few minutes. Turn them on only to rebuild from raw granules; you'll need a NASA Earthdata login.

### Outputs (saved to `MyDrive/GEDI_Helene_Timeframe/`)
| File | Content |
|---|---|
| `pre_shots_filtered.parquet`, `post_shots_filtered.parquet` | Quality-filtered GEDI shots |
| `distribution_check.png` | Pre- vs. post-storm height, sensitivity and solar elevation |
| `gedi_labels_100m_elev.csv/.geojson` | Shot-level matching results |
| `grid_resolution_comparison.csv` | Grid-size and nighttime comparison table |
| `gedi_labels_nighttime_final.csv/.geojson` | ~1 km nighttime cells, −5 m "high" threshold |
| **`gedi_labels_FINAL.csv/.geojson`** | **Final labels, −8 m "high" threshold** |
| `gedi_labels_final.png`, `gedi_labels_final_checks.png` | Label map and checks |

### Key results
- **Shots after quality filtering:** 439,453 pre-storm and 604,935 post-storm.
- **Nighttime shots:** 303,664 pre-storm and 304,314 post-storm.
- **Final labels:** 3,601 cells of about 1 km, with a median of 24–26 shots per cell.
- **Classes:** high 533 (14.8%), moderate 1,169 (32.5%), none 946 (26.3%), gain 953 (26.5%).
- **Mean ΔRH98:** −1.8 m (SD 6.5 m).
- **Core impact zone:** mean ΔRH98 of −6.9 m (n = 40), vs. −1.7 m elsewhere (n = 3,561).

---

## 2. `gedi_sentinel2_validation.ipynb`: GEDI vs. Sentinel-2

### Purpose
Checks whether the Sentinel-2 disturbance labels and U-Net predictions agree with independent GEDI canopy-height change.

### Requirements
- A Google Earth Engine account with access to project `geospatialfinalproject` and the assets in `projects/geospatialfinalproject/assets/Hurricane_Helene_BA`:
  - `helene_21band_inputs`: Sentinel-2 bands and change indices (ΔNDVI, ΔNDMI, ΔNBR)
  - `helene_binary_labels`: threshold labels (1 = loss, 0 = unchanged, 255 = excluded)
  - `helene_valid_tiles`
- **In the notebook folder:**
  - `gedi_labels_FINAL.csv` and `gedi_labels_FINAL.geojson` from notebook 1
  - `western_nc_helene.geojson`: study-area boundary
  - `helene_unet_2024_full_study_area_10m.tif`: full-area U-Net prediction map
- **Python packages:**
  - `earthengine-api`, `geemap`, `pandas`, `numpy`, `scikit-learn`
  - `matplotlib`, `seaborn`, `scipy`
  - `geopandas`, `shapely`, `pyproj`, `rasterio`
  - `folium`, `requests`, `Pillow`

Run `ee.Authenticate()` once per machine, then run the cells from top to bottom.

### Analyses
1. **Point comparison:**
   - samples the Sentinel-2 label at the 10 m pixel at each GEDI cell's center
   - drops excluded pixels (255)
   - converts GEDI labels to two classes: high and moderate become *damaged*; none and gain become *undamaged*
   - builds a confusion matrix, with Sentinel-2 as the reference
2. **Cell-level comparison:** for each ~1 km GEDI cell, computes:
   - the share of valid pixels flagged as disturbed
   - the median ΔNDVI and ΔNBR
   - the 10th and 50th percentiles of ΔNDVI and ΔNBR

   It then correlates each with ΔRH98 using Spearman's ρ, at minimum valid-coverage levels of 0%, 10% and 25%.
3. **Disturbance groups:** ΔRH98 for cells with 0%, >0–10%, >10–50% and >50–100% of their area flagged.
4. **Case studies:** individual cells (e.g. 3050 and 3094) viewed with pre- and post-storm aerial imagery from NC OneMap, NAIP and NOAA's Helene emergency imagery.
5. **Map overlays:**
   - GEDI cells with lower RH98, drawn on the Sentinel-2 labels
   - the same cells drawn on the full-area U-Net predictions
   - an interactive Folium map

### Outputs
| File | Content |
|---|---|
| `confusion_matrix.png` | GEDI vs. Sentinel-2 confusion matrix (counts and row-normalized) |
| `gedi_vs_s2_scatter.png` | ΔRH98 vs. ΔNDVI, ΔNDMI and ΔNBR |
| `agreement_map.png` | Where GEDI and Sentinel-2 agree or disagree |
| `gedi_s2_comparison.csv` | Point comparison table (367 rows) |
| `gedi_s2_full_cell_comparison.csv` | Flagged share for each GEDI cell |
| `gedi_s2_continuous_comparison.csv` | Cell-level medians and percentiles |
| `gedi_cells_overlapping_disturbance.csv` | GEDI cells that contain flagged pixels, by damage class |
| `gedi_sentinel2_map.html` | Interactive map |
| `gedi_sentinel2_static_map.png`, `helene_study_area_sentinel2_gedi.png` | Static map figures |
| `helene_2024_full_area_unet_gedi_overlay.png` | GEDI height decreases drawn on the full-area U-Net map |

### Key results
- **Point comparison:** 848 GEDI cell centers were sampled. 367 had a valid Sentinel-2 label: 347 unchanged and 20 loss.
  - **Overall agreement:** 61.9% (TN = 218, TP = 9, FP = 129, FN = 11).
  - **Most of the agreement is on undamaged locations.** Of the 20 Sentinel-2 loss pixels, GEDI also showed loss at 9. Of the 138 cells where GEDI showed loss, only 9 were flagged by Sentinel-2.
- **Cell-level correlation:** across 894 cells with valid Sentinel-2 pixels, the correlation between ΔRH98 and the flagged share or median index change was weak (Spearman ρ between −0.06 and −0.12).
- **Overlay with the full U-Net map:** of 423 GEDI locations with lower RH98 inside the study area:
  - 114 fall on flagged pixels
  - 294 fall on unflagged pixels
  - 15 have no prediction
- **Coverage:** only 1.88% of all flagged pixels fall inside GEDI cells.

### Notes and limitations
- **Different scales.** Each GEDI value summarizes a ~1 km cell. The point comparison uses a single 10 m pixel at the cell center, which explains much of the disagreement.
- **The reference is the threshold rule.** The point and cell comparisons use `helene_binary_labels`, which come from the threshold rule. They are not ground truth.
- **GEDI labels are noisy.** About 26% of cells show impossible height gains, and few cells fall in the most damaged area.
- **Local file paths.** Some cells save to the working directory of the machine where they were run (one printed path is a local Windows folder). Update the paths for your own setup.

---

## Suggested citation of the data
- **GEDI L2A V002:** Dubayah, R. et al. (2021). *GEDI L2A Elevation and Height Metrics Data Global Footprint Level V002.* NASA LP DAAC. doi:10.5067/GEDI/GEDI02_A.002
- **Sentinel-2:** ESA Copernicus, accessed through Google Earth Engine.
- **NC OneMap orthoimagery:** NC Center for Geographic Information and Analysis.

## Authors
Jazmin Green and Kabita Paudel, North Carolina State University.
