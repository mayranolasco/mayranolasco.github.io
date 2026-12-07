[Home](index.html) | [About](about.html) | [Resume](resume.html) |
[Covid](covid.html) | [Atlanta](atlanta.html) |
[Shrimp](shrimp.html) | [Cholera](cholera.html)

---


# Mayra Nolasco

 I am currently working on obtaining a Crime Analysis certificate and Associate's degree. The GIS course is a requirement to obtain      both the certificate and the Associates degree. GIS is an essential tool used by Crime Analyst in their day-to-day work; I'm hoping to be able to become well verse in creating maps.

 --- 

## COVID-19 Case Rates by Zip Code, New York, 2020
This map depicts COVID-19 case density rates in New York by zip code. This map is a choropleth map which means that the map is color coated to depict different ranges of COVID-19 cases beginning with the lower range, which include cases between 26938.54-35224.44; this range is color coated a light yellow. As the COVID case numbers increase, a darker shade of yellow is given. The largest range of cases are between 50480.47-64422.22; this range is color coated a dark orange/brown color. Color coating the map visually assists in noticing the differences in case counts throughout New York. The ranges referred to as classes were put into five categories.

![COVID-19 case rates by Zip code](images/Layout1.png) 

*Interactive version, live as of September 2026: https://rccgis24.maps.arcgis.com/apps/instant/basic/index.html?appid=dbff8f374f0f4044b55f499244ce77f3 * 

 **Question:** The map answers which New York City zip code experienced the highest density of COVID-19 case rates by 100,000 resident. 

**Data:** COVID-19 Case Rates by Zip Code, New York, 2020, published by NYC Department of Health and Mental Hygiene in 2020, U.S. Census Bureau, open data portal. 

**Method:** In ArcGIS Pro, I searched data in the search box by selecting the COVID-19_ZCTA layer, then added the layer to the map. I then explored the Attribute table through the contents pane. I then performed attributes join using the zip code to search health information in the map. I then symbolized the layer design using colors to represent case rates. Finally, I exported the information to ArcGIS Online to create a swipe map. 

**A design choice I made and why:** The color scheme used was a sequential ramp. A sequential ramp runs light to dark, making it easy for readers to determine that the lighter color means less/lower and the dark means more, without having to explain it.

 **A limitation of this map:** A possible limitation to this map may be that it does not account for a margin of error or lack of representation of people who never tested for COVID or had no access to health care services. The map only represents reported cases.

 --- --

 ## Atlanta Housing 
The map displays the housing grades given to different cities in Altlanta. Cities were graded from A-D, making “A” a more desirable, sought out neighborhoods. The grading can help identify if there’s a correlation between lower graded areas and poverty in comparison to those cities with a higher grade level. The information can assist in determining which areas may need to address housing resources and determine whether discriminatory processes are still affecting the communities with the lower grades.

![Atlanta Housing](images/Layout2.png)
**Question:** The map answers whether the lower graded cities, C and D are poverty stricken and if these neighborhoods are vacant/unpopulated. It also answers if the resources in these areas are appropriate.

**Data:** Redlining_Atlanta, 2024 Owner Households, 2024 Households W/Internet Broadbands. Atlanta Regional Commission (ARC). Published by the U.S Census Bureau via ArcGIS pro contents pane.

 **Method:** The input features were obtained through the contents pane, by using the enriched Analysis tools. The variable selected on this map were 2024 HHS with Non Interned Access (ACS 5-YR), 2024 Total Vacant Housing Units (ACS 5-YR), 2024 Owner Households (ACS 5-YR), 2024 Median Year Structure Built (Total Housing Units) (ACS 5-Yr), 2026 Hispanic Population (Esri), 2024 Households with 1+ Persons w/Disability (ACS 5-Yr), 2024, Households Receiving Food Stamps/SNAP (ACS 5-Yr), and 2024 Population with Income Below Poverty Level (ACS 5-Yr). I then added the Enriched Atlanta Layer and added it the map in ArcGIS Pro. Once the layers were added, I was able to view the data in the Attribute Table.

 **A design choice I made and why:** The colors selected for the grades makes it easy for the users to determine at first glance what areas are more desirable. Green generally means go or good, as to red means stop or of higher risk. Additionally, the letter grades are also self-explanatory.

**A limitation of this map:** A limitation of this map: The information does not account for the unhoused or those in the country illegally that may not participate or respond to census or government questionnaires. 

--- 

## Data sources 
- COVID-19 Case Rates by Zip Code, New York, 2020, U.S. Census, Census COVID-19 Data Hub - 2024 American Community Survey 1 Year Data Regional Commission, https://covid19-uscensus.hub.arcgis.com/
- NYC Department of Health and Mental Hygiene.
- 2024 American Community Survey 1 Year Data Regional Commission (ARC). Published by the U.S Census Bureau, https://www.census.gov/data/developers/data-sets/acs-1year.html
- Mapping Inequality Redlining Areas from Living Atlas.

## GIS Goals 

By the end of this term I would like to be well versed in using ArcGIS Pro and be able to create accurate maps to add to my portfolio. I struggled getting the maps I wanted to convert to PNG. A tried several different techniques, yet I was unable to receive the results I wanted. Additionally, I noticed a typo on the Layout1 image. Even after correcting it, saving it and exporting it, I received the same results. The verbiage should be Made by not May by. I’m hoping that I will be able to produce products acceptable for presentation to law enforcement agencies, so that they can be used as tools to address crime trends and to allow law enforcement to deploy the appropriate resources needed in different neighborhoods. I would like to provide excellent tools to provide a safe environment for the public.



