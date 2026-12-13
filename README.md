# LTE E-RAB Analysis Dashboard

A browser-based LTE E-RAB workbook analysis dashboard. Workbook data is processed locally in the browser; it is not uploaded to an application server.

## Features
- Upload Excel workbooks (.xlsx / .xls).
- Validate the first worksheet and check common column aliases.
- Summarize abnormal E-RAB setup/release and Radio Connection with UE Lost.
- Count unique Call IDs separately from record counts.
- Show release-cause distribution, event categories, cell ranking and setup-delay percentiles.
- Drill down by Call ID, cell, event, cause or other source column values.
- Configurable RSRP/SINR screening and Excel export.

## Run
Open `index.html` in a modern browser, or enable GitHub Pages:
1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select branch **main**, folder **/ (root)**, then Save.
4. Wait for the Pages deployment workflow to complete.

The published address will be `https://azakiw.github.io/LTE-E-RAB-Analysis-Dashboard/`.

## Workbook expectations
The dashboard reads the first worksheet. It recognizes common English aliases for Call ID, Cell, Event, Cause, Timestamp, Setup Delay, RSRP and SINR. If the source uses other column names, inspect the validation warnings and update the alias list near the top of the JavaScript in `index.html`.

## Interpretation
Counts are based on event labels in the source workbook; records are not automatically treated as independent calls. Unique Call IDs are calculated separately. RSRP/SINR thresholds are heuristic screening settings, not universal 3GPP acceptance thresholds. A release-cause label is not sufficient by itself to establish root cause. Official retainability rates require an appropriate exposure denominator.

## Dependencies
- SheetJS (XLSX) via jsDelivr
- Chart.js via jsDelivr

An internet connection is required to load these browser libraries from the CDN.
