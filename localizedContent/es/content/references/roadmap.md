---
uid: roadmap
title: Hoja de ruta
author: Morten Lønskov
updated: 2026-12-14
applies_to:
  products:
    - product: Tabular Editor 2
      none: true
    - product: Tabular Editor 3
      full: true
---
# Hoja de ruta de Tabular Editor 3

A continuación se muestra un resumen de las principales novedades que se incluirán en las actualizaciones de Tabular Editor 3 a corto y largo plazo:

# [Próximamente](#tab/upcoming)

**En desarrollo**

- Integración con Git: Vista previa pública del control de código fuente para los metadatos del modelo, directamente en Tabular Editor 3
- Mejoras de Semantic Bridge: interfaz de importación mejorada, compatibilidad con el patrón multifacto
- Mejoras de localización: ampliación de la compatibilidad con idiomas y perfeccionamiento de las traducciones existentes
- Herramientas de IA para la depuración de DAX 
- Uso compartido de macros y reglas de BPA por parte del equipo

**Próximamente**

- Macros integradas
- **Comparación gráfica de modelos**: comparar dos versiones de un modelo y ver los cambios entre ellas - Mejoras en la edición de Power Query (M)
- Propiedades de TOM mostradas como scripts de TMDL y TMSL
- Integración de TE CLI en Tabular Editor 3
- Herramientas de IA para la optimización de consultas

**Futuro**

