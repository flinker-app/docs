---
uid: ifc-lca-explorer-oekobaudat
title: ÖKOBAUDAT in Power BI for IFC models (Germany)
description: Use ÖKOBAUDAT in Power BI to review IFC embodied carbon by life cycle stage. Explore the German BIM dashboard or open the Swiss KBOB sample.
keywords: ÖKOBAUDAT Datenbank, Oekobaudat, Germany, Gebäudeökobilanz, Power BI, BIM, IFC Viewer, embodied carbon, LCA, EPD, EN 15804, module D
canonical_url: https://docs.flinker.app/docs/IFC_LCAExplorer_OEKOBAUDAT.html
---

# ÖKOBAUDAT in Power BI for IFC models (Germany)

Use **LCA Explorer with ÖKOBAUDAT** to see how much embodied carbon comes from producing building materials and how much comes from their end of life. This interactive Power BI template links the quantities in an IFC model to German reference data.

The [ÖKOBAUDAT database](https://www.oekobaudat.de/anleitungen/datennutzer.html) is Germany’s federal resource for building life cycle assessment (*Gebäudeökobilanz*, LCA). It includes generic construction data and environmental product declarations (EPDs).

<iframe title="ÖKOBAUDAT in Power BI for Germany, interactive IFC embodied carbon dashboard" style="width: 100%; aspect-ratio: 16 / 9; border: 0;" src="https://app.powerbi.com/view?r=eyJrIjoiZDE0OGMzMTctOGI0ZC00NmUzLTk3YmMtYWY3YzY1MmU4MDk3IiwidCI6IjQ0YjY0MGYzLTQ5YjAtNDMwNC05Yzk4LWM2MWQwYmMwZGMwMiJ9" allowfullscreen></iframe>

[Open the ÖKOBAUDAT report in Power BI](https://app.powerbi.com/view?r=eyJrIjoiZDE0OGMzMTctOGI0ZC00NmUzLTk3YmMtYWY3YzY1MmU4MDk3IiwidCI6IjQ0YjY0MGYzLTQ5YjAtNDMwNC05Yzk4LWM2MWQwYmMwZGMwMiJ9)

For Swiss reference data, open the [KBOB Power BI report for IFC models](xref:ifc-lca-explorer).

## Find high-emission elements in the IFC Viewer

In this BIM example, **642 elements account for 62.4% of estimated emissions**. Use the [IFC Viewer for Power BI](ifc-power-bi.md) to locate them in 3D.

1. On **Hotspots**, open **kg CO₂e per element** and select **5 | 1,000+**. The red elements each account for at least one tonne of carbon dioxide equivalent (CO₂e).
2. Compare the component and material charts. Slabs contribute the most by component. Cast concrete C25/30 contributes the most by material.
3. Clear the carbon filter and select **Slab** under **Component**. The slabs contribute 724.2 t CO₂e across all bands. Select a row in **Highest emitting elements** to locate one in 3D.

![Screenshot of the ÖKOBAUDAT Power BI report showing 642 IFC elements in red with a combined impact of 1,864.3 tonnes of CO₂e.](../_media/ifc-lca-oekobaudat-filtered.png)

## Read ÖKOBAUDAT results by life cycle stage

Clear the filters and open **Materials**. The report shows global warming potential (GWP) for the architectural and structural models together.

| Indicator | Sample result | What it covers |
| --- | ---: | --- |
| Production (A1–A3) | 2,536.6 t CO₂e | Raw material supply, transport to the manufacturer, and manufacturing. |
| End of life (C1–C4) | 449.0 t CO₂e | Reported stages of dismantling, transport, waste processing, and disposal. |
| Total GWP | 2,985.6 t CO₂e | Production and the available end-of-life stages. |
| Module D | −373.1 t CO₂e | Potential benefits and loads from reuse, recovery, or recycling beyond the building’s life cycle. |

The report keeps **module D separate** from total GWP. Only 20 of the 28 selected datasets report a value for this module. A blank cell means the value is unavailable.

![Screenshot of the Materials table comparing production and end-of-life emissions and showing module D in a separate column.](../_media/ifc-lca-oekobaudat-materials.png)

## Check the assumptions

On **Coverage**, 93.4% of the 15,446 elements have an estimate for at least one material. Blue marks assumptions, orange flags 410 partially assessed elements, and red identifies 1,015 elements without an estimate. Select a review item and check the affected quantities on **Takeoff**.

![Screenshot of Coverage highlighting assumptions in blue and listing the elements that need review.](../_media/ifc-lca-oekobaudat-coverage.png)

> [!NOTE]
> The sample uses a Dutch building and German reference data with selected European product examples. It covers early design decisions and excludes construction activities, building services, operational energy, and replacements. Open **Method** to review the scope.

[Talk to Flinker about using LCA Explorer with ÖKOBAUDAT](https://outlook.office365.com/book/SupportConsultingonlinemeeting@flinker.app/)

## Sample data and credits

The report uses [ÖKOBAUDAT 2024-III](https://www.oekobaudat.de/service/downloads.html) from Germany’s Federal Ministry for Housing, Urban Development and Building (BMWSB). The selected records follow EN 15804+A2.

The [S1 Open Dataset](https://github.com/buildingsmart-community/Community-Sample-Test-Files/blob/main/IFC%202.3.0.1%20%28IFC%202x3%29/SDK%20-%20S1/README.md) comes from Stam + De Koning Bouw and the original authors via buildingSMART under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The report combines and simplifies the architectural and structural models and adds material classifications, estimates, and colors.
