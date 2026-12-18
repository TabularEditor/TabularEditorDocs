---
uid: preferences
title: Control de las preferencias
author: Morten Lønskov
updated: 2026-11-13
applies_to:
  products:
    - product: Tabular Editor 2
      none: true
    - product: Tabular Editor 3
      editions:
        - edition: Desktop
          full: true
        - edition: Business
          full: true
        - edition: Enterprise
          full: true
---
# Preferencias de Tabular Editor 3

El cuadro de diálogo Preferencias controla la interfaz de usuario de Tabular Editor 3, los formatos de archivo, la conectividad, la navegación por los datos, las funciones de IA y el comportamiento del editor.

Este artículo describe los cuadros de diálogo de Preferencias de Tabular Editor 3 y los ajustes que puede controlar a través de ellos.

Para acceder al cuadro de diálogo de preferencias, vaya a **Herramientas > Preferencias**.

> [!NOTE]
> Todas las preferencias de Tabular Editor se almacenan para cada perfil de usuario de Windows, en la carpeta `%localappdata%\TabularEditor3`. Es posible migrar su configuración a otro equipo simplemente copiando el contenido de esta carpeta.

> [!TIP]
> Utilice el cuadro de búsqueda situado en la parte superior del cuadro de diálogo Preferencias para encontrar rápidamente ajustes específicos.

## Tabular Editor > Power BI

![Página de preferencias de Power BI](~/content/assets/images/pref-power-bi.png)

### Power BI Desktop

**Permitir operaciones de modelado no compatibles (anteriores a junio de 2025, no se recomienda)** (deshabilitado): Se aplica únicamente a las versiones de Power BI Desktop anteriores a junio de 2025, que restringen las operaciones de modelado que puede realizar una herramienta externa. Cuando está marcada, todas las propiedades de TOM están disponibles para su edición mientras Tabular Editor 3 está conectado a dicha versión, incluidos los cambios que Power BI Desktop no admite. Esta configuración no tiene ningún efecto en Power BI Desktop de junio de 2025 o posterior.

### Servicio Power BI

**URL base de la API** (`https://api.powerbi.com`): La URL base de la API REST de Power BI, a la que Tabular Editor llama cuando lista las áreas de trabajo a las que tiene acceso, por ejemplo, cuando importa tablas desde flujos de datos de Power BI. La lista también ofrece los puntos de conexión de la nube soberana `https://api.powerbigov.us`, `https://api.high.powerbigov.us`, `https://api.mil.powerbigov.us`, `https://api.powerbi.de` y `https://api.powerbi.cn`, y puedes escribir otra URL.

**Autenticación predeterminada** (Integrada): El modo de autenticación utilizado de forma predeterminada cuando te conectas a un punto de conexión XMLA de Power BI o Fabric o a Azure Analysis Services: **Integrada**, **Microsoft Entra MFA** o **Nombre de usuario y contraseña**.

### Preferencias de conjunto de datos

**Ocultar advertencias de fecha/hora automática** (deshabilitado): Oculta las advertencias que el analizador DAX genera para las tablas de fechas que Power BI Desktop añade cuando su opción de fecha/hora automática está habilitada. Las expresiones DAX de estas tablas no siguen las prácticas recomendadas.

**Salto de línea en la primera línea de DAX** (deshabilitado): Haga que el primer carácter de cada expresión DAX que edite sea un salto de línea, lo que mantiene la expresión legible en la barra de fórmulas de Power BI Desktop. Se aplica únicamente a los modelos semánticos de Power BI.

**Solo para expresiones DAX de varias líneas** (habilitado): Disponible mientras esté marcada la opción **Salto de línea en la primera línea de DAX**. Añade el salto de línea solo a las expresiones que ocupen más de una línea.

## Tabular Editor > Configuración del proxy

![Página de preferencias de configuración de proxy](~/content/assets/images/pref-proxy-settings.png)

Configura el servidor proxy que Tabular Editor usa para las solicitudes web. Consulta @proxy-settings para la solución de problemas.

### Configuración del proxy

**Tipo de proxy** (Ninguno):

- **Ninguno**: Conectar sin proxy
- **Sistema**: usar el proxy configurado en Windows
- **Personalizado**: Usar el proxy configurado en la sección **Proxy personalizado**

### Proxy personalizado

Esta configuración está disponible cuando el **Tipo de proxy** es **Personalizado**.

**Dirección del proxy**: La dirección del servidor proxy, por ejemplo, `http://proxy.company.com:8080`.

