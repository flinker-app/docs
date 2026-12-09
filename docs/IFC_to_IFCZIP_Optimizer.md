---
uid: IFC_to_IFCZIP_Optimizer
title: Optimize IFC files to IFCZIP in Microsoft Fabric
description: Use a Microsoft Fabric notebook to remove property data from IFC or IFCZIP files and save them as smaller .ifczip archives that load faster in the Power BI IFC Viewer.
keywords: Microsoft Fabric notebook, IFCZIP optimizer, IFC memory Power BI, IfcOpenShell property remove, BIM viewer memory footprint, ifczip vs ifc, Power BI IFC Viewer performance
canonical_url: https://docs.flinker.app/docs/IFC_to_IFCZIP_Optimizer.html
---

# Optimize IFC files to IFCZIP in Microsoft Fabric

Use a Microsoft Fabric notebook to make IFC files smaller before you load them in the Power BI IFC Viewer. The notebook removes data that the 3D viewer never shows, such as property sets, quantities, and classifications, and saves the result as an `.ifczip` archive. The model looks the same in the viewer, and the file is typically 5 to 10 times smaller.

## When to use IFCZIP files

Use `.ifczip` files when the report is driven by geometry, such as 3D navigation, element selection, GUID-based highlighting, or BCF integration. The optimizer keeps materials, styles, and the spatial structure, so these visuals work the same as with the full IFC file.

Keep the full `.ifc` file when the report uses property sets, quantity sets, or classifications in slicers or tables. The optimizer removes these values, so visuals that use them show blanks.

## Explore the sample report

This report loads the LTU A-House building services models after optimization. Use the **Filename** slicer to switch between models.

<iframe title="IFC&IFCZIP_Parser" width="100%" height="540" src="https://app.powerbi.com/view?r=eyJrIjoiOTZmNDg5NzQtNTQxNS00NjQ3LWE2NTItYzg1ZWVmODllOTc4IiwidCI6IjQ0YjY0MGYzLTQ5YjAtNDMwNC05Yzk4LWM2MWQwYmMwZGMwMiJ9" frameborder="0" allowFullScreen="true"></iframe>

| Model | Source IFC size | Optimized `.ifczip` size |
|---|---|---|
| LTU A-House Air | 24.2 MB | 4.36 MB |
| LTU A-House Cooling | 30.8 MB | 5.69 MB |
| LTU A-House Ducting | 7.99 MB | 1.39 MB |
| LTU A-House Heating | 32.6 MB | 6.04 MB |
| LTU A-House K-modell | 30.9 MB | 3.24 MB |
| LTU A-House Plumbing | 69.6 MB | 12.8 MB |
| LTU A-House Redesign | 173.0 MB | 32.3 MB |
| LTU A-House Sanitation | 25.7 MB | 5.10 MB |
| LTU A-House Voids | 24.1 MB | 4.35 MB |

The size drops for two reasons. Removing the property entities removes many lines from the IFC file, and the `.ifczip` archive compresses the rest. Across these models, the files are 5 to 10 times smaller, with no visible difference in the viewer.

## What the optimizer removes and keeps

### Removed

- Property sets and quantity sets attached to products.
- Property values, such as `IfcPropertySingleValue`, `IfcPropertyEnumeratedValue`, and other `IfcProperty` types, and physical quantities under `IfcPhysicalQuantity`.
- Classifications, documents, and libraries: `IfcClassification`, `IfcClassificationReference`, `IfcDocumentInformation`, `IfcDocumentReference`, `IfcLibraryInformation`, and `IfcLibraryReference`.
- The relationships that link these entities to products, such as `IfcRelDefinesByProperties`, `IfcRelAssociatesClassification`, `IfcRelAssociatesDocument`, and `IfcRelAssociatesLibrary`.

### Kept

- Geometry.
- The spatial structure from `IfcSite` down to `IfcSpace`.
- Object identifiers: `GlobalId`, `Name`, and `Tag`.
- Material assignments, appearance styles, and type objects.
- Owner history.
- The IFC schema of the source file: IFC2X3, IFC4, or IFC4X3.

## How the notebook works

The Fabric notebook uses [IfcOpenShell](https://ifcopenshell.org/) to open the IFC or IFCZIP file. It removes the entities in a safe order, so no references point to deleted entities, and saves the result as an `.ifczip` archive.

The notebook has two code cells:

- The first cell installs the optimizer package.
- The second cell calls `optimize_ifc(source, output)` and validates the result.

## Prerequisites

- A Microsoft Fabric workspace on a Fabric capacity or a Fabric trial.
- The `IFC_to_IFCZIP_Optimizer_Notebook.ipynb` notebook.
- The optimizer package, `ifc_optimizer-0.1.0-py3-none-any.whl`.
- The IFC or IFCZIP file that you want to optimize.

## Import the notebook

1. In your Fabric workspace, select **Import** > **Notebook** > **From this computer**.

   ![Screenshot of a Fabric workspace with the Import menu open and From this computer selected.](../_media/Import_a_Notebook1.png)

2. In the **Import status** pane, select **Upload**, and then choose `IFC_to_IFCZIP_Optimizer_Notebook.ipynb`.
3. Check that the notebook appears in the workspace item list.

   ![Screenshot of the Import status pane with numbered markers for Upload, the notebook file, and the imported notebook in the workspace list.](../_media/Import_a_Notebook2.png)

## Upload the files and run the notebook

1. Open the notebook, and in the **Explorer** pane, select **Resources**.
2. Next to **Built-in**, select **...** > **Upload files**.
3. Upload `ifc_optimizer-0.1.0-py3-none-any.whl` and your source `.ifc` or `.ifczip` file, for example `LTU_A-House_Redesign.ifc`.
4. In the second code cell, change the source file name to the name of the file that you uploaded.
5. Select **Run all**.

The notebook installs the dependencies, optimizes the file, and prints an `OptimizationStats` summary and the validation result. The new `.ifczip` file is saved next to the source file in `./builtin/`, with the same name and the `.ifczip` extension.

> [!NOTE]
> In a notebook's built-in resources, each file can be up to 100 MB, and all files together up to 500 MB. For larger source files, store the file in the `Files` folder of a lakehouse, and change the source path in the notebook.

## Add the optimizer to an existing notebook

If you already process IFC files in a Fabric notebook, add the optimizer to it.

1. Upload `ifc_optimizer-0.1.0-py3-none-any.whl` to the notebook resources, and install it once per notebook.
2. Call `optimize_ifc(source, output)` with the path of your source file. The function accepts `.ifc` and `.ifczip` files and writes an `.ifczip` file to the output path.
3. Call `validate_ifczip(output)` to check the archive and confirm that no property entities are left.

## Load the IFCZIP file in Power BI

The Power BI IFC Viewer template accepts `.ifczip` files in the same `Filepath` parameter as `.ifc` files.

1. In Power BI Desktop, select **Home** > **Transform data** > **Edit parameters**.
2. Paste the URL or full path of the `.ifczip` file into `Filepath`, and then select **OK**.
3. Select **Refresh**.

The report extracts the IFC file from the archive and shows the model. You can load `.ifczip` and `.ifc` files in the same report, because both produce the same columns.

## Related content

- [Use the 3D IFC Viewer with Power BI](ifc-viewer-usage-for-power-bi.md)
- [IFC refresh and load times in Power BI](ifc-viewer-optimization-and-load-times-for-power-bi.md)
- [Automated 5D pipeline in Microsoft Fabric](xref:ifc-5d-pipeline-overview)
