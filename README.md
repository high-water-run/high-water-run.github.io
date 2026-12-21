# High Water Run

Which stream gages are up right now, and how to get there.

Open it on your phone: https://high-water-run.github.io

## What it does

Search a town, zip or state, use your location, or tap the map. It checks every USGS stream gage in range and shows a card for each one that's up: stage, live flow, whether it's rising or falling, rain over the basin, a graph, the drive, and directions.

A gage counts as up if it rose 0.3 ft in 6 hours, is climbing well above its last 60 days, or is at flood stage. Canals, tide and dam releases are folded into a short list unless they reach flood stage or a flow that's big for the record. Bumps less than a quarter of the way to the gage's 60 day high go there too, unless it's still rising in the rain. Graphs keep the same scale at 7, 30 and 60 days, so a small bump looks small.

**More about this gage** holds the rest: how this flow ranks against every yearly peak on record, when this stage was last measured, how past rises here went, and a crest stick check.

It doesn't tell you whether you'll make it in time. That's the field crew's call.

## High water marks and crest sticks

- **Find recent crests** lists the biggest crests in range from the last 60 days, with stage and time, and puts stages nobody has measured lately first.
- **Check a crest stick** is on every gage. Enter your last visit, the bolt elevation in gage height, and the bolt to cork distance. It finds the gage's peak since that visit, shows the difference, and warns you if the gage was down.

## Where the data comes from

- **USGS:** stage, flow, yearly peaks, rain gages, past measurements, basin outlines
- **NWS / NOAA:** radar, hourly radar rainfall, river forecasts, warnings
- **BLM, USFS, NPS:** RAWS weather stations
- **Army Corps of Engineers:** dam releases
- **OSRM / OpenStreetMap:** drive times, base map and place search (Nominatim, with Open-Meteo as backup)

All public. No login needed. Your location and settings are saved in your browser. Your location is also sent to the services above to look up nearby data and drive times.

## Know before you use it

- Early version, still being checked against real storms.
- Unofficial. Not a product of any agency listed above. All readings are provisional.
- It doesn't know about flooded roads, unsafe bridges or debris. Follow your office's safety rules.
- It only checks while the page is open. No push alerts yet.
- It uses the new USGS Water Data API, with the older WaterServices as a backup until USGS shuts that off on February 22, 2027.
- USGS allows about 50 requests an hour without a key. The page batches requests to stay under that. You can add your own free key, which stays in your browser.

## Running it

Host `index.html` and `basins-pr.json` together anywhere that serves web pages.

Puerto Rico basins were traced from USGS 3DEP elevation with `tools/pr_basins.ipynb`. Topo can't see underground flow, so be careful with them in the north coast karst.

MIT License.
