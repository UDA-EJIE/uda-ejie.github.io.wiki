# Migración de UDA 5 a 6

## Introducción

En el presente documento se van a detallar los pasos a seguir para realizar la actualización de una aplicación UDA a la versión v6.0.0.

**Antes de aplicar los pasos del documento se debe de actualizar la aplicación a la última de la rama v5.4.x.**

**Toda la información oficial sobre la migración a Spring 5 puede encontrarse [aquí](https://github.com/spring-projects/spring-framework/wiki/Upgrading-to-Spring-Framework-5.x).**

1. #### Componentes RUP
    Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup-v6.0.0.zip](https://github.com/UDA-EJIE/udaRUP/releases/download/v6.0.0/rup-v6.0.0.zip).

2. #### Templates
    Para generar código correspondiente a la versión v6.0.0 de UDA mediante el plugin de generación de código de UDA se deberán actualizar las [plantillas](https://github.com/UDA-EJIE/udaTemplates/releases/download/v6.0.0/templates-v6.0.0.zip).

3. #### Actualizar pom
	Hay varios cambios a realizar en el pom, el más destacable son las dependencias de Spring.
	
	Por ejemplo, las siguientes propiedades:
	```xml
	<properties>
		<org.springframework.version>4.3.22.RELEASE</org.springframework.version>
		<org.springframework.security.version>4.2.11.RELEASE</org.springframework.security.version>
		<com.ejie.x38.version>5.4.1-RELEASE</com.ejie.x38.version>
		<org.jackson.version>2.7.9.5</org.jackson.version>
	</properties>
	```
	
	Pasan a ser así:
	```xml
	<properties>
		<org.springframework.version>5.3.31</org.springframework.version>
		<org.springframework.security.version>5.8.8</org.springframework.security.version>
		<com.ejie.x38.version>6.0.0-RELEASE</com.ejie.x38.version>
		<org.jackson.version>2.12.7.1</org.jackson.version>
	</properties>
	```
	
	También hay que incluir varias dependencias nuevas:
	```xml
	<!-- JAVAX -->
	<dependency>
		<groupId>javax.annotation</groupId>
		<artifactId>javax.annotation-api</artifactId>
		<version>1.3.2</version>
	</dependency>
	<dependency>
		<groupId>javax.jms</groupId>
		<artifactId>javax.jms-api</artifactId>
		<version>2.0.1</version>
	</dependency>
	<dependency>
		<groupId>javax.servlet.jsp</groupId>
		<artifactId>javax.servlet.jsp-api</artifactId>
		<version>2.3.3</version>
		<scope>provided</scope>
	</dependency>

	<!-- JAKARTA -->
	<dependency>
		<groupId>jakarta.annotation</groupId>
		<artifactId>jakarta.annotation-api</artifactId>
		<version>1.3.4</version>
	</dependency>		

	<!-- COMMONS-IO -->
	<dependency>
		<groupId>commons-io</groupId>
		<artifactId>commons-io</artifactId>
		<version>2.11.0</version>
	</dependency>
	<dependency>
		<groupId>commons-fileupload</groupId>
		<artifactId>commons-fileupload</artifactId>
		<version>1.4</version>
	</dependency>

	<!-- XALAN -->
	<dependency>
		<groupId>xalan</groupId>
		<artifactId>xalan</artifactId>
		<version>2.7.2</version>
		<exclusions>
			<exclusion>
				<groupId>xml-apis</groupId>
				<artifactId>xml-apis</artifactId>
			</exclusion>
		</exclusions>
	</dependency>

	<!-- JSTL -->
	<dependency>
		<groupId>org.apache.taglibs</groupId>
		<artifactId>taglibs-standard-impl</artifactId>
		<version>1.2.5</version>
		<scope>runtime</scope>
	</dependency>
	```
	
	Se deben eliminar algunas de las dependencias:
	```xml
	<dependency>
		<groupId>com.ejie.x38</groupId>
		<artifactId>x38ShLibClasses-cache</artifactId>
		<version>${com.ejie.x38.version}</version>
	</dependency>

	<!-- CACHE -->
	<dependency>
		<groupId>net.sf.ehcache</groupId>
		<artifactId>ehcache-core</artifactId>
		<version>2.6.10</version>
		<exclusions>
			<exclusion>
				<groupId>net.sf.ehcache</groupId>
				<artifactId>ehcache-root</artifactId>
			</exclusion>
		</exclusions>
	</dependency>

	<dependency>
		<groupId>net.sf.ehcache</groupId>
		<artifactId>ehcache-jmsreplication</artifactId>
		<version>0.5</version>
		<exclusions>
			<exclusion>
				<groupId>net.sf.ehcache</groupId>
				<artifactId>ehcache-core</artifactId>
			</exclusion>
		</exclusions>
	</dependency>
	
	<dependency>
		<groupId>net.sf.jasperreports</groupId>
		<artifactId>jasperreports</artifactId>
		<version>4.7.1</version>
		<exclusions>
			<exclusion>
				<groupId>org.bouncycastle</groupId>
				<artifactId>bcmail-jdk14</artifactId>
			</exclusion>
			<exclusion>
				<groupId>bouncycastle</groupId>
				<artifactId>bcmail-jdk14</artifactId>
			</exclusion>
			<exclusion>
				<groupId>org.bouncycastle</groupId>
				<artifactId>bcprov-jdk14</artifactId>
			</exclusion>
			<exclusion>
				<groupId>bouncycastle</groupId>
				<artifactId>bcprov-jdk14</artifactId>
			</exclusion>
			<exclusion>
				<groupId>org.bouncycastle</groupId>
				<artifactId>bctsp-jdk14</artifactId>
			</exclusion>
			<exclusion>
				<groupId>org.codehaus.castor</groupId>
				<artifactId>castor</artifactId>
			</exclusion>
			<exclusion>
				<groupId>commons-beanutils</groupId>
				<artifactId>commons-beanutils</artifactId>
			</exclusion>
			<exclusion>
				<groupId>commons-collections</groupId>
				<artifactId>commons-collections</artifactId>
			</exclusion>
			<exclusion>
				<groupId>commons-digester</groupId>
				<artifactId>commons-digester</artifactId>
			</exclusion>
			<exclusion>
				<groupId>commons-logging</groupId>
				<artifactId>commons-logging</artifactId>
			</exclusion>
			<exclusion>
				<groupId>org.apache.geronimo.specs</groupId>
				<artifactId>geronimo-stax-api_1.0_spec</artifactId>
			</exclusion>
			<exclusion>
				<groupId>org.codehaus.jackson</groupId>
				<artifactId>jackson-core-asl</artifactId>
			</exclusion>
			<exclusion>
				<groupId>org.codehaus.jackson</groupId>
				<artifactId>jackson-core-lgpl</artifactId>
			</exclusion>
			<exclusion>
				<groupId>org.codehaus.jackson</groupId>
				<artifactId>jackson-mapper-asl</artifactId>
			</exclusion>
			<exclusion>
				<groupId>org.codehaus.jackson</groupId>
				<artifactId>jackson-mapper-lgpl</artifactId>
			</exclusion>
			<exclusion>
				<groupId>jfree</groupId>
				<artifactId>jcommon</artifactId>
			</exclusion>
			<exclusion>
				<groupId>eclipse</groupId>
				<artifactId>jdtcore</artifactId>
			</exclusion>
			<exclusion>
				<groupId>jfree</groupId>
				<artifactId>jfreechart</artifactId>
			</exclusion>
			<exclusion>
				<artifactId>stax-api</artifactId>
				<groupId>javax.xml.stream</groupId>
			</exclusion>
			<exclusion>
				<groupId>xml-apis</groupId>
				<artifactId>xml-apis</artifactId>
			</exclusion>
			<exclusion>
				<groupId>org.apache.xmlbeans</groupId>
				<artifactId>xmlbeans</artifactId>
			</exclusion>
		</exclusions>
	</dependency>
	
	<!-- RSS -->
	<dependency>
		<groupId>net.java.dev.rome</groupId>
		<artifactId>rome</artifactId>
		<version>1.0.0</version>
	</dependency>
	```
	
	Como ya no se va a usar Hdiv, se ha de eliminar la dependencia para que maven no la descargue. Para ello, también hay que eliminar las siguientes librerías:
	```xml
	<!-- Hdiv -->
	<dependency>
		<groupId>com.ejie.hdiv</groupId>
		<artifactId>hdiv-config</artifactId>
		<version>${com.ejie.hdiv.ce.version}</version>
	</dependency>
	<dependency>
		<groupId>com.ejie.hdiv</groupId>
		<artifactId>hdiv-core</artifactId>
		<version>${com.ejie.hdiv.ce.version}</version>
	</dependency>
	<dependency>
		<groupId>com.ejie.hdiv</groupId>
		<artifactId>hdiv-services</artifactId>
		<version>${com.ejie.hdiv.ce.version}</version>
	</dependency>
	<dependency>
		<groupId>com.ejie.hdiv</groupId>
		<artifactId>hdiv-spring-mvc</artifactId>
		<version>${com.ejie.hdiv.ce.version}</version>
	</dependency>
	<dependency>
		<groupId>org.springframework.hateoas</groupId>
		<artifactId>spring-hateoas</artifactId>
		<version>0.23.0.RELEASE</version>
	</dependency>
	<dependency>
		<groupId>com.ejie.x38</groupId>
		<artifactId>x38ShLibClasses-hdiv</artifactId>
		<version>${com.ejie.x38.version}</version>
	</dependency>
	```
	
	Y en caso de proceder de WebLogic 11, habría que eliminar la siguiente dependencia:
	```xml
	<dependency>
		<groupId>javassist</groupId>
		<artifactId>javassist</artifactId>
		<version>3.6.0.GA</version>
	</dependency>
	```
	
	Finalmente, eliminar la propiedad de Hdiv:
	```xml
	<com.ejie.hdiv.ce.version>5.1.0-RELEASE</com.ejie.hdiv.ce.version>
	```
	
4. #### Ajustar facets
	Principalmente hay que cambiar los facets de WebLogic para que usen la version **14.1.1.0** además del runtime. Por supuesto, también debe cambiarse el facet de Java por la versión **11**.
	
	Al realizar el cambio de los facets, el valor de ```<wls:weblogic-version>``` en el archivo ```weblogic.xml``` debería actualizarse con la versión correcta, siendo esta la **14.1.1.0**.
	
5. #### Classpath WAR y EARClasses
	Ya no se dependerá de las librerías que contiene WebLogic, por lo tanto, con referenciar al EAR para obtener sus librerías y a la librería de usuario ```UDAWLS14Classpath```, la aplicación dispondrá de todas las librerías necesarias.
	
6. #### Eliminar configuraciones obsoletas
	Eliminar las siguientes configuraciones de ```app-config.xml``` y los respectivos ficheros (ubicados en el WAR):
	- *reports-config.xml* (ubicado en el WAR)
	- *rss-config.xml* (ubicado en el WAR)
	
	Eliminar las siguientes configuraciones de ```beanRefContext.xml``` y los respectivos ficheros (ubicados en el EARClasses):
	- *cache-config.xml*
	- *ehcache-config.xml*
	
	Al eliminar ```reports-config.xml``` es importante eliminar también el bean ```org.springframework.web.servlet.view.XmlViewResolver``` de ```mvc-config.xml``` (dentro del WAR).

7. #### Esquemas de Spring
    Es necesario eliminar el versionado de todos los esquemas de *springframework* para poder usar el apropiado de la versión. Por ejemplo:
    ```xml
    http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.3.xsd
    ```
	Debe ser sustituido por:
    ```xml
    http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
    ```
	
	Estos cambios han de realizarse en todos los archivos que cuelguen del directorio ```./spring``` (excepto ```beanRefContext.xml``` que está en un nivel superior), tanto en el WAR como en el EARClasses. Aunque lo más sencillo es hacer una búsqueda global de ```-4.2.xsd``` y ```-4.3.xsd``` y reemplazarlo por ```.xsd```.
	
8. #### Cambiar clase de un listener
	En el ```web.xml``` del WAR se debe sustituir el listener ```org.springframework.web.context.ContextLoaderListener``` por ```com.ejie.x38.spring.context.UdaContextLoaderListener```.
	
9. #### Cambiar clase de un bean
	En el ```mvc-config.xml``` del WAR se debe sustituir el bean ```org.springframework.web.servlet.mvc.annotation.DefaultAnnotationHandlerMapping``` por ```com.ejie.x38.spring.context.DefaultAnnotationHandlerMapping```.
	
10. #### Incluir un nuevo descriptor de WebLogic
	En ```weblogic-application.xml``` dentro del EAR hay que incluir el siguiente bloque de código:
	```xml
	<wls:cdi-descriptor>
		<wls:implicit-bean-discovery-enabled>false</wls:implicit-bean-discovery-enabled>
		<wls:policy>Disabled</wls:policy>
	</wls:cdi-descriptor>
	```
	
	De lo contrario, obtendremos el siguiente error al desplegar:
	```
	weblogic.management.DeploymentException: java:comp and java:module can not be applied in class of the EAR scope.
	```
	
11. #### Crear clase de configuración
	Crear una nueva clase (o editarla si ya existiese) en el WAR que se usará para la configuración de Spring MVC. Se recomienda llamarla ```MvcConfig.java``` y ubicarla dentro del WAR en un paquete llamado **com.ejie.XXX.config**:
	```java
	package com.ejie.XXX.config;

	import org.springframework.context.annotation.Bean;
	import org.springframework.context.annotation.Configuration;
	import org.springframework.web.context.WebApplicationContext;
	import org.springframework.web.servlet.config.annotation.DelegatingWebMvcConfiguration;
	import org.springframework.web.servlet.i18n.CookieLocaleResolver;

	import com.ejie.x38.util.StaticsContainer;

	@Configuration
	public class MvcConfig extends DelegatingWebMvcConfiguration {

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
	
12. #### Migrar Pagination y Jerarquía
	En caso de hacer uso de estas clases, deben de ser migradas tal y como se listan a continuación:
	- *Pagination*                     -> *TableRequestDto*
	- *PaginationManager*              -> *TableManager*
	- *PaginationManagerJerarquia*     -> *TableManagerJerarquia*
	- *PaginationManagerJerarquiaGrid* -> *TableManagerJerarquiaGrid*
	- *JerarquiaDto*                   -> *TableJerarquiaDto*
	
13. #### Cambios en modelos genéricos	
	Las siguientes clases han sido eliminadas y en su lugar debería usarse ```SelectGeneric```:
	- ```AutocompleteComboGenericPOJO```
	- ```AutocompleteComboPKsPOJO```
	- ```SelectGenericPKs```
	
14. #### Cambios en método removeMultiple
	El antiguo método requería únicamente del parámetro ```TableRequestDto```, pero ahora es necesario enviar también la entidad y un booleano que indica si es el primero de la cadena.
	
	A continuación unos ejemplos de cómo queda el método:
	- Controlador:
		```java
		/**
		 * Borrado múltiple de registros
		 * 
		 * @param filterUsuario Usuario
		 *            Bean que contiene los parámetros de filtrado a emplear.
		 * @param TableRequestDto
		 *            Dto que contiene los parámtros de configuración propios del
		 *            RUP_TABLE a aplicar en la búsqueda.
		 * @return Lista de los identificadores de los registros eliminados.
		 */
		@PostMapping(value = "/deleteAll")
		@ResponseStatus(value=HttpStatus.OK)
		public @ResponseBody List<String> removeMultiple(
				@RequestJsonBody(param="filter") Usuario filterUsuario,
				@RequestJsonBody TableRequestDto tableRequestDto) {
			TableUsuarioController.logger.info("[POST - removeMultiple] : Eliminar multiples usuarios");
			this.tableUsuarioService.removeMultiple(filterUsuario, tableRequestDto, false);
			TableUsuarioController.logger.info("All entities correctly deleted!");
			
			return tableRequestDto.getMultiselection().getSelectedIds();
		}
		```
	- Servicio:
		```java
		/**
		 * Deletes multiple rows in the Usuario table.
		 *
		 * @param filterUsuario Usuario
		 * @param tableRequestDto TableRequestDto
		 * @param startsWith Boolean	 
		 */	
		void removeMultiple(Usuario filterUsuario, TableRequestDto tableRequestDto, Boolean startsWith);
		```
	- Servicio Impl.:
		```java
		/**
		 * Deletes multiple rows in the Usuario table.
		 *
		 * @param filterUsuario Usuario
		 * @param tableRequestDto TableRequestDto
		 * @param startsWith Boolean	 
		 */	
		@Transactional(rollbackFor = Throwable.class)
		public void removeMultiple(Usuario filterUsuario, TableRequestDto tableRequestDto, Boolean startsWith) {
			this.tableUsuarioDao.removeMultiple(filterUsuario, tableRequestDto, startsWith);
		}
		```
	- DAO:
		```java
		/**
		 * Deletes multiple rows in the Usuario table.
		 *
		 * @param filterUsuario Usuario
		 * @param tableRequestDto TableRequestDto
		 * @param startsWith Boolean	 
		 */	
		void removeMultiple(Usuario filterUsuario, TableRequestDto tableRequestDto, Boolean startsWith);
		```
	- DAO Impl.:
		```java
		/**
		 * Deletes multiple rows in the Usuario table.
		 *
		 * @param filterUsuario Usuario
		 * @param tableRequestDto TableRequestDto
		 * @param startsWith Boolean	 
		 */	
		public void removeMultiple(Usuario filterUsuario, TableRequestDto tableRequestDto, Boolean startsWith) {
			// Like clause and params
			Map<String, Object> mapaWhereLike = this.getWhereLikeMap(filterUsuario, startsWith);
			
			// Delete query
			StringBuilder sbRemoveMultipleSQL = TableManager.getRemoveMultipleQuery(mapaWhereLike, tableRequestDto, Usuario.class, "USUARIO", "t1", "ID");
			
			// Params list. Includes needed params for like and IN/NOT IN clauses
			@SuppressWarnings("unchecked")
			List<Object> params = (List<Object>) mapaWhereLike.get("params");
			params.addAll(tableRequestDto.getMultiselection().getSelectedIds());
			
			this.jdbcTemplate.update(sbRemoveMultipleSQL.toString(), params.toArray());
		}
		```
	
	En algunos DAO Impl. es posible que surja el siguiente error en el método ```getWhereLikeMap```:
	`Type mismatch: cannot convert from Map<String,capture#1-of ?> to Map<String,Object>`
	
	Para solventarlo basta con ajustar el tipo que devuelve el método. Sustituir esto:
	```java
	private Map<String, ?> getWhereLikeMap(Entidad entidad, Boolean startsWith) {}
	```
	
	Por esto:
	```java
	private Map<String, Object> getWhereLikeMap(Entidad entidad, Boolean startsWith) {}
	```

15. #### Crear ORDER_BY_WHITE_LIST
	En caso de no disponer de esta constante en los DAOs Impl., es necesario generarla. Debe contener los nombres de los campos que vayan a usarse en las consultas, por ejemplo:
	```java
	protected static final String[] ORDER_BY_WHITE_LIST = new String[] {"ID", "NOMBRE", "APELLIDO1", "APELLIDO2", "EJIE", "FECHA_ALTA", "FECHA_BAJA", "ROL", "FECHA_MODIF"};
	```
	
16. #### Actualizar uso de método getSelectMultipleQuery de TableManager
	Uno de los métodos sobrecargados estaba deprecado y ha sido eliminado, por lo tanto, hay que usar el único método que queda. Antes se usaba de la siguiente forma:
	```java
	TableManager.getSelectMultipleQuery(tableRequestDto, Usuario.class, params, "ID");
	```
	
	Y ahora sería de la siguiente forma, simplemente es necesario incluir un parámetro más, la constante ```ORDER_BY_WHITE_LIST```:
	```java
	TableManager.getSelectMultipleQuery(tableRequestDto, Usuario.class, params, TableUsuarioDaoImpl.ORDER_BY_WHITE_LIST, "ID");
	```
	
17. #### Sustituir uso de método getPaginationQuery de Pagination por el de TableManager
	La clase Pagination ha sido eliminada, por lo tanto, en su lugar se debe de usar ```TablaManager```.
	
	```java
	pagination.getPaginationQuery(query);
	```
	
	Y ahora sería de la siguiente forma:
	```java
	TableManager.getPaginationQuery(tableRequestDto, query, ComarcaDaoImpl.ORDER_BY_WHITE_LIST);
	```
	
18. #### Sustituir uso de método getRemoveMultipleQuery de TableManager
	El método ```getRemoveMultipleQuery``` que recibía cinco parámetros ha sido eliminado, por lo tanto, en su lugar se debe de usar el que contiene seis.
	
	Los parámetros que han cambiado han sido el primero, que ahora contendrá un mapa con la query *where like*, el cuarto parámetro con el nombre de la tabla a tratar, el quinto con el alias usado en la consulta y el último un array de strings (puede enviarse como *new String[]{"ID"}* o como *"IDA", "IDB"*) con las columnas que formen la clave primaria.
	
	```java
	TableManager.getRemoveMultipleQuery(tableRequestDto, X21aAlumno.class, query, params, "ID");
	```
	
	Y ahora sería de la siguiente forma:
	```java
	TableManager.getRemoveMultipleQuery(mapWhereLike, tableRequestDto, X21aAlumno.class, "X21A_ALUMNO", "t1", "ID");
	```
	
19. #### Actualizar uso de método getLoggersFiltered de la clase LoggingEditor
	Antes el método recibía únicamente un parámetro, pero ahora necesita enviarle también ```TableRequestDto``` como segundo parámetro.
	
20. #### Actualizar uso de método queryForObject deprecado
	En Spring 5 la forma en la que UDA usaba este método ha quedado deprecado, por lo tanto, es necesario cambiarlo al nuevo método.
	
	La forma deprecada tiene el siguiente aspecto:
	```java
	this.jdbcTemplate.queryForObject(query.toString(), params.toArray(), Long.class);
	```
	
	La nueva forma es de la siguiente manera:
	```java
	this.jdbcTemplate.queryForObject(query.toString(), Long.class, params.toArray());
	```
	
21. #### Cambiar uso de constructores de primitivos deprecados
	En Spring 5 han sido deprecados los siguientes constructores de tipos primitivos:
	
	- Boolean(boolean)
	- Byte(byte)
	- Short(short)
	- Character(char)
	- Long(long)
	- Float(float)
	- Double(double)
	- Integer(integer)
	
	En su lugar, se debe usar ```valueOf```. Un ejemplo del antes y del después:
	```java
	new Integer(1)
	```
	
	```java
	Integer.valueOf(1)
	```
	
22. #### Eliminar uso de componentes rup_autocomplete y rup_combo
	Ambos componentes han sido eliminados y en su lugar se debe usar rup_select.
	
	El nuevo componente mantiene la mayoría de propiedades que tenían los componentes eliminados, aunque hay algunas que han sido modificadas:
	**En el caso de los remotos**:
	- *source* -> *url*
	- *sourceParam: {label: XXX, value: XXX}* -> *sourceParam: {text: XXX, id: XXX}*
	
	**En el caso de los locales**:
	- *source* -> *data*
	- *sourceGroup* -> *dataGroups*
	
	Por defecto, rup_select trabaja como un rup_combo, por lo tanto, si es necesario disponer de autocompletado, hay que incluir la siguiente propiedad en las opciones de inicialización del componente:
	```js
	autocomplete: true
	```
	
	Cuando se active el autocompletado, si se desea disponer del desplegable de resultados (el antiguo **combobox**), es necesario habilitar la siguiente opción:
	```js
	combo: true
	```
	
	Es importante mencionar que el componente únicamente puede ser inicializado sobre un elemento ```<select>```.
	
	Para el resto de dudas, consultar tanto la [guía de uso](https://github.com/UDA-EJIE/udaRUP/blob/feat-6.0.0/doc/guides/rup.select.md) como la [API](https://github.com/UDA-EJIE/udaRUP/blob/feat-6.0.0/doc/api/rup.select.md) del componente.
	
23. #### Adaptar el uso del multi filtro en rup_list y rup_table
	Hasta ahora usaba el componente rup_autocomplete, pero como ha sido eliminado, en su lugar se usará el rup_select.
	
	Por ese motivo, en la JSP que contiene el formulario del multi filtro, el input sobre el que se inicializa el componente hay que sustituirlo por un select, de lo contrario, el componente fallará al inicializarse.
	
	Además de esto, se han renombrado los campos de la entidad ```Filter``` en x38 para alinearse con la nomenclatura que usa el componente rup_select, por lo tanto, es necesario renombrar los siguientes campos:
	- *filterId*       -> *id*
	- *filterName*     -> *text*
	- *filterDefault*  -> *active*
	- *filterSelector* -> *selector*
	- *filterUser*     -> *user*
	- *filterValue*    -> *data*
	- *filterFeedback* -> *feedback*
	
24. #### Eliminar clase de configuración UDA4HdivConfig
	Al dejar de usar Hdiv, su clase de configuración es innecesaria.
	
25. #### Eliminar init listener y validator filter
	Ya no son necesarios y deben de ser eliminados de ```web.xml``` ubicado en ```xxxAppWar\WebContent\WEB-INF\web.xml```.
	
26. #### Eliminar secureSerializerModule
	Es innecesario y debe ser eliminado de ```jackson-config.xml``` ubicado en ```xxxAppWar\WebContent\WEB-INF\spring\jackson-config.xml```.
	
27. #### Cambiar bean que gestiona las excepciones propagadas en los controladores
	En ```xxxAppWar\WebContent\WEB-INF\spring\mvc-config.xml``` sustituir el bean ```com.ejie.x38.hdiv.config.WebConfig``` por ```com.ejie.x38.control.exception.MvcExceptionResolverConfig```.
	
28. #### Cambiar bean que gestiona la subida de ficheros
	En ```xxxAppWar\WebContent\WEB-INF\spring\mvc-config.xml``` sustituir el bean con identificador **multipartResolver** con clase ```com.ejie.hdiv.web.multipart.HdivCommonsMultipartResolver``` por ```com.ejie.x38.util.UdaMultipartResolver```.
	
29. #### Cambiar TLD de formularios
	En las versiones 5, UDA necesitó un TLD de formularios de Spring propio, pero en UDA 6, como no hay Hdiv, no es necesario y debe volver a usarse el que provee Spring.
	
	Para ello, en todas las JSPs que contengan el siguiente taglib:
	```jsp
	<%@ taglib prefix="form" uri="/WEB-INF/tld/x38-form.tld"%>
	```
	
	Ha de ser sustituido por el siguiente:
	```jsp
	<%@ taglib prefix="form" uri="/WEB-INF/tld/spring-form.tld"%>
	```
	
	Además de esto, se debe eliminar **x38-form.tld** que está ubicado en ```xxxAppWar\WebContent\WEB-INF\tld\x38-form.tld``` y en esa misma ruta incluir [**spring-form.tld**](https://github.com/UDA-EJIE/udaTemplates/blob/master/templates/war/WebContent/WEB-INF/tld/spring-form.tld).
	
30. #### Ajustar valor de campos hidden en formularios
	Con Hdiv, un caso muy habitual a la hora de definir el valor de un campo de tipo ```hidden``` era haciéndolo de la siguiente forma:
	```jsp
	<form:hidden path="code" value="${pkValue.id}" id="code_detailForm_tableComarca" />
	```
	
	Ahora, simplemente se debería definir la variable porque directamente contendrá el valor:
	```jsp
	<form:hidden path="code" value="${pkValue}" id="code_detailForm_tableComarca" />
	```
	
31. #### Formularios dinámicos
	Tras la marcha de Hdiv, ya no es necesario usar siempre los formularios de forma dinámica, es decir, en base a lo que se vaya a hacer, realizar una petición al servidor para obtener el formulario.
	
	Por este mismo motivo, el valor por defecto de la propiedad ```enableDynamicForms``` del componente rup_table pasa a ser ```false```. Esto significa que si se desea seguir usando esta funcionalidad, ha de ser activada en las propiedades de la tabla a inicializar:
	```js
	$('#comarca').rup_table({
		enableDynamicForms: true
	});
	```
	
32. #### La propiedad NID de las entidades deja de existir
	Al ser específico de Hdiv y no teniendo ya identificadores cifrados, no es necesario mantener esta propiedad llamada **natural identifier** puesto que el identificador a usar ya lo va a ser.
	
33. #### Dejar de serializar la entidad SelectGeneric de x38
	Para que los rup_select funcionen correctamente, se debe eliminar el ```entry``` del mapa dentro del bean ```udaModule``` que se encuentra en ```jackson-config.xml```.
	
34. #### Dejar de implementar SecureIdContainer y SecureIdentifiable en las entidades
	Eran interfaces necesarias por Hdiv para poder conocer los identificadores de las entidades y así poder cifrarlos.
	
35. #### Dejar de usar Resource y ResourceUtils
	Hdiv requería crear Resources de entidades, pero al no estar presente Hdiv, ya no es necesario seguir haciéndolo.
	
36. #### Reemplazar TableResourceResponseDto
	Como ya no se necesitan usar Resources, se debe de usar en su lugar la clase ```TableResponseDto```.
	
37. #### Dejar de usar IdentifiableModelWrapper
	Sería innecesario seguir usándolo porque los identificadores ya no van a estar cifrados.
	
38. #### Eliminar anotaciones @UDALink, @UDALinkAllower y @TrustAssertion
	Una vez más, algo específico de Hdiv que ya no es necesario.
	
39. #### Eliminar anotación @Override de los métodos getId()
	En las entidades que implementaban SecureIdentifiable era necesario utilizar la anotación, pero al dejar de implementarlo, ya no es necesario.
	
40. #### Resto de cambios por eliminación de Hdiv
	En su momento, se publicó la guía llamada [Hdiv](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Hdiv) con todos los cambios que suponía Hdiv, por lo tanto, la mejor forma de revertirlos es siguiendo la guía a la inversa.

## Información importante sobre la migración a WebLogic 14

Existe otra forma de llevar a cabo la migración de servidor sin tener que actualizar necesariamente a UDA 6, ahora bien, no es posible garantizar que todo funcione correctamente porque por ejemplo, Spring 4, **no es compatible con la JDK 11**. 

De optar por este camino, es necesario llevar a cabo los siguientes cambios:
- cambiar la anotación ```@Resource``` por ```@Autowired``` en el método ```setDataSource``` de todos los *DAOImpl*.
- incluir el descriptor ```cdi-descriptor``` que es necesario por WLS 12 y 14 en *weblogic-application.xml* (**solo en caso de venir de WLS 11**):
	```xml
	<wls:cdi-descriptor>
		<wls:implicit-bean-discovery-enabled>false</wls:implicit-bean-discovery-enabled>
		<wls:policy>Disabled</wls:policy>
	</wls:cdi-descriptor>
	```