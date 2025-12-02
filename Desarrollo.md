# Desarrollo del frontend y backend

El objetivo de este documento es explicar de forma detallada la forma en la que se desarrolla UDA. Se harán uso de ejemplos para facilitar la comprensión del documento.

## Frontend (udaRup)

Para el desarrollo del frontend es necesario disponer de Node.js (actualmente de la versión **22**) puesto que mediante su gestor de paquetes, llamado NPM (Node Package Manager), se instalan las dependencias necesarias para el desarrollo.

Una vez instalado, lanzar el siguiente comando desde el proyecto `udaRup` para instalar las dependencias del proyecto:

```bash
npm install
```

Ahora, este paso no es obligatorio pero sí recomendable porque permite que cada vez que realicemos cambios, como los que haremos a continuación, se detecten y compilen automáticamente. Para ello, lanzar el siguiente comando y mantener la consola abierta mientras el comando permanezca en ejecución:

```bash
npm run watch-x21a
```

Cabe decir que este comando solo resulta útil si se desarrolla usando la aplicación **x21a** del repositorio de ejemplo [udaDemoApp](https://github.com/UDA-EJIE/udaDemoApp) para validar los cambios porque también traslada los cambios a sus estáticos.

En este momento, ya es posible comenzar con el desarrollo del frontend. Por ejemplo, si quisieramos modificar algún estilo visual, como el color de fondo de las filas seleccionadas en la tabla, deberíamos hacerlo en el archivo correspondiente dentro del directorio `scss`, en este caso buscar en el archivo ```scss/bootstrap-materializado/table-material.scss``` el siguiente bloque de código y modificar el valor de la propiedad `background-color`:

```scss
tr > th {
    border: none;
    border-bottom: 1px solid $whitish-grey-color;
    background-color: $whitish-grey-color-light;

    ...
}
```

Digamos que además de esto, queremos que por defecto las tablas tengan un adaptador distinto, para ello, deberíamos modificar la propiedad `adapter` en el archivo ```src/rup_table/rup.table.js```:

```javascript
adapter: 'table_material'
```

Llegados a este punto, si hubiéramos lanzado el comando ```npm run watch-x21a```, los cambios se habrían ido aplicando automáticamente y podrían haberse visto reflejados inmediatamente en la aplicación de ejemplo **x21a**.

Recordar que siempre es recomendable ejecutar las pruebas de componentes de forma habitual usando cualquiera de los siguientes comandos:

```bash
# Navegador completo
npm run test:karma
# Navegador headless
npm run test:karma:ci
```

A continuación, es el momento de compilar el proyecto mediante el siguiente comando para que los cambios surtan efecto:

```bash
ant -buildfile "..\udaRUP\build.xml"
```

El comando compilará el proyecto y generará los archivos estáticos en una carpeta llamada `dist` en el directorio superior a `udaRUP`. Es posible modificar la ubicación del directorio `dist` mediante la propiedad `baseDir` de `build.xml`.

## Backend (udaLib)

El desarrollo backend se centra en la librería x38 del repositorio [udaLib](https://github.com/UDA-EJIE/udaLib) y no en el de **x21a** porque esta es última una aplicación de ejemplo (basada en Spring MVC).

El proyecto **udaLib** es una librería de utilidades para las aplicaciones UDA, pero sigue los principios de Spring Framework, por lo tanto, no tiene complejidades especiales más allá de las que Spring pueda contener.

Al tratarse de un proyecto mavenizado, el único requisito previo es tener instalado Maven. Sí que es cierto que para trabajar en un entorno de EJIE, es necesario disponer de acceso a su repositorio de nexus. Para que Maven pueda usar dicho repositorio, es imperativo declarar su uso y las credenciales en el archivo de configuración o *pom* de cada proyecto, pero es mucho más cómodo y mantenible hacerlo en el archivo de configuración de Maven. Un ejemplo de esta configuración:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.2.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.2.0 https://maven.apache.org/xsd/settings-1.2.0.xsd">
	<localRepository>C:/Program Files/apache-maven/repository</localRepository>
	<interactiveMode>false</interactiveMode>
	<offline>false</offline>
	<activeProfiles>
		<activeProfile>nexus</activeProfile>
	</activeProfiles>
	<profiles>
		<profile>
			<id>nexus</id>
			<repositories>
				<repository>
					<id>nexus3</id>
					<url>https://bin.alm02.itbatera.euskadi.eus/repository/in-house-app-group/</url>
					<releases>
						<enabled>true</enabled>
						<updatePolicy>always</updatePolicy>
					</releases>
					<snapshots>
						<enabled>true</enabled>
						<updatePolicy>always</updatePolicy>
					</snapshots>
				</repository>
			</repositories>
			<pluginRepositories>
				<pluginRepository>
					<id>nexus3</id>
					<url>https://bin.alm02.itbatera.euskadi.eus/repository/in-house-app-group/</url>
					<releases>
						<enabled>true</enabled>
						<updatePolicy>always</updatePolicy>
					</releases>
					<snapshots>
						<enabled>true</enabled>
						<updatePolicy>always</updatePolicy>
					</snapshots>
				</pluginRepository>
			</pluginRepositories>
		</profile>
	</profiles>
	<mirrors>
		<mirror>
			<id>internal-repository</id>
			<name>Maven Repository Manager running on nexus3</name>
			<url>https://bin.alm02.itbatera.euskadi.eus/repository/in-house-app-group/</url>
			<mirrorOf>*,!nexus3,external:*,!in-house-app-group</mirrorOf>
		</mirror>
	</mirrors>
	<servers>
		<server>
			<id>nexus3</id>
			<username>USER</username>
			<password>PASSWORD</password>
		</server>
	</servers>
</settings>
```

Es totalmente recomendable cifrar las credenciales para evitar almacenarlas en texto plano. Más información en [la guía de Maven](https://maven.apache.org/guides/mini/guide-encryption.html) que lo explica en detalle.

De forma que sirva de ejemplo, supongamos que se han realizado varias modificaciones en las clases de esta librería y queremos liberar una nueva versión, como el proyecto está mavenizado la forma de proceder es muy sencilla, pero antes deberíamos modificar una constante para que refleje la nueva versión. Modificar la constante  en `X38_VERSION` en ```x38ShLibClasses/x38ShLibClasses/src/main/java/com/ejie/x38/util/Constants.java```:

```java
public static final String X38_VERSION = "6.3.1-SNAPSHOT";
```

A continuación, bastaría con lanzar los siguientes comandos para modificar todos los *pom* de los módulos que forman el proyecto:

```bash
# Modificar versión
mvn versions:set -DnewVersion=6.3.1-SNAPSHOT

# Confirmar cambio de versión
mvn versions:commit
```

Después, para generar los artefactos, lanzar el siguiente comando y una vez termine podrán ser encontrados en la carpeta `target` de cada módulo:

```bash
mvn package
```

## Asistente de generación de código (udaPlugin)

Generalmente conocido como "Plugin de UDA", es un asistente de generación de código que permite generar automáticamente código a partir de plantillas. Dichas plantillas usan el sistema de plantillado [Jinja](https://github.com/pallets/jinja/).

El proyecto está desarrollado usando el lenguaje de programación [Python](https://www.python.org/), pero para compilarlo también necesita disponer del instalador de paquetes de Python llamado [pip](https://pypi.org/project/pip/) además del módulo [PyInstaller](https://pyinstaller.org/en/stable/).

A modo de ejemplo y de forma similar a como se ha hecho en la sección anterior, pongamos que queremos modificar la versión que mostrará el asistente en sus pantallas:

![udaPlugin](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/desarrollo/udaPlugin_1.png)

Es necesario modificar el valor de la constante `VERSION_STR` en el archivo `udaPlugin/plugin/utils.py`:

```python
VERSION_STR = "Version 6.3.1-SNAPSHOT"
```

Una vez modificado, bastará con lanzar el siguiente comando para compilar el proyecto y obtener un ejecutable:

```bash
pyinstaller --clean --noconfirm proyecto_ejecutable.spec
```

El compilado se encontrará en el directorio `udaPlugin/dist/copierUDA` y tras ejecutarlo, se mostrará la nueva versión en las pantallas del asistente:

![udaPlugin](https://raw.githubusercontent.com/UDA-EJIE/uda-ejie.github.io/refs/heads/master/images/imgwikis/desarrollo/udaPlugin_2.png)

## Liberar versión

Cuando se desee liberar una versión que incluya todos los cambios realizados, referirse al documento [Releases](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Releases) que explica detalladamente el proceso.