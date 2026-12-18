---
uid: direct-lake-entity-updates-reverting
title: Se revierten las tablas y columnas cuyo nombre se ha cambiado en los modelos Direct Lake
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
# Se revierten las tablas y columnas cuyo nombre se ha cambiado en los modelos Direct Lake

Una actualización del esquema en Power BI sincroniza un modelo semántico Direct Lake con su Lakehouse o Warehouse. Devuelve a una tabla cuyo nombre se ha cambiado el nombre de su tabla de origen, a menos que `Name` esté en las [Propiedades modificadas](xref:object-properties-common#changed-properties) de la tabla, y sustituye cada tabla o columna cuya [etiqueta de linaje de origen](xref:object-properties-common#source-lineage-tag) no coincida con un objeto del origen.

## Síntomas

- Después de una actualización del esquema en Power BI, una tabla a la que cambiaste el nombre en Tabular Editor 3 vuelve a tener el nombre de su tabla Delta de origen.
- Después de una actualización del esquema, una columna a la que ha cambiado el nombre vuelve a tener el nombre de su columna de origen, y las medidas, las relaciones y los elementos visuales de los informes que utilizaban la columna muestran errores.
- En el modelado web, **Editar tablas** muestra una tabla que está en el modelo como no seleccionada, y **Confirmar** elimina la tabla del modelo.
- En la edición en tiempo real de Power BI Desktop, **Actualizar > Esquema** falla con el mensaje «Se ha producido un error al cargar en el modelo». Los detalles del error indican lo siguiente: «No se ha encontrado en el esquema de origen una tabla Direct Lake seleccionada con la etiqueta de linaje de origen '[Sales]'».

## Causa

Se ejecuta una actualización del esquema cuando seleccionas **Editar tablas > Confirmar** o **Actualizar > Esquema** en el modelado web, o **Actualizar > Esquema** en la edición en vivo de Power BI Desktop. Una actualización de datos, una actualización XMLA y una actualización programada no sincronizan el esquema. Microsoft describe las propiedades de linaje en [Etiquetas de linaje para modelos semánticos de Power BI](https://learn.microsoft.com/analysis-services/tom/lineage-tags-for-power-bi-semantic-models).

La actualización del esquema hace coincidir cada tabla y columna con el origen a través de `SourceLineageTag`:

| Objeto | La etiqueta de linaje de origen coincide | La etiqueta de linaje de origen no coincide |
|---|---|---|
| Tabla | La tabla adopta el nombre de la tabla de origen, a menos que `Name` esté en **Propiedades modificadas**. | El modelado web elimina la tabla. La edición en tiempo real de Power BI Desktop no consigue actualizar el esquema. |
| Columna | La columna conserva su nombre. | Se elimina la columna y se añade una nueva columna con el nombre de la columna de origen. |

En una tabla, Power BI espera el esquema y el nombre de la tabla de origen, con las mayúsculas y minúsculas del origen, por ejemplo, `[dbo].[Sales]`. Un Lakehouse sin esquemas utiliza `[dbo]`. En una columna, Power BI espera el nombre de la columna de origen.

Tabular Editor 3 no añade entradas a **Changed Properties** cuando se cambia el nombre de un objeto. Cuando importas una tabla de una Lakehouse sin esquemas, Tabular Editor 3 establece `SourceLineageTag` como el nombre de la tabla sin esquema, por ejemplo, `[Sales]`, y Power BI no coincide con ese valor.

## Pasos para solucionarlo

1. Selecciona cada tabla cuyo nombre se haya cambiado en la vista @tom-explorer-view. En la @properties-view, expande **Propiedades modificadas** en **Metadatos** y marca la casilla junto a `Name`. Las **Propiedades modificadas** no se pueden editar con varios objetos seleccionados.
2. Selecciona cada tabla y comprueba que **Etiqueta de linaje de origen** contenga el esquema y el nombre de su tabla de origen, por ejemplo, `[dbo].[Sales]`. Usa `[dbo]` cuando el Lakehouse no use esquemas.
3. Comprueba que la **etiqueta de linaje de origen** de cada columna tenga el mismo valor que **Columna de origen**.
4. Guarda el modelo antes de la próxima actualización del esquema en Power BI.

Para actualizar muchas tablas y columnas, ejecuta el script en [Corregir las tablas renombradas y las etiquetas de linaje con un script](#fix-renamed-tables-and-lineage-tags-with-a-script) antes del paso 4.

Si una actualización del esquema ya ha sustituido una columna, el modelo tendrá una nueva columna con el nombre de origen. Cambia el nombre de la nueva columna y corrige las medidas, las relaciones y los elementos visuales del informe que utilizaban la columna anterior.

## Apuntar una tabla a otra tabla de origen

Cuando una tabla Direct Lake lee una tabla Delta distinta, por ejemplo, un acceso directo de OneLake, cambia estas propiedades conjuntamente:

1. Expande **Particiones** debajo de la tabla, selecciona su partición de entidad y establece **Nombre de entidad** con el nombre de la nueva tabla de origen.
2. Selecciona la tabla y establece **Source Lineage Tag** con el nombre de la nueva tabla de origen, en el mismo formato que el valor actual. Si la tabla tiene `[dbo].[d_date]`, escribe `[dbo].[d_date_ship]`.
3. Si el nombre de la tabla en el modelo difiere del nuevo nombre de la tabla de origen, selecciona `Name` en **Propiedades modificadas**.
4. Guarda el modelo.

Las columnas mantienen sus valores `SourceColumn` y `SourceLineageTag`. Si la nueva tabla de origen tiene otros nombres de columna, establece ambas propiedades en cada columna con el nuevo nombre de columna. [Un acceso directo por rol](xref:direct-lake-guidance#one-shortcut-per-role) utiliza estos pasos para las dimensiones de interpretación de roles.

## Corregir las tablas cuyo nombre se ha cambiado y las etiquetas de linaje con un script

El siguiente script se ejecuta en las tablas de Direct Lake del modelo. Añade `Name` a **Propiedades modificadas** en cada tabla cuyo nombre difiere del `EntityName` de su partición, establece `SourceLineageTag` en cada tabla en el esquema y el nombre de su tabla de origen, y establece `SourceLineageTag` en cada columna en su `SourceColumn`.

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

Ejecuta el script en una ventana **C# Script** nueva o guárdalo como una [macro](xref:macros) con **Modelo** como contexto y ejecútalo antes de guardar el modelo. Consulta @csharp-scripts para saber cómo ejecutar un script.
