# High Water Run

Which stream gages are up, and can you get there while the water is still high enough to measure?

Open it on your phone: https://high-water-run.github.io

## What it does

Search a town, zip or state, use your location, or tap the map. It checks every USGS stream gage in range. For each one that's up, it compares two things:

- **How long you need:** drive time, plus setup, plus the measurement
- **How long the water should stay high:** from the NWS forecast if there is one, otherwise from that gage's own rises over the last 60 days

Then it says "You can make it," "Tight," "Too late" or "No call." A gage counts as up if it rose 0.3 ft in 6 hours, is climbing well above its last 60 days, or is at flood stage. Live flow is compared to the last 60 daily averages, or stage where there is no flow. Cards also show how live flow ranks against every yearly peak on record, and against the last year. It also flags stages nobody has measured in 5+ years, and gages that go up and down daily from tide, dams or pumps.

## High water marks and crest sticks

- **Find recent crests** lists the biggest crests in range from the last 60 days, with stage and time, and puts stages nobody has measured lately first.
- **Check a crest stick** is on every gage. Enter your last visit, the bolt elevation in gage height, and the bolt to cork distance. It finds the gage's peak since that visit, shows the difference, and warns you if the gage was down.

## Where the data comes from

- **USGS:** stage, flow, yearly peaks, rain gages, past measurements, basin outlines
- **NWS / NOAA:** radar, hourly radar rainfall, river forecasts, warnings
- **BLM, USFS, NPS:** RAWS weather stations
- **Army Corps of Engineers:** dam releases
- **OSRM / OpenStreetMap:** drive times, base map and place search (Nominatim)

All public. No login needed. Your location and settings are saved in your browser. Your location is also sent to the services above to look up nearby data and drive times.

## Know before you use it

- Early version. Timing logic was tested on made-up storms, not proven in the field.
- Unofficial. Not a product of any agency listed above. All readings are provisional.
- It doesn't know about flooded roads, unsafe bridges or debris. Follow your office's safety rules.
- It only checks while the page is open. No push alerts yet.
- It uses the new USGS Water Data API, with the older WaterServices as a backup until USGS shuts that off on February 22, 2027.
- USGS allows about 50 requests an hour without a key. The page batches requests to stay under that. You can add your own free key, which stays in your browser.

## Running it

Host `index.html` and `basins-pr.json` together anywhere that serves web pages.

Puerto Rico basins were traced from USGS 3DEP elevation with `tools/pr_basins.ipynb`. Topo can't see underground flow, so be careful with them in the north coast karst.

MIT License.
