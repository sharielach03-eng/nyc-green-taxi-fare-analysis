# NYC Green Taxi Fare Analysis

## Project Overview

This project analyzes New York City green taxi trip data using Tableau. The analysis explores fare distributions, trip counts by rate type, average trip distances, tipping patterns, and the relationship between payment methods and recorded tips.

The project was completed as a hands-on data analytics exercise using a Tableau packaged workbook and a 2015 NYC Green Taxi trip dataset.

## Objectives

- Analyze the distribution of taxi fares.
- Compare trip counts across rate types.
- Examine average trip distances by rate type.
- Compare tips per mile across rate types.
- Investigate recorded tipping patterns by payment type.
- Interpret visualizations and identify potential explanations for observed patterns.

## Tools and Technologies

- Tableau
- Data visualization
- Exploratory data analysis
- NYC Green Taxi trip data (2015)

## Analysis and Key Findings

### 1. Fare Distribution

The fare histogram shows a right-skewed distribution. Most trips fall within the lower fare ranges, while a smaller number of trips have much higher fares, creating a long tail to the right.

A noticeable bump appears around $52–$54. One possible explanation is the flat fare associated with eligible trips between Manhattan and JFK Airport, which can cause multiple trips to have similar fare amounts.

![Fare Histogram](screenshots/fare-histogram.png)

### 2. Trip Count by Rate Type

The analysis compares the number of trips across rate types.

The three most common rate types in the analysis are:

1. Standard Rate
2. Negotiated Fare
3. JFK

Standard Rate accounts for the largest number of trips by a substantial margin in the displayed chart.

![Trip Count by Rate Type](screenshots/trip-count-by-rate-type.png)

### 3. Average Trip Distance by Rate Type

The average trip distance varies across rate types. Nassau has the highest average trip distance in the visualization, followed by Newark and JFK.

This comparison demonstrates how trip distance differs across the categories represented in the dataset.

![Trip Distance by Rate Type](screenshots/trip-distance-by-rate-type.png)

### 4. Tips per Mile by Rate Type

The analysis compares the average tip per mile across rate types.

Newark has the highest average tip per mile in the visualization, followed by JFK and Negotiated Fare.

This comparison focuses on tips relative to distance rather than total tips per trip.

![Tips by Rate Type](screenshots/tip-by-rate-type.png)

### 5. Recorded Tips by Payment Type

The analysis examines the distribution of tip-to-subtotal ratios by payment type.

Cash payments account for the largest number of trips with no recorded tip. However, a missing recorded tip does not necessarily mean that no tip was given. Some passengers may have tipped in cash directly to drivers, while others may not have left a tip.

For trips with recorded tips, the most common tip ratio appears to be approximately 20% of the subtotal.

![Tip Ratio Analysis](screenshots/tip-ratio-analysis.png)

## Skills Demonstrated

- Building and interpreting Tableau visualizations
- Analyzing distributions and identifying patterns
- Comparing categorical data
- Interpreting averages and ratios
- Communicating analytical findings
- Recognizing limitations in recorded data

## Project Files

- `tableau/NYC_Green_Taxi_Fare_Analysis.twbx` — Tableau packaged workbook containing the analysis.
- `screenshots/` — Images of the visualizations included in the project documentation.

## How to View the Project

1. Download the Tableau packaged workbook from the `tableau` folder.
2. Open the `.twbx` file in a compatible Tableau application.
3. Explore the worksheets and dashboards to review the visualizations and completed analytical questions.

## Data and Interpretation Notes

The analysis uses NYC Green Taxi trip data from 2015. The findings describe patterns in the available dataset and should not automatically be generalized to other years or all taxi trips in New York City.

Explanations for observed patterns, including the fare increase around $52–$54 and missing recorded cash tips, are interpretations rather than confirmed causes.

