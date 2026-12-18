---
uid: direct-lake-entity-updates-reverting
title: Se revierten las tablas y columnas cuyo nombre se ha cambiado en los modelos Direct Lake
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
# Se revierten las tablas y columnas cuyo nombre se ha cambiado en los modelos Direct Lake

Una tabla o columna a la que cambies el nombre en un modelo semántico de Direct Lake recupera el nombre de su origen Lakehouse o Warehouse cuando Power BI sincroniza el esquema del modelo con el origen, a menos que `Name` esté en las [Propiedades modificadas](xref:object-properties-common#changed-properties) del objeto.

## Síntomas

- Una tabla o columna cuyo nombre se ha cambiado en Tabular Editor 3 tiene su nuevo nombre en el modelo guardado.
- Después de una actualización del esquema del modelo semántico en Power BI, el objeto tiene el nombre de la tabla o columna Delta que lee.
- Otras tablas y columnas renombradas en el mismo modelo conservan sus nombres. Esos objetos tienen `Name` en **Propiedades modificadas**.

## Causa

Power BI vincula cada tabla y columna Direct Lake con su origen mediante `SourceLineageTag`. Una sincronización de esquemas sobrescribe el nombre de un objeto emparejado con el nombre de origen, a menos que `Name` esté en la lista `ChangedProperties` del objeto. Tabular Editor 3 no añade entradas a **Changed Properties** cuando se cambia el nombre de un objeto. Microsoft describe las propiedades de linaje en [Etiquetas de linaje para modelos semánticos de Power BI](https://learn.microsoft.com/analysis-services/tom/lineage-tags-for-power-bi-semantic-models).

## Pasos para solucionarlo

1. Selecciona la tabla o columna cuyo nombre se ha cambiado en la vista @tom-explorer-view.
2. En la @properties-view, expande **Propiedades modificadas** en **Metadatos** y marca la casilla junto a `Name`.
3. Repite el proceso en cada tabla y columna que se haya renombrado. Las **Propiedades modificadas** no se pueden editar con varios objetos seleccionados. Para actualizar muchos objetos, ejecuta el script en [Marcar los objetos cuyo nombre se ha cambiado con un script](#mark-renamed-objects-with-a-script).
4. Guarda el modelo.
5. Actualiza el modelo semántico en Power BI.

Un cambio de nombre en el modelo no modifica el origen. Deja `SourceLineageTag` en la tabla y sus columnas, y `EntityName` en la partición, establecidos con los nombres del Lakehouse o Warehouse; por ejemplo, `[dbo].[d_date]` en la tabla.

## Apuntar una tabla a otra tabla de origen

Cuando una tabla Direct Lake lee una tabla Delta distinta, por ejemplo, un acceso directo de OneLake, cambia estas propiedades conjuntamente:

1. Expande **Particiones** debajo de la tabla, selecciona su partición de entidad y establece **Nombre de entidad** con el nombre de la nueva tabla de origen.
2. Selecciona la tabla y establece **Source Lineage Tag** con el nombre de la nueva tabla de origen, en el mismo formato que el valor actual. Si la tabla tiene `[dbo].[d_date]`, escribe `[dbo].[d_date_ship]`.
3. Si el nombre de la tabla en el modelo difiere del nuevo nombre de la tabla de origen, selecciona `Name` en **Propiedades modificadas**.
4. Guarda el modelo.

Las columnas mantienen sus valores `SourceColumn` y `SourceLineageTag`. Si la nueva tabla de origen tiene otros nombres de columna, establece ambas propiedades en cada columna con el nuevo nombre de columna. [Un acceso directo por rol](xref:direct-lake-guidance#one-shortcut-per-role) utiliza estos pasos para las dimensiones de interpretación de roles.

## Marcar los objetos cuyo nombre se ha cambiado con un script

El siguiente script añade `Name` a **Propiedades modificadas** en cada tabla Direct Lake cuyo nombre difiera del `EntityName` de su partición, y en cada columna cuyo nombre difiera de su `SourceColumn`. Las tablas y columnas que tienen los nombres de su origen mantienen sus **Propiedades modificadas** sin cambios.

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

Ejecuta el script en una ventana **C# Script** nueva o guárdalo como una [macro](xref:macros) con **Modelo** como contexto y ejecútalo antes de guardar el modelo. Consulta @csharp-scripts para saber cómo ejecutar un script.
