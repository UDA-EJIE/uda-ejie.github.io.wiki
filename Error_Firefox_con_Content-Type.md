# Solución al problema de Content-Type incorrecto en archivos JSON

## 1. DESCRIPCIÓN DEL PROBLEMA

### Síntomas observados

- Los archivos `.json` servidos por WebLogic se entregaban con Content-Type `text/plain` en lugar de `application/json`
- **Firefox mostraba errores de XML mal formado:**
  ```
  Error de lectura XML: mal formado
  Ubicación: https://desarrollo.jakina.ejiedes.net:8111/x21aStatics/rup/resources/rup.i18n_es.json?_=1756211228096
  Número de línea 1, columna 1:
  rup.i18n_es.json:1:1
  
  Error de lectura XML: mal formado
  Ubicación: https://desarrollo.jakina.ejiedes.net:8111/x21aStatics/x21a/resources/x21aApp.i18n_es.json?_=1756211228097
  Número de línea 2, columna 1:
  x21aApp.i18n_es.json:2:1
  ```
- Los archivos JSON no se interpretaban correctamente por los navegadores debido al Content-Type incorrecto
- Firefox intentaba parsear los archivos JSON como XML debido al tipo MIME erróneo

### Causa del problema

Firefox recibía los archivos JSON con `Content-Type: text/plain`, lo que provocaba que el navegador intentara interpretarlos como XML, generando errores de procesado al encontrar contenido JSON válido pero en formato incorrecto según las expectativas del navegador.

---

## 2. OPCIONES FALLIDAS

### 2.1 Filtros de Servlet

**Enfoque:** crear un filtro que intercepte peticiones de archivos `.json` y modifique el Content-Type.

**Implementación:**
```java
@Component
public class JsonContentTypeFilter implements Filter {
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) throws IOException, ServletException {
        HttpServletRequest httpRequest = (HttpServletRequest) request;
        String requestURI = httpRequest.getRequestURI();
        
        if (requestURI.endsWith(".json")) {
            HttpServletResponseWrapper wrapper = new HttpServletResponseWrapper((HttpServletResponse) response) {
                @Override
                public void setContentType(String type) {
                    super.setContentType("application/json; charset=UTF-8");
                }
            };
            chain.doFilter(request, wrapper);
        } else {
            chain.doFilter(request, response);
        }
    }
}
```

**Configuración en web.xml:**
```xml
<filter>
    <filter-name>jsonContentTypeFilter</filter-name>
    <filter-class>com.ejie.x38.filter.JsonContentTypeFilter</filter-class>
</filter>
<filter-mapping>
    <filter-name>jsonContentTypeFilter</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

**RESULTADO:** los filtros no se ejecutaban para archivos estáticos servidos directamente por WebLogic.

### 2.2 Controladores Spring MVC

**Enfoque:** crear controladores específicos que intercepten las peticiones a archivos JSON.

**Implementación:**
```java
@Controller
@RequestMapping("/x21aStatics")
public class JsonResourceController {
    
    @GetMapping("/**/*.json")
    public ResponseEntity<byte[]> serveJsonFile(HttpServletRequest request) throws IOException {
        
        String requestURI = request.getRequestURI();
        String resourcePath = extractResourcePath(requestURI);
        
        Resource resource = resourceLoader.getResource("/x21aStatics/" + resourcePath);
        byte[] content = Files.readAllBytes(resource.getFile().toPath());
        
        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_JSON);
        
        return ResponseEntity.ok().headers(headers).body(content);
    }
}
```

**RESULTADO:** los controladores de Spring no interceptaban las peticiones a recursos estáticos.

### 2.3 Servlets personalizados

**Enfoque:** crear servlets específicos con mapeos prioritarios sobre Spring MVC.

**Implementación:**
```java
public class JsonStaticServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        
        String requestURI = request.getRequestURI();
        InputStream resourceStream = getServletContext().getResourceAsStream(requestURI);
        
        response.setContentType("application/json; charset=UTF-8");
        
        // Copiar contenido del archivo
        try (OutputStream out = response.getOutputStream()) {
            // ... código de copia
        }
    }
}
```

**Configuración en web.xml:**
```xml
<servlet>
    <servlet-name>jsonStaticServlet</servlet-name>
    <servlet-class>com.ejie.x21a.servlet.JsonStaticServlet</servlet-class>
    <load-on-startup>0</load-on-startup>
