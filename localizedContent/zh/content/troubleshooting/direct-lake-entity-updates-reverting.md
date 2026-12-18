---
uid: direct-lake-entity-updates-reverting
title: Direct Lake 模型中已重命名的表和列会被还原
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
# Direct Lake 模型中已重命名的表和列会被还原

Power BI 中的架构刷新会将 Direct Lake 语义模型与其 Lakehouse 或 Warehouse 同步。除非 `Name` 位于表的 [已更改属性](xref:object-properties-common#changed-properties) 中，否则它会将重命名的表恢复为其源表的名称，并且它会替换 [源血统标签](xref:object-properties-common#source-lineage-tag) 与源中的对象不匹配的每个表或列。

## 症状

- 在 Power BI 中刷新架构后，您在 Tabular Editor 3 中重命名的表又恢复为源 Delta 表的名称。
- 架构刷新后，您重命名的列又恢复为源列的名称，且使用该列的度量值、关系和报表可视化对象显示错误。
- 在 Web 建模中，**编辑表**显示模型中的某个表未选中，并且**确认**会将该表从模型中移除。
- 在 Power BI Desktop 实时编辑中，**刷新 > 架构**失败，并提示“加载到模型时发生错误”。错误详情显示“在源架构中未找到具有源血统标签“[Sales]”的所选 Direct Lake 表。”

## 原因

当您在 Web 建模中选择**编辑表 > 确认**或**刷新 > 架构**，或在 Power BI Desktop 实时编辑中选择**刷新 > 架构**时，系统会运行架构刷新。数据刷新、XMLA 刷新和计划刷新不会同步架构。Microsoft 在[Power BI 语义模型的 Lineage tag](https://learn.microsoft.com/analysis-services/tom/lineage-tags-for-power-bi-semantic-models)中介绍了 Lineage 属性。

架构刷新通过 `SourceLineageTag` 将每个表和列与源匹配：

| 对象 | 源 Lineage 标签匹配 | 源 Lineage 标签不匹配 |
|---|---|---|
| 表格 | 表格将获取源表名，除非 `Name` 位于**已更改的属性**中。| Web 建模将移除该表。Power BI Desktop 实时编辑导致架构刷新失败。|
| 列 | 该列保留其名称。| 该列被删除，并添加了具有源列名称的新列。|

对于表，Power BI 需要源表的架构和名称，并采用源的大小写，例如 `[dbo].[Sales]`。没有架构的 Lakehouse 使用 `[dbo]`。对于列，Power BI 需要源列的名称。

当您重命名对象时，Tabular Editor 3 不会将条目添加到**已更改属性**。当你从不含架构的 Lakehouse 导入表时，Tabular Editor 3 会将 `SourceLineageTag` 设置为不含架构的表名，例如 `[Sales]`，而 Power BI 不会匹配该值。

## 解决步骤

1. 在 @tom-explorer-view 中选择每个已重命名的表。在 @properties-view 中，展开 **元数据** 下的 **已更改属性**，然后选中 `Name` 旁边的复选框。在选择了多个对象的情况下，无法编辑**已更改的属性**。
2. 选择每个表，并检查 **Source Lineage Tag** 是否包含其源表的架构和名称，例如 `[dbo].[Sales]`。当 Lakehouse 不使用架构时，请使用 `[dbo]`。
3. 检查每个列上的**源血统标签**是否与**源列**具有相同的值。
4. 在 Power BI 中进行下一次架构刷新之前，请保存模型。

要更新多个表和列，请在执行步骤 4 之前，运行[使用脚本修复已重命名的表和 Lineage tag](#fix-renamed-tables-and-lineage-tags-with-a-script)中的脚本。

如果架构刷新已替换列，则模型将具有使用源名称的新列。重命名新列，并修复使用旧列的度量值、关系和报表可视化对象。

## 将表指向另一个源表

当 Direct Lake 表读取其他 Delta 表（例如 OneLake 快捷方式）时，请同时更改以下属性：

1. 展开该表下的 **Partitions**，选择其实体分区，并将 **Entity Name** 设置为新源表的名称。
2. 选择该表，并将 **Source Lineage Tag** 设置为新源表名，格式与当前值相同。如果该表具有 `[dbo].[d_date]`，请输入 `[dbo].[d_date_ship]`。
3. 如果模型中的表名与新源表名不同，请在**已更改属性**下选择`Name`。
4. 保存模型。

列保留其 `SourceColumn` 和 `SourceLineageTag` 值。如果新源表具有其他列名，请将每个列上的两个属性都设置为新列名。[每个角色一个快捷方式](xref:direct-lake-guidance#one-shortcut-per-role) 使用这些步骤处理角色扮演维度。

## 使用脚本修复重命名的表和 Lineage tag

下面的脚本在模型的 Direct Lake 表上运行。它会将 `Name` 添加到名称与其分区 `EntityName` 不同的每个表的 **Changed Properties** 中，将每个表的 `SourceLineageTag` 设置为其源表的 schema 和名称，并将每个列的 `SourceLineageTag` 设置为其 `SourceColumn`。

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

在新 **C# Script** 窗口中运行脚本，或者将其保存为以 **模型** 为上下文的[宏](xref:macros)，然后在保存模型之前运行。有关如何运行脚本的信息，请参阅 @csharp-scripts。
