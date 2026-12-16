---
uid: ifc-lca-explorer
title: LCA Explorer for embodied carbon (Power BI)
description: Explore embodied carbon in a 3D IFC model with LCA Explorer for Power BI. Find high-impact elements, compare materials, and check where estimates are missing.
keywords: LCA, life cycle assessment, embodied carbon, IFC, Power BI, global warming potential, CO2e, KBOB
canonical_url: https://docs.flinker.app/docs/IFC_LCAExplorer.html
---

# LCA Explorer for embodied carbon

In this sample, just 4.4% of the building elements account for **63.3% of the estimated carbon footprint**. Use LCA Explorer in Power BI to find those elements in 3D and see which materials contribute most.

<iframe title="LCA Explorer interactive Power BI report for embodied carbon" style="width: 100%; aspect-ratio: 16 / 9; border: 0;" src="https://app.powerbi.com/view?r=eyJrIjoiMTk4NDEwYjgtMzE1YS00YjNmLWFmMzYtOTRkOTY5NTY5Mjk3IiwidCI6IjQ0YjY0MGYzLTQ5YjAtNDMwNC05Yzk4LWM2MWQwYmMwZGMwMiJ9" allowfullscreen></iframe>

[Open the full report in Power BI](https://app.powerbi.com/view?r=eyJrIjoiMTk4NDEwYjgtMzE1YS00YjNmLWFmMzYtOTRkOTY5NTY5Mjk3IiwidCI6IjQ0YjY0MGYzLTQ5YjAtNDMwNC05Yzk4LWM2MWQwYmMwZGMwMiJ9)

## Find carbon hotspots in 3D

The LCA Explorer template connects material quantities from IFC models to life cycle assessment (LCA) data. On **Hotspots**, the bars and the 3D model use the same colors. Red marks elements with an estimated impact of at least 1,000 kg of carbon dioxide equivalent (CO₂e) each. Gray means no estimate is available.

1. On **Hotspots**, open **kg CO₂e per element** and select **5 | 1,000+**.
2. Compare the two charts. Slabs contribute the most by component, and cast concrete contributes the most by material.
3. Select a row in the **Highest emitting elements** table to locate that element in the model.

![Screenshot of Hotspots filtered to 677 red elements with a combined impact of 1,936.6 tonnes of CO₂e.](../_media/ifc-lca-filtered.png)

## Read the key indicators

The filtered view shows 1,936.6 t CO₂e across 677 elements. **Share of GWP** reads 100% because every visible element is in the highest band. Clear the filter to compare that group with the full model.

| Indicator | Sample result | What it tells you |
| --- | ---: | --- |
| Global warming potential (GWP) | 3,059.2 t CO₂e | Estimated greenhouse gas emissions from material production and disposal. |
| At least 1 t CO₂e | 677 of 15,446 | Number of elements in the highest impact band. |
| Share of GWP | 63.3% | Share of estimated emissions from those 677 elements. |
| With an estimate | 93.4% | Share of elements with at least one material assessed, including partially assessed elements. |

The report also tracks environmental impact points (UBP), primary energy, and biogenic carbon separately.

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
