En esta sección iremos indicando como mantenerse actualizado con las últimas versiones disponibles de los componentes de <img src='https://uda-ejie.github.io/images/imgwikis/uda-mini-micro2.png' alt='UDA' />, es decir, cuando ya se dispone de una aplicación generada y se desea incorporar las últimas actualizaciones.

**Para el proceso de actualización se da por hecho lo siguiente**:
* La actualización se realiza sobre una aplicación con la versión 5.0.0 de RUP. La actualización directa desde versiones anteriores requiere realizar bastantes modificaciones extras.
* Los ficheros originales de RUP no han sido modificados.

Si lo que buscas es información sobre cómo mantener tu entorno de desarrollo actualizado, debes consultar la sección [Instalar](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Instalar) o por el contrario, si lo que quieres es actualizar una aplicación con UDA 4.x.x, debes de consultar la wiki [Actualizar 4.x.x](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Actualizar-4.x.x).

**IMPORTANTE:** 
* desde la versión 4.1.0 de UDA, es necesario hacer uso de la función **initRupI18nPromise()** para cargar los recursos idiomáticos, se puede encontrar más información dentro de este documento en el [apartado de la versión 4.1.0](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Actualizar-4.x.x#v410-12-noviembre-2019).
* por el momento al menos, no se pueden usar los combos mixtos en las aplicaciones que tengan Hdiv activado. El motivo es simple, Hdiv funciona con identificadores cifrados y al utilizar combos mixtos, van a existir identificadores sin cifrar, dando lugar a un bloqueo por parte de Hdiv por ser un problema de seguridad.
  
***

### v5.0.3 (3-mayo-2022)

Para actualizar una aplicación UDA a la versión v5.0.3 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup](https://github.com/UDA-EJIE/udaRUP/releases/download/v5.0.3/rup-v5.0.3.zip).

#### Plugin y Templates

Para generar código correspondiente a la versión v5.0.3 de UDA mediante el plugin de generación de código, [se deberá actualizar](https://github.com/UDA-EJIE/udaPlugin/releases/download/v5.0.3/udaPlugin_5.0.3_generic.zip) y usar también las [templates](https://github.com/UDA-EJIE/udaTemplates/releases/download/v5.0.3/templates-v5.0.3.zip) que correspondan a la versión. Es importante no marcar la casilla que dice "Contact all update sites during install to find required software" porque actualizará paquetes de Eclipse IDE a versiones no compatibles con la JDK 1.8.

#### Actualizar la versión de x38

Para actualizar la librería habrá que descargar la [nueva versión de x38](https://github.com/UDA-EJIE/udaLib/releases/tag/v5.0.3) y seguir los siguientes pasos:

* Actualizar fichero ```xxxEar\pom.xml```
```xml
<properties>
	<com.ejie.x38.version>5.0.3-RELEASE</com.ejie.x38.version>
</properties>
```

### v5.0.2 (29-diciembre-2021)

Para actualizar una aplicación UDA a la versión v5.0.2 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup](https://github.com/UDA-EJIE/udaRUP/releases/download/v5.0.2/rup-v5.0.2.zip).

#### Plugin y Templates

Para generar código correspondiente a la versión v5.0.2 de UDA mediante el plugin de generación de código, [se deberá actualizar](https://github.com/UDA-EJIE/udaPlugin/releases/download/v5.0.2/udaPlugin_5.0.2_generic.zip) y usar también las [templates](https://github.com/UDA-EJIE/udaTemplates/releases/download/v5.0.2/templates-v5.0.2.zip) que correspondan a la versión.

#### Actualizar la versión de x38

Para actualizar la librería habrá que descargar la [nueva versión de x38](https://github.com/UDA-EJIE/udaLib/releases/tag/v5.0.2) y seguir los siguientes pasos:

* Actualizar fichero ```xxxEar\pom.xml```
```xml
<properties>
	<com.ejie.x38.version>5.0.2-RELEASE</com.ejie.x38.version>
</properties>
```

#### Aplicación

El fichero ```xxxAppWar\WebContent\WEB-INF\includeTemplate.inc``` contiene una asignación incorrecta por no ser el lugar adecuado (solo si se generó la aplicación como desarrollo para EJIE) y otra totalmente innecesaria, por lo tanto, hay que eliminar ambas:
```inc
<script>
//Habilitamos el envío de trazas a PIB
window.IS_EJIE = true;
</script>
```

```inc
<c:set var="staticsUrl" value='${staticsUrl}' />
```

Siempre y cuando se trate de un desarrollo para EJIE, es posible habilitar el envío de trazas a PIB definiendo en los ficheros correctos el primer bloque de código anteriormente eliminado. Esto nos ayudará a conocer el uso real de los componentes, permitiéndonos enfocarnos más en el desarrollo de unos u otros. Si se desea activar, hay que incluir el siguiente bloque de código en todos los ```xxxAppWar\WebContent\WEB-INF\layouts\template***.jsp``` justo antes del cierre de la etiqueta **head**:
```jsp
<script>
	// Habilitar el envío de trazas a PIB.
	window.IS_EJIE = true;
</script>
```

#### Cambios opcionales

##### Incluir fichero de estilos personalizados

Puede que no todas las aplicaciones tengan la necesidad de crear estilos personalizados, por ese motivo este cambio se presenta como opcional, pero, en caso de necesitar crear estilos específicos para la aplicación, habrá que generar un fichero CSS e incluirlo en ```xxxAppWar\WebContent\WEB-INF\layouts\includes\xxx.styles.inc```:
```inc
<!-- CSS personalizado -->
<link href="${staticsUrl}/xxx/styles/xxx.css" rel="stylesheet" type="text/css" />
```

##### Añadir appender de Hdiv a ```logback.xml```

Aunque este cambio también es opcional, se aconseja llevarlo a cabo porque permitirá disponer de las trazas de Hdiv en un fichero específico, para ello, bastará con añadir las siguientes definiciones en el fichero ```xxxConfig\logback.xml``` del proyecto que contiene las configuraciones de la aplicación:
```xml
<appender name="salidaHdivAppender" class="ch.qos.logback.core.rolling.RollingFileAppender">
	<File>${log.path}/salidaHdiv_${CONTEXT_NAME}_${weblogic.Name}.log</File>
	<encoder class="ch.qos.logback.core.encoder.LayoutWrappingEncoder">
		<layout class="com.ejie.x38.log.LogLayout">
			<appCode>${CONTEXT_NAME}</appCode>
			<instance>${weblogic.Name}</instance>	
		</layout>
	</encoder>
	<rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
		<!-- rollover daily -->
		<fileNamePattern>${log.path}/salidaHdiv_${CONTEXT_NAME}_${weblogic.Name}.%d{yyyy-MM-dd}.%i.log.gz</fileNamePattern>
		<timeBasedFileNamingAndTriggeringPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedFNATP">
			<maxFileSize>100MB</maxFileSize>
		</timeBasedFileNamingAndTriggeringPolicy>
		<!-- 7-day history -->
		<maxHistory>6</maxHistory>
	</rollingPolicy>
</appender>

<!-- Appender para las trazas de Hdiv -->
<logger name="com.ejie.x38.hdiv" level="${log.level.udaTrazas}">
	<appender-ref ref="salidaHdivAppender"/>
</logger>

<logger name="com.hdivsecurity" level="${log.level.udaTrazas}">
	<appender-ref ref="salidaHdivAppender"/>
</logger>

<logger name="org.hdiv" level="${log.level.udaTrazas}">
	<appender-ref ref="salidaHdivAppender"/>
</logger>
```

### v5.0.1 (20-julio-2021)

Para actualizar una aplicación UDA a la versión v5.0.1 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup](https://github.com/UDA-EJIE/udaRUP/releases/download/v5.0.1/rup-v5.0.1.zip).

#### Plugin y Templates

Para generar código correspondiente a la versión v5.0.1 de UDA mediante el plugin de generación de código, [se deberá actualizar](https://github.com/UDA-EJIE/udaPlugin/releases/download/v5.0.1/udaPlugin_5.0.1_generic.zip) y usar también las [templates](https://github.com/UDA-EJIE/udaTemplates/releases/download/v5.0.1/templates-v5.0.1.zip) que correspondan a la versión.

#### Actualizar la versión de x38

Para actualizar la librería habrá que descargar la [nueva versión de x38](https://github.com/UDA-EJIE/udaLib/releases/tag/v5.0.1) y seguir los siguientes pasos:

* Actualizar fichero ```xxxEar\pom.xml```

```xml
<properties>
	<com.ejie.x38.version>5.0.1-RELEASE</com.ejie.x38.version>
</properties>
```

### v5.0.0 (30-junio-2021)

La actualización de una aplicación UDA desde una versión 4.x.x a la nueva versión v5.0.0 se recoge de forma más detallada en el siguiente [documento](https://github.com/UDA-EJIE/udaRUP/blob/develop/doc/MIGRACION_4-5.md).

Siempre es recomendable actualizar lo siguiente:
* el entorno de desarrollo con las librerías.
* las [plantillas de generación de código](https://github.com/UDA-EJIE/udaTemplates/releases/download/v5.0.0/templates-v5.0.0.zip).
* el [plugin UDA](https://github.com/UDA-EJIE/udaPlugin/releases/download/v5.0.0/udaPlugin_5.0.0_generic.zip) en el IDE de desarrollo.