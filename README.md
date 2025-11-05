# Earthquakes Data Visualization Dashboard (2001 - 2023)

This project presents an interactive Tableau dashboard that explores worldwide earthquake data from **January 1st, 2001 to January 1st, 2023**. The dataset was obtained from **Kaggle** and contains detailed records of earthquake events including magnitude, depth, epicenter location, tsunami occurrence, and significance level.

---

## Dataset Description

The dataset includes the following key fields:

| Column | Description |
|--------|-------------|
| magnitude | Magnitude of the earthquake |
| date_time | Date and time of the event |
| cdi | Maximum reported intensity (felt reports) |
| mmi | Maximum estimated instrumental intensity |
| tsunami | Indicates tsunami occurrence (1 = Yes / 0 = No) |
| sig | Significance level of the earthquake |
| net | ID of the reporting network source |
| nst | Number of seismic stations used |
| dmin | Distance to nearest seismic station |
| gap | Largest azimuthal gap between stations |
| magType | Method used to determine magnitude |
| depth | Depth of the earthquake focus |
| latitude/longitude | Geographic location coordinates |
| country | Affected country |

---
![Dashboard Preview](Earthquake_Dashboard.png)
## Visualizations Created

1. **Tsunami Occurrence Pie Chart**  
   Displays how many earthquakes triggered tsunami events vs those that did not.

2. **Global Magnitude Map**  
   Illustrates the geographical distribution of earthquake magnitudes around the world.

3. **Magnitude Comparison in Peru vs Russia**  
   Visual comparison of magnitude fluctuation in both countries.

4. **Magnitude vs Significance Scatter Plot**  
   Shows the relationship between earthquake magnitude and significance level.  
   **Interpretation:** Higher magnitude earthquakes tend to have higher significance, but significance also depends on factors like population impact and depth.

5. **Magnitude Distribution in 2022**  
   Displays how earthquake magnitudes varied specifically during the year 2022.

---

## Dashboard Overview

A Tableau dashboard was created to **combine and interactively explore** all the visualizations above.  
The dashboard is published to **Tableau Public** and can be accessed here:

👉 *Tableau Public link *  
`https://public.tableau.com/views/Earthquakesdashboard_17594080185710/Tableaudebord2?:language=fr-FR&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link`

---

## Tools Used

- **Tableau Public Desktop**
- **CSV dataset from Kaggle**
- **Data cleaning and formatting (if needed)**

---

## How to View the Dashboard

1. Visit the Tableau link above.
2. Interact with filters, map zoom, and tooltips.
3. Explore magnitude patterns, depth insights, and tsunami occurrences.

---


