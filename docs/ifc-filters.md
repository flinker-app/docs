---
title: Filter IFC elements with IDS
description: Filter a model by class, property, material, or storey. Save the conditions as an IDS file and reuse them on the next IFC revision.
keywords: IFC model queries, property sets, filters, IDS, IFC Viewer
canonical_url: https://docs.flinker.app/docs/ifc-filters.html
---
# Filter IFC elements with IDS

Use **Applies to** in the **IDS** panel to show a group of elements. Leave **Requirements** empty if you only want to filter. Add requirements when you also want to [check the data](ifc-ids.md) or choose export columns.

## Define a filter

In **IDS** > **Add specification**, enter a name for your filter. Select **+** beside **Applies to** to add a condition. Choose a color or select **None** to keep the original model colors. Select **Back** and check the box beside the filter to apply it.

| Filter by | Condition to use |
| --- | --- |
| IFC class | Choose **Entity** and select one or more classes from your model. |
| Attribute | Choose **Attribute** and select the field and accepted values. |
| Property or quantity | Choose **Property**, then select the set, field, and values. |
| Source file | Choose **Property** > **Flinker_Context** > **FileName** and select the file. |
| Named location | Choose **Property** > **Flinker_Context** and select **Site**, **Building**, or **BuildingStorey**. |
| Parent relationship | Choose **Part of** and specify the parent class and relationship. |

[Model context fields](ifc-ids-authoring.md#share-a-specification) depend on the viewer. For the other available conditions, see [Choose a condition type](ifc-ids-authoring.md#choose-a-condition-type).

## Combine filters

Add conditions to one specification when each element must meet all of them. Check several specifications to show their matching groups together. You can give each group a different color and clear its checkbox to remove it from the view.

![Screenshot of two active filters showing separate element counts and colors in the same model.](/_media/ids-combined-filters.png)

## Filter from a property or the model tree

Right-click a value in an element's properties or in a table cell. Use the command that matches your task.

| Command | Result |
| --- | --- |
| **Select all with this value** | Select matching elements and keep the rest of the model visible. |
| **Isolate all with this value** | Show only matching elements. |
| **Hide all with this value** | Keep the other elements visible. |

![Screenshot of the property menu for selecting, isolating, or hiding elements with the same IFC class.](/_media/ifc-property-actions.png)

These commands compare the same field and value across visible IFC elements. Local record IDs and links to specific records stay within their source file.

When you change visibility in **Files**, the viewer creates a filter that describes the elements still visible. It can use the class, source file, storey, or type when that reproduces the view. For an exact subset, it can list the matching `GlobalId` values instead. A new visibility filter replaces the active checks. You can check your previous specifications again in **IDS**.

## Refine or clear the view

- Search the data table or use a column filter to narrow the table and model together. Hiding a filtered column leaves its filter active.
- Clear a search to release it. The last nonempty result stays available in **IDS** as a list of matching identifiers.
- Click empty space to clear a [manual selection](ifc-selection.md) while keeping filters.
- Clear the specification checkboxes or use **Reset filters** to remove active filters. Use the header checkbox in **Files** to show everything again.

## Reusing filters across projects

Select **Save IDS**. Open the next model, select **Import IDS**, then check the saved specification.

Before sharing, select **Edit** and inspect **Applies to**. A class or property condition can include new matching elements on the next revision. A list of `GlobalId` values targets the recorded objects. It won't automatically include new objects. For a reusable search, replace that list with the conditions you want to run again.

Use a [BCF viewpoint](bcf-viewpoints.md) when you need to share a camera angle and the visibility of particular objects with an issue.
