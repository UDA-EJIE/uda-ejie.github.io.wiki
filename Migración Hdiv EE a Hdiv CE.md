# 1 Introducción

El código de Hdiv EE (Enterprise Edition - con licencia) utilizado por UDA ha sido incluido en la propia librería x38 de UDA (udaLib), por lo que es necesario llevar a cabo ciertos cambios para migrar a la nueva solución llamada Hdiv CE (Community Edition - sin licencia).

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
	<org.hdiv.ce.version>3.5.2</org.hdiv.ce.version>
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
		<groupId>org.hdiv</groupId>
		<artifactId>hdiv-config</artifactId>
		<version>${org.hdiv.ce.version}</version>
	</dependency>
	<dependency>
		<groupId>org.hdiv</groupId>
		<artifactId>hdiv-core</artifactId>
		<version>${org.hdiv.ce.version}</version>
	</dependency>
	<dependency>
		<groupId>org.hdiv</groupId>
		<artifactId>hdiv-services</artifactId>
		<version>${org.hdiv.ce.version}</version>
	</dependency>
	<dependency>
		<groupId>org.hdiv</groupId>
		<artifactId>hdiv-spring-mvc</artifactId>
		<version>${org.hdiv.ce.version}</version>
	</dependency>
	```
	
	* Añadir `spring-hateoas` como dependencia:
	```xml
	<dependency>
		<groupId>org.springframework.hateoas</groupId>
		<artifactId>spring-hateoas</artifactId>
		<version>0.23.0.RELEASE</version>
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

- En los path variable, añadir la anotación `@TrustAssertion` con la entidad a la que pertecen los parámetors. Si no tiene entidad, usar `NoEntity`:
	```java
	@UDALink(name = "get2", linkTo = { 
			@UDALinkAllower(name = "edit2" ), 
			@UDALinkAllower(name = "remove2" ),
			@UDALinkAllower(name = "filter2") })
	@GetMapping(value = "/{bis}/{id}")
	public @ResponseBody Resource<Usuario2> get2(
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

	Esto también obliga a realizar algunos cambios en el controlador, como añadir un parámetro e incluirlo posteriormente al modelo en caso de no ser `null`, por ejemplo:
	```java
	@UDALink(name = "getTableEditForm", linkTo = {
			@UDALinkAllower(name = "get"),
			@UDALinkAllower(name = "add"),
			@UDALinkAllower(name = "edit"),
			@UDALinkAllower(name = "filter") })
	@PostMapping(value = "/editForm")
	public String getTableEditForm (
			@RequestParam(required = true) String actionType,
			@RequestParam(required = false) String pkValue,
			Model model) {
		model.addAttribute("usuario", new Usuario());
		model.addAttribute("actionType", actionType);
		
		if (pkValue != null) {
			model.addAttribute("pkValue", IdentifiableModelWrapperFactory.getInstance(new Usuario(pkValue)));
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

- Cuando se usa la edición en línea, ya no se envía el parámetro `tableID` porque ahora los formularios deben declarar los campos a enviar, esto provoca que ningún formulario pueda ser genérico como lo había podido ser hasta la versión 5.1.0. En caso de seguir necesitando el envío del parámetro, existe la posibilidad y se encuentra explicado en la [documentación](https://github.com/UDA-EJIE/udaRUP/blob/master/doc/guides/rup.table.inlineEdit.md#propiedades-de-configuraci%C3%B3n).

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

A continuación, un ejemplo de estas configuraciones:
	```java
	// Autocomplete y select
	((EjieEditableValidationConfigurer) validationConfigurer
			.addValidation(".*/autocomplete/remote")
			.rules(Constants.MODIFY_RULE_NAME))
			.setModifyParameter("code");
			
	((EjieEditableValidationConfigurer) validationConfigurer
			.addValidation(".*/autocomplete/remoteEnlazadoProvincia")
			.rules(Constants.MODIFY_RULE_NAME))
			.setModifyParameter("code");
	
	// Combos y select simples
	((EjieEditableValidationConfigurer) validationConfigurer
			.addValidation(".*/patrones/comboSimple/.*")
			.rules(Constants.MODIFY_RULE_NAME))
			.setModifyParameter("code");
			
	((EjieEditableValidationConfigurer) validationConfigurer
			.addValidation(".*/tableComarca/provincia")
			.rules(Constants.MODIFY_RULE_NAME))
			.setModifyParameter("provincia.code");
			
	((EjieEditableValidationConfigurer) validationConfigurer
			.addValidation(".*/tableComarca/comarca")
			.rules(Constants.MODIFY_RULE_NAME))
			.setModifyParameter("comarcaId");
	
	// Combos y select enlazados simples
	((EjieEditableValidationConfigurer) validationConfigurer
			.addValidation(".*/patrones/.*")
			.forParameters("codeProvincia", "codeComarca")
			.rules(Constants.MODIFY_RULE_NAME))
			.setModifyParameter("codeLocalidad");
			
	((EjieEditableValidationConfigurer) validationConfigurer
			.addValidation(".*/patrones/.*")
			.forParameters("codeProvincia")
			.rules(Constants.MODIFY_RULE_NAME))
			.setModifyParameter("codeComarcaLocalidad");
			
	((EjieEditableValidationConfigurer) validationConfigurer
			.addValidation(".*/patrones/.*")
			.rules(Constants.MODIFY_RULE_NAME))
			.setModifyParameter("codeProvincia");
			
	((EjieEditableValidationConfigurer) validationConfigurer
			.addValidation(".*/patrones/.*")
			.rules(Constants.MODIFY_RULE_NAME))
			.setModifyParameter("codeComarca");
	
	// Combos y select enlazados múltiples
	((EjieEditableValidationConfigurer) validationConfigurer
			.addValidation(".*/patrones/.*")
			.forParameters("codeDepartamento", "codeProvincia")
			.rules(Constants.MODIFY_RULE_NAME))
			.setModifyParameter("codeDepartamentoProvincia");
			
	((EjieEditableValidationConfigurer) validationConfigurer
			.addValidation(".*/patrones/.*")
			.rules(Constants.MODIFY_RULE_NAME))
			.setModifyParameter("codeDepartamento");
			
	((EjieEditableValidationConfigurer) validationConfigurer
			.addValidation(".*/patrones/.*")
			.rules(Constants.MODIFY_RULE_NAME))
			.setModifyParameter("codeProvincia");
    ```

- Añadir en los WAR un [nuevo TLD](https://github.com/UDA-EJIE/udaLib/blob/feature/hdiv_opensource/x38ShLibClasses/resources/tld/x38-form.tld) a `/WebContent/WEB-INF/tld/` y **sustituir la URI del taglib form** en todos las JSP e INC que lo usen. Antes las URI tenían el valor `/WEB-INF/tld/spring-form.tld` y ahora deberían contener `/WEB-INF/tld/x38-form.tld`.