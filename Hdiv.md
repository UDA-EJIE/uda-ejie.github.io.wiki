UDA ofrece una librería de seguridad que integra x38 y Hdiv.
En esta wikise detallan los pasos necesarios para su instalación y uso.
Se podrá encontrar más información en la documentación oficial de Hdiv disponible en (apartado library).

<h1>Validaciones</h1>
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

<h1>Instalación de la librería:</h1>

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