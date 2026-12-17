---
uid: roadmap
title: Roadmap
author: Morten Lønskov
updated: 2026-12-14
applies_to:
  products:
    - product: Tabular Editor 2
      none: true
    - product: Tabular Editor 3
      full: true
---
# Tabular Editor 3 Roadmap

Below is an overview of major new features to be shipped with Tabular Editor 3 updates in the short- to long term:

# [Upcoming](#tab/upcoming)

**In Development**

- Git integration: Public preview of source control for model metadata, directly in Tabular Editor 3
- Semantic Bridge enhancements: Enhanced import UI, support for the multi-fact pattern
- Localization improvements: Expanding language support and refining existing translations
- AI tools for DAX Debugging 
- Team sharing of Macros and BPA rules

**Up Next**

- Built-in Macros
- **Graphical Model Comparison**: Compare two versions of a model and see the changes between them- Power Query (M) Editing Enhancements
- TOM Properties shown as TMDL and TMSL Scripts
- TE CLI integration in Tabular Editor 3
- AI Tools for Query Optimization

**Future**

- DAX Debugger Filter Context visualizer
- Configurable Daxscilla autocomplete code snippets
- Configurable theming for code editors (syntax highlighting colors)
- Incremental deployment (a la [ALM Toolkit](http://alm-toolkit.com/))
- Macro Actions improvements such as automatic application across model and preferences for which to apply

# [Shipped](#tab/shipped)

For detailed information about each release, see the [full release history](xref:release-history).

**Shipped in 2026**

- [**Per-object files in TMDL folders**](xref:tmdl-per-object-serialization) - Save each column, measure, partition and hierarchy to its own file (Enterprise Edition, v28.0.0)
- [**Basic and Advanced Properties views**](xref:properties-view) - Edit the properties Power BI Desktop shows in a form, next to the full property grid (Public Preview, v28.0.0)
- [**Font preferences**](xref:preferences) - Set the font and font size of the user interface and the code editors (v28.0.0)
- [**DAX Debugger for DAX UDFs**](xref:dax-debugger) - Step into DAX User-Defined Functions and debug measures defined in a DAX query (v28.0.0)
- [**Security BPA rules**](xref:built-in-bpa-rules) - Built-in rules for row-level and object-level security roles (v28.0.0)
- [**MCP server**](xref:mcp-server) - Connect agents such as Claude Code, GitHub Copilot and Cursor to the model open in Tabular Editor 3 (v3.27.0)
- [**AI Assistant**](xref:ai-assistant) - Chat with an AI model about your semantic model and let it write and run C# scripts (Public Preview in v3.26.0, generally available in v3.27.0)
- [**Unsaved change indicators**](xref:unsaved-changes) - See, revert and restore unsaved changes in the **TOM Explorer** and the **Properties** view (v3.27.0)
- [**Enterprise policies**](xref:policies) - Control the AI Assistant, the MCP server and unsafe C# scripts through group policies (Enterprise Edition, v3.27.0)
- [**Per-file serialization for DAX UDFs**](xref:save-to-folder) - Save each DAX UDF to its own file in the JSON folder format (v3.27.0)
- [**.NET 10 builds**](xref:system-requirements) - Tabular Editor 3 on .NET 10 for x64 and ARM64 (v3.27.0)
- [**Run C# scripts with preview**](xref:csharp-scripts#run-c-scripts-with-preview) - Review the changes a script makes to the model before you keep them (v3.26.0)
- [**Tabular Editor CLI Preview**](xref:te-cli) - Cross-platform command-line interface for semantic models (Limited Public Preview)
- [**Localization**](xref:references-application-language) - Chinese, Spanish (Preview), Japanese, German and French (Experimental) language support (v3.25.0)
- [**Built-in Best Practice Analyzer rules**](xref:built-in-bpa-rules) - Comprehensive set of BPA rules covering formatting, metadata, model layout, DAX expressions and translations (v3.25.0)
- [**Semantic Bridge**](xref:semantic-bridge) - Create semantic models from Databricks Metric Views (Enterprise Edition, v3.25.0), with support for the Metric View v1.1 spec, metadata import and SQL-to-DAX translation (v3.26.0, v3.26.2)
- [**Save with supporting files for Fabric**](xref:save-with-supporting-files) - Support for .platform and definition.pbism files to match Fabric repository structure (v3.25.0)
- **Calendar Editor** - Enhanced UI for managing calendar objects for time intelligence (v3.25.0)
- [**Advanced Refresh dialog**](xref:advanced-refresh) - Configure parallelism, effective date for incremental refresh and [refresh override profiles](xref:refresh-overrides) (Business/Enterprise Edition, v3.25.0)

**Shipped in 2025**

- [**DAX Package Manager**](xref:dax-package-manager) - Find and install DAX packages from daxlib.org with a single click (v3.24.0)
- **UDF Namespaces** - Hierarchical organization of User-Defined Functions with customizable namespace properties (v3.24.0)
- **Visual Calculations improvements** - Enhanced DAX editor support for Visual Calculation functions and visual column references (v3.24.0)
- [**DAX User-Defined Functions (UDFs)**](xref:udfs) - Create and manage reusable DAX functions (v3.23.0)
- [**Calendars**](xref:calendars) - Calendar-based time intelligence features with enhanced UI (v3.23.0)
- **Fabric SQL Databases and Mirrored Databases support** - Import wizard support for new Fabric data sources in Import and Direct Lake modes (v3.23.0)
- [**Direct Lake on OneLake and SQL**](xref:direct-lake-guidance) - Full support for Direct Lake modes including mixed mode/hybrid models (Enterprise Edition, v3.22.0)
- **Word-based autocomplete** - DAX editor now supports multi-word search in autocomplete (v3.22.0)
- **Diagram view enhancements** - Column data type icons, bi-directional relationship indicators and improved table display options (v3.21.0)
- **Copy TMDL scripts from TOM Explorer** - Export individual objects as TMDL to clipboard or file (v3.21.0)
- **DAX Optimizer RLS support** - View DAX Optimizer results for RLS and Calculation Item expressions (v3.21.0)
- **MetadataSource property** - New Model object property for C# scripts to access model metadata location (v3.21.0)
- **C# Editor improvements** - Enhanced code editing experience with better IntelliSense and flexible search
- **Native ARM64 builds** - Optimized performance on ARM64 processors (v3.23.0)

**Shipped in 2024**

- DAX Debugger Locals Enhancement
- Full Direct Lake Integration
- DAX Optimizer Integration (Preview)
- .Net 8 migration
- Pivot Grid Enhancement
- DAX Query Enhancement
- TMDL GA Support
- Code Actions
- GA of DAX Optimizer Integration
- Data Refresh View Improvements
- Power Query (M) Highlighting

**Shipped in 2023**

- TMDL Support as standard Save to Folder file format. (Depending on release of TMDL by Microsoft)
- Import Table Wizard support for Databricks (pending availability of REST endpoint for fetching metadata/schema)
- Metadata Translation Editor (view that can be opened when selecting one or more cultures, similar to the Tabular Translator tool)
- Perspective Editor (view that can be opened when selecting one or more perspectives, allowing you to check/uncheck objects visible in those perspectives)
- Improved Support for Oracle Databases
- Import Table Wizard support for Power BI datamarts (Use Datamart SQL Endpoint)

**Shipped in 2022**

- DAX Debugger
- .NET 6 migration
- C# code assist (autocomplete, calltips, etc.)
- Import Table Wizard support for Snowflake
- Import Table Wizard support for Power BI dataflows
- Configurable hotkeys
- Support for DAX window functions
- Git integration (private preview)

**Shipped in 2021**

- Import Table Wizard
- Portable Version
- Pivot Grid, Table Preview and DAX Query impersonation of a specific role or user, making it easy to test RLS/OLS
- DAX Script support for calculation groups and calculation items
- Offline DAX formatting

***

## Tabular Editor 2

> [!NOTE]
> Tabular Editor 2 is no longer under active development and will not receive any major feature additions or improvements from our side. We are, however, committed to keeping it up-to-date, ensuring support for new semantic modelling features as they are released from Microsoft, and also fixing any critical or blocking issues. As the project is open-source under MIT, anyone is welcome to submit pull requests, which will be reviewed and approved by our team.
