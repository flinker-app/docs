---
uid: ifc-5d-pipeline-overview
title: Automated 5D pipeline in Microsoft Fabric
description: Learn how the automated 5D pipeline in Microsoft Fabric turns IFC models, a bill of quantities, and a Primavera P6 programme in SharePoint into a checked cost, schedule, and model report in Power BI.
keywords: 5D BIM pipeline, automated 5D, IFC cost, bill of quantities, BoQ, Primavera P6, earned value, Microsoft Fabric, Power BI, SharePoint, Uniclass, QA report
canonical_url: https://docs.flinker.app/docs/IFC_5DPipeLine.html
---

# Automated 5D pipeline in Microsoft Fabric

The automated 5D pipeline runs in Microsoft Fabric. It takes three things your project already produces, the IFC models, the bill of quantities (BoQ), and the programme, and turns them into one live picture of cost and progress. You save the files in SharePoint. Fabric checks them against each other, publishes the results to Power BI, and tells you exactly what to fix.

This article explains what the pipeline does and how to read its results.

<iframe title="ifcviewer_5D_pipeline" style="width: 100%; aspect-ratio: 16 / 9;" src="https://app.powerbi.com/view?r=eyJrIjoiMzlhMDc3OTEtZTkwZC00Nzk0LTk2MWItNmMyOGQ3MTcyYjkwIiwidCI6IjQ0YjY0MGYzLTQ5YjAtNDMwNC05Yzk4LWM2MWQwYmMwZGMwMiJ9" frameborder="0" allowFullScreen="true"></iframe>

> [!NOTE]
> The charts and tables in the live report appear first. The 3D model appears after about 35 seconds and finishes loading after about 1 minute.

## Report version, file size, and refresh time

<!-- TODO: The Fabric lakehouse source is being fixed. The scheduled refresh is paused until the fix is done. Update the Power BI Desktop time and the Fabric workspace columns after the fix. -->

3D load time in the live report: the model appears after about 35 seconds and finishes loading after about 1 minute. These times are for a first visit in a browser with an empty cache.

| Input files (exact size) | Power BI Desktop | Pro workspace, manual | Pro workspace, scheduled | Fabric workspace, manual | Fabric workspace, scheduled |
|---|---|---|---|---|---|
| Fabric lakehouse source | TBD | 0.7 min | 6.3 min | - | - |

Scheduled refresh is supported in the Power BI service. The live report refreshes every day at 05:00 UTC.

Manual is the report refreshed on its own. Scheduled is the report's own daily 05:00 UTC run in a separate workspace.

## How the pipeline works

![Diagram showing how Microsoft Fabric processes IFC models, a bill of quantities, and a Primavera P6 schedule from SharePoint, then publishes QA files and a Power BI report.](../_media/5d-pipeline-diagram.png)

The pipeline has three stages:

1. The team saves the models, the cost plan, and the programme in SharePoint.
2. The pipeline runs in Microsoft Fabric. It reads the files, measures the models, matches them to the cost plan and the programme, and checks the results.
3. The reports, the QA reports, and the Power BI dashboard come back to SharePoint.

One classification code links the three inputs. Every BoQ line carries a Uniclass code, and the same code on a model element tells the pipeline which rate prices it. The programme uses the same code to say which activity delivers the work.

## Save the inputs in SharePoint

The team keeps working the way it always does. The only change is where the files are saved. Each input type has its own folder in the project's SharePoint library.

![Screenshot of the SharePoint library with one folder for each pipeline input, such as the IFC models, the BoQ and cost mapping, and the programme.](../_media/5d-pipeline-sharepoint-input-folders.png)

| Input | What to save | Notes |
|---|---|---|
| IFC models | One IFC file for each discipline, such as architecture, structure, facades, and building services | Each element needs a classification code, a storey, and its quantities. |
| Bill of quantities | The current BoQ workbook | Every priced line carries a Uniclass code. To update the cost plan, save the new version in the same folder. |
| Programme | The Primavera P6 export (`.xer`) | Activities carry a cost code, dates, percent complete, and actual cost to date. |

To update the report, save a new or changed file in its folder. You don't need to start anything.

## When the pipeline runs

The pipeline starts by itself. A watcher checks the SharePoint folders every 15 minutes. If a model, the BoQ, or the programme is new or changed, it starts a full run. If nothing has changed, it does nothing.

