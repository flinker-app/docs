---
title: Review IDS results and create BCF issues
description: Read IDS pass and fail counts, isolate affected IFC elements, and create BCF topics for requirements that need follow-up.
canonical_url: https://docs.flinker.app/docs/ifc-ids-results.html
---
# Review IDS results and create BCF issues

Check a specification to run it. Expand it to see which requirements passed or failed. You can inspect and export a result without creating issues.

## Read the results

In **IDS**, check the box beside the specification you want to run. The viewer shows the applicable elements in the model and table. Expand the specification to review the individual requirements. Requirements with failures expand automatically.

![Screenshot of the IDS panel showing the applicable elements and the Passed and Failed groups for a requirement.](/_media/ids-wall-results.png)

**Items** shows how many elements match the specification. Under each requirement, **Passed** and **Failed** show how many of those elements met or missed the rule. A pass covers only the criteria you defined. A check for a populated field won't verify that its value is correct.

Check **Failed** or **Passed** under a requirement to isolate that group. The table keeps the specification's columns and highlights the values that need attention. Select the element count at the bottom of the view if the table is collapsed.

### Compare several checks

Check the box in the **Name** header to run all specifications. Clear it to uncheck them all. You can sort or filter **Items** to compare specifications. **Total** adds the counts of the specifications shown. An element that matches two specifications can contribute to both counts.

An element can pass one requirement and fail another. If any requirement fails, the element takes the **Failed** color. By default, green indicates a pass and red indicates a failure. Use the counts and result labels if colors have been customized. Empty result groups have no row.

### Return to the full list

Clear the result checkbox, then check the parent specification to show all applicable elements again. If you selected individual objects, click empty space in the 3D view to return to the filtered rows. Clear any table searches and column filters that you no longer need.

To give someone a list of exceptions, check **Failed** and select **Download Excel**. Include `GlobalId` in your [specification](ifc-ids-authoring.md) so each row identifies an element.

## Create BCF issues from the results

**Create BCF topics** is off by default. Turning it on creates topics immediately for checked specifications. To choose the options before creating any topics, clear the specification checkboxes first.

1. Turn on **Create BCF topics** in **IDS**.
2. Keep **Failed requirements** selected for issues that need work. Select **Passed requirements** only if you also want completed topics for passing results.
3. Choose whether to **Include snapshots**. Without images, reviewers can still open the 3D viewpoints.
4. Check the specifications you want to report.
5. Open **Topics** and select a topic to review its elements. Assign the issue or add a comment, then save the [BCF file](ifc-bcf.md) to share it.

![Screenshot of Create BCF topics configured to report failed requirements with snapshots and skip passed requirements.](/_media/ids-topic-options.png)

The viewer creates one topic for each requirement and result group you include. All elements that fail the same requirement appear in one failure topic. Turning off topic creation keeps existing topics and snapshots.

### Check the next revision

Keep the IDS specifications and topics loaded. When you add or unload a model, checked specifications run again. The viewer updates topics it created in the current session and preserves assignments and comments.

Unloading a model leaves its failure topic open. When a replacement model preserves the same `GlobalId` values, the viewer can check those elements again. A passing recheck closes the issue. A later failure reopens it.

## Troubleshoot a check

| What you see | What to check |
| --- | --- |
| The specification has no matches | Expand **Applies to** in the editor. Verify the class, values, and source file. A condition on a missing field can exclude the very elements you want to find. |
| A model was skipped | Compare its IFC schema with **Advanced** > **IFC version**. A skipped model didn't contribute any results. |
| A failure appears under **Occurrence** | Check whether the specification requires elements that are missing or prohibits elements that exist. A missing element has no geometry to select. |
| A value is blank for every element | Check the exact property set and field name in [element properties](ifc-properties.md). Different exports can use different quantity sets. |
| The table has fewer elements than expected | Clear manual selections, searches, and column filters. Check whether a single result group is active. |
| No topics appear | Turn on **Create BCF topics** and enable the desired group. Check that the requirement has results in that group. |
