En esta sección iremos indicando como mantenerse actualizado con las últimas versiones disponibles de los componentes de <img src='https://uda-ejie.github.io/images/imgwikis/uda-mini-micro2.png' />, es decir, cuando ya se dispone de una aplicación generada, y se desea incorporar las últimas actualizaciones.

**Para el proceso de actualización dan por sentados los siguientes supuestos**:
* La actualización se realiza sobre una aplicación con la versión 3.0.0 de RUP. La actualización directa desde versiones anteriores no ha sido probada por lo que es posible que pueda darse la necesidad de realizar modificaciones extras.
* Los ficheros originales de RUP no han sido modificados.

Si lo que buscas es información sobre como mantener tu entorno de desarrollo actualizado, debes consultar la sección [Instalar](https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Instalar).
  
***

### v3.7.2 (2-Mayo-2019)

Para actualizar una aplicación UDA a la versión v3.7.2 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup-v3.7.2.zip](https://docs.google.com/uc?authuser=0&id=1GdCqkDYIW-ap4xiN8-N9HvZAc-_Fvdg4&export=download).

	* NOTA: 
	En el componente rup_table se han modificado los enlaces por botones.
	Se sustituye: 
	- Enlace cancelar: id del componente + " _detail_link_cancel"
	- Enlace limpiar: id del componente + " _filter_cleanLink"

	Por 
	- Botón cancelar: id del componente + "_detail_button_cancel"
	- Botón limpiar: id del componente + "_filter_cleanButton" 
	

**_Para hacer uso del componente rup_table responsive_**, en el fichero `codappStatics\WebContent\codapp\scripts\codappNombre\vista.js` 

	Sustituir: 
	     $("#vista").rup_table({

	Por:
	     $("#vista").rup_datatable({


#### Templates

Para generar código correspondiente a la versión v3.7.2 de UDA mediante el plugin de generación de código de UDA se deberán actualizar las [templates](https://docs.google.com/uc?authuser=0&id=1AeQuKjiiqvSeoS6-b2dtj7q5brSmx0sa&export=download).

***

### v3.7.1 (23-Abril-2019)

Para actualizar una aplicación UDA a la versión v3.7.1 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup-v3.7.1.zip](https://docs.google.com/uc?authuser=0&id=1BIoCgQNE0-2nP4y9ZoV0LkWsTMUphqEg&export=download).

	* NOTA: 
	En el componente rup_table se han modificado los enlaces por botones.
	Se sustituye: 
	- Enlace cancelar: id del componente + " _detail_link_cancel"
	- Enlace limpiar: id del componente + " _filter_cleanLink"

	Por 
	- Botón cancelar: id del componente + "_detail_button_cancel"
	- Botón limpiar: id del componente + "_filter_cleanButton" 
	

**_Para hacer uso del componente rup_table responsive_**, en el fichero `codappStatics\WebContent\codapp\scripts\codappNombre\vista.js` 

	Sustituir: 
	     $("#vista").rup_table({

	Por:
	     $("#vista").rup_datatable({


#### Templates y plugin

Para generar código correspondiente a la versión v3.7.1 de UDA mediante el plugin de generación de código de UDA se deberán actualizar las [templates](https://docs.google.com/uc?authuser=0&id=1IktoSEROPpdKFisz-ydbeYIZvo_tT62S&export=download) y también la versión del plugin instalada en el [Eclipse NEON](https://docs.google.com/uc?authuser=0&id=1UyWU1HUqWXN-AgjN8adbug-uJaxErwM5&export=download).


#### Actualizar la versión de x38:

Para actualizar la librería habrá que descargar la [nueva versión de x38](https://docs.google.com/uc?authuser=0&id=1Qrb-D_FW5sCQs44gIlyUFBKwzlOgcDla&export=download) y seguir los siguientes pasos:

* Actualizar fichero ```pom.xml```

```xml
<properties>
		<org.springframework.version>3.2.17.RELEASE</org.springframework.version>
		<org.springframework.security.version>3.2.9.RELEASE</org.springframework.security.version>
		<org.logback.version>1.1.7</org.logback.version>
		<org.slf4j.version>1.7.21</org.slf4j.version>
		<com.ejie.x38.version>3.7.1-RELEASE</com.ejie.x38.version>
</properties>
```

* Abre el build.xml del proyecto xxxEAR con el editor ant (botón derecho sobre el fichero, Open With>Ant Editor)

* Ejecuta la tarea mavenRunDependencies (botón derecho sobre la tarea, Run As>Ant Build) actualizando las nuevas librerías xxxEAR\APP_INF\lib

* Sobre el proyecto xxxEAR pulsa F5 (Refresh)

* Borra versión o versiones anteriores, en caso de que permanezca alguna.



***

### v3.7.0 (28-Febrero-2019)

Para actualizar una aplicación UDA a la versión v3.7.0 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup-v3.7.0.zip](https://docs.google.com/uc?authuser=0&id=1264jzYH-flt3z3nJ2fFGBFe_89IEKWCY&export=download).

	* NOTA: 
	En el componente rup_table se han modificado los enlaces por botones.
	Se sustituye: 
	- Enlace cancelar: id del componente + " _detail_link_cancel"
	- Enlace limpiar: id del componente + " _filter_cleanLink"

	Por 
	- Botón cancelar: id del componente + "_detail_button_cancel"
	- Botón limpiar: id del componente + "_filter_cleanButton" 
	

**_Para hacer uso del componente rup_table responsive_**, en el fichero `codappStatics\WebContent\codapp\scripts\codappNombre\vista.js` 

	Sustituir: 
	     $("#vista").rup_table({

	Por:
	     $("#vista").rup_datatable({


#### Templates

Para generar código correspondiente a la versión v3.7.0 de UDA mediante el plugin de generación de código de UDA se deberán actualizar las [templates](https://docs.google.com/uc?authuser=0&id=1W-ulDV1O-aj4CwGNEdGMq1sg_7DWVH_I&export=download).

#### Actualizar la versión de x38:

Para actualizar la librería habrá que descargar la [nueva versión de x38](https://docs.google.com/uc?authuser=0&id=172gtjOPGXZh9rL4ayW65O2K8gpjGEwkO&export=download) y seguir los siguientes pasos:

* Actualizar fichero ```pom.xml```

```xml
<properties>
		<org.springframework.version>3.2.17.RELEASE</org.springframework.version>
		<org.springframework.security.version>3.2.9.RELEASE</org.springframework.security.version>
		<org.logback.version>1.1.7</org.logback.version>
		<org.slf4j.version>1.7.21</org.slf4j.version>
		<com.ejie.x38.version>3.7.0-RELEASE</com.ejie.x38.version>
</properties>
```

* Abre el build.xml del proyecto xxxEAR con el editor ant (botón derecho sobre el fichero, Open With>Ant Editor)

* Ejecuta la tarea mavenRunDependencies (botón derecho sobre la tarea, Run As>Ant Build) actualizando las nuevas librerías xxxEAR\APP_INF\lib

* Sobre el proyecto xxxEAR pulsa F5 (Refresh)

* Borra versión o versiones anteriores, en caso de que permanezca alguna.
  
***

### v3.6.0 (19-Noviembre-2018)

Para actualizar una aplicación UDA a la versión v3.6.0 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup-v3.6.0.zip](https://docs.google.com/uc?authuser=0&id=1bwVe2uyVWCKO4PEUKg-f8bZJtB6No6Fu&export=download).

	* NOTA: 
	En el componente rup_table se han modificado los enlaces por botones.
	Se sustituye: 
	- Enlace cancelar: id del componente + " _detail_link_cancel"
	- Enlace limpiar: id del componente + " _filter_cleanLink"

	Por 
	- Botón cancelar: id del componente + "_detail_button_cancel"
	- Botón limpiar: id del componente + "_filter_cleanButton" 
	

**_Para hacer uso del componente rup_table responsive_**, en el fichero `codappStatics\WebContent\codapp\scripts\codappNombre\vista.js` 

	Sustituir: 
	     $("#vista").rup_table({

	Por:
	     $("#vista").rup_datatable({


#### Templates

Para generar código correspondiente a la versión v3.6.0 de UDA mediante el plugin de generación de código de UDA se deberán actualizar las [templates](https://docs.google.com/uc?authuser=0&id=12rhPeGp_W724pd7BONxM-Vw-ysX7yM7a&export=download).

#### Actualizar la versión de x38:

Para actualizar la librería habrá que descargar la [nueva versión de x38](https://docs.google.com/uc?authuser=0&id=1WzAsSWYH6coQvk3dTeQLocD_xHwZTBFR&export=download) o utilizar el [repositorio Maven](https://docs.google.com/uc?authuser=0&id=1rhXb6FJp4qyJoUgEI7pjrKSi6Gj9o7RR&export=download) y seguir los siguientes pasos:

* Actualizar fichero ```pom.xml```

```xml
<properties>
		<org.springframework.version>3.2.17.RELEASE</org.springframework.version>
		<org.springframework.security.version>3.2.9.RELEASE</org.springframework.security.version>
		<org.logback.version>1.1.7</org.logback.version>
		<org.slf4j.version>1.7.21</org.slf4j.version>
		<com.ejie.x38.version>3.6.0-RELEASE</com.ejie.x38.version>
</properties>
```

* Abre el build.xml del proyecto xxxEAR con el editor ant (botón derecho sobre el fichero, Open With>Ant Editor)

* Ejecuta la tarea mavenRunDependencies (botón derecho sobre la tarea, Run As>Ant Build) actualizando las nuevas librerías xxxEAR\APP_INF\lib

* Sobre el proyecto xxxEAR pulsa F5 (Refresh)

* Borra versión o versiones anteriores, en caso de que permanezca alguna.
  
***

### v3.5.0 (7-Julio-2018)

Para actualizar una aplicación UDA a la versión v3.5.0 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup-v3.5.0.zip](https://docs.google.com/uc?authuser=0&id=1be2JUA513Pckj-hg1qfEulqEJYLzfGGr&export=download).

#### Templates

Para generar código correspondiente a la versión v3.5.0 de UDA mediante el plugin de generación de código de UDA se deberán actualizar las [templates](https://docs.google.com/uc?authuser=0&id=1B-1_YviZc-zn9a5zP4W2JotjaM--XTWM&export=download) y el [plugin UDA](https://docs.google.com/uc?authuser=0&id=15zIsIx3eAWc--S4XrZRsUsXLvmBDTgc3&export=download).

	NOTA: Desde esta versión el formulario de filtrado del componente rup_table se genera desde el plugin UDA como jsp independiente.
		<codApp>NombreWar
			|-WebContent
				|-WEB-INF
					|-views
						|-vista
							vista.jsp
							vista-includes.jsp
							|-includes
								vistaEdit.jsp
								vistaFilterForm.jsp


#### Actualizar la versión de x38:

Para actualizar la librería habrá que descargar la [nueva versión de x38](https://docs.google.com/uc?authuser=0&id=1ESo7VG0yL1tgtG0BlL_p0M66COTggeti&export=download) o utilizar el [repositorio Maven](https://docs.google.com/uc?authuser=0&id=1o3erMRkm0RQyvX1txHV2mh4ymNGlci82&export=download) y seguir los siguientes pasos:

* Actualizar fichero ```pom.xml```

```xml
<properties>
		<org.springframework.version>3.2.17.RELEASE</org.springframework.version>
		<org.springframework.security.version>3.2.9.RELEASE</org.springframework.security.version>
		<org.logback.version>1.1.7</org.logback.version>
		<org.slf4j.version>1.7.21</org.slf4j.version>
		<com.ejie.x38.version>3.5.0-RELEASE</com.ejie.x38.version>
</properties>
```

* Abre el build.xml del proyecto xxxEAR con el editor ant (botón derecho sobre el fichero, Open With>Ant Editor)

* Ejecuta la tarea mavenRunDependencies (botón derecho sobre la tarea, Run As>Ant Build) actualizando las nuevas librerías xxxEAR\APP_INF\lib

* Sobre el proyecto xxxEAR pulsa F5 (Refresh)

* Borra versión o versiones anteriores, en caso de que permanezca alguna.
  
***

### v3.4.0 (7-Mayo-2018)

Para actualizar una aplicación UDA a la versión v3.4.0 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup-v3.4.0.zip](https://docs.google.com/uc?authuser=0&id=1qwoaCZO7L4xmEpcPxO-3mermY5bfXrhj&export=download).

#### Templates

Para generar código correspondiente a la versión v3.4.0 de UDA mediante el plugin de generación de código de UDA se deberán actualizar las [templates](https://docs.google.com/uc?authuser=0&id=19lkTP5bmWHIPVuG7TYHzgT87R2qRu-TH&export=download) y el plugin UDA.

#### Actualizar la versión de x38:

Para actualizar la librería habrá que descargar la [nueva versión de x38](https://docs.google.com/uc?authuser=0&id=1PoD96I7b6F0fG_9uQY70OGPyp6lOsZqQ&export=download) o utilizar el [repositorio Maven](https://docs.google.com/uc?authuser=0&id=1ZYopeu7LM_FTIL-tNdq4sTRSEE1U2d5o&export=download) y seguir los siguientes pasos:

* Actualizar fichero ```pom.xml```

```xml
<properties>
		<org.springframework.version>3.2.17.RELEASE</org.springframework.version>
		<org.springframework.security.version>3.2.9.RELEASE</org.springframework.security.version>
		<org.logback.version>1.1.7</org.logback.version>
		<org.slf4j.version>1.7.21</org.slf4j.version>
		<com.ejie.x38.version>3.4.0-RELEASE</com.ejie.x38.version>
</properties>
```

* Abre el build.xml del proyecto xxxEAR con el editor ant (botón derecho sobre el fichero, Open With>Ant Editor)

* Ejecuta la tarea mavenRunDependencies (botón derecho sobre la tarea, Run As>Ant Build) actualizando las nuevas librerías xxxEAR\APP_INF\lib

* Sobre el proyecto xxxEAR pulsa F5 (Refresh)

* Borra versión o versiones anteriores, en caso de que permanezca alguna.
  
***

### v3.3.0 (15-Enero-2018)

Para actualizar una aplicación UDA a la versión v3.3.0 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup-v3.3.0.zip](https://github.com/UDA-EJIE/udaRUP/releases/download/v3.3.0/rup-v3.3.0.zip).

#### Templates

Para generar código correspondiente a la versión v3.3.0 de UDA mediante el plugin de generación de código de UDA se deberán actualizar las [templates](https://github.com/UDA-EJIE/udaTemplates/releases/download/v3.3.0/templates-v3.3.0.zip).

#### Actualizar la versión de x38:

Para actualizar la versión de la librería de x38 se deberán seguir los siguientes pasos:

* Actualizar fichero ```pom.xml```

```xml
<properties>
		<org.springframework.version>3.2.17.RELEASE</org.springframework.version>
		<org.springframework.security.version>3.2.9.RELEASE</org.springframework.security.version>
		<org.logback.version>1.1.7</org.logback.version>
		<org.slf4j.version>1.7.21</org.slf4j.version>
		<com.ejie.x38.version>3.3.0-RELEASE</com.ejie.x38.version>
</properties>
```

* Abre el build.xml del proyecto xxxEAR con el editor ant (botón derecho sobre el fichero, Open With>Ant Editor)

* Ejecuta la tarea mavenRunDependencies (botón derecho sobre la tarea, Run As>Ant Build) actualizando las nuevas librerías xxxEAR\APP_INF\lib

* Sobre el proyecto xxxEAR pulsa F5 (Refresh)

* Borra versión o versiones anteriores, en caso de que permanezca alguna.
  
***

### v3.2.0 (26-Octubre-2017)

Para actualizar una aplicación UDA a la versión v3.2.0 se deben realizar las siguientes modificaciones.

#### Componentes RUP

Se debe sustituir la carpeta ```xxxStatics\WebContent\rup``` por la carpeta incluida en el fichero [rup-v3.2.0.zip](https://github.com/UDA-EJIE/udaRUP/releases/download/v3.2.0/rup-v3.2.0.zip).

#### Templates

Para generar código correspondiente a la versión v3.2.0 de UDA mediante el plugin de generación de código de UDA se deberán actualizar las [templates](https://github.com/UDA-EJIE/udaTemplates/releases/download/v3.2.0/templates-v3.2.0.zip).

#### Actualizar la versión de x38:

Para actualizar la versión de la librería de x38 se deberán seguir los siguientes pasos:

* Actualizar fichero ```pom.xml```

```xml
<properties>
		<org.springframework.version>3.2.17.RELEASE</org.springframework.version>
		<org.springframework.security.version>3.2.9.RELEASE</org.springframework.security.version>
		<org.logback.version>1.1.7</org.logback.version>
		<org.slf4j.version>1.7.21</org.slf4j.version>
		<com.ejie.x38.version>3.2.0-RELEASE</com.ejie.x38.version>
</properties>
```

* Abre el build.xml del proyecto xxxEAR con el editor ant (botón derecho sobre el fichero, Open With>Ant Editor)

* Ejecuta la tarea mavenRunDependencies (botón derecho sobre la tarea, Run As>Ant Build) actualizando las nuevas librerías xxxEAR\APP_INF\lib

* Sobre el proyecto xxxEAR pulsa F5 (Refresh)

* Borra versión o versiones anteriores, en caso de que permanezca alguna.
  
***

### v3.1.1 (11-Octubre-2017)

La actualización de esta versión implica únicamente modificar las plantillas de generación de código.

* [Plantillas (v3.1.1)](https://docs.google.com/uc?authuser=0&id=0B2jWuJHnBpz_akR2eGFWZE0tOUE&export=download), o si lo prefieres el [Eclipse NEON UDA (v3.1.1)](https://docs.google.com/uc?authuser=0&id=0B2jWuJHnBpz_aTQ5NzhmZXItNnc&export=download)</a> completo. 
  
***

### v3.1.0 (1-Junio-2017)

La actualización a esta versión se describe de forma detallada en este [documento](https://github.com/UDA-EJIE/udaRUP/tree/master/doc/UPGRADE.md).
  
***

### v3.0.1 (27-Marzo-2017)

**Para modificar la versión de los componentes RUP**
* Cambiar la carpeta <code>xxxStatics\WebContent</code>\rup por la carpeta incluida en el fichero [rup-v3.0.1.zip](https://docs.google.com/uc?authuser=0&id=0B2jWuJHnBpz_cG93aFF3WW1tbFE&export=download)


* No olvides actualizar las [Plantillas (v3.1.0)](https://docs.google.com/uc?authuser=0&id=0B2jWuJHnBpz_MXJyM1hlX1FFU1U&export=download), o si lo prefieres el [Eclipse NEON UDA (v3.1.0)](https://docs.google.com/uc?authuser=0&id=0B2jWuJHnBpz_ZWZ0RG1jRW5sNVk&export=download)</a> completo.
