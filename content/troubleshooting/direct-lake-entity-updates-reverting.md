---
uid: direct-lake-entity-updates-reverting
title: Renamed Tables and Columns Revert in Direct Lake Models
author: Morten Lønskov
updated: 2026-12-07
applies_to:
  products:
    - product: Tabular Editor 2
      none: true
    - product: Tabular Editor 3
      editions:
        - edition: Desktop
          none: true
        - edition: Business
          none: true
        - edition: Enterprise
          full: true
---
# Renamed Tables and Columns Revert in Direct Lake Models

A table or column you rename in a Direct Lake semantic model gets the name of its Lakehouse or Warehouse source back when Power BI synchronizes the model schema with the source, unless `Name` is in the object's [Changed Properties](xref:object-properties-common#changed-properties).

## Symptoms

- A table or column renamed in Tabular Editor 3 has its new name in the saved model.
- After a schema refresh of the semantic model in Power BI, the object has the name of the Delta table or column it reads.
- Other renamed tables and columns in the same model keep their names. Those objects have `Name` in **Changed Properties**.

## Cause

Power BI matches each Direct Lake table and column to its source through `SourceLineageTag`. A schema synchronization overwrites the name of a matched object with the source name, unless `Name` is in the object's `ChangedProperties` list. Tabular Editor 3 doesn't add entries to **Changed Properties** when you rename an object. Microsoft describes the lineage properties in [Lineage tags for Power BI semantic models](https://learn.microsoft.com/analysis-services/tom/lineage-tags-for-power-bi-semantic-models).

## Resolution steps

1. Select the renamed table or column in the @tom-explorer-view.
2. In the @properties-view, expand **Changed Properties** under **Metadata** and select the check box next to `Name`.
3. Repeat for each renamed table and column. **Changed Properties** can't be edited with several objects selected. To update many objects, run the script in [Mark renamed objects with a script](#mark-renamed-objects-with-a-script).
4. Save the model.
5. Refresh the semantic model in Power BI.

A rename in the model doesn't change the source. Leave `SourceLineageTag` on the table and its columns, and `EntityName` on the partition, set to the names in the Lakehouse or Warehouse, for example `[dbo].[d_date]` on the table.

## Point a table to another source table

When a Direct Lake table reads a different Delta table, for example a OneLake shortcut, change these properties together:

1. Expand **Partitions** under the table, select its entity partition and set **Entity Name** to the name of the new source table.
2. Select the table and set **Source Lineage Tag** to the new source table name, in the same format as the current value. If the table has `[dbo].[d_date]`, enter `[dbo].[d_date_ship]`.
3. If the table name in the model differs from the new source table name, select `Name` under **Changed Properties**.
4. Save the model.

The columns keep their `SourceColumn` and `SourceLineageTag` values. If the new source table has other column names, set both properties on each column to the new column name. [One shortcut per role](xref:direct-lake-guidance#one-shortcut-per-role) uses these steps for role-playing dimensions.

## Mark renamed objects with a script

The following script adds `Name` to **Changed Properties** on each Direct Lake table whose name differs from the `EntityName` of its partition, and on each column whose name differs from its `SourceColumn`. Tables and columns that have the names of their source keep their **Changed Properties** unchanged.

```csharp
foreach (var t in Model.Tables)
{
    var entity = t.Partitions.OfType<EntityPartition>().FirstOrDefault();
    if (entity == null) continue;
    if (t.Name != entity.EntityName) t.ChangedPropertiesCollection["Name"] = true;
    foreach (var c in t.DataColumns)
        if (c.Name != c.SourceColumn) c.ChangedPropertiesCollection["Name"] = true;
}
```

Run the script in a new **C# Script** window, or save it as a [macro](xref:macros) with **Model** as the context and run it before you save the model. See @csharp-scripts for how to run a script.
