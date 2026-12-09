---
title: Load complete IFC data with the IFC connector
description: Install the IFC connector for Power BI Desktop to load whole folders of IFC models and complete IFC data, including property sets, quantities, materials, and classifications.
keywords: IFC, Power BI, IFC connector, data extension, custom connector, MEZ, property sets, quantity sets, folder loading, BIM data
canonical_url: https://docs.flinker.app/docs/ifc-viewer-data-extension-for-power-bi.html
---

# Load complete IFC data with the IFC connector

The IFC Viewer sample report loads the geometry and core element fields that the 3D visual needs. Install the IFC connector when you also need IFC data for reporting, such as property sets, quantities, materials, and classifications, or when you want to load every IFC file in a folder.

The IFC connector is a Power BI custom connector, also called a data extension. It's a `.mez` file that you install in Power BI Desktop.

<video controls style="width: 100%; max-width: 720px; border-radius: 6px; margin: 12px 0;">
  <source src="/_media/Pbi_FolderPath_loading.mp4" type="video/mp4">
</video>

## What the connector adds

### Folder and subfolder loading

- Paste a SharePoint or local folder path into `Filepath` to load every `.ifc` file in that folder.
- Set `Subfolders` to `TRUE` to also load `.ifc` files from nested folders.
- Use `Filepath2` and `Filepath3` for additional single IFC files.

Without the connector, `Filepath`, `Filepath2`, and `Filepath3` accept direct IFC file paths only.

### Complete IFC data

Set `Fullproperties` to `TRUE` to load these fields into the `IFC` table when the IFC model contains them:

- Element data includes `Name`, `Description`, `ObjectType`, `PredefinedType`, `Tag`, `LongName`, `Type Name`, `Entity`, `Building Storey`, and `Building Name`.
- Dimension and placement data includes `ObjectPlacement`, `Representation`, `CompositionType`, `InteriorOrExteriorSpace`, `OverallWidth`, and `OverallHeight`.
- Property set data includes `Property Set Name`, `Property Name`, and `Property Value`.
- Quantity data includes `Quantity Set Name`, `Quantity Name`, and `Quantity Value`.
- Material data includes `Material Layer Set Name`, `Material Name`, `Material Layer`, and `Material Thickness`.
- Classification data includes `Classification Name` and `Classification Identification`.

Use this data for tables, slicers, filters, color rules, QA checks, quantity takeoff, cost reports, and schedule joins.

### Shared loading logic for your team

- Report authors select **IFC** in **Get data** instead of maintaining long Power Query code.
- Every report and workstation uses the same IFC loading logic.
- You deploy and update one `.mez` file for all Power BI Desktop users.
- License access is part of the connector sign-in, so reports don't need extra setup steps.

## Prerequisites

- Power BI Desktop.
- The latest IFC connector file (`.mez`).
- An IFC Viewer license key for the connector sign-in. Folder loading also requires Pro features.
- The IFC Viewer sample report from [Microsoft AppSource](https://marketplace.microsoft.com/en-us/product/power-bi-visuals/flinkergmbh1644589155747.ifc-viewer?src=docs&mktcmpid=ifc_power_pi), which includes the `Filepath`, `Subfolders`, and `Fullproperties` parameters.

## Install the connector

1. Copy the `.mez` file to `%USERPROFILE%\Documents\Power BI Desktop\Custom Connectors`. Create the `Custom Connectors` folder if it doesn't exist.
2. In Power BI Desktop, select **File** > **Options and settings** > **Options**.
3. Under **Security**, go to **Data extensions**, and select **(Not recommended) Allow any extension to load without validation or warning**.
4. Confirm the warning, close the **Options** dialog, and restart Power BI Desktop.

> [!NOTE]
> If your organization has extra security policies for custom connectors, follow the prerequisites in [Connector extensibility in Power BI](https://learn.microsoft.com/en-us/power-bi/connect-data/desktop-connector-extensibility#custom-connectors).

## Connect and sign in

1. In Power BI Desktop, select **Home** > **Get data** > **More**.
2. Search for `IFC`, select **IFC**, and then select **Connect**.
3. In the **IFC file connector** dialog, select **Feed Key**, paste your license key into **Account key**, and then select **Connect**.

   ![Screenshot of the IFC file connector sign-in dialog with the Account key box.](/_media/insert-power-bi-ifc-connector-key.png)

4. Enter the IFC file URL, SharePoint folder path, or local folder path that you want to load.
5. If the files are in SharePoint, sign in with your Microsoft 365 work account.
6. Select **Load** to import the data, or select **Transform Data** to edit the query first.

After loading, use the connector columns in visuals, create relationships to master data tables, or create calculated tables.

> [!TIP]
> The connector returns one row for each extracted item. The same `GlobalId` can appear on several rows when an element has several properties, quantities, materials, or classifications. To get one row per element for charts or slicers, group or summarize the data in Power Query or DAX.

## Load folders in the sample report

1. In Power BI Desktop, select **Home** > **Transform data** > **Edit parameters**.
2. Paste a folder path into `Filepath`.
3. Set `Subfolders` to `TRUE` to include nested folders, or keep it `FALSE` to load only the files in that folder.
4. Select **OK**, and then select **Apply changes**.

## Load complete IFC data in the sample report

1. In Power BI Desktop, select **Home** > **Transform data** > **Edit parameters**.
2. Set `Fullproperties` to `TRUE`.
3. Select **OK**, and then select **Apply changes**.

Keep `Fullproperties` set to `FALSE` if the report only needs the 3D viewer data or if the connector isn't installed. Less data means faster refreshes and lighter reports.

## Related content

- [Use the 3D IFC Viewer with Power BI](ifc-viewer-usage-for-power-bi.md)
- [Set up a shared IFC semantic model in Power BI](xref:IFC_SharedSemanticModel)
- [IFC refresh and load times in Power BI](ifc-viewer-optimization-and-load-times-for-power-bi.md)
