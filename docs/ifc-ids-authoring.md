---
title: Create and edit IDS specifications
description: Build an IDS filter and add IFC attributes, quantities and value restrictions. Save the rules for reuse on other models.
canonical_url: https://docs.flinker.app/docs/ifc-ids-authoring.html
---
# Create and edit IDS specifications

Open your IFC files before you start. The editor uses them to suggest classes, property sets, and values. You can also enter information that your project requires but the current model doesn't contain.

## Create or edit a specification

In **IDS**, select **Add specification** and enter a name that describes the check. To update a specification, select **Edit** (the pencil) beside its name. If the specification is in a file, use **Import IDS** first.

![Screenshot of the IDS editor showing where to define the scope, add requirements, and set result colors.](/_media/ids-slab-editor.png)

### Define the scope

Select **+** beside **Applies to**. Choose the type of condition, then select the fields and values that identify the elements you need. Elements must meet all the conditions in this section. When you allow several values for one field, any of those values can match.

For a [filter without checks](ifc-filters.md), leave **Requirements** empty. Use **Color** to distinguish matching elements in the model.

### Define the required information

Select **+** beside **Requirements** for each field you want to check. For properties and quantities, select the set first and then the field. Check the spelling in [element properties](ifc-properties.md) if different models use different names.

Leave **Any value** selected when you only need to check that a required field is present. To limit accepted values, open the value list and select a value or type one and select **Add value**. Use **Passed** and **Failed** to set the result colors.

### Choose a condition type

IDS calls each kind of condition a *facet*. Where you add a facet changes its purpose. A material under **Applies to** limits the check to elements with that material. The same material under **Requirements** tests the assignment on every applicable element.

| Condition | Information to select |
| --- | --- |
| **Entity** | IFC class and, if needed, predefined type |
| **Attribute** | A field on the IFC record, such as `GlobalId`, `Name`, or `Tag` |
| **Property** | Property set or quantity set and the field within it |
| **Classification** | Classification system and reference |
| **Material** | Material name or category |
| **Part of** | Parent object and, if needed, the relationship to it |

## Apply a specification

Select **Back** to return to the list. Check the box beside your specification, then expand it to [review the results](ifc-ids-results.md). Editing a specification clears its earlier results. Run the check again after making changes.

## Set advanced requirements

Turn on **Advanced** to see additional settings. Expand a row to edit it. Use the information icon for help with a field.

| Setting | What to decide |
| --- | --- |
| **IFC version** | Which model schemas the specification applies to. Check the schema of each file in a combined model. |
| **Occurrence** in the applicability details | Whether at least one match is required, zero matches are allowed, or no matches are permitted. |
| **Requirement** on a field | Whether the field is required, optional, or prohibited. Available choices depend on the facet. |
| **Match** on a value | Whether to use exact values, a pattern, a numeric range, or a text length. |
| **Details** | Where relevant, supply an identifier, instructions, a data type, or a reference URI. |
| **IDS file** | Set the information shared by the specifications in the file, such as the document title. |

![Screenshot of the advanced property requirement showing Required, the BaseQuantities set, and the GrossVolume field.](/_media/ids-advanced-requirement.png)

### Decide how to handle missing values

| Requirement | How the viewer evaluates it |
| --- | --- |
| **Required** | The field must be present and meet any value restrictions. |
| **Optional** | The field may be absent. A supplied value must meet any restrictions. |
| **Prohibited** | A matching field or value fails the check. If you prohibit a specific value, a missing field still passes this rule. |

**Occurrence** applies to the group of elements. It can flag a model that contains no applicable elements. A required field only checks the elements that the viewer found.

### Restrict accepted values

Expand the field and its **Value** row. Under **Match**, choose **Exact values** for a list of allowed entries, **Pattern** for a text format, **Range** for numeric bounds, or **Length** for the number of characters. Set **Minimum** and **Maximum** as needed. To reject empty text, require the field and set its minimum length to `1`.

## Share a specification

**Save IDS** writes all specifications in the panel to one file, including unchecked ones. Review the list before sharing. Remove unwanted entries with **Edit** > **Delete Specification**. Keep a copy of the original file before deleting a specification.

For use in other IDS tools, prefer standard facets and names from the IFC model. The viewer can also save these Flinker conventions.

- The virtual property set `Flinker_Context` describes information such as the source file or a named storey. The viewer resolves it without changing the IFC file.
- Result colors are viewer settings. Another IDS editor might discard them.
- [Column choices](ifc-properties.md#save-a-column-set) can include display-only fields, such as the local record number `ExpressId`. Use `GlobalId` to match elements across revisions.

See the [buildingSMART IDS user manual](https://github.com/buildingSMART/IDS/blob/development/Documentation/UserManual/README.md) for the standard facets and restrictions.
