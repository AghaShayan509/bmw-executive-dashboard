# BMW Group Global Executive Dashboard (Power BI)

A 4-page **Power BI Project (`.pbip`)** built on official **BMW Group 2024–2025** global delivery, electrification (BEV), regional, model-series, and financial data.

## Report pages
1. **Executive Overview:** Top 5 KPI cards with dynamic context subtitles, studio BMW M4 hero visual, Monthly Electrified vs. Total Deliveries combo chart, On-Time Delivery radial gauge (95% target), Top Performing BMW Series bar chart, Regional Volume vs. BEV column chart, and Financing/Payment Mode donut.
2. **Model Lineup:** Series Volume vs. Automotive EBIT Margin combo chart, Segment Revenue donut, and Executive Model Family Matrix with native DAX SVG `ImageUrl` BEV progress bars and margin status badges.
3. **Regional & Plants:** Dark Global BMW Sales & Plant Footprint bubble map, Global Logistics & Shipment Mode donut, and Manufacturing Hubs Profitability table.
4. **Finance & EV:** Quarterly Revenue (€B) & EBIT Margin trajectory, EBIT Profit Contribution treemap, and Monthly Powertrain Transition curve (BEV, PHEV, ICE).

## Project structure
- `BMW_Executive_Dashboard/BMW_Executive_Dashboard.pbip` — Main Power BI Project file
- `data/` — Star-schema CSV dataset (`BMW_Sales_Fact.csv`, `BMW_Models_Dim.csv`, `BMW_Regions_Dim.csv`, `BMW_Calendar_Dim.csv`)
- `BMW_DAX_Measures.dax` — All DAX KPI, YoY, What-If, and SVG measures
- `BMW_Executive_Dark_Theme.json` — Dark Carbon & BMW Sapphire Power BI theme
- `assets/` — Custom 1600×900 dark SVG canvas backgrounds and BMW M4 studio visual
- `PowerBI_Build_Guide.md` — Setup and customization guide

## How to open in Power BI Desktop
1. Clone or download this repository.
2. Open `BMW_Executive_Dashboard/BMW_Executive_Dashboard.pbip` in **Power BI Desktop**.
3. Click **Home -> Refresh** to load the CSV data tables.
4. *(For the Global Map on Page 3)* Enable **File -> Options and settings -> Options -> Global -> Security -> Use Map and Filled Map visuals** and restart Power BI Desktop.
