En esta sección mantendremos el historial de versiones liberadas a partir de la 5.0.0. En caso necesario, también se puede acceder al [histórico de la rama 4.0.0](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Versiones-4.x.x), [histórico de la rama 3.0.0](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Versiones-3.x.x) e [histórico de la rama 2.0.0](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Versiones-2.x.x).

# 5.4.2 (21-enero-2025)

## 🚀 Novedades
* Incluir propiedad llamada ```maxlength``` en el colModel de la tabla. Sirve para definir el límite máximo de caracteres admisibles en un campo
* Permitir configurar la redirección cuando ocurre un error de autenticación
* Eliminar el envío de trazas y métricas a BIG-DATA

## 🌟 Mejoras
* Mejorar la gestión de los campos en la edición en línea
* Ubicar mejor los estilos de validación en edición en línea
* Revisar la gestión de los criterios de filtrado en la tabla
* Mejora de varios selectores en el formulario de edición de la tabla
* Sustituir el método de la petición eliminar un filtro en rup_list, pasa de ser **POST** a **DELETE**. Cambio necesario para que Hdiv valide correctamente este tipo de peticiones
* Redefinir el valor de la propiedad ```selected``` al seleccionar un elemento en rup_select
* Mejoras generales de funcionamiento en el componente rup_select
* Eliminar diálogos huerfanos de rup_dialog
* El método getRupValue del componente rup_date fallaba si no recibía una fecha con hora. Ahora este caso queda controlado y no resultará en un error del componente aunque sí que notificará del error a través de la consola del navegador

## 🐛 Correcciones
* Arregladas las exclusiones de los path variables
* Corregir resolución de i18n en rup_tabs y rup_toolbar
* Solución al uso de tablas sin filtro
* Ajustes en la selección simple de la tabla
* Corregido el problema de que al deselecionar una fila en la tabla, no se marcase bien la fila
* Adaptar el comportamiento del feedback en las validaciones en la tabla
* La botonera de la tabla de detalle será bloqueada cuando no haya registros seleccionados en la tabla maestra
* Corregir definición de parámetros en eventos
* Corregir la carga de los valores en los rup_select en la edición en formulario
* Corregir multiordenación en rup_list
* Corregir selección, método clear y varios problemas visuales en rup_select
* Corregir generación de URL en rup_select enlazados
* Corregir comportamiento de rup_date en editForm cuando se pagina de un registro con valor a uno sin valor
* Corregir método setRupValue del componente rup_date cuando se reciben varias fechas en formato string en lugar de array. Además, se ha controlado otro problema que podía surgir si el número de fechas a iterar era inferior al límite máximo definido en ```settings.multiSelect```

## 📚 Documentation
* Actualizar documentación de los componentes

### Changelogs completos:
* **udaRup**: https://github.com/UDA-EJIE/udaRUP/compare/v5.4.1...v5.4.2
* **udaLib**: https://github.com/UDA-EJIE/udaLib/compare/v5.4.1...v5.4.2
* **udaHdiv**: https://github.com/UDA-EJIE/udaHdiv/compare/v5.1.0...v5.2.0
* **udaTemplates**: https://github.com/UDA-EJIE/udaTemplates/compare/v5.4.1...v5.4.2

# 5.4.1 (09-abril-2024)

# 5.4.0 (04-enero-2024)

# 5.3.0 (24-mayo-2023)

# 5.2.0 (5-abril-2023)

# 5.1.0 (14-noviembre-2022)

# 5.0.4 (20-julio-2022)

# 5.0.3 (3-mayo-2022)

# 5.0.2 (29-diciembre-2021)

# 5.0.1 (20-julio-2021)

# 5.0.0 (30-junio-2021)
