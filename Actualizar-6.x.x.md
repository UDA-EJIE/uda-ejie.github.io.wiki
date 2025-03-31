En esta sección iremos indicando como mantenerse actualizado con las últimas versiones disponibles de los componentes de <img src='https://uda-ejie.github.io/images/imgwikis/uda-mini-micro2.png' alt='UDA' />, es decir, cuando ya se dispone de una aplicación generada y se desea incorporar las últimas actualizaciones.

**Para el proceso de actualización se da por hecho lo siguiente**:
* La actualización se realiza sobre una aplicación con la versión previa dentro de la misma _mayor version_ 6.x.x.
* Los ficheros originales de RUP no han sido modificados.

Si lo que buscas es información sobre cómo mantener tu entorno de desarrollo actualizado, debes consultar la sección [Instalar](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Instalar) o por el contrario, si lo que quieres es actualizar una aplicación con UDA 4.x.x o 5.x.x, debes de consultar la wiki [Actualizar 4.x.x](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Actualizar-4.x.x) o [Actualizar 5.x.x](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Actualizar-5.x.x) respectivamente.

**IMPORTANTE:** 
* existe la posibilidad de que el validador de JavaScript de Eclipse IDE, arroje falsos positivos con operadores de ES2020 cuando analice la carpeta de estáticos de UDA, a fin de evitar este inconveniente, hay que suspender los validadores de JavaScript sobre la carpeta problemática:
    * Para ello, se debe acceder a las propiedades del proyecto de estáticos, después entrar a la sección de validación y una vez situados en la fila que hace referencia a las validaciones de JavaScript, pulsar sobre el botón que hay en la columna de ajustes (tercera columna) y se abrirá una nueva ventana.
    * En la ventana recién abierta, hay que pulsar sobre el botón que permite crear una regla de exclusión grupal, después seleccionar el grupo creado y a continuación, pulsar sobre el botón de añadir regla, esto abrirá otra ventana donde se deberá seleccionar la segunda opción ("Folder or file name") e incluir la ruta `WebContent/rup`.
    * Una vez hecho esto, solo habría que pulsar sobre aceptar o aplicar en todas las ventanas que se hayan ido abriendo durante el proceso y finalmente, forzar la ejecución de los validadores, haciendo desaparecer los falsos positivos.

### v6.2.0 (31-marzo-2025)

