# Road-Accident-Analysis-Project
📌 Project Overview

The Road Accident Analysis Dashboard is a data analytics and visualization project developed using Microsoft Power BI. The main objective of this project is to analyze road accident data in the United Kingdom for the years 2021 and 2022 and identify important patterns, trends, and factors contributing to road accidents.

The dashboard transforms raw accident data into meaningful insights through interactive visualizations, Key Performance Indicators (KPIs), and year-on-year comparisons. It helps users understand accident severity, vehicle involvement, road conditions, lighting conditions, and geographical accident distribution.

🎯 Project Objectives

Analyze total road accidents and casualties for 2021 and 2022.

Compare current-year (CY) and previous-year (PY) accident statistics.

Analyze casualties based on severity (Fatal, Serious, and Slight).

Identify vehicle types associated with the highest number of casualties.

Examine monthly accident trends and seasonal patterns.

Analyze casualties based on road type and urban/rural areas.

Study the impact of daylight and dark conditions on accidents.

Identify accident hotspots using geographical visualization.

Build an interactive dashboard with filters for better data exploration.

🛠️ Tools & Technologies Used

Microsoft Power BI – Dashboard development and visualization.

Power Query Editor – Data cleaning and transformation.

DAX (Data Analysis Expressions) – Calculations, KPIs, and year-on-year analysis.

CSV Dataset – Data storage and input.

Microsoft Bing Maps – Geographical accident visualization.

📂 Dataset Information

The project uses road accident data sourced from the UK Department for Transport (DfT).

Dataset Details:

Geographic Coverage: United Kingdom

Time Period: 2021–2022

Format: CSV

Records: Approximately 300,000+

Attributes: 30+ columns

Important Dataset Attributes:

Accident_Date

Accident_Severity

Number_of_Casualties

Vehicle_Type

Road_Type

Road_Surface_Conditions

Weather_Conditions

Light_Conditions

Urban_or_Rural_Area

Latitude and Longitude

⚙️ Project Workflow

The project follows the ETL (Extract, Transform, Load) process.

1. Extract

Collected road accident datasets for 2021 and 2022.

Imported CSV files into Power BI.

2. Transform

Removed duplicate records.

Handled missing and null values.

Standardized date formats.

Corrected data types.

Removed unnecessary columns.

Created a Date Dimension Table.

3. Load

Loaded the cleaned dataset into the Power BI data model.

Established relationships between tables.

Created DAX measures for analysis and visualization.

📊 Dashboard Features

The dashboard includes the following visualizations and analytical components:

KPI Cards: Total casualties, total accidents, fatal casualties, serious casualties, and slight casualties.

Casualties by Vehicle Type: Comparison of casualties involving cars, bikes, vans, buses, and other vehicles.

Monthly Trend Analysis: Current-year vs previous-year casualty comparison.

Casualties by Road Type: Analysis of single carriageways, dual carriageways, roundabouts, one-way streets, and slip roads.

Urban vs Rural Analysis: Distribution of casualties across urban and rural areas.

Light Conditions Analysis: Comparison of daytime and nighttime casualties.

Geographical Analysis: Interactive map showing accident locations across the UK.

Interactive Filters: Road Surface and Weather Conditions slicers.

📈 Key Insights & Results

The dashboard provides the following major findings for 2022:

Analysis

Result

Total Casualties

195.7K

Total Accidents

144.4K

Fatal Casualties

2.9K

Serious Casualties

27.0K

Slight Casualties

165.8K

Casualties involving Cars

155,804

Casualties involving Vans

15,905

Casualties involving Bikes

15,610

Urban Area Casualties

61.9%

Rural Area Casualties

38.1%

Daytime Casualties

73.8%

Nighttime Casualties

26.2%

Important Observations

Total casualties decreased by 11.9% compared to 2021.

Total accidents decreased by 11.7%.

Fatal casualties showed a significant decline of 33.3%.

Cars accounted for approximately 79.6% of total casualties.

Single carriageways contributed approximately 74% of casualties.

Urban areas accounted for 61.9% of casualties.

Approximately 26.2% of casualties occurred in dark conditions.
