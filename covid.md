[Home](index.html) | [About](about.html) | [Resume](resume.html) |
[Covid](covid.html) | [Atlanta](atlanta.html) |
[Shrimp](shrimp.html) | [Cholera](cholera.html)

 
 --- 

## COVID-19 Case Rates by Zip Code, New York, 2020

**Tools:** ArcGIS Pro, ArcGIS Online.

**Completed:** September 2026

This map depicts COVID-19 case density rates in New York by zip code. This map is a choropleth map which means that the map is color coated to depict different ranges of COVID-19 cases beginning with the lower range, which include cases between 26938.54-35224.44; this range is color coated a light yellow. As the COVID case numbers increase, a darker shade of yellow is given. The largest range of cases are between 50480.47-64422.22; this range is color coated a dark orange/brown color. Color coating the map visually assists in noticing the differences in case counts throughout New York. The ranges referred to as classes were put into five categories.

![COVID-19 case rates by Zip code](images/Layout1.png) 

*Interactive version, live as of September 2026: https://rccgis24.maps.arcgis.com/apps/instant/basic/index.html?appid=dbff8f374f0f4044b55f499244ce77f3 * 

 **Question:** The map answers which New York City zip code experienced the highest density of COVID-19 case rates by 100,000 residents. 

**Data:** COVID-19 Case Rates by Zip Code, New York, 2020, published by NYC Department of Health and Mental Hygiene in 2020, U.S. Census Bureau, open data portal. 

**Method:** In ArcGIS Pro, I searched data in the search box by selecting the COVID-19_ZCTA layer, then added the layer to the map. I then explored the Attribute table through the contents pane. I then performed attributes join using the zip code to search health information in the map. I then symbolized the layer design using colors to represent case rates. Finally, I exported the information to ArcGIS Online to create a swipe map. 

**A design choice I made and why:** The color scheme used was a sequential ramp. A sequential ramp runs light to dark, making it easy for readers to determine that the lighter color means less/lower and the dark means more, without having to explain it.

 **A limitation of this map:** A possible limitation to this map may be that it does not account for a margin of error or lack of representation of people who never tested for COVID or had no access to health care services. The map only represents reported cases.
 
 **What I would do differently:** One change I would make to this map would be that I would add the zip code labels to the map so the map reader can easily identify which areas have the highest and lowest COVID-19 case rates. Making this change would make it easier to connect the colors to specific neighborhoods.

---
[Back to all projects](index.html)

