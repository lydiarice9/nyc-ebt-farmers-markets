# Food Access or Spatial Inequality?

### EBT-Accepting Farmers Markets and Neighborhood Need in New York City

**Author:** Lydia Rice

🌐 [View the Interactive Research Website](https://lydiarice9.github.io/nyc-ebt-farmers-markets/)

## Project Overview

Can New Yorkers who receive SNAP benefits find farmers markets
that accept EBT near their neighborhoods?

This project investigates the geographic distribution of
EBT-accepting farmers markets across New York City and
examines how market proximity relates to neighborhood
income, racial composition, and SNAP participation.

The goal is to better understand whether farmers markets
are located near communities with greater food assistance
needs or whether their distribution reflects broader
patterns of spatial inequality.

## Research Questions

1. Where are EBT-accepting farmers markets located in NYC?
2. Are these markets located near neighborhoods with
   higher rates of SNAP participation?
3. How does market proximity vary by neighborhood income
   and racial composition?
4. What do these patterns suggest about food access
   and spatial inequality?

## Data Sources

The analysis uses:

- New York City farmers market location and EBT acceptance data
- American Community Survey (ACS) 2020–2024 five-year estimates
- Census tract geographic boundaries
- NHGIS demographic and socioeconomic data extracts

## Methods

The project uses Python for:

- Geographic data cleaning and integration
- Spatial mapping and visualization
- Census tract demographic comparisons
- Quarter-mile buffer analysis
- Logistic regression with borough controls

A census tract is classified as near a market when any
portion intersects a quarter-mile straight-line buffer.

This measure identifies geographic proximity rather than
actual walking distance or household-level accessibility.

## Tools

- Python
- Jupyter Notebook
- GeoPandas
- Pandas
- Matplotlib
- Quarto
- GitHub Pages

## Explore the Project

The complete research report, including maps, visualizations,
methods, findings, and conclusions, is available here:

[Read the Full Research Report](https://lydiarice9.github.io/nyc-ebt-farmers-markets/)

## Limitations

Geographic proximity does not necessarily indicate
practical accessibility. Factors such as market operating
hours, transportation, food prices, and neighborhood
conditions may influence whether residents can use
these markets.

The analysis identifies spatial associations and does
not establish causal relationships.

## Author

**Lydia Rice**

Research project examining food access, urban inequality,
and the geography of EBT-accepting farmers markets
in New York City.
