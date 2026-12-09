---
title: IFC refresh and load times in Power BI
description: Learn what happens when Power BI refreshes IFC data, how long a refresh typically takes for small and large projects, and how to keep IFC reports fast with scheduled refresh and smaller models.
keywords: IFC, Power BI, IFC query, refresh, load times, scheduled refresh, performance, semantic model, BIM, ACC comparison
canonical_url: https://docs.flinker.app/docs/ifc-viewer-optimization-and-load-times-for-power-bi.html
---

# IFC refresh and load times in Power BI

Power BI handles IFC models in two phases. During a refresh, Power BI parses the IFC files and turns them into tables. This is the slow part, and it only runs when you refresh. After that, the report works on the prepared tables and responds like any other Power BI report.

## Refresh: Power BI parses the IFC models

A refresh runs when you load the data for the first time, when you select **Refresh**, or when a scheduled refresh runs in Power BI Service. Power BI runs the IFC query, and the IFC service does the heavy processing.

During a refresh, the IFC query:

- Reads every IFC file from the data source.
- Converts the geometry and properties into compact tables that Power BI can load efficiently.

A refresh can take from several minutes to tens of minutes, depending on how many models you load and how large they are. You only need to refresh when the IFC files change.

## Report use: Power BI works with prepared tables

After the refresh, the report uses the prepared tables:

- Opening the report or switching pages doesn't read the IFC files again.
- Filters and slicers respond quickly, because the IFC files aren't parsed on every selection.
- Measures, visuals, and relationships work on the prepared model.

Opening the report never starts a refresh. A refresh only runs when you start it in Power BI Desktop or when a scheduled refresh runs in Power BI Service.

## How long a refresh takes

The IFC query can process many IFC files in one run. In practice, the limits come from Power BI: the size of the semantic model, the workspace capacity, and the memory and CPU of the machine or capacity that runs the refresh.

| Project size | Typical first refresh |
|---|---|
| Small: a few IFC files, less than 1 GB in total | A few minutes to tens of minutes |
| Large: dozens of IFC files, several GB in total | Up to several hours, depending on the size and the Power BI capacity |

## Run refreshes in the background

For the best experience, let Power BI Service do the heavy work outside working hours.

1. Publish your `.pbix` file to Power BI Service.
2. Set up a scheduled refresh, for example every night or early in the morning.
3. During the day, users open reports on data that's already loaded.

To share one refreshed model across several reports, see [Set up a shared IFC semantic model in Power BI](xref:IFC_SharedSemanticModel).

## Make refreshes faster

### Reduce the data you load

- Start with a few models to test the setup and measure the refresh time.
- Split very large projects into several semantic models, for example by phase, building, or discipline.
- Set `Fullproperties` to `FALSE` if the report only needs the 3D viewer data.
- Make IFC files smaller for the 3D viewer by converting them to `.ifczip` in Microsoft Fabric. For details, see [Optimize IFC files to IFCZIP in Microsoft Fabric](xref:IFC_to_IFCZIP_Optimizer).

### Check the environment

- Make sure Power BI has internet access and can reach the data source.
- Make sure the machine that runs the refresh has enough memory and CPU.
- During the first refresh in Power BI Desktop, close other `.pbix` files and heavy browser tabs.

## Why large semantic models stay fast

When you publish a `.pbix` file to Power BI Service, its data model becomes a semantic model. Reports query only the data that their visuals need. For example, a semantic model can hold 20 tables and 50 million IFC rows. A report that shows door counts per floor only gets the rows for its filters, such as project, floor, or phase. The full dataset is never copied into the report.

A shared semantic model also keeps your IFC reports consistent:

- A measure such as *Count of doors* is defined once and gives the same result in every report.
- Row-level security and permissions defined in the model apply to every connected report.
- A new measure or IFC property, such as a fire rating, is available to every connected report at once.
- You can join IFC data with cost, schedule, maintenance, or sensor data in the same model.

## Compared with cloud-only IFC processing

Some platforms, such as Autodesk Construction Cloud, process IFC models entirely in their own cloud. With the IFC query in Power BI:

- Power BI runs in your tenant, so you don't need a separate project setup or a data migration to an external cloud.
- You decide when the refresh runs, for example every night or every week.
- You can split models across several semantic models and scale your Power BI capacity as your projects grow.

## Related content

- [Set up a shared IFC semantic model in Power BI](xref:IFC_SharedSemanticModel)
- [Load complete IFC data with the IFC connector](ifc-viewer-data-extension-for-power-bi.md)
- [Optimize IFC files to IFCZIP in Microsoft Fabric](xref:IFC_to_IFCZIP_Optimizer)
