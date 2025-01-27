En esta sección iremos indicando como mantenerse actualizado con las últimas versiones disponibles de los componentes de <img src='https://uda-ejie.github.io/images/imgwikis/uda-mini-micro2.png' alt='UDA' />, es decir, cuando ya se dispone de una aplicación generada y se desea incorporar las últimas actualizaciones.

**Para el proceso de actualización se da por hecho lo siguiente**:
* La actualización se realiza sobre una aplicación con la versión previa dentro de la misma _mayor version_ 5.x.x. La actualización desde versiones anteriores requiere realizar bastantes modificaciones extras y no está recomendada.
* Los ficheros originales de RUP no han sido modificados.

Si lo que buscas es información sobre cómo mantener tu entorno de desarrollo actualizado, debes consultar la sección [Instalar](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Instalar) o por el contrario, si lo que quieres es actualizar una aplicación con UDA 4.x.x, debes de consultar la wiki [Actualizar 4.x.x](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Actualizar-4.x.x).

**IMPORTANTE:** 
* Existe la posibilidad de que el validador de JavaScript de Eclipse IDE, arroje falsos positivos con operadores de ES2020 cuando analice la carpeta de estáticos de UDA, a fin de evitar este inconveniente, hay que suspender los validadores de JavaScript sobre la carpeta problemática:
    * Para ello, se debe acceder a las propiedades del proyecto de estáticos, después entrar a la sección de validación y una vez situados en la fila que hace referencia a las validaciones de JavaScript, pulsar sobre el botón que hay en la columna de ajustes (tercera columna) y se abrirá una nueva ventana.
    * En la ventana recién abierta, hay que pulsar sobre el botón que permite crear una regla de exclusión grupal, después seleccionar el grupo creado y a continuación, pulsar sobre el botón de añadir regla, esto abrirá otra ventana donde se deberá seleccionar la segunda opción ("Folder or file name") e incluir la ruta `WebContent/rup`.
    * Una vez hecho esto, solo habría que pulsar sobre aceptar o aplicar en todas las ventanas que se hayan ido abriendo durante el proceso y finalmente, forzar la ejecución de los validadores, haciendo desaparecer los falsos positivos.

### v5.4.2 (21-enero-2025)

