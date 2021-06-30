UDA ofrece una librería de seguridad que integra x38 y Hdiv.
En esta wikise detallan los pasos necesarios para su instalación y uso.
Se podrá encontrar más información en la documentación oficial de Hdiv disponible en (apartado library).

<h1>1  Validaciones</h1>
La librería de Hdiv realiza tres tipos de validaciones:
<ul>
 <li>• Control de acceso</li>
 <li>• Validaciones de editables</li>
 <li>• Validaciones de integridad</li>
</ul>


La configuración de seguridad se podrá modificar desde la consola modificada teniendo esta prioridad sobre la definida en la propia aplicación.

<h2>1.1  Control de acceso</h2>
Se trata de determinar qué URLs quedan accesibles para el usuario.
Por defecto ninguna URL será permitida a no ser que se habilite desde la parte servidora de la aplicación.
Más adelante se muestra cómo habilitar los accesos.

<h2>1.2  Validación de editables</h2>
Se trata de validar los datos enviados en campos de texto.
Existe una validación por defecto que podrá ser completada por el desarrollador.

<h2>1.3  Validación de integridad</h2>
Se trata de validar los datos enviados en campos de texto.
Existe una validación por defecto que podrá ser completada por el desarrollador.

<h1>2  Instalación de la librería:</h1>

-La librería de Hdiv forma parte de la x38 >=5.x. Se cargarán las dependencias necesarias al hacer uso de la x38.

El los proyectos web (WAR):

-Añadir el listener y el filtro de Hdiv en el web.xml
El filtro debe ser el primero en registrarse. Para ello se situará por delante del filtro de UDA.

***
```xml
<!-- Hdiv Init Listener -->
<listener>
  <listener-class>org.hdiv.listener.InitListener</listener-class>
</listener>
<!-- Hdiv Validator Filter -->
<filter>
  <filter-name>ValidatorFilter</filter-name>
  <filter-class>org.hdiv.filter.ValidatorFilter</filter-class>
</filter>
<filter-mapping>
  <filter-name>ValidatorFilter</filter-name>
  <url-pattern>/*</url-pattern>
</filter-mapping>
```
***

-Añadir una clase de configuración que extienda de la clase UDA4HdivConfigurerAdapter.
Un ejemplo básico sería el siguiente:

```java
@Configuration
public class UDA4HdivConfig extends UDA4HdivConfigurerAdapter {
 @Override
 protected String getHomePage() {
   return "/";
 }
 @Override
 protected String getLoginPage() {
   return "/loginPage";
 }
 protected String getDashboardUser() {
   return "dashboard-admin";
 }
 protected String getDashboardPass() {
   return "password";
 }
 @Override
 public void addCustomExclusions(final ExclusionRegistry registry) {
 }
 @Override
 public void addCustomRules(final RuleRegistry registry) {
 }
 @Override
 public void customConfigureEditableValidation(final ValidationConfigurer validationConfigurer) {
 }
}
```

Más adelante en el punto 6 se explicará con más detalle la configuración de la librería.

En el método "getHomePage" se establecerá la URL por la que se accede a la aplicación.

En "getLoginPage" se especifica la URL de la página de login.

En "getDashboardUser" y "getDashboardPass" se especifica el usuario y contraseña de acceso al dashboard de Hdiv. En este dashboard se muestra la información de seguridad relativa a la aplicación.

Para acceder a esta vista de información:
{appContextPath}/hdiv-services/dashboard

Para añadir exclusiones de validación se hará uso del método "addCustomExclusions".

Si se necesitan crear nuevas reglas de validación, se hará uso del método "addCustomRules". Aquí se especificará un nombre de validación y los patrones aceptados y/o rechazados.

Un ejemplo de validación en la que se aceptan únicamente valores numéricos sería:
```java
registry.addRule("numerico").acceptedPattern("^[0-9]+$");
```

Para asignar las reglas existentes a URLs o parámetros se hará uso de customConfigureEditableValidation.

Un ejemplo de asignación de la regla de valores booleanos sería el siguiente:
```java
validationConfigurer
.addValidation("/.*")
.forParameters("parameter.name")
.rules("boolean")
.target(ValidationTargetType.CLIENT_PARAMETERS);

```
El atributo CLIENT_PARAMETERS se refiere a parámetros creados directamente en el cliente sin ser enviados desde el servidor (javascript).

