# EUDR CAR Compliance Auditor (`eudr-car-compliance-auditor`)

Automated geospatial screening pipeline in Python (`GeoPandas`, `Shapely`, `Pandas`, `Matplotlib`) that cross-references Brazilian Rural Environmental Registry (`SICAR` / `CAR`) property boundaries with post-2020 deforestation alerts (`MapBiomas Alerta`) to flag potential exposure under the **EU Deforestation Regulation (EUDR)**.

## Overview & Regulatory Context

Under the **EUDR** (cutoff date: **December 31, 2020**), relevant commodities placed on or exported from the EU market must originate from land not subject to deforestation after the cutoff date and comply with applicable local legislation.

This project implements a scalable first-pass compliance screening workflow for the state of **Paraná, Brazil**, combining public property boundaries (`PR_AREA_IMOVEL.gpkg`, layer `AREA_IMOVEL`) with validated alert polygons (`MapBiomas Alerta`) in projected metric coordinates (`SIRGAS 2000 / UTM Zone 22S`, `EPSG:31982`).

## Key Findings — Paraná Screening Run

* **CAR Properties Screened:** `553,042` rural properties in Paraná (`EPSG:31982`)
* **Post-2020 Alerts Evaluated (`datadetec > 2020-12-31`):** `4,403` alerts (filtered from `5,486` state alerts)
* **Spatial Candidate Properties:** `6,283` CAR polygons with spatial intersection (`intersects` / `intersection`)
* **Flagged `NON_COMPLIANT` (`> 0.05 ha` / `500 m²` cartographic tolerance):** `5,240` properties (`0.95%` of total CAR records)
* **Top Absolute Alert Volumes in Sample:** Highest post-2020 intersected areas in the top-10 ranking occurred in large-area properties such as **Quedas do Iguaçu** (`336.76 ha` out of `23,592.44 ha`, `1.43%`), **Rio Bonito do Iguaçu** (`322.26 ha` out of `15,560.87 ha`, `2.07%`), and **Nova Laranjeiras** (`251.98 ha` out of `6,890.08 ha`, `3.66%`), whereas higher proportional impacts appeared in smaller polygons such as **Bocaiúva do Sul** (`128.64 ha` out of `468.55 ha`, `27.46%`) and **Reserva do Iguaçu** (`122.16 ha` out of `733.40 ha`, `16.66%`).

![EUDR Compliance Screening Map](data/processed/eudr_risk_map.png)

## Repository Structure

```text
eudr-car-compliance-auditor/
├── data/
│   ├── raw/          # Input SICAR (GPKG) and MapBiomas Alerta (SHP) files
│   └── processed/    # Generated audit CSV and 300 DPI executive map
├── 01_auditor_eudr.ipynb
└── README.md