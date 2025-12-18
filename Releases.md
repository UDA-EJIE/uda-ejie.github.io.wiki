# Generación y liberación de una versión

En este documento se detallará el proceso completo para la generación y liberación de una versión. Es importante haber leído previamente los documentos [GitFlow](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Gitflow) y [Desarrollo](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Desarrollo).

## Tareas previas

Verificar que la rama en uso sea **develop-y.x** puesto que desde ella se obtendrán los cambios aplicables a la rama principal. Además, se entiende que llegado a este punto, todos los proyectos sobre los que se hayan realizado cambios han sido probados y no presentan conflictos ni errores.

### Preparar código

El primer paso consiste en indicar el número de versión en los siguientes archivos:

* *udaRup/build.xml*
* *udaLib/x38ShLibClasses/x38ShLibClasses/src/main/java/com/ejie/x38/util/Constants.java*
* *udaPlugin/plugin/utils.py*
* *udaDemoApp/x21aEAR/pom.xml*

#### Generación de estáticos y documentación

Lanzar la tarea de generación de estáticos y la de generación de documentación presentes en el proyecto **udaRup**:

```bash
# Generación de estáticos
npm run all:x21a
# Generación de documentación
npm run doc
```

Después, hay que subir todo el código que se espere liberar a la rama correspondiente (**develop-y.x**).

### Lanzar tarea de pruebas de componentes

Aunque haya sido lanzada antes de comenzar con el proceso de liberación de versión, a continuación, se debe ejecutar de nuevo la tarea que realiza múltiples pruebas en los componentes de forma que se garantice que todos funcionan correctamente. Puede lanzarse mediante el siguiente comando dentro del proyecto **udaRup**:

```bash
# Navegador completo
npm run test:karma
# Navegador headless
npm run test:karma:ci
```

### Preparación de los proyectos

Una vez todas las pruebas sean correctas, se deben incluir los cambios en las ramas principales de los proyectos (**master**) y crear en esta rama el tag correspondiente a la versión:

```bash
git checkout master
git pull origin master
git merge --no-ff develop-Y.x
git tag -a vX.Y.Z
git push origin master --tags
```

## Preparación de distribuibles

### Lanzar tarea de generación de distribuibles

Hay que lanzar la tarea de generación de distribuibles para generar los estáticos y plantillas a liberar mediante el siguiente comando:

```bash
ant -buildfile "..\udaRUP\build.xml"
```

En el caso del asistente de generación de código, lanzar el siguiente comando:

```bash
pyinstaller --clean --noconfirm proyecto_ejecutable.spec
```

### Ejecutar pipeline de GitLab

Es necesario ejecutar la pipeline que se encarga de actualizar todos los proyectos de UDA en GitLab a partir de los proyectos presentes en GitHub. Una vez estén subidos todos los cambios en los repositorios de GitHub, se debe ejecutar la pipeline pulsando en el botón `New pipeline`:

![Pipeline GitLab](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/gitlab_1.png)

Después, pulsar de nuevo sobre el botón `New pipeline`:

![Pipeline GitLab](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/gitlab_2.png)

Esta acción navega hasta la pantalla de ejecución de la pipeline:

![Pipeline GitLab](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/gitlab_3.png)

Cuando finalice, si todo ha ido bien, se verá así:

![Pipeline GitLab](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/gitlab_4.png)

Finalmente, verificar que los repositorios de GitLab tengan exactamente los mismos cambios que los repositorios de GitHub:

![Pipeline GitLab](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/gitlab_5.png)

### Ejecutar tarea de compilación de x38 en Jenkins

Para terminar con los distribuibles, se debe lanzar la tarea de compilación de x38 en Jenkins presente en ```cac > uda > udaLib > 10-build```:

![Pipeline Jenkins](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/jenkins_1.png)

![Pipeline Jenkins](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/jenkins_2.png)

Una vez en esa pantalla, pulsar sobre `Build with Parameters` presente en el menú izquierdo:

![Pipeline Jenkins](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/jenkins_3.png)

Esta acción llevará a la siguiente pantalla donde se deben elegir las opciones de compilación y pulsar sobre el botón `Ejecución` para lanzar la tarea:

![Pipeline Jenkins](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/jenkins_4.png)

Por ejemplo, tal cual se ve en la captura anterior estaría preparado para las versiones de la rama 4, en cambio, para librerías de las versiones de la rama 6 es necesario ajustar la rama y la JDK con la que compilar:

![Pipeline Jenkins](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/jenkins_5.png)

Una vez la compilación termine, si todo ha ido bien, debería verse de la siguiente forma:

![Pipeline Jenkins](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/jenkins_6.png)

### Comprobar artefactos en Nexus 3

Si la ejecución de Jenkins concluye de forma satisfactoria, los artefactos de x38 estarán disponibles en el repositorio Nexus 3 de EJIE. Para comprobarlo, iniciar sesión en Nexus y buscar las librerías de x38:

![Nexus](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/nexus_1.png)

Para mayor comodidad, una vez cargue la siguiente pantalla ordenar por versión para visualizar fácilmente las más actuales:

