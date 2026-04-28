# Reference Links

*The Latest in Open Source Maps — LinuxFest Northwest 2026*
Stephanie May & Matthew Whilden

---

- **[Americana](https://americanamap.org/)**—OpenStreetMap-powered US highway map; full open stack (OSM → Planetiler → OSM US Tileservice → MapLibre)
- **[Awesome MapLibre](https://github.com/maplibre/awesome-maplibre)**—curated list of MapLibre projects, plugins, and resources
- **[Beefsteak](https://github.com/waysidemapping/beefsteak-map-tiles)**—tile server for near-real-time OSM vector tile updates
- **[CUGOS (Cascadia OSGeo)](https://cugos.org/)**—Pacific Northwest open source geospatial community
- **[DuckDB](https://duckdb.org/)**—fast in-process SQL analytics engine; increasingly used for geospatial queries
- **[DuckDB-Osmium](https://github.com/jake-low/duckdb-osmium)**—DuckDB community extension for reading OSM XML and PBF files
- **[GDAL](https://gdal.org/)**—foundational geospatial data translation library; CLI tools used throughout tile pipelines
- **[Geofabrik](https://www.geofabrik.de/)**—pre-built regional OSM PBF extracts, updated daily; the standard starting point for custom tile pipelines
- **[Layercake](https://data.openstreetmap.us/)**—OSM as thematic GeoParquet layers; queryable with DuckDB, openable in QGIS
- **[learnOSM](https://learnosm.org/)**—community guides for contributing to and working with OpenStreetMap
- **[Made with MapLibre](https://madewithmaplibre.com/)**—showcase of projects built on MapLibre
- **[Mapbox](https://www.mapbox.com/)**—commercial mapping platform; MapLibre is a community-governed open-source fork of Mapbox GL
- **[MapLibre](https://maplibre.org/)**—open-source, community-governed map rendering SDK (GL JS for web, Native for mobile); BSD-2 licensed fork of Mapbox GL
- **[MapLibre Flutter](https://github.com/maplibre/flutter-maplibre-gl)**—cross-platform MapLibre SDK for Android, iOS, and web
- **[MapLibre Technical Steering Committee](https://maplibre.org/community/)**—volunteer governance body overseeing the MapLibre open-source project
- **[Mapterhorn](https://mapterhorn.com/)**—open, preprocessed global terrain tiles (hillshade, terrain RGB) in PMTiles format
- **[Martin](https://martin.maplibre.org/)**—open-source tile server (Rust); serves PostGIS, PMTiles, MBTiles, and COG sources; now under the MapLibre org
- **[NPR Visuals: Self-Hosted Slippy Maps](https://blog.apps.npr.org/2024/11/26/slippy-maps.html)**—write-up on NPR's move from Mapbox to self-hosted PMTiles on S3
- **[Open Infrastructure Map](https://openinframap.org/)**—live power, telecoms, and water infrastructure from OSM; full open PostGIS + tile server stack with minutely updates
- **[OpenFreeMap](https://openfreemap.org/)**—free community-hosted vector tile service; no account or API key required
- **[OpenMapTiles (OMT)](https://openmaptiles.org/)**—most widely adopted vector tile schema; broad ecosystem of compatible styles
- **[OpenStreetMap](https://www.openstreetmap.org/)**—the Wikipedia of maps; the foundational open geographic dataset
- **[OpenStreetMap Foundation (OSMF)](https://osmfoundation.org/)**—steward of OpenStreetMap; now running vector tiles on osm.org via MapLibre
- **[OpenStreetMap Slack](https://slack.openstreetmap.us/)**—community Slack workspace for OSM contributors and developers
- **[OpenStreetMap US](https://www.openstreetmap.us/)**—US chapter of OSM; operates the OSM US Tileservice, Layercake, SliceOSM, OpenTrailMap, and more
- **[OpenTrailMap](https://opentrailmap.us/)**—OSM-powered trail visualization and quality assurance tool; an OSM US initiative
- **[OSMCha](https://osmcha.org/)**—OSM changeset review and quality control tool
- **[osm2pgsql](https://osm2pgsql.org/)**—the standard tool for importing OSM data into PostGIS for dynamic tile serving
- **[OSM US Tileservice](https://tile.openstreetmap.us/)**—free community-hosted vector tiles, raster hillshade, and fonts; no account or API key; run by OpenStreetMap US
- **[Overpass API](https://overpass-api.de/)**—live query interface for OSM; pull features by tag or bounding box at runtime
- **[Overture Maps Foundation](https://overturemaps.org/)**—structured, schema-stable monthly releases of open map data (POIs, addresses, buildings)
- **[Planetiler](https://github.com/onthegomap/planetiler)**—fast vector tile generator; builds a global basemap in hours on one machine
- **[PMTiles](https://pmtiles.io/)**—single-file tile archive format using HTTP range requests; enables serverless tile hosting
- **[PostGIS](https://postgis.net/)**—spatial extension for PostgreSQL; the standard database backend for dynamic tile pipelines
- **[Protomaps](https://protomaps.com/)**—PMTiles tooling and pre-built OSM basemaps; open-source CDN code (now in the PMTiles repo)
- **[QGIS](https://qgis.org/)**—open-source desktop GIS; supports GeoParquet, vector tiles, and direct OSM data access
- **[Shortbread](https://shortbread-tiles.org/)**—OSMF-native open vector tile schema; what osm.org runs in production
- **[SliceOSM](https://slice.openstreetmap.us/)**—custom OSM PBF extracts by arbitrary bounding box; more flexible than predefined Geofabrik regions
- **[Sourdough](https://sourdough.osm.fyi/)**—vector tile schema that hews closely to OSM's tagging structure; simplifies thematic data extraction
- **[Spirit](https://github.com/pnorman/spirit)**—MapLibre stylesheet for the Shortbread schema; built for osm.org's vector tile layer
- **[State of the Map US](https://stateofthemap.us/)**—annual OpenStreetMap conference for the United States
- **[switch2osm](https://switch2osm.org/)**—community guide to migrating from commercial mapping providers to the open stack
- **[Tegola](https://tegola.io/)**—open-source vector tile server in Go; used in production by Open Infrastructure Map
- **[Tilekiln](https://github.com/pnorman/tilekiln)**—tile server purpose-built for Shortbread schema from PostGIS; what OSMF runs for osm.org vector tiles
- **[Tippecanoe](https://github.com/felt/tippecanoe)**—CLI tool for building vector tile pyramids from GeoJSON/CSV/FlatGeobuf
- **[Traccar](https://www.traccar.org/)**—open-source GPS tracking platform; MapLibre-powered frontend, fully self-hostable
- **[Yr.no](https://www.yr.no/)**—Norwegian weather service; self-hosted OSM tiles + meteorological data + WebGL animations, all on an open stack
