---
uid: ifc-multi-file-loading-coloring-sample
title: IFC multi-file loading and coloring sample (Power BI)
description: Load and analyze multiple IFC files in Power BI with folder and subfolder support, consistent 3D coloring, and cross-model comparison for fast BIM validation.
keywords: IFC multi-file loading, Power BI IFC, BIM model comparison, IFC folder import, IFC subfolder loading, IFC coloring, 3D BIM analytics, IFC validation
canonical_url: https://docs.flinker.app/docs/IFC_Multi_File_Loading.html
---

# Multi-file loading and coloring sample

<iframe title="ifc-large" style="width: 100%; aspect-ratio: 16 / 10;" width="100%" src="https://app.powerbi.com/view?r=eyJrIjoiNDljZDU0ZmQtZjQzYi00MDljLWFiMjMtN2IyOGM0YWMxZjU2IiwidCI6IjQ0YjY0MGYzLTQ5YjAtNDMwNC05Yzk4LWM2MWQwYmMwZGMwMiJ9" frameborder="0" allowFullScreen="true"></iframe>

> [!NOTE]
> The charts and tables in the live report appear first. The 3D model appears after about 20 seconds and finishes loading after about 30 seconds.

This report template is built to handle real projects with multiple IFC models (discipline splits, versions, or separate buildings) while keeping analysis fast and visual.

Use it as a starting point for quantity takeoff, model validation, and quick exploration of element properties across many files.

## Report version, file size, and refresh time

The live report is Multi-file loading v2.1.0, built on SharedIFC v2.0.0 with IFC Viewer 3.5.2.39. It uses sample models from sixty5.

3D load time in the live report: the model appears after about 20 seconds and finishes loading after about 30 seconds. These times are for a first visit in a browser with an empty cache.

| Input files (exact size) | Power BI Desktop | Pro workspace, manual | Pro workspace, scheduled | Fabric workspace, manual | Fabric workspace, scheduled |
|---|---|---|---|---|---|
| 9 IFC files, 49,876,761 bytes | 5.9 min | 0.6 min | 14-15 min | 0.4 min | 5-6 min |

Scheduled refresh is supported in the Power BI service. The live report refreshes every day at 05:00 UTC.

Power BI Desktop is a full refresh in Power BI Desktop on a laptop with an Intel Core i7 processor (20 cores) and 64 GB of RAM. Pro workspace is the demo workspace in the Power BI service on a Pro license, which uses shared capacity. Fabric workspace is the same workspace moved to a Fabric capacity, which gives it dedicated resources. Manual is one report refreshed on its own. Scheduled is the daily 05:00 UTC run, where all eight demo reports refresh at the same time and share resources, so each report takes longer.

## Main advantages

- **Folder loading (multiple files):** Load many IFC files in one go instead of importing them one by one.
- **Subfolder loading:** Keep a clean project structure and optionally include nested folders.
- **Advanced coloring sample:** Use consistent coloring across the 3D model and your charts/tables to make patterns obvious.

## What to try

1. Filter by **Filename** to compare models side-by-side.
2. Switch **Color By** to reveal patterns (types, files, or custom categories).
3. Select elements in the 3D viewer and review their properties to validate data quality.
