_[English version](http://translate.google.es/translate?sl=es&tl=en&js=n&prev=_t&hl=es&ie=UTF-8&u=https%3A%2F%2Fgithub.com%2Fsergisu%2Fcac%2Fwiki%2FComponentes)_

<p>
A continuación se describen las piezas que componen <img src='https://github.com/UDA-EJIE/uda-ejie.github.io/blob/gh-pages/images/imgwikis/uda-mini-micro2.png' />. En algunos casos son componentes software en otros son guías y recomendaciones técnicas, pero la integración de todos ellos contribuye a la generación automática de código Java observando los estándares de desarrollo de <a href='http://www.ejie.eus/' target="_blank">Ejie</a>.<br>
Puedes ver en funcionamiento los <a href='http://www.ejie.eus/x21aPilotoPatronesWar/' target="_blank">componentes que ofrece UDA</a>.
</p>

<h4>Arquitectura</h4>
<img src='https://github.com/UDA-EJIE/uda-ejie.github.io/blob/gh-pages/images/imgwikis/uda-mini-micro2.png' /> <a href='https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Arquitectura'>propone una arquitectura</a> de sistema software estándar, basada principalmente en la división de responsabilidades, y en los paradigmas y patrones de diseño más utilizados.<br>
<br>
Para cada una de las <a href='https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Arquitectura#capas'>capas que componen la arquitectura</a> se identifican las tecnologías y frameworks que la soportan, especificando en cada caso su modelo de uso y de inter-relación. Se define la mejor forma de ensamblar todos los componentes para lograr la sinergia que favorezca la simplicidad de las aplicaciones y la robustez de la arquitectura.<br>
<br>
<h4>Patrones de interacción</h4>
Los modelos de interacción usuario-sistema, propuestos por <img src='https://github.com/UDA-EJIE/uda-ejie.github.io/blob/gh-pages/images/imgwikis/uda-mini-micro2.png' /> se fundamentan en un estudio previo realizado por <a href='http://www.ejie.eus/' target="_blank">EJIE</a>, en colaboración con un equipo de expertos, en el que se identificaron y normalizaron el conjunto de <a href='https://github.com/UDA-EJIE/uda-ejie.github.io/wiki/Patrones'>patrones de interacción web de referencia</a> para aplicaciones con tecnología <a href="https://es.wikipedia.org/wiki/Rich_Internet_Application" target="_blank">RIA</a> - <a href="https://es.wikipedia.org/wiki/AJAX" target="_blank">Ajax</a>, y los principios de diseño y de usabilidad que pueden ser aplicados en las típicas aplicaciones de gestión. En dichos trabajos se catalogaron y estudiaron las distintas tipologías de aplicaciones, caracterizadas por varios criterios relevantes:<br>
<ul>
<li>Según el contexto: internet, intranet, extranet, o combinaciones de varios de ellos.</li>
<li>Según la experiencia e interés de sus usuarios: expertos de negocio, noveles, sin conocimientos, etc.</li>
<li>Según su frecuencia de uso: diario, casual, en fechas concretas, etc.</li>
</ul>
Se establecen entonces los modelos básicos de navegación, los estilos visuales, el catálogo de componentes de presentación y sus comportamientos, la disposición preferente de los elementos que componen las paginas Web, su "profundidad" recomendada, modelos de refresco, etc.<br>
<br>
<h4>Asistentes</h4>
Se proveen distintos asistentes que permite generar automáticamente los componentes básicos necesarios para construir un sistema software. Sin teclear ni una sola línea de código ya se dispone de una aplicación operativa.<br>
<br>
En este caso, las tecnologías utilizadas son:<br>
<br>
<table><thead><th> <b>Tecnología</b> </th><th> <b>Versión</b> </th><th> <b>Función</b> </th></thead><tbody>
<tr><td>Eclipse            </td><td>OEPE 11.1.1.7.2 </td><td>IDE             </td></tr>
<tr><td>Maven              </td><td>2.2.1           </td><td>Gestión de dependencias</td></tr>
<tr><td>Ant                </td><td>1.7.1           </td><td>Automatización de Tareas</td></tr>
<tr><td>Freemarker         </td><td>2.3.16          </td><td>Plantillas      </td></tr>
<tr><td>Hibernate Tools    </td><td>3.4             </td><td>Plugin          </td></tr></tbody></table>


<h4>Asistente de generación de proyectos</h4>
<img src='https://github.com/UDA-EJIE/uda-ejie.github.io/blob/gh-pages/images/imgwikis/uda-micro.png' /><i>Crear nueva aplicación</i>

<p>Plugin Eclipse que crea la estructura básica de proyectos:<br>
<ul>
<li>Proyecto de tipo EAR (Enterprise Archive), que contiene las librerías comunes y la  información de despliegue para el contenedor de aplicaciones.</li>
<li>Proyecto Java con los fuentes de las clases comunes</li>
<li>Proyecto WAR (Web application Archive) con el contenido web dinámico de la aplicación</li>
<li>Proyecto EJB (Enterprise Java Bean) con los EJB que gestionará nuestra aplicación (opcional)</li>
<li>Proyecto genérico con datos de configuración</li>
<li>Proyecto WAR con los contenidos estáticos del sistema (patrones de usabilidad)</li>
</ul>

Posteriormente se podrán añadir nuevos módulos WAR (Web application Archive) y EJB (Enterprise Java Bean) a esos proyectos iniciales.<br>
<br>
<h4>Asistente de generación de código de negocio y control</h4>
<img src='https://github.com/UDA-EJIE/uda-ejie.github.io/blob/gh-pages/images/imgwikis/uda-micro.png' /><i>Generar código de negocio y control</i>

<p>Partiendo de la estructura de proyectos ya creados, y de un esquema relacional de base de datos, se podrá autogenerar el código  necesario para realizar la gestión <a href='http://es.wikipedia.org/wiki/CRUD'>CRUD</a> (Create, Read, Update, Delete) de dicho esquema relacional para una sistema software JEE, con interfaces <a href='http://es.wikipedia.org/wiki/Representational_State_Transfer' target="_blank">REST</a> y/o <a href='http://es.wikipedia.org/wiki/Java_Remote_Method_Invocation' target="_blank">RMI</a>.<br>
<br>
<img src='https://github.com/UDA-EJIE/uda-ejie.github.io/blob/gh-pages/images/imgwikis/Asistente-de-generación-de-código.png' />

<h4>Asistente de generación de interfaces de usuario (mantenimiento)</h4>
<img src='https://github.com/UDA-EJIE/uda-ejie.github.io/blob/gh-pages/images/imgwikis/uda-micro.png' /><i>Generar mantenimiento</i>

<p>Una vez que se ha autogenerado el backend de la aplicación, se podrán generar ya las interfaces de usuario <a href='http://es.wikipedia.org/wiki/Rich_Internet_Applications'>RIA</a> - <a href='http://es.wikipedia.org/wiki/AJAX'>Ajax</a>, proporcionando al usuario final interfaces atractivas y accesibles desde las que gestionar sus datos.<br>
<br>
<img src='https://github.com/UDA-EJIE/uda-ejie.github.io/blob/gh-pages/images/imgwikis/Asistente-de-generación-de-mantenimiento.png' />

<p>Sin teclear ni una sola linea de código ya tendremos operativo en nuestra aplicación el mantenimiento de una tabla de datos.<br>
<br>
<img src='https://github.com/UDA-EJIE/uda-ejie.github.io/blob/gh-pages/images/imgwikis/mantenimiento-editable.png' />

<p>Para poder incluir en las páginas web otros patrones de interacción, se puede hacer uso de los "Snippets" facilitados por <img src='https://github.com/UDA-EJIE/uda-ejie.github.io/blob/gh-pages/images/imgwikis/uda-mini-micro2.png' />.<br>
<br>
<h4>Asistente de generación de nuevos módulos Web</h4>
<img src='https://github.com/UDA-EJIE/uda-ejie.github.io/blob/gh-pages/images/imgwikis/uda-micro.png' /><i>Añadir proyecto WAR</i>

<p>Cuando sea necesario, se podrán incluir nuevos módulos web (WAR) a la aplicación, generándose así un nuevo proyecto WAR de Eclipse.<br>
<br>
<h4>Asistente de generación de nuevos módulos EJB</h4>
<img src='https://github.com/UDA-EJIE/uda-ejie.github.io/blob/gh-pages/images/imgwikis/uda-micro.png' /><i>Añadir proyecto EJB</i>

<p>Si fuese necesario, se podrán incluir nuevos módulos EJB a la aplicación, generándose en este caso un nuevo proyecto EJB de Eclipse.<br>
<br>
<h4>Asistente de generación de código para EJB cliente</h4>
<img src='https://github.com/UDA-EJIE/uda-ejie.github.io/blob/gh-pages/images/imgwikis/uda-micro.png' /><i>Generar código para EJB cliente</i>

<img src='https://github.com/UDA-EJIE/uda-ejie.github.io/blob/gh-pages/images/imgwikis/uda-mini-micro2.png' /> facilita la creación del código necesario en la invocación a servicios ofrecidos por otros sistemas software disponibles bajo la especificación de EJB remoto (versiones 3.0 y 2.x).<br>
<br>
<h4>Asistente de generación de EJB servidor</h4>
<img src='https://github.com/UDA-EJIE/uda-ejie.github.io/blob/gh-pages/images/imgwikis/uda-micro.png' /><i>Generar código para EJB servidor</i>

<p>Permite la exposición de servicios gestionados por nuestro sistema software a otros aplicativos interesados. A partir de un servicio ya existente, se pueden crear fácilmente nuevos EJB que posibiliten su invocación remota.
<br>
<br>
<br>
<h3>Kit de desarrollo</h3>
Para poder iniciarse rápidamente en el uso de <img src='https://github.com/UDA-EJIE/uda-ejie.github.io/blob/gh-pages/images/imgwikis/uda-mini-micro2.png' />, se proporciona:<br>
<ul>
<li>Un paquete descomprimible con el IDE Eclipse totalmente configurado</li>
<li>Los componentes de <img src='https://github.com/UDA-EJIE/uda-ejie.github.io/blob/gh-pages/images/imgwikis/uda-mini-micro2.png' /> por separado (el plugin, las plantillas, las librerías, etc.)</li>
<li>Y por supuesto, toda la documentación necesaria</li>
</ul>
