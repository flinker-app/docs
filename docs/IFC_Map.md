---
uid: ifc-map-dashboard
title: IFC to GIS portfolio map dashboard (Power BI)
description: Build a Power BI IFC-to-GIS portfolio dashboard. Load multiple IFC files, extract trusted geolocation metadata, apply fallback logic, and map projects.
keywords: IFC to GIS, Power BI IFC dashboard, BIM portfolio map, IFC geolocation, IfcMapConversion, IfcSite, Azure Maps, multi-file IFC
canonical_url: https://docs.flinker.app/docs/IFC_Map.html
---

# IFC to GIS portfolio map dashboard

<iframe title="ifcviewer_GIS-Map" style="width: 100%; aspect-ratio: 16 / 9;" src="https://app.powerbi.com/view?r=eyJrIjoiZTgxZWMwMmItZDZmMC00NDBmLTlhY2YtNWFiYjkzMTg1ZTEzIiwidCI6IjQ0YjY0MGYzLTQ5YjAtNDMwNC05Yzk4LWM2MWQwYmMwZGMwMiJ9" frameborder="0" allowFullScreen="true"></iframe>

> [!NOTE]
> The live report opens in a few seconds. Select a project in the table to load its 3D model. The model appears after about 3 seconds and finishes loading after about 6 seconds.

## Report version, file size, and refresh time

The live report is Map v2.1.0, built on SharedIFC v2.0.0 with IFC Viewer 3.5.2.39. It uses sample models from sixty5.

3D load time in the live report: after you select a project, the model appears after about 3 seconds and finishes loading after about 6 seconds. These times are for a first visit in a browser with an empty cache.

| Input files (exact size) | Power BI Desktop | Pro workspace, manual | Pro workspace, scheduled | Fabric workspace, manual | Fabric workspace, scheduled |
|---|---|---|---|---|---|
| 10 IFC files, 583,129,276 bytes | 3.7 min | 5.1 min | 19-21 min | 4.5-4.8 min | 9-14.5 min |

Scheduled refresh is supported in the Power BI service. The live report refreshes every day at 05:00 UTC.

Power BI Desktop is a full refresh in Power BI Desktop on a laptop with an Intel Core i7 processor (20 cores) and 64 GB of RAM. Pro workspace is the demo workspace in the Power BI service on a Pro license, which uses shared capacity. Fabric workspace is the same workspace moved to a Fabric capacity, which gives it dedicated resources. Manual is one report refreshed on its own. Scheduled is the daily 05:00 UTC run, where all eight demo reports refresh at the same time and share resources, so each report takes longer.

## Overview
The **IFC GIS Dashboard** is a specialized solution designed to manage and visualize portfolios of construction projects. Using multiple files in the same query, this dashboard extracts geospatial metadata and project attributes embedded deep within IFC files to create a unified, map-based portfolio view.

It solves a critical industry challenge: **Unstructured Data**. IFC files often vary in quality and schema compliance. This tool employs an engineering-first extraction engine to normalize data across different authoring tools (Revit, ArchiCAD, Tekla, VectorWorks, DDS-CAD) without requiring manual data entry.

## Data extraction logic
The dashboard does not rely on simple property sets (Psets). Instead, it parses the raw STEP physical file structure to retrieve "Trusted Data" from the native IFC Schema hierarchy:

1.  **Project Context:** Extracts `IfcProject` attributes (Name, Phase, Context).
2.  **Site and location:** Extracts `IfcSite` for geospatial coordinates and elevation.
3.  **Building Topology:** Extracts `IfcBuilding` and `IfcBuildingStorey` to understand vertical scale.
4.  **Address Data:** Parses `IfcPostalAddress` for city and country information.
5.  **Authoring Info:** Extracts `IfcApplication`, `IfcPerson`, and `IfcOrganization` for file provenance.

### Universal pattern matching
The extraction engine handles variations in IFC file formatting from different authoring tools:

| Authoring Tool | IFC Format Pattern | Status |
| :--- | :--- | :--- |
| Revit | `#123=IFCPROJECT('guid',...` | Yes Supported |
| ArchiCAD | `#123 = IFCPROJECT ('guid',...` | Yes Supported |
| DDS-CAD | `#123= IFCPROJECT('guid',...` | Yes Supported |
| VectorWorks | `#123=IFCPROJECT('guid',...` | Yes Supported |

## Recommended IFC specifications
For optimal performance and automatic georeferencing, input IFC files should adhere to the following standards:

* **Schema:** IFC4, IFC2x3, or IFC2x2.
* **Geolocation (Priority 1):** For IFC4, the file should contain the `IfcMapConversion` entity with True North and Scale settings.
* **Geolocation (Priority 2):** For IFC2x3/IFC2x2, the `IfcSite` entity should contain `RefLatitude` and `RefLongitude` attributes.
* **Hierarchy:** The model should strictly follow the `IfcProject -> IfcSite -> IfcBuilding` containment tree.

