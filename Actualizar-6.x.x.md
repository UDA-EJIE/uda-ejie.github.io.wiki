En esta sección iremos indicando como mantenerse actualizado con las últimas versiones disponibles de los componentes de <img src='https://uda-ejie.github.io/images/imgwikis/uda-mini-micro2.png' alt='UDA' />, es decir, cuando ya se dispone de una aplicación generada y se desea incorporar las últimas actualizaciones.

**Para el proceso de actualización se da por hecho lo siguiente**:
* La actualización se realiza sobre una aplicación con la versión previa dentro de la misma _mayor version_ 6.x.x.
* Los ficheros originales de RUP no han sido modificados.

Si lo que buscas es información sobre cómo mantener tu entorno de desarrollo actualizado, debes consultar la sección [Instalar](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Instalar) o por el contrario, si lo que quieres es actualizar una aplicación con UDA 4.x.x o 5.x.x, debes de consultar la wiki [Actualizar 4.x.x](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Actualizar-4.x.x) o [Actualizar 5.x.x](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Actualizar-5.x.x) respectivamente.

### v6.0.0 (01-julio-2024)

Esta versión trae consigo varias mejoras y cambios que han visto ser necesarios durante las últimas versiones:
* Spring y Spring Security han sido actualizados a la versión 5, volviendo a contar con soporte de forma oficial
* Soporte para WebLogic 14
* Compatibilidad con Tomcat 9
* Soporte de JDK 11
* Soporte de aplicaciones mavenizadas
* [Nuevo plugin](https://github.com/UDA-EJIE/udaPlugin/blob/develop-6.x/doc/Gu%C3%ADa%20del%20asistente%20de%20generaci%C3%B3n%20de%20c%C3%B3digo%20de%20UDA.pdf)
* Posibilidad de usar cualquier IDE que soporte WebLogic 14, aunque oficialmente el soporte y las guías son para Eclipse

La actualización de una aplicación UDA desde una versión 4.x.x a la nueva versión v6.0.0 se recoge de forma más detallada en el siguiente [documento](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/MIGRACION_4-6) y desde una versión 5.x.x en este otro [documento](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/MIGRACION_5-6).

Siempre es recomendable actualizar lo siguiente:
* el entorno de desarrollo.
* el [plugin UDA](https://github.com/UDA-EJIE/udaPlugin/releases/download/v6.0.0/udaPlugin_6.0.0.zip) en el IDE de desarrollo.