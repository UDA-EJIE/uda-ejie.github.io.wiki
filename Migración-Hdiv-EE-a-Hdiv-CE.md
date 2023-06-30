# 1 Introducción

El código de Hdiv EE (Enterprise Edition - con licencia) utilizado por UDA ha sido incluido en la propia librería x38 de UDA (udaLib), por lo que es necesario llevar a cabo ciertos cambios para migrar a la nueva solución llamada Hdiv CE (Community Edition - sin licencia).

También es importante destacar que además de los cambios aquí mencionados, es estrictamente necesario realizar los correspondientes de la versión a actualizar indicados en el documento [Actualizar](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Actualizar).

# 2 Cambios

- En el `pom.xml` hay varios cambios que llevar a cabo:
	* Eliminar las antiguas propiedades con las versiones a usar de Hdiv EE:
	```xml
	<hdivsecurity.version>2.6.6</hdivsecurity.version>
	<org.hdiv.version>2.8.27</org.hdiv.version>
	<org.hdiv.ee.version>3.5.2</org.hdiv.ee.version>
	```
	
	* Añadir una propiedad nueva con la versión de Hdiv CE:
	```xml
	<com.ejie.hdiv.ce.version>5.0.0-RELEASE</com.ejie.hdiv.ce.version>
	```
	
	* Eliminar las antiguas dependencias de Hdiv EE:
	```xml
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
	```
	
	* Añadir las nuevas dependencias de Hdiv CE:
	```xml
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
	```
	
	* Añadir `spring-hateoas` como dependencia. Es muy importante que sea previamente a la declaración de las dependencias de `Spring Security` y como la última del grupo de `Spring Framework`:
	```xml
	<dependency>
		<groupId>org.springframework.hateoas</groupId>
		<artifactId>spring-hateoas</artifactId>
		<version>0.23.0.RELEASE</version>
	</dependency>
	```
	
	* Cuando la aplicación sea desplegada en un WebLogic 11g, es necesario incluir `javassist` como dependencia:
	```xml
	<dependency>
		<groupId>javassist</groupId>
		<artifactId>javassist</artifactId>
		<version>3.6.0.GA</version>
	</dependency>
	```

- Adaptar la clase de configuración `Uda4HdivConfig`:
	* Eliminar anotación **@EnableHdiv4ServicesSecurityConfiguration**.
	* Eliminar métodos `getDashboardUser`, `getDashboardPass` y `getStaticLinks`.
	* Sustituir método `configure` por `getErrorPage`.
	* Castear validaciones definidas en el método `customConfigureEditableValidation` y sustituir las llamadas al método `target` en favor de `setAsClientParameter` o `setModifyParameter`.
	
	Un ejemplo de la nueva configuración:
	```java
	@Configuration
	@EnableAspectJAutoProxy
	@ComponentScan("com.ejie.x38.hdiv.aspect")
	public class UDA4HdivConfig extends UDA4HdivConfigurerAdapter {

		@Override
		protected String getHomePage() {
			return "/";
		}

		@Override
		protected String getLoginPage() {
			return "/mockLoginPage";
		}
		
		@Override
		protected String getErrorPage() {
			return "/error";
		}

		@Override
		public void addCustomExclusions(final ExclusionRegistry registry) {
		}

		@Override
		public void addCustomRules(final RuleRegistry registry) {
		}

		@Override
		public void customConfigureEditableValidation(final ValidationConfigurer validationConfigurer) {
			// Upload PIF
			((EjieEditableValidationConfigurer) validationConfigurer
				.addValidation(".*/upload/pifForm")
				.forParameters("base_url", "hadoop_folder_path")
				.rules("partialUrl"))
				.setAsClientParameter(true);
			
			((EjieEditableValidationConfigurer) validationConfigurer
				.addValidation(".*/upload/pifForm")
				.forParameters("securityToken")
				.rules("text"))
				.setAsClientParameter(true);
			
			((EjieEditableValidationConfigurer) validationConfigurer
				.addValidation(".*/upload/pifForm")
				.forParameters("hadoop_preserve_name")
				.rules("boolean"))
				.setAsClientParameter(true);
			
			((EjieEditableValidationConfigurer) validationConfigurer
				.addValidation(".*/upload/pifForm")
				.forParameters("y31_ttl")
				.rules("numeric"))
				.setAsClientParameter(true);
			
			// Multifiltro
			((EjieEditableValidationConfigurer) validationConfigurer
				.addValidation(".*/multiFilter")
				.forParameters("mapping", "tableID", "containerClass", "labelClass", "defaultContainerClass", "defaultCheckboxClass")
				.rules("text"))
				.setAsClientParameter(true);
				
			((EjieEditableValidationConfigurer) validationConfigurer
				.addValidation(".*/multiFilter/getDefault")
				.forParameters("filterSelector", "user")
				.rules("text"))
				.setAsClientParameter(true);
				
			((EjieEditableValidationConfigurer) validationConfigurer
				.addValidation(".*/multiFilter/getAll")
				.forParameters("filterSelector", "user")
				.rules("text"))
				.setAsClientParameter(true);
		}
	}
	```