Para actualizar una aplicación UDA a la versión v6.2.0 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup](https://github.com/UDA-EJIE/udaRUP/releases/download/v6.2.0/rup-v6.2.0.zip).

#### Generador de código

Para generar código correspondiente a la versión v6.2.0 de UDA, es necesario hacerlo mediante el [plugin de generación de código](https://github.com/UDA-EJIE/udaPlugin/releases/download/v6.2.0/udaPlugin_6.2.0.zip) que corresponde a la versión.

#### Actualizar la versión de x38

Será necesario descargar la [nueva versión de x38](https://github.com/UDA-EJIE/udaLib/releases/tag/v6.2.0):

* Actualizar fichero ```xxxEar\pom.xml```
```xml
<properties>
	<com.ejie.x38.version>6.2.0-RELEASE</com.ejie.x38.version>
</properties>
```

#### Aplicación

##### Cambios en la pantalla de error

Por motivos de seguridad, por defecto la aplicación no mostrará información sensible en la pantalla de error. En caso de necesitar activar la muestra de mensajes de error y trazas de la pila, se debe usar la siguiente propiedad:

* Actualizar fichero ```xxxConfig\xxx.properties```
```properties
# Show detailed errors on failure
error.detailed=true
```

Además, es recomendable editar la JSP ```xxxAppWar\WebContent\WEB-INF\views\error.jsp``` para añadirle este bloque de código con el objetivo de que únicamente muestre el aviso de limitación de traza en los momentos en los que sea necesario:

```jsp
<c:if test="${param.query_string_limit}">
	<p>
		<spring:message code="error.note" />
	</p>
</c:if>
```

**NOTA: por seguridad, se recomienda encarecidamente mantener desactivada la propiedad en los entornos productivos.**

##### Cambios en la validación de campos de tipo numérico

Con la finalidad de evitar problemas a la hora de validar campos numéricos, únicamente se permitirá hacerlo a través de campos de tipo texto. Ha sido necesario tomar esta decisión porque los navegadores no ofrecen de forma fiable un formato acorde al idioma en uso ni tampoco JavaScipt lo permite.

##### Reemplazar método deprecado getParameterSession de la clase XlnetCore

* La lógica de este método estaba duplicada. Usar *getN38ItemSesion* en su lugar
```java
XlnetCore.getN38ItemSesion(N38API n38api, String parametro);
```

##### Reemplazar método deprecado escapeId de rup_utils

* Sustituir por el método *escapeSelector* de jQuery
```javascript
$.escapeSelector('escape.me');
```

##### Reemplazar método deprecado flattenJSON de rup_utils

La función *flattenJSON* ha sido deprecada en favor de *flattenObject*. El cambio ha sido realizado para utilizar el módulo [flat](https://github.com/hughsk/flat), aumentando las posibilidades de procesado y fiabilidad respecto a la función deprecada. Además, el nombre de la función era incorrecto porque no generaba JSON, sino un objeto de JavaScript.

* Sustituir por el método *flattenObject*
```javascript
$.fn.flattenObject(originalObj, options);
```

También se ha creado un nuevo método llamado *unflattenObject* para complementar a *flattenObject* realizando la lógica inversa.

##### Reemplazar método deprecado queryStringToJson de rup_utils

La función *queryStringToJson* ha sido deprecada en favor de *queryStringToObject*. El cambio ha sido realizado porque la función deprecada no era capaz de generar objetos correctamente cuando había más de un nivel de anidamiento. La nueva función mejora la fiabilidad y utiliza el módulo [query-string](https://github.com/sindresorhus/query-string). Además, el nombre de la función era incorrecto porque no generaba JSON, sino un objeto de JavaScript.

El nuevo método no contempla el uso de un separador personalizado mediante la propiedad ```serializerSplitter``` puesto que los query string siempre separan los parámetros con el caracter "&". Además, también ha desaparecido la propiedad ```allowAllCharacters``` porque el método *queryStringToObject* escapa todos los caracteres necesarios, por lo tanto, siempre serán permitidos todos los caracteres que un query string acepte.

Finalmente, el nuevo método llama internamente al módulo [query-string](https://github.com/sindresorhus/query-string) y admite las siguientes [configuraciones](https://github.com/sindresorhus/query-string?tab=readme-ov-file#options).

* Sustituir por el método *queryStringToObject* de rup_utils
```javascript
$.rup_utils.queryStringToObject(row, queryStringToObjectOptions);
```

##### Reemplazar método deprecado editFormSerialize de rup_utils

La función *formDataToQueryString* sustituye a *editFormSerialize* y ofrece el mismo resultado, aunque como mejora respecto a su predecesora, escapa los caracteres especiales.

También permite simplificar el mantenimiento de la función además de ofrecer todas las configuraciones del módulo [query-string](https://github.com/sindresorhus/query-string?tab=readme-ov-file#stringifyobject-options).

* Sustituir por el método *formDataToQueryString* de rup_utils
```javascript
$.rup_utils.formDataToQueryString(idForm, formDataToQueryStringOptions);
```

##### Solventar gestión de header y footer en portal

Si la aplicación está portalizada, tal cuál estaba programada la acción tras detectar la portalización, provocaba tanto la eliminación de la cabecera y pie del portal como de la aplicación, cuando lo único que debería hacer es eliminar los correspondientes a la aplicación. Para que la nueva gestión de UDA funcione correctamente, es necesario incluir dos nuevos atributos personalizados y usarlos como selectores en la selección de los elementos a eliminar:

* Incluir en el elemento *header* de ```xxxAppWar\WebContent\WEB-INF\layouts\header.jsp``` y el elemento *footer* de ```xxxAppWar\WebContent\WEB-INF\layouts\footer.jsp``` el atributo personalizado `data-belongs-to-portal="false"`
```jsp
<header data-belongs-to-portal="false">
```

```jsp
<footer data-belongs-to-portal="false">
```

* Incluir en los selectores de eliminación de ```xxxStatics\WebContent\xxx\scripts\xxxApp\_layoutLoader.js``` el atributo personalizado `data-belongs-to-portal="false"`
```javascript
// Evitar CABECERA y PIE en PORTAL
if (jQuery.rup_utils.aplicatioInPortal()) {
	jQuery("header[data-belongs-to-portal='false']").remove();
	jQuery("footer[data-belongs-to-portal='false']").remove();
}
```

### v6.1.1 (07-enero-2025)

Para actualizar una aplicación UDA a la versión v6.1.1 se deben realizar las siguientes modificaciones.

#### Generador de código

Para generar código correspondiente a la versión v6.1.1 de UDA, es necesario hacerlo mediante el [plugin de generación de código](https://github.com/UDA-EJIE/udaPlugin/releases/download/v6.1.1/udaPlugin_6.1.1.zip) que corresponde a la versión.

#### Aplicación

##### Migrar configuración de Jackson de XML a Java

De cara a evitar problemas con los despliegues en los entornos WLS 14 con JDK 11 de EJIE, se debe migrar la configuración a Java. Este cambio también permitirá depurar la configuración en caso necesario.

* Eliminar el fichero de configuración de Jackson ```xxxAppWar\WebContent\WEB-INF\spring\jackson-config.xml```

* Eliminar la importación del XML de configuración de Jackson en el fichero ```xxxAppWar\WebContent\WEB-INF\spring\app-config.xml```
```xml
<import resource="jackson-config.xml" />
```

* Ajustar la ruta de component-scan en el fichero ```xxxAppWar\WebContent\WEB-INF\spring\mvc-config.xml```
```xml
<!-- Crea un bean por cada clase anotada con @Component en el paquete 'com.ejie.xxx' -->
<context:component-scan base-package="com.ejie.xxx" />
```

* Crear el archivo de configuración ```JacksonConfig.java``` en la ruta ```xxxAppWar\src\com\ejie\xxx\config\```
```java
package com.ejie.xxx.config;

import java.util.ArrayList;
import java.util.Arrays;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.MediaType;
import org.springframework.http.converter.HttpMessageConverter;
import org.springframework.web.method.support.HandlerMethodArgumentResolver;
import org.springframework.web.servlet.config.annotation.EnableWebMvc;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

import com.ejie.x38.control.method.annotation.RequestJsonBodyMethodArgumentResolver;
import com.ejie.x38.serialization.CustomSerializer;
import com.ejie.x38.serialization.UdaMappingJackson2HttpMessageConverter;
import com.ejie.x38.serialization.UdaModule;
import com.fasterxml.jackson.annotation.JsonInclude;
import com.fasterxml.jackson.databind.DeserializationFeature;
import com.fasterxml.jackson.databind.JsonSerializer;
import com.fasterxml.jackson.databind.SerializationFeature;

/**
 * Configuración de Jackson.
 */
@ComponentScan("com.ejie.xxx")
@Configuration
@EnableWebMvc
public class JacksonConfig implements WebMvcConfigurer {

	/**
	 * Serializador utilizado por UDA para serializar unicamente las entidades
	 * deseadas.
	 * 
	 * @return Devuelve el serializador.
	 */
	@Bean
	public CustomSerializer customSerializer() {
		return new CustomSerializer();
	}

	/**
	 * HttpMessageConverter de UDA.
	 * 
	 * @return Devuelve el HttpMessageConverter.
	 */
	@Bean
	public UdaMappingJackson2HttpMessageConverter udaMappingJackson2HttpMessageConverter() {
		UdaMappingJackson2HttpMessageConverter httpMessageConverter = new UdaMappingJackson2HttpMessageConverter();

		List<MediaType> supportedMediaTypes = new ArrayList<>(httpMessageConverter.getSupportedMediaTypes());
		supportedMediaTypes.add(MediaType.valueOf(MediaType.TEXT_PLAIN_VALUE));
		supportedMediaTypes.add(MediaType.valueOf(MediaType.APPLICATION_JSON_VALUE));

		httpMessageConverter.setSupportedMediaTypes(supportedMediaTypes);
		httpMessageConverter.setUdaModule(udaModule());

		return httpMessageConverter;
	}

	/**
	 * Modulo de UDA para Jackson.
	 * 
	 * @return Devuelve el módulo.
	 */
	@Bean
	public UdaModule udaModule() {
		UdaModule udaModule = new UdaModule();

		Map<Class<? extends Object>, JsonSerializer<Object>> serializers = new HashMap<Class<? extends Object>, JsonSerializer<Object>>();
		
		udaModule.setSerializers(serializers);
		udaModule.setSerializationFeature(serializationFeature());
		udaModule.setDeserializationFeature(deserializationFeature());

		return udaModule;
	}

	@Override
	public void configureMessageConverters(List<HttpMessageConverter<?>> converters) {
		converters.add(udaMappingJackson2HttpMessageConverter());
	}

	@Override
	public void addArgumentResolvers(List<HandlerMethodArgumentResolver> argumentResolvers) {
		argumentResolvers.add(new RequestJsonBodyMethodArgumentResolver());
	}

	/**
	 * Inclusiones de serializacion.
	 * 
	 * @return Inclusiones a usar.
	 */
	private List<JsonInclude.Include> serializationInclusions() {
		return Arrays.asList(JsonInclude.Include.NON_NULL);
	}

	/**
	 * Features de configuracion de la serialización.
	 * 
	 * @return Features de configuración.
	 */
	private Map<SerializationFeature, Boolean> serializationFeature() {
		return new HashMap<SerializationFeature, Boolean>() {
			{
				put(SerializationFeature.ORDER_MAP_ENTRIES_BY_KEYS, true);
			}
		};
	}

	/**
	 * Features de configuracion de la deserializacion.
	 * 
	 * @return Features de configuración.
	 */
	private Map<DeserializationFeature, Boolean> deserializationFeature() {
		return new HashMap<DeserializationFeature, Boolean>() {
			{
				put(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
			}
		};
	}

}
```

### v6.1.0 (25-noviembre-2024)

Para actualizar una aplicación UDA a la versión v6.1.0 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup](https://github.com/UDA-EJIE/udaRUP/releases/download/v6.1.0/rup-v6.1.0.zip).

#### Generador de código

Para generar código correspondiente a la versión v6.1.0 de UDA, es necesario hacerlo mediante el [plugin de generación de código](https://github.com/UDA-EJIE/udaPlugin/releases/download/v6.1.0/udaPlugin_6.1.0.zip) que corresponde a la versión.

#### Actualizar la versión de x38

Será necesario descargar la [nueva versión de x38](https://github.com/UDA-EJIE/udaLib/releases/tag/v6.1.0):

* Actualizar fichero ```xxxEar\pom.xml```
```xml
<properties>
	<com.ejie.x38.version>6.1.0-RELEASE</com.ejie.x38.version>
</properties>
```

#### Aplicación

##### Actualizar facet Dynamic Web Module

La diferencia entre ```Dynamic Web Module``` **2.x** y **3.1** es significativa en términos de características, funcionalidades y facilidad de uso en el desarrollo de aplicaciones web Java. Estas mejoras responden a la evolución de las especificaciones de Java EE, con la versión **3.0** introduciendo varios cambios importantes que hacen el desarrollo de aplicaciones web más ágil y menos dependiente de configuraciones XML. La versión **3.1** se centra en la funcionalidad y eficiencia de las aplicaciones web.

* Actualizar ficheros ```xxxAppWar\.settings\org.eclipse.wst.common.project.facet.core.xml``` y ```xxxStatics\.settings\org.eclipse.wst.common.project.facet.core.xml```
```xml
<installed facet="jst.web" version="3.1"/>
```

##### Actualizar las versiones de Spring y Spring Security

* Actualizar fichero ```xxxEar\pom.xml```
```xml
<properties>
	<org.springframework.version>5.3.39</org.springframework.version>
	<org.springframework.security.version>5.8.15</org.springframework.security.version>
</properties>
```

##### Corregir funcionamiento de exportación a ODS en la tabla

Cuando la aplicación se despliega en WebLogic 12 o 14, pueden ocurrir errores a la hora de exportar datos de la tabla a un archivo ODS. Para solucionarlo, es necesario incluir en el classpath del servidor las librerías **xalan** y **xercesImpl**.

Para ello, se debe incluir la siguiente asignación en el script de arranque ```startWebLogic``` presente en el dominio (las rutas son un mero ejemplo):
* Windows:
```cmd
@REM ######### export values (PRE_CLASSPATH) #########
set EXT_PRE_CLASSPATH=C:\aplic\n38\lib\xalan\xalan-j_2_7_2\xalan.jar;C:\aplic\n38\lib\xalan\xalan-j_2_7_2\xercesImpl.jar
```
* Linux:
```sh
# ######### export values (PRE_CLASSPATH) #########
EXT_PRE_CLASSPATH="/aplic/n38/lib/xalan/xalan-j_2_7_2/xalan.jar;/aplic/n38/lib/xalan/xalan-j_2_7_2/xercesImpl.jar"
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

##### Incluir propiedad en la inicialización de las migas de pan

Si la aplicación fue generada a partir del asistente de generación de código en la versión 6.0.0, es necesario añadir en la configuración de las migas de pan, concretamente en `_layoutLoader.js`, la propiedad ```i18nId``` con el valor que haga referencia al código de la aplicación y nombre del WAR, por ejemplo:

```js
//rastro de migas
$("#xxxAppWar_migas").rup_breadCrumb({
	breadCrumb: {},
	i18nId: "xxxApp_migas"
});
```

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