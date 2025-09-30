En esta sección mantendremos el historial de versiones liberadas a partir de la 4.0.0. En caso necesario, también se puede acceder al [histórico de la rama 3.0.0](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Versiones-3.x.x) e [histórico de la rama 2.0.0](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Versiones-2.x.x).

### 4.5.4 (30-septiembre-2025)

## 🚀 Novedades
* Eliminar el envío de trazas y métricas a BIG-DATA
* Nuevo evento ```tableEditFormAddEditAfterCloseForm```. Se lanzará cuando se cierre el formulario de edición de la tabla
* Permitir propiedades idiomáticas en la tabla
* Alinear idioma de rup_select con la aplicación

## 🌟 Mejoras
* Mejorar comparativa entre campos de modelo y BBDD
* Pulido el comportamiento de rup_select en diversos casos
* Optimizaciones para la tabla
* Controlar mejor los errores en la botonera de la tabla
* Internacionalizado un mensaje de error de la botonera de la tabla
* Evitar que los componentes asignen valores nulos a los campos
* Compatibilizar las propiedades ```closeLink``` y ```delay``` de rup_feedback

## 🐛 Correcciones
* Usar índices en arrays de getReorderQuery
* Uso de rup_feedback en el formulario de edición de la tabla
* Sobrescritura de propiedades rup_dialog del formulario de edición de la tabla

## 📚 Documentación
* Actualizar documentación de los componentes

### Changelogs completos:
* **udaRup**: https://github.com/UDA-EJIE/udaRUP/compare/v4.5.3...v4.5.4
* **udaLib**: https://github.com/UDA-EJIE/udaLib/compare/v4.5.3...v4.5.4
* **udaTemplates**: https://github.com/UDA-EJIE/udaTemplates/compare/v4.5.3...v4.5.4

### 4.5.3 (16-mayo-2025)

