# Technical documentation: BMW Group Power BI executive dashboard

This document covers the data sources, star-schema database design, Power Query M ingestion, DAX measure specifications, and visual design standards used in the **BMW Group Global Executive Dashboard**.

---

## 1. Data sources and calibration

The dataset in `data/` is calibrated to official **BMW Group Annual Reports and Delivery Releases for FY 2024 and FY 2025**:

- **Global Deliveries:** 2,450,854 units (2024) and 2,463,681 units (2025)
- **Battery-Electric Vehicles (BEV):** 426,536 units / 17.4% share (2024) and ~441,000 units / 17.9% share (2025)
- **BMW M GmbH:** 206,582 units (2024) and 213,457 units (2025, 14th consecutive record)
- **Automotive EBIT Margin:** 6.3% (2024) and 5.3% (2025, within the 5–7% guidance corridor)
- **Model Families:** 3 & 4 Series, X1 & X2, X3 & X4, 5 & 6 Series, X5 & X6, 1 & 2 Series, 7/8 Series & iX, BMW M GmbH, and MINI & Rolls-Royce
- **Regions:** Europe (Germany, UK, France & Rest of EU), China, Americas (United States, Mexico & Latin America), and Rest of World (South Korea & Japan, Middle East & South Africa)

---

## 2. Database and schema dictionary

Instead of a flat single-table spreadsheet, the project uses a **4-table star schema** stored as UTF-8 CSV files and imported into Power BI's VertiPaq in-memory engine (Tabular Compatibility Level `1567`).

### Fact table: `BMW_Sales_Fact.csv` (1,728 rows)
Grain: **1 row per Year × Month × Region × Model Family** (`2 × 12 × 8 × 9 = 1,728`).

| Column | Type | Description |
| :--- | :--- | :--- |
| `BatchID` | Text | Unique delivery batch identifier (`BMW-10001` onward) |
| `Date` | Date | First day of reporting month (`YYYY-MM-01`), foreign key to `BMW_Calendar_Dim` |
| `Year` | Int64 | Fiscal reporting year (`2024` or `2025`) |
| `RegionID` | Text | Foreign key to `BMW_Regions_Dim` (`R01`–`R08`) |
| `ModelID` | Text | Foreign key to `BMW_Models_Dim` (`M01`–`M09`) |
| `Deliveries` | Int64 | Total vehicle deliveries for the slice |
| `BEV_Units` | Int64 | Battery-electric vehicle units delivered |
| `PHEV_Units` | Int64 | Plug-in hybrid electric vehicle units delivered |
| `ICE_Units` | Int64 | Internal combustion engine units delivered |
| `Revenue_EUR` | Int64 | Estimated net automotive revenue in Euros |
| `EBIT_Profit_EUR` | Int64 | Estimated automotive EBIT contribution in Euros |
| `OnTimeDeliveryRate` | Double | Dealer/customer on-time delivery ratio (`0.0%`–`100.0%`) |
| `PaymentMode` | Text | Financing channel (`BMW Financial Services Lease`, `Auto Loan / Financing`, `Corporate Fleet`, `Direct Cash / Wire`) |
| `ShipmentMode` | Text | Logistics transport mode (`Ro-Ro Maritime Vessel`, `Rail Intermodal`, `Dedicated Auto Carrier`) |

### Dimension tables
- **`BMW_Models_Dim.csv` (9 rows):** `ModelID` (PK), `ModelFamily`, `Flagship`, `Segment`, `BasePriceEUR`, `BaseMarginPct`, `PrimaryPlant`, `IsMDivision` (`0` or `1`).
- **`BMW_Regions_Dim.csv` (8 rows):** `RegionID` (PK), `Region`, `Country`, `HubPlant`, `Latitude`, `Longitude` (categorized for Power BI geographic mapping).
- **`BMW_Calendar_Dim.csv` (24 rows):** `Date` (PK, marked as Time table), `Year`, `Quarter`, `Month` (sorted by `MonthNum`), `MonthNum`, `YearMonth`.

### Relationships
- `BMW_Calendar_Dim[Date]` (1) -> `BMW_Sales_Fact[Date]` (*)
- `BMW_Models_Dim[ModelID]` (1) -> `BMW_Sales_Fact[ModelID]` (*)
- `BMW_Regions_Dim[RegionID]` (1) -> `BMW_Sales_Fact[RegionID]` (*)

---

## 3. DAX measure catalog (`_Measures`)

All business logic is centralized in the `_Measures` table inside `model.bim` (also mirrored in `BMW_DAX_Measures.dax`).

### Core KPIs
- **`Total Deliveries`** = `SUM(BMW_Sales_Fact[Deliveries])`
- **`Total BEV Units`** = `SUM(BMW_Sales_Fact[BEV_Units])`
- **`BEV Share %`** = `DIVIDE([Total BEV Units], [Total Deliveries], 0)`
- **`Electrified (xEV) Share %`** = `DIVIDE([Total BEV Units] + [Total PHEV Units], [Total Deliveries], 0)`
- **`Group Revenue (€B)`** = `DIVIDE(SUM(BMW_Sales_Fact[Revenue_EUR]), 1000000000, 0)`
- **`Automotive EBIT (€B)`** = `DIVIDE(SUM(BMW_Sales_Fact[EBIT_Profit_EUR]), 1000000000, 0)`
- **`Auto EBIT Margin %`** = `DIVIDE([Automotive EBIT (€)], [Group Revenue (€)], 0)`
- **`BMW M Deliveries`** = `CALCULATE([Total Deliveries], BMW_Models_Dim[IsMDivision] = 1)`
- **`Avg On-Time Delivery %`** = `AVERAGE(BMW_Sales_Fact[OnTimeDeliveryRate])`

### Dynamic KPI subtitles
Each top-row KPI card pairs a callout figure with a dynamic text measure (`Sub Deliveries`, `Sub Revenue`, `Sub EBIT`, `Sub BEV`, `Sub M Div`) so context updates automatically when slicers change.

### Native DAX SVG measures (`dataCategory: ImageUrl`)
To render rich inline visuals inside Power BI tables without external AppSource custom visuals, two measures output UTF-8 SVG Data URIs with `%23`-encoded hex colors:
- **`SVG BEV Progress`**: Draws a 152×22 rounded dark track (`#1E293B`) with a proportional BEV fill bar (`#00A0E3` when >= 25%, `#1C69D4` when >= 15%, `#64748B` otherwise) and percentage label.
- **`SVG Margin Badge`**: Draws a 118×22 color-coded pill badge (`ELITE` in emerald for >= 8.0%, `STRONG` in sapphire for >= 5.5%, `WATCH` in amber below 5.5%).

---

## 4. Visual design system

- **Canvas resolution:** `1600 × 900` (16:9 widescreen executive layout).
- **Color palette (`BMW_Executive_Dark_Theme.json`):**
  - Obsidian canvas: `#090C12`
  - Elevated carbon card surface: `#121722` to `#151D2D`
  - BMW Sapphire Blue (primary series): `#1C69D4`
  - BMW M-Cyan (electrified / BEV accent): `#00A0E3`
  - BMW M-Red (target / motorsport accent): `#E2231A`
  - Emerald positive status: `#10B981`
- **Navigation:** Each report page uses a dedicated vector SVG background (`bg-exec.svg`, `bg-models.svg`, `bg-regional.svg`, `bg-finance.svg`) with an active Sapphire pill indicator and transparent Power BI `actionButton` overlays wired to `PageNavigation`.
