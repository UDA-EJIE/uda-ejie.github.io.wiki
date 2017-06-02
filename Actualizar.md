En esta sección iremos indicando como mantenerse actualizado con las últimas versiones disponibles de los componentes de <img src='https://uda-ejie.github.io/images/imgwikis/uda-mini-micro2.png' />, es decir, cuando ya se dispone de una aplicación generada, y se desea incorporar las últimas actualizaciones.

**Para el proceso de actualización dan por sentados los siguientes supuestos**:
* La actualización se realiza sobre una aplicación con la versión 3.0.0 de RUP. La actualización directa desde versiones anteriores no ha sido probada por lo que es posible que pueda darse la necesidad de realizar modificaciones extras.
* Los ficheros originales de RUP no han sido modificados.

Si lo que buscas es información sobre como mantener tu entorno de desarrollo actualizado, debes consultar la sección [Instalar](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Instalar).

### v3.1.0 (1-Junio-2017)

**Para modificar la versión de los componentes RUP**
* Cambiar la carpeta `xxxStatics\WebContent\`rup por la carpeta incluida en el fichero [rup-v3.1.0.zip](https://docs.google.com/uc?authuser=0&id=0B2jWuJHnBpz_eHF1LTladF95ZDQ&export=download)

* Actualizar la versión de x38:

  `<dependency>
  	<org.springframework.version>3.1.2.RELEASE</org.springframework.version>
  	<org.springframework.security.version>3.1.2.RELEASE</org.springframework.security.version>
  	<org.logback.version&gt;1.0.6</org.logback.version>
  	<org.slf4j.version&gt;1.6.6</org.slf4j.version>
    <com.ejie.x38.version>2.4.9-RELEASE</com.ejie.x38.version>
  </dependency>`

* Abre el `build.xml` del proyecto `xxxEAR` con el editor ant (botón derecho sobre el fichero, _Open With>Ant Editor_)
* Ejecuta la tarea _mavenRunDependencies_ (botón derecho sobre la tarea, _Run As>Ant Build_) actualizando las nuevas librerías `xxxEAR\APP_INF\lib`
* Sobre el proyecto `xxxEAR` pulsa F5 (_Refresh_)
* Borra versión o versiones anteriores, en caso de que permanezca alguna



### v3.0.1 (27-Marzo-2017)

**Para modificar la versión de los componentes RUP**
* Cambiar la carpeta <code>xxxStatics\WebContent</code>\rup por la carpeta incluida en el fichero [rup-v3.0.1.zip](https://docs.google.com/uc?authuser=0&id=0B2jWuJHnBpz_cG93aFF3WW1tbFE&export=download)


* No olvides actualizar las [Plantillas (v3.1.0)](https://docs.google.com/uc?authuser=0&id=0B2jWuJHnBpz_MXJyM1hlX1FFU1U&export=download), o si lo prefieres el [Eclipse NEON UDA (v3.1.0)](https://docs.google.com/uc?authuser=0&id=0B2jWuJHnBpz_ZWZ0RG1jRW5sNVk&export=download)</a> completo.
