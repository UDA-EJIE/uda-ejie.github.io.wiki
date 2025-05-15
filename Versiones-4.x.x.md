En esta sección mantendremos el historial de versiones liberadas a partir de la 4.0.0. En caso necesario, también se puede acceder al [histórico de la rama 3.0.0](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Versiones-3.x.x) e [histórico de la rama 2.0.0](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Versiones-2.x.x).

### 4.5.2 (16-diciembre-2024)
***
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
***
### 4.5.0 (18-octubre-2023)
***
### 4.4.0 (23-enero-2023)
***
### 4.3.3 (22-julio-2022)
***
### 4.3.2 (10-mayo-2022)
***
### 4.3.1 (4-febrero-2022)
***
### 4.3.0 (23-julio-2021)
***
### 4.2.2 (19-noviembre-2020)
***
### 4.2.1 (29-mayo-2020)
***
### 4.2.0 (24-abril-2020)
***
### 4.1.0 (12-noviembre-2019)
***
### 4.0.0 (28-junio-2019)
***