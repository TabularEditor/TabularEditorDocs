---
uid: direct-lake-guidance
title: Direct Lake 指南
author: Morten Lønskov
updated: 2026-12-07
applies_to:
  products:
    - product: Tabular Editor 2
      partial: true
    - product: Tabular Editor 3
      since: 3.22.0
      editions:
        - edition: Desktop
          none: true
        - edition: Business
          none: true
        - edition: Enterprise
          full: true
---

# Direct Lake 指南

随着 Tabular Editor 3.22.0 的发布，我们在支持 SQL 上的 Direct Lake 的基础上，新增了对 OneLake 上的 Direct Lake 的支持。本文简要介绍这两种模式之间的差异，并将它们与 Power BI 语义模型中其他可用的存储模式进行对比。

## 存储模式概览

下表汇总了 Power BI 语义模型中可用的存储模式：

| 存储模式                     | 说明                                                                         | 推荐使用场景                                                |
| ------------------------ | -------------------------------------------------------------------------- | ----------------------------------------------------- |
| 导入                       | 数据将导入语义模型，并存储在模型的内存缓存（VertiPaq）中。                                          | 适用于需要快速查询性能，且可以定期刷新数据的场景。                             |
| DirectQuery              | 数据会在查询时直接从数据源中获取，而不会导入到模型中。支持多种源，例如 SQL、KQL，甚至其他语义模型。                      | 适用于需要实时访问数据，或数据量过大而无法装入内存的场景。                         |
| 双重                       | 一种混合模式：引擎会根据查询上下文，在返回已导入的数据与将查询委派给 DirectQuery 之间进行选择。                     | 当你的模型同时包含 DirectQuery 表和导入表（例如使用聚合时），并且存在同时与两者相关联的表时。 |
| 在 OneLake 上的 Direct Lake | 利用 Delta Parquet 存储格式，在需要时可快速将数据换入语义模型内存。                                  | 当你的数据已以表或物化视图的形式存在于 Fabric Warehouse 或 Lakehouse 中时。  |
| 在 SQL 上的 Direct Lake     | Direct Lake 的旧版本，使用 Fabric Warehouse 或 Lakehouse 的 SQL analytics endpoint。 | 不建议用于新开发（改用在 OneLake 上的 Direct Lake）。                 |

