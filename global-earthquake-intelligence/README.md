# Global Earthquake Intelligence Dashboard

## Project Overview

This project is an interactive Tableau dashboard built using earthquake event data from the United States Geological Survey Earthquake Catalog.

The dashboard analyses the geographic distribution, magnitude, depth, frequency, and historical patterns of significant global earthquakes between 2015 and 2025.

The project demonstrates Tableau skills in geographic analysis, calculated fields, parameters, table calculations, bins, heatmaps, box plots, dashboard actions, dynamic titles, Viz in Tooltip, interactive filtering, and dashboard design.

## Dataset

Dataset source: United States Geological Survey Earthquake Catalog.

The dataset contains global earthquake events with fields such as:

* Event date and time
* Latitude
* Longitude
* Earthquake depth
* Magnitude
* Magnitude measurement type
* Event location
* Review status
* Station count
* Azimuthal gap
* Root mean square travel-time residual
* Horizontal error
* Depth error
* Magnitude error
* Reporting network

The dashboard focuses on earthquakes of magnitude 5.0 or greater recorded between January 2015 and December 2025.

The raw dataset is not stored in this repository. It can be downloaded from the official USGS Earthquake Catalog.

## Dashboard Preview

![Dashboard Preview](./images/dashboard_preview.png)

![Dashboard Preview](./images/dashboard_preview.png)

![Dashboard Preview](./images/dashboard_preview.png)

## Analytical Questions

This dashboard explores the following questions:

1. Where are significant earthquakes concentrated globally?
2. Which regions record the highest earthquake activity?
3. How do earthquake magnitude and depth relate?
4. How frequently do earthquakes reach magnitude 6, 7, or 8?
5. How has global earthquake activity changed over time?
6. Which years and months recorded unusually high activity?
7. Where did the strongest earthquakes occur?
8. How do earthquakes differ across depth categories?
9. Which individual earthquake events stand out?
10. How reliable are the available earthquake measurements?

## Tools Used

* Tableau
* Tableau calculated fields
* Tableau parameters
* Tableau table calculations
* Tableau dashboard actions
* USGS Earthquake Catalog
* CSV data source

## Dashboard Pages

### 1. Global Overview

The Global Overview dashboard presents the overall scale and geographic distribution of earthquake activity.

### 2. Magnitude and Depth Analysis

This dashboard examines the relationship between earthquake magnitude and underground depth.

### 3. Historical Patterns

This dashboard analyses how earthquake activity changed between 2015 and 2025.

### 4. Earthquake Explorer

The Earthquake Explorer allows users to investigate individual earthquake events.

The dashboard contains an interactive map, event table, selected-event details, coordinates, measurement errors, and a link to the corresponding USGS event page.

## Notes

The dashboard analyses historical earthquake records and is not intended to predict future earthquakes.

Magnitude, depth, event frequency, and measurement quality must be interpreted together. The presence of a large magnitude does not by itself describe the full impact of an earthquake.

The project is intended to demonstrate Tableau and geospatial analytics skills using an authoritative public dataset.
