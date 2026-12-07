# Team: Power & Progress

**Team Members:**
1. Ishaan Sarna 
2. Yoyo Shi
3. Peter Sukstorf
4. Henry Park 

**Project Overview** /n
Access to reliable and affordable electricity is an important component of economic development. This project aims to explore the relationship between electricity access and economic development using the analysis and visualization skills we have developed throughout the first half of the semester.

**Research Question** /n
How is electricity access associated with  economic development across different countries? How do these relationships vary by region, income groups, and other demographic characteristics?

**Data** /n
For the purpose of answering our research questions, we will be using the World Bank datasets. For our final deliverable, we aim to create a dashboard that presents a comparitive analysis of electricity access and development across several countries, including Cambodia, Ethiopia, Honduras, Kenya, Liberia, Myanmar, Nepal, Niger, Nigeria, Rwanda and Zambia.

**Intended Audience** /n
Our primary audience is global development decision-makers and policy-makers, including international organizations and development institutions, such as the World Bank and United Nations, as well as national government agencies. The project is designed to make data-driven insights accessible and useful to audiences in the energy access, infrastructure planning, and economic development spaces. 

**Data Dictionary** 
 - *Country* Country in which the household was surveyed.
 - *HH_ID* Household ID. Used as identification across survey categories.
 - *Subdivision1* Indicates the household's local province.
 - *Subdivision2* Indicates the household's local county.
 - *UrbanOrRural* Indicates whether the household is in an urban/rural environment.
 - *ElectrificationStatus* Indicates whether the household has access to electricity.
 - *HouseholdSize* Indicates the number of people living in the household.
 - *DwellingType* Indicates the type of dwelling the household lives in.
 - *DwellingOwnership* Indicates whether the respondent owns their dwelling.
 - *DwellingRoomsNumber* The number of rooms present in the dwelling.
 - *BankAccount* Indicates whether the household has a bank account with a formal institution.
 - *GridConnected* Indicates whether the household is connected to the electric grid.
 - *NumYearsGridConnected* The number of years a household has been connected to the electric grid.
 - *GridConnectionFeeLocal* The fee for connecting to the grid (local currency). 
 - *GridConnectionFeeUSD* The fee for connecting to the grid (converted to USD).
 - *InternalWiringFeeLocal* The fee for internal wiring (local currency).
 - *InternalWiringFeeUSD* The fee for internal wiring (converted to USD).
 - *ElectricityBillPriceLocal* The price of electricity over the past month (local currency).
 - *ElectricityBillPriceUSD* The price of electricity over the past month (converted to USD).
 - *ElectricityConsumptionkWh* Household electricity consumption in the last month (in kilowatt-hours).
 - *OutageDurationHours* The number of hours of outages/blackouts in the past week.
 - *MobilePhonesOwned* Indicates whether the household owns at least 1 mobile phone.
 - *WillingToPayForConnection* Indicates whether the household is willing to pay for a new electric grid connection.
 - *EstimateOfElectricitySpendingLocal* An estimate of the amount of money spent on electricity in the past month (local currency).
 - *EstimateOfElectricitySpendingUSD* An estimate of the amount of money spent on electricity in the past month (local currency).

**Reproducing our analysis:** 

Step 1: Data Source /n
We searched for "MTF" data from Energy Data-World Bank Group database (https://energydata.info/organization/world-bank-grou). We found 15 results from the search, and we went through each country's link and downloaded all the raw data zip file we could find. Among the 11 countries, we selected only African Countries, and only the countries that has a large compiled dataset of the questionnaire (each country has a different file name for their compiled dataset). We eventually narrowed our sample size down to 5 countries: Kenya, Liberia, Niger, Rwanda, and Zambia.

Step 2: Data Wrangling /n
We gathered as a group and went through the questionnaire to select questions that might help answer our research question. We then selected all the corresponding columns for each of the countries and compiled them into one large dataset. We converted the currency of different country into USD for standardization. We ran the summary statistics in R Studio and looked for extreme or weird values in our data. We cleaned the data in each column on a case-by-case basis (decisions explained in more details in Scripts/R/RegionSummaryTable.Rmd). We then created summary tables categorized by each country and subdivisions.

Step 3: Spatial Referencing /n 
With the data now summarized by level 1 and 2 subdivisions, we found geojson files from UC Davis's gadm database (https://geodata.ucdavis.edu/gadm/gadm3.6/) for our five countries. Then, we manually went through our subdivision datasets and changed the names to match with the names given to the subdivisions in the geojson files (removing and adding accents, spaces, hyphens, etc.). This allowed the two datasets to be merged and displayed visually both on ArcGIS and through a shiny dashboard.

Step 4: Presentation of Data /n 
To present our data, we used by ArcGIS and a shiny dashboard. ArcGIS required merging our subdivision data with maps of national subdivisions for our five countries in ArcGIS Pro, then uploading these data sets as feature layers to ArcGIS online. From there, we could imbed these layers into an ArcGIS Storymap: https://storymaps.arcgis.com/stories/6dd157eef9a047349dfd99d076db2a24  /n
Next, we also created a Shiny Dashboard (Dashboard.py found in /Scripts/Python), which allows a greater level of user interactivity. 

**AI Use Statement:** /n
ChatGPT was used to assist in the creation of the shiny dashboard, generating portions of the original code (that was then edited and changed by a human). AI was also used throughout the project to help determine the syntax of specific python and R functions as needed (instead of looking through forums or help documents). AI also helped debug some coding errors and generated some commit descriptions.