- Cambiar en `jackson-config.xml` la clase asociada al serializador de Hdiv EE **com.ejie.x38.serialization.HdivSecureModule** por el de EJIE:
	```xml
	<bean id="secureSerializerModule" class="com.ejie.x38.serialization.EjieSecureModule" />
    ```

- Sustituir en `web.xml` la clase asociada al filtro de Hdiv EE **org.hdiv.filter.ValidatorFilter** por el de EJIE:
	```xml
	<filter>
		<filter-name>ValidatorFilter</filter-name>
		<filter-class>com.ejie.x38.hdiv.filter.EjieValidatorFilter</filter-class>
	</filter>
    ```

- Reemplazar la paquetería `org.hdiv` por `com.ejie.hdiv` en todos los archivos que la usen (.java, .xml, etc.).
	Cambio en la paquetería de las librerías 
	``` java
	// Reemplazar la paquetería en todos los archivos que la usen (.java, .xml, etc.)).
	// Anterior
	package org.hdiv

	// Nuevo
	package com.ejie.hdiv
	```

- En los path variable, añadir la anotación `@TrustAssertion` con la entidad a la que pertecen los parámetors. Si no tiene entidad, usar `NoEntity`:
	```java
	@UDALink(name = "get2", linkTo = { 
			@UDALinkAllower(name = "edit2" ), 
			@UDALinkAllower(name = "remove2" ),
			@UDALinkAllower(name = "filter2") })
	@GetMapping(value = "/{bis}/{id}")
	public @ResponseBody Resource<Usuario2> getUsuario2(
			@PathVariable @TrustAssertion(idFor = NoEntity.class) String bis, 
			@PathVariable @TrustAssertion(idFor = Usuario2.class) String id) {
        TableUsuarioController.logger.info("[GET - findBy_PK] : Obtener Usuario2 por CP");
		return new Resource<Usuario2>(this.tableUsuarioService.find(new Usuario2(id)));
	}
    ```

- En los formularios de edición de la tabla, tanto los usados por la edición en formulario como los que sean en línea, hay que incluir un campo que referencie a la clave primaria de la entidad, de tal forma que, al editar una fila de la tabla, Hdiv permita modificar los campos asociados a esa clave. La condición hay que incluirla dentro del `<form:form>`:
	```jsp
	<c:if test="${not empty pkValue}">
		<form:hidden path="id" value="${pkValue.id}" id="id_detail_table" />
	</c:if>
    ```

	Esto también obliga a realizar algunos cambios en el controlador, como añadir un parámetro llamado `pkValue` (el tipo lo marca el campo que forme la clave primaria de la entidad) e incluirlo posteriormente al modelo en caso de no ser `null`, por ejemplo:
	```java
	@UDALink(name = "getTableEditForm", linkTo = {
			@UDALinkAllower(name = "get"),
			@UDALinkAllower(name = "add"),
			@UDALinkAllower(name = "edit"),
			@UDALinkAllower(name = "filter") })
	@PostMapping(value = "/editForm")
	public String getTableEditForm (
			@RequestParam(required = true) String actionType,
			@RequestParam(required = true) boolean isMultipart,
			@RequestParam(required = false) String pkValue,
			Model model) {
		model.addAttribute("usuario", new Usuario());
		model.addAttribute("actionType", actionType);
		model.addAttribute("isMultipart", isMultipart);
		model.addAttribute("enctype", isMultipart ? "multipart/form-data" : "application/x-www-form-urlencoded");
		
		if (pkValue != null) {
			model.addAttribute("pkValue", IdentifiableModelWrapperFactory.getInstance(new Usuario(pkValue)));
		}
		
		if (actionType.equals("POST")) {
			if (isMultipart) {
				model.addAttribute("endpoint", "addMultipart");
			} else {
				model.addAttribute("endpoint", "add");
			}
		} else {
			if (isMultipart) {
				model.addAttribute("endpoint", "editMultipart");
			} else {
				model.addAttribute("endpoint", "edit");
			}
		}
		
		return "tableEditForm";
	}
    ```
	
	El método `getInstance` utilizado en el anterior ejemplo, no necesita un segundo argumento porque la clave primaria de la entidad usada se llama `id`, pero en el resto de casos, es necesario indicar el nombre. Por ejemplo, una entidad con clave primaria `code`, lo haría de la siguiente forma:
	```java
	model.addAttribute("pkValue", IdentifiableModelWrapperFactory.getInstance(new Comarca(pkValue), "code"));
    ```
	
	Cabe mencionar que el método `getInstance` también admite listas:
	```java
	List<Departamento> departamentos = new ArrayList<>();
	departamentos.add(new Departamento(new BigDecimal(1), "Ayuntamiento", "Udaletxea", null));
	departamentos.add(new Departamento(new BigDecimal(2), "Diputación", "Aldundia", null));
	departamentos.add(new Departamento(new BigDecimal(3), "Policía", "Polizia", null));
	departamentos.add(new Departamento(new BigDecimal(4), "Bomberos", "Suhiltzaileak", null));
	
	return IdentifiableModelWrapperFactory.getInstance(departamentos, "code");
    ```

