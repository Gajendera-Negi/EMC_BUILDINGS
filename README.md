# Kerala EMC Building Energy Dashboard

An interactive, single-file dashboard for exploring the energy performance of audited public buildings in Kerala, India. It was built for the Energy Management Centre (EMC), Kerala, and is branded with the Vasudha Foundation logo.

All data is embedded in `Main_HTML.html`, so the dashboard works offline for its data (see [Requirements](#requirements) for the libraries it loads from CDNs). There is no server, no build step and no installation.

## What it shows

The dashboard covers **664 audited buildings** across **14 districts** (Kasaragod to Trivandrum) and **7 building types**: Office, Hospital, College, School, Banking & Co-operatives, Dispensary, and Judiciary & Legal.

### Pages

| Page | What it does |
|---|---|
| **Buildings Overview** | KPI cards (total buildings, building types, buildings with EPI, built-up area, annual electricity consumption), plus charts of building numbers, types and size, EPI distributions and bands, and k-means clusters. |
| **AAEPI** | Average Annual Hourly Energy Performance Index, switchable between *working hours* and *operating hours*. Shows KPIs, box plots, and distribution curves by type and subtype. |
| **Building explorer** | Searchable, sortable list of every building. Selecting one shows its EPI, electricity use, built-up area, AAEPI, proposed saving, a peer comparison strip, and the recommended audit measures and project text. |

### Metrics

- **EPI** (Energy Performance Index): annual electricity use per unit built-up area, in kWh/m²/year.
- **AAEPI** (Average Annual Hourly EPI): electricity use per m² per hour, in Wh/m²/h. It is calculated against both working hours and operating hours.
- **Proposed saving**: annual savings (kWh/year) recommended in the energy audit, also shown as a percentage of annual consumption.

### Analysis features

- **Normative distribution curves**: kernel density estimates (Gaussian kernel, Silverman's bandwidth) on log₁₀ values, drawn per building type or per subtype. Subtypes need at least 5 buildings to get a curve.
- **Box plots** by building type and subtype, with median and mean marked.
- **EPI bands** and a **size heat map** (built-up area bands against EPI).
- **k-means clustering** of buildings on log₁₀ built-up area and log₁₀ EPI (z-score standardised):
  - k-means++ initialisation with 10 seeded restarts
  - the best run is kept, using within-cluster sum of squares
  - silhouette score is reported
  - k can be set from 2 to 6
  - clicking a building in the cluster view opens it in the explorer
- **Peer comparison**: each building is placed against the quartiles and median of its type.
- **Filters**: multi-select district and building type, applied across every page, with a one-click reset.

### Built-up area bands

0–500 · 501–1,000 · 1,001–2,000 · 2,001–5,000 · 5,001–10,000 · 10,001–25,000 · 25,001–50,000 · 50,001–75,000 · 75,001–100,000 · >100,000 m²

### Audit measures tracked

Efficient fans, BLDC fans, LED lighting, Efficient AC, AC set temperature, Refrigerator, Solar PV, Solar panel cleaning, Solar water heater, Efficient motor or pump, VFD pump, Contract demand, Power factor, Battery storage, Thermal insulation, Biogas plant, Motion sensors.

## Getting started

1. Download `Main_HTML.html`.
2. Open it in a modern browser (Chrome, Edge, Firefox or Safari).
3. Use the left rail to switch pages and the filter bar to narrow by district or building type.

You can also deep-link to a page with a URL hash: `#overview`, `#aaepi` or `#explorer`.

## Requirements

A modern browser and an internet connection on first load. The page loads these libraries from CDNs:

| Library | Version | Source |
|---|---|---|
| React | 18.3.1 | cdnjs |
| ReactDOM | 18.3.1 | cdnjs |
| Plotly.js (`plotly.js-dist-min`) | 2.35.2 | jsDelivr |
| Babel Standalone | 7.26.4 | cdnjs |
| Google Fonts (Poppins, Source Sans 3, JetBrains Mono) | — | Google Fonts |

The JSX is compiled in the browser by Babel Standalone, so there is nothing to build or bundle. Fonts fall back to system fonts if they cannot load.

## Data

The dataset is embedded in the HTML as a JSON block (`<script id="emc-data">`). According to the comment in the file, it is generated from **Summary Sheet1** of `EMC_INPUT_DATA.xlsx` by `dashboard_build/build_dashboard_data.py`. Neither of those files is included here.

Every statistic shown (medians, quartiles, KDE curves, clusters and so on) is computed in the browser from the building rows.

### Building record fields

| Field | Description |
|---|---|
| `id` | Row identifier (`R` plus the Excel row number) |
| `name` | Building name |
| `district` | Kerala district |
| `type` / `subtype` | Building category and subcategory |
| `year` | Audit year |
| `area` | Built-up area (m²) |
| `elec` | Annual electricity consumption (kWh) |
| `epi` | Energy Performance Index (kWh/m²/year) |
| `whrs` / `ohrs` | Working hours and operating hours per year |
| `aaepiW` / `aaepiO` | AAEPI on working hours and on operating hours (Wh/m²/h) |
| `sav` | Proposed saving (kWh/year) |
| `ms` | Bitmask of recommended audit measures (bit *i* corresponds to the *i*-th entry in `measures`) |
| `address` | Building address |
| `project` | Free-text audit proposal |

Buildings with no EPI (for example, missing area or consumption) are still counted and listed, but are left out of EPI charts and statistics. The explorer says why a value is missing.

## Updating the data

To refresh the dashboard with new audit data:

1. Regenerate the JSON from the updated workbook (using your `build_dashboard_data.py`).
2. Replace the contents of the `<script id="emc-data" type="application/json">` block in `Main_HTML.html`.
3. Keep the structure: `typeOrder`, `districtOrder`, `measures`, and `buildings` (`cols` plus `rows`).

If you add a new building type, also add a colour for it in the `TYPE_COLOR` and `PLURAL` maps in the script.

## Persistence

The selected page and active filters are saved in the browser's `localStorage` (keys `emc.page.v3` and `emc.filters.v3`) so they are restored on your next visit. Clear site data or use **Reset** to start fresh.

## Project structure

```
Main_HTML.html    # Complete app: styles, embedded data, React components, and logic
```

## Credits

- Developed for the **Energy Management Centre (EMC), Kerala**.
- Logo: **Vasudha Foundation**.
