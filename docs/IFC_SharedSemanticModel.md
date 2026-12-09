---
uid: IFC_SharedSemanticModel
title: Set up a shared IFC semantic model in Power BI
description: Publish one IFC semantic model to Power BI Service, refresh it from SharePoint on a schedule, and let several teams build their own reports on the same IFC data.
keywords: Power BI semantic model, IFC semantic model, SharePoint IFC, automate IFC parsing, cloud refresh Power BI, Power BI parameters, multi-team reports, Take over, scheduled refresh, web modeling, Microsoft Fabric
canonical_url: https://docs.flinker.app/docs/IFC_SharedSemanticModel.html
---

# Set up a shared IFC semantic model in Power BI

A shared IFC semantic model reads IFC models from SharePoint, parses them in Power BI Service on a schedule, and gives the same IFC data to many reports. You set it up once. After that, the model refreshes by itself, and each team builds its own report on top of it.

Use a shared semantic model when:

- Several teams need reports on the same IFC models, such as model quality, quantities, progress, cost, and carbon.
- You want IFC models to refresh in the cloud without opening Power BI Desktop.
- You want measures and KPIs defined once, so they give the same result in every report.

When someone replaces an IFC file in SharePoint, the next scheduled refresh picks up the new version. If `Filepath` points to a folder, new IFC files in that folder are included too. You don't need to rebuild the reports.

## Choose an approach

This article covers the shared semantic model. Use the related articles for other scenarios.

| Goal | Article | Runs in |
|---|---|---|
| Refresh IFC models from SharePoint and share them across reports | This article | Power BI Service |
| Load property sets, quantities, materials, and classifications, or load whole folders | [Load complete IFC data with the IFC connector](ifc-viewer-data-extension-for-power-bi.md) | Power BI Desktop |
| Understand refresh times and keep reports fast | [IFC refresh and load times in Power BI](ifc-viewer-optimization-and-load-times-for-power-bi.md) | Power BI Desktop and Power BI Service |
| Make IFC files smaller so the 3D viewer loads faster | [Optimize IFC files to IFCZIP in Microsoft Fabric](xref:IFC_to_IFCZIP_Optimizer) | Microsoft Fabric notebook |
| Check IFC models against cost and schedule automatically | [Automated 5D pipeline in Microsoft Fabric](xref:ifc-5d-pipeline-overview) | Microsoft Fabric pipeline |

The shared semantic model doesn't need a Microsoft Fabric capacity. A Power BI Pro license is enough. You need a Fabric capacity only for the notebook and pipeline scenarios.

## Prerequisites

| Requirement | Details |
|---|---|
| Power BI license | Power BI Pro, Premium Per User (PPU), or a Premium or Fabric capacity. You need it to publish and use the semantic model. |
| Power BI workspace | A workspace in your tenant where you can publish content. |
| IFC models in SharePoint | A direct link to each `.ifc` file, or a folder path if you use the IFC connector. |
| IFC `.pbix` template | The Flinker IFC template from [IFC Viewer on Microsoft AppSource](https://marketplace.microsoft.com/en-us/product/power-bi-visuals/flinkergmbh1644589155747.ifc-viewer?src=docs&mktcmpid=ifc_power_pi). |
| Power BI Desktop | Needed once, to publish the template. |

## Publish the semantic model

You publish the template once. After that, you maintain the model in Power BI Service.

1. Download the IFC `.pbix` template from [Microsoft AppSource](https://marketplace.microsoft.com/en-us/product/power-bi-visuals/flinkergmbh1644589155747.ifc-viewer?src=docs&mktcmpid=ifc_power_pi).
2. Open the template in Power BI Desktop.
3. Select **Home** > **Transform data** > **Edit parameters**.
4. Paste your SharePoint IFC file links into `Filepath`, `Filepath2`, and `Filepath3`.
5. Select **Home** > **Publish**, choose your workspace, and then select **Select**.

The semantic model and a starter report appear in your workspace.

## Take over the semantic model

Power BI refreshes a semantic model with its owner's credentials. If another person published the model, take it over so that you can edit it and refreshes run under your account. Skip this section if you published the model yourself.

1. Go to **Workspaces**, and open your workspace.
2. Next to the semantic model, select **More options** (**...**) > **Settings**.
3. At the top of the settings page, select **Take over**.

   ![Screenshot of the semantic model settings page with the Take over button.](../_media/IFCScemanticmodelGuide1.png)

After you take over, sign in to the SharePoint data source again. For details, see [Set the data source credentials](#set-the-data-source-credentials).

## Change the IFC file paths

Edit the `Filepath` parameters in the browser when the model needs to read other IFC files.

1. Open the semantic model, and on the **Overview** page, select **Open**. The web modeling editor opens in the browser.

   ![Screenshot of the semantic model Overview page with the Open button highlighted.](../_media/IFCScemanticmodelGuide2.png)

2. In the upper-right corner, switch from **Viewing** to **Editing**, and then select **Transform data**. Power Query opens.

   ![Screenshot of the web modeling editor with the Editing mode and the Transform data button highlighted.](../_media/IFCScemanticmodelGuide3.png)

3. In the **Queries** pane, select `Filepath`, and paste the new link into **Current value**. Repeat this step for `Filepath2` and `Filepath3`.

   ![Screenshot of Power Query with the Filepath parameters and the Current value box highlighted.](../_media/IFCScemanticmodelGuide4.png)

4. Select **Save** to return to the modeling page.
5. Select **File** > **Save to version history**.

   ![Screenshot of the File menu in the web modeling editor with Save to version history highlighted.](../_media/IFCScemanticmodelGuide5.png)

Use a direct link to each `.ifc` file, not a sharing link. Before you save, open each link in the browser with the account that owns the model, to make sure the link works. To load all IFC files in a folder, paste a folder path into `Filepath`. Folder loading requires the [IFC connector](ifc-viewer-data-extension-for-power-bi.md) and Pro features.

Parameter changes apply at the next refresh. To apply them now, select **Refresh** > **Refresh now** on the semantic model page.

## Set the data source credentials

Set the credentials the first time the model refreshes under your account, for example after you take over the model.

1. On the semantic model page, open **Settings**, and expand **Data source credentials**.
2. Next to **SharePoint**, select **Edit credentials**.
3. Set **Authentication method** to `OAuth2`.
4. Set **Privacy level setting for this data source** to `Organizational`.
5. Select **Sign in**, and sign in with an account that can read the IFC files in SharePoint.

   ![Screenshot of the data source credentials dialog with OAuth2 authentication and the Organizational privacy level.](../_media/IFCScemanticmodelGuide7.png)

## Schedule the refresh

1. On the semantic model page, select **Refresh** > **Schedule refresh**.

   ![Screenshot of the Refresh menu on the semantic model page with Schedule refresh highlighted.](../_media/IFCScemanticmodelGuide6.png)

2. In the **Refresh** section, select your **Time zone**.
3. Turn on **Configure a refresh schedule**.
4. Set **Refresh frequency**. Daily is usually enough for IFC models.
5. Under **Time**, add one or more refresh times, for example shortly after your team usually uploads new IFC files.
6. Under **Send refresh failure and critical warning notifications to**, keep **Semantic model owner** selected, and add other contacts if needed.
7. Select **Apply**.

   ![Screenshot of the Refresh settings with a daily schedule, two refresh times, and failure notifications turned on.](../_media/IFCScemanticmodelGuide8.png)

Power BI Service now parses your IFC files on this schedule. You don't need Power BI Desktop for routine refreshes.

## Build reports for each team

Each team builds a thin report, which is a report with visuals only that connects to the shared semantic model. Anyone with **Build** permission on the semantic model can create one. When the semantic model refreshes, every connected report shows the new data.

### Create a report in Power BI Service

1. In your workspace, select **New item** > **Report**.
2. Select **Pick a published semantic model**.
3. Select your IFC semantic model, and then select **Create**.

### Create a report in Power BI Desktop

1. Select **Home** > **Get data** > **Power BI semantic models**.
2. Select your IFC semantic model, and then select **Connect**.
3. Build your visuals, and then select **Publish** to publish the report to a workspace.

## Things to know

- All reports show the data from the last refresh. If different audiences need to see different data, use row-level security (RLS).
- Take over doesn't create a copy. You become the owner of the same semantic model. To get an independent model, publish the `.pbix` template again with a different name.
- Credentials follow the owner. After a take over, the new owner must sign in to the SharePoint data source again.

## Troubleshoot

| Problem | Likely cause | Solution |
|---|---|---|
| The **Take over** button is missing or unavailable. | You don't have enough permissions on the model or workspace. | Ask the workspace admin for the Member or Contributor role on the workspace and Build permission on the semantic model. |
| The **Open** button is missing on the semantic model page. | Web modeling isn't allowed for the model, or your license doesn't include it. | Check that you have a Pro, PPU, or Premium license and that the workspace allows web modeling. |
| Refresh fails with a credentials error after a take over. | The SharePoint data source still uses the previous owner's credentials. | Edit the data source credentials and sign in again with `OAuth2` and the `Organizational` privacy level. |
| Refresh fails with a 404 or file not found error. | A `Filepath` parameter points to a file that doesn't exist or that the owner can't read. | Open the link in the browser as the model owner. If it fails there, the path is wrong or the owner doesn't have access. |
| A warning says that you can't schedule refresh for this semantic model. | The data source path is dynamic, so Power BI Service can't check it for scheduled refresh. | In Power Query, make sure the sources use the `SharePoint.Files` connector, or `Web.Contents(baseUrl, [RelativePath = ...])` with a static base URL. |
| A new thin report shows no data. | The report connects to the wrong model, or the model hasn't refreshed since you changed the parameters. | Check the report's data source settings, and then select **Refresh now** on the model. |
| Scheduled refresh is much slower than refresh in Power BI Desktop. | Power BI Service reads the IFC files over the network instead of from a local disk. | This is expected. Load fewer files, split very large IFC models, or schedule refresh outside working hours. |
| Visuals break after a parameter change. | The new IFC files have a different structure, such as missing property sets or other classifications. | Check that the new IFC files match the structure the model expects. |

## Related content

- [Load complete IFC data with the IFC connector](ifc-viewer-data-extension-for-power-bi.md)
- [IFC refresh and load times in Power BI](ifc-viewer-optimization-and-load-times-for-power-bi.md)
- [IFC multi-file loading and coloring sample](xref:ifc-multi-file-loading-coloring-sample)
- [Optimize IFC files to IFCZIP in Microsoft Fabric](xref:IFC_to_IFCZIP_Optimizer)
- [Automated 5D pipeline in Microsoft Fabric](xref:ifc-5d-pipeline-overview)
