---
uid: ifc-space-analytics
title: IFC space analytics and occupancy dashboard (Power BI)
description: Analyze IFC space and occupancy data in Power BI. Visualize room usage, area, and volume with an interactive 3D viewer and automated usage classification logic.
keywords: IFC space analytics, IFC occupancy dashboard, Power BI IFC rooms, BIM space analysis, IfcSpace, room usage analytics, facility management BIM, IFC quantity takeoff
canonical_url: https://docs.flinker.app/docs/IFC_Room_Analysis.html
---

# IFC space analytics and occupancy dashboard

<iframe title="ifcviewer_Room Analysis" style="width: 100%; aspect-ratio: 16 / 9;" src="https://app.powerbi.com/view?r=eyJrIjoiYzYyNDUwZWYtNzlkYi00MDE1LTkyNWYtYTFkMjlhNGUyYTI1IiwidCI6IjQ0YjY0MGYzLTQ5YjAtNDMwNC05Yzk4LWM2MWQwYmMwZGMwMiJ9" frameborder="0" allowFullScreen="true"></iframe>

> [!NOTE]
> The charts and tables in the live report appear first. The 3D model appears after about 45 seconds and finishes loading after about 1 minute.

Explore the dashboard above. You can filter by Level, Room Usage, or select individual elements in the 3D viewer to see their specific properties.

## Report version, file size, and refresh time

The live report is Space Analysis v2.1.0, built on SharedIFC v2.0.0 with IFC Viewer 3.5.2.39. It uses sample models from sixty5.

3D load time in the live report: the model appears after about 45 seconds and finishes loading after about 1 minute. These times are for a first visit in a browser with an empty cache.

| Input files (exact size) | Power BI Desktop | Pro workspace, manual | Pro workspace, scheduled | Fabric workspace, manual | Fabric workspace, scheduled |
|---|---|---|---|---|---|
| 1 IFC file, 333,272,885 bytes | 22 min | 69 min | 38-81 min | 28 min | 22-30 min |

Scheduled refresh is supported in the Power BI service. The live report refreshes every day at 05:00 UTC.

Power BI Desktop is a full refresh in Power BI Desktop on a laptop with an Intel Core i7 processor (20 cores) and 64 GB of RAM. Pro workspace is the demo workspace in the Power BI service on a Pro license, which uses shared capacity. Fabric workspace is the same workspace moved to a Fabric capacity, which gives it dedicated resources. Manual is one report refreshed on its own. Scheduled is the daily 05:00 UTC run, where all eight demo reports refresh at the same time and share resources, so each report takes longer.

## Overview
The **IFC Space Analytics Dashboard** is a powerful Power BI template designed to bridge the gap between BIM (Building Information Modeling) data and Facility Management operations. By directly ingesting `.ifc` files, this report transforms raw geometry and property data into actionable insights regarding space usage, occupancy distribution, and volumetric analysis.

This tool is essential for **BIM Managers**, **Facility Managers**, and **Owner Operators** looking to visualize their asset performance without needing complex BIM authoring software.

---

## Report structure: overview and detail

To provide both high-level insights and granular engineering data, the dashboard is split into two distinct views:

### 1. Space overview
Designed for stakeholders who need quick answers. This page features:
* **Interactive 3D Viewer:** A large, central visualization color-coded by Room Function.
* **Gauge Chart:** An instant visual indicator showing the total **Number of Rooms** in the filtered selection.
* **Usage Summary List:** A color-coded table displaying room types (e.g., Office, Corridor) alongside their count and total area, replacing complex engineering grids.

### 2. Quantity takeoff
Designed for engineers and estimators. Accessible via the **"Show Extended Room Details"** navigation button, this page includes:
* **Detailed Matrix:** A comprehensive table listing every room with its specific properties (Perimeter, Height, Volume).
* **Advanced Filtering:** Granular control to filter data by Level, Usage, or Name.
* **Raw Property Data:** Access to technical IFC parameters for validation.

---

## Key features

* **Automated Usage Detection:** A smart algorithm that identifies room functions regardless of the naming convention used in the source file (Revit, ArchiCAD, etc.).
* **Data-Driven 3D Visualization:** A fully interactive 3D viewer that color-codes spaces based on their function dynamically.
* **Consistency Across Visuals:** The color palette used in the 3D model is automatically synchronized with all charts and tables in the report.
* **Performance Optimized:** Built on a high-performance Power Query ETL process designed to handle large IFC datasets efficiently.

## Technical logic: priority matrix

One of the biggest challenges in IFC data is inconsistent naming. Some files use `Occupancy`, others use `Category`, and some stick to standard IFC properties.

To solve this, this dashboard utilizes a **DAX Priority Matrix**. It scans the model for space usage data in the following hierarchical order:

| Level | Data Source | Property Scanned | Description |
| :--- | :--- | :--- | :--- |
| **1. Standard** | **IFC Standard** | `Pset_SpaceCommon` / `OccupancyType` | The most reliable, standard-compliant method. |
| **2. Software** | **Authoring Tool** | `Category Description` | Checks for software-specific categories often exported by default. |
| **3. Convention** | **Direct Naming** | `SpaceUsage`, `Usage` | Looks for explicit, user-defined parameters commonly used in FM. |
| **4. Inference** | **Fuzzy Matching** | *Keywords search* | Scans all properties for text containing "Usage" or "Occupancy". |
| **5. Fallback** | **Default** | *Unassigned* | If no data is found, it is flagged for the BIM Manager to review. |

> [!NOTE]
> This logic ensures that 99% of spaces get a meaningful label without manual mapping.

## Dynamic coloring system

Gone are the days of manually setting colors for every room type. This dashboard features an **Algorithmic Coloring Engine**:

1. **Auto-Generation:** It calculates a unique color based on the text value of the Room Usage.
2. **Consistency:** "Kitchen" will always appear in the same specific color, and "Office" in another, ensuring consistent reporting across different projects.
3. **Scalability:** The system supports an infinite number of room types. Even if a new function like "Laboratory" appears, it automatically gets a distinct color.

## Prerequisites for IFC files

To get the best results when loading your own data, ensure your IFC file meets these criteria:

* **Entity Requirement:** The file **must** contain `IfcSpace` entities. Files containing only geometry (meshes) without space definitions will not show room data.
* **Containment:** Spaces should be correctly associated with `IfcBuildingStorey` levels.
