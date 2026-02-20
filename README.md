# FME CAD to 3D

This repository contains an FME workspace (`PROJEKT.fmw`) for processing building and terrain data and exporting CAD/shape outputs for 3D-oriented workflows.

## Project overview

This project was prepared as an ETL (Extract, Transform, Load) pipeline for geospatial data.  
Its main purpose is to take raw building and terrain sources in different formats and turn them into a consistent dataset ready for CAD/3D work.

In practice, it helps bridge the gap between GIS-style source data and CAD deliverables by:

- standardizing inputs from Shapefile + raster terrain models,
- combining vector building geometry with terrain context,
- producing outputs that can be reused in further drafting, analysis, and visualization steps.

Instead of running many manual format-conversion and cleaning tasks, the workspace provides one repeatable process that can be re-run for new data deliveries.

## What this project does

The workflow combines:

- building geometry from a source Shapefile,
- CAD layers (DWG),
- terrain rasters (`NMT` / `NMPT`),

and writes processed results to output datasets (DWG and Shapefile outputs configured in the workspace).

## Workflow in plain language

1. The workspace reads building footprints/features and terrain rasters.
2. It performs transformation and integration steps inside FME.
3. It exports CAD-compatible and Shapefile outputs for downstream use.

The expected end result is a cleaner and more interoperable dataset than the raw input package, prepared for further 2D/3D design or analysis.

## Repository structure

```text
.
├─ PROJEKT.fmw
├─ in/
│  ├─ Budynki.shp (+ .dbf/.shx/.prj/...)
│  ├─ NMT_LSM.tif (+ sidecar files)
│  └─ NMPT_LSM.tif (+ sidecar files)
├─ out/
└─ projekt_etl_adrianburak.pdf
```

## Requirements

- **FME Form / FME Workbench** (workspace saved with FME 2025.0 build 25208)
- or **ArcGIS Data Interoperability for ArcGIS Pro**
- Windows environment (paths in this example are Windows style)

## Input data

Default input folder: `in/`

Required files include:

- `Budynki.shp` and accompanying Shapefile components,
- `NMT_LSM.tif`,
- `NMPT_LSM.tif`.

## Output data

Default output folder: `out/`

Depending on workspace parameters, outputs may include:

- DWG file(s),
- Shapefile dataset(s).

## Run in FME Workbench (recommended)

1. Open `PROJEKT.fmw` in FME Workbench.
2. Validate source and destination parameters (especially `in/` and `out/` paths).
3. Run the workspace.

## Run from command line

```powershell
"C:\Program Files\ArcGIS\Data Interoperability for ArcGIS Pro\fme.exe" "C:\Projekty\FME-CAD-to-3D\PROJEKT.fmw" `
  --SourceDataset_SHAPEFILE "C:\Projekty\FME-CAD-to-3D\in\Budynki.shp" `
  --SourceDataset_ACAD "C:\Projekty\FME-CAD-to-3D\out\budynki_CAD_linie.dwg" `
  --SourceDataset_ACAD_2 "C:\Projekty\FME-CAD-to-3D\out\budynki_CAD_opisy.dwg" `
  --SourceDataset_SHAPEFILE_2 "C:\Projekty\FME-CAD-to-3D\out\budynki.shp" `
  --SourceDataset_TIFF_3 "C:\Projekty\FME-CAD-to-3D\in\NMT_LSM.tif" `
  --SourceDataset_TIFF "C:\Projekty\FME-CAD-to-3D\in\NMPT_LSM.tif" `
  --DestDataset_ACAD_3 "C:\Projekty\FME-CAD-to-3D\out\budynki_CAD_opisy.dwg" `
  --DestDataset_ACAD "C:\Projekty\FME-CAD-to-3D\out\budynki_CAD_opisy.dwg" `
  --DestDataset_SHAPEFILE_4 "C:\Projekty\FME-CAD-to-3D\out" `
  --DestDataset_SHAPEFILE "C:\Projekty\FME-CAD-to-3D\out" `
  --DestDataset_SHAPEFILE_6 "C:\Projekty\FME-CAD-to-3D\out" `
  --FME_LAUNCH_VIEWER_APP "YES"
```

> Note: some source datasets (like `SourceDataset_ACAD` / `SourceDataset_ACAD_2` / `SourceDataset_SHAPEFILE_2`) may be intermediate files produced by earlier steps. If they do not exist yet, run the workspace in Workbench first and verify parameter defaults.