# Tile2Net

Interactive web map of [Tile2Net](https://github.com/VIDA-NYU/tile2net) sidewalk extraction for study areas
in Oakland, CA. Switch areas with the tabs, or link straight to one:

- `…/index.html#chinatown`: Chinatown, 6th–12th St, Broadway–Fallon St
- `…/index.html#rockridge`: Rockridge, Alcatraz Ave–Forest St, Colby St–College Ave

## Files

| Path | Contents |
|---|---|
| `index.html` | The map page (MapLibre GL JS + CARTO Positron basemap, loaded from CDNs) |
| `data/<area>/network.geojson` | Pedestrian network lines: `sidewalk`, `crosswalk`, `sidewalk_connection` |
| `data/<area>/polygons.geojson` | Surface polygons: `sidewalk`, `crosswalk`, `road` |
| `data/<area>/study-area.geojson` | Study-area boundary |

Each feature has `id` (row number in the original Tile2Net parquet file), `f_type`, and `length_m` (lines) or
`area_m2` (polygons). Data is clipped to the study area plus a 20 m outward buffer so sidewalks on boundary
streets are kept whole.

**Chinatown data** comes from a fresh Tile2Net run (project `chinatown_rerun`, bounding box
`37.7940, -122.2775, 37.8045, -122.2590`). An earlier Chinatown run was misaligned by about 20 m
toward the south-southwest in its western half; the rerun's intersections sit within a few metres of the
OpenStreetMap street intersections.

**Chinatown boundary** (street-centerline intersections from OpenStreetMap, lon, lat):
12th & Broadway -122.272057, 37.802948 · 12th & Fallon -122.262605, 37.799255 ·
6th & Fallon -122.265207, 37.795098 · 6th & Broadway -122.274661, 37.798795

**Rockridge boundary** (street-centerline intersections from OpenStreetMap, lon, lat):
Alcatraz & Colby -122.256854, 37.850686 · Alcatraz & College -122.252494, 37.851264 ·
Forest & College -122.251580, 37.842364 · Forest & Colby -122.256147, 37.844664.
Tile2Net was run on the bounding box `37.841663, -122.257302, 37.852029, -122.250199`, which contains this area.

## Adding another area

1. Put its `network.geojson`, `polygons.geojson` and `study-area.geojson` in `data/<new-id>/`.
2. Add one line to the `AREAS` list near the top of the `<script>` in `index.html`:
   `{ id: '<new-id>', name: 'Display name', sub: 'Short description' },`

## Publish on GitHub Pages

1. Create a public repository and upload the contents of this folder (keep `index.html` at the root).
2. In the repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`.
3. After a minute the map is live at `https://<your-username>.github.io/<repo-name>/`.

## Preview locally

The page loads its data with `fetch`, so open it through a local web server rather than double-clicking:

```
python -m http.server 8000
```

then visit http://localhost:8000.