Para actualizar una aplicación UDA a la versión v5.4.2 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup](https://github.com/UDA-EJIE/udaRUP/releases/download/v5.4.2/rup-v5.4.2.zip).

#### Templates

Para generar código correspondiente a la versión v5.4.2 de UDA bastará con actualizar las [plantillas](https://github.com/UDA-EJIE/udaTemplates/releases/download/v5.4.2/templates-v5.4.2.zip) puesto que el plugin no ha recibido cambios.

#### Actualizar la versión de x38 y Hdiv

Será necesario descargar la [nueva versión de x38](https://github.com/UDA-EJIE/udaLib/releases/tag/v5.4.2) además de la de [Hdiv](https://github.com/UDA-EJIE/udaHdiv/releases/tag/v5.2.0):

* Actualizar fichero ```xxxEar\pom.xml```
```xml
<properties>
	<com.ejie.x38.version>5.4.2-RELEASE</com.ejie.x38.version>
	<com.ejie.hdiv.ce.version>5.2.0-RELEASE</com.ejie.hdiv.ce.version>
</properties>
```

#### Aplicación

##### El método del controlador que recibe la petición de eliminar un filtro en una lista necesita ser de tipo DELETE

Es necesario ajustar el método en el controlador para que las peticiones que hace el componente rup_list sean correctamente validadas por Hdiv. El cambio a realizar es sencillo, simplemente se debe reemplazar la anotación ```@PostMapping``` por ```@DeleteMapping```. Por ejemplo:

```java
// Elimina un filtro
@UDALink(name = "multifilterDelete")
@DeleteMapping(value = "/multiFilter/delete")
public @ResponseBody Resource<Filter> filterDelete(@RequestBody Filter filtro) {
	TableUsuarioController.logger.info("[DELETE - table] : delete filter");
	return new Resource<Filter>(filterService.delete(filtro));
}
```

##### Eliminar el envío de trazas y métricas a BIG-DATA

En aquellas aplicaciones en las que el envío de trazas y métricas esté activo, es necesario llevar a cabo los siguientes pasos para eliminar el envío puesto que el servicio de métricas, pronto va a ser dado de baja por parte de EJIE y el envío de trazas a BIG-DATA tampoco tiene un futuro a largo plazo:

* Eliminar del fichero ```xxxEar\pom.xml```
```xml
<dependency>
	<groupId>com.ejie</groupId>
	<artifactId>w43ta</artifactId>
	<version>2.4</version>
</dependency>
```

* Eliminar del fichero ```xxxAppWar\WebContent\WEB-INF\spring\mvc-config.xml```
```xml
<!-- Audit  -->
<bean id="auditController" class="com.ejie.x38.audit.AuditController" />
```

* Eliminar de los ficheros ```xxxConfig\xxx.properties``` y ```xxxConfig\logback.xml``` todas las propiedades o referencias que contengan el prefijo ```momo``` o ```w43ta```.

##### Redirección configurable en error de autenticación

Permite configurar en las propiedades de la aplicación si se desea redireccionar cuando una petición XHR falla por no disponer de credenciales válidas. La propiedad necesaria para definirlo es `xhr.redirectOnError` y admite valores booleanos.

También se podrá definir a dónde redireccionar mediante `xhr.unauthorizedPage`, habiendo tres opciones de configuración disponibles:
   - Si no se define, redireccionará al endpoint que está securizado.
   - Definido a *referer*, redireccionará al origen desde el que se realizó la petición que falló.
   - Definido a una URL, redireccionará siempre a esa URL.

Para que se puedan detectar los errores de autenticación y así redireccionar, es necesario añadir el siguiente controlador del evento `ajaxError` en el `_layoutLoader.js`:

```js
$(document).on("ajaxError", function(event, jqXHR, ajaxSettings, thrownError) {
	if (jqXHR.status === 401 || jqXHR.status === 403) {
		window.location.href = jqXHR.getResponseHeader("LOCATION");
	}
});
```

### v5.4.1 (09-abril-2024)

Para actualizar una aplicación UDA a la versión v5.4.1 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup](https://github.com/UDA-EJIE/udaRUP/releases/download/v5.4.1/rup-v5.4.1.zip).

#### Templates

Para generar código correspondiente a la versión v5.4.1 de UDA bastará con actualizar las [plantillas](https://github.com/UDA-EJIE/udaTemplates/releases/download/v5.4.1/templates-v5.4.1.zip) puesto que el plugin no ha recibido cambios.

#### Actualizar la versión de x38

Será necesario descargar la [nueva versión de x38](https://github.com/UDA-EJIE/udaLib/releases/tag/v5.4.1):

* Actualizar fichero ```xxxEar\pom.xml```
```xml
<properties>
	<com.ejie.x38.version>5.4.1-RELEASE</com.ejie.x38.version>
</properties>
```

### v5.4.0 (04-enero-2024)

Para actualizar una aplicación UDA a la versión v5.4.0 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup](https://github.com/UDA-EJIE/udaRUP/releases/download/v5.4.0/rup-v5.4.0.zip).

#### Plugin y Templates

Para generar código correspondiente a la versión v5.4.0 de UDA mediante el [plugin de generación de código](https://github.com/UDA-EJIE/udaPlugin/releases/download/v5.4.0/udaPlugin_5.4.0_generic.zip), [se deberá actualizar](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Instalar) y usar también las [plantillas](https://github.com/UDA-EJIE/udaTemplates/releases/download/v5.4.0/templates-v5.4.0.zip) que correspondan a la versión. Es importante no marcar la casilla que dice "Contact all update sites during install to find required software" porque actualizará paquetes de Eclipse IDE a versiones no compatibles con la JDK 1.8.

#### Actualizar la versión de x38 y Hdiv

Será necesario descargar la [nueva versión de x38](https://github.com/UDA-EJIE/udaLib/releases/tag/v5.4.0) además de la de [Hdiv](https://github.com/UDA-EJIE/udaHdiv/releases/tag/v5.1.0):

* Actualizar fichero ```xxxEar\pom.xml```
```xml
<properties>
	<com.ejie.x38.version>5.4.0-RELEASE</com.ejie.x38.version>
	<com.ejie.hdiv.ce.version>5.1.0-RELEASE</com.ejie.hdiv.ce.version>
</properties>
```

#### Aplicación

##### Cambiar paquetería del bean secureSerializerModule

En la configuración de jackson, concretamente en `jackson-config.xml` se debe sustituir la paquetería del bean indicado por la siguiente:

```xml
<!-- Serializador utilizado por Hdiv  -->
<bean id="secureSerializerModule" class="com.ejie.x38.hdiv.serialization.EjieSecureModule" />
```

##### Implementar un método nuevo en la clase de configuración UDA4HdivConfig

El método permite ajustar configuraciones internas de Hdiv:

```java
@Override
public void customConfigure(final SecurityConfigBuilder builder) {
}
```

##### Cambios en el mock de XLNetS

Ha dejado de usarse el componente rup_combo en favor de rup_select, y como para ello ha sido necesario ajustar las claves de los valores que devuelve el mock, ahora solo es compatible con rup_select.

El cambio mínimo a realizar es sencillo, se trata de sustituir el siguiente pedazo de código:
```js
//Se Crea el combo de seleccion
$('#userCombo').rup_combo({
	source : USERNAMES,
	width: 250,
	selected: 'udaAnonymousUser',
	select: function(event, object){
		$('#selectedUserName').html(object.value);	
	}
});
```

Por este otro:
```js
// Crea el select de seleccion.
$('#userCombo').rup_select({
	data: USERNAMES,
	allowClear: false,
	selected: 'udaAnonymousUser'
});
```

Aunque en realidad la mejor forma de poner al día la pantalla del mock es realizando todos los cambios del commit [Poner al día el mock](https://github.com/UDA-EJIE/udaDemoApp/commit/607d8c7939b67199b8b836cd4f0dae85e225be77).

##### Incluir un formulario para el seeker

El seeker de la tabla (buscador) fallaba porque necesitaba disponer de un formulario, por ese motivo, es necesario incluirlo en la JSP que contenga la tabla siempre y cuando se use este módulo de la tabla. Por ejemplo:

```jsp
<!-- Formulario necesario para garantizar el correcto funcionamiento del seeker con Hdiv -->
<spring:url value="/table/search" var="seekerURL"/>
<form:form modelAttribute="usuario" id="example_seeker_form" class="d-none" action="${seekerURL}" method="POST">
	<form:input path="nombre" id="nombre_example_seeker_form" />
	<form:input path="apellido1" id="apellido1_example_seeker_form" />
	<form:input path="apellido2" id="apellido2_example_seeker_form" />
	<form:input path="fechaAlta" id="fechaAlta_example_seeker_form" />
	<form:input path="fechaBaja" id="fechaBaja_example_seeker_form" />
	<form:radiobutton path="ejie" value="0"/>
	<form:radiobutton path="ejie" value="1"/>
	<form:select path="rol" id="rol_example_seeker_form" />
</form:form>
```

##### Cambios de Hdiv

Ahora existe la posibilidad de desactivar Hdiv sin que esto conlleve problemas en la aplicación. El documento [Hdiv](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Hdiv#9-desactivación) menciona los pasos a seguir para su desactivación.

### v5.3.0 (24-mayo-2023)

Para actualizar una aplicación UDA a la versión v5.3.0 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup](https://github.com/UDA-EJIE/udaRUP/releases/download/v5.3.0/rup-v5.3.0.zip).

#### Plugin y Templates

Para generar código correspondiente a la versión v5.3.0 de UDA mediante el [plugin de generación de código](https://github.com/UDA-EJIE/udaPlugin/releases/download/v5.3.0/udaPlugin_5.3.0_generic.zip), [se deberá actualizar](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Instalar) y usar también las [plantillas](https://github.com/UDA-EJIE/udaTemplates/releases/download/v5.3.0/templates-v5.3.0.zip) que correspondan a la versión. Es importante no marcar la casilla que dice "Contact all update sites during install to find required software" porque actualizará paquetes de Eclipse IDE a versiones no compatibles con la JDK 1.8.

#### Actualizar la versión de x38 y Hdiv

Será necesario descargar la [nueva versión de x38](https://github.com/UDA-EJIE/udaLib/releases/tag/v5.3.0) además de la de [Hdiv](https://github.com/UDA-EJIE/udaHdiv/releases/tag/v5.0.0):

* Actualizar fichero ```xxxEar\pom.xml```
```xml
<properties>
	<com.ejie.x38.version>5.3.0-RELEASE</com.ejie.x38.version>
	<com.ejie.hdiv.ce.version>5.0.0-RELEASE</com.ejie.hdiv.ce.version>
</properties>
```

#### Aplicación

##### Método deprecado

El método `getSelectMultipleQuery` de la clase de x38 *TableManager* y que es usado en los *DaoImpl* ha sido deprecado, en su lugar, debería comenzar a usarse su homólogo de cinco parámetros, enviando como nuevo parámetro el valor de la constante *ORDER_BY_WHITE_LIST* que contenga la clase desde la que se le llama, por ejemplo:
```java
// Deprecado
StringBuilder sbRemoveMultipleSQL = sbSQL.append(TableManager.getSelectMultipleQuery(tableRequestDto, Usuario.class, params, "ID"));

// Nuevo
StringBuilder sbRemoveMultipleSQL = sbSQL.append(TableManager.getSelectMultipleQuery(tableRequestDto, Usuario.class, params, TableUsuarioDaoImpl.ORDER_BY_WHITE_LIST, "ID"));
```

##### Cambios de Hdiv
Comprobar que los cambios descritos en el documento de [migración Hdiv EE a Hdiv CE](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Migraci%C3%B3n-Hdiv-EE-a-Hdiv-CE) están aplicados

Cambio en la paquetería de las librerías 
``` java
// Reemplazar la paquetería en todos los archivos que la usen (.java, .xml, etc.)).
// Anterior
package org.hdiv

// Nuevo
package com.ejie.hdiv
```

### v5.2.0 (5-abril-2023)

Para actualizar una aplicación UDA a la versión v5.2.0 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup](https://github.com/UDA-EJIE/udaRUP/releases/download/v5.2.0/rup-v5.2.0.zip).

#### Plugin y Templates

Para generar código correspondiente a la versión v5.2.0 de UDA mediante el [plugin de generación de código](https://github.com/UDA-EJIE/udaPlugin/releases/download/v5.2.0/udaPlugin_5.2.0_generic.zip), [se deberá actualizar](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Instalar) y usar también las [plantillas](https://github.com/UDA-EJIE/udaTemplates/releases/download/v5.2.0/templates-v5.2.0.zip) que correspondan a la versión. Es importante no marcar la casilla que dice "Contact all update sites during install to find required software" porque actualizará paquetes de Eclipse IDE a versiones no compatibles con la JDK 1.8.

#### Actualizar la versión de x38 y añadir nueva dependencia para PIF

Será necesario descargar la [nueva versión de x38](https://github.com/UDA-EJIE/udaLib/releases/tag/v5.2.0) además de incluir una nueva dependencia:

* Actualizar fichero ```xxxEar\pom.xml```
```xml
<properties>
	<com.ejie.x38.version>5.2.0-RELEASE</com.ejie.x38.version>
</properties>
```

```xml
<dependency>
	<groupId>commons-configuration</groupId>
	<artifactId>commons-configuration</artifactId>
	<version>1.6</version>
</dependency>
```

#### Aplicación

En esta versión, es necesario llevar a cabo los siguientes cambios indicados en el documento [migración Hdiv EE a Hdiv CE](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Migraci%C3%B3n-Hdiv-EE-a-Hdiv-CE).

### v5.1.0 (14-noviembre-2022)

Para actualizar una aplicación UDA a la versión v5.1.0 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup](https://github.com/UDA-EJIE/udaRUP/releases/download/v5.1.0/rup-v5.1.0.zip).

#### Plugin y Templates

Para generar código correspondiente a la versión v5.1.0 de UDA mediante el plugin de generación de código, [se deberá actualizar](https://github.com/UDA-EJIE/udaPlugin/releases/download/v5.1.0/udaPlugin_5.1.0_generic.zip) y usar también las [plantillas](https://github.com/UDA-EJIE/udaTemplates/releases/download/v5.1.0/templates-v5.1.0.zip) que correspondan a la versión. Es importante no marcar la casilla que dice "Contact all update sites during install to find required software" porque actualizará paquetes de Eclipse IDE a versiones no compatibles con la JDK 1.8.

#### Actualizar la versión de x38

Para actualizar la librería habrá que descargar la [nueva versión de x38](https://github.com/UDA-EJIE/udaLib/releases/tag/v5.1.0) y seguir los siguientes pasos:

* Actualizar fichero ```xxxEar\pom.xml```
```xml
<properties>
	<com.ejie.x38.version>5.1.0-RELEASE</com.ejie.x38.version>
</properties>
```

#### Aplicación

En esta versión, es necesario llevar a cabo los siguientes cambios de configuración:

- Incluir la propiedad `DEFAULT_LANG` en el archivo **base-includes** de la aplicación que está ubicado en ```xxxAppWar\WebContent\WEB-INF\layouts\base-includes.jsp```:

	```jsp
	DEFAULT_LANG = "${mvcInterceptor.defaultLanguage}"
	```

- Añadir la propiedad `locale.allowInheritance` que sirve para definir la herencia en **LocaleContextHolder**. Realizar el cambio en el archivo properties de la aplicación que está ubicado en ```xxxConfig\xxx.properties```:

	```properties
	#Locale
	locale.allowInheritance=false
	```

Esta versión incluye una gran actualización del componente **rup_tree** en la que se ha actualizado el componente subyacente (jsTree v3.3.12) y se ha eliminado código innecesario u obsoleto, por lo que en caso de usarlo, es necesario revisar la documentación de [rup_tree](https://github.com/UDA-EJIE/udaRUP/blob/master/doc/api/rup.tree.md) y [jsTree](https://www.jstree.com/api/) para poder realizar los cambios pertinentes.

También ha sido incluido un nuevo componente llamado **rup_select** que viene a sustituir a los actuales **rup_autocomplete** y **rup_combo**, por este motivo, a partir de ahora quedan deprecados y serán eliminados en UDA 6.0.0. Los métodos que expone el nuevo componente son similares a los existentes, lo que facilita enormemente su adopción. Puede encontrarse [más información en la documentación del componente](https://github.com/UDA-EJIE/udaRUP/blob/master/doc/api/rup.select.md).

### v5.0.4 (20-julio-2022)

Para actualizar una aplicación UDA a la versión v5.0.4 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup](https://github.com/UDA-EJIE/udaRUP/releases/download/v5.0.4/rup-v5.0.4.zip).

#### Plugin y Templates

Para generar código correspondiente a la versión v5.0.4 de UDA mediante el plugin de generación de código, [se deberá actualizar](https://github.com/UDA-EJIE/udaPlugin/releases/download/v5.0.4/udaPlugin_5.0.4_generic.zip) y usar también las [templates](https://github.com/UDA-EJIE/udaTemplates/releases/download/v5.0.4/templates-v5.0.4.zip) que correspondan a la versión. Es importante no marcar la casilla que dice "Contact all update sites during install to find required software" porque actualizará paquetes de Eclipse IDE a versiones no compatibles con la JDK 1.8.

#### Actualizar la versión de x38

Para actualizar la librería habrá que descargar la [nueva versión de x38](https://github.com/UDA-EJIE/udaLib/releases/tag/v5.0.4) y seguir los siguientes pasos:

* Actualizar fichero ```xxxEar\pom.xml```
```xml
<properties>
	<com.ejie.x38.version>5.0.4-RELEASE</com.ejie.x38.version>
</properties>
```

#### Aplicación

En esta versión, hay varios cambios a llevar a cabo:

- Sustituir la clase **com.ejie.x38.util.UdaMultipartResolver** del bean `multipartResolver` que está en ```xxxAppWar\WebContent\WEB-INF\spring\mvc-config.xml``` por **org.hdiv.web.multipart.HdivCommonsMultipartResolver**.

- Por sugerencia de [esta norma de Hdiv](https://hdivsecurity.com/docs/features/static/default_html_escape_invalid.html), hay que activar el escapamiento por defecto de HTML. Para ello, se deben de incluir las siguientes líneas en el fichero de configuración de Spring ```xxxAppWar\WebContent\WEB-INF\web.xml```:

    ```xml
    <context-param>
		<param-name>defaultHtmlEscape</param-name>
		<param-value>true</param-value>
	</context-param>
    ```

- También hay que incluir estas propiedades en el archivo properties de la aplicación que está ubicado en ```xxxConfig\xxx.properties```:

    ```properties
    isEjie=true
    
    #Cookie
    cookie.rootPath=true
    cookie.secure=false
    ```
    
    Los valores de las propiedades arriba expuestos suelen ser los más comunes, pero es importante ajustarlos al caso de uso de cada aplicación:
    
    - **isEjie**: indica si la aplicación es para un entorno de EJIE. La inmensa mayoría de veces este campo tendrá un valor `true`.
    - **cookie.rootPath**: permite definir `/` como el path de la cookie de idioma. Hasta ahora, ese ha sido el valor usado y por el momento, `true` se considerará el valor habitual, aunque para todos aquellos casos en los que se quiera que el path de la cookie solo sirva para el contexto de la aplicación, será necesario definir el valor de la propiedad a `false`.
    - **cookie.secure**: define si la cookie solo será enviada bajo conexiones seguras. Para entornos locales e intranet el valor común suele ser `false` y `true` para aplicaciones expuestas en internet.

- Es necesario eliminar la definición del bean **localeResolver** (genera la cookie del idioma) en el fichero ```xxxAppWar\WebContent\WEB-INF\spring\mvc-config.xml``` y crearla de nuevo en una clase llamada `MvcConfig` en ```xxxAppWar\src\com\ejie\config``` con el siguiente código:

    ```java
    package com.ejie.xxx.config;
    
    import org.springframework.context.annotation.Bean;
    import org.springframework.context.annotation.Configuration;
    import org.springframework.web.context.WebApplicationContext;
    import org.springframework.web.servlet.i18n.CookieLocaleResolver;
    
    import com.ejie.x38.util.StaticsContainer;
    
    @Configuration
    public class MvcConfig {
    
    	/** 
		 * Gestiona la locale (idioma) mediante una cookie.
		 * 
		 * @param webApplicationContext Contexto de la aplicación Web.
		 * @return La cookie de idioma.
		 */
		@Bean
		public CookieLocaleResolver localeResolver(WebApplicationContext webApplicationContext) {
			final CookieLocaleResolver cookieLocaleResolver = new CookieLocaleResolver();
			cookieLocaleResolver.setCookieName("language");
			cookieLocaleResolver.setCookieHttpOnly(false);
			cookieLocaleResolver.setCookieSecure(StaticsContainer.isCookieSecure());
			cookieLocaleResolver.setCookiePath(
					(StaticsContainer.isCookiePathRoot() ? "/" : webApplicationContext.getServletContext().getContextPath())
							+ "; SameSite=Lax;");
			return cookieLocaleResolver;
		}
    
    }
    ```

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
Además se deberán actualizar las dependencias de Hdiv.

* Eliminar en el fichero ```xxxEar\pom.xml```
```xml
<properties>
	<hdivsecurity.version>2.4.1</hdivsecurity.version>
</properties>
<dependencies>
	<dependency>
		<groupId>com.hdivsecurity</groupId>
		<artifactId>hdiv-for-services</artifactId>
		<version>${hdivsecurity.version}</version>
		<exclusions>
			<exclusion>
				<groupId>com.github.fge</groupId>
				<artifactId>btf</artifactId>
			</exclusion>
			<exclusion>
				<groupId>com.github.fge</groupId>
				<artifactId>jackson-coreutils</artifactId>
			</exclusion>
			<exclusion>
				<groupId>com.fasterxml.jackson.module</groupId>
				<artifactId>jackson-module-jsonSchema</artifactId>
			</exclusion>
			<exclusion>
				<groupId>net.jcip</groupId>
				<artifactId>jcip-annotations</artifactId>
			</exclusion>
			<exclusion>
				<groupId>com.edropple.jregex</groupId>
				<artifactId>jregex</artifactId>
			</exclusion>
			<exclusion>
				<groupId>com.github.fge</groupId>
				<artifactId>json-patch</artifactId>
			</exclusion>
			<exclusion>
				<groupId>com.github.jsqlparser</groupId>
				<artifactId>jsqlparser</artifactId>
			</exclusion>
			<exclusion>
				<groupId>javax.annotation</groupId>
				<artifactId>jsr250-api</artifactId>
			</exclusion>
			<exclusion>
				<groupId>net.sourceforge.streamsupport</groupId>
				<artifactId>streamsupport</artifactId>
			</exclusion>
			<exclusion>
				<groupId>stax</groupId>
				<artifactId>stax-api</artifactId>
			</exclusion>
			<exclusion>
				<groupId>javax.activation</groupId>
				<artifactId>activation</artifactId>
			</exclusion>
			<exclusion>
				<groupId>org.freemarker</groupId>
				<artifactId>freemarker</artifactId>
			</exclusion>
		</exclusions>
	</dependency>
</dependencies>
```

* Insertar las nuevas dependencias de Hdiv:
```xml
<properties>
	<hdivsecurity.version>2.6.6</hdivsecurity.version>
	<org.hdiv.version>2.8.27</org.hdiv.version>
	<org.hdiv.ee.version>3.5.2</org.hdiv.ee.version>
</properties>

<dependencies>
	<dependency>
		<groupId>com.hdivsecurity</groupId>
		<artifactId>hdiv-for-services-hateoas0</artifactId>
		<version>${hdivsecurity.version}</version>
		<exclusions>
			<exclusion>
			  <groupId>org.springframework</groupId>
			  <artifactId>spring-webmvc</artifactId>
			</exclusion>
			<exclusion>
			  <groupId>org.springframework</groupId>
			  <artifactId>spring-aop</artifactId>
			</exclusion>
			<exclusion>
			  <groupId>org.springframework</groupId>
			  <artifactId>spring-beans</artifactId>
			</exclusion>
			<exclusion>
			  <groupId>org.springframework</groupId>
			  <artifactId>spring-context</artifactId>
			</exclusion>
			<exclusion>
			  <groupId>org.springframework</groupId>
			  <artifactId>spring-core</artifactId>
			</exclusion>
			<exclusion>
			  <groupId>org.springframework</groupId>
			  <artifactId>spring-expression</artifactId>
			</exclusion>
			<exclusion>
			  <groupId>org.springframework</groupId>
			  <artifactId>spring-web</artifactId>
			</exclusion>
			<exclusion>
			  <groupId>commons-logging</groupId>
			  <artifactId>commons-logging</artifactId>
			</exclusion>
			<exclusion>
			  <groupId>com.edropple.jregex</groupId>
			  <artifactId>jregex</artifactId>
			</exclusion>
			<exclusion>
			  <groupId>org.springframework</groupId>
			  <artifactId>spring-jdbc</artifactId>
			</exclusion>
			<exclusion>
			  <groupId>com.fasterxml.jackson.module</groupId>
			  <artifactId>jackson-module-jsonSchema</artifactId>
			</exclusion>
			<exclusion>
			  <groupId>javax.annotation</groupId>
			  <artifactId>jsr250-api</artifactId>				
			</exclusion>
			<exclusion>
			  <groupId>javax.activation</groupId>
			  <artifactId>activation</artifactId>
			</exclusion>
			<exclusion>
			  <groupId>net.jcip</groupId>
			  <artifactId>jcip-annotations</artifactId>
			</exclusion>
			<exclusion>
			  <groupId>commons-io</groupId>
			  <artifactId>commons-io</artifactId>
			</exclusion>
			<exclusion>
			  <groupId>com.fasterxml.jackson.core</groupId>
			  <artifactId>jackson-annotations</artifactId>
			</exclusion>
			<exclusion>
			  <groupId>org.slf4j</groupId>
			  <artifactId>slf4j-api</artifactId>
			</exclusion>
			<exclusion>
			  <groupId>org.springframework</groupId>
			  <artifactId>spring-tx</artifactId>
			</exclusion>
			<exclusion>
			  <groupId>javax.validation</groupId>
			  <artifactId>validation-api</artifactId>
			</exclusion>
			<exclusion>
			  <groupId>com.fasterxml.jackson.core</groupId>
			  <artifactId>jackson-core</artifactId>
			</exclusion>
			<exclusion>
			  <groupId>com.google.code.findbugs</groupId>
			  <artifactId>jsr305</artifactId>
			</exclusion>
			<exclusion>
			  <groupId>net.sourceforge.streamsupport</groupId>
			  <artifactId>streamsupport</artifactId>
			</exclusion>
		</exclusions>
	</dependency>
	<dependency>
	  <groupId>org.hdiv</groupId>
	  <artifactId>hdiv-config</artifactId>
	  <version>${org.hdiv.ee.version}</version>
	</dependency>
	<dependency>
	  <groupId>org.hdiv</groupId>
	  <artifactId>hdiv-core</artifactId>
	  <version>${org.hdiv.ee.version}</version>
	</dependency>
	<dependency>
	  <groupId>org.hdiv</groupId>
	  <artifactId>hdiv-services</artifactId>
	  <version>${org.hdiv.ee.version}</version>
	</dependency>
	<dependency>
	  <groupId>org.hdiv.ee</groupId>
	  <artifactId>hdiv-ee-discovery-core</artifactId>
	  <version>${org.hdiv.version}</version>
	</dependency>
	<dependency>
	  <groupId>org.hdiv.ee</groupId>
	  <artifactId>hdiv-ee-commons</artifactId>
	  <version>${org.hdiv.version}</version>
	</dependency>
	<dependency>
	  <groupId>org.hdiv.ee</groupId>
	  <artifactId>hdiv-ee-config</artifactId>
	  <version>${org.hdiv.version}</version>
	</dependency>	
	<dependency>
	  <groupId>org.hdiv.ee</groupId>
	  <artifactId>hdiv-ee-spring-mvc</artifactId>
	  <version>${org.hdiv.version}</version>
	</dependency>
	<dependency>
		<groupId>javassist</groupId>
		<artifactId>javassist</artifactId>
		<version>3.6.0.GA</version>
	</dependency>
	<dependency>
		<groupId>commons-dbcp</groupId>
		<artifactId>commons-dbcp</artifactId>
		<version>1.2.2</version>
	</dependency>

</dependencies>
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