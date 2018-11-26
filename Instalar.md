La forma más sencilla y rápida para empezar a trabajar y crear aplicaciones rápidamente con <img src='https://uda-ejie.github.io/images/imgwikis/uda-mini-micro2.png' /> es instalar la última versión del entorno de desarrollo Eclipse Helios UDA suministrado, el cual ya contiene todos los plugins necesarios, así como las plantillas de generación de código, además, **siempre actualizados**.

Si se van a realizar desarrollos para el entorno de EJIE-GV se deberá instalar previamente:

* Oracle Weblogic Server 11g
  * Instalar el servidor de aplicaciones
  * Crear un dominio de desarrollo
  * Configurar su integración con XLNets (sistema de seguridad estándar de EJIE-GV)


* <a href='http://maven.apache.org/' target="_blank">Apache Maven</a> versión 2.0.9 o superior
  * Configurar las variables de entorno M2_HOME, M2_REPO y el fichero settings.xml
  * Descomprimir el [repositorio suministrado](https://docs.google.com/uc?authuser=0&id=1rhXb6FJp4qyJoUgEI7pjrKSi6Gj9o7RR&export=download), el cual además de contener la librería de utilidades de <img src='https://uda-ejie.github.io/images/imgwikis/uda-mini-micro2.png' /> [x38ShLibClasses](https://docs.google.com/uc?authuser=0&id=1WzAsSWYH6coQvk3dTeQLocD_xHwZTBFR&export=download) y de XLNetS, evitará la descarga de todas las librerías necesarias desde Internet


* [Librerías de infraestructura](https://docs.google.com/uc?authuser=0&id=0B2jWuJHnBpz_V2NuX0FtY3ItRUk&export=download), necesarias para el correcto funcionamiento de Eclipse. Es suficiente con descomprimir el fichero [usr.rar](https://docs.google.com/uc?authuser=0&id=0B2jWuJHnBpz_V2NuX0FtY3ItRUk&export=download) en la unidad de disco seleccionada


Una vez instalados todos estos elementos se deberá descomprimir el fichero que contiene el Eclipse, [Neon UDA](https://docs.google.com/uc?authuser=0&id=1hIhjCDo1Gn17KNrcpW9rXSKtIpm8pxi8&export=download), ejecutar Eclipse, y seguir los siguientes pasos:
* Activando la perspectiva "JavaEE", dar de alta un nuevo servidor de aplicaciones. En la pestaña "Servers", con botón derecho, activar "New>Server", configurando el "Oracle Weblogic Server 11g" instalado previamente.
* En la ventana "Window>Preferences":

  * Acceder a "General>Workspace", y establecer el "Text file encoding" a "UTF-8"
  * Acceder a "General>Content Types". Para los de tipo "Text" y pulsando "Update", establecer como "Default enconding" el "UTF-8". Repetir este paso para los subtipos "Java Properties Files" y "JSP"
  * Acceder a "Web>CSS Files" y seleccionar el encoding "ISO 10646/Unicode(UTF-8)"
  * Acceder a "Web>HTML Files" y seleccionar el encoding "ISO 10646/Unicode(UTF-8)"
  * Acceder a "Web>JSP Files" y seleccionar el encoding "ISO 10646/Unicode(UTF-8)"
  * Acceder a "XML>XML Files" y seleccionar el encoding "ISO 10646/Unicode(UTF-8)"
  * Acceder a "General>Editors>File Associations" y activar como editores por defecto (pulsando botón "Default") para los ficheros ".jsp > JSP Editor"
  * Acceder a "Java>Build path>User Libraries" e importar el fichero [UDAWLS11Classpath.userlibraries](https://docs.google.com/uc?authuser=0&id=0B2jWuJHnBpz_aXVOT0xuUFBBV1E&export=download) suministrado
  * Acceder a "UDA" para configurar el path que contiene las plantillas, "ECLIPSE_HOME\templates", y marcar la casilla "Desarrollo para EJIE"


También es posible que ya se tengan instalados previamente todos o parte de los componentes necesarios aquí indicados, pero en cualquier caso, se recomienda encarecidamente consultar como guía de instalación, el documento ["Instalacion\_PC\_local\_WLS11\_proveedores.pdf"](https://docs.google.com/uc?authuser=0&id=0B2jWuJHnBpz_b0VWazJGaW9PUk0&export=download).

En el caso de que solo quiera instalar el [plugin UDA](https://docs.google.com/uc?authuser=0&id=15zIsIx3eAWc--S4XrZRsUsXLvmBDTgc3&export=download) en Eclipse, deberá realizar los siguientes pasos:<br>

1. **Desinstalar la versión previa del plugin** realizando las siguientes acciones:

   En Eclipse "Help > About Eclipse Platform > Installation Details" y en la pestaña "Installed Software" seleccionar **com.ejie.uda.feature (provider EJIE)**, y desinstalar. Eclipse solicitará reiniciarse para eliminar todos los ficheros.

   Eliminar manualmente los ficheros del plugin y la feature de la ruta:
   - ECLIPSE_HOME\features\com.ejie.uda.feature_XXX
   - ECLIPSE_HOME\plugins\com.ejie.uda_XXX.jar


2. **Instalar la nueva versión del [plugin UDA](https://docs.google.com/uc?authuser=0&id=15zIsIx3eAWc--S4XrZRsUsXLvmBDTgc3&export=download)** para lo que se debe descargar y descomprimir en una ubicación temporal para proceder a su instalación.

   En "Eclipse>Window>Preferences>Available Software Site", crear un site que referencie la ubicación temporal e instalarlo desde "Eclipse>Help>Install New Software", seleccionándolo. Eclipse solicitará reiniciarse para crear correctamente todos los ficheros.

3. **Actualizar las [plantillas de generación de código](https://docs.google.com/uc?authuser=0&id=12rhPeGp_W724pd7BONxM-Vw-ysX7yM7a&export=download)** descargándolas y almacenándolas en el directorio templates bajo "ECLIPSE_HOME".
  NOTA: Se recomienda borrar la carpeta "ECLIPSE_HOME\templates\" para garantizar la  correcta eliminación de las plantillas anteriores.


Además recuerde que deberá instalar también:<br>
* Las [extensiones de Hibernate Tools](https://docs.google.com/uc?authuser=0&id=0B2jWuJHnBpz_d25mUE9USjdPTUE&export=download)
* La librería [x38ShLibClasses-x.x.x.jar](https://docs.google.com/uc?authuser=0&id=1WzAsSWYH6coQvk3dTeQLocD_xHwZTBFR&export=download)


Si se va a utilizar <img src='https://uda-ejie.github.io/images/imgwikis/uda-mini-micro2.png' /> en un entorno distinto al de EJIE-GV se recomienda adaptar las plantillas suministradas a su contenedor preferido.
