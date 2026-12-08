# BMW Group global executive dashboard (Power BI)

![BMW Group M4 Studio Visual](assets/bmw-dark-hero.jpg)

A 4-page **Power BI Project (`.pbip`)** analyzing **BMW Group FY 2024–2025** global vehicle deliveries, battery-electric (BEV) adoption, regional performance, model-series profitability, and automotive EBIT margins.

---

## Executive overview

This project models official BMW Group delivery and financial figures across 4 global territories, 8 market regions, and 9 model families. It pairs a star-schema tabular model (`model.bim`) with a custom dark-carbon visual layer (`BMW_Executive_Dark_Theme.json`), 1600×900 vector page backgrounds, and native DAX SVG measures (`ImageUrl`) for inline progress bars and margin badges.

### Business questions answered
- Which BMW model families drive the highest delivery volume versus the highest automotive EBIT margin?
- How is battery-electric (BEV) and plug-in hybrid (PHEV) penetration shifting across Europe, China, the Americas, and the Rest of World?
- How do quarterly revenues and EBIT margins track against BMW Group's 5–7% automotive guidance corridor?
- Which financing channels and global logistics modes carry the highest delivery share?

---

## Dashboard screenshots

### 1. Executive Overview
![Executive Overview](assets/Screenshot%202026-12-08%20175239.png)

### 2. Model Lineup
![Model Lineup](assets/Screenshot%202026-12-08%20175357.png)

### 3. Regional & Plants
![Regional and Plants](assets/Screenshot%202026-12-08%20175436.png)

### 4. Finance & EV
![Finance and EV](assets/Screenshot%202026-12-08%20175455.png)

### Report pages
| Page | Focus | Key visuals |
| :--- | :--- | :--- |
| **1. Executive Overview** | C-suite KPI summary and monthly velocity | 5 dual-layer KPI cards (deliveries, revenue, EBIT margin, BEV share, BMW M record), studio hero visual, monthly electrified vs. total combo chart, on-time delivery radial gauge (95% target), top model families bar chart, regional volume vs. BEV column chart, financing mix donut |
| **2. Model Lineup** | Model-series economics and EV penetration | Volume vs. EBIT margin combo chart, revenue share by segment donut, executive model matrix with native DAX SVG BEV progress bars and EBIT tier badges |
| **3. Regional & Plants** | Global manufacturing footprint and logistics | Dark global bubble map (`Latitude` / `Longitude`), shipment mode logistics donut, manufacturing hubs profitability matrix |
| **4. Finance & EV** | Quarterly financial cadence and powertrain shift | Quarterly revenue (€B) and EBIT margin combo chart, EBIT profit contribution treemap by series, monthly BEV / PHEV / ICE stacked area curve |

---

## Data model architecture

The semantic model uses a **star schema** with one fact table (`BMW_Sales_Fact`, 1,728 rows at Year × Month × Region × Model grain) joined via one-to-many relationships to three dimension tables and a dedicated `_Measures` table.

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

---

## Tools and technologies used

| Layer | Technology / Format | Purpose |
| :--- | :--- | :--- |
| **BI Platform** | Power BI Desktop (`.pbip` Project format) | Version-controlled report (`report.json`) and semantic model (`model.bim`) |
| **Data Storage** | Flat-file relational CSVs (`data/*.csv`) | Portable star-schema dataset calibrated to official BMW Group 2024–2025 figures |
| **ETL / Ingestion** | Power Query M (`Csv.Document`) | Typed ingestion, header promotion, and schema enforcement |
| **Analytics Engine** | DAX (Tabular Model 1567) | Core KPIs, time-intelligence YoY calculations, dynamic card subtitles, and native SVG `ImageUrl` visuals |
| **Visual Design** | Custom Theme JSON + 1600×900 Vector SVGs | Dark carbon obsidian canvas (`#090C12`), BMW Sapphire (`#1C69D4`), M-Cyan (`#00A0E3`), and M-Red (`#E2231A`) |

For the full data dictionary, DAX formula catalog, and design specifications, see [DOCUMENTATION.md](DOCUMENTATION.md).

---

## Repository structure

```text
bmw-executive-dashboard/
├── BMW_Executive_Dashboard/
│   ├── BMW_Executive_Dashboard.pbip             # Main Power BI Project entry file
│   ├── BMW_Executive_Dashboard.Report/          # Report layout, visuals, and theme resources
│   └── BMW_Executive_Dashboard.SemanticModel/   # Tabular model (model.bim) and DAX measures
├── data/
│   ├── BMW_Sales_Fact.csv                       # 1,728 fact records (FY 2024–2025)
│   ├── BMW_Models_Dim.csv                       # 9 BMW Group model families
│   ├── BMW_Regions_Dim.csv                      # 8 markets with hub plants and coordinates
│   └── BMW_Calendar_Dim.csv                     # Monthly calendar dimension (2024–2025)
├── assets/                                      # Vector canvas backgrounds and studio hero image
├── BMW_DAX_Measures.dax                         # Full DAX measure library
├── BMW_Executive_Dark_Theme.json                # Power BI dark theme JSON
├── PowerBI_Build_Guide.md                       # Manual assembly guide
└── DOCUMENTATION.md                             # Complete technical documentation
```

---

## How to open and run locally

1. Clone or download this repository to your Windows machine.
2. Install **Power BI Desktop** (free from Microsoft Store or powerbi.microsoft.com).
3. Open `BMW_Executive_Dashboard/BMW_Executive_Dashboard.pbip`.
4. Click **Home -> Refresh** so Power BI loads the local CSV files into memory.
5. *(For the Global Map on Page 3)* Go to **File -> Options and settings -> Options -> Global -> Security**, enable **Use Map and Filled Map visuals**, click **OK**, and restart Power BI Desktop.
6. *(Optional)* Update the CSV file paths in **Transform data -> Data source settings** if you cloned the repository into a different directory.
