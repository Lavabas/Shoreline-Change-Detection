# Shoreline Change Detection of Parakrama Samudra, Sri Lanka (2000–2024)
## Overview

This project analyzes shoreline dynamics of Parakrama Samudra (Parakrama Samudraya), Sri Lanka, using multi-temporal Landsat imagery and cloud-based geospatial processing. The study compares shoreline positions between 2000 (Landsat 7) and 2024 (Landsat 9) to detect spatial changes over a 24-year period.

Parakrama Samudra is one of Sri Lanka’s largest and most historically significant reservoirs, playing a vital role in irrigation, agriculture, and regional water management. Monitoring its shoreline dynamics provides insight into hydrological variability, sedimentation, reservoir management, and climate impacts.

## Objectives
- Extract water bodies using NDWI (Normalized Difference Water Index)
- Derive shoreline boundaries using morphological operations
- Compare shoreline extent between 2000 and 2024
- Map and export shoreline change as GeoTIFF


## Tools & Technologies
1. Google Earth Engine (GEE)
2. xee (Earth Engine → xarray integration)
3. geemap
4. xarray
5. NumPy
6. SciPy (binary erosion)
7. rioxarray
8. Matplotlib
9. Python

## Dataset Information
### Landsat Collections Used
| Year | Satellite | Collection             |
| ---- | --------- | ---------------------- |
| 2000 | Landsat 7 | LANDSAT/LE07/C02/T1_L2 |
| 2024 | Landsat 9 | LANDSAT/LC09/C02/T1_L2 |

### Filtering Criteria
- Cloud cover < 10%
- Median composite
- Study area: Parakrama Samudra ROI
- Spatial resolution: ~30m
- Scale parameter: 0.0003 degrees

### Figure 1: Extracted shoreline of Parakrama Samudra derived from Landsat 7 (2000) using NDWI thresholding and morphological edge detection.
<img width="551" height="438" alt="image" src="https://github.com/user-attachments/assets/cf4ad90b-8ee3-4c5e-88f2-9ae18ba48d71" />

### Figure 2: Extracted shoreline of Parakrama Samudra derived from Landsat 9 (2024).
<img width="551" height="438" alt="image" src="https://github.com/user-attachments/assets/bc95ac40-ee77-47a9-89bf-621e8a07cd01" />

### Figure 3: Multi-temporal shoreline comparison Map of Parakrama Samudra showing spatial differences between 2000 (purple/blue tones) and 2024 (red tones).
<img width="565" height="432" alt="image" src="https://github.com/user-attachments/assets/e72593ff-0ab2-47a2-bfcc-9d384f285356" />

## Observed Changes:
1. Northern section shows noticeable reshaping.
2. Southern extension appears to have shifted outward in certain areas.
3. Some segments indicate possible water level fluctuation or sediment deposition.
4. Edge irregularities suggest hydrological variability and reservoir management effects.

## Key Insights
1. Shoreline geometry has changed over the 24-year period.
2. Variations likely influenced by:
- Seasonal and interannual water level changes
- Sedimentation processes
- Irrigation withdrawals
- Climate variability
3. Some areas show expansion, others contraction, indicating dynamic reservoir behavior.

## Notes & Assumptions
- NDWI threshold fixed at 0 (may vary seasonally).
- Median composites reduce cloud contamination but may smooth extremes.
- Shoreline represents detected water boundary, not surveyed boundary.
- Water level at acquisition time influences shoreline position.
- Landsat spatial resolution (~30m) limits fine-scale detection.

## Limitations
1. No ground validation data used.
2. Single composite year comparison (not full time series).
3. Reservoir level metadata not integrated.
4. Threshold-based water extraction may misclassify shadows.

## Potential Improvements
- Perform multi-year time series shoreline analysis.
- Integrate reservoir water level records.
- Use higher resolution imagery (Sentinel-2).
- Quantify shoreline displacement distance (buffer analysis).
- Calculate area change statistics.
