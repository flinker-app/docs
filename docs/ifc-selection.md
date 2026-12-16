---
title: Select one or more IFC elements
description: Select individual elements, add or remove objects with Ctrl or Command, and drag a rectangle to select by area in IFC Viewer.
canonical_url: https://docs.flinker.app/docs/ifc-selection.html
---
# Select one or more IFC elements

Click an element in the 3D view to select it. The count at the bottom of the view tells you how many elements are selected. Select that count to inspect [properties](ifc-properties.md) or export the selection.

## Select individual elements

| Action | Windows | Mac |
| --- | --- | --- |
| Replace the current selection | Click an element | Click an element |
| Add another element | Ctrl + click | Command + click |
| Remove one selected element | Ctrl + click it again | Command + click it again |
| Clear the selection and keep filters | Click empty space in the 3D view | Click empty space in the 3D view |

On a touchscreen, tap an element to select it. Press and hold to open the viewer actions.

With one element selected, the properties panel shows the fields for that element. With multiple elements selected, it shows a table so you can compare values. In the table, click a row to highlight its element or hold Ctrl or Command while clicking several rows.

![Screenshot of selected elements highlighted in the model with their identifiers in the table.](/_media/ifc-select-multiple.png)

## Select by area

Hold **Ctrl** on Windows or **Command** on Mac, drag with the left mouse button, then release the mouse button. The direction of the drag controls which elements you add.

| Drag from left to right | Drag from right to left |
| --- | --- |
| ![Screenshot of a solid rectangle for selecting fully enclosed elements.](/_media/ifc-select-inside.png) | ![Screenshot of a dashed rectangle for including elements that cross its edges.](/_media/ifc-select-crossing.png) |
| The solid rectangle selects only elements fully inside it. | The dashed rectangle also selects elements that touch or cross its edge. |

- Hold **Shift** as well as **Ctrl** or **Command** while dragging to remove matching elements.
- Press **Esc** before releasing the mouse button to cancel the drag.
- Area selection reaches through the model and can include elements in several files. Hidden elements and portions removed by section cuts are excluded. Check the count if you only intended to select the front layer.

## Act on the selection

Right-click in the 3D view and choose **Isolate selection** to focus on the selected elements or **Hide selection** to see what's behind them. To show everything again, use the header checkbox in **Files**.

To find other elements with the same class, material, or property value, right-click the value in the properties panel or table and choose **Select all with this value**. See [Filter IFC elements](ifc-filters.md) to save a reusable rule.

A manual selection takes priority over an active IDS check in the table. Click empty space before [exporting the complete check](ifc-excel.md#export-an-ids-check).
