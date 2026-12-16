---
title: Check IFC models with IDS in IFC Viewer
description: Use buildingSMART IDS in IFC Viewer to filter your IFC models, check project requirements, and export the results.
keywords: IDS, Information Delivery Specification, buildingSMART, IFC Viewer, validation, IFC quantities, Excel
canonical_url: https://docs.flinker.app/docs/ifc-ids.html
---
# Check IFC models with IDS in IFC Viewer

An Information Delivery Specification (IDS) describes which elements in your IFC models need to carry which information. In IFC Viewer, you can use the same specification to filter the model, check the data, and choose the columns for an Excel export.

## Open the IDS panel

Open your IFC files in **Files** > **Add files**. Select **IDS** (the circled check mark) on the left toolbar.

- Select **Import IDS** to open an existing `.ids` file from your project.
- Select **Add specification** to define a filter or check using the data in your models.
- Select **Edit** beside a specification to review or change its conditions.

A file can contain several specifications. Check the box beside a specification to apply it to the loaded models. Expand its row to inspect the individual requirements and results.

![Screenshot of the IDS panel showing pass and fail counts alongside the corresponding model elements and property values.](/_media/ids-slab-results.png)

## Decide what to filter and what to check

**Applies to** determines which elements enter the table. **Requirements** determines which information the viewer checks on those elements and which columns it initially displays.

If you need to find missing information, put the field under **Requirements**. Using the field as a filter can exclude elements that lack it. Leave **Requirements** empty when you only need a filtered view.

## Choose a workflow

| If you want to | Start here |
| --- | --- |
| Show a group of elements without testing their data | [Filter IFC elements](ifc-filters.md) |
| Define your own checks or change a supplied IDS file | [Create and edit specifications](ifc-ids-authoring.md) |
| Compare results, isolate failures, or assign follow-up work | [Review results and create BCF issues](ifc-ids-results.md) |
| Save a list of columns for the next model revision | [Choose and reuse property columns](ifc-properties.md#save-a-column-set) |
| Export all matching elements or just the failures | [Export IDS results to Excel](ifc-excel.md#export-an-ids-check) |
| Inspect a few elements by hand | [Select elements in the viewer](ifc-selection.md) |

## Reuse a specification

Select **Save IDS** before closing the viewer. The file stores the rules so you can run them on another model. To keep evidence from the current revision, also download the table or save the BCF issues.

For the next revision, open the new model, import the saved IDS file and check the specification again. If both revisions are open, the check can include both. Unload the older revision first when you only need the latest results.

## IDS support

IFC Viewer supports [buildingSMART IDS 1.0](https://github.com/buildingSMART/IDS/releases/tag/v1.0.0). The standard defines how to express applicability and requirements. IFC Viewer maps those requirements to table columns and adds options for colors and model context. See [what travels with an IDS file](ifc-ids-authoring.md#share-a-specification).

For reporting across models, see the [IFC-IDS compliance dashboard](IFC_IDS_Compliance.md).