## 🚀 Novedades
* Mostrar en los criterios de filtrado las opciones seleccionadas en los rup_select multiselección (solo cuando se seleccionen cuatro o menos)
* Mostrar en los criterios de filtrado el valor de los input de tipo checkbox y radio
* Nueva propiedad llamada ```insertAfter``` para la botonera de la tabla. Permitirá insertar los botones antes del formulario
* Mensajes configurables en diálogos de confirmación con las propiedades ```saveDialogMessages```, ```cancelDialogMessages``` y ```deleteDialogMessages```. Más información al respecto en [documentación de edición en formulario](https://github.com/UDA-EJIE/udaRUP/blob/develop-6.x/doc/guides/rup.table.editForm.md#propiedades-de-configuraci%C3%B3n) y [documentación de edición en línea](https://github.com/UDA-EJIE/udaRUP/blob/develop-6.x/doc/guides/rup.table.inlineEdit.md#propiedades-de-configuraci%C3%B3n)
* Soporte para la propiedad ```scrollX``` de la tabla. Esta propiedad permite crear un scroll horizontal para visualizar correctamente las columnas cuando no hay el suficiente espacio en pantalla
* Exponer ```multiSelect.selectAll()``` en la API de la multiselección de la tabla
* Nuevos eventos ```tableEditFormBeforePopulate``` y ```tableEditFormAfterPopulate``` en el formulario de edición de la tabla. El primero se lanza instantes antes de rellenar el formulario y el segundo inmediatamente después de rellenarlo
* Posibilidad de autocompletado en rup_select con multiselección
* Placeholder personalizable en rup_select
* Nuevas propiedades llamadas ```noCheck``` y ```loadOnStartUp``` para rup_select. La primera opción permite ocultar los checkbox del listado de opciones y la segunda forzar la carga de los datos al inicializarlo
* Lanzar evento change cuando se deselecciona una opción en rup_select
* Permitir validación numérica solo sobre input text
* Deprecar método *getParameterSession* de la clase **XlnetCore**
* Deprecar el uso del método *escapeId* en favor de *escapeSelector*
* Deprecar el método *editFormSerialize* en favor de *formDataToQueryString*
* Deprecar la función *queryStringToJson* en favor de *queryStringToObject*
* Deprecar la función *flattenJSON* en favor de *flattenObject*
* Nueva función *unflattenObject* en rup_utils
* Nueva función *searchDomText* en la clase **XmlManager**
* Nueva función *searchDomStringArray* en la clase **XmlManager**
* Nueva propiedad ```error.detailed``` para indicarle a la aplicación si se deben o no mostrar mensajes detallados en la pantalla de error
* Bloquear uso de rup_tree en inlineEdit y seeker
* Dejar de usar la propiedad index del colModel
* Propiedad hidden oculta el campo en el formulario
* Crear nuevo evento para el filtro de la tabla llamado ```tableFilterBeforeSearch```
* Renombrar el evento del filtro de la tabla ```tableFilterSearch``` a ```tableFilterAfterSearch```
* Nueva propiedad de rup_select llamada ```closeOnSelect```. Permite configurar si se desea que el desplegable de los rup_combo múltiples se cierre cada vez que se escoge una opción. Por defecto se mantendrá desplegado (valor ```false```)
* Añadida nueva propiedad para no refrescar la tabla al editar a través del formulario de edición. La propiedad se llama ```noRefreshAfterEdit``` y por defecto no está habilitada
* Permitir configurar los casos en los que se lanzarán las validaciones del filtro en una tabla
* Deprecar método *getParameterSession* de la clase **XlnetCore**
* Cambios en la gestión de la muestra de errores. Configurable mediante ```error.detailed```. Permite indicarle a la aplicación si se deben o no mostrar mensajes detallados en la pantalla de error
* Codificar URI de pantalla de error

## 🌟 Mejoras
* El buscador del paginador de la tabla admitía máximo 999 páginas y ahora admite 999.999
* Mejoras en la multiselección de rup_select
* Mejorados varios eventos de rup_select
* Escapar caracteres especiales en selectores
* Sustituir *keyCode* por [estar deprecado](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/keyCode)
* Enviar datos extras en la edición en línea
* Cambios en el [procesado de objetos JavaScript](https://github.com/UDA-EJIE/udaRUP/commit/54cd86ff1ad217b6e6358f51607ba470d06b8b0e)
* Cambiar tratamiento de una excepción en **XmlManager**
* Cambios en la [obtención de items de la sesión](https://github.com/UDA-EJIE/udaLib/commit/3f51748fda5444b5333e86789651b4d342f892de)
* Simplificar wrapper de N38
* Codificar URI de pantalla de error para evitar problemas que pueden surgir con algunos caracteres
* Admitir arrays al establecer el valor de un árbol
* Mejorar condición de inicialización en rup_tree
* Optimizaciones para rup_select remoto
* Mejora rup_select multiselection
* Mejorar los CSS de los reportes de la tabla
* Flexibilizar posicionamiento del colModel de la tabla
* Incluir textarea entre los elementos enfocables de un formulario de edición de la tabla
* Mejora para los rup_select múltiple en la tabla
* Usar la propiedad ```loadFromModel```. Estando la propiedad a true no se cargan los datos de la fila obtenida a partir de la tabla (se depende de lo cargado a través del modelo)
* Simplificar lógica del botón limpiar en la tabla
* Mejorar método clear del componente rup_select
* Optimizar cacheo de datos en rup_select múltiple con autocompletado
* Mejorada la gestión de las opciones seleccionadas en rup_select
* Cambios en la obtención de items de la sesión
* Simplificar wrapper de N38
* Mejoras en el DTO para multiselección

## 🐛 Correcciones
* El botón de limpiar el filtro no borraba los checkbox
* Dejar de enviar el objeto cíclico de selectedRowsPerPage en el filtro
* Corregir envío de subentidades en edición en línea
* Corregir el uso de los reportes de la tabla cuando se deseleccionaba un registro de la tabla
* Solventar un problema con rup_select en el formulario de edición de la tabla cuando este se inicializaba sobre el campo de la clave primaria
* Corregir comportamiento erróneo del componente rup_select cuando se inicializaba más de uno en un formulario de edición de la tabla
* Corregir uso de rup_select múltiple en edición, la segunda vez que se abría un formulario de edición el componente no tenía los valores cargados
* Corregir cambio entre campos de la edición en línea mediante el botón de tabulación
* Corregir detección para lanzar el evento guardar en la edición en línea
* Corrección para el serializador de la edición en línea
* Corregir la exportación de la tabla en aplicaciones portalizadas
* Corregir el método *clear* del rup_select múltiple
* Corregir validación por patrón personalizado
* Rebajado el límite máximo de caracteres a mostrar en la pila de la pantalla de error para evitar un error cuando se obtiene a partir del query string
* Corrección de [#55](https://github.com/UDA-EJIE/udaLib/issues/55)
* Solucionar el uso de rup_tree en edición de la tabla
* Corregir método getRupValue de rup_tree
* Corregir posicionamiento del colModel
* Solventar estilos en validación errónea rup_select
* Reubicar el icono de rup_time en tabla
* Corregir estilos de rup_time en diálogos
* Corregir gestión de la propiedad rupType
* Arreglar la llamada al método change en rup_select
* Limpiar correctamente las validaciones del filtro de la tabla
* Corregido un problema en el que la edición de la tabla no cargaba los valores en algunos rup_select
* Ajustar el contador de registros disponibles en rup_select múltiple
* Corregido el uso de claves compuestas en la tabla
* Corregido un problema con el foco en rup_select múltiple con autocompletado
* Corregir serialización en TableRequestDto
* Ajustar límite de caracteres del query string de la pantalla de error

## 📚 Documentación
* Actualizar documentación de los componentes

### Changelogs completos:
* **udaRup**: https://github.com/UDA-EJIE/udaRUP/compare/v4.5.2...v4.5.3
* **udaLib**: https://github.com/UDA-EJIE/udaLib/compare/v4.5.2...v4.5.3
* **udaTemplates**: https://github.com/UDA-EJIE/udaTemplates/compare/v4.5.2...v4.5.3

### 4.5.2 (16-diciembre-2024)

## 🚀 Novedades
* Incluir propiedad llamada ```maxlength``` en el colModel de la tabla. Sirve para definir el límite máximo de caracteres admisibles en un campo
* Añadir una nueva propiedad al componente rup_select llamada ```spaceEnable```. Permite habilitar la funcionalidad de búsquedas con barra espaciadora
* Permitir configurar la redirección cuando ocurre un error de autenticación
* Eliminar el envío de trazas y métricas a BIG-DATA
* Soporte para formularios multipart en inlineEdit

## 🌟 Mejoras
* Mejorar la gestión de los campos en la edición en línea
* Ubicar mejor los estilos de validación en edición en línea
* Revisar la gestión de los criterios de filtrado en la tabla
* Mejora de varios selectores en el formulario de edición de la tabla
* Evitar que los botones del formulario de edición de la tabla puedan ser pulsados de nuevo antes de que completen la acción en curso
* Cambiar la condición de comprobación de multipart
* Adaptar método resetForm de rup_validate
* Redefinir el valor de la propiedad ```selected``` al seleccionar un elemento en rup_select
* Mejoras generales de funcionamiento en el componente rup_select
* Eliminar diálogos huerfanos de rup_dialog
* Bloquear el scroll en rup_dialog

## 🐛 Correcciones
* Solución al uso de tablas sin filtro
* Ajustes en la selección simple de la tabla
* Corregido el problema de que al deselecionar una fila en la tabla, no se marcase bien la fila
* Adaptar el comportamiento del feedback en las validaciones en la tabla
* La botonera de la tabla de detalle será bloqueada cuando no haya registros seleccionados en la tabla maestra
* Corregir la exportación de la tabla a ODS (solo funcionaba en WebLogic 11)
* Solución a la inserción de pestañas en rup_tabs
* Corregir selección, método clear y varios problemas visuales en rup_select
* Corregir definición de parámetros en eventos

## 📚 Documentación
* Actualizar documentación de los componentes

### Changelogs completos:
* **udaRup**: https://github.com/UDA-EJIE/udaRUP/compare/v4.5.1...v4.5.2
* **udaLib**: https://github.com/UDA-EJIE/udaLib/compare/v4.5.1...v4.5.2
* **udaTemplates**: https://github.com/UDA-EJIE/udaTemplates/compare/v4.5.1...v4.5.2

### 4.5.1 (28-febrero-2024)

### 4.5.0 (18-octubre-2023)

### 4.4.0 (23-enero-2023)

### 4.3.3 (22-julio-2022)

### 4.3.2 (10-mayo-2022)

### 4.3.1 (4-febrero-2022)

### 4.3.0 (23-julio-2021)

### 4.2.2 (19-noviembre-2020)

### 4.2.1 (29-mayo-2020)

### 4.2.0 (24-abril-2020)

### 4.1.0 (12-noviembre-2019)

### 4.0.0 (28-junio-2019)
