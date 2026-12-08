# EUDR CAR Screening: Paraná, Brazil

A reproducible Python pipeline (`GeoPandas`, `Shapely`, `Pandas`, `Matplotlib`) that cross-references rural property boundaries from Brazil's Rural Environmental Registry (CAR/SICAR) with post-2020 vegetation-suppression alerts from MapBiomas Alerta to support first-pass screening under the EU Deforestation Regulation (EUDR).

> **Screening Note:** This is a screening tool, not a legal compliance determination. A flagged property is not automatically irregular, and CAR polygons are self-declared and require technical and documentary verification.

## Key Results (Paraná State)

- **CAR properties evaluated:** `553,042`
- **MapBiomas post-2020 alerts (`datadetec > 2020-12-31`):** `4,403`
- **Flagged properties (`> 0.05 ha` net overlap):** `5,240`
- **Sum of net overlapping area across flagged properties:** `13,650.0 ha`

![EUDR Geospatial Screening Map](data/processed/eudr_risk_map.png)

## Method

1. **Data Loading & Filtering:** Loads CAR property polygons (`PR_AREA_IMOVEL.gpkg`, layer `AREA_IMOVEL`) and MapBiomas Alerta shapefiles (selecting the latest matching `.shp` file in the configured folder), keeping alerts in Paraná detected after `2020-12-31`.
2. **Reprojection & Geometry Cleaning:** Reprojects layers to `SIRGAS 2000 / UTM Zone 22S (EPSG:31982)`, removes null or empty geometries, repairs invalid geometries with `make_valid()`, and retains valid `Polygon` and `MultiPolygon` features.
3. **Integrity Checks:** Checks for duplicate property identifiers (`cod_imovel`) and logs any invalid/missing alert dates (`NaT`) excluded by the cutoff filter.
4. **Effective Spatial Join & Non-Overlapping Area:** Uses `sjoin` (`intersects`) to find candidate property-alert pairs, keeps pairs with positive intersection area (`area > 0`) to count distinct alerts and detection years per property, and applies `unary_union` to intersecting alert geometries per property so overlapping alerts are not double-counted.
5. **Thresholding & Export:** Flags properties with net overlapping area above `0.05 ha` (`500 m²`) and exports `data/processed/eudr_audit_report.csv` and `data/processed/eudr_risk_map.png`.

## How to Run

1. **Create a Python environment and install dependencies:**
   ```bash
   pip install geopandas shapely pandas matplotlib pyogrio jupyter