-Cambiar el archivo mvc-config.xml para que el base scan encuentre el archivo de configuración.

<h1>3  Habilitar acceso</h1>
Para permitir el acceso a URLs será necesario que estas estén creadas mediante el tag de spring spring:url o permitidas desde el controlador. 
El método aconsejado es mediante el tag de spring, siendo la habilitación desde el controlador el método utilizado para URLs creadas en cliente (javascript).

Las peticiones realizadas a URLs no generadas de las siguientes maneras serán bloqueadas.

<h2>3.1 Spring:url </h2>
Esta forma de generar las URLs hace que el servidor sea el encargado de crearlas y de registrarlas.
En las URLs se añadirá un parámetro de seguridad encargado de identificar el enlace.

Incorrecta:
```jsp
<a class="nav-link" href="/appContext/url">
```
Adecuada:
```jsp
<spring:url value="/url" var="url"/>
<a class="nav-link" href=${url}>
```

Las URLs que coinciden con el siguiente listado están excluidas de validación en la configuración de la librería, y por lo tanto no requieren del tag de spring.
```
/scripts/.*, /styles/.*, /fonts/.*, /error, /*.gif
```

<h2>3.2 Link allower </h2>

Se ha implementado una herramienta que permite habilitar URLs desde el controlador:
@UDALink.

Esta herramienta se utiliza en forma de anotación.
Consta de dos partes, identificación del link y accesos permitidos.

Al acceder al método del controlador con esta anotación, se habilitará el acceso a los links definidos en linkTo.

Por ejemplo, un método anotado de la siguiente manera permite el acceso a las peticiones de los métodos marcados como UDALink “edit” y “remove”.

```java
@UDALink(name = "get", linkTo = {@UDALinkAllower(name = "edit" ), @UDALinkAllower(name = "remove" )})
```

Una condición para el uso de esta anotación, es que en el caso de existir path variables en el mapping de los métodos a habilitar, el nombre de las path variables debe coincidir con el nombre de atributo del objeto enviado en la response.
Solo se permitirá el acceso a los métodos que coincida esta regla, es decir, siguiendo con el ejemplo anterior no se podrá editar o eliminar ningún objeto que no haya sido devuelto en el método con nombre “get”.

```java
@UDALink(name = "remove")
@RequestMapping(value = "/{id}", method = RequestMethod.DELETE)
```

El atributo id debe existir en el objeto devuelto por el método “get”.

Si el método al que se quiere dar acceso se encuentra en otro controlador, se hara uso de el atributo “linkClass” de la anotación UDALinkAllower dentro de UDALink.

```java
@UDALink(name = "get",
linkTo = {@UDALinkAllower(name = "edit",
linkClass = CustomOtherController.class) })
```

Hay casos en los que no todas las entidades devueltas por el método del controlador deben tener acceso a los links anotados.
Para discriminar parte de estos recursos se hará uso del atributo “allower”.

```java
@UDALink(name = "get",
linkTo = {@UDALinkAllower(name = "edit",
allower = CustomController.class) })
```

Este atributo define la clase en la que se encuentra el predicado con la lógica de clasificación.
El predicado debe ser un método público y estático que devuelva un pbjeto de tipo LinkPredicate<Tipo_De_Entidad> con la implementación del método “test”.
El método test recibe el objeto ”LinkInfo“ como parámetro.

```java
public class LinkInfo<T> {
 private final String linkId;
 private final T entity;
 private final HttpServletRequest request;
}
```

A continuación se muestra un ejemplo de implementación:

```java
public static LinkPredicate<Entidad> getEntidadLinkPredicate() {
 return new LinkPredicate<Entidad>() {
  @Override
  public boolean test(LinkInfo<Entidad> linkInfo) {
   return !linkInfo.getEntity().isClosed();
  }
 };
}
```
<h1>4  Envío de datos</h1>
El envío de datos al servidor será de dos tipos:
<ul>
<li>• Formularios con tags de Spring</li>
<li>• Peticiones tipo REST</li>
<ul>