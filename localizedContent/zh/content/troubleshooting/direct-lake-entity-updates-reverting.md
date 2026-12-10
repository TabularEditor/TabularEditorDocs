---
uid: direct-lake-entity-updates-reverting
title: Direct Lake 模型中已重命名的表和列会被还原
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
# Direct Lake 模型中已重命名的表和列会被还原

当 Power BI 将模型架构与源同步时，你在 Direct Lake 语义模型中重命名的表或列会恢复为其 Lakehouse 或 Warehouse 源的名称，除非 `Name` 位于该对象的 [已更改属性](xref:object-properties-common#changed-properties)中。

## 症状

- 在 Tabular Editor 3 中重命名的表或列在已保存的模型中具有新名称。
- 在 Power BI 中刷新语义模型的架构后，该对象具有其读取的 Delta 表或列的名称。
- 同一模型中其他已重命名的表和列保留其名称。这些对象的**已更改属性**中包含 `Name`。

## 原因

Power BI 通过 `SourceLineageTag` 将每个 Direct Lake 表和列与其源进行匹配。除非 `Name` 位于对象的 `ChangedProperties` 列表中，否则架构同步会将匹配对象的名称覆盖为源名称。当您重命名对象时，Tabular Editor 3 不会将条目添加到**已更改属性**。Microsoft 在[Power BI 语义模型的 Lineage tag](https://learn.microsoft.com/analysis-services/tom/lineage-tags-for-power-bi-semantic-models)中介绍了 Lineage 属性。

## 解决步骤

1. 在 @tom-explorer-view 中选择已重命名的表或列。
2. 在 @properties-view 中，展开 **元数据** 下的 **已更改属性**，然后选中 `Name` 旁边的复选框。
3. 对每个已重命名的表和列重复此操作。如果选择了多个对象，则无法编辑**已更改的属性**。要更新多个对象，请运行 [使用脚本标记已重命名的对象](#mark-renamed-objects-with-a-script)中的脚本。
4. 保存模型。
5. 在 Power BI 中刷新语义模型。

在模型中重命名不会更改源。将表及其列上的 `SourceLineageTag` 和分区上的 `EntityName` 保留为 Lakehouse 或 Warehouse 中的名称，例如表上的 `[dbo].[d_date]`。

## 将表指向另一个源表

当 Direct Lake 表读取其他 Delta 表（例如 OneLake 快捷方式）时，请同时更改以下属性：

1. 展开该表下的 **Partitions**，选择其实体分区，并将 **Entity Name** 设置为新源表的名称。
2. 选择该表，并将 **Source Lineage Tag** 设置为新源表名，格式与当前值相同。如果该表具有 `[dbo].[d_date]`，请输入 `[dbo].[d_date_ship]`。
3. 如果模型中的表名与新源表名不同，请在**已更改属性**下选择`Name`。
4. 保存模型。

列保留其 `SourceColumn` 和 `SourceLineageTag` 值。如果新源表具有其他列名，请将每个列上的两个属性都设置为新列名。[每个角色一个快捷方式](xref:direct-lake-guidance#one-shortcut-per-role) 使用这些步骤处理角色扮演维度。

## 使用脚本标记已重命名的对象

以下脚本将 `Name` 添加到每个名称与其分区 `EntityName` 不同的 Direct Lake 表的**已更改属性**中，以及每个名称与其 `SourceColumn` 不同的列中。名称与其源相同的表和列的 **已更改属性** 将保持不变。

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

在新 **C# Script** 窗口中运行脚本，或者将其保存为以 **模型** 为上下文的[宏](xref:macros)，然后在保存模型之前运行。有关如何运行脚本的信息，请参阅 @csharp-scripts。
