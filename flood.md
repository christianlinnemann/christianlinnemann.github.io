
[Home](index.html) | [About](about.html) | [Resume](resume.html) | [COVID-19](covid.html) | [Broadband](broadband.html) | [Wildfire](wildfire.html) | [Flood Risk](flood.html)

---

# Impact of Flooding on Pharmacy Accessibility in Vermont

**Tools:** ArcGIS Online, Map Viewer, Spatial Analysis, Two-Step Floating Catchment Area (2SFCA)

**Completed:** December 2, 2026

## Pharmacy Accessibility Without Flooding

![Vermont pharmacy supply-demand ratios under normal conditions without flooding](images/No_Flood_Map.png)

## Pharmacy Accessibility During Flooding

![Vermont pharmacy supply-demand ratios under modeled flooding conditions](images/Flood_Risk_Map.png)

[View the interactive Vermont pharmacy accessibility map](https://arcg.is/1OjHOC3)

## The question

How could flooding affect access to pharmacies and essential medications for communities throughout Vermont?

## Data

This project uses geographic data representing pharmacy locations, population distribution, travel areas, and flood-related accessibility conditions. These datasets were used to evaluate pharmacy supply and population demand under normal and flooding scenarios.

## Method

I used ArcGIS Online to conduct a spatial accessibility analysis based on the Two-Step Floating Catchment Area (2SFCA) method. The analysis included creating buffer areas, summarizing population within travel areas, and calculating pharmacy supply-demand ratios for both flooding and no-flooding scenarios. I then mapped the results to examine geographic differences in pharmacy accessibility.

## A design choice I made and why

I used a sequential color scheme ranging from light yellow to dark purple to represent pharmacy supply-demand ratios. I maintained the same geographic extent, map scale, and general layout for both scenarios to make their spatial patterns easier to compare.

## A limitation of this map

The analysis represents modeled accessibility rather than actual pharmacy availability during an emergency. It does not necessarily account for pharmacy operating hours, medication inventories, staffing limitations, or individual transportation needs. Additionally, the two maps use slightly different numerical legend ranges, which limits direct comparison based solely on color.

## What I would do differently

I would standardize the numerical legend ranges across both scenarios and create an additional map showing the calculated change in accessibility caused by flooding. I would also incorporate information about vulnerable populations, transportation limitations, and emergency medication distribution.

From a public safety perspective, this type of analysis could help emergency managers identify communities that may require additional assistance maintaining access to essential medications during a disaster.

## Data Sources

- Vermont pharmacy, population, travel area, and flooding datasets provided through the GEG-8 GIS laboratory exercise.
- Esri. [ArcGIS Online](https://www.arcgis.com/).
- Esri. [ArcGIS Living Atlas of the World](https://livingatlas.arcgis.com/).

---

[Back to all projects](index.html)
