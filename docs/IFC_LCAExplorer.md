---
uid: ifc-lca-explorer
title: KBOB in Power BI for IFC models (Switzerland)
description: Explore Swiss KBOB data in a Power BI BIM dashboard. Find embodied carbon hotspots in a 3D IFC model or open the ÖKOBAUDAT sample for Germany.
keywords: KBOB Ökobilanzdaten, Switzerland, ecobau, Power BI, IFC Viewer, BIM, embodied carbon, LCA, Umweltbelastungspunkte, UBP
canonical_url: https://docs.flinker.app/docs/IFC_LCAExplorer.html
---

# KBOB in Power BI for IFC models (Switzerland)

Use **LCA Explorer with KBOB** to find embodied carbon hotspots in a 3D building model. This interactive Power BI template links material quantities from an IFC model to Swiss life cycle assessment (LCA) data.

The [KBOB list of construction data (Ökobilanzdaten im Baubereich)](https://www.kbob.admin.ch/de/oekobilanzdaten-im-baubereich) includes market averages for materials sold in Switzerland. BIM teams can use these values to identify which building elements to review first.

<iframe title="KBOB in Power BI for Switzerland, interactive IFC embodied carbon dashboard" style="width: 100%; aspect-ratio: 16 / 9; border: 0;" src="https://app.powerbi.com/view?r=eyJrIjoiMTk4NDEwYjgtMzE1YS00YjNmLWFmMzYtOTRkOTY5NTY5Mjk3IiwidCI6IjQ0YjY0MGYzLTQ5YjAtNDMwNC05Yzk4LWM2MWQwYmMwZGMwMiJ9" allowfullscreen></iframe>

[Open the KBOB report in Power BI](https://app.powerbi.com/view?r=eyJrIjoiMTk4NDEwYjgtMzE1YS00YjNmLWFmMzYtOTRkOTY5NTY5Mjk3IiwidCI6IjQ0YjY0MGYzLTQ5YjAtNDMwNC05Yzk4LWM2MWQwYmMwZGMwMiJ9)

For German reference data, open the [ÖKOBAUDAT Power BI report for IFC models](xref:ifc-lca-explorer-oekobaudat).

## Find embodied carbon hotspots in the IFC Viewer

In this sample, 4.4% of the elements account for **63.3% of the estimated carbon footprint**. On **Hotspots**, the chart and the [IFC Viewer for Power BI](ifc-power-bi.md) use the same colors. Red marks elements with an estimated impact of at least 1,000 kg of carbon dioxide equivalent (CO₂e) each. Gray means no estimate is available.

1. On **Hotspots**, open **kg CO₂e per element** and select **5 | 1,000+**.
2. Compare the two charts. Slabs contribute the most by component, and cast concrete contributes the most by material.
3. Select a row in the **Highest emitting elements** table to locate that element in the model.

![Screenshot of the KBOB Power BI report filtered to 677 red IFC elements with a combined impact of 1,936.6 tonnes of CO₂e.](../_media/ifc-lca-filtered.png)

## Read KBOB emissions and environmental impact points

The filtered view shows 1,936.6 t CO₂e across 677 elements. **Share of GWP** reads 100% because every visible element is in the highest band. Clear the filter to compare that group with the full model.

| Indicator | Sample result | What it tells you |
| --- | ---: | --- |
| Global warming potential (GWP) | 3,059.2 t CO₂e | Estimated greenhouse gas emissions from material production and disposal. |
| At least 1 t CO₂e | 677 of 15,446 | Number of elements in the highest impact band. |
| Share of GWP | 63.3% | Share of estimated emissions from those 677 elements. |
| With an estimate | 93.4% | Share of elements with at least one material assessed, including partially assessed elements. |

The **Impact** card shows environmental impact points (*Umweltbelastungspunkte*, UBP). This Swiss indicator covers several environmental pressures. Use **GWP** for climate impact in tonnes of CO₂e. The dashboard also tracks primary energy and biogenic carbon.

## Compare the materials in the slabs

With the other filters set to **All**, select **Slab** under **Component**. The 70 slabs account for 804.0 t CO₂e, about a quarter of the total. The material chart shows why cast concrete is a good starting point for a design review.

![Screenshot of the 70 slabs isolated in 3D with cast concrete contributing the most to their embodied carbon.](../_media/ifc-lca-slabs.png)

Use **Materials** to compare production and disposal impacts. On **Storeys**, check why the ground level stands out. The model assigns the foundation piles to that level.

## Check the estimate before making a decision

On **Coverage**, colors show which elements need review. Blue marks estimates that rely on assumptions. Red marks the 1,015 elements without an estimate, and orange marks the 410 with only some materials assessed.

Select a review item to locate the affected elements, then use **Takeoff** to inspect their quantities.

![Screenshot of Coverage showing which elements rely on assumptions or have missing material estimates.](../_media/ifc-lca-coverage.png)

> [!NOTE]
> Use this example for early design reviews. It applies Swiss average factors to a Dutch building and excludes building services, construction activities, operational energy, and replacements. Open **Method** to review the scope.

[Talk to Flinker about using LCA Explorer on your project](https://outlook.office365.com/book/SupportConsultingonlinemeeting@flinker.app/)

## Sample data and credits

The [S1 Open Dataset](https://github.com/buildingsmart-community/Community-Sample-Test-Files/blob/main/IFC%202.3.0.1%20%28IFC%202x3%29/SDK%20-%20S1/README.md) comes from Stam + De Koning Bouw and the original authors via buildingSMART under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The report combines and simplifies the architectural and structural models and adds material classifications, estimates, and colors.

Environmental data comes from KBOB, ecobau, and IPB, *Ökobilanzdaten im Baubereich, Baumaterialien*, version 9.0, edition `2009-1-2022-v9.0`, via [lcadata.ch](https://www.lcadata.ch/terms).
