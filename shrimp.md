[Home](index.html) | [About](about.html) | [Resume](resume.html) |
[Covid](covid.html) | [Atlanta](atlanta.html) |
[Shrimp](shrimp.html) | [Cholera](cholera.html)


--- 
# [Sustainable Shrimp Farm]
**Tools:** [ArcGIS Pro, ArcGIS Living Atlas, OpenStreetMap]
**Completed:** [October 2026]
![ This map provides the most suitable locations for a shrimp farm in Nicoya, Costa Rica. The criteria taken into consideration is areas close to salt water, suitable land cover, close to roads, close to rivers and on flat ground. The most suitable areas are scored from 1-10, with 10 being the most suitable location. Additionally, the map has been color coated, with red being the least desirable area and green the most suitable area.](images/shrimp.png)
## The question
[The map provides the most suitable location to build a shrimp farm and also provides the lest suitable locations based on the land, water and access to roads.]
## Data
[Roads feature class: Data downloaded from OpenStreetMap obtained from GeoFabrik. Rivers feature class: Data downloaded from OpenStreetMap obtained from GeoFabrik. Land_Cover raster: Derived from the ArcGIS Living Atlas Sentinel-2 10m Land Use/Land Cover Time Series (for 2023) and enriched with data from OpenStreetMap obtained from GeoFabrik. Slope and Hillshade rasters: Derived from the ArcGIS Living Atlas Terrain image service. Study_Area feature class: Created by the tutorial’s authors. All other data layers are derived from the layers listed above. World Imagery layer sources: Esri, Maxar, Earthstar Geographics, and the GIS User Community. All Adobe Stock images are ©2025 Adobe Stock. All rights reserved.]
## Method
[Suitability model scores were taken by creating different layers to include: close to salt water, on suitable land cover, close to roads, close to rivers and on flat ground. All layers were added on the contents pane in ArcGIS Pro. I then scored the criteria and reclassified it, then used a raster calculator. I then located the 5 best regions for a shrimp farm.]
## A design choice I made and why
[The colors selected are an accurate representation of what the area looks like. The water is blue, the trees are a dark green, bare ground is brown and a lighter green was used for crops. These colors were selected because a reader can easily distinguish the land area by just looking at the map. The legend only needs to be referred to for items such as flooded vegetation and built area.]
## A limitation of this map
[A limitation to this map is that it relies on weighted criteria and available data, which is not a real-world condition. Some locations identified as suitable may not actually be suitable enough for a shrimp farm.]
## What I would do differently
[One thing I would improve the accuracy of locating a suitable location for a shrimp farm would be that I would use more recent satellite imagery and more up to date geographic data to ensure more accurate results. I would also evaluate the weighting system to make sure each criterion has the same level of importance.]
---
[Back to all projects](index.html)
