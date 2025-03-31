En esta sección mantendremos el historial de versiones liberadas a partir de la 6.0.0. En caso necesario, también se puede acceder al [histórico de la rama 5.0.0](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Versiones-5.x.x), [histórico de la rama 4.0.0](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Versiones-4.x.x), [histórico de la rama 3.0.0](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Versiones-3.x.x) e [histórico de la rama 2.0.0](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Versiones-2.x.x).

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
* Deprecar método getParameterSession de la clase XlnetCore
* Deprecar el uso del método escapeId en favor de escapeSelector
* Deprecar el método editFormSerialize en favor de formDataToQueryString
* Deprecar la función queryStringToJson en favor de queryStringToObject
* Deprecar la función flattenJSON en favor de flattenObject
* Nueva función unflattenObject en rup_utils
* Nueva función searchDomText en la clase XmlManager
* Nueva función searchDomStringArray en la clase XmlManager
* Nueva propiedad ```error.detailed``` para indicarle a la aplicación si se deben o no mostrar mensajes detallados en la pantalla de error
* Incluir soporte para Thymeleaf en el asistente de generación de código

## 🌟 Mejoras
* El buscador del paginador de la tabla admitía máximo 999 páginas y ahora admite 999.999
* Mejoras en la multiselección de rup_select
* Mejorados varios eventos de rup_select
* Escapar caracteres especiales en selectores
* Sustituir keyCode por [estar deprecado](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/keyCode)
* Enviar datos extras en la edición en línea
* Cambios en el [procesado de objetos JavaScript](https://github.com/UDA-EJIE/udaRUP/commit/54cd86ff1ad217b6e6358f51607ba470d06b8b0e)
* Cambiar tratamiento de una excepción en XmlManager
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
* Corregir el método clear del rup_select múltiple
* Corregir validación por patrón personalizado
* Rebajado el límite máximo de caracteres a mostrar en la pila de la pantalla de error para evitar un error cuando se obtiene a partir del query string
* Corrección de [#55](https://github.com/UDA-EJIE/udaLib/issues/55)

## 📚 Documentation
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

## 🔃 Actualizaciones
* Actualizar a Spring **5.3.39**
* Actualizar a Spring Security **5.8.15**
* Actualizar a dataTables **1.13.11**
* Actualizar a jQuery **3.7.1**
* Actualizar múltiples dependencias necesarias por los componentes

## 📚 Documentation
* Actualizar documentación de los componentes

### Changelogs completos:
* **udaRup**: https://github.com/UDA-EJIE/udaRUP/compare/v6.0.0...v6.1.0
* **udaLib**: https://github.com/UDA-EJIE/udaLib/compare/v6.0.0...v6.1.0
* **udaPlugin**: https://github.com/UDA-EJIE/udaPlugin/compare/v6.0.0...v6.1.0
* **udaTemplates**: https://github.com/UDA-EJIE/udaTemplates/compare/v6.0.0...v6.1.0

# 6.0.0 (01-julio-2024)
