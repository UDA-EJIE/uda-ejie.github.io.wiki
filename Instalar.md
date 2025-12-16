La forma más sencilla y rápida para empezar a trabajar y crear aplicaciones rápidamente con ![UDA](https://uda-ejie.github.io/images/imgwikis/uda-mini-micro2.png "UDA") es instalar la última versión del [entorno de desarrollo Eclipse UDA](https://drive.google.com/file/d/1l5zNhnNiQqxthxCb_3MHtZsXLoPx9hif/view) suministrado.

Si se van a realizar desarrollos para el entorno de EJIE-GV se deberá instalar previamente:

- [Runtime Java JDK 11](https://www.oracle.com/es/java/technologies/javase/jdk11-archive-downloads.html)
  - Configurar la variable de entorno `JAVA_HOME`
- [Oracle Weblogic Server 14](https://drive.google.com/file/d/1kPN8TZPfYFAlGb3tMGKQO8nFvlpDCYD8/view) (versión 14.1.1.0.0)
  - Instalar el servidor de aplicaciones
  - Crear un dominio de desarrollo
  - Configurar su integración con XLNetS (sistema de seguridad estándar de EJIE-GV)
- [Apache Maven](https://maven.apache.org/download.cgi)
  - Configurar las variables de entorno `M2_HOME`, `M2_REPO` y el fichero `settings.xml`
- [Asistente de Generación de Código](https://github.com/UDA-EJIE/udaPlugin/releases)
  - Utilizar el ejecutable que contiene el ZIP adjuntado en la release de la versión a usar.

Una vez instalados todos estos elementos se deberá descomprimir el fichero [Eclipse 2024-06](https://drive.google.com/file/d/1l5zNhnNiQqxthxCb_3MHtZsXLoPx9hif/view), ejecutarlo, y seguir los siguientes pasos:

- Activando la perspectiva **"JavaEE"**, dar de alta un nuevo servidor de aplicaciones. En la pestaña **"Servers"**, con botón derecho, activar *"New > Server"*, configurando el **"Oracle Weblogic Server 14"** instalado previamente.
- En la ventana *"Window > Preferences"*:
  - Acceder a *"General > Workspace"*, y establecer el **"Text file encoding"** a **"UTF-8"**
  - Acceder a *"General > Content Types"*. Para los de tipo **"Text"** y pulsando **"Update"**, establecer como **"Default enconding"** el **"UTF-8"**. Repetir este paso para los subtipos **"Java Properties Files"** y **"JSP"**
  - Acceder a *"Web > CSS Files"* y seleccionar el encoding **"ISO 10646/Unicode(UTF-8)"**
  - Acceder a *"Web > HTML Files"* y seleccionar el encoding **"ISO 10646/Unicode(UTF-8)"**
  - Acceder a *"Web > JSP Files"* y seleccionar el encoding **"ISO 10646/Unicode(UTF-8)"**
  - Acceder a *"XML > XML Files"* y seleccionar el encoding **"ISO 10646/Unicode(UTF-8)"**
  - Acceder a *"General > Editors > File Associations"* y activar como editores por defecto (pulsando el botón **"Default"**) para los ficheros **".jsp > JSP Editor"**
  - Acceder a *"Java > Build path > User Libraries"* e importar el fichero [**UDAWLS14Classpath.userlibraries**](https://drive.google.com/file/d/10_SSPKTRC_9_A2WRa--XQy3l3GaPziVd/view) suministrado

También es posible que ya se tengan instalados previamente todos o parte de los componentes necesarios aquí indicados, pero en cualquier caso, se recomienda encarecidamente consultar como guía de instalación, el documento [**"Instalacion\_PC\_local\_WLS14\_proveedores.pdf"**](https://github.com/UDA-EJIE/udaPlugin/blob/master/doc/Instalacion_PC_local_WLS14_proveedores.v1.1.2.pdf).

Para la generación de aplicaciones y código, consultar la guía del nuevo [Asistente de Generación de Código](https://github.com/UDA-EJIE/udaPlugin/blob/master/doc/Gu%C3%ADa%20del%20asistente%20de%20generaci%C3%B3n%20de%20c%C3%B3digo%20de%20UDA.pdf).

En este documento de instalación , se explica también como configurar la librería de weblogic system libraries.

Si se va a utilizar ![UDA](https://uda-ejie.github.io/images/imgwikis/uda-mini-micro2.png "UDA") en un entorno distinto al de EJIE-GV se recomienda adaptar las plantillas suministradas a su contenedor de aplicaciones.