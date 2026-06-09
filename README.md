# Ferula_ovina_Habitat_Suitability_Modeling
Supporting data and scripts for hybrid GAM–Bayesian Belief Network habitat suitability modeling of Ferula ovina in Iran.
README
Supplementary Data Description
This repository contains the datasets and supplementary files used in the study:
“From Correlation to Causation: A Hybrid GAM–BBN Framework Reveals Environmental and Grazing Controls on the Habitat Suitability of Ferula ovina”
The supplementary materials support the development, calibration, and validation of both the Generalized Additive Model (GAM) and Bayesian Belief Network (BBN) used for habitat suitability assessment of Ferula ovina in the semi-arid mountainous rangelands of western Isfahan Province, Iran.

Folder Structure
1. Environment Variable
The folder Environment Variable contains GIS-based environmental datasets used in both the GAM and BBN modeling frameworks.
Subfolders
•	caco3 — Soil calcium carbonate content
•	clay — Soil clay content
•	Dem — Digital Elevation Model (DEM)
•	ec — Soil electrical conductivity
•	om — Soil organic matter
•	ph — Soil pH
•	sand — Soil sand content
•	silt — Soil silt content
•	Slope — Terrain slope
•	sp — Mean annual precipitation
Data Formats
The subfolders contain raster datasets and associated GIS files in formats including:
•	.tif
•	.asc
•	.aux
•	.rrd
•	.xml
•	.xls
These environmental layers were used to quantify species–environment relationships, generate habitat suitability maps, and parameterize the Bayesian Belief Network.

2. Present and Absent
The folder Present and Absent contains species occurrence datasets used for habitat suitability modeling.
Subfolders
•	Present point — Geographic locations where Ferula ovina was recorded
•	Absent point — Geographic locations where Ferula ovina was absent
Data Formats
The occurrence datasets are provided as GIS shapefile components, including:
•	.shp
•	.dbf
•	.shx
•	.prj
•	.sbn
•	.sbx
These datasets were used for calibration and validation of the GAM and BBN models.

Independent Validation Dataset
File
BBN_Validation_Data_31_Sites.xlsx
This Excel file contains environmental variables, observed vegetation cover, and Bayesian Belief Network (BBN) predictions for 31 independent validation sites.
An additional independent validation was conducted using field data reported by Iravani [30]. Environmental conditions from 31 sites were entered into the BBN model, and predicted habitat suitability values were compared with observed Ferula ovina vegetation cover.
The worksheet included in this file is:
•	Validation_Data

Variable Definitions
Variable	Description / Unit
Site_ID	Validation site identifier
Elevation (m)	Elevation above sea level
Slope (%)	Terrain slope percentage
Aspect	Slope aspect direction
Mean_Annual_Precipitation (mm)	Mean annual precipitation
Mean_Annual_Temperature (°C)	Mean annual temperature
Clay_Content (%)	Soil clay content
Organic_Matter (%)	Soil organic matter content
Calcium_Carbonate (%)	Soil calcium carbonate content
Ferula_ovina_Cover (%)	Observed Ferula ovina vegetation cover
Good_Habitat_Suitability (%)	Predicted probability of good habitat suitability
Moderate_Habitat_Suitability (%)	Predicted probability of moderate habitat suitability
Poor_Habitat_Suitability (%)	Predicted probability of poor habitat suitability

Statistical Analysis File
File
Independent_validation_Analysis.mtw
This Minitab file contains the statistical analyses used for independent validation of the BBN model.

Notes
•	All supplementary materials are provided to support transparency and reproducibility of the hybrid GAM–BBN modeling framework.
•	Environmental variables were jointly used within both the Generalized Additive Model (GAM) and Bayesian Belief Network (BBN).
•	GIS datasets are provided in raster and shapefile formats compatible with standard GIS software.
•	The datasets support habitat suitability modeling, sensitivity analysis, and independent validation presented in the manuscript.


## Contact
Hossein Bashari  
Isfahan University of Technology  
Email: hbashari@iut.ac.ir

