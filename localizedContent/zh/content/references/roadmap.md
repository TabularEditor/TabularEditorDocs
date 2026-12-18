---
uid: roadmap
title: 路线图
author: Morten Lønskov
updated: 2026-12-14
applies_to:
  products:
    - product: Tabular Editor 2
      none: true
    - product: Tabular Editor 3
      full: true
---
# Tabular Editor 3 路线图

以下概述 Tabular Editor 3 在未来从短期到长期更新中将推出的主要新功能：

# [即将推出](#tab/upcoming)

**开发中**

- Git 集成：直接在 Tabular Editor 3 中对模型元数据进行源代码管理的公开预览
- Semantic Bridge 增强功能：增强的导入 UI，支持多事实模式
- 本地化改进：扩展语言支持，并优化现有翻译
- 用于 DAX 调试的 AI 工具 
- 团队共享宏和 BPA 规则

**接下来**

- 内置宏
- **图形化模型比较**：比较模型的两个版本，查看它们之间的差异- Power Query (M) 编辑功能增强
- 将 TOM 属性显示为 TMDL 和 TMSL 脚本
- 在 Tabular Editor 3 中集成 TE CLI
- 用于查询优化的 AI 工具

**未来**

- DAX调试器筛选语境可视化器
- 可配置的 Daxscilla 自动完成代码片段
- 可配置的代码编辑器主题（语法高亮颜色）
- 增量部署（类似于 [ALM Toolkit](http://alm-toolkit.com/)）
- 宏操作改进，例如跨模型的自动应用以及要应用到的偏好设置

# [已发布](#tab/shipped)

如需了解每个版本的详细信息，请参阅[完整发布历史](xref:release-history)。

**于 2026 年发布**

- [**TMDL 文件夹中的每个对象文件**](xref:tmdl-per-object-serialization) - 将每个列、度量值、分区和层次结构保存到各自的文件中（企业版，v28.0.0）
- [**基本属性视图和高级属性视图**](xref:properties-view) - 以表单形式编辑 Power BI Desktop 中显示的属性，旁边是完整的属性网格（公开预览版，v28.0.0）
- [**字体偏好设置**](xref:preferences) - 设置用户界面和代码编辑器的字体和字号 (v28.0.0)
- [**用于 DAX UDF 的 DAX调试器**](xref:dax-debugger) - 单步执行 DAX 用户自定义函数，并调试在 DAX 查询中定义的度量值（v28.0.0）
- [**安全 BPA 规则**](xref:built-in-bpa-rules) — 用于行级和对象级安全角色的内置规则（v28.0.0）
- [**MCP 服务器**](xref:mcp-server) - 将 Claude Code、GitHub Copilot 和 Cursor 等代理连接到在 Tabular Editor 3 中打开的模型（v3.27.0）
- [**AI 助手**](xref:ai-assistant) - 与 AI 模型就您的语义模型进行交流，并让其编写和运行 C# 脚本（v3.26.0 中的公开预览版，v3.27.0 中的正式版本）
- [**未保存更改指示符**](xref:unsaved-changes) - 在 **TOM Explorer** 和 **属性** 视图中查看、还原和恢复未保存的更改（v3.27.0）
- [**企业策略**](xref:policies) - 通过组策略控制 AI 助手、MCP 服务器和不安全的 C# 脚本（企业版，v3.27.0）
- [**DAX UDF 的逐文件序列化**](xref:save-to-folder) - 将每个 DAX UDF 保存到 JSON 文件夹格式的独立文件中（v3.27.0）
- [**.NET 10 版本**](xref:system-requirements) - 基于 .NET 10 的 Tabular Editor 3，适用于 x64 和 ARM64（v3.27.0）
- [**运行 C# Script 并预览**](xref:csharp-scripts#run-c-scripts-with-preview) - 在保留脚本对模型所做的更改之前，先查看这些更改（v3.26.0）
- [**Tabular Editor CLI 预览版**](xref:te-cli) - 适用于语义模型的跨平台命令行界面（有限公开预览）
- [**本地化**](xref:references-application-language) — 支持中文、西班牙语（预览）、日语、德语和法语（实验性）（v3.25.0）
- [**内置 Best Practice Analyzer 规则**](xref:built-in-bpa-rules) — 一套全面的 BPA 规则，覆盖格式化、元数据、模型布局、DAX 表达式和翻译（v3.25.0）
- [**Semantic Bridge**](xref:semantic-bridge) - 从 Databricks Metric Views 创建语义模型（企业版，v3.25.0），支持 Metric View v1.1 规范、元数据导入和 SQL 到 DAX 的翻译（v3.26.0、v3.26.2）
- [**保存时附带 Fabric 支持文件**](xref:save-with-supporting-files) — 支持 .platform 和 definition.pbism 文件，以匹配 Fabric 存储库结构（v3.25.0）
- **日历编辑器** - 面向时间智能的日历对象管理界面已增强（v3.25.0）
- [**高级刷新对话框**](xref:advanced-refresh) - 配置并行度、增量刷新的生效日期，以及 [刷新覆盖配置文件](xref:refresh-overrides)（商业版/企业版，v3.25.0）

**2025 年发布**

- [**DAX 组件管理器**](xref:dax-package-manager) - 从 daxlib.org 一键查找并安装 DAX 组件（v3.24.0）
- **UDF 命名空间** - 以层级方式组织用户自定义函数，并支持自定义命名空间属性（v3.24.0）
- **Visual Calculations 改进** - 增强 DAX 编辑器对 Visual Calculation 函数和可视化列引用的支持（v3.24.0）
- [**DAX 用户自定义函数 (UDFs)**](xref:udfs) - 创建和管理可复用的 DAX 函数（v3.23.0）
- [**日历**](xref:calendars) - 提供基于日历的时间智能功能，并带来增强的 UI（v3.23.0）
- **Fabric SQL 数据库与镜像数据库支持** - 导入向导现支持新的 Fabric 数据源，可在 Import 和 Direct Lake 模式下使用（v3.23.0）
- [**在 OneLake 和 SQL 上使用 Direct Lake**](xref:direct-lake-guidance) - 完整支持 Direct Lake 模式，包括混合模式和混合模型（企业版，v3.22.0）
- **按词自动补全** - DAX编辑器的自动补全现支持多词搜索（v3.22.0）
- **图表视图增强** - 列数据类型图标、双向关系指示器，以及改进的表显示选项（v3.21.0）
- **从 TOM Explorer 复制 TMDL 脚本** - 将单个对象以 TMDL 导出到剪贴板或文件（v3.21.0）
- **DAX优化器RLS支持** - 查看RLS和计算项表达式的DAX优化器结果（v3.21.0）
- **MetadataSource 属性** - 新增 Model 对象属性，让 C# Script 能访问模型元数据位置（v3.21.0）
- **C# 编辑器改进** - 更好的代码编辑体验：更强的 IntelliSense 与更灵活的搜索
- **原生 ARM64 版本** - 在 ARM64 处理器上提供更优性能（v3.23.0）

**已于 2024 年发布**

- DAX调试器 Locals 增强
- 完整的 Direct Lake 集成
- DAX优化器集成（预览）
- .Net 8 迁移
- Pivot Grid 增强
- DAX 查询增强功能
- 支持 TMDL GA 正式版
- 代码操作
- DAX优化器集成正式发布
- 数据刷新视图改进
- Power Query (M) 语法高亮

**已于 2023 年发布**

- “保存到文件夹”默认使用 TMDL 作为文件格式。（取决于 Microsoft 对 TMDL 的发布）
- 导入表向导支持 Databricks（待用于获取元数据/架构的 REST 端点可用）
- 元数据翻译编辑器（在选择一个或多个区域设置时可打开的视图，类似于 Tabular Translator 工具）
- 透视编辑器（在选择一个或多个透视时可打开的视图，可勾选/取消勾选在这些透视中可见的对象）
- 增强对 Oracle 数据库的支持
- 导入表向导支持 Power BI 数据集市（使用 Datamart SQL 端点）

**已于 2022 年发布**

- DAX调试器
- .NET 6 迁移
- C# Code Assist（自动完成、参数信息、调用提示等）
- 导入表向导支持 Snowflake
- 导入表向导支持 Power BI 数据流
- 可配置的快捷键
- 支持 DAX 窗口函数
- Git 集成（私有预览）

**已于 2021 年发布**

- 导入表向导
- 便携版
- 支持模拟特定角色或用户的身份来使用 Pivot Grid、表格预览和 DAX 查询，便于测试 RLS/OLS
- DAX脚本对计算组和计算项的支持
- 离线 DAX 格式化

***

## Tabular Editor 2

> [!NOTE]
> Tabular Editor 2 已不再处于积极开发阶段，我们方面将不再为其添加任何主要功能或进行改进。不过，我们致力于持续更新该产品，确保支持 Microsoft 发布的新语义建模功能，并修复任何关键问题或阻碍性问题。由于该项目是采用 MIT 许可的开源项目，因此欢迎任何人提交拉取请求，我们的团队将对这些请求进行审核和批准。
