---
title: Open IFC Viewer for Windows
description: Review large local IFC models, BCF issues, IDS checks, drawings, and point clouds in the Open IFC Viewer desktop app for Windows, and connect AI apps to your models.
keywords: Open IFC Viewer, Windows, desktop app, IFC viewer, local IFC files, BCF, IDS, point cloud, Microsoft Store
canonical_url: https://docs.flinker.app/docs/open-ifc-viewer-for-windows.html
---

# Open IFC Viewer for Windows

Open IFC Viewer for Windows is the desktop app for reviewing and coordinating building and infrastructure models from local files. Use it for large IFC models, multi-file projects, and files that must stay on your device.

The app is free and needs no account. Your files are processed on your device and are not uploaded.

> [!div class="nextstepaction"]
> [Get Open IFC Viewer from the Microsoft Store](https://apps.microsoft.com/detail/9NDXQRVVRQ0J)

![Screenshot of the Open IFC Viewer for Windows home page with the Open IFC file button and the Connect AI app menu in the title bar](/_media/open-ifc-viewer-windows-home.png)

## What you can do

| Task | What the app supports |
|---|---|
| Review large models | Open IFC and IFCZIP files, combine disciplines in a federated view, and navigate model and storey hierarchies. |
| Inspect model data | View dimensions, IFC attributes, property sets, quantities, and classification references. |
| Focus the review | Use visibility controls, sections, floor plans, and measurements. |
| Place models on a map | Review georeferenced models on street and satellite maps, together with surrounding city models. |
| Review infrastructure | Explore IFC4.3 alignments with station and chainage navigation, markers, and cross-sections. |
| Coordinate BCF issues | Review BCF topics, viewpoints, status, priorities, document references, and comments beside the model. |
| Validate with IDS | Run IDS requirements, inspect pass and fail results, and go to the affected components. |
| Add drawings and surveys | Work with PDF, DXF, and DWG drawings and with LAS, LAZ, PLY, and XYZ point clouds beside your IFC models. |
| Work with AI apps | Let an AI app, such as Claude Desktop or ChatGPT Desktop, open, analyze, and review your models from a chat. |

## Supported file types

Open IFC Viewer registers as an **Open with** app for these file types. You can also set it as the default app for a file type in Windows.

| File type | Use |
|---|---|
| `.ifc`, `.ifczip` | IFC models |
| `.bcf`, `.bcfzip` | BCF issues and viewpoints |
| `.ids` | IDS validation files |
| `.pdf`, `.dxf`, `.dwg` | Plans and drawings |
| `.las`, `.laz`, `.ply`, `.xyz` | Point clouds |

## Open your files

Use any of these ways to open files:

- Select **Open IFC file** on the home page, or use the **Open** menu to choose files or a project folder.
- Drag files into the app window.
- Right-click a file in File Explorer and select **Open with** > **Open IFC Viewer**.
- Reopen a model from the **Recent** menu.
- Try a built-in example from the **Examples** tab on the home page.

## Pick up where you left off

The app saves each project automatically. A project keeps the file references, the current view, and a preview image.

Reopen a project from **My projects** on the home page to restore its saved view. Your original files stay on your computer and must remain at their saved locations.

## Work with AI apps

Open IFC Viewer includes [IFC MCP](ifc-mcp.md), so you can connect an AI app without installing extra software. The assistant can then open a model in the viewer, answer questions about it, create reports, and set up views.

See [Use Open IFC Viewer for Windows with AI apps](use-open-ifc-viewer-with-ai-apps.md).

## Requirements

- Windows 10 or Windows 11 on a 64-bit (x64) processor.
- An internet connection to load the viewer and to use online examples, maps, and connected services.

## Privacy

Open IFC Viewer opens files from your device and processes them on your device. Model files are not uploaded to Flinker.

Optional connected features, such as Copilot and account sign-in, use online services. For the full data flow, see [Architecture and data protection](ifc-viewer-architecture-and-data-protection.md).

## Choose the right viewer

| Scenario | Recommended path |
|---|---|
| You review large local files or multi-GB IFC datasets on a Windows device. | Use Open IFC Viewer for Windows. |
| Your models are stored in SharePoint document libraries. | Use [IFC Viewer for SharePoint](ifc-viewer-for-sharepoint.md). |
| Your team coordinates in Microsoft Teams channels. | Use [IFC Viewer for Microsoft Teams](ifc-viewer-for-teams.md). |
| You want to open a model quickly without installing an app. | Use the [online IFC Viewer](https://viewer.flinker.app/). |

## Next steps

- [Use Open IFC Viewer for Windows with AI apps](use-open-ifc-viewer-with-ai-apps.md)
- [Deploy Open IFC Viewer for Windows to your organization](deploy-open-ifc-viewer-for-windows.md)
- [Learn about IFC model review](ifc-viewer.md)
