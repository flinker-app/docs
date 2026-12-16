---
title: View and export IFC properties
description: Inspect IFC records and relationships, compare elements, choose table columns, and reuse a column set through IDS.
keywords: IFC properties, quantity sets, Excel export, IFC Viewer, IDS, property columns
canonical_url: https://docs.flinker.app/docs/ifc-properties.html
---
# View and export IFC properties

Select the element count at the bottom of the viewer to open the properties panel. Select the count again to collapse it. Drag the top edge to give the table more space.

## Choose the rows

| Current view | What the panel shows |
| --- | --- |
| One element selected | Properties grouped by field and value for that element |
| Several elements selected | One row per selected element |
| Active filter or IDS result with no manual selection | Matching elements, including products without visible geometry |
| No selection or filters | All loaded IFC products |

A [manual selection](ifc-selection.md) takes priority over an active filter. Click empty space to return to the filtered rows. If the panel stays collapsed after you run a check, select the count to reopen it.

## Inspect one element

1. Select an element in the 3D view and open **1 element selected**.
2. Expand a group to review attributes, properties, quantities, or relationships. Use **Search properties** to find a field.
3. Select a parent in the path above the properties to inspect it. Use **Show in model tree** to find the element in **Files**.
4. Follow a linked value to inspect the related IFC record. A material or type without geometry opens without changing the 3D selection.

A label in the panel can come from the long name, tag, or class when an element has no `Name`. The table and export keep the actual `Name` field empty. A value marked **Inherited from type** comes from the associated type.

## Compare elements

Click a row to highlight its geometry. Hold Ctrl on Windows or Command on Mac while clicking to select multiple rows. Right-click a cell to [select, isolate, or hide other elements with the same value](ifc-filters.md#filter-from-a-property-or-the-model-tree).

Search and column filters narrow the table and 3D view together. A filter still applies when you hide its column. Clear the filter before exporting if you want to include those rows again.

## Save a column set

1. Open the table for the group of elements you need.
2. Select **Columns**. The number beside it shows how many columns are visible.
3. Expand a group and check the fields to include. Turn on **Full paths** to distinguish properties with the same name in different sets.
4. Open **IDS** and review the new **Property columns** specification. Use **Edit** to give it a meaningful name.
5. Select **Save IDS**. In the next session, use **Import IDS** and check the saved specification.

![Screenshot of the Columns pane showing IFC attributes, selection boxes, element counts and the Full paths option.](/_media/ids-property-columns.png)

The **Elements** count helps you see how many elements have each field. Changing the checked columns activates a separate specification. Your earlier specifications remain available unchanged. Further edits update the active copy. If you clear every box, the viewer keeps the last nonempty list.

### Check which elements the column set will include

- With one active specification, the copy keeps its **Applies to** conditions.
- With an unfiltered table, the copy uses the IFC classes in the table.
- With a manual selection, search, or combined filter, the copy can list the matching `GlobalId` values.

If new objects must appear on the next revision, [review the filter before sharing](ifc-filters.md#reusing-filters-across-projects).

## Export to Excel

Select **Download Excel** to create an `.xlsx` file. In supported integrations, select **Save to Excel** to send the data to Excel. Check the row and column counts before exporting.

An active specification with requirements sets the initial columns in requirement order. A filter without requirements preserves your column choices. See [Export IDS results to Excel](ifc-excel.md#export-an-ids-check) for column names, units, and matching revisions.