**Usar credenciales predeterminadas** (habilitado): Autentícate en el proxy con tus credenciales de Windows, [el mismo comportamiento que en Power BI Desktop](https://learn.microsoft.com/power-bi/connect-data/desktop-troubleshooting-sign-in#using-default-system-credentials-for-web-proxy).

**Nombre de usuario** y **Contraseña**: Las credenciales para la autenticación del proxy. Disponible cuando la opción **Usar credenciales predeterminadas** está desactivada. La contraseña se almacena cifrada.

### Omisión de proxy

Esta configuración se aplica cuando el **Tipo de proxy** es **Personalizado**.

**Omitir en local** (habilitado): Envía las solicitudes a las direcciones locales directamente, sin pasar por el proxy.

**Lista de omisión**: Direcciones que omiten el proxy, separadas por puntos y coma.

## Tabular Editor > Operaciones de modelado

![Página de preferencias de Operaciones de modelado](~/content/assets/images/pref-modeling-operations.png)

### Corrección de fórmulas

**Corrección automática de fórmulas DAX** (habilitado): Actualiza las expresiones DAX que hacen referencia a un objeto cuando cambias su nombre.

### Operaciones del portapapeles

**Incluir traducciones de metadatos al copiar objetos** (habilitado): Incluye las traducciones de metadatos del objeto cuando lo copia al portapapeles.

**Incluir pertenencia a perspectiva al copiar objetos** (habilitado): Incluir las perspectivas a las que pertenece el objeto cuando lo copia al portapapeles.

**Incluir RLS al copiar tablas** (habilitado): Incluye las expresiones de seguridad a nivel de filas de la tabla de todos los roles cuando copies una tabla al portapapeles.

**Incluir OLS al copiar tablas/columnas** (habilitado): Incluya la configuración de seguridad a nivel de objetos de todos los roles cuando copie una tabla o columna al portapapeles.

**Corregir referencias de tabla al pegar/duplicar** (habilitado): Cuando pegue o duplique una tabla, actualice las referencias a esa tabla en las expresiones DAX de sus objetos con el nuevo nombre de tabla.

### Herencia de pertenencia a perspectivas

**Heredar la pertenencia de la tabla cuando se crea un objeto en una tabla** (deshabilitado): Los objetos nuevos se añaden a las perspectivas seleccionadas actualmente. Si se selecciona, un nuevo objeto también se une a las perspectivas a las que pertenece su tabla.

**Heredar la pertenencia de la tabla cuando se pega/mueve un objeto a una tabla** (desactivado): Cuando está marcado, un objeto que se pega o se mueve a una tabla adopta la pertenencia a la perspectiva de esa tabla. Si se desmarca, su pertenencia a las perspectivas permanece sin cambios.

**Cuando se agrega una tabla a una perspectiva, también agregar todos los objetos secundarios a esa perspectiva** (habilitado): Agregar las columnas, las medidas y las jerarquías de la tabla a una perspectiva junto con la tabla.

**Cuando se quita una tabla de una perspectiva, también quitar todos los objetos secundarios de esa perspectiva** (habilitado): Quitar las columnas, las medidas y las jerarquías de la tabla de una perspectiva junto con la tabla.

## Tabular Editor > Actualizaciones y comentarios

![Preferencias de actualizaciones y comentarios](~/content/assets/images/pref-updates-and-feedback.png)

### Actualizaciones

**Mostrar página «Primeros pasos» en actualizaciones** (habilitada): cuando está marcada, la página **Primeros pasos** se abre automáticamente la primera vez que ejecutas Tabular Editor después de que se haya actualizado. Aparece **en las actualizaciones**, no en cada inicio. Puedes abrirla en cualquier momento desde **Ayuda > Introducción**.

**Buscar actualizaciones al iniciar** (habilitado): Busca una nueva versión cuando se inicia la aplicación.

**Solo actualizaciones principales** (desactivada): Cuando está marcada, solo las actualizaciones de versiones principales activan notificaciones. Se ignoran las actualizaciones menores y los parches. Este ajuste solo está disponible cuando la opción **Buscar actualizaciones al iniciar** está marcada.

Debajo de estas opciones, la página muestra la versión que estás usando, por ejemplo, **Versión actual: v28.0.0**, y un botón **Buscar actualizaciones** que realiza la comprobación de inmediato. Después de una comprobación, la línea añade **Está usando la última versión.** o la versión que está disponible. Si está activada la opción **Solo actualizaciones principales**, la versión más reciente se refiere a la última versión principal.

### Gestionado por tu organización

Cuando un administrador ha configurado [políticas](xref:policies), se añade a esta página una sección de solo lectura, **Gestionado por su organización**, en la que se enumeran todos los valores de las políticas que Tabular Editor ha encontrado, como `Name = value`. Pase el cursor sobre una entrada para ver de qué clave de registro y de qué colmena procede.

Un valor que Tabular Editor no ha podido interpretar se muestra con un marcador `(invalid)` en lugar de omitirse. Ese marcador es la forma más rápida de encontrar el error tipográfico que hay detrás de una política que parece no hacer nada, así que compruebe primero aquí si una política no está surtiendo efecto.

La sección no aparece cuando no se aplica ninguna directiva. Los ajustes que una política bloquea o limita se muestran en modo de solo lectura en otra parte de este cuadro de diálogo y en el cuadro de diálogo **Herramientas > Servidor MCP...**, con una información sobre herramientas que así lo indica.

### Datos de uso y comentarios

**Ayudar a mejorar Tabular Editor recopilando datos de uso anónimos** (habilitado): Los datos no contienen ninguna información de identificación personal, ni ninguna información sobre la estructura o el contenido de sus modelos de datos. Desmárcala para no participar en la telemetría.

**Enviar informes de errores** (habilitado): En caso de bloqueos, Tabular Editor muestra una opción para enviar un informe de bloqueo cuando esta opción está marcada.

## Tabular Editor > Interfaz de usuario

Controle las barras de herramientas y los menús, qué parte de la ubicación de origen del modelo se muestra, el diseño de las ventanas, el idioma, la accesibilidad, las fuentes y las listas de elementos recientes.

![Página de preferencias de la interfaz de usuario con la sección Fuentes](~/content/assets/images/pref-user-interface.png)

### Barras de herramientas y menús

**Mostrar barras de herramientas en ventanas flotantes** (habilitado): Muestra las barras de herramientas en los documentos y las vistas que desacople en ventanas flotantes.

**Ocultar barras de herramientas inactivas** (habilitado): Oculta las barras de herramientas que no se aplican al documento o a la vista activos.

**Ocultar menús inactivos** (habilitado): Oculta los [menús dinámicos](xref:user-interface#dynamic-menus-context-dependent) que no se aplican al documento o a la vista activos.

**Ocultar número de versión** (deshabilitado): Oculta el número de versión, por ejemplo, **v28.0.0**, de la barra de título, que entonces mostrará **Tabular Editor 3**.

**Detalle de la fuente del modelo** (Ruta completa): Establezca qué parte de la ubicación de origen del modelo cargado aparece en la barra de título, en el elemento de conexión de la barra de estado, en las descripciones emergentes de las pestañas de los documentos y en el texto que aparece al pasar el cursor por los menús de archivos y modelos recientes:

- **Ruta completa**: el nombre del modelo con su ruta completa, servidor o ubicación del espacio de trabajo.
- **Solo nombre**: el nombre del archivo, el nombre de la carpeta o el nombre de la base de datos, sin rutas ni nombres de servidores.
- **Oculto**: ni el nombre del modelo ni su ubicación. La barra de título muestra **Modelo cargado** y la barra de estado muestra **Conectado** cuando está conectado a un servidor.

Los agentes conectados a través del @mcp-server reciben el título del modelo en el mismo nivel. Si seleccionó **Ocultar detalles de origen del modelo** en una versión anterior, este ajuste estará **Oculto**.

### Buscar y reemplazar

**Opacidad del cuadro de diálogo cuando está inactivo** (70 %): Opacidad del cuadro de diálogo **Buscar y reemplazar** cuando no tiene el foco.

### Diseño

**Recordar si la ventana está maximizada** (habilitado): Restaura el estado maximizado de la ventana principal cuando se inicia Tabular Editor 3.

**Recordar posición y tamaño de la ventana** (habilitado): Restaura la posición y el tamaño de la ventana principal cuando se inicia Tabular Editor 3.

### Idioma

**Idioma de la interfaz de usuario** (inglés): El idioma de la interfaz de usuario. Reinicie Tabular Editor 3 para aplicar un cambio.

### Accesibilidad

**Modo daltonismo** (desactivado): Marque los objetos añadidos desde el último guardado en color turquesa donde, de otro modo, serían verdes, en los indicadores de cambios del **Explorador TOM** y en la vista de comparación de modelos. Consulte @accessibility.

### Fuentes

Los cambios de fuente se aplican al reiniciar Tabular Editor 3. Aparece el mensaje **Es necesario reiniciar** cuando haces clic en **OK**.

**Fuente de la interfaz de usuario** (predeterminada del idioma): La fuente de los menús, las ventanas de herramientas, los cuadros de diálogo, las cuadrículas, los cuadros de mensaje, las descripciones emergentes del editor de código y el chat del Asistente de IA. La lista muestra solo las fuentes instaladas en el equipo. **Predeterminada del idioma**: utiliza Segoe UI, Microsoft YaHei UI para el chino y Yu Gothic UI para el japonés.

**Tamaño de fuente de la interfaz de usuario** (9 pt): El tamaño del texto de los mismos elementos, de 8 pt a 14 pt.

**Tamaño de fuente del editor de código** (10 pt): Tamaño del texto en los editores de DAX, M, SQL y C# y en los cuadros de código de los cuadros de diálogo, de 8 pt a 14 pt. Ctrl+rueda del ratón aplica zoom a un editor durante la sesión actual, y **Editar > Restablecer zoom** lo devuelve a este tamaño.

Si se establece una fuente o un tamaño en `TabularEditor3.dll.config`, la primera entrada de la lista de fuentes mostrará **Predeterminado** con esa fuente, y la configuración seguirá aplicándose hasta que la cambies aquí.

### Elementos recientes

**Usar rutas de archivo compactas** (habilitado): Acorta las rutas de archivo largas en los menús de archivos y modelos recientes. Con **Detalle de origen del modelo** establecido como **Ruta completa**, también se acorta la parte de la ubicación de la barra de título.

**Número de archivos recientes mostrados** (10): El número máximo de archivos en el menú de archivos recientes, hasta 50.

**Número de modelos recientes mostrados** (10): El número máximo de modelos en el menú de modelos recientes, hasta 50.

**Número de servidores recientes mostrados** (10): El número máximo de servidores en la lista **Servidor** cuando se conecta a un modelo semántico, hasta 50. Los servidores anclados no se cuentan y siempre permanecen en la lista. Consulta @xmla-as-connectivity.

**Borrar archivos recientes**, **Borrar modelos recientes**, **Borrar servidores recientes** y **Borrar todos los elementos recientes**: Borra las listas correspondientes. **Borrar servidores recientes** y **Borrar todos los elementos recientes** conservan los servidores anclados y sus ajustes guardados.

## Tabular Editor > Explorador TOM

![Configuración del Explorador TOM](~/content/assets/images/unsaved-changes/preferences.png)

Controle cómo presenta el modelo el Explorador TOM (Tabular Object Model) y qué sucede con los objetos que elimina.

Los botones de activación que deciden qué tipos de objetos aparecen en el árbol, como medidas, columnas, jerarquías, particiones, carpetas de visualización y objetos ocultos, no son preferencias. Se encuentran en la barra de herramientas @tom-explorer-view, donde puede cambiarlos por modelo sin abrir este cuadro de diálogo.

### Visualización y filtrado

**Usar grupos de tablas** (habilitado): Agrupe sus tablas en el Explorador TOM, por ejemplo, para mantener separados los grupos de cálculos, las dimensiones y las tablas de hechos. Tabular Editor registra el grupo de una tabla en una anotación en la propia tabla, de modo que la agrupación viaja con el modelo. Es interna a Tabular Editor: ninguna otra herramienta cliente, incluido Power BI Desktop, la muestra. Consulte @table-groups.

**Mostrar rama completa** (desactivado): Cuando filtra el árbol, Tabular Editor muestra los objetos que coinciden con su cadena de filtro junto con sus elementos principales. Habilite esta opción para mostrar también todos los elementos secundarios de una coincidencia, independientemente de que los elementos secundarios coincidan o no con la cadena.

**Resaltar relaciones** (habilitado): Resalta las relaciones que involucran la tabla o columna que has seleccionado, para que puedas ver de un vistazo a qué está unida una columna.

### Cambios sin guardar

Estos ajustes controlan cómo se indican los [cambios sin guardar](xref:unsaved-changes) en el Explorador TOM y en la vista Propiedades.

**Marcar objetos con cambios no guardados** (habilitado): Resalta los objetos en el Explorador TOM que difieren de la última versión guardada del modelo, usando una fila coloreada y una insignia en el icono del objeto: naranja para los objetos editados, verde para los objetos añadidos y rojo para los objetos eliminados. Las tablas, las carpetas y los grupos que contienen objetos modificados se rellenan con un sombreado. Cuando está desactivada, los objetos eliminados siguen siendo visibles según la configuración que se indica a continuación, y el filtro de la barra de herramientas **Mostrar cambios** sigue funcionando. Use el **Modo daltonismo** en **Interfaz de usuario > Accesibilidad** para marcar los objetos añadidos en color azul verdoso en lugar de verde.

**Mantener visibles los objetos eliminados** (hasta que se guarde el modelo): cuánto tiempo permanecen visibles los objetos eliminados en el Explorador TOM, tachados, en el lugar donde solían estar. Haga clic con el botón derecho en un objeto eliminado y elija **Restaurar** para recuperarlo. Opciones:

- **Nunca**: Los objetos eliminados desaparecen del Explorador TOM de inmediato.
- **Hasta que se guarde el modelo**: Los objetos eliminados se tratan como cambios sin guardar y desaparecen cuando se guarda el modelo.
- **Hasta que se cierre el modelo**: Los objetos eliminados permanecen visibles y se pueden restaurar durante toda la sesión de edición, incluso después de guardar el modelo.

**Reunir los objetos eliminados bajo un nodo «Objetos eliminados»** (deshabilitado): Mostrar los objetos eliminados de una tabla, jerarquía, rol o grupo de tablas juntos bajo un único nodo **Objetos eliminados** al final de su contenedor, en lugar de cada uno donde solía estar. Haga clic con el botón derecho en el nodo y elija **Restaurar** para recuperarlos todos a la vez.

**Marcar las propiedades con cambios sin guardar en el panel Propiedades** (activado): Resalta en la vista de propiedades aquellas que difieren de la última versión guardada del modelo, mediante una fila sombreada en la pestaña **Avanzado** y un campo sombreado con un icono de cambio en la pestaña **Básico**. Cuando está deshabilitado, el filtro **Mostrar cambios** de la barra de herramientas en la vista de propiedades sigue funcionando.

### Eliminar

**Mostrar siempre las advertencias de eliminación** (deshabilitado): le pide que confirme cada eliminación de objetos. Cuando está desactivada, solo aparece una confirmación para las eliminaciones de varios objetos y para los objetos a los que hacen referencia otros objetos.

> [!NOTE]
> Todas las operaciones de eliminación en Tabular Editor 3 se pueden deshacer pulsando CTRL+Z.

### Localización

Estos ajustes determinan la cadena de formato que escribe Tabular Editor cuando elige el formato numérico **Moneda** para un objeto en el panel Propiedades.

**Moneda predeterminada** (inglés (Estados Unidos)): la convención de formato en la que se basa la cadena de formato de moneda. Elija la configuración regional cuyo símbolo de moneda, separador decimal y agrupación de dígitos desee.

**Usar un símbolo de moneda personalizado** (desactivado): Proporcione su propio símbolo en lugar de tomar uno de la configuración regional anterior. Los tres ajustes siguientes solo se aplican cuando esta opción está marcada.

**Símbolo de moneda personalizado**: El símbolo que se usará. Introduzca el símbolo por sí solo, sin el número; los espacios en blanco se ignoran.

**Posición del símbolo de moneda personalizado** (Antes del número): Si el símbolo va antes o después del valor numérico.

**Poner un espacio entre el número y el símbolo** (deshabilitado): Separe el símbolo del valor numérico con un espacio.

## Tabular Editor > Depurador de DAX

![Página de preferencias del Depurador de DAX](~/content/assets/images/pref-dax-debugger.png)

Controle lo que enumera el [Depurador de DAX](xref:dax-debugger) y cómo abre los valores inspeccionados.

### Variables locales

**Incluir argumentos de función** (habilitado): Muestra los argumentos de las llamadas a funciones en la vista **Locals**.

**Incluir expresiones de tabla** (deshabilitado): Muestra las subexpresiones que devuelven una tabla en la vista **Locals**.

**Usar inspector emergente** (habilitado): Al hacer clic en la lupa junto a un valor de **Locals**, se muestra el resultado en un cuadro de diálogo. Cuando está deshabilitado, el resultado se abre en una nueva consulta DAX.

### Vigilancia

**Usar inspector emergente** (desactivado): Al hacer clic en la lupa junto a un valor de **Watch**, se muestra el resultado en un cuadro de diálogo. Cuando está deshabilitado, el resultado se abre en una nueva consulta DAX.

### Consultas DAX

**Preguntar antes de editar una consulta DAX que se está depurando** (habilitado): Al escribir en una consulta DAX que se está depurando, aparece el mensaje **¿Desea detener la depuración?**. Cuando está deshabilitado, al escribir en la consulta, la depuración se detiene sin que aparezca el mensaje. Al seleccionar **No volver a preguntar** en el «prompt», se desactiva esta opción.

## Tabular Editor > Versiones preliminares públicas

![Página de preferencias de las versiones preliminares públicas](~/content/assets/images/pref-public-previews.png)

Las versiones preliminares públicas son características que puede probar antes de que sean definitivas. Pueden cambiar antes de su lanzamiento, en función de sus comentarios. Cada una está desactivada hasta que la actives aquí.

**Vista de propiedades básicas** (deshabilitada): Muestra las pestañas **Básicas** y **Avanzadas** en la [vista de propiedades](xref:properties-view). **Básico** muestra las propiedades que muestra Power BI Desktop, en forma de formulario, y **Avanzado** muestra todas las propiedades. Cuando está deshabilitada, la vista de propiedades muestra únicamente la cuadrícula de propiedades.

**Pestaña de la vista de propiedades** (Básico): La pestaña que muestra la vista de propiedades mientras está habilitada la **vista de propiedades básicas**. Solo está disponible mientras esté habilitada la **vista de propiedades básicas**. Al hacer clic en una pestaña de la vista de propiedades también se cambia esta configuración.

## Tabular Editor > Teclado

![La página de preferencias del teclado](~/content/assets/images/keyboard-mappings.png)

Configure los accesos directos de teclado para todos los comandos de Tabular Editor. Utiliza la función de búsqueda para encontrar rápidamente comandos específicos y asignar o modificar sus atajos de teclado para que coincidan con tu flujo de trabajo preferido.

<a name="miscellaneous"></a>

## Tabular Editor > Varios

![La página de preferencias de Miscelánea](~/content/assets/images/pref-miscellaneous.png)

### Sincronización de metadatos

Estas configuraciones controlan cómo gestiona Tabular Editor 3 los metadatos del modelo que cambian fuera de la aplicación. Las tres primeras se aplican a un modelo cargado desde una base de datos en una instancia de Analysis Services y utilizan una traza de Analysis Services. **Recargar automáticamente desde el disco (recarga en caliente)** se aplica a un modelo cargado desde un archivo o una carpeta y supervisa esos archivos.

**Advertir cuando los metadatos locales estén desincronizados con el modelo implementado** (habilitado): Muestra una barra de información cuando haya cambios locales en el modelo que no haya guardado en Analysis Services. La barra desaparece cuando guarda (**Ctrl+S**).

**Hacer seguimiento de los cambios externos en el modelo** (habilitado): Inicie un seguimiento en una instancia local de Analysis Services, como el proceso msmdsrv.exe de Power BI Desktop, y actualice el Tabular Object Model local y las vistas de exploración de datos cuando otra herramienta modifique el modelo.

**Actualizar automáticamente los metadatos locales del Tabular Object Model** (habilitado): Disponible mientras esté marcada la opción **Hacer seguimiento de los cambios externos en el modelo**. Actualiza los metadatos del modelo local cuando se detecta un cambio externo. Si tienes cambios locales que no has guardado, se te preguntará antes de sobrescribirlos.

**Recargar automáticamente desde el disco (recarga en caliente)** (habilitada): Supervisa los archivos de metadatos desde los que se cargó el modelo y vuelve a cargarlo cuando otra aplicación, como un agente de IA, un script u otro editor, los modifique. Se aplica a un modelo cargado desde un archivo `.bim` o desde una carpeta, y funciona independientemente de **Hacer seguimiento de los cambios externos en el modelo**. Si el modelo tiene cambios sin guardar, un mensaje te pregunta qué copia quieres conservar. Consulta [Recarga automática desde disco](xref:auto-reload).

**Limpiar trazas huérfanas de Tabular Editor**: Elimina las trazas de Analysis Services que otras instancias de Tabular Editor dejaron en el servidor, por ejemplo, después de que Tabular Editor 3 se cerrara inesperadamente. El botón y una línea que indica el número de seguimientos solo aparecen cuando la instancia conectada de Analysis Services tiene dichos seguimientos.

### Best Practice Analyzer

**Buscar violaciones de mejores prácticas en segundo plano** (habilitado): Ejecuta el Analizador de mejores prácticas en un subproceso en segundo plano cada vez que cambia el modelo. Si la desmarcas, ejecuta el análisis desde la ventana **Best Practice Analyzer**. En modelos grandes o con reglas complejas, el análisis en segundo plano ralentiza la edición.

**Habilitar reglas de mejores prácticas integradas** (habilitado en las nuevas instalaciones): Active o desactive las reglas integradas del Best Practice Analyzer. Las reglas cubren la prevención de errores, el rendimiento, el mantenimiento, las convenciones de nomenclatura, el formato, el diseño del modelo, la gobernanza y la seguridad. Consulta @built-in-bpa-rules.

### Notificaciones

**Mostrar una notificación cuando se complete la actualización de datos** (habilitado): Muestra una notificación cuando finaliza una operación de actualización de datos.

### Scripts DAX

**Usar comentarios como separadores** (habilitado): Inserta comentarios en los scripts DAX generados para que sean más fáciles de leer.

**Ordenar elementos con script alfabéticamente** (deshabilitado): Ordena alfabéticamente los objetos de un Script DAX generado a partir de una selección de varios objetos. Cuando está desactivado, el script sigue el orden de selección.

## Funciones de IA

La página principal contiene los dos ajustes que se aplican a todas las funciones de IA, tanto al chat como al [servidor MCP](xref:mcp-server).

**Buscar actualizaciones de la base de conocimientos al iniciar** (habilitado): El Asistente de IA busca una copia local de la documentación de Tabular Editor. Cuando está marcada esta opción, Tabular Editor busca una copia más reciente al iniciar y la descarga si hay una disponible. Esta es la única solicitud saliente que cualquier función de IA realiza por sí sola.

**Registro de auditoría**: **Abrir carpeta de auditoría** abre el registro de este ordenador sobre lo que hicieron el asistente de IA y el servidor MCP: decisiones sobre permisos, qué herramientas se invocaron y cómo terminó cada una, y el texto completo de cualquier script que se ejecutó o se entregó para su revisión. Las indicaciones, las respuestas y los valores de los datos nunca se registran. El registro es una función de la Edición Enterprise: en las ediciones Desktop y Business no se registra nada y el botón no se muestra. Consulta @ai-audit-log.

## Funciones de IA > Asistente de IA

Configuración de conexión para el chat del asistente de IA. La página secundaria **Proveedor de IA** se muestra aquí. Consulta @ai-assistant para saber qué necesita cada proveedor.

**Elegir proveedor** (Ninguno): Con qué proveedor de IA se comunica el chat: **OpenAI**, **Anthropic**, **Azure OpenAI** o **Personalizado (compatible con OpenAI)**. Los campos siguientes cambian según su elección. Un administrador puede bloquear esto para que solo se pueda usar un único proveedor o reducir la lista mediante una directiva.

**URL base** / **Punto de conexión del servicio**: A dónde se envían las solicitudes. OpenAI y Anthropic proporcionan un valor predeterminado y el campo es opcional. Azure OpenAI y Personalizado no tienen ningún valor predeterminado, por lo que se requiere un punto de conexión.

**Clave de API**: Tu propia clave para el proveedor elegido. Se almacena cifrada en este equipo en `Preferences.json`. Tabular Editor no incluye ninguna clave integrada y nunca actúa como proxy de tus solicitudes.

**ID de organización de OpenAI** e **ID de proyecto de OpenAI**: Opcionales y solo se muestran para el proveedor OpenAI. Úsalos cuando tu cuenta de OpenAI facture o determine el uso por organización o proyecto.

**Nombre del modelo** (**Despliegue** para Azure OpenAI): Qué modelo se va a usar. En el caso de OpenAI y Anthropic, se trata de un menú desplegable que se rellena a partir de un catálogo en línea, por lo que está vacío hasta que el catálogo se haya descargado una vez en este equipo. En Azure OpenAI, el campo se denomina **Despliegue** y adopta el nombre que le dio al despliegue, que no es necesariamente el nombre del modelo subyacente. Si lo deja en blanco, se utilizará el valor predeterminado del proveedor, excepto en el caso de Azure OpenAI y Personalizado, que no tienen ninguno.

## Funciones de IA > Asistente de IA > Preferencias

Cómo se comporta el chat. Consulta @ai-assistant para obtener más detalles sobre cada grupo.

### Visualización del chat

**Mostrar indicador del contexto de la selección** (habilitado): Muestra qué objeto del modelo está seleccionado actualmente encima del chat, para que puedas ver qué considerará el asistente como contexto.

**Mostrar indicador de instrucciones personalizadas** (habilitado): muestra qué [instrucciones personalizadas](xref:ai-assistant#custom-instructions) se aplicaron encima de cada respuesta.

**Mostrar indicador de búsqueda en la base de conocimientos** (habilitado): muestra el progreso mientras el asistente busca en la base de conocimientos.

### Compactación del contexto

**Compactación automática** (habilitada): Resume automáticamente la parte más antigua de una conversación a medida que se acerca al límite de contexto del modelo, de modo que una conversación larga pueda continuar.

**Umbral de compactación automática %** (80): Indica el grado de llenado de la ventana de contexto antes de que se ejecute la compactación, expresado como porcentaje de la ventana de contexto del modelo seleccionado. Los valores fuera del rango de 50 a 100 no tienen ningún efecto adicional.

### Script de C#

**Permitir que el asistente de IA ejecute scripts de C# directamente** (desactivado): Permite que el asistente realice el cambio de modelo que has solicitado, en lugar de escribir un script y abrirlo para que lo ejecutes. Solo se ejecutan de esta manera los scripts que el análisis de seguridad considera seguros, es decir, los scripts que afectan a objetos del modelo y nada más; cualquier cosa que acceda a archivos, a la red o a un ensamblado externo se te sigue entregando para que la revises. Cada ejecución se registra como un único paso de deshacer.

Este ajuste no está disponible hasta que **Metadatos del modelo** se establezca en **Escribir** en la página [Permisos](#ai-features--permissions), y estará disponible tan pronto como cambie ese menú desplegable, sin cerrar el cuadro de diálogo. Tampoco está disponible, con una información sobre herramientas que así lo indica, cuando un administrador ha establecido la `DisableCSharpScripts` [política](xref:policies). Está desactivado de forma predeterminada deliberadamente: **Metadatos del modelo > Escritura** es también lo que necesita un agente en el servidor MCP, y concederlo allí no debe cambiar de forma silenciosa lo que hace el chat. Consulta [Permitir que el asistente modifique tu modelo](xref:ai-assistant#letting-the-assistant-change-your-model).

**Vista previa de los cambios** (habilitada): Muestra el cuadro de diálogo de vista previa del script antes de que se aplique un cambio realizado por el asistente, para que puedas ver cada cambio en los metadatos del modelo y aceptarlo o cancelarlo. Al cancelar, el modelo vuelve a su estado anterior y se comunica al asistente que has rechazado el cambio.

## Funciones de IA > Servidor MCP

Ajustes para el [servidor MCP](xref:mcp-server), que permite que un agente externo como Claude Code, GitHub Copilot o Cursor trabaje en el modelo que tienes abierto.

![Preferencias del servidor MCP](~/content/assets/images/pref-mcp-server.png)

**Habilitar servidor MCP** (habilitado): indica si el servidor MCP está disponible o no. Si se desactiva, se detiene un servidor en ejecución y se eliminan tanto el elemento de menú **Herramientas > Servidor MCP...** como el indicador de la barra de estado.

**Iniciar el servidor MCP automáticamente** (deshabilitado): inicia el servidor cuando se inicie Tabular Editor, de modo que un agente pueda conectarse sin que tengas que iniciarlo manualmente. Si el puerto está en uso en el momento del inicio, el servidor no se inicia y no se muestra ningún mensaje.

**Requerir token de acceso** (desactivado): Hace que los agentes presenten un token al portador, que se muestra en el cuadro de diálogo **Herramientas > Servidor MCP...**. El servidor escucha únicamente en la interfaz de bucle invertido, por lo que esto es especialmente importante en un equipo en el que varias personas hayan iniciado sesión a la vez, como un Escritorio remoto o un host Citrix, donde cada sesión puede acceder a `127.0.0.1`. Los administradores pueden imponerlo con la `RequireMcpAccessToken` [directiva](xref:policies).

**Puerto** (42100): El puerto de bucle invertido en el que escucha el servidor, de 1024 a 49151. Si se cambia, se invalidan los registros de agentes existentes, que apuntan a una dirección fija. Si el puerto está ocupado cuando inicia el servidor manualmente, Tabular Editor ofrece el siguiente puerto libre que encuentra.

## Funciones de IA > Permisos

Una concesión permanente por recurso, que rige tanto el chat del asistente de IA como cualquier agente conectado a través del servidor MCP. El chat puede solicitar además algo que un permiso no cubra; un agente no puede hacerlo, por lo que, en el caso de MCP, los permisos se aplican tal cual y solo cambian cuando se reinicia el servidor.

![Preferencias de permisos de las funciones de IA](~/content/assets/images/pref-ai-permissions.png)

| Recurso | Niveles | Predeterminado | Qué cubre |
| -- | -- | -- | -- |
| **Metadatos del modelo** | Denegar / Lectura / Escritura | Lectura | Tablas, columnas, medidas, expresiones, descripciones y relaciones, además de estadísticas de VertiPaq Analyzer. El nivel «Escribir» permite realizar cambios mediante scripts de C# |
| **Datos del modelo** | Denegar / Leer | Denegar | Valores de datos de tu modelo, como los resultados de las consultas DAX. No hay nivel de escritura |
| **Best Practice Analyzer** | Denegar / Lectura / Escritura | Lectura | Lectura: consulta las reglas y ejecuta el análisis; Escritura: añade o modifica reglas |
| **Documentos** | Denegar / Lectura / Escritura | Escritura | Sus pestañas abiertas de scripts de C# y consultas DAX. Lectura se refiere a su contenido; Escritura los crea o los modifica |
| **Macros** | Denegar / Lectura / Escritura | Escritura | Su biblioteca de macros |

**Escritura** abarca Lectura, por lo que no es necesario conceder ambos permisos. **Datos del modelo** es el único recurso denegado de forma predeterminada.

En las ediciones Enterprise, Consultancy y Trial, un administrador puede limitar cualquiera de estos elementos mediante [políticas](xref:policies), por separado para el chat y para el servidor MCP. Una lista desplegable limitada se muestra en modo de solo lectura. Consulta @ai-assistant para saber cómo solicita el chat lo que no cubre un permiso, y @mcp-server para saber qué ve un agente.

## Exploración de datos > Pivot Grid

<!-- NUEVA CAPTURA DE PANTALLA (3.27.1): pref-pivot-grid.png. Muestra la sección «Mantener Pivot Grids abiertos cuando se abra un modelo diferente» y las etiquetas «Encabezados de campo» y «Lista de campos». -->
![Preferencias de Pivot Grid](~/content/assets/images/pref-pivot-grid.png)

### Básico

**Actualizar automáticamente Pivot Grids de forma predeterminada** (habilitado): Actualiza automáticamente las Pivot Grids cuando se guardan los cambios en el modelo. Al igual que con las consultas DAX, esto le permite ver inmediatamente el impacto de los cambios en las medidas.

**Mostrar advertencia si Pivot Grid no coincide con el modelo** (habilitado): Muestra una advertencia cuando un diseño de Pivot Grid utiliza campos que el modelo actual no tiene, por ejemplo, después de eliminar o cambiar el nombre de un campo, abrir un diseño guardado desde un modelo diferente o mantener un Pivot Grid abierto mientras abre un modelo diferente. El ajuste también controla la confirmación que aparece antes de que se abra un modelo diferente mientras permanecen abiertos Pivot Grids con campos en su diseño.

### Encabezados de campo

**Ajuste de línea en encabezados de campo** (habilitado): Los encabezados de campo se ajustan a varias líneas cuando el texto del encabezado no cabe en una sola línea.

### Lista de campos

**Mostrar siempre la lista de campos** (habilitado): Muestra la lista de campos cuando se crea una nueva Pivot Grid.

**Mantener campos visibles** (habilitado): Mantiene un campo en la sección Campos de la lista de campos después de añadirlo al Pivot Grid.

**Diseño** (sección de campos y sección de áreas apiladas): El diseño predeterminado de la lista de campos:

- **Sección de campos y sección de áreas apiladas**
- **Sección de campos y sección de áreas lado a lado**
- **Solo sección de campos**
- **Solo sección de áreas (2 x 2)**
- **Solo sección de áreas (1 x 4)**

### Mantener los documentos abiertos al cambiar de modelo

**Mantener los Pivot Grids abiertos cuando se abra un modelo diferente** (habilitado): Mantenga los documentos de Pivot Grid abiertos cuando abra un modelo diferente y conéctelos al nuevo modelo. Se mantiene el diseño de los campos y se eliminan los campos que no tiene el nuevo modelo. Cuando está desactivada, las Pivot Grids se cierran junto con el modelo anterior. Consulte @pivot-grid.

## Exploración de datos > Consulta DAX

<!-- VOLVER A HACER CAPTURA DE PANTALLA (3.27.1): pref-dax-query.png. Muestre la sección «Mantener las consultas DAX abiertas cuando se abra un modelo diferente». -->
![Preferencias de consultas DAX](~/content/assets/images/pref-dax-query.png)

### Básico

**Ejecutar automáticamente consultas DAX de forma predeterminada** (habilitado): Las nuevas consultas DAX se abren con la **Ejecución automática** habilitada, por lo que la consulta se vuelve a ejecutar cada vez que se realizan cambios en el modelo semántico implementado. Desactívela si prefiere ejecutar cada consulta usted mismo.

**Mantener la ordenación y el filtrado existentes en la cuadrícula de resultados** (cuando la consulta no se haya modificado): Controla si se deben conservar los filtros y la ordenación de la cuadrícula al volver a ejecutar consultas:

- **Nunca**: la ordenación y el filtrado se restablecen cada vez que ejecuta la consulta
- **Cuando la consulta no cambia**: la ordenación y el filtrado se restablecen solo cuando modifica la consulta, ignorando los cambios en los espacios en blanco y los comentarios.
- **Always**: la ordenación y el filtrado nunca se restablecen para las columnas que siguen estando en el resultado

### Configuración de consulta

**Selección inteligente** (habilitada): Cuando ejecuta parte de una consulta, Tabular Editor convierte esa selección en una consulta DAX válida en su nombre, envolviendo una expresión escalar entre llaves y añadiendo la sección `DEFINE` o la palabra clave `EVALUATE` cuando no forman parte de la selección. En un documento con varias consultas `DEFINE ... EVALUATE`, la sección `DEFINE` añadida es la que pertenece a la consulta seleccionada. Una referencia de columna seleccionada, incluida una en una cláusula `ORDER BY`, devuelve los valores distintos de la columna.

**Límite de filas** (1000): Encierra cada sentencia `EVALUATE` en una llamada `TOPN`, para evitar que una consulta accidental sobre una tabla grande se ejecute durante mucho tiempo o agote la memoria. Establézcalo en `0` para eliminar el límite por completo.

### Generación de código

**Usar comentarios como separadores** (habilitado): Insertar comentarios en las definiciones de objetos generadas, por ejemplo, el bloque `DEFINE` producido por **Definir objeto en consulta**, para que sean más fáciles de leer.

### Mantener los documentos abiertos al cambiar de modelo

**Mantener abiertas las consultas DAX cuando se abra un modelo diferente** (habilitado): Mantener abiertos los documentos de consultas DAX cuando se abra un modelo diferente. Se conserva el texto de la consulta, se borran los resultados anteriores y la consulta se ejecuta contra el modelo recién abierto. Cuando está desactivada, los documentos de consultas DAX se cierran junto con el modelo anterior. Consulte @dax-query.

## Exploración de datos > Vista previa de tabla

![Preferencias de vista previa de tabla](~/content/assets/images/pref-table-preview.png)

### Básico

**Actualizar automáticamente vistas previas de tabla de forma predeterminada** (habilitado): Las nuevas vistas previas de tabla se abren con la **Actualización automática** habilitada, por lo que la vista previa se actualiza cada vez que se realizan cambios en el modelo semántico implementado. Esto es útil al depurar: actualice una expresión en una ventana mientras una vista previa de la misma tabla está abierta en otra.

**Ordenar las columnas de la vista previa de la tabla alfabéticamente** (desactivado): Cuando está marcada, las columnas de la vista previa de la tabla se ordenan alfabéticamente por nombre, coincidiendo con el orden en que @tom-explorer-view enumera las columnas de una tabla. Cuando no está marcada (valor predeterminado), las columnas aparecen en el orden en que el motor las devuelve, que es aproximadamente el orden interno de las columnas y puede parecer arbitrario.

**Número máximo de valores en el menú desplegable de filtros** (5000): Número máximo de valores distintos que aparecen en el menú desplegable de filtros de una columna. En una columna con más valores distintos que este número, los valores que superen el límite no se mostrarán y no se podrán marcar directamente. Si se aumenta, se mostrarán más valores, pero a costa de una consulta más pesada cada vez que se abra el menú desplegable. Acepta valores de 100 a 1 000 000.

**Máx. de filas para ordenar sin una jerarquía de atributos** (100 000): Límite superior del número de filas que Tabular Editor ordena por una columna que no tiene una jerarquía de atributos por la que ordenar.

### DirectQuery

**Límite de filas** (100): Número máximo de filas que se van a recuperar para una vista previa de tabla en el modo DirectQuery. Auméntelo si necesita ver más datos, teniendo en cuenta que cada fila se extrae del origen subyacente.

### Comportamiento

**Seguir la columna seleccionada en el Explorador TOM** (habilitado): Cuando selecciona una columna en la @tom-explorer-view, la vista previa de la tabla abierta desplaza esa columna hasta que quede visible y la resalta, lo cual es la forma más rápida de encontrar una columna de una tabla muy ancha. El mismo ajuste se puede activar y desactivar para una sola vista previa con **Seguir columna seleccionada** en la barra de herramientas de la vista previa de tabla.

## Editores de texto > General

![Página de preferencias generales de los editores de texto](~/content/assets/images/pref-text-editors-general.png)

Configuración compartida por los editores de código.

**Permitir pegado múltiple** (habilitado): Pegar el texto del portapapeles en cada selección, por ejemplo, en una selección de bloque realizada con **Alt**+seleccionar.

**Mostrar indicadores en la barra de desplazamiento** (habilitado): Marca los mensajes sobre el código en la barra de desplazamiento vertical. Pasa el cursor sobre un marcador para leer el mensaje o haz clic en él para ir al código. Si esta opción está marcada, la barra de desplazamiento vertical siempre estará visible.

**Ajuste de línea** (deshabilitado): Ajusta las líneas largas en los editores de código.

**Mostrar indicador visual de ajuste de línea en:** Disponible mientras **Ajuste de línea** esté marcado. Marca **Fin de línea**, **Inicio de línea** o **Margen de línea** para marcar las líneas con salto automático en esa posición. Las tres opciones están desmarcadas de forma predeterminada.

## Editores de texto > Editor de DAX > General

![Configuración general del editor de DAX](~/content/assets/images/dax-editor-general.png)

Configuración de la visualización del Editor de DAX, la sintaxis DAX que acepta, el formato DAX y la documentación de las funciones. Consulta @dax-editor.

### General

**Números de línea** (habilitado): Muestra los números de línea en el margen izquierdo del editor.

**Plegado de código** (habilitado): Muestra regiones plegables en el código DAX.

**Espacios en blanco visibles** (deshabilitado): Muestra puntos para los espacios y flechas para las tabulaciones, por ejemplo, cuando diagnostica problemas de sangrado.

**Guías de sangría** (habilitado): Muestra líneas verticales que indican los niveles de sangría.

**Usar tabulaciones** (desactivado): Si está activado, al pulsar **Tab** se inserta un carácter de tabulación (`\t`). De lo contrario, el editor inserta el número de espacios establecido en **Ancho de tabulación/sangría**.

**Ancho de tabulación/sangría** (4): El ancho de una tabulación o sangría en columnas de caracteres, de 1 a 20.

**Estilo de comentario:** (Barras): El token de comentario que usa Tabular Editor cuando comentas código mediante una acción de la interfaz de usuario: **Barras** (`//`) o **Guiones** (`--`).

### Configuración de DAX

**Configuración regional** (EE. UU. (A, B, C, 1234.00)): El separador de lista y el separador decimal del código DAX: **EE. UU. (A, B, C, 1234.00)** o **No EE. UU. (A; B; C; 1234,00)**.

El resto de la configuración determina qué sintaxis de DAX acepta el editor. Tabular Editor 3 lo determina a partir de la instancia de Analysis Services a la que está conectado el modelo. Cuando no puede hacerlo, por ejemplo, cuando cargas un archivo Model.bim, lo deduce a partir del nivel de compatibilidad. Si el editor informa de errores de sintaxis o semánticos, configúralos para que coincidan con el motor en el que vas a implementar. El valor predeterminado de cada uno es **Detección automática**.

**Motor semántico** (Detección automática): La versión del motor que se va a emular: **SSAS 2016**, **SSAS 2017**, **SSAS 2019**, **SSAS 2022** o **AAS / PBI (Más reciente)**. Las versiones más recientes son compatibles con más funciones DAX.

**Predicados escalares** (Detección automática): Si un único predicado escalar en un argumento de filtro `CALCULATE` puede hacer referencia a varias columnas.

**Filtro cruzado direccional** (detección automática): Si [CROSSFILTER](https://dax.guide/crossfilter) acepta la sintaxis direccional para las relaciones de muchos a muchos.

**Literales de fecha** (Detección automática): Si se acepta la sintaxis de literal de fecha.

**Atajo de medida/agregado** (detección automática): indica si los predicados escalares pueden contener referencias a medidas y funciones de agregación.

**Variables con nombre de tabla** (Detección automática): Si una variable puede tener el mismo nombre que una tabla del modelo.

Cada uno de los últimos cinco ajustes ofrece **Detección automática**, una opción **Permitir siempre** y una opción **Nunca permitir**.

### DAX Formatter de SQLBI

**Usar daxformatter.com en lugar del formateador integrado** (deshabilitado): Formatee el código DAX con el servicio web [daxformatter.com](https://www.daxformatter.com), que recibe el código que formatee. El formateador integrado no envía nada a través de la red. No está disponible cuando un administrador ha establecido la [directiva](xref:policies) `DisableWebDaxFormatter`.

**Tiempo de espera de la solicitud (ms)** (5000): Disponible cuando la opción **Usar daxformatter.com en lugar del formateador integrado** está marcada. Cuánto tiempo esperar a que daxformatter.com responda, de 100 a 20 000 milisegundos.

**Formato DAX predeterminado** (Líneas largas): El formato que aplica **F6**: **Líneas cortas** o **Líneas largas**. **Shift+F6** aplica el otro. Si has personalizado los atajos de formato en [Teclado](#tabular-editor--keyboard), esta opción no los modifica.

### Documentación de funciones DAX

**URL de la documentación** (`https://dax.guide/{0}`): La página que se abre en su navegador web cuando pulsa **F12** con el cursor sobre una función DAX. Elija [DAX Guide](https://dax.guide) o la documentación de Microsoft (`https://docs.microsoft.com/en-us/dax/{0}-function-dax`), o escriba una URL personalizada.

## Editores de texto > Editor de DAX > Formato automático

![Página de preferencias de formato automático del Editor de DAX](~/content/assets/images/auto-formatting-settings.png)

El Editor de DAX formatea su código mientras escribe. **Usar configuración de formato predeterminada** en la parte inferior de la página restaura todos los ajustes de la misma.

**Formatear el código automáticamente mientras escribe** (habilitado): Aplica las reglas de formato cuando se pulsan determinadas teclas. Por ejemplo, al cerrar un paréntesis, todo lo que esté dentro del paréntesis se formatea según los demás ajustes de esta página. Las tres opciones siguientes están disponibles mientras esta casilla esté seleccionada.

**Formatear automáticamente las llamadas a funciones** (habilitado): Añade espaciado entre los argumentos de la función cuando escribe el paréntesis de cierre.

**Sangría automática** (habilitado): Aplica sangría a la siguiente línea cuando abres una llamada a función o después de ciertas palabras clave.

**Llaves automáticas** (habilitado): Insertar o saltar el carácter coincidente al escribir una llave o comilla de apertura o cierre.

**Envolver la selección** (habilitado): Cuando escribas una llave con código seleccionado, envuelve la selección entre las llaves. Cuando está desactivada, la llave reemplaza la selección.

### Reglas de formato

Esta configuración controla cómo se formatean los espacios en blanco del código DAX, tanto cuando se aplica el formato automático como cuando formateas el código manualmente.

**Espacio después de funciones** (desactivado)

# [Habilitado](#tab/space-after-function-on)

```DAX
SUM ( 'Sales'[Amount] )
```

# [Desactivado](#tab/space-after-function-off)

```DAX
SUM( 'Sales'[Amount] )
```

***

**Nueva línea después de funciones** (deshabilitado): Se aplica solo cuando una llamada a función debe dividirse en varias líneas.

# [Habilitado](#tab/newline-after-function-on)

```DAX
SUM
(
    'Sales'[Amount]
)
```

# [Desactivado](#tab/newline-after-function-off)

```DAX
SUM(
    'Sales'[Amount]
)
```

***

**Nueva línea antes del operador** (habilitado): Cuando una expresión binaria se divide en varias líneas, coloque el operador al principio de la siguiente línea. Cuando se desactiva, el operador permanece al final de la primera línea.

**Rellenar paréntesis** (activado)

# [Habilitado](#tab/pad-parentheses-on)

```DAX
SUM( Sales[Amount] )
```

# [Desactivado](#tab/pad-parentheses-off)

```DAX
SUM(Sales[Amount])
```

***

**Límite de línea del formato largo** (120): El número máximo de caracteres en una línea antes de que una expresión se divida en varias líneas, al formatear DAX con líneas largas. Acepta de 10 a 200.

**Límite de línea del formato corto** (60): El número máximo de caracteres en una línea antes de que una expresión se divida en varias líneas, al formatear DAX con líneas cortas. Acepta de 10 a 200.

### Mayúsculas y comillas

Además de formatear los espacios en blanco del código DAX, Tabular Editor 3 también puede corregir las referencias a objetos y las mayúsculas y minúsculas de las funciones y las palabras clave.

**Corregir calificadores de medida/columna** (habilitado): Cuando está marcada esta opción, los prefijos de tabla se eliminan automáticamente de las referencias a medidas y se insertan automáticamente en las referencias a columnas.

**Capitalización preferida de palabras clave** (Predeterminado): La capitalización de palabras clave, como `ORDER BY`, `VAR` y `EVALUATE`: **Predeterminado**, **Todo en MAYÚSCULAS**, **Todo en minúsculas** o **Capitalizar solo la primera letra**. **Predeterminado** escribe las palabras clave en mayúsculas, excepto las direcciones `CROSSFILTER` `Both`, `Oneway`, `Oneway_LeftFiltersRight` y `Oneway_RightFiltersLeft`. También rige los valores fijos de las palabras clave que ofrece el autocompletado para las funciones que los utilizan: `ASC` y `DESC`, `KEEP`, `FIRST`, `LAST` y `DEFAULT`, las direcciones `CROSSFILTER` y los `EXPLICIT` y `INFERRED` de `LOOKUP`. Elige **Capitalizar solo la primera letra** para que se ofrezca `Explicit`.

**Capitalización preferida de funciones** (predeterminada): La capitalización de funciones, como `CALCULATE(...)` y `SUM(...)`, con las mismas opciones. **Predeterminado** escribe las funciones en mayúsculas.

**Corregir mayúsculas de palabras clave/funciones** (habilitado): Cuando está marcada esta opción, las mayúsculas de las palabras clave y las funciones se corrigen automáticamente cada vez que el código se formatea automáticamente o manualmente.

**Corregir mayúsculas/minúsculas en referencias a objetos** (habilitado): DAX no distingue entre mayúsculas y minúsculas. Si se activa, las referencias a variables, tablas, columnas y medidas se corrigen automáticamente para que el uso de mayúsculas/minúsculas coincida con la definición del objeto al que se hace referencia.

**Poner siempre comillas a los nombres de tabla** (deshabilitado): Poner comillas a todas las referencias a tablas. Cuando está desmarcada, el editor entrecomilla un nombre de tabla solo cuando es necesario, por ejemplo, cuando el nombre contiene caracteres especiales o coincide con el nombre de una función DAX.

**Anteponer siempre el prefijo a las columnas de extensión** (deshabilitado): Las columnas de extensión se pueden definir sin un nombre de tabla. Cuando esta opción está seleccionada, el Editor de DAX añade el prefijo de tabla a una columna de extensión, incluso si está vacía: `''[ExtensionColumn]`.

## Editores de texto > Editor de DAX > Code Assist

![Preferencias de Code Assist del editor de DAX](~/content/assets/images/pref-dax-code-assist.png)

Configure la información de los parámetros (sugerencias de llamadas), el autocompletado y las advertencias en el Editor de DAX.

### Información de parámetros

**Mostrar información de parámetros automáticamente** (habilitado): Muestra los parámetros de la función que está escribiendo. El menú desplegable situado debajo establece cuándo aparece la información de los parámetros: **Solo al escribir** (valor predeterminado), **Al escribir o mover el cursor** o **Siempre**.

### Autocompletar código

**Mostrar ventana emergente de autocompletado automáticamente** (habilitado): Abre la lista de autocompletado mientras escribes. Cuando esté deshabilitada, ábrela con **Ctrl+Espacio**.

**Modo de autocompletado** (después de ingresar un carácter de espacio en blanco o una letra): disponible mientras esté marcada la opción **Mostrar ventana emergente de autocompletado automáticamente**. Cuando se abre la lista: **Después de ingresar solo una letra**, **Después de ingresar un carácter de espacio en blanco o una letra** o **Después de ingresar cualquier carácter**.

**Manejar eliminación de caracteres** (habilitado): Mantén abierta la lista de autocompletado y vuelve a filtrarla cuando elimines caracteres. Cuando está desactivada, al eliminar un carácter se cierra la lista.

**Mostrar funciones DAX obsoletas/no recomendadas** (desactivado): Muestra las funciones DAX obsoletas y no recomendadas en el autocompletado.

**Preselección basada en el uso** (habilitado): Preselecciona los elementos que has elegido anteriormente en la sesión actual.

**Referencias a expresiones KPI** (Sugerir solo expresiones KPI no vacías): Indica si el autocompletado sugiere referencias a expresiones KPI. Para una medida `[Sales Amount]` con un KPI, estas son `[_Sales Amount Status]`, `[_Sales Amount Goal]` y `[_Sales Amount Trend]`. Opciones:

- **Nunca sugerir expresiones KPI**
- **Sugerir solo expresiones KPI no vacías**
- **Sugerir expresiones para todos los KPI del modelo**
- **Sugerir expresiones para todas las medidas del modelo**

**Permitir búsqueda incremental** (habilitado): Filtre la lista por las letras que aparecen en orden en el nombre de un elemento. Por ejemplo, al escribir `icqs` se obtienen coincidencias con `[Internet Current Quarter Sales]`.

**Solo primera letra de cada palabra** (deshabilitado): Disponible mientras esté seleccionada la opción **Permitir búsqueda incremental**. Haga coincidir las letras que escriba solo con la primera letra de cada palabra del nombre de un elemento.

### Errores y advertencias

**Mostrar advertencias para variables no utilizadas** (habilitado): Muestra una advertencia cuando una expresión DAX declara una variable a la que nunca hace referencia.

## Editores de texto > Editor de DAX > Acciones de código

![Preferencias de acciones de código del editor de DAX](~/content/assets/images/pref-dax-code-actions.png)

Configure las [acciones de código](xref:code-actions), las sugerencias de mejora de código y de refactorización en el margen izquierdo del Editor de DAX.

**Mostrar acciones de código** (habilitado): Muestra sugerencias de acciones de código en el Editor de DAX.

**Prefijo de variable** (`_`): El prefijo que las acciones de código aplican a los nombres de las variables: `_`, `__`, `$`, `var_`, `var`, `v_`, `v` o `VAR_`.

**Aplicar mayúsculas de variable** (deshabilitado): Corregir las mayúsculas de los nombres de variables cuando se aplica una acción de código para variables.

**Mayúsculas preferidas para variables** (predeterminado): Disponible mientras esté seleccionada la opción **Aplicar mayúsculas de variable**. Las mayúsculas y minúsculas de los nombres de las variables después del prefijo: **Predeterminado**, **Todo en MAYÚSCULAS**, **Todo en minúsculas** o **Capitalizar solo la primera letra**.

**Prefijo de columna de extensión** (`@`): El prefijo que las acciones de código aplican a las columnas de extensión: `@`, `$`, `_`, `x` o `x_`.

## Editores de texto > Editor SQL / Editor M / Editor C#

![Página de preferencias del editor de código, compartida por los editores de SQL, M y C#](~/content/assets/images/pref-code-editors.png)

Los nodos **Editor SQL**, **Editor M** y **Editor C#** tienen cada uno una página **General** con la misma configuración. Cada editor conserva sus propios valores.

**Números de línea** (habilitado): Muestra los números de línea en el margen izquierdo del editor.

**Plegado de código** (habilitado): Muestra regiones plegables en el código.

**Espacios en blanco visibles** (deshabilitado): Muestra puntos para los espacios y flechas para las tabulaciones.

**Guías de sangría** (habilitado): Muestra líneas verticales que indican los niveles de sangría.

**Usar tabulaciones** (desactivado): Si está activado, al pulsar **Tab** se inserta un carácter de tabulación. De lo contrario, el editor inserta espacios.

## Comparación de esquema

![Preferencias de comparación de esquema](~/content/assets/images/pref-schema-compare.png)

Configura cómo Tabular Editor detecta e informa de los cambios en el esquema de origen cuando actualizas los esquemas de las tablas.

### Detección de cambios de esquema

**Usar Analysis Services para la detección de cambios** (deshabilitado): Detecta los cambios en el esquema ejecutando una operación de actualización en la base de datos de Analysis Services. Úselo para los orígenes de datos de los que Tabular Editor no puede leer los esquemas directamente.

### Configuración de comparación de esquema

**Ignorar importaciones de nuevas columnas** (desactivado): No importar nuevas columnas desde el origen.

**Ignorar cambios en descripción de columnas** (deshabilitado): Ignora las diferencias entre la descripción de una columna importada y la descripción de columna en el origen. Algunos orígenes de datos proporcionan descripciones de las columnas.

**Ignorar cambios en tipo de datos de columnas** (desactivado): No informar de las columnas de origen que se asignen a un tipo de datos diferente al de la columna importada.

**Ignorar cambios de tipo de datos de decimal a punto flotante** (deshabilitado): Disponible mientras esté desmarcada la opción **Ignorar cambios en tipo de datos de columnas**. No informe de columnas importadas como Decimal que tengan un tipo de punto flotante en el origen.

## Formatos de archivo > General

![La página de preferencias generales de formatos de archivo con las secciones de configuración de serialización](~/content/assets/images/pref-file-formats-general.png)

La configuración de serialización de esta página y de las páginas **Guardar en carpeta** se aplica cuando guardas con **Archivo > Guardar como** o **Archivo > Guardar en carpeta** y el modelo no tiene ninguna configuración de serialización almacenada, o cuando desmarcas **Usar configuración de serialización de anotaciones** en el cuadro de diálogo de guardado. **Archivo > Guardar** utiliza la configuración almacenada con el modelo, que puedes editar en **Modelo > Opciones de serialización...**.

### Power BI Desktop

**Usar el nombre de archivo PBIX como nombre de base de datos al serializar** (habilitado): Cuando guarde un modelo cargado desde Power BI Desktop como un archivo Model.bim o una carpeta, reemplace el nombre de la base de datos, un GUID generado por Power BI Desktop, con el nombre del archivo .pbix.

### Nuevos modelos

**Usar último predeterminado** (habilitado): Crea modelos nuevos con el nivel de compatibilidad más reciente. Mientras esté marcada, la opción **Nivel de compatibilidad** no estará disponible.

**Nivel de compatibilidad** (1600): El nivel de compatibilidad de los modelos nuevos cuando la opción **Usar último predeterminado** está desmarcada. Las opciones son las mismas que en el cuadro de diálogo **Nuevo modelo**:

| Nivel | Objetivo |
|---|---|
| 1200 | Azure Analysis Services / SQL Server 2016 o posterior |
| 1400 | Azure Analysis Services / SQL Server 2017 o posterior |
| 1500 | Azure Analysis Services / SQL Server 2019 o posterior |
| 1600 | Azure Analysis Services / SQL Server 2022 o posterior |
| 1700 | Azure Analysis Services / SQL Server 2025 o posterior |
| 1706 | Power BI / Fabric |

1700 es el nivel más alto que admite Analysis Services; 1706 es el nivel más alto en general y solo está disponible para Power BI y Fabric.

**Usar base de datos del área de trabajo** (habilitado): Crea una base de datos del área de trabajo para los modelos nuevos, de modo que puedas consultar y probar el modelo mientras lo desarrollas.

**Formato de guardado predeterminado** (Preguntar siempre): El formato del primer guardado de un nuevo modelo: **Preguntar siempre**, **Archivo (Model.bim)**, **Carpeta (Database.json)** o **TMDL**.

**Crear archivo de opciones de usuario (.tmuo)** (habilitado): Cree el archivo de opciones de usuario (.tmuo) cuando guarde un modelo nuevo por primera vez. El archivo contiene credenciales de origen de datos cifradas y otras configuraciones específicas del usuario para el modelo.

### Configuración general de serialización

Todos los formatos usan esta configuración: archivos Model.bim, carpetas Database.json y carpetas TMDL.

**Incluir información sensible** (deshabilitado): Incluir propiedades sensibles, como la propiedad `Password` de un origen de datos. Si la marcas, los archivos guardados contendrán esos valores en texto sin formato.

**Ignorar particiones de actualización incremental** (habilitado): No guardar las particiones que crea una política de actualización incremental. En los archivos Model.bim y las carpetas TMDL, una tabla que se queda sin particiones recibe una única partición con la expresión de origen de la política, de modo que el modelo se abre en Power BI Desktop.

### Configuración de serialización JSON

Los archivos Model.bim y las carpetas Database.json usan esta configuración. Las carpetas TMDL no las usan.

**Ignorar objetos inferidos** (habilitado): No serialices los objetos que el motor infiere.

**Ignorar propiedades inferidas** (habilitado): No serialices las propiedades que el motor infiere.

**Ignorar marcas de tiempo** (habilitado): No serialices los metadatos de marca de tiempo. Si se guarda sin cambios en el modelo, los archivos se mantienen sin cambios.

**Ignorar etiquetas de linaje** (deshabilitado): No serialices las etiquetas de linaje de Power BI.

**Ignorar configuración de privacidad** (desactivado): No serialices la propiedad `PrivacySetting` de los orígenes de datos. Márquela si implementa con una versión de Microsoft.AnalysisServices.Deployment que no admita la propiedad.

**Dividir cadenas de varias líneas** (habilitado): Escribe cadenas de varias líneas, como expresiones DAX, como un array de líneas.

**Ordenar matrices por nombre** (deshabilitado): Ordena algunas matrices JSON, como roles y perspectivas, por nombre.

## Formatos de archivo > Guardar en carpeta

![Página de preferencias de Guardar en carpeta con la configuración del formato Guardar en carpeta](~/content/assets/images/pref-save-to-folder.png)

**Formato de Guardar en carpeta** (TMDL): El formato en el que escribe **Archivo > Guardar en carpeta**: **TMDL** o **Carpeta (Database.json)**. Un modelo cargado desde una carpeta mantiene el formato de su carpeta al guardarlo con **Archivo > Guardar**.

Debajo del formato, la página enlaza con **Modelo > Opciones de serialización...**, que edita la configuración de serialización almacenada con el modelo cargado. Al hacer clic en el enlace, se aplican los cambios, se cierra el cuadro de diálogo «Preferencias» y se abre **Modelo > Opciones de serialización...**. Si no hay ningún modelo cargado, la ruta del menú es texto sin formato.

## Formatos de archivo > Guardar en carpeta > Serialización JSON

Configuración para guardar en una carpeta Database.json. **Restablecer valores predeterminados** restaura todos los ajustes de la página.

### Configuración de Database.json

**Serializar relaciones en las tablas de origen** (habilitado): Almacena cada relación como una anotación en la tabla de su lado de origen.

**Serializar información de pertenencia a perspectivas en los objetos** (habilitado): Almacena la pertenencia a perspectivas como una anotación en cada objeto.

**Serializar traducciones en objetos traducidos** (habilitado): Almacena las traducciones de metadatos como una anotación en cada objeto traducido.

**Anteponer números secuenciales a los nombres de archivo** (desactivado): Anteponer a cada nombre de archivo la posición del objeto en su colección. A continuación, la carpeta mantiene el orden de los metadatos.

**Profundidad de la serialización** (todos los niveles): Los tipos de objetos que obtienen su propio archivo: orígenes de datos, funciones definidas por el usuario (UDFs), expresiones compartidas, perspectivas, relaciones, roles, tablas, columnas, jerarquías, medidas, particiones, elementos de cálculo y traducciones. Las relaciones, las perspectivas y las traducciones se ocultan cuando se activa la opción correspondiente **Serializar...** que aparece más arriba.

## Formatos de archivo > Guardar en carpeta > Serialización TMDL

Configuración para guardar en una carpeta [TMDL](xref:tmdl). **Restablecer valores predeterminados** restaura todos los ajustes de la página.

![Página de preferencias de serialización TMDL con la opción «Guardar objetos en archivos separados» marcada](~/content/assets/images/pref-tmdl-serialization.png)

### Configuración de TMDL

**Incluir orden de metadatos** (habilitado): Escribir el orden de los objetos en `model.tmdl`.

**Sangría** (Tabulaciones): Sangría con tabulaciones o espacios.

**Indentation width** (4): El número de espacios por nivel de sangría cuando **Indentation** es Espacios.

**Encoding** (UTF8): La codificación de archivo de los archivos `.tmdl`.

**Estilo de nueva línea** (Windows): El salto de línea: Predeterminado, Windows o Linux. El valor predeterminado utiliza el salto de línea del sistema operativo que guarda el modelo.

**Estilo de mayúsculas** (camelCase): El uso de mayúsculas y minúsculas de las palabras clave de TMDL, como los nombres de propiedades y los tipos de objetos.

**Estilo de recorte de expresiones** (Sin recorte): Cómo se recortan los espacios en blanco en las líneas de expresiones: Sin recorte, Recortar espacios en blanco finales o Recortar espacios en blanco iniciales/comunes.

**Guardar objetos en archivos independientes** (deshabilitado): Guarda cada objeto de un tipo activado en el árbol situado debajo de él en su propio archivo. Todos los tipos están marcados de forma predeterminada, y no se puede desmarcar **Tablas**, **Perspectivas**, **Roles** ni **Traducciones**. Solo para la Edición Enterprise. Consulta @tmdl-per-object-serialization.

## Formatos de archivo > Analizador VertiPaq

![Página de preferencias del Analizador VertiPaq](~/content/assets/images/pref-vertipaq-analyzer.png)

### Formato de archivo VPAX

**Incluir TOM** (habilitado): Incluya el Tabular Object Model (TOM) completo en las exportaciones del Analizador VertiPaq (VPAX).

### Configuración del Analizador VertiPaq

**Leer estadísticas de datos** (habilitado): Analiza los datos del modelo para obtener estadísticas. Es más preciso que depender de las vistas de administración dinámica y más lento en modelos grandes. Si falla la lectura de estadísticas a partir de los datos, por ejemplo, cuando una columna de alta cardinalidad supera el límite de memoria por consulta de una capacidad de Power BI, **Recopilar estadísticas** recopila las estadísticas a partir de los metadatos y aparece la advertencia **Estadísticas recopiladas sin leer los datos**. Las opciones siguientes están disponibles mientras esta casilla esté seleccionada.

**Leer estadísticas de tablas DirectQuery** (deshabilitado): Incluye tablas DirectQuery al recopilar estadísticas.

**Muestras de violación de integridad referencial** (3): El número de muestras de violación de integridad referencial que se recuperarán, de 1 a 100.

**Estadísticas de modelos Direct Lake** (solo columnas residentes): De qué columnas de un modelo Direct Lake se recopilarán estadísticas: **Solo columnas residentes**, **Solo columnas referenciadas** o **Todas**.

**Tamaño de lote de columnas** (50): El tamaño de lote utilizado al recopilar estadísticas de columnas, de 1 a 9999.

## Implementación de modelo > General

![Preferencias de implementación de modelo](~/content/assets/images/pref-model-deployment.png)

### Opciones de implementación

**Agregar anotación de metadatos al implementar** (deshabilitado): Añade detalles de la implementación al modelo implementado: el usuario, el equipo cliente, la hora, la compilación de Tabular Editor y el modo de implementación.

**Guardar copia de seguridad de Model.bim al implementar** (habilitado): Guarda una copia comprimida del `Model.bim` del modelo en la carpeta **Ubicación de la copia de seguridad** en cada implementación. No se guarda ninguna copia de seguridad mientras **Ubicación de copia de seguridad** esté vacía.

**Ubicación de copia de seguridad**: La carpeta para las copias de seguridad de las implementaciones. Disponible cuando se selecciona **Guardar copia de seguridad de Model.bim al implementar**.

### Opciones de guardado de modelo

**Guardar copia de seguridad de Model.bim al guardar modelo** (habilitado): Guarda una copia comprimida del `Model.bim` del modelo en la carpeta **Ubicación de la copia de seguridad** cada vez que guarda el modelo. No se guarda ninguna copia de seguridad mientras **Ubicación de copia de seguridad** esté vacía.

**Ubicación de copia de seguridad**: La carpeta para guardar las copias de seguridad. Disponible cuando se selecciona **Guardar copia de seguridad de Model.bim al guardar modelo**.

## Implementación de modelo > Actualización de datos

### Direct Lake

Esta sección aparece solo en la Edición Enterprise.

**Actualización automática al guardar nuevas tablas** (habilitada): Actualiza un modelo Direct Lake cuando lo guarda con nuevas tablas. Si la desactiva, las nuevas tablas permanecerán sin procesar hasta que actualice el modelo, y las consultas que se realicen sobre ellas recurrirán al modo DirectQuery.

## Optimizador de DAX > General

![Página de preferencias generales del Optimizador de DAX](~/content/assets/images/pref-dax-optimizer.png)

Configuración para la [integración con el Optimizador de DAX](xref:dax-optimizer-integration).

### Configuración del Optimizador de DAX

**Conectar automáticamente al iniciar** (deshabilitado): Conéctese al servicio del Optimizador de DAX cuando se inicie Tabular Editor 3.

### Ofuscación

**Usar ofuscación VPAX de forma predeterminada** (habilitada): Marque la opción para ofuscar un archivo VPAX de forma predeterminada cuando lo cargue al Optimizador de DAX.

**Ubicación del diccionario de ofuscación VPAX** (`%LocalAppData%\TabularEditor3\DaxOptimizer`): La carpeta en la que se almacenan los diccionarios de ofuscación.

## Próximos pasos

Para obtener una guía fácil de usar sobre las preferencias que se ajustan con más frecuencia, consulta la guía de introducción [Personalización de Tabular Editor 3](xref:personalizing-te3).
