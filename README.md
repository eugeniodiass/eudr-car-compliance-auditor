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
   ```
2. **Prepare the input data locally:**
   - Place `PR_AREA_IMOVEL.gpkg` (layer `AREA_IMOVEL`) inside `data/raw/`.
   - Extract the MapBiomas Alerta shapefile (`.shp` and sidecar files) inside `data/raw/dashboard_alerts-shapefile/`.
3. **Run the notebook:**
   - Open `01_auditor_eudr.ipynb` in Jupyter Notebook, JupyterLab, or VS Code and run all cells in order (`Part 1` to `Part 5`).
4. **Check generated outputs:**
   - Tabular screening results: `data/processed/eudr_audit_report.csv`
   - Thematic screening map: `data/processed/eudr_risk_map.png`

## Limitations & Responsible Use

- **Satellite alert vs. legal status:** MapBiomas Alerta detects vegetation suppression remotely; EUDR compliance involves specific regulatory definitions, commodity scope, and legality checks beyond satellite screening.
- **Detection date vs. clearing date:** `datadetec` reflects detection timing and may differ from the exact clearing event or image dates (`dtimgant` / `dtimgdep`).
- **Self-declared CAR & overlapping cadastres:** CAR boundaries are self-declared and neighboring/overlapping registrations can cause an alert to appear in more than one property record.
- **Single UTM zone across Paraná:** Reprojecting the entire state to `EPSG:31982` provides a practical metric workspace, with minor area distortion toward western Paraná (UTM Zone 21S).
- **Responsible use:** Do not use screening outputs on their own to label individual producers or operators; verify findings with official records and field/technical assessment.

## Repository Structure

```text
├── 01_auditor_eudr.ipynb
├── data/
│   ├── raw/          # Local raw inputs (not published)
│   └── processed/    # eudr_audit_report.csv and eudr_risk_map.png
└── README.md
```

## Author

Eugênio Dias de Oliveira da Silva — Agronomist with experience in environmental licensing, rural extension, and geospatial analysis in Paraná, Brazil.