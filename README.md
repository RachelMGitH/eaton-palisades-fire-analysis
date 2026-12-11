# Visualizing Impacts of Eaton and Palisades Fires

## About:
This repository contains two notebooks: 
- `fire-scars-false-colour-image.ipynb` which combines Landsat 8 Satellite data with perimeters of the 2025 Eaton and Palisades fires to create a false colour image visualizing the resulting fire scars.
- `eji-eaton-palisades-fires.ipynb` which uses Environmental Justice Index (EJI) data alongside the fire perimeters to examine the social dimensions of these two fires.

### Highlights
- Data wrangling and exploration with `xarray` and `geopandas` for geospatial data
- Reprojecting CRS of geospatial data
- Plotting of true-colour and false-colour images
- Spatial joining of datasets 
- Creating and customizing a map using multiple datasets and `contextily`

### About the Data
The data is not housed in this repository. Across the two notebooks, three datasets are used:

#### 1.) Landsat Data
This dataset is composed of a simplified collection of bands (red, green, blue, near-infrared and shortwave infrared) from the Landsat Collection 2 Level-2 atmospherically corrected surface reflectance data, collected by the Landsat 8 satellite. This dataset was retrieved from the Microsoft Planetary Computer data catalog and clipped to an area surrounding the fire perimeters. It has been downloaded as a NetCDF file, and contains x and y coordinates, a time stamp, and values for red, green, blue, near infrared and shortwave infrared bands. The data was accessed from a google drive [https://drive.google.com/drive/folders/1USqhiMLyN8GE05B8WJmHabviJGnmAsLP].

#### 2.) Eaton and Palisades Fire Perimeters
This dataset contains fire perimeters for the Eaton and Palisades fires, sourced from CAL FIRE's Historical Fire Perimeter Dataset. Two files were downloaded, one for each fire, as GeoJSON files from [https://egis-lacounty.hub.arcgis.com/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about]. Each file contains one row with 24 columns recording geospatial information on the location of the periemeter and identifying details for the respective fire.  

#### 3.) EJI Data
The Environmental Justice Index measures the cumulative impacts of environmental burden on human health and health equity. EJI data from 2024 for California was downloaded from the [Centers for Disease Control and Prevention (CDC) and the Agency for Toxic Substances and Disease Registry (ATSDR)](https://www.atsdr.cdc.gov/place-health/php/eji/eji-data-download.html) in the geodatabase data format. 

### References
Galaz García, C. (2025). EDS 220: Working with Environmental Datasets [Course website](https://meds-eds-220.github.io/MEDS-eds-220-course/). Master of Environmental Data Science, Bren School of Environmental Science & Management, University of California, Santa Barbara. https://meds-eds-220.github.io/MEDS-eds-220-course/

Center, E. R. O. a. S. (2013). LANDSAT 8-9 Operational Land Imager / Thermal Infrared Sensor Level-2, Collection 2 [Dataset]. In USGS DOI Tool Production Environment. https://doi.org/10.5066/p9ogbgm6 

Palisades and Eaton dissolved fire perimeters (2025). (n.d.). https://egis-lacounty.hub.arcgis.com/maps/ad51845ea5fb4eb483bc2a7c38b2370c/about

Centers for Disease Control and Prevention and Agency for Toxic Substances and Disease Registry, “2024 Environmental Justice Index.” Dataset, 2024. Available: https://www.atsdr.cdc.gov/place-health/php/eji/eji-data-download.html

## Repository Organization
```
eaton-palisades-fire-analysis
│--  README.md
│--  fire-scars-false-colour-image.ipynb
│--  eji-eaton-palisades-fires.ipynb
│--  .gitignore
```

## Authors and Contributors
Author: [Rachel Miller](https://github.com/RachelMGitH)
Contributor: [Carmen Galaz García](https://github.com/carmengg)