> [!NOTE]
> If explicit coordinates are missing, the dashboard will attempt to use the Project Address (City, Country) for approximate location via Azure Maps geocoding.

## Automated fallback logic
Real-world IFC files frequently lack standard metadata. To ensure no project is left behind, the extraction query implements a **Cascading Fallback Logic**. It prioritizes high-fidelity data sources and automatically "falls back" to secondary options if the primary data is missing (`$`, `null`, or invalid).

| Entity Attribute | Priority 1 (Primary Source) | Priority 2 (Secondary Source) | Priority 3 (Last Resort) |
| :--- | :--- | :--- | :--- |
| **Project Name** | `LongName` (Index 5) | `Description` (Index 3) | `FileName` (Cleaned) |
| **Site Name** | `LongName` (Index 7) | `Name` (Index 2) | "Default Site" |
| **Building Name** | `LongName` (Index 7) | `Name` (Index 2) | `Project Name` |
| **Geolocation** | `IFCMAPCONVERSION` (IFC4) | `IFCSITE` RefLat/RefLon | `Address_Town` + `Country` |
| **Address (City)** | `Town` (Index 6) | `Region` (Index 7) | "Not Defined" |

* **GUID Protection:** The system includes a strict validation layer that detects and rejects "False Descriptions" (e.g., if a GUID is accidentally written into a Name field), ensuring clean readable text in the report.

## Location status indicators
The dashboard provides visual feedback on the quality of location data for each project:

| Icon | Status | Description |
| :--- | :--- | :--- |
| ● | **Precise** | Project has valid coordinates from IFC file |
| ◐ | **City-Based** | No coordinates, but city name available for geocoding |
| Warning | **Unknown** | No location data available in IFC file |

Projects with "Unknown" status will not appear on the map but remain visible in the project list with a warning indicator.

## Project color system
Each project is automatically assigned a unique color based on its GUID hash. This ensures:

* **Consistency:** Same project always gets the same color across refreshes
* **Distinction:** 20 unique colors prevent visual confusion
* **No Manual Input:** Colors are generated algorithmically

The color palette includes professional tones suitable for executive presentations.

## Multi-file loading strategy
The dashboard is architected to handle multiple IFC files simultaneously through a single connection parameter.

### Load multiple projects
You do not need to create separate queries for each file. Use the **Semicolon Delimiter (`;`)** method to pass a list of file paths.

**Example String:**
```text
C:\Projects\Tower_Block_A.ifc; C:\Projects\Hospital_Zone_B.ifc; C:\Projects\Stadium_Roof.ifc
```

### Supported file sources
| Source | Example Path |
| :--- | :--- |
| Local File System | `C:\Projects\Building_A.ifc` |
| Network Share | `\\Server\BIM\Tower.ifc` |
| SharePoint/OneDrive | `https://company.sharepoint.com/.../file.ifc` |

## Dashboard components

### Project list panel
Displays all loaded projects with:
- Active Projects count
- Location Legend (● Precise, ◐ City, Warning Unknown)
- Color-coded project cards with location status icons

### Map visual
Interactive Azure Map showing:
- Project locations with color-coded markers
- Automatic clustering for nearby projects
- Zoom and pan controls

### Project information panel
Detailed view when a project is selected:
- Project Information (Name, GUID, Phase, Type)
- Site Information (with warning if no coordinates)
- Building Information (Storeys count and names)
- File Information (Author, Application, IFC Version)
- Address Information

## Troubleshooting

### Projects not appearing on the map
| Symptom | Cause | Solution |
| :--- | :--- | :--- |
| Warning icon | IFC file has no coordinates or address | Re-export IFC with geolocation enabled |
| No marker on map | Coordinates = 0,0 or missing | Check `IfcSite` RefLatitude/RefLongitude in source file |
| Wrong location | Coordinates in wrong CRS | Verify source uses WGS84 or has proper `IfcMapConversion` |

### Data quality issues
| Issue | Resolution |
| :--- | :--- |
| "Default Project" name | Original IFC has no Project Name - edit in authoring tool |
| "Unknown" author | `IfcPerson` not populated in source file |
| Missing storeys | `IfcBuildingStorey` entities not properly linked |

## Performance and best practices

### Understand refresh times
The query reads IFC files line-by-line to extract metadata from multiple entity types (`IfcProject`, `IfcSite`, `IfcBuildingStorey`, `IfcPostalAddress`). Refresh times depend on:

- **File Size:** Larger files = longer refresh
- **Number of Files:** More files = longer total refresh
- **Machine Specs:** RAM and CPU affect processing speed

