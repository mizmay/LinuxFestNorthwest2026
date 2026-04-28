# The Latest in Open Source Maps — LFNW 2026

Talk resources for *The Latest in Open Source Maps* by Stephanie May and Matthew Whilden, presented at [LinuxFest Northwest 2026](https://linuxfestnorthwest.org/), April 25, 2026, Bellingham WA.

**Published at:** <https://mizmay.github.io/LinuxFestNorthwest2026/>

## Features

- Conference venue locations (talks, expo, lunch)
- Social event locations (breakfast, dinner, pre-conference meetup)
- Friday Stroll route
- Filter buttons to focus the map by time period

## Stack

- [MapLibre GL JS](https://maplibre.org/) via CDN
- [OpenStreetMap US Tile Service](https://tiles.openstreetmap.us) for basemap reference layers
- GeoJSONs for conference-specific location data
- Custom OSM Bright style with college AOI added

## Files

| File | Description |
|------|-------------|
| `index.html` | Conference map |
| `GLOSSARY.md` | Alphabetized reference links |
| `The Latest in Open Source Maps.pdf` | Slide deck |
| `conference_locations.geojson` | Point features for all conference/social venues |
| `Friday_Stroll.geojson` | Line feature for the Friday Stroll route |
| `osm-bright-style_college_added.json` | MapLibre style (OSM Bright + college layer) |
| `*.qmd` | QGIS layer metadata |

## More! Matthew Whilden's Demos

- [LFNW 2026 Demos](https://github.com/watmildon/open-source-maps-demo-lfnw26): single-pin starter map and Bellingham Survey Needs map
- [lighthouse-map-libre](https://github.com/watmildon/lighthouse-map-libre): map of lighthouses in OpenStreetMap
- [TIGERMap](https://github.com/watmildon/TIGERMap): US TIGER data map
- [Lampioni](https://github.com/watmildon/Lampioni): street lights in Italy
- [School Mascot Map](https://github.com/watmildon/HighSchoolMascotMap): high school mascot map

## Local Development

Requires a local HTTP server (tiles and GeoJSON load via `fetch`):

```bash
python3 -m http.server 8000
# open http://localhost:8000
```
