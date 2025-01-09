En esta sección mantendremos el historial de versiones liberadas a partir de la 6.0.0. En caso necesario, también se puede acceder al [histórico de la rama 5.0.0](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Versiones-5.x.x), [histórico de la rama 4.0.0](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Versiones-4.x.x), [histórico de la rama 3.0.0](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Versiones-3.x.x) e [histórico de la rama 2.0.0](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Versiones-2.x.x).
# 6.1.1 (07-enero-2025)
***
## 🚀 Novedades
* La configuración de jackson pasa de XML a JAVA

## 🌟 Mejoras
* Posibilidad de debuggear el fichero JacksonConfig

## 🐛 Correcciones
* Se elimina el archivo jackson-config.xml
* Se añade la configuración de jackson en el fichero JacksonConfig.java

## 🔃 Actualizaciones
* No aplica

## 📚 Documentation
* No aplica

### Changelogs completos:
* **udaPlugin**: https://github.com/UDA-EJIE/udaPlugin/compare/v6.1.0...v6.1.1
* **udaTemplates**: https://github.com/UDA-EJIE/udaTemplates/compare/v6.1.0...v6.1.1

# 6.1.0 (25-noviembre-2024)
***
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
***
