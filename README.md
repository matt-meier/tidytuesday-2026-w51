<!-- LIVE_PAGES_URL_START -->
**Live Data App:** [https://matt-meier.github.io/tidytuesday-2026-w51/](https://matt-meier.github.io/tidytuesday-2026-w51/)
<!-- LIVE_PAGES_URL_END -->

# Buried Heritage: Reported Treasure Finds (1998 to 2025)

Interactive `#TidyTuesday` 2026 Week 51 Data App exploring 21,821 reported treasure finds across England, Wales, and Northern Ireland from 1998 to 2025 (with 2009 to 2011 unavailable and 2025 provisional).

## Features
- **Custom-Styled British Isles Vector Map (Keyless, Zero Territorial Water Lines):** Uses **OpenFreeMap** vector tiles via MapLibre GL JS with a custom cartographic layer stack that highlights sculpted British Isles landmasses (`#2B3E59`) against deep midnight sea (`#0B111A`), filters out all maritime / territorial water boundaries (`maritime != 1`), masks Continental Europe cleanly in open water, disables panning, and falls back automatically to keyless **Esri World Dark Gray Canvas** if WebGL is unavailable.
- **Side-by-Side Zero-Scroll Desktop Layout + Portrait Mobile Flow:** On desktop and laptop screens (`>= 900px`), the tall British Isles map commands the full-height left column (~2.5x larger than stacked) right beside the mode toggle, live country breakdown, annual timeline with synchronized scrubber, and clickable regional spotlights, fitting cleanly inside a single browser window (`100dvh`). Narrow and mobile screens stack vertically automatically.
- **Interactive Spotlights & Area Sparkline Pop-Ups:** Click any of the 81 mapped county bubbles or the four Regional Spotlight buttons (Norfolk, Hampshire, Vale of Glamorgan, Down) to highlight the area on the map and inspect its 1998 to 2025* sparkline profile.

## Data Notes
- **Source:** GOV.UK Reported Treasure Finds (curated by Nicola Rennie for `#TidyTuesday` 2026 Week 51).
- **Basemap Attribution:** Map tiles &copy; OpenFreeMap, &copy; OpenMapTiles, &copy; OpenStreetMap contributors (fallback &copy; Esri, HERE, Garmin, &copy; OpenStreetMap contributors).
- **Area Name Merges:** Three pre-2008 and post-2012 area name pairs are harmonized across the full timeline (`Berkshire`, `Durham and Darlington`, and `Lincolnshire, North and North East`).
- **Unknown Finds:** 26 `Unknown` finds (20 England, 6 Wales) are excluded from map coordinates and retained in national cumulative and annual timeline totals.

## Local Preview
Run the included lightweight local server from the extracted folder:

```bash
python serve.py
```

Then open `http://127.0.0.1:8080/` in your browser.
