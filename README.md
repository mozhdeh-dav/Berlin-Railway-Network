# Berlin Railway Network by Type

A GIS analysis and cartographic visualization of Berlin's complete railway infrastructure, categorized by transit type, using OpenStreetMap data processed in QGIS.

![Berlin Railway Map](outputs/berlin_railway_map.png)

## Overview

This project maps and quantifies Berlin's railway network across six categories — mainline rail, S-Bahn, U-Bahn, tram, and minor narrow-gauge/miniature lines — and presents the results as a styled, clipped map alongside a length breakdown by type.

The network spans approximately **2,473 km** of total track.

| Rail Type | German Term | Length (km) |
|---|---|---|
| Mainline / regional rail | Deutsche Bahn | 1,030.9 |
| Suburban rapid transit | S-Bahn | 621.1 |
| Street-level tram | Straßenbahn | 439.2 |
| Underground rapid transit | U-Bahn | 366.1 |
| Narrow-gauge lines | — | 13.1 |
| Miniature/park railways | Parkeisenbahn / Modellbahn | 2.3 |
| **Total** | | **2,472.7** |

The radial pattern converging on central Berlin reflects the city's historic development around rail hubs, with Deutsche Bahn and S-Bahn lines extending outward toward Brandenburg while the U-Bahn and Straßenbahn networks provide dense coverage within the urban core.

## Methodology

1. **Data acquisition** — Downloaded Berlin OSM extract (Shapefile format) from [Geofabrik](https://download.geofabrik.de/europe/germany/berlin.html), using the `gis_osm_railways_free_1` layer.
2. **Length calculation** — Added an ellipsoidal length field to each rail segment to ensure accurate real-world measurements regardless of layer CRS.
3. **Categorical aggregation** — Used QGIS's "Statistics by Categories" tool to sum total length grouped by the `fclass` field (rail type).
4. **Boundary preparation** — Sourced a Berlin administrative district (Ortsteile) shapefile and dissolved all districts into a single outer boundary polygon.
5. **Cartographic masking** — Since the Esri basemap is a raster/tile layer (which doesn't support native vector masking), used an inverse "difference" polygon with a transparent-fill/visible-outline style to visually clip the basemap to Berlin's administrative boundary.
6. **Styling & layout** — Applied categorized symbology by rail type, built a full print layout (title, legend, scale bar, north arrow), and exported the final map.

## Data & Tools

- **Data source:** [OpenStreetMap](https://www.openstreetmap.org/) contributors, via [Geofabrik](https://download.geofabrik.de/) extracts
- **Basemap:** © Esri (Light Gray Canvas)
- **Software:** [QGIS](https://qgis.org/) (open-source GIS)

## Repository Structure

```
berlin-railway-network/
├── README.md
├── data/
│   └── processed/
│       └── berlin_rail_by_type_summary.csv   # length totals by rail category
├── qgis/
│   └── Berlin Railway lenght.qgz            # full QGIS project file
└── outputs/
    ├── berlin_railway_map.png                # final map (for viewing)
```

> **Note:** Raw shapefiles are not included in this repository to keep it lightweight. Download the original data directly from [Geofabrik](https://download.geofabrik.de/europe/germany/berlin.html) if you'd like to reproduce this analysis.

## Caveats

Reported lengths reflect **physical track length** as mapped in OpenStreetMap, including parallel/double tracks and sidings — not official route-length figures. For example, Berlin's U-Bahn network is commonly cited as ~155 km of *routes*, while this analysis captures ~366 km of mapped *track segments* (which counts each direction/parallel track separately).

## License

Map data © OpenStreetMap contributors, available under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/).