### Recommendations

| Factor | Recommendation |
| :--- | :--- |
| **File Size** | Keep individual files under **150-200 MB** for optimal refresh speed |
| **Number of Files** | Start with **15-25 files** per query; add more based on your machine's performance |
| **RAM** | Minimum **16 GB RAM** recommended for multi-file loading |
| **Refresh Location** | For large portfolios, consider scheduled refresh on Power BI Service (cloud) |

### Performance tips
1. **Test incrementally:** Start with 5 files, then add more to gauge performance
2. **Use metadata-only IFC exports:** If available, export IFC files with geometry excluded for faster parsing
3. **Schedule refresh:** For large portfolios, use Power BI Service scheduled refresh during off-hours
4. **Split large portfolios:** If refresh exceeds 30 minutes, consider splitting into multiple reports by region or project phase

> [!NOTE]
> Actual performance varies based on file complexity, machine specifications, and network speed (for SharePoint/network files). Test with your specific files to establish baseline refresh times.

## Technical specifications

### Supported IFC versions
- IFC4 (fully supported)
- IFC2x3 (fully supported)
- IFC2x2 (legacy support)

### Coordinate systems
- WGS84 (standard for web maps)
- Automatic conversion from DMS (Degrees, Minutes, Seconds) to Decimal Degrees

### Extracted entities
| Entity | Data Extracted |
| :--- | :--- |
| `IfcProject` | Name, Number, Description, Phase, Type |
| `IfcSite` | Name, GUID, RefLatitude, RefLongitude, Elevation |
| `IfcBuilding` | Name, GUID, Description |
| `IfcBuildingStorey` | Names (concatenated), Count |
| `IfcPostalAddress` | Town, Region, PostalCode, Country |
| `IfcApplication` | Name, Version |
| `IfcPerson` | Author Name |
| `IfcOrganization` | Organization Name |

## Add files and set up the files parameter in Power BI

### Step 1: Open Power Query Editor
1. Open your Power BI file
2. Go to **Home** → **Transform Data**
3. This opens the Power Query Editor

### Step 2: Create the parameter
1. In Power Query Editor, go to **Home** → **Manage Parameters** → **New Parameter**
2. Configure the parameter as follows:

| Setting | Value |
| :--- | :--- |
| **Name** | `IFC_File_Paths` |
| **Description** | Enter IFC file paths separated by semicolon (;) |
| **Required** | Yes Checked |
| **Type** | Text |
| **Suggested Values** | Any value |
| **Current Value** | *(Your file paths here)* |

3. Click **OK** to create the parameter

### Step 3: Enter your file paths
In the **Current Value** field, enter your IFC file paths separated by semicolons:

```text
C:\BIM\Project_A.ifc; C:\BIM\Project_B.ifc; C:\BIM\Project_C.ifc
```

**Important Rules:**
- Use semicolon (`;`) as separator between files
- Spaces before/after semicolon are OK (will be trimmed automatically)
- Each path must be a complete file path with `.ifc` extension
- Supports local paths, network paths, and URLs

### Step 4: Edit the parameter value
To change the files later:
1. Go to **Home** → **Transform Data** (Power Query Editor)
2. In the left panel, find **Parameters**
3. Click on `IFC_File_Paths`
4. Edit the **Current Value** field
5. Click **Close & Apply**

### Parameter examples

**Local Files:**
```text
C:\Projects\Building_A.ifc; C:\Projects\Building_B.ifc
```

**Network Share:**
```text
\\Server\BIM\Tower.ifc; \\Server\BIM\Hospital.ifc
```

**SharePoint/OneDrive:**
```text
https://company.sharepoint.com/sites/BIM/Documents/Project1.ifc; https://company.sharepoint.com/sites/BIM/Documents/Project2.ifc
```

**Mixed Sources:**
```text
C:\Local\Building.ifc; \\Network\Shared\Tower.ifc; https://sharepoint.com/.../Hospital.ifc
```

### Visual guide

```
┌─────────────────────────────────────────────────────────────────┐
│  Power Query Editor                                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────┐                                            │
│  │ Queries         │    ┌─────────────────────────────────────┐ │
│  │                 │    │ Parameter: IFC_File_Paths           │ │
│  │ Folder Parameters   │    │                                     │ │
│  │   └─ IFC_File.. │◄───│ Current Value:                      │ │
│  │                 │    │ ┌─────────────────────────────────┐ │ │
│  │ Folder Queries      │    │ │ C:\BIM\A.ifc; C:\BIM\B.ifc     │ │ │
│  │   └─ IFC_Map    │    │ └─────────────────────────────────┘ │ │
│  └─────────────────┘    └─────────────────────────────────────┘ │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