- Cuando se usa la edición en línea, ya no se envía el parámetro `tableID` porque ahora los formularios deben declarar los campos a enviar, esto provoca que **ningún formulario pueda ser genérico** como lo había podido ser hasta la versión 5.1.0.

- Los **rup_combo**, **rup_autocomplete** o **rup_select** enlazados necesitan incluir una configuración nueva en el método `customConfigureEditableValidation` de la clase `UDA4HdivConfig`. Esto permite conocer los parámetros modificables para una URL, aunque dependiendo de si es enlazado simple o múltiple, varía. 

	Cuando se trate de uno simple, bastará con indicar el name o path del campo para el que se hará la petición, por ejemplo:
	```java
	((EjieEditableValidationConfigurer) validationConfigurer
			.addValidation(".*/patrones/comboSimple/provincia")
			.rules(Constants.MODIFY_RULE_NAME))
			.setModifyParameter("code");
	```

	Cuando se trate de uno múltiple, al igual que sucede con el simple, es necesario indicar el name o path de los campos para los que se harán peticiones, pero en estos casos, el campo dependiente también necesita indicar mediante el método `forParameters` el name o path de los campos maestros, por ejemplo:
	```java
	((EjieEditableValidationConfigurer) validationConfigurer
			.addValidation(".*/patrones/combo/departamento")
			.rules(Constants.MODIFY_RULE_NAME))
			.setModifyParameter("codeDepartamento");

	((EjieEditableValidationConfigurer) validationConfigurer
			.addValidation(".*/patrones/combo/provincia")
			.rules(Constants.MODIFY_RULE_NAME))
			.setModifyParameter("codeProvincia");
			
	((EjieEditableValidationConfigurer) validationConfigurer
			.addValidation(".*/patrones/combo/departamentoProvincia")
			.forParameters("codeDepartamento", "codeProvincia")
			.rules(Constants.MODIFY_RULE_NAME))
			.setModifyParameter("codeDepartamentoProvincia");
	```

- Añadir en los WAR un [nuevo TLD](https://github.com/UDA-EJIE/udaLib/blob/master/x38ShLibClasses/resources/tld/x38-form.tld) a `/WebContent/WEB-INF/tld/` y **sustituir la URI del taglib form** en todos las JSP e INC que lo usen. Antes las URI tenían el valor `/WEB-INF/tld/spring-form.tld` y ahora deberían contener `/WEB-INF/tld/x38-form.tld`.

- Para la correcta visualización de los errores en las peticiones:

	Se debe añadir un nuevo controlador llamado `MvcController`:
	```java
	@Controller
	public class MvcController {
		private static final Logger logger = LoggerFactory.getLogger(MvcController.class);

		@UDALink(name = "getErrorView")
		@RequestMapping(value = "/error")
		public String getErrorView(Model model, HttpServletRequest request) {
			logger.error("Ha ocurrido un error...");
			return "error";
		}
	}
	```
	
	Y también hay que eliminar de `mvc-config` la siguiente declaración:
	```xml
	<mvc:view-controller path="/error" view-name="error" />
	```
	
- Añadir en el método `getAllIds` de los controladores la anotación **@UDALinkAllower(name = "filter")** para que permita las llamadas al filtro:
	```java
	@UDALink(name = "getAllIds", linkTo = { 
		@UDALinkAllower(name = "filter") 
	})
	```

- Sustituir el mapeo del método `deleteMultiple` para que use el mismo que el formulario de filtrado configurando el parámetro **deleteAll** para que pueda distinguirlo de la petición de filtrado:
	```java
	@PostMapping(value = "/filter", params = "deleteAll")
	```

- Sustituir el mapeo del método `getClipboardReport` para que use el mismo que el formulario de filtrado configurando el parámetro **clipboardReport** para que pueda distinguirlo de la petición de filtrado:
	```java
	@PostMapping(value = "/filter", params = "clipboardReport")
	```

- Eliminar todos los **@UDALinkAllower** de los métodos de exportación autogenerados porque son innecesarios. Por ejemplo, el de la exportación al portapapeles debería quedar de la siguiente forma:
	```java
	@UDALink(name = "clipboardReport")
	```

- Para la correcta recopilación de las trazas, es necesario revisar en `logback.xml` un par de loggers:

	Renombrar el logger **org.hdiv** a **com.ejie.hdiv** porque se ha realizado un cambio de paquetería:
	```xml
	<logger name="com.ejie.hdiv" level="${log.level.udaTrazas}">
		<appender-ref ref="salidaHdivAppender"/>
	</logger>
	```

	Eliminar el logger **com.hdivsecurity** porque ya no es necesario:
	```xml
	<logger name="com.hdivsecurity" level="${log.level.udaTrazas}">
		<appender-ref ref="salidaHdivAppender"/>
	</logger>
	```

# 3 A tener en cuenta

Tras el cambio a la nueva versión CE, la licencia, el dashboard y la toolbar de Hdiv desaparecen, por lo tanto, se ha de eliminar la invocación del script de carga de la licencia en el script `startWebLogic` del dominio.