</servlet>
<servlet-mapping>
    <servlet-name>jsonStaticServlet</servlet-name>
    <url-pattern>*.json</url-pattern>
</servlet-mapping>
```

**RESULTADO:** WebLogic seguía sirviendo los archivos estáticos directamente, sin pasar por los servlets personalizados.

### 2.4 Configuración MIME en web.xml

**Enfoque:** añadir configuración de tipos MIME en el descriptor de la aplicación web.

**Implementación:**
```xml
<mime-mapping>
    <extension>json</extension>
    <mime-type>application/json</mime-type>
</mime-mapping>
```

**RESULTADO:** la configuración en web.xml no tuvo efecto sobre los archivos servidos por WebLogic.

### 2.5 Configuración weblogic.xml

**Enfoque:** usar el descriptor específico de WebLogic para configurar tipos MIME.

**Problemas encontrados:**
- Errores de validación del esquema XML
- `mime-mapping` no es un elemento válido en `weblogic.xml`
- `container-descriptor` causaba errores de sintaxis

**RESULTADO:** problemas de compatibilidad con el esquema de WebLogic.

---

## 3. DIAGNÓSTICO DEL PROBLEMA

### Análisis realizado

1. **Verificación de ejecución de filtros:** los filtros se inicializaban correctamente pero no se ejecutaban para archivos `.json`
2. **Trazas de depuración:** confirmaron que las peticiones a `/x21aStatics/**` no pasaban por Spring MVC
3. **Análisis de cabeceras HTTP:** la cabecera `Server` confirmaba que WebLogic servía los archivos directamente
4. **Errores de Firefox:** indicaban que el navegador intentaba procesar JSON como XML debido al Content-Type incorrecto

### Conclusión

WebLogic Server sirve los archivos estáticos **directamente desde el sistema de archivos**, sin pasar por:
- Filtros de servlet
- Controladores Spring MVC  
- Servlets personalizados
- Configuraciones de la aplicación web

La configuración debe realizarse **a nivel del servidor WebLogic**.

---

## 4. SOLUCIÓN FINAL

### 4.1 Identificación de la configuración correcta

En la **Consola de Administración de WebLogic**:
- `Environment` → `Domain` → `Configuration` → `General`
- Campo: **"Archivo de Asignaciones Mime"**
- Valor: `./config/mimemappings.properties`

### 4.2 Implementación de la solución

**Paso 1: Crear el archivo de configuración**
- **Ubicación:** `[DOMINIO_WEBLOGIC]/config/mimemappings.properties`

**Paso 2: Contenido del archivo**
```properties
# Custom MIME mappings for WebLogic
# Format: extension=mime-type

# JSON files
json=application/json; charset=UTF-8
```

**Paso 3: Aplicar la configuración**
1. Guardar el archivo `mimemappings.properties`
2. Reiniciar el servidor WebLogic
3. Verificar que los archivos JSON se sirvan con el Content-Type correcto

### 4.3 Verificación de la solución

- Los archivos `.json` se sirven con `Content-Type: application/json; charset=UTF-8`
- Firefox ya no muestra errores de "XML mal formado"
- Los navegadores interpretan correctamente los archivos JSON

---

## 5. CONSIDERACIONES TÉCNICAS

### 5.1 Prioridades de las configuraciones

1. **Configuración del servidor WebLogic** (mimemappings.properties) - **MÁXIMA PRIORIDAD**
2. Configuración de aplicación web (web.xml)
3. Configuraciones de framework (Spring MVC)
4. Filtros y servlets personalizados

### 5.2 Alcance de la solución

- **Afecta:** todos los archivos `.json` servidos por el dominio WebLogic
- **No afecta:** respuestas generadas dinámicamente por controladores Spring
- **Persistencia:** la configuración se mantiene entre reinicios del servidor

### 5.3 Mantenimiento

- El archivo `mimemappings.properties` debe incluirse en los procedimientos de backup
- Los cambios en el archivo requieren un reinicio del servidor WebLogic para verse aplicados
- Se pueden añadir otros tipos MIME siguiendo el mismo formato
