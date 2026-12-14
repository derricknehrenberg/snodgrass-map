# snodgrass-map — Developer Guide

Shared stakeholder web map for the Snodgrass Recreation Emphasis Area (GMUG
Forest Plan MA 4.2). Live at https://derricknehrenberg.github.io/snodgrass-map/
via GitHub Pages (main branch, root). Project context lives in the OneDrive
Snodgrass folder's CLAUDE.md; this file covers the code.

## Architecture

```
Raw GIS (OneDrive, NOT in repo)
   └─ scripts/clip_layers.py     clips every cataloged layer to the boundary
        ├─ data/<group>/<layer>.geojson   EPSG:4326, 6-decimal precision, 2D
        ├─ data/layers_index.json         manifest index.html reads at runtime
        └─ downloads/snodgrass_clipped.gpkg   all layers, EPSG:26913 (UTM 13N)
   └─ scripts/build_offline.py   embeds data/ into downloads/snodgrass_map_offline.html
   └─ scripts/build_kml.py       downloads/snodgrass_google_earth.kmz (Google Earth)
index.html                        single-file Leaflet app (no build step, no framework)
```

`build_kml.py` parses CAT_PALETTE / MA_COLORS / LAYER_STYLE / FIELD_LABELS /
TITLE_FIELDS out of `index.html` rather than restating them, so the KMZ tracks
the web map's styling automatically. Restyle index.html, rerun it, done. It
only reads what is already in `data/`, so `hold=True` layers can never leak
into the KMZ. KML has no dashed-line support — dashed web layers (PLSS
sections, driveways, trails) draw solid in Google Earth.

`index.html` fetches `data/layers_index.json` and lazy-loads each GeoJSON when
its checkbox is first ticked. If `window.__SNODGRASS_DATA__` exists (offline
build), it reads from that instead of fetching.

## Commands

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt

RAW="/Users/derricknehrenberg/Library/CloudStorage/OneDrive-SharedLibraries-metrec/Recreation - Documents/Recreation Project Initiatives/2026/Snodgrass/Snodgrass Map Engine/Raw GIS"
.venv/bin/python scripts/clip_layers.py --raw-gis "$RAW"
.venv/bin/python scripts/build_offline.py
.venv/bin/python scripts/build_kml.py

python3 -m http.server 8741   # local preview at http://localhost:8741/
```

After a data rebuild: commit + push (Pages redeploys automatically), and copy
`downloads/*` to OneDrive `Snodgrass Map Engine/Map Outputs/`.

## Adding a stakeholder / layer

1. Put raw data in `Raw GIS/<Stakeholder>/` on OneDrive.
2. In `scripts/clip_layers.py`: add `add(...)` entries in `build_catalog()`
   (source path, group key, output name, title, curated field list, default
   on/off) and the group key → display title in `GROUP_TITLES` + `GROUP_ORDER`.
   Optional `add(...)` args: `crs=` for sources shipped without a `.prj`,
   `value_fixes={col: {old: new}}` for display-only label corrections, and
   `hold=True` to keep a cataloged layer out of every output (it also deletes
   any copy an earlier run wrote).
   `loader=<zero-arg callable returning a GeoDataFrame>` replaces the file read
   (clip, `fields=`, `set_fields`, `value_fixes` and outputs still apply) — used
   for KMZ sources via `read_kmz()`, see below.
3. In `index.html`: add a `LAYER_STYLE["<group>/<name>"]` entry (kinds:
   `poly-cat`, `poly-outline`, `line`, `line-cat`, `point`; to pin a specific
   category value to a color, add it to `CAT_COLORS["<group>/<name>"]`) and popup field
   labels in `FIELD_LABELS`. Unstyled layers fall back to gray outline. Credit
   the new source in the `Sources:` footer.
4. Rerun both scripts. Layers with zero features inside the boundary are
   skipped automatically and reported in the run summary.

## Conventions and gotchas

- Curate attributes in the catalog (`fields=`) — especially anything
  people-related. Parcels deliberately exclude owner mailing address and
  sale/valuation fields.
- Sources arrive in mixed CRS (UTM 13N, CO State Plane ft, odd WKT variants);
  geopandas reprojects from the embedded CRS — never assume, never hardcode.
- Gunnison County: shapefiles in `Pelletier/` are primary; `QField GeoPackages/`
  supplies Trail, Streams, lakes, PublicLands, Milemarkers (not in shapefile set).
- The clip boundary is `Raw GIS/Snodgrass GIS Boundary.geojson` (WGS84
  rectangle). If it changes, rerun everything.
- Leaflet + basemaps load from CDN/tile servers: index.html needs internet
  even in the offline build (data layers work offline, basemap doesn't).
- Keep the draft/not-a-survey-product disclaimer in the header and README.
- All committed data must be public record — the repo and Pages site are public.
- Mt. CB Water & San `Water_Main.shp` is held (`hold=True`): it is the full as-built
  distribution system, not a proposed export alignment. Do not publish it until the
  district confirms it may be posted publicly, or the map moves to private hosting.
- KML/KMZ sources: `read_kmz(path, skip_folders)` in `clip_layers.py` is a
  driver-independent parser (zipfile + ElementTree) that returns every Placemark
  with `Name`, `Folder` (immediate parent) and `Group` (top-level folder under the
  document's single root folder). Catalog entries select subsets with `loader=`.
  Attributes come from the folder tree since KMZ placemark names are often
  auto-generated ("kml_20").
- Otak "Snodgrass to Gothic" feasibility KMZ (`otak_feasibility` group, draft
  2026-10-19): alignments (ALT 1/2/3, ALT 2 TS-2..TS-5 segments), ALT 2 grading
  limits, East River, wetlands, notes. Its `Gunnison_Co_Parcels_20260728` folder
  is deliberately skipped (never parsed): it carries owner mailing / sale /
  valuation fields, and curated county parcels already exist. Do not re-add.
- Mt. CB Water & San `reservoirs_proposed.shp` has no `.prj`; its coordinates are
  UTM 13N (checked 2026-10-20 despite the district's system being Web Mercator),
  so the catalog assigns EPSG:26913. The source-water layers ship with a 3857 `.prj`.
- `usfs_gmug/snodgrass_rea` is derived, not a source layer: `snodgrass_rea()` in
  `clip_layers.py` dissolves the MA polygons named "Snodgrass Mountain Area" (2.1/4.2
  and 4.2) plus the REA polygons touching them (the Schofield Pass strip) into one
  outline, and keeps the detached ~3.2 ac Schofield Pass piece as its own feature.
  Drawn as a black stroke-only outline (`noFill`) so clicks pass through to the MAs.
