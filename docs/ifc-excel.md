---
title: Export IFC data to Excel
description: Use an IDS specification to export IFC quantities, review missing values, and match elements across revisions in Microsoft Excel.
keywords: IFC, Excel, IDS, Microsoft Teams, Excel add-in, IFC Viewer, GlobalId
canonical_url: https://docs.flinker.app/docs/ifc-excel.html
---
# Export IFC data to Excel

Use **Download Excel** in IFC Viewer to save an `.xlsx` file. In the Excel add-in and supported Microsoft Teams workflows, **Save to Excel** sends the data to Excel.

## Export an IDS check

Open your IFC models and [create or import a specification](ifc-ids.md#open-the-ids-panel). Check the specification to export all applicable elements. For an exception list, expand the specification and check **Failed** under the relevant requirement.

Select the element count to open the table. Clear any unwanted manual selection by clicking empty space in the model. Check the row count and any active column filters. Use **Columns** > **Full paths** to preview the export headers, then select **Download Excel** or **Save to Excel**.

![Screenshot of the IFC data table showing the Excel export controls, visible columns, and highlighted missing values.](/_media/ids-excel-table.png)

## Read the exported columns

The complete check and its result groups use the same columns. Missing values appear as blank cells. Keep them distinct from numeric zeros in your calculations.

| Field | How it appears in Excel |
| --- | --- |
| IFC attribute | The IFC attribute name, such as `GlobalId` or `Tag`. Numeric-looking text retains leading zeros. |
| Property or quantity | The set name and field name separated by a period. The viewer preserves the spelling in the model. |
| Supported measure | The value in SI units and a companion column with the suffix `.Unit`. |

## Reuse the export across revisions

IDS defines which elements and information to check. IFC Viewer determines how that information appears in Excel. The following choices make repeat exports easier to compare.

- Use explicit field names and keep the same requirement order. A pattern can match a different set of columns when the model changes.
- For a dimensional property, set its **Data type** under **Advanced** when you need the unit column even if every value is missing.
- Include `GlobalId` and match rows by identifier. Include the source `FileName` when you need to distinguish models. Rows can move when objects change.
- Reference table headers in formulas or Power Query. Older formulas that use `IFC Entity.Tag` or `Property Sets.Pset_WallCommon.IsExternal` need the current names `Tag` and `Pset_WallCommon.IsExternal`.

Editing the visible columns creates a [separate column specification](ifc-properties.md#save-a-column-set). Save it as IDS if you want to reuse those changes.

## Save to Excel in the Excel add-in

In the [IFC Viewer add-in](ifc-viewer-for-microsoft-excel.md), **Save to Excel** inserts the exported worksheet after the active sheet in the current workbook. Each export inserts a worksheet. If your calculations use a dedicated input table, update that table or its query to use the new data.

For linked worksheet selections and model geometry, see [Use IFC Viewer in Excel](excel-ifc-viewer-guide.md). For quantities measured by hand, see [Export manual measurements](ifc-measurements-excel.md).

## Save to Excel in Microsoft Teams

When **Save to Excel** is available in [IFC Viewer for Teams](ifc-viewer-for-teams.md), use it to create an Excel output from the shared model. The same row and column choices apply. Save the IDS file alongside the model so colleagues can repeat the check.

For information about data handling, see [Microsoft App Compliance](https://learn.microsoft.com/en-us/microsoft-365-app-certification/teams/flinker-gmbh-open-ifc-viewer?pivots=general).
