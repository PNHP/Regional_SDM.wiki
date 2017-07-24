## Background

This serves as a guide to examine, compile, and pre-proprocess environmental data for use in our aquatic modeling approach. This page also provides information about the source, compilation, and pre-processing of NHD stream reaches (and associated catchments) that are used as modeling units for this project.  

## Data Downloads and Compilation

### National Hydrography Dataset (NHD)

The NHDPlus Version 2 dataset that includes stream reaches and catchments was downloaded for the Ohio, Mid-Atlantic, and Great Lakes Regions. Access to the dataset can be found [here](http://www.horizon-systems.com/nhdplus/NHDPlusV2_data.php) and documentation providing more information about the dataset can be found [here](http://www.horizon-systems.com/NHDPlus/NHDPlusV2_documentation.php). Once downloaded, we used ArcGIS software to merge stream reaches and catchments into single polyline and polygon feature classes, respectively. We then selected all catchments and stream reaches within our area of interest to produce our final stream reach and catchment data to be used in further data development, processing, and modeling. *NOTE* - we used intersect to select catchments and stream reaches within area of interest instead of clip to avoid clipping catchments/stream reaches at an inaccurate edge due to resolution differences found in HUC watersheds.

### StreamCat Data

StreamCat datasets were downloaded for the Ohio, Mid-Atlantic, and Great Lakes Regions. More information about the StreamCat data and for links to the data dictionary describing StreamCat variables can be found [here](ftp://newftp.epa.gov/EPADataCommons/ORD/NHDPlusLandscapeAttributes/StreamCat/WelcomePage.html). The StreamCat data for the different regions were merged. Although the StreamCat data are exclusively tabular, the values in the StreamCat dataset can be linked to the stream reaches and catchments in the NHDPlusV2 by their COMID. Through this unique identifier, values for StreamCat variables can be joined to the NHD stream reaches and/or catchments for a geospatial representation of the variables.

The following environmental variables found in the StreamCat dataset were used:

## Data Processing and Preparation

### Land Cover Data

We used the 2011 National Land Cover Dataset (NLCD) to derive catchment level riparian fragmentation metrics to be used in the aquatic models. The 16-class land cover classification scheme used by the 2011 NLCD was reclassified to 4 broad land cover classes that included natural, agriculture, developed, and open water (Table 1). The broader 4-class land cover  classification scheme allowed for more appropriate representation of land cover for wide-scale modeling. 

Table 1. Reclassification scheme used for preparing the NLCD data.
![](http://i.imgur.com/pnjxyZY.jpg)

In order to derive a land cover layer that most accurately characterized the riparian area represented by the NLCD, we took the following processing steps:


