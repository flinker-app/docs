---
uid: IFC_4DPlanning
title: IFC 4D construction planning dashboard (Power BI)
description: Build an IFC 4D construction planning dashboard in Power BI by linking BIM models with schedule data, tracking progress, delays, and task status over time.
keywords: IFC 4D planning, 4D construction dashboard, Power BI 4D, BIM schedule dashboard, construction progress tracking, IFC timeline, digital twin construction
canonical_url: https://docs.flinker.app/docs/IFC_4DPlanning.html
---

# 4D construction dashboard

<iframe title="ifcviewer_4D" style="width: 100%; aspect-ratio: 16 / 9;" src="https://app.powerbi.com/view?r=eyJrIjoiYTNkZDMzZmYtOTZjMi00YzMzLWEwNDItNjAxY2RlYzg3NTZlIiwidCI6IjQ0YjY0MGYzLTQ5YjAtNDMwNC05Yzk4LWM2MWQwYmMwZGMwMiJ9" frameborder="0" allowFullScreen="true"></iframe>

> [!NOTE]
> The charts and tables in the live report appear first. The 3D model appears after about 20 seconds and finishes loading after about 30 seconds.

## Report version, file size, and refresh time

The live report is 4D v2.1.0, built on SharedIFC v2.0.0 with IFC Viewer 3.5.2.39. It uses sample models from sixty5.

3D load time in the live report: the model appears after about 20 seconds and finishes loading after about 30 seconds. These times are for a first visit in a browser with an empty cache.

| Input files (exact size) | Power BI Desktop | Pro workspace, manual | Pro workspace, scheduled | Fabric workspace, manual | Fabric workspace, scheduled |
|---|---|---|---|---|---|
| 1 IFC file, 32,993,251 bytes, and 1 schedule `.xlsx` file, 231,386 bytes | 1.0 min | 0.6 min | 14 min | 0.7 min | 5.6-5.9 min |

Scheduled refresh is supported in the Power BI service. The live report refreshes every day at 05:00 UTC.

Power BI Desktop is a full refresh in Power BI Desktop on a laptop with an Intel Core i7 processor (20 cores) and 64 GB of RAM. Pro workspace is the demo workspace in the Power BI service on a Pro license, which uses shared capacity. Fabric workspace is the same workspace moved to a Fabric capacity, which gives it dedicated resources. Manual is one report refreshed on its own. Scheduled is the daily 05:00 UTC run, where all eight demo reports refresh at the same time and share resources, so each report takes longer.

## Overview
The **4D Construction Dashboard** serves as a specialized **Digital Twin**, integrating Building Information Modeling (IFC Data) with Construction Scheduling and Management. By linking the physical model (**ifc**) directly to the project schedule, it provides stakeholders with a "time-machine" view of the project's progress.

This tool is essential for **Project Managers**, **Planners**, and **Site Engineers** to validate schedules, track delays, and visualize the sequence of work before execution.

---

## Input data requirements

To ensure the dashboard functions correctly, the input data **MUST** follow a strict structure. The Power BI model relies on a specific Excel template linked via parameters.

### 1. Download the template
Start by downloading the standard Excel template. **Do not rename the sheets inside this workbook.**

[Download 4D Planning Template](../_media/4D_Planning_Template.xlsx)

---

### 2. Sheet: Task_Table
This is the primary dataset driving the Gantt chart and 4D simulation.
> [!IMPORTANT]
> The sheet name must remain exactly **Task_Table**.

| Attribute name | Data type | Description and usage |
| :--- | :--- | :--- |
| **ActivityID** | Text / Number | **Primary Key.** A unique identifier for each task. This ID is often used to link with the BIM Model (e.g., matching the **Mark** or **Tag** parameter in Revit). |
| **TaskName** | Text | A descriptive name for the activity (e.g., "Pouring L2 Slab"). Appears in the Gantt Chart. |
| **WBS** | Text | **Work Breakdown Structure.** Used to group tasks hierarchically (e.g., "First Floor > Structure"). |
| **Status** | Text | **Crucial for Coloring.** Valid values are: **Completed**, **In Progress**, **Not Started**. This field directly controls the 3D visualization colors. |
| **PercentageComplete** | Decimal | Represents progress (0.0 to 1.0). Used for earned value calculations. |
| **PlannedStart** | Date | The scheduled start date. **Must be a valid Date format.** |
| **PlannedFinish** | Date | The scheduled finish date. **Must be a valid Date format.** |
| **ActualStart** | Date | (Optional) Real-world start date for comparison logic. |
| **ActualFinish** | Date | (Optional) Real-world finish date. |
| **OriginalDuration** | Number | The planned duration in days. |

The screenshot below shows a correctly populated **Task_Table**.

![Task Table Example](../_media/task-table-screenshot.png)

---

### 3. Sheet: ResourceToTask
This sheet handles the resource allocation logic by linking specific resources to project activities.
> [!IMPORTANT]
> The sheet name must remain exactly **ResourceToTask**.

| Attribute name | Data type | Description and usage |
| :--- | :--- | :--- |
| **ResourceGUID** | Text | Unique ID for the resource (Labor, Material, Equipment). |
| **ActivityID** | Text | **Foreign Key.** This **MUST match** an **ActivityID** from the **Task_Table**. It creates the relationship between the resource and the schedule task. |

The screenshot below shows resources linked to schedule activities in **ResourceToTask**.

![Resource Table Example](../_media/resource-table-screenshot.png)

---

## Set up and configure the dashboard

### Link your data
The dashboard is designed to be dynamic. You don't need to edit the Power BI file structure; simply update the connection parameter.

1.  Open the Power BI Report (**.pbix**).
2.  Go to **Home** > **Transform Data** > **Edit Parameters**.
3.  Locate the parameter named **4D_Planning_Template**.
4.  Paste the full file path of your local Excel file.
    * *Example:* `C:\Users\Name\Projects\4D_Schedule.xlsx`
5.  Click **OK** and then **Apply Changes**.

### Update progress
As the project moves forward, you only need to update the Excel file:
1.  Open your linked Excel Workbook.
2.  Update the **Status** column (e.g., change specific tasks from "In Progress" to "Completed").
3.  Update **PercentageComplete** and **Actual** dates if necessary.
4.  **Save** the Excel file.
5.  In Power BI (or the Web Viewer), click the **Refresh** button. The Dashboard, Gantt Chart, and 3D Coloring will update instantly.

---

## Technical logic: status and coloring

The dashboard utilizes a **DAX Logic Matrix** to assign statuses dynamically based on the comparison between the **Timeline Date** (selected by the user) and the **Task Dates**.

| Visual Status | Color Code | Logic Condition |
| :--- | :--- | :--- |
| **Completed** | **Green** | Work that has been fully finished historically (**Task Finish Date < Selected Date**). |
| **In Progress** | **Yellow** | Work currently active on site (**Selected Date** is between **Start** and **Finish**). |
| **Not Started** | **Red / Transparent** | Future scope. Often rendered with high transparency to focus on active work. |
| **Delayed** | **Orange** | Tasks where **Planned Finish < Today** but **% Complete < 100%**. |
