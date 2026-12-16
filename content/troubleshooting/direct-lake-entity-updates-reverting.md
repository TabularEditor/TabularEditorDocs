---
uid: direct-lake-entity-updates-reverting
title: Renamed Tables and Columns Revert in Direct Lake Models
author: Morten Lønskov
updated: 2026-12-10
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

A schema refresh in Power BI synchronizes a Direct Lake semantic model with its Lakehouse or Warehouse. It gives a renamed table the name of its source table back unless `Name` is in the table's [Changed Properties](xref:object-properties-common#changed-properties), and it replaces each table or column whose [Source Lineage Tag](xref:object-properties-common#source-lineage-tag) doesn't match an object in the source.

## Symptoms

- After a schema refresh in Power BI, a table you renamed in Tabular Editor 3 has the name of its source Delta table again.
- After a schema refresh, a column you renamed has the name of its source column again, and measures, relationships and report visuals that used the column show errors.
- In web modeling, **Edit tables** shows a table that's in the model as unchecked, and **Confirm** removes the table from the model.
- In Power BI Desktop live edit, **Refresh > Schema** fails with "An error occurred while loading to the model." The error details read "A selected Direct Lake table with source lineage tag '[Sales]' was not found in the source schema."

## Cause

A schema refresh runs when you select **Edit tables > Confirm** or **Refresh > Schema** in web modeling, or **Refresh > Schema** in Power BI Desktop live edit. A data refresh, an XMLA refresh and a scheduled refresh don't synchronize the schema. Microsoft describes the lineage properties in [Lineage tags for Power BI semantic models](https://learn.microsoft.com/analysis-services/tom/lineage-tags-for-power-bi-semantic-models).

The schema refresh matches each table and column to the source through `SourceLineageTag`:

| Object | Source Lineage Tag matches | Source Lineage Tag doesn't match |
|---|---|---|
| Table | The table gets the source table name, unless `Name` is in **Changed Properties**. | Web modeling removes the table. Power BI Desktop live edit fails the schema refresh. |
| Column | The column keeps its name. | The column is removed and a new column with the source column name is added. |

On a table, Power BI expects the schema and name of the source table, with the casing of the source, for example `[dbo].[Sales]`. A Lakehouse without schemas uses `[dbo]`. On a column, Power BI expects the name of the source column.

Tabular Editor 3 doesn't add entries to **Changed Properties** when you rename an object. When you import a table from a Lakehouse without schemas, Tabular Editor 3 sets `SourceLineageTag` to the table name without a schema, for example `[Sales]`, and Power BI doesn't match that value.

## Resolution steps

1. Select each renamed table in the @tom-explorer-view. In the @properties-view, expand **Changed Properties** under **Metadata** and select the check box next to `Name`. **Changed Properties** can't be edited with several objects selected.
2. Select each table and check that **Source Lineage Tag** holds the schema and name of its source table, for example `[dbo].[Sales]`. Use `[dbo]` when the Lakehouse doesn't use schemas.
3. Check that **Source Lineage Tag** on each column holds the same value as **Source Column**.
4. Save the model before the next schema refresh in Power BI.

To update many tables and columns, run the script in [Fix renamed tables and lineage tags with a script](#fix-renamed-tables-and-lineage-tags-with-a-script) before step 4.

If a schema refresh has already replaced a column, the model has a new column with the source name. Rename the new column, and fix the measures, relationships and report visuals that used the old column.

## Point a table to another source table

When a Direct Lake table reads a different Delta table, for example a OneLake shortcut, change these properties together:

1. Expand **Partitions** under the table, select its entity partition and set **Entity Name** to the name of the new source table.
2. Select the table and set **Source Lineage Tag** to the new source table name, in the same format as the current value. If the table has `[dbo].[d_date]`, enter `[dbo].[d_date_ship]`.
3. If the table name in the model differs from the new source table name, select `Name` under **Changed Properties**.
4. Save the model.

The columns keep their `SourceColumn` and `SourceLineageTag` values. If the new source table has other column names, set both properties on each column to the new column name. [One shortcut per role](xref:direct-lake-guidance#one-shortcut-per-role) uses these steps for role-playing dimensions.

## Fix renamed tables and lineage tags with a script

The following script runs on the Direct Lake tables of the model. It adds `Name` to **Changed Properties** on each table whose name differs from the `EntityName` of its partition, sets `SourceLineageTag` on each table to the schema and name of its source table, and sets `SourceLineageTag` on each column to its `SourceColumn`.

```csharp
foreach (var t in Model.Tables)
{
    var entity = t.Partitions.OfType<EntityPartition>().FirstOrDefault(p => p.Mode == ModeType.DirectLake);
    if (entity == null) continue;
    var schema = string.IsNullOrEmpty(entity.SchemaName) ? "dbo" : entity.SchemaName;
    t.SourceLineageTag = $"[{schema}].[{entity.EntityName}]";
    if (t.Name != entity.EntityName) t.ChangedPropertiesCollection["Name"] = true;
    foreach (var c in t.DataColumns)
        c.SourceLineageTag = c.SourceColumn;
}
```

Run the script in a new **C# Script** window, or save it as a [macro](xref:macros) with **Model** as the context and run it before you save the model. See @csharp-scripts for how to run a script.