> [!NOTE]
> 还可以创建同时包含 **Import** 和 **DirectQuery** 模式分区的表（也称为“混合表格”）。这通常用于需要增量刷新的大型事实表，其中一部分数据会直接从数据源查询。有关更多信息，请参阅[这篇文章](https://learn.microsoft.com/power-bi/connect-data/incremental-refresh-xmla)。

## 在 OneLake 上的 Direct Lake 与在 SQL 上的 Direct Lake

[OneLake 上的 Direct Lake](https://learn.microsoft.com/fabric/fundamentals/direct-lake-overview#key-concepts-and-terminology) 于 2025 年三月推出，用作 SQL 上 Direct Lake 的替代方案。使用 OneLake 上的 Direct Lake 时，不依赖 SQL 终结点，也不会回退到 DirectQuery 模式。这也意味着，[通常适用于 DirectQuery 模型的限制](https://learn.microsoft.com/power-bi/connect-data/desktop-directquery-about#modeling-limitations) 并不适用于 OneLake 上的 Direct Lake 模型。

> [!NOTE]
> OneLake 上的 Direct Lake 目前处于公开预览阶段。在使用此表存储模式创建语义模型之前，你必须先在 Fabric 管理门户中启用租户设置 **User can create Direct Lake on OneLake semantic models (preview)**。

不过，与 SQL 上的 Direct Lake 一样，仍然存在一些[确实适用的限制](https://learn.microsoft.com/fabric/fundamentals/direct-lake-overview#considerations-and-limitations)。主要限制包括：

- 预览版支持 Direct Lake on OneLake 表上的计算列，并且仅支持 `UserContext` 表达式上下文。Direct Lake on SQL 不支持计算列。请参阅[Direct Lake on OneLake 上的计算列](#calculated-columns-on-direct-lake-on-onelake)。
- 计算表格不能引用 Direct Lake 存储模式中的列或表。支持计算组、What-if 参数和字段参数，因为它们会创建不引用 Direct Lake 列的隐式计算表格。
- 不支持将非物化 SQL 视图用作 OneLake 上的 Direct Lake 表的数据源。使用物化视图，或确保源 Delta 表包含所需的列。

如需查看完整且最新的限制列表，请参阅 [Microsoft 关于 Direct Lake 注意事项和限制的文档](https://learn.microsoft.com/fabric/fundamentals/direct-lake-overview#considerations-and-limitations)。

### Direct Lake on OneLake 上的计算列

Direct Lake on OneLake 表上的计算列必须将其 `ExpressionContext` 属性设置为 `UserContext`。该列在查询时进行评估，且未物化，因此无法在关系中使用。如果您在将模型保存到 Power BI 服务时，将 OneLake 上 Direct Lake 表中的计算列设置为 `Standard`，则保存将失败，并显示错误“默认表达式上下文不能用于 Direct Lake 表中的计算列”。

在兼容性级别 1705 或更高版本中，Direct Lake on OneLake 表上的新计算列使用 `UserContext` 创建。同一模型中导入表和 Direct Lake on SQL 表上的新计算列使用 `Standard` 创建。

Direct Lake on OneLake 表上设置为 `Standard` 的计算列在 @messages-view 中出现错误。只有当模型的兼容级别为 1705 或更高时，**表达式上下文**属性才会显示在 @properties-view 中。在保存之前，请检查计算列：

1. 在 @tom-explorer-view 中选择模型，然后在 @properties-view 中**数据库**下检查**兼容级别**。如果低于 1705，请按照 @update-compatibility-level 中的说明升级模型。
2. 在 @messages-view 中，查找错误“Direct Lake on OneLake 表格上的计算列必须将表达式上下文设置为 UserContext。”
3. 对于每列存在错误的列，在 @tom-explorer-view 中选择该列，然后在 @properties-view 的**选项**下将**表达式上下文**设置为 `UserContext`。
4. 保存模型。

同一模型中导入表格上的计算列可以使用任一表达式上下文。对于无法引用用户上下文列的对象，请参阅 @user-context-calculated-columns。Microsoft 在[在 Power BI Desktop 中使用计算列](https://learn.microsoft.com/power-bi/transform-model/desktop-calculated-columns#materialization-and-performance)中列出了支持的存储模式和表达式上下文的组合。

### 复合模型

如果您需要一个已物化或可用作关系键的计算列，请通过将 Direct Lake 表与导入表相结合来创建**复合模型**，并将计算列添加到导入表中。Direct Lake on OneLake 支持此操作，但 Direct Lake on SQL 不支持。在复合模型中，您通常将较大的事实表保留在 Direct Lake 模式中，同时对需要完整计算列或自定义分组的较小维度表使用导入模式。

OneLake 上的 Direct Lake 还支持通过 Tabular Editor 等基于 XMLA 的工具与 DirectQuery 表组合使用。可以通过 Power BI 网页建模、Power BI Desktop（实时编辑）或 XMLA 工具添加导入表。

> [!NOTE]
> SQL 上的 Direct Lake 不支持复合模型。不能在同一个语义模型中，将 SQL 上的 Direct Lake 表与 Import、DirectQuery 或 Dual 存储模式表组合使用。但是，你可以使用 Power BI Desktop 在 SQL 上的 Direct Lake 语义模型 _之上_ 创建复合模型，并通过添加新表进行扩展。更多信息见[在语义模型上构建复合模型](https://learn.microsoft.com/power-bi/transform-model/desktop-composite-models#building-a-composite-model-on-a-semantic-model-or-model)。

## 排序规则

使用 **OneLake 上的 Direct Lake** 时，模型的排序规则和导入模式一样，默认不区分大小写。

对于 **SQL 上的 Direct Lake** 模型，如果查询不会回退到 DirectQuery，则排序规则不区分大小写。如果查询发生回退，排序规则将取决于源端的排序规则。在 Fabric Warehouse 中，排序规则可能区分大小写；在这种情况下，你应在[模型上指定区分大小写的排序规则](https://data-goblins.com/power-bi/case-specific)。

> [!NOTE]
> 模型元数据一旦部署到 Analysis Services / Power BI，就无法再更改模型的排序规则。因此，如果你打算将 SQL 上的 Direct Lake 与区分大小写的 Fabric Warehouse 搭配使用，则必须在部署前先在模型元数据中设置排序规则：
>
> 1. 在 Tabular Editor 3 中创建一个新模型（File > New > Model...）
> 2. 取消选中“使用 Workspace 数据库”
> 3. 将模型的 **Collation** 属性设置为 `Latin1_General_100_BIN2_UTF8`
> 4. 保存模型（Ctrl+S）。
> 5. 现在，打开你刚保存的文件中的模型。当系统提示连接到 Workspace 数据库时，请选择“Yes”。
>
> 采用这种方式，模型元数据会从一开始就以正确的排序规则部署。之后你就可以在 SQL 上的 Direct Lake 模式下添加表，而不会遇到排序规则问题。

## 表导入向导

要使用 Tabular Editor 3 的表导入向导添加 Direct Lake 表，请选择 **Microsoft Fabric Lakehouse**、**Microsoft Fabric Warehouse**、**Microsoft Fabric SQL Database** 或 **Microsoft Fabric Mirrored Database** 作为数据源：

![表导入向导 Fabric](../assets/images/import-table-wizard-fabric.png)

登录后，系统会显示一个列表，列出你有权访问的各个 Workspace 中所有可用的 Fabric Lakehouse/Warehouse。选择你想要连接的项，然后点击 **确定**：

![表导入向导：选择 Lakehouse](../assets/images/import-table-wizard-select-lakehouse.png)

除非你想指定自定义 SQL 查询，或将表配置为 DirectQuery 模式，否则直接点击 **Next**，从数据源的表/视图列表中选择：

![表导入向导：从列表选择还是自定义查询](../assets/images/import-table-wizard-select-vs-custom-query.png)

选择要导入的表/视图。请注意，Direct Lake on OneLake 模式不支持 **非物化视图**。尝试将此类视图添加到模型中，会在保存模型元数据时导致报错。

![表导入向导：选择对象](../assets/images/import-table-wizard-select-objects.png)

在最后一页，选择要用哪种模式来配置表分区：

![表导入向导：分区模式](../assets/images/table-import-wizard-partition-mode.png)

可选项包括：

- 在 OneLake 上的 Direct Lake
- 在 SQL 上的 Direct Lake
- 导入 (M)

> [!NOTE]
> 如果你正在处理的模型已经包含表，而该模型又不支持组合不同存储模式的表，那么上述一个或多个选项可能不可用。例如，如果模型中包含一个采用 Direct Lake on SQL 模式的表，你就不能再添加其他模式的表。

导入后的表已包含所有列，顺序与源中一致，因此导入后无需再运行 **更新表架构**。如果 Tabular Editor 无法确定 Lakehouse 或 Warehouse 的 SQL analytics endpoint，且导入设置中也未指定，则导入会失败，并显示一条指出缺少该设置的错误，同时不会创建任何表。

## 角色扮演维度

*角色扮演维度*是指与同一事实表的多个列相关的维度表，例如与销售表的订单日期和发货日期都相关的日期表。为 Direct Lake 语义模型选择一种设置：

| 设置 | 模型表 | 需要 |
|-------|--------------|----------|
| 非活动关系 | 一个日期表，与一个日期列具有活动关系，与其他列具有非活动关系。其他角色的度量值激活它们与 [USERELATIONSHIP](https://dax.guide/userelationship) 的关系。| 任何 Direct Lake 模型 |
| 每个角色一个源表 | 每个 Delta 表一个 Direct Lake 表，例如 `DimDate` 和 `DimShipDate`。| 为 Lakehouse/仓库中的每个角色提供一个单独的表 |
| 用于额外角色的导入表 | 用于主角色的 Direct Lake 日期表和用于其他角色的导入表。请参阅[复合模型](#composite-models)。| OneLake 上的 Direct Lake |
| 复制的 Direct Lake 表 | 使用**TOM 资源管理器**中的**复制**功能创建的日期表的副本，该副本读取同一 Delta 表。| 使用[表格导入向导](#table-import-wizard)添加的新表格。请参阅[重复的 Direct Lake 表格](#duplicated-direct-lake-tables)。|
| 每个角色一个快捷方式 | 每个角色的日期表副本，每个副本都读取其指向同一 Delta 表的 OneLake 快捷方式。请参阅[每个角色一个快捷方式](#one-shortcut-per-role)。| Lakehouse 中每个角色的快捷方式 |

### 复制的 Direct Lake 表格

重复的 Direct Lake 表保留原始表及其列的 `SourceLineageTag` 值。在 Direct Lake 表中，`SourceLineageTag` 包含湖仓/仓库中表或列的名称，因此原始表和副本读取的是同一张 Delta 表。虽然模型中包含这两个表格，但通过 Power BI Web 建模中的**编辑表格**对话框添加表格时会失败，并显示“序列包含多个匹配元素”的错误。[表格导入向导](#table-import-wizard)将表格添加到包含重复 Direct Lake 表格的模型中。如果副本读取快捷方式（如[每个角色一个快捷方式](#one-shortcut-per-role)中所述），则**编辑表格**可在模型上运行。

在 Power BI Web 建模中删除 Direct Lake 表时，源表将添加到共享表达式的 `PBI_RemovedChildren` 注释中。如果模型中的另一个表格读取相同的 Delta 表格，则 Power BI Web 建模在列出湖仓/仓库的表格时将失败，并显示“子项不能同时被移除和添加”的错误。在 Tabular Editor 3 中删除条目：

1. 在 Tabular Editor 3 中打开语义模型。
2. 在 @tom-explorer-view 中，展开**共享表达式**，然后选择 Direct Lake 分区引用的表达式，通常为 `DatabaseQuery`。
3. 在@properties-view的**注释**下，从`PBI_RemovedChildren`值中删除Delta表格的条目。如果没有条目留存，请删除注释。
4. 保存模型。

Microsoft 在[Power BI 语义模型的沿袭标签](https://learn.microsoft.com/analysis-services/tom/lineage-tags-for-power-bi-semantic-models)中介绍了该注释。

### 每个角色一个快捷方式

[OneLake 快捷方式](https://learn.microsoft.com/fabric/onelake/onelake-shortcuts)在 Lakehouse 中显示为单独的表格，并读取其目标 Delta 表格。Microsoft 支持将快捷方式作为 Direct Lake on OneLake 和 Direct Lake on SQL 表的源。当每个角色表读取自己的快捷方式时，模型中的每个 Direct Lake 表都有自己的源表，并且 **编辑表**和 Power BI 中的刷新功能可在模型上运行。副本保留对原始表所做的列名、描述、显示文件夹和其他更改。

1. 在 Lakehouse 中，在**表**下为每个额外角色创建一个快捷方式，并将该维度的 Delta 表作为其目标。例如，创建 `d_date_ship`，并以 `d_date` 作为其目标。
2. 在 @tom-explorer-view 中，右键单击原始表，选择**复制**并重命名副本。
3. 展开副本下的**分区**，选择其实体分区，并将@properties-view中的**实体名称**设置为快捷方式名称。
4. 选择副本，并将**源血统标签**设置为快捷方式名称，其格式与原始表上的值相同。如果原始表具有`[dbo].[d_date]`，请输入`[dbo].[d_date_ship]`。
5. 在副本的 **元数据** 下展开 **已更改的属性**，然后选中 `Name` 旁边的复选框。参见 @direct-lake-entity-updates-reverting。
6. 保存模型。

副本的列保留其 `SourceColumn` 和 `SourceLineageTag` 值，这些值与快捷方式的列相匹配。**复制**将原始表的度量值以新名称进行复制。删除角色表不需要的度量值。

## 检查 Direct Lake 分区

Direct Lake 分区没有查询表达式。当你在 @tom-explorer-view 中选中某个分区时，**表达式编辑器** 会显示其 `Data Coverage Definition Expression`；如果该分区没有数据覆盖定义，则不显示任何内容。由增量刷新策略生成的分区也是如此。

## Power Query (M) 表达式

本节会更偏技术性地说明：如果你想在不使用“表导入向导”的情况下，手动将表设置为 Direct Lake 模式，需要如何配置 TOM 对象和属性。

### 在 OneLake 上的 Direct Lake

要手动将表设置为 **OneLake 上的 Direct Lake** 模式，需要执行以下操作：

1. **创建共享表达式**：Direct Lake 表使用“Entity”分区，该分区必须引用模型中的共享表达式。如果你还没有，请先创建这个共享表达式。将其命名为 `DatabaseQuery`：

![创建共享表达式](../assets/images/create-shared-expression.png)

2. **配置共享表达式**：将你在步骤 1 中创建的表达式的 **Kind** 属性设为“ M ”，并将 **Expression** 属性设置为以下 M 查询，同时将 URL 中的 ID 替换为你的 Fabric Workspace 和 Lakehouse/Warehouse 对应的 ID：

```m
let
    Source = AzureStorage.DataLake("https://onelake.dfs.fabric.microsoft.com/<workspace-id>/<resource-id>", [HierarchicalNavigation=true])
in
    Source
```

3. **创建表和 Entity 分区**：在模型中创建一个新表（Alt+5），然后在 TOM Explorer 中展开该表的分区，并创建一个新的 _Entity 分区_：

![创建 Entity 分区](../assets/images/create-entity-partition.png)

删除你创建表时自动生成的常规导入分区。

4. **配置 Entity 分区**：为 Entity 分区设置以下属性：

| 属性    | 值                                                       |
| ----- | ------------------------------------------------------- |
| 姓名    | （推荐）设置为与表相同的名称                                          |
| 实体名称  | （必填）设置为 Lakehouse/Warehouse 中该表的名称                      |
| 表达式来源 | （必填）设置为在步骤 1 中创建的共享表达式，通常为 `DatabaseQuery`              |
| 模式    | （必填）`DirectLake`                                        |
| 架构名称  | （可选）如适用，将其设置为 Lakehouse/Warehouse 中的架构名称。如果未设置，将使用默认架构。 |

最终结果应如下所示：

![配置实体分区](../assets/images/configure-entity-partition.png)

5. **更新列元数据**：在此阶段，你应该可以使用 Tabular Editor 的 **Update Table Schema** 功能来更新该表的列元数据。这将自动从 Lakehouse/Warehouse 检索列名和数据类型：

![更新表架构实体](../assets/images/update-table-schema-entity.png)

或者，手动向表中添加数据列（Alt+4），并为每一列指定 `Name`、`Data Type`、`Source Column` 以及其他相关属性。

> [!NOTE]
> 将 Direct Lake 表添加到模型后，在首次部署元数据后需要手动“刷新”一次。否则，查询该表时不会返回任何数据。此刷新只需执行一次。如果已在 **工具 > 偏好 > 模型部署 > 数据刷新** 下启用 **保存新表时自动刷新**，Tabular Editor 3 会在保存模型元数据时自动刷新该表。

### 在 SQL 上的 Direct Lake

要手动将表设置为 **SQL 上的 Direct Lake** 模式，请按照上文“在 OneLake 上使用 Direct Lake”一节的步骤操作，但在共享表达式中改用以下 M 查询：

```m
let
    database = Sql.Database("<sql-endpoint>", "<warehouse/lakehouse name>")
in
    database
```

将 `<sql-endpoint>` 替换为 [Fabric Warehouse 的 SQL analytics endpoint](https://learn.microsoft.com/fabric/data-warehouse/query-warehouse) 或 [Lakehouse 的 SQL analytics endpoint](https://learn.microsoft.com/fabric/data-engineering/lakehouse-sql-analytics-endpoint) 的连接字符串，并将 `<warehouse/lakehouse name>` 替换为相应 Warehouse 或 Lakehouse 的名称。

### 从 Lakehouse / Warehouse 导入

如果你希望在从 Fabric Lakehouse 或 Warehouse 获取数据的同时，将表配置为 **导入** 模式，可按以下步骤操作：

1. **创建表**：在模型中创建一个新表（Alt+5），然后在 TOM Explorer 中展开该表的分区。默认情况下，你应该会看到系统自动创建了一个类型为“Import”的单个分区：

![M 导入分区](../assets/images/m-import-partition.png)

2. **配置 Import 分区**：在 Import 分区上设置以下 M 查询：

```m
let
    Source = Sql.Database("<sql-endpoint>","<warehouse/lakehouse name>"),
    Data = Source{[Schema="<schema-name>",Item="<table/view-name>"]}[Data]
in
    Data
```

将 `<sql-endpoint>` 替换为 [Fabric Warehouse 的 SQL analytics endpoint](https://learn.microsoft.com/fabric/data-warehouse/query-warehouse) 或 [Lakehouse 的 SQL analytics endpoint](https://learn.microsoft.com/fabric/data-engineering/lakehouse-sql-analytics-endpoint) 的连接字符串，并将 `<warehouse/lakehouse name>` 替换为相应 Warehouse 或 Lakehouse 的名称。

将 `<schema-name>` 替换为 Warehouse/Lakehouse 中的架构名称，并将 `<table/view-name>` 替换为你要导入的表或视图名称。请注意，导入模式中的表可以使用非物化视图作为数据源，因为在刷新期间，数据会通过 SQL endpoint 进行查询。

3. **更新列元数据**（仅限手动设置）：由于你手动配置的分区不包含任何列，请使用 Tabular Editor 的 **更新表架构** 功能，从 Lakehouse/Warehouse 检索列名和数据类型。或者，也可以手动创建数据列（**Alt+4**），并为每列指定 `Name`、`Data Type`、`Source Column` 以及其他相关属性。

## 在不同存储模式之间转换

根据本文中的信息，在 Direct Lake on SQL 与 Direct Lake on OneLake 之间转换很简单，因为你只需要修改 Direct Lake 分区所引用的共享表达式的 M 查询。

如果你想从导入模式转换为 Direct Lake，会稍微复杂一些，因为涉及不同的分区类型。

为简化操作，我们准备了一组 C# Script，可帮助你在不同存储模式之间进行转换：

- [将 Direct Lake on SQL 转换为 Direct Lake on OneLake](xref:script-convert-dlsql-to-dlol)
- [将导入模式转换为 Direct Lake on OneLake](xref:script-convert-import-to-dlol)