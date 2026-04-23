# LFNW 2026 Conference Map

Interactive map for [Linux Fest Northwest 2026](https://linuxfestnorthwest.org/) in Bellingham, WA.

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
| `index.html` | Map page |
| `conference_locations.geojson` | Point features for all conference/social venues |
| `Friday_Stroll.geojson` | Line feature for the Friday Stroll route |
| `osm-bright-style_college_added.json` | MapLibre style (OSM Bright + college layer) |
| `*.qmd` | QGIS layer metadata |

## Local Development

Requires a local HTTP server (tiles and GeoJSON load via `fetch`):

```bash
python3 -m http.server 8000
# open http://localhost:8000
```
