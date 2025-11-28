# Generación y liberación de una versión

En este documento se detallará el proceso completo para la generación y liberación de una versión.

## Tareas previas

### Preparar código

El primer paso consiste en lanzar la tarea de generación de estáticos (```npm run all:x21a```) y la de generación de documentación (```npm run doc```) presentes en el proyecto **udaRup**.

Después, hay que subir todo el código que se espere liberar a las ramas **develop-y.x**.

### Lanzar tarea de pruebas de componentes

A continuación, se debe lanzar la tarea que ejecuta múltiples pruebas en los componentes de forma que se garantice que todos funcionan correctamente. Esta tarea puede lanzarse mediante el siguiente comando dentro del proyecto **udaRup**:
```bash
# Navegador completo
npm run test:karma
# Navegador headless
npm run test:karma:ci
```

### Preparación de los proyectos

Una vez todas las pruebas sean correctas, se deben incluir los cambios en las ramas principales de los proyectos (**master**) y crear en esta rama el tag correspondiente a la versión.


## Preparación de distribuibles

### Lanzar tarea de generación de distribuibles

Hay que lanzar la tarea de generación de distribuibles para generar los estáticos y plantillas a liberar mediante el siguiente comando:
```bash
ant -buildfile "..\udaRUP\build.xml"
```

En el caso del asistente de generación de código, es necesario lanzar el siguiente comando aunque cabe destacar que para ello hay que instalar previamente **Python**, **pip** y el módulo **PyInstaller**:
```bash
pyinstaller --clean --noconfirm proyecto_ejecutable.spec
```

### Ejecutar pipeline de GitLab

Es necesario ejecutar la pipeline que se encarga de actualizar todos los proyectos de UDA en GitLab a partir de los proyectos presentes en GitHub.

### Ejecutar tarea de compilación de x38 en Jenkins

Por último, para terminar con los distribuibles, se debe lanzar la tarea de compilación de x38 en Jenkins presente en ```cac > uda > udaLib > 10-build```. Si concluye de forma satisfactoria, los artefactos de x38 estarán disponibles en el repositorio Nexus 3 de EJIE.

## Liberar versiones

### Crear releases en los proyectos en GitHub

Indicar en la sección de releases de cada proyecto la versión a liberar, crear una breve descripción incluyendo la lista de commits entre el anterior tag y el actual y por último, adjuntar los distribuibles cuando corresponda (**udaRup**, **udaLib**, **udaTemplates** y **udaPlugin**).

## Documentar versión

### Liberar notas de versión y guía de actualización

Redactar la lista de cambios además de una guía de actualización desde la anterior versión estable.

La lista de cambios se redacta en el documento ```Versiones-y.x.x``` y la guía de actualización en ```Actualizar-y.x.x```.

## Despliegue en entornos

### Subir el código a SVN

Subir la nueva versión tanto al **trunk** como al tag correspondiente dentro del repositorio en SVN.

### Desplegar x21a en los entornos

Desplegar en desarrollo, pruebas y producción el último tag creado en SVN.