![Nexus](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/nexus_2.png)

## Liberar versiones

### Crear releases en los proyectos en GitHub

Indicar en la sección de releases de cada proyecto la versión a liberar, crear una breve descripción incluyendo la lista de commits entre el anterior tag y el actual y por último, adjuntar los distribuibles cuando corresponda. Por ejemplo:

#### udaRup

[![Release](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/release_udaRup.png)](https://github.com/UDA-EJIE/udaRUP/releases)

#### udaLib

En este caso, con el objetivo de evitar posibles diferencias, descargar los artefactos generados desde Nexus y adjuntarlos a la release.

[![Release](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/release_udaLib.png)](https://github.com/UDA-EJIE/udaLib/releases)

#### udaTemplates

[![Release](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/release_udaTemplates.png)](https://github.com/UDA-EJIE/udaTemplates/releases)

#### udaPlugin

[![Release](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/release_udaPlugin.png)](https://github.com/UDA-EJIE/udaPlugin/releases)

## Documentar versión

### Liberar notas de versión y guía de actualización

Redactar la lista de cambios además de una guía de actualización desde la anterior versión estable.

La lista de cambios se redacta en el documento [Versiones-y.x.x](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Versiones-6.x.x) y la guía de actualización en [Actualizar-y.x.x](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Actualizar-6.x.x).

## Despliegue en entornos

### Subir el código a SVN

Subir la nueva versión tanto al **trunk** como al tag correspondiente dentro de los repositorios `x21a`, `x38` y `x48`:

- x21a - código: `svn://cvs.ejiedes.net/x21a/codigo`
- x21a - configuración: `svn://cvs.ejiedes.net/x21a/config`
- x21a - estáticos: `svn://cvs.ejiedes.net/x21a/estatico`
- x38 - código: `svn://cvs.ejiedes.net/x38/codigo`
- x48 - asistente de generación de código y plantillas: `svn://cvs.ejiedes.net/x48/codigo`
- x48 - documentación: `svn://cvs.ejiedes.net/x48/docs`

Recordar que no se deben incluir en los repositorios los archivos específicos de Git ni tampoco las librerías ni clases compiladas en carpetas como por ejemplo: *target*.

NOTA: para evitar que falle el despliegue en WLS 14, es imperativo crear la estructura de directorios `x21aAppWar\WEB-INF\lib` en la sección de código del repositorio de x21a.

### Desplegar x21a en los entornos

Finalmente, para desplegar el último tag creado en SVN en desarrollo, pruebas y producción, hay que realizarlo a través de la herramienta **anthillpro**. Al acceder a esta herramienta, se presenta el siguiente panel de control:

![Anthill](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/anthill_1.png)

Escribir en el buscador el código de la aplicación `x21a`, pulsar sobre el botón `Apply Filter` y esperar a que se listen los resultados:

![Anthill](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/anthill_2.png)

En el caso de la `x21a`, existen tres instancias distintas:

- WebLogic 11: `Proyectos > EJIE > x21a`
- WebLogic 12: `Proyectos > EJIE > x21a_batera`
- WebLogic 14: `Proyectos > EJIE > Weblogic14 > x21a`

Por ejemplo, para desplegar la versión `6.3.1-SNAPSHOT` en el entorno de desarrollo, hay que seleccionar la instancia `Proyectos > EJIE > Weblogic14 > x21a`, accediendo así a la siguiente pantalla:

![Anthill](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/anthill_3.png)

Aquí se pueden revisar los despligues anteriores además de crear uno nuevo. Para lanzar uno nuevo, pulsar sobre el enlace al workflow `1 - Traspaso Version a Desarrollo` y la aplicación nos llevará a la siguiente pantalla donde se pueden configurar los parámetros del despliegue:

![Anthill](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/anthill_4.png)

A modo de ejemplo, estos serían los parámetros para lanzar un despliegue completo con el tag `6.3.1-SNAPSHOT`:

![Anthill](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/anthill_5.png)

Una vez completados los parámetros necesarios y pulsado el botón `Build`, se iniciará el despliegue de la aplicación:

![Anthill](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/anthill_6.png)

Tras pasar varios segundos, recargar la página (también se puede configurar la recarga automática en la esquina superior derecha) para comprobar que el despliegue haya comenzado. Se puede apreciar que ha cambiado cuando en la primera fila de la tabla se aprecia un cambio en el icono, identificador, sello y fecha:

![Anthill](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/anthill_7.png)

Pulsar entonces sobre el enlace del identificador para acceder a la información detallada del despliegue, donde mediante los desplegables, se puede acceder a las tareas ejecutadas y a información más detallada pulsando en los iconos de la columna `Actions`:

![Anthill](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/anthill_8.png)

Una vez termine el despliegue, se podrá apreciar de un vistazo si todo ha ido bien o no. Si todo ha ido bien, se podrán ver varios mensajes de éxito:

![Anthill](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/anthill_9.png)

En caso de que haya algún fallo, es posible acceder a la información detallada del despliegue mediante los botones dibujados con una consola de comandos:

![Anthill](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/releases/anthill_10.png)