- Visualizador de contexto de filtro del depurador de DAX
- Fragmentos de código de autocompletado de Daxscilla configurables
- Temas configurables para los editores de código (colores de resaltado de sintaxis)
- Implementación incremental (al estilo de [ALM Toolkit](http://alm-toolkit.com/))
- Mejoras en Acciones de macro, como la aplicación automática en todo el modelo y preferencias para decidir cuáles aplicar

# [Lanzado](#tab/shipped)

Para obtener información detallada sobre cada versión, consulta el [historial completo de versiones](xref:release-history).

**Lanzado en 2026**

- [**Archivos por objeto en carpetas TMDL**](xref:tmdl-per-object-serialization): guarde cada columna, medida, partición y jerarquía en su propio archivo (Edición Enterprise, v28.0.0)
- [**Vistas de propiedades básicas y avanzadas**](xref:properties-view): edita las propiedades que muestra Power BI Desktop en un formulario, junto a la cuadrícula de propiedades completa (vista previa pública, v28.0.0)
- [**Preferencias de fuente**](xref:preferences) - Establezca la fuente y el tamaño de fuente de la interfaz de usuario y de los editores de código (v28.0.0)
- [**Depurador de DAX para UDF de DAX**](xref:dax-debugger): entra en las funciones DAX definidas por el usuario y depura las medidas definidas en una consulta DAX (v28.0.0)
- [**Reglas BPA de seguridad**](xref:built-in-bpa-rules) - Reglas integradas para roles de seguridad a nivel de filas y a nivel de objetos (v28.0.0)
- [**Servidor MCP**](xref:mcp-server): Conecta agentes como Claude Code, GitHub Copilot y Cursor al modelo abierto en Tabular Editor 3 (v3.27.0)
- [**Asistente de IA**](xref:ai-assistant): chatea con un modelo de IA sobre tu modelo semántico y deja que escriba y ejecute scripts de C# (versión preliminar pública en la v3.26.0, disponible de forma general en la v3.27.0)
- [**Indicadores de cambios no guardados**](xref:unsaved-changes): consulta, revierte y restaura los cambios no guardados en el **Explorador TOM** y en la vista **Propiedades** (v3.27.0)
- [**Directivas Enterprise**](xref:policies): controla el Asistente de IA, el servidor MCP y los C# Scripts no seguros mediante directivas de grupo (Edición Enterprise, v3.27.0)
- [**Serialización por archivo para las UDF de DAX**](xref:save-to-folder): guarda cada UDF de DAX en su propio archivo en el formato de carpeta JSON (v3.27.0)
- [**Compilaciones de .NET 10**](xref:system-requirements) - Tabular Editor 3 en .NET 10 para x64 y ARM64 (v3.27.0)
- [**Ejecutar C# Scripts con vista previa**](xref:csharp-scripts#run-c-scripts-with-preview): revise los cambios que un script realiza en el modelo antes de confirmarlos (v3.26.0)
- [**Vista previa de Tabular Editor CLI**](xref:te-cli) - Interfaz de línea de comandos multiplataforma para modelos semánticos (vista previa pública limitada)
- [**Localización**](xref:references-application-language) - Compatibilidad con chino, español (vista previa), japonés, alemán y francés (experimental) (v3.25.0)
- [**Reglas integradas del Best Practice Analyzer**](xref:built-in-bpa-rules) - Conjunto completo de reglas de BPA que cubren el formato, los metadatos, el diseño del modelo, las expresiones DAX y las traducciones (v3.25.0)
- [**Semantic Bridge**](xref:semantic-bridge) - Crea modelos semánticos a partir de las Databricks Metric Views (Edición Enterprise, v3.25.0), con compatibilidad con la especificación de Metric View v1.1, importación de metadatos y traducción de SQL a DAX (v3.26.0, v3.26.2)
- [**Guardar con archivos auxiliares para Fabric**](xref:save-with-supporting-files) - Compatibilidad con archivos .platform y definition.pbism para ajustarse a la estructura del repositorio de Fabric (v3.25.0)
- **Editor de calendario**: interfaz mejorada para administrar objetos de calendario para la inteligencia de tiempo (v3.25.0)
- [**Cuadro de diálogo de actualización avanzada**](xref:advanced-refresh): configura el paralelismo, la fecha de vigencia de la actualización incremental y los [perfiles de anulación de actualización](xref:refresh-overrides) (Edición Business/Edición Enterprise, v3.25.0)

**Lanzado en 2025**

- [**Administrador de paquetes DAX**](xref:dax-package-manager): busca e instala paquetes DAX desde daxlib.org con un solo clic (v3.24.0)
- **Espacios de nombres de UDF**: organización jerárquica de funciones definidas por el usuario con propiedades de espacio de nombres personalizables (v3.24.0)
- **Mejoras en los Cálculos Visuales**: mejor compatibilidad del Editor de DAX con funciones de Cálculo Visual y referencias a columnas Visuales (v3.24.0)
- [**Funciones definidas por el usuario de DAX (UDF)**](xref:udfs): cree y administre funciones DAX reutilizables (v3.23.0)
- [**Calendarios**](xref:calendars): funciones de inteligencia de tiempo basadas en calendarios con una interfaz mejorada (v3.23.0)
- **Compatibilidad con Fabric SQL Databases y Mirrored Databases**: el asistente de importación ahora admite nuevos orígenes de datos de Fabric en los modos Import y Direct Lake (v3.23.0)
- [**Direct Lake en OneLake y SQL**](xref:direct-lake-guidance): compatibilidad completa con los modos de Direct Lake, incluidos el modo mixto y los modelos híbridos (Edición Enterprise, v3.22.0)
- **Autocompletado por palabras**: el Editor de DAX ahora admite búsquedas de varias palabras en el autocompletado (v3.22.0)
- **Mejoras en la vista de diagrama**: iconos del tipo de datos de las columnas, indicadores de relación bidireccional y opciones mejoradas de visualización de tablas (v3.21.0)
- **Copiar scripts de TMDL desde el Explorador TOM**: exporta objetos individuales como TMDL al portapapeles o a un archivo (v3.21.0)
- **Compatibilidad con RLS en el Optimizador de DAX**: ve los resultados del Optimizador de DAX para RLS y expresiones de elementos de cálculo (v3.21.0)
- **Propiedad MetadataSource**: nueva propiedad del objeto Model para que los C# Scripts puedan acceder a la ubicación de los metadatos del modelo (v3.21.0)
- **Mejoras en el editor de C#**: experiencia de edición de código mejorada con un IntelliSense más preciso y búsqueda flexible
- **Compilaciones nativas ARM64**: rendimiento optimizado en procesadores ARM64 (v3.23.0)

**Lanzado en 2024**

- Mejora de variables locales del depurador de DAX
- Integración completa con Direct Lake
- Integración del Optimizador de DAX (vista previa)
- Migración a .Net 8
- Mejora de Pivot Grid
- Mejora de la Consulta DAX
- Compatibilidad con TMDL GA
- Acciones de código
- Disponibilidad general de la integración con el Optimizador de DAX
- Mejoras en la vista de actualización de datos
- Resaltado de Power Query (M)

**Lanzado en 2023**

- Compatibilidad con TMDL como formato de archivo estándar de Guardar en carpeta. (Dependiendo del lanzamiento de TMDL por parte de Microsoft)
- Compatibilidad del Asistente para importar tablas con Databricks (a la espera de que esté disponible el punto de conexión REST para obtener metadatos/esquema)
- Editor de traducción de metadatos (vista que se puede abrir al seleccionar una o varias configuraciones regionales, similar a la herramienta Tabular Translator)
- Editor de perspectivas (vista que se puede abrir al seleccionar una o varias perspectivas, lo que le permite marcar o desmarcar los objetos visibles en esas perspectivas)
- Compatibilidad mejorada con bases de datos Oracle
- Compatibilidad del Asistente para importar tablas con datamarts de Power BI (Use el punto de conexión SQL del datamart)

**Lanzado en 2022**

- Depurador de DAX
- Migración a .NET 6
- Code Assist para C# (autocompletar, información de parámetros, etc.)
- Compatibilidad del Asistente para importar tablas con Snowflake
- Compatibilidad del Asistente para importar tablas con los flujos de datos de Power BI
- Atajos de teclado configurables
- Compatibilidad con funciones de ventana de DAX
- Integración con Git (vista previa privada)

**Lanzado en 2021**

- Asistente para importar tablas
- Versión portátil
- Pivot Grid, Vista previa de tabla y suplantación en la Consulta DAX de un rol o usuario específicos, lo que facilita probar RLS/OLS
- Compatibilidad con Script DAX para grupos de cálculo y elementos de cálculo
- Formato DAX sin conexión

***

## Tabular Editor 2

> [!NOTE]
> Tabular Editor 2 ya no está en fase de desarrollo activo y no recibirá por nuestra parte ninguna incorporación de funciones importantes ni mejoras. Sin embargo, nos comprometemos a mantenerlo actualizado, garantizando la compatibilidad con las nuevas funcionalidades de los modelos semánticos a medida que Microsoft las publique, y también a corregir cualquier incidencia crítica o bloqueante. Como el proyecto es de código abierto bajo la licencia MIT, cualquiera puede enviar pull requests, que nuestro equipo revisará y aprobará.
