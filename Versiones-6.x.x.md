En esta sección mantendremos el historial de versiones liberadas a partir de la 6.0.0. En caso necesario, también se puede acceder al [histórico de la rama 5.0.0](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Versiones-5.x.x), [histórico de la rama 4.0.0](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Versiones-4.x.x), [histórico de la rama 3.0.0](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Versiones-3.x.x) e [histórico de la rama 2.0.0](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Versiones-2.x.x).

# 6.4.0 (16-diciembre-2025)

## 🚀 Novedades
[udaRup]
* Añadir sistema de gestión de avisos de deprecación en `rup_utils`. Más información en la [documentación de la API del componente](https://github.com/UDA-EJIE/udaRUP/blob/master/doc/api/rup.utils.md#rup_utilsdeprecation--object)
* Nueva propiedad `display` en `buttons` de `rup_table`. Más información en la [documentación del componente](https://github.com/UDA-EJIE/udaRUP/blob/master/doc/guides/rup.table.buttons.md)
* Nueva propiedad `useQueryParam` en `editForm` de `rup_table`. Sirve de alternativa al uso de *PathVariable* para hacer la petición *GET* que obtiene los datos de la entidad con los que se alimenta el formulario de edición, usando *RequestParam* en lugar de *PathVariable*

[udaLib]
* Permitir configurar el uso de la cookie `n38Idioma` de XLNetS

[udaPlugin]
* Habilitar la configuración de **Tiles** o **Thymeleaf** en el WAR generado en el paso 4

## 🌟 Mejoras
[udaRup]
* Incluir iconos en elementos *TH* al usar `rowGroup`
* Flexibilizar los estilos del componente `rup_tabs`
* Optimizar una invocación al componente `rup_select` en el formulario de edición de la tabla

[udaLib]
* Persistir preferencia de idioma en sesión

[udaPlugin]
* Actualizar guía de instalación de entorno (WLS14)

[udaTemplates]
* Simplificar *component-scan*
* Ampliar configuración de **MvcConfig**

## 🐛 Correcciones
[udaRup]
* Establecer un color de fondo en las filas seleccionadas de la tabla
* Corregir estilos de columnas con ordenación inactiva en la tabla
* Quitar iconos obsoletos del menú contextual de multiselección de la tabla
* Corregir uso de propiedad editable en `editForm`
* Renombrar los tipos de botones de exportación de la tabla

[udaPlugin]
* Permitir usar tablas que todas sus columnas sean CP
* Generar correctamente el WAR del paso 4 para que pueda ser desplegado sin errores

[udaTemplates]
* Corregir el enlace a inicio en la página de error
* Cambiar referencias erróneas a XSDs de Spring
* Eliminar escaneo de componentes en **JacksonConfig**

## 🔃 Dependencias
[udaTemplates]
* Incluir *w43ta* en el pom
* Actualizar versión de *x38*

## 📚 Documentación
* Actualizar documentación de los componentes

### Changelogs completos:
* **udaRup**: https://github.com/UDA-EJIE/udaRUP/compare/v6.3.0...v6.4.0
* **udaLib**: https://github.com/UDA-EJIE/udaLib/compare/v6.3.0...v6.4.0
* **udaPlugin**: https://github.com/UDA-EJIE/udaPlugin/compare/v6.3.0...v6.4.0
* **udaTemplates**: https://github.com/UDA-EJIE/udaTemplates/compare/v6.3.0...v6.4.0

# 6.3.0 (15-octubre-2025)

## 🚀 Novedades
[udaRup]
* Adaptado a la nueva gestión idiomática
* Bloquear uso de rup_tree en inlineEdit y seeker
* Dejar de usar la propiedad index del colModel
* Propiedad hidden oculta el campo en el formulario
* Crear nuevo evento para el filtro de la tabla llamado ```tableFilterBeforeSearch```
* Renombrar el evento del filtro de la tabla ```tableFilterSearch``` a ```tableFilterAfterSearch```
* Nueva propiedad de rup_select llamada ```closeOnSelect```. Permite configurar si se desea que el desplegable de los rup_combo múltiples se cierre cada vez que se escoge una opción. Por defecto se mantendrá desplegado (valor ```false```)
* Añadida nueva propiedad para no refrescar la tabla al editar a través del formulario de edición. La propiedad se llama ```noRefreshAfterEdit``` y por defecto no está habilitada
* Nuevo evento ```tableEditFormAddEditAfterCloseForm```. Se lanzará cuando se cierre el formulario de edición. Complementa el evento que se lanza en la apertura: ```tableEditFormAddEditBeforeShowForm```
* Nueva propiedad ```dropdownParent``` en rup_select. Permite especificar dónde adjuntar el dropdown. Más información en la [documentación del componente](https://github.com/UDA-EJIE/udaRUP/blob/master/doc/api/rup.select.md#rup_selectdefaults)
* Permitir configurar los casos en los que se lanzarán las validaciones del filtro en una tabla.
* Nueva propiedad de rup_table llamada ```noRefreshAfterEdit```.

[udaLib]
* Sustituir mecanismo de gestión idiomática. En vez de usar una cookie, se usará la sesión (SessionLocaleResolver)
* Soporte para la cookie n38Idioma de XLNetS
* Deprecar método *getParameterSession* de la clase **XlnetCore**
* Cambios en la gestión de la muestra de errores. Configurable mediante ```error.detailed```. Permite indicarle a la aplicación si se deben o no mostrar mensajes detallados en la pantalla de error
* Codificar URI de pantalla de error

## 🌟 Mejoras
[udaRup]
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
* Optimizados los estilos de los reportes de la tabla
* Mejor control de errores en el módulo de botones de la 
* Evitar la asignación de valores nulos
* Admitir valores vacíos en la propiedad ```blank```
* Mejorada la validación en el formulario de edición de la tabla

[udaLib]
* Cambios en la obtención de items de la sesión
* Simplificar wrapper de N38
* Mejoras en el DTO para multiselección
* Mejorar comparativa entre campos de modelo y BBDD
* Ampliar documentación de métodos

## 🐛 Correcciones
[udaRup]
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
* Evitar el scroll automático cuando se usa rup_select
* Solventada la sobrescritura del adapter en rup_feedback
* Arreglar el adapter ```UploadBootstrapAdapter``` para que muestre el nombre del fichero a subir

[udaLib]
* Corregir serialización en TableRequestDto
* Ajustar límite de caracteres del query string de la pantalla de error
* Corregir la generación de la consulta SQL de ordenación con múltiples campos

## 🔃 Dependencias
[udaRup]
* Actualizar Node.js a **22.20.0**
* Actualizar @mdi/font a **7.4.47**
* Actualizar babel-loader a **9.2.1**
* Actualizar bootstrap a **5.3.6**
* Actualizar css-loader a **6.0.0**
* Incluir copy-webpack-plugin **11.0.0**
* Actualizar css-minimizer-webpack-plugin a **5.0.0**
* Actualizar eslint a **8.57.0**
* Incluir fs-extra **11.3.0**
* Actualizar gulp a **5.0.0**
* Incluir gulp-copy **5.0.0**
* Actualizar gulp-modernizr a **5.0.1**
* Incluir gulp-newer **1.4.0**
* Actualizar gulp-sass a **6.0.1**
* Actualizar gulp-tap a **2.0.0**
* Actualizar handlebars a **4.7.8**
* Actualizar handlebars-loader a **1.7.3**
* Actualizar jasmine a **5.7.1**
* Actualizar jasmine-core a **5.7.1**
* Actualizar jquery-migrate a **3.5.2**
* Actualizar jquery-validation a **1.21.0**
* Actualizar jsdoc-to-markdown a **9.1.1**
* Actualizar karma-coverage a **2.2.0**
* Actualizar karma-firefox-launcher a **2.1.3**
* Actualizar karma-webpack a **5.0.1**
* Actualizar mini-css-extract-plugin a **2.0.0**
* Eliminar node-sass
* Incluir sass **1.89.0**
* Actualizar sass-loader a **13.0.0**
* Incluir terser **5.44.0**
* Actualizar terser-webpack-plugin a **5.3.14**
* Actualizar webpack a **5.99.9**
* Actualizar webpack-cli a **5.1.4**
* Actualizar webpack-dev-server a **4.15.2**
* Incluir core-js **3.42.0**
* Actualizar datatables.net a **2.3.1**
* Actualizar datatables.net-bs4 a **2.3.1**
* Actualizar datatables.net-colreorder a **2.1.0**
* Actualizar datatables.net-colreorder-bs4 a **2.1.0**
* Actualizar datatables.net-feature-inputpaging a **1.0.5**
* Actualizar datatables.net-responsive a **3.0.4**
* Actualizar datatables.net-responsive-bs4 a **3.0.4**
* Actualizar jquery-ui a **1.14.1**
* Actualizar jquery-ui-dist a **1.13.3**
* Incluir jquery.easing **1.4.1**
* Incluir rcarousel **1.5.1**

[udaLib]
* Actualizar Spring Security a **5.8.16**
* Actualizar Hibernate Validator a **6.2.5.Final**

## 📚 Documentación
* Actualizar documentación de los componentes

### Changelogs completos:
* **udaRup**: https://github.com/UDA-EJIE/udaRUP/compare/v6.2.0...v6.3.0
* **udaLib**: https://github.com/UDA-EJIE/udaLib/compare/v6.2.0...v6.3.0
* **udaPlugin**: https://github.com/UDA-EJIE/udaPlugin/compare/v6.2.0...v6.3.0
* **udaTemplates**: https://github.com/UDA-EJIE/udaTemplates/compare/v6.2.0...v6.3.0

# 6.2.0 (31-marzo-2025)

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
* Incluir soporte para Thymeleaf en el asistente de generación de código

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

## 📚 Documentación
* Actualizar documentación de los componentes

### Changelogs completos:
* **udaRup**: https://github.com/UDA-EJIE/udaRUP/compare/v6.1.0...v6.2.0
* **udaLib**: https://github.com/UDA-EJIE/udaLib/compare/v6.1.0...v6.2.0
* **udaPlugin**: https://github.com/UDA-EJIE/udaPlugin/compare/v6.1.1...v6.2.0
* **udaTemplates**: https://github.com/UDA-EJIE/udaTemplates/compare/v6.1.1...v6.2.0

# 6.1.1 (07-enero-2025)

## 🚀 Novedades
* La configuración de Jackson ha sido migrada de XML a Java

## 🌟 Mejoras
* Posibilidad de depurar la configuración de Jackson

### Changelogs completos:
* **udaPlugin**: https://github.com/UDA-EJIE/udaPlugin/compare/v6.1.0...v6.1.1
* **udaTemplates**: https://github.com/UDA-EJIE/udaTemplates/compare/v6.1.0...v6.1.1

# 6.1.0 (25-noviembre-2024)

## 🚀 Novedades
* Incluir propiedad llamada ```maxlength``` en el colModel de la tabla. Sirve para definir el límite máximo de caracteres admisibles en un campo
* Permitir configurar la redirección cuando ocurre un error de autenticación
* Eliminar el envío de trazas y métricas a BIG-DATA
* Nuevas inclusiones en el asistente de generación de código:
    * Añadir proyecto WAR
    * Añadir proyecto EJB
    * Añadir código para EJB cliente
    * Añadir código para EJB servidor
    * Incluir un buscador de tablas

## 🌟 Mejoras
* Mejorar las pantallas de carga del asistente de generación de código
* Mejorar la gestión de los campos en la edición en línea
* Ubicar mejor los estilos de validación en edición en línea
* Revisar la gestión de los criterios de filtrado en la tabla
* Revisar la propiedad ```blank``` de los rup_select

## 🐛 Correcciones
* Ajustes en el selector de opciones del mock
* Corregir resolución de i18n en las migas de pan
* Solución al uso de tablas sin filtro
* Restauración del filtro cuando este contiene componentes rup_select locales
* Ajustes en la selección simple de la tabla
* Corregir la paginación del formulario de edición
* Corregir la carga de los valores en los rup_select en la edición en formulario
* Adaptar el comportamiento del feedback en las validaciones en la tabla
* Corregir la exportación de la tabla a ODS (solo funcionaba en WebLogic 11)
* Solución a la inserción de pestañas en rup_tabs
* Corregir el uso del componente rup_dialog en rup_tabs

## 🔃 Dependencias
* Actualizar a Spring **5.3.39**
* Actualizar a Spring Security **5.8.15**
* Actualizar a dataTables **1.13.11**
* Actualizar a jQuery **3.7.1**
* Actualizar múltiples dependencias necesarias por los componentes

## 📚 Documentación
* Actualizar documentación de los componentes

### Changelogs completos:
* **udaRup**: https://github.com/UDA-EJIE/udaRUP/compare/v6.0.0...v6.1.0
* **udaLib**: https://github.com/UDA-EJIE/udaLib/compare/v6.0.0...v6.1.0
* **udaPlugin**: https://github.com/UDA-EJIE/udaPlugin/compare/v6.0.0...v6.1.0
* **udaTemplates**: https://github.com/UDA-EJIE/udaTemplates/compare/v6.0.0...v6.1.0

# 6.0.0 (01-julio-2024)
