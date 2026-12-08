# BMW Group global executive dashboard (Power BI)

A 4-page **Power BI Project (`.pbip`)** analyzing **BMW Group FY 2024–2025** global vehicle deliveries, battery-electric (BEV) adoption, regional performance, model-series profitability, and automotive EBIT margins.

---

## Dashboard screenshots

### 1. Executive overview
![Executive Overview](assets/Screenshot%202026-12-08%20175239.png)

### 2. Model lineup
![Model Lineup](assets/Screenshot%202026-12-08%20175357.png)

### 3. Regional and plants
![Regional and Plants](assets/Screenshot%202026-12-08%20175436.png)

### 4. Finance and EV
![Finance and EV](assets/Screenshot%202026-12-08%20175455.png)

---

## Dataset source and methodology

The dataset in `data/` is modeled from official **BMW Group Annual Reports and Delivery Releases (FY 2024 and FY 2025)**:
- **Global deliveries:** 2,450,854 units (2024) and 2,463,681 units (2025)
- **Battery-electric (BEV) deliveries:** 426,536 units / 17.4% share (2024) and ~441,000 units / 17.9% share (2025)
- **BMW M GmbH deliveries:** 206,582 units (2024) and 213,457 units (2025, 14th consecutive record)
- **Automotive EBIT margin:** 6.3% (2024) and 5.3% (2025, within the 5–7% guidance corridor)
- **Granularity:** Disaggregated into a 1,728-row star-schema fact table (`2 Years × 12 Months × 8 Markets × 9 Model Families`) calibrated to BMW Group regional, model-series, and financial totals.

---

## Tools and Power BI features used

- **Power BI Desktop (`.pbip` Project format):** Source-controlled report definition (`report.json`) and tabular semantic model (`model.bim`, compatibility level `1567`).
- **Power Query M:** Automated UTF-8 CSV ingestion (`Csv.Document`), header promotion, and strict column typing across all 4 tables.
- **Star-Schema Data Modeling:** One-to-many single-direction relationships connecting `BMW_Sales_Fact` to `BMW_Calendar_Dim` (marked as Date table), `BMW_Models_Dim`, and `BMW_Regions_Dim`.
- **DAX Analytics & Time Intelligence:** Centralized `_Measures` table covering deliveries, BEV/PHEV/xEV share, automotive EBIT (€B and margin %), BMW M record tracking, YoY growth (`SAMEPERIODLASTYEAR`), and dynamic KPI context subtitles.
- **Native DAX SVG Visuals (`dataCategory: ImageUrl`):** Custom UTF-8 SVG progress bars (`SVG BEV Progress`) and color-coded status pills (`SVG Margin Badge`: `ELITE`, `STRONG`, `WATCH`) rendered directly inside Power BI tables with zero external AppSource visuals.
- **UX & Navigation Engineering:** Custom dark-carbon theme (`BMW_Executive_Dark_Theme.json`), 4 page-specific 1600×900 vector canvas backgrounds (`assets/bg-*.svg`), active sidebar navigation hitboxes (`PageNavigation` action buttons), and synchronized Year, Segment, and Region slicers.

---

## Visualizations used by page

| Page | Visualizations used | Business questions answered |
| :--- | :--- | :--- |
| **1. Executive Overview** | 5 dual-layer KPI cards (callout + dynamic subtitle), Line and Stacked Column Combo Chart, Radial Gauge (95% target), Clustered Bar Chart, Clustered Column Chart, Donut Chart | Overall sales, revenue, EBIT margin, BEV share, BMW M record, monthly delivery velocity, on-time delivery performance, top series, and financing mix |
| **2. Model Lineup** | Line and Clustered Column Combo Chart, Donut Chart, Executive Table with native DAX SVG progress bars and margin badges | Volume vs. EBIT margin by model series, revenue share by vehicle segment, and model-level BEV penetration and profitability tier |
| **3. Regional & Plants** | Dark Global Bubble Map (`Latitude` / `Longitude`), Donut Chart, Manufacturing Hubs Table with native DAX SVG telemetry | Geographic delivery footprint, global shipment/logistics modes (Ro-Ro, Rail, Carrier), and plant hub profitability |
| **4. Finance & EV** | Line and Clustered Column Combo Chart, Treemap, Stacked Area Chart | Quarterly revenue (€B) and EBIT margin cadence, EBIT profit contribution by series, and monthly BEV / PHEV / ICE powertrain shift |

---

## Data model (star schema)

```mermaid
erDiagram
    BMW_Calendar_Dim ||--o{ BMW_Sales_Fact : "Date (1:*)"
    BMW_Models_Dim ||--o{ BMW_Sales_Fact : "ModelID (1:*)"
    BMW_Regions_Dim ||--o{ BMW_Sales_Fact : "RegionID (1:*)"

    BMW_Sales_Fact {
        string BatchID
        date Date
        int Year
        string RegionID
        string ModelID
        int Deliveries
        int BEV_Units
        int PHEV_Units
        int ICE_Units
        int Revenue_EUR
        int EBIT_Profit_EUR
        double OnTimeDeliveryRate
        string PaymentMode
        string ShipmentMode
    }

    BMW_Models_Dim {
        string ModelID PK
        string ModelFamily
        string Flagship
        string Segment
        int BasePriceEUR
        double BaseMarginPct
        string PrimaryPlant
        int IsMDivision
    }

    BMW_Regions_Dim {
        string RegionID PK
        string Region
        string Country
        string HubPlant
        double Latitude
        double Longitude
    }

    BMW_Calendar_Dim {
        date Date PK
        int Year
        string Quarter
        string Month
        int MonthNum
        string YearMonth
    }
```

For the full column-level data dictionary, DAX formulas, and theme specifications, see [DOCUMENTATION.md](DOCUMENTATION.md).

---

## How to open locally in Power BI Desktop

1. Clone or download this repository.
2. Open `BMW_Executive_Dashboard/BMW_Executive_Dashboard.pbip` in **Power BI Desktop**.
3. Click **Home -> Refresh** to load the CSV tables from `data/`.
4. *(For the Global Map on Page 3)* Enable **File -> Options and settings -> Options -> Global -> Security -> Use Map and Filled Map visuals** and restart Power BI Desktop.
