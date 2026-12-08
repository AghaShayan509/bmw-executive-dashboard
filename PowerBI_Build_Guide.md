# BMW Group Global Executive Dashboard — Power BI Desktop Build Guide

Everything you need to build the **BMW Luxury Executive Dashboard (Video 2 Style)** directly inside **Power BI Desktop** in under 5 minutes is ready in this folder.

---

## Step 1: Load the Real BMW Star-Schema Dataset (1 min)
1. Open **Power BI Desktop**.
2. Click **Home → Get Data → Text/CSV** and load all 4 files from `data\`:
   - `BMW_Sales_Fact.csv` (1,728 rows calibrated to official 2024–2025 BMW Group totals)
   - `BMW_Models_Dim.csv`
   - `BMW_Regions_Dim.csv`
   - `BMW_Calendar_Dim.csv`
3. Go to **Model View** (left sidebar) and verify these 3 one-to-many relationships (Power BI usually auto-detects them):
   - `BMW_Calendar_Dim[Date]` (1) → `BMW_Sales_Fact[Date]` (*)
   - `BMW_Models_Dim[ModelID]` (1) → `BMW_Sales_Fact[ModelID]` (*)
   - `BMW_Regions_Dim[RegionID]` (1) → `BMW_Sales_Fact[RegionID]` (*)
4. Right-click `BMW_Calendar_Dim` → **Mark as date table** → select `Date`.

---

## Step 2: Apply the BMW Luxury Theme & Canvas Background (1 min)
1. Go to **View → Themes dropdown → Browse for themes** and select:
   - `BMW_Luxury_Theme.json`
2. Click empty canvas space → **Format your report page** (paint roller icon):
   - **Canvas settings → Type:** `Custom` → **Height:** `900`, **Width:** `1600`
   - **Canvas background → Image → Browse:** select `assets\bmw-pbi-canvas-luxury.svg`
   - **Image fit:** `Fit` | **Transparency:** `0%`
3. Now you have the exact Video 2 luxury warm-stone bento grid + dark carbon chart panel already aligned on your Power BI page!

---

## Step 3: Add the DAX Measures & What-If Sliders (1 min)
1. Click **Home → Enter Data** → name the table `_Measures` → click **Load**.
2. Open `BMW_DAX_Measures.dax` and create the measures inside `_Measures` (`Total Deliveries`, `BEV Share %`, `Auto EBIT Margin %`, `Group Revenue (€B)`, `BMW M Deliveries`, `Deliveries YoY %`, etc.).
3. *(Optional Video 2 What-If Sliders)* Go to **Modeling → New Parameter → Numeric Range**:
   - `Demand Forecast %`: Min `-0.15`, Max `0.20`, Increment `0.01`, Default `0`
   - `BEV Mix Shift %`: Min `-0.05`, Max `0.15`, Increment `0.01`, Default `0`

---

## Step 4: Drop Visuals into the Pre-Aligned Bento Boxes (2 min)
Turn **Background = Off** and **Border = Off** on visuals placed inside the SVG bento frames so they sit seamlessly inside the luxury cards:

- **Top Filter Strip:**
  - Slicer (Tile style): `BMW_Calendar_Dim[Year]` (`2024` / `2025`)
  - Slicer (Tile style): `BMW_Models_Dim[Segment]`
  - What-If Sliders: `Demand Forecast %` & `BEV Mix Shift %`
- **Top-Left Hero Card:**
  - Insert `assets\bmw-hero.jpg` (studio BMW i4 M50 render) + a **Map visual** using `BMW_Regions_Dim[Latitude]` & `Longitude` with `Total Deliveries` as bubble size (or place the Map on Page 2: Regional Analysis!).
- **Top-Right 6 KPI Bento Cards (New Card Visual):**
  1. `Total Deliveries` (with `Deliveries YoY %` reference label)
  2. `BEV Share %` (with `Total BEV Units` reference label)
  3. `Auto EBIT Margin %` (with `EBIT Guidance Status` reference label)
  4. `Electrified (xEV) Share %`
  5. `Group Revenue (€B)`
  6. `BMW M Deliveries`
- **Bottom-Left Signature Dark Carbon Card:**
  - **Line and Stacked Column Chart**: X-axis = `BMW_Calendar_Dim[Month]` (sort by `MonthNum`), Columns = `Total BEV Units` (`#00A0E3`) + `ICE_Units` (`rgba(255,255,255,0.22)`), Line = `Total Deliveries` (`#FFFFFF`). Set axis & title text to **White (`#FFFFFF`)** so it pops on the dark carbon panel!
- **Bottom-Middle Card:**
  - **Clustered Column Chart**: X-axis = `BMW_Regions_Dim[Region]`, Y-axis = `Total Deliveries` (turn on rounded bar corners in Bars → Shape!).
- **Bottom-Right Card:**
  - **Clustered Bar Chart**: Y-axis = `BMW_Models_Dim[ModelFamily]`, X-axis = `Total Deliveries` (sorted descending, data labels ON).