For a typical project, a full run takes about 20 minutes. Every run is logged, so you can always see what ran and when. On a typical project, the cost, the schedule, and the models are checked against each other and the dashboard is up to date within an hour of saving a file.

## How the pipeline reports a result

Every check gives a QA report and a verdict.

| Verdict | What happens |
|---|---|
| OK | The run carries on. |
| Warning | An email lists what to fix, and the run carries on. |
| Error finding | A data problem, such as elements with no classification, is recorded and emailed, and the run carries on. You get the full list of problems in one go. |
| Hard stop | A fault that would make every number after it wrong, such as a model in the wrong units. A failure email is sent and the run stops, so bad numbers never reach the dashboard. |

## What the pipeline checks

On every run, the pipeline checks the models, the cost plan, and the programme against each other:

- Every model is in the right units and every element sits on a storey.
- Every element has a cost decision: it's priced with a classification code, or excluded on purpose.
- Every classification code is a valid Uniclass code, has a rate in the BoQ, and is priced only once.
- Every priced element has a quantity in the unit of its BoQ line, and nothing is counted twice.
- The BoQ quantity and the model quantity agree within tolerance for each cost code.
- Every activity in the programme carries a cost code, and its dates and progress make sense.
- Every priced element is linked to an activity that delivers it.
- Planned value, earned value, and actual cost add up, from the activity to the whole project.
- The numbers tie from one run to the next, and the report shows what changed since the last run.

Everything that doesn't pass ends up in a QA report and on the action list, with the reason and who fixes it.

## Read a QA report

Each check saves its QA report in SharePoint. For every run there's an HTML report and a CSV file of the gaps that you can open in Excel.

The first line of the report gives the verdict in plain words. Below it are the numbers for the run, such as how many elements came classified from the file, how many the class map priced, and how many were excluded on purpose.

![Screenshot of a QA report for the classification check, with a one-line verdict at the top followed by the run numbers.](../_media/5d-pipeline-qa-report.png)

Further down, the report lists every element type that still needs a decision, with one element ID that you can open in the model, and every check with its severity.

To fix a gap, the modeller fixes the type in the model, or a row is added to the class map. The next run picks up the change automatically.

## Review the results in Power BI

The results come back to SharePoint on one reporting page that the whole team can open, with no special software. The report has five pages.

| Page | What it shows |
|---|---|
| Pulse | Where the project stands today: the budget, the forecast, CPI and SPI, and planned, earned, and actual cost by discipline. It also shows what changed since the last run and the health checks for this run. |
| Cost vs BoQ | The BoQ compared with what the model measures, code by code. Green is within tolerance. Amber and red need a closer look. Select a line to see the elements behind that number in the 3D viewer. |
| Model & 3D | How complete the models are: how many elements are classified, measured, and priced for each discipline. |
| Schedule & EV | The programme, with the activities and blocks that are falling behind. |
| Action list | Every gap as a task, with its owner and reason. |

![Screenshot of the Pulse page showing cost and schedule metrics, a 3D model colored by schedule performance, changes since the last run, and health checks.](../_media/5d-pipeline-pulse-page.png)

## Work through the action list

The action list turns every gap into a task, so the team knows exactly what to fix before the next run.

Across the top, the page counts the elements without a quantity, without an activity, or without a classification, the tasks that aren't actualized, and the codes outside tolerance. Each count links to its QA report. Below, every element with a gap shows its owner, model, IFC class, storey, reason, and the money it affects. Select a row to see where the element is in the 3D viewer.

![Screenshot of the Action list page with gap counts, the list of model elements with a gap, and the 3D viewer.](../_media/5d-pipeline-action-list.png)

The owner tells you who fixes each gap:

| Owner | Typical fix |
|---|---|
| Modeller | Add the missing classification, storey, or quantity in the authoring model and export the IFC file again. |
| Planner | Add or update the activity that schedules the code, or record the actual start and finish. |
| Cost manager | Add the missing rate or code to the BoQ, or review a code outside tolerance. |

Save the corrected file in its SharePoint folder. The next run checks it and updates the dashboard.

## Related content

- [Set up a shared IFC semantic model in Power BI](xref:IFC_SharedSemanticModel)
- [Optimize IFC files to IFCZIP in Microsoft Fabric](xref:IFC_to_IFCZIP_Optimizer)
- [4D construction dashboard](xref:IFC_4DPlanning)
- [Use the 3D IFC Viewer with Power BI](ifc-viewer-usage-for-power-bi.md)
