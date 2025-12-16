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

### v6.4.0 (16-diciembre-2025)

Para actualizar una aplicación UDA a la versión v6.4.0 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup](https://github.com/UDA-EJIE/udaRUP/releases/download/v6.4.0/rup-v6.4.0.zip).

#### Generador de código

Para generar código correspondiente a la versión v6.4.0 de UDA, es necesario hacerlo mediante el [plugin de generación de código](https://github.com/UDA-EJIE/udaPlugin/releases/download/v6.4.0/udaPlugin_6.4.0.zip) que corresponde a la versión.

#### Actualizar la versión de x38

Será necesario descargar la [nueva versión de x38](https://github.com/UDA-EJIE/udaLib/releases/tag/v6.4.0):

* Actualizar fichero ```xxxEar\pom.xml```
```xml
<properties>
	<com.ejie.x38.version>6.4.0-RELEASE</com.ejie.x38.version>
</properties>
```

#### Aplicación

##### Eliminar escaneo de componentes en la configuración de Jackson

Se requiere la eliminación de la anotación `@ComponentScan` porque causa duplicación de beans sin proxy, impidiendo que funcionen las transacciones y aspectos AOP. La anotación no es necesaria ya que el escaneo se realiza en `MvcConfig.java`.

* Eliminar la anotación y su importación del archivo de configuración ```xxxAppWar\src\com\ejie\x21a\config\JacksonConfig.java```:
```java
import org.springframework.context.annotation.ComponentScan;

@ComponentScan("com.ejie.x21a")
```

##### Configurar el uso de la cookie n38Idioma de XLNetS

Se ha añadido la propiedad `xlnetsCookie` para permitir activar y desactivar el soporte de la cookie `n38Idioma` de XLNetS, similar a como funciona `portalCookie`. Si `xlnetsCookie` es *null*, la detección desde XLNetS se desactiva.

Este cambio proporciona mayor flexibilidad permitiendo a cada aplicación decidir si quiere o no aplicar el idioma del usuario que tenga configurado en XLNetS.

A continuación, se muestra un ejemplo completo de configuración del bean `mvcInterceptor` en el archivo `xxxAppWar\src\com\ejie\x21a\config\MvcConfig.java`:

```java
@Bean
public MvcInterceptor mvcInterceptor() {
	MvcInterceptor mvcInterceptor = new MvcInterceptor(webApplicationContext);
	mvcInterceptor.setParamName("locale");
	mvcInterceptor.setDefaultLanguage("es");
	mvcInterceptor.setDefaultLayout("horizontal");
	mvcInterceptor.setAvailableLangs("es,eu,en,fr");
	// Activar soporte para cookie del portal r01euskadiCookie (prioridad máxima)
	mvcInterceptor.setPortalCookie("r01euskadiCookie");
	// Activar soporte para cookie n38Idioma de XLNetS
	mvcInterceptor.setXlnetsCookie("n38Idioma");
	return mvcInterceptor;
}
```

Cabe destacar que en esta versión, también se ha corregido el orden de prioridades en la resolución de *locale* para que la preferencia del usuario establecida mediante parámetro, persista en sesión y prevalezca sobre la cookie `n38Idioma` de XLNetS en navegaciones subsecuentes. Este es el orden de prioridades actual:
1. Cookie del portal (prioridad máxima)
2. Parámetro de petición (elección explícita del usuario)
3. Idioma en sesión (preferencia establecida previamente)
4. Cookie `n38Idioma` de XLNetS (solo como valor inicial)
5. Idioma por defecto

##### Corregir el enlace a inicio en la página de error

En caso de contener el valor `${pageContext.request.contextPath}/` en el *spring:url* de la JSP ```xxxAppWar\WebContent\WEB-INF\views\error.jsp```, se debe sustituir por `/`. Un ejemplo de cómo quedaría la JSP:
```jsp
<%@include file="/WEB-INF/includeTemplate.inc"%>

<h2 style="float:none;">ERROR</h2> <br>
<spring:url value="/" var="urlError" htmlEscape="true"/>
<a href="${urlError}"><spring:message code="error.volver" /></a>

<h3>Name: </h3>${(empty param)? exception_name : param.exception_name}<br>
<h3>Message: </h3>${(empty param)? exception_message : param.exception_message}<br>
<h3>Trace: </h3>${(empty param)? exception_trace : param.exception_trace}<br>

<c:if test="${param.query_string_limit}">
	<p><spring:message code="error.note"/></p>
</c:if>
```

##### Deprecar la propiedad `displayRegex` de la botonera de la tabla

La propiedad únicamente admite regex, pero en algunos casos admitir una función es de gran utilidad porque permite gestionar el estado de los botones en base a un criterio personalizado, en vez de única y exclusivamente mediante la selección de filas.

Para satisfacer esta necesidad, se ha creado una nueva propiedad con un nombre más genérico, llamada `display` y que admite ambas casuísticas.

Como ya no es necesario disponer de `displayRegex`, ha sido deprecada y si se utiliza se mostrarán advertencias por consola. Para evitar estas advertencias y futuros problemas por su uso, se recomienda sustituirla por `display`:
```js
// Con expresión regular
display: /^[1-9][0-9]*$/  // Se muestra siempre que sea un numero mayor a 0
 
// Con función
display: function(ctx) {
	return ctx.multiselection.numSelected === 1;
}
```

Puede encontrarse más información sobre la propiedad `display` en la documentación del propio componente [rup.table.buttons](https://github.com/UDA-EJIE/udaRUP/blob/master/doc/guides/rup.table.buttons.md).

##### Corregido el uso de la propiedad `editable` en *editForm*

En esta versión se ha corregido el comportamiento de los campos marcados como no editables en la edición en formulario de la tabla.

Como novedad y para mantener la coherencia con la edición en línea, la propiedad editable solo tendrá efecto cuando se trate de una edición, para el resto de casos (añadir y clonar), será obviado.

##### Corregir el nombre de botones de reportes de UDA

Con el fin de alinear las nomenclaturas de todos los botones, se ha eliminado el sufijo *Button* de los botones de reportes de forma que únicamente indiquen el tipo.

Estos eran los tipos de los botones de reportes:

* copyButton
* excelButton
* pdfButton
* odsButton
* csvButton

Ahora, en cambio:

* copy
* excel
* pdf
* ods
* csv

### v6.3.0 (15-octubre-2025)

Para actualizar una aplicación UDA a la versión v6.3.0 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup](https://github.com/UDA-EJIE/udaRUP/releases/download/v6.3.0/rup-v6.3.0.zip).

#### Generador de código

Para generar código correspondiente a la versión v6.3.0 de UDA, es necesario hacerlo mediante el [plugin de generación de código](https://github.com/UDA-EJIE/udaPlugin/releases/download/v6.3.0/udaPlugin_6.3.0.zip) que corresponde a la versión.

#### Actualizar la versión de x38

Será necesario descargar la [nueva versión de x38](https://github.com/UDA-EJIE/udaLib/releases/tag/v6.3.0):

* Actualizar fichero ```xxxEar\pom.xml```
```xml
<properties>
	<com.ejie.x38.version>6.3.0-RELEASE</com.ejie.x38.version>
</properties>
```

#### Aplicación

##### Actualizar la versión de Spring Security

* Modificar el fichero ```xxxEar\pom.xml```:
```xml
<properties>
	<org.springframework.security.version>5.8.16</org.springframework.security.version>
</properties>
```

##### Eliminar propiedad index del colModel

No tenía sentido mantener esta propiedad teniendo la propiedad *name*, por lo tanto, debe de eliminarse de las propiedades del colModel.

##### Cambio en el nombre del evento tableFilterSearch

Al incluirse un nuevo evento llamado *tableFilterBeforeSearch* que se lanza antes de realizar el filtrado en la tabla, el nombre *tableFilterSearch* no era totalmente indicativo de que se lanzase después del filtrado, por eso ahora ha pasado a llamarse *tableFilterAfterSearch*.

##### Incluir atributo data-name en todos los rup_tree

Es necesario para que el método getRupValue del componente funcione correctamente.

##### Cambios en mvcInterceptor para la eliminación de la cookie de idioma de UDA

Para evitar problemas cuando la propiedad *HttpOnly* de la cookie *language* de UDA tenga un valor verdadero, se ha dejado de usar la cookie en favor de un control del idioma a través de la sesión.

Esta cambio permitirá que las aplicaciones no dependan de la cookie de idioma de UDA para funcionar correctamente, provocando así que las aplicaciones también funcionen en navegadores que bloquean las cookies.

Los cambios a realizar son sencillos y aunque es posible mantener la configuración en XML, es recomendable migrar a la configuración en Java:

* Eliminar la declaración del bean mvcInterceptor y su inclusión en la lista de interceptores del archivo ```xxxAppWar\WebContent\WEB-INF\spring\mvc-config.xml```:
```xml
<!-- Gestiona las propiedades del WAR: idioma (cuando se envía el parametro 'locale' en la request '/?locale=en'), layout, idioma disponible... -->
<bean id="mvcInterceptor" class="com.ejie.x38.control.MvcInterceptor" >
	<!-- <property name="paramName" value="locale" /> -->
	<property name="defaultLanguage" value="es" />
	<property name="defaultLayout" value="horizontal" />
	<property name="availableLangs" value="es,eu,en,fr" />
	<!-- <property name="portalCookie" value="r01euskadiCookie" /> -->
 </bean>

<!-- Declaración del interceptor (Gestión idomática) -->
<mvc:interceptors>
	 <ref bean="mvcInterceptor"/>
</mvc:interceptors>
```

* Modificar el archivo ```xxxAppWar\src\com\ejie\x21a\config\MvcConfig.java``` para que incluya las configuraciones anteriormente eliminadas. Además, también se incluirá un nuevo bean que se encargará de detectar el cambio de idioma mediante la inclusión del parámetro *locale* en la URL:
```java
private WebApplicationContext webApplicationContext;

// Constructor con inyección de dependencias.
public MvcConfig(WebApplicationContext webApplicationContext) {
	this.webApplicationContext = webApplicationContext;
}

/**
 * Gestiona las propiedades del WAR: idioma (cuando se envía el parametro
 * 'locale' en la request '/?locale=en'), layout, idioma disponible...
 * 
 * @return MvcInterceptor
 */
@Bean
public MvcInterceptor mvcInterceptor() {
	MvcInterceptor mvcInterceptor = new MvcInterceptor(webApplicationContext);
	mvcInterceptor.setParamName("locale");
	mvcInterceptor.setDefaultLanguage("es");
	mvcInterceptor.setDefaultLayout("horizontal");
	mvcInterceptor.setAvailableLangs("es,eu,en,fr");
	mvcInterceptor.setPortalCookie("r01euskadiCookie");
	return mvcInterceptor;
}

/**
 * Gestiona la locale (idioma) mediante la sesión.
 * 
 * @return La locale de la sesión.
 */
@Bean
public LocaleResolver localeResolver() {
	SessionLocaleResolver sessionLocaleResolver = new SessionLocaleResolver();
	sessionLocaleResolver.setDefaultLocale(new Locale("es"));
	return sessionLocaleResolver;
}

/**
 * Declaración del interceptor (Gestión idomática)
 * 
 * @return InterceptorRegistry
 */
@Bean
public MappedInterceptor myInterceptor() {
	return new MappedInterceptor(null, mvcInterceptor());
}
```

* Finalmente, eliminar de ```xxxAppWar\WebContent\WEB-INF\layouts\base-includes.jsp``` la siguiente línea:
```jsp
LOCALE_COOKIE_NAME = "${localeResolver.cookieName}",
```

* Y añadir esta otra en su lugar:
```jsp
LANG = "${pageContext.response.locale}",
```

También es necesario eliminar las propiedades ```cookie.rootPath```, ```cookie.secure``` y ```locale.allowInheritance``` del archivo que contiene las propiedades de la aplicación.

##### Actualizar clases de Bootstrap

Al actualizarse a la última versión estable disponible ha supuesto un salto de una versión mayor a otra, hay que realizar más cambios de los habituales para que todo funcione correctamente.

A continuación, se listan todos los cambios a realizar:

* Actualizar clases de márgenes horizontales. Sustituir todas las clases *ml* por *ms* y las *mr* por *me*. Por ejemplo:
```
ml-3 -> ms-3
mr-2 -> me-2
```

* Actualizar clases de posicionamiento de texto. Sustituir todas las clases *text-left* por *text-start* y *text-right* por *text-end*. Por ejemplo:
```
text-left -> text-start
text-right -> text-end
```

* Actualizar clase de fuente en negrita. Sustituir *font-weight-bold* por *fw-bold*. Por ejemplo:
```
font-weight-bold -> fw-bold
```

* Actualizar clases de diseño de formularios. Sustituir *form-inline* por el conjunto de clases *d-flex flex-row align-items-center flex-wrap*, *form-group* por *mb-3* y *form-row* por *row*. Por ejemplo:
```
form-inline -> d-flex flex-row align-items-center flex-wrap
form-group -> mb-3
form-group form-group-sm -> mb-3
form-row -> row
```

* Actualizar clases de relleno horizontales. Sustituir *pl* por *ps* y *pr* por *pe*. Por ejemplo:
```
pl -> ps
pr -> pe
```

* Corregir estilos de las clases de texto. Sustituir *text-xl-left* por *text-xl-start* y *text-sm-right* por *text-sm-end*. Por ejemplo:
```
text-xl-left -> text-xl-start
text-sm-right -> text-sm-end
```

* Corregir uso de clases flotantes. Sustituir *float-left* por *float-start* y *float-right* por *float-end*. Por ejemplo:
```
float-left -> float-start
float-right -> float-end
```

* Corregir uso de clases de botones de tipo bloque. Sustituir *btn-block* por *d-block w-100*. Por ejemplo:
```
btn-block -> d-block w-100
```

* Corregir filas y alineación vertical en la tabla. Incluir las clases *table* y *align-middle* en todos los elementos de tipo *table*. Por ejemplo:
```jsp
<table id="example" class="table table-striped table-bordered align-middle" data-filter-form="#example_filter_form" cellspacing="0" width="100%">
```

* Adaptar atributo personalizado. Con la actualización a Bootstrap 5 el nombre del atributo personalizado *data-toggle* ha cambiado a *data-bs-toggle*. Se puede encontrar más información al respecto en la [documentación del componente dropdown de Bootstrap](https://getbootstrap.com/docs/5.3/components/dropdowns/).

Para más información, consultar toda la información necesaria en la [guía de migración oficial de Bootstrap](https://getbootstrap.com/docs/5.3/migration/).

##### Actualizar iconos

Revisar la [guía de actualización oficial](https://pictogrammers.com/docs/library/mdi/releases/upgrade/) desde la versión *4.9.95*.

Para más información, contrastar los iconos en uso con los disponibles en la [lista de iconos de la librería de iconos Material Design Icons](https://pictogrammers.com/library/mdi/).

##### Actualizar configuración de formEdit

La propiedad `detailForm` hasta ahora contenía un identificador:

```js
formEdit: {
	detailForm: '#example_detail_div'
}
```

Actualmente, motivado por corregir un problema en la definición de las propiedades del `rup_dialog` que usa el formulario de edición, es necesario configurarlo de la siguiente forma:

```js
formEdit: {
	detailForm: {
		id: '#example_detail_div',
		// Ejemplo de definición del ancho del diálogo.
		customDialog: {
			width: 1500
		}
	}
}
```

##### Adapters de jQuery-UI deprecados

Aunque es muy poco probable que a estas alturas se sigan usando, se informa de que han sido deprecados y serán eliminados en la siguiente versión mayor.

##### Declarar correctamente las variables globales de UDA

En muchos casos, en el archivo ```xxxAppWar\WebContent\WEB-INF\layouts\base-includes.jsp``` las variables globales no estarán correctamente declaradas, para ello, añadir `var` al inicio de las declaraciones:
```jsp
<script type="text/javascript">
var	IS_EJIE = '${isEjie}',
	APP_RESOURCES = 'xxx',
	CTX_PATH = '<%= request.getContextPath()%>/',
	STATICS = '${staticsUrl}',
	RUP = '${staticsUrl}/rup',
	WAR_NAME = "xxxApp",
	//model
	LAYOUT = "${empty defaultLayout ?  mvcInterceptor.defaultLayout : defaultLayout}",
	//mvc-config
	LOCALE_PARAM_NAME = '${mvcInterceptor.paramName}',
	AVAILABLE_LANGS = '${mvcInterceptor.availableLangs}',
	DEFAULT_LANG = "${mvcInterceptor.defaultLanguage}",
	LANG = "${pageContext.response.locale}",
	//breadCrumbs
	LOGGED_USER = '${udaAuthenticationProvider.userCredentials.fullName}',
	DESTROY_XLNETS_SESSION = '${!empty sessionScope.SPRING_SECURITY_CONTEXT.authentication.principal ? sessionScope.SPRING_SECURITY_CONTEXT.authentication.credentials.destroySessionSecuritySystem : sessionScope.destroySessionSecuritySystem}';
</script>
```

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
```js
$.escapeSelector('escape.me');
```

##### Reemplazar método deprecado flattenJSON de rup_utils

La función *flattenJSON* ha sido deprecada en favor de *flattenObject*. El cambio ha sido realizado para utilizar el módulo [flat](https://github.com/hughsk/flat), aumentando las posibilidades de procesado y fiabilidad respecto a la función deprecada. Además, el nombre de la función era incorrecto porque no generaba JSON, sino un objeto de JavaScript.

* Sustituir por el método *flattenObject*
```js
$.fn.flattenObject(originalObj, options);
```

También se ha creado un nuevo método llamado *unflattenObject* para complementar a *flattenObject* realizando la lógica inversa.

##### Reemplazar método deprecado queryStringToJson de rup_utils

La función *queryStringToJson* ha sido deprecada en favor de *queryStringToObject*. El cambio ha sido realizado porque la función deprecada no era capaz de generar objetos correctamente cuando había más de un nivel de anidamiento. La nueva función mejora la fiabilidad y utiliza el módulo [query-string](https://github.com/sindresorhus/query-string). Además, el nombre de la función era incorrecto porque no generaba JSON, sino un objeto de JavaScript.

El nuevo método no contempla el uso de un separador personalizado mediante la propiedad ```serializerSplitter``` puesto que los query string siempre separan los parámetros con el caracter "&". Además, también ha desaparecido la propiedad ```allowAllCharacters``` porque el método *queryStringToObject* escapa todos los caracteres necesarios, por lo tanto, siempre serán permitidos todos los caracteres que un query string acepte.

Finalmente, el nuevo método llama internamente al módulo [query-string](https://github.com/sindresorhus/query-string) y admite las siguientes [configuraciones](https://github.com/sindresorhus/query-string?tab=readme-ov-file#options).

* Sustituir por el método *queryStringToObject* de rup_utils
```js
$.rup_utils.queryStringToObject(row, queryStringToObjectOptions);
```

##### Reemplazar método deprecado editFormSerialize de rup_utils

La función *formDataToQueryString* sustituye a *editFormSerialize* y ofrece el mismo resultado, aunque como mejora respecto a su predecesora, escapa los caracteres especiales.

También permite simplificar el mantenimiento de la función además de ofrecer todas las configuraciones del módulo [query-string](https://github.com/sindresorhus/query-string?tab=readme-ov-file#stringifyobject-options).

* Sustituir por el método *formDataToQueryString* de rup_utils
```js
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
```js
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