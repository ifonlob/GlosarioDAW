---
termino: Tomcat Servlet
fecha_creacion: 2026-12-01
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [tomcat, servlet, servidor, java, contenedor, catalina, jakarta]
---

# Tomcat Servlet

## 1. Definición breve

Tomcat es un **servidor web escrito en Java** que hace de **contenedor de
servlets**: escucha en un puerto, recibe peticiones HTTP y se las pasa a
**servlets** (clases Java que generan la respuesta).

Un **servlet** es la clase Java que responde; el **contenedor servlet** es quien la
carga, la ejecuta y le pasa los objetos de petición y respuesta. En Tomcat el
contenedor se llama **Catalina**.

El nombre viene de *Tomcat*, el proyecto de Apache; el de su contenedor interno,
*Catalina*, no tiene un significado técnico: es un nombre propio. Sirve para
nombrar «la parte que ejecuta servlets», y lo verás en `CATALINA_HOME` y
`CATALINA_BASE`.

## 2. Explicación paso a paso

1. **Arranque.** Tomcat lee su configuración (`conf/server.xml`), abre los
   conectores (puertos TCP) y despliega las aplicaciones que están en `webapps/`.
2. **Llega la petición.** Un cliente HTTP (el navegador, `curl`, otra aplicación)
   envía una petición: línea de petición, cabeceras y, si la hay, cuerpo.
3. **El conector la acepta.** El conector recibe la conexión. La documentación de
   Tomcat describe el recorrido así: *«Requests start processing in an endpoint,
   then get passed to the protocol and then the Coyote adapter which is the common
   entry point for all servlet request processing»*.
4. **Hay hilos, no procesos.** Si llegan más peticiones simultáneas que hilos
   disponibles, Tomcat crea más hilos hasta el máximo configurado
   (`maxThreads`, que por defecto es 200 en el conector HTTP).
5. **Entra en el motor.** El conector entrega la petición al **Engine**, que la
   documentación define como *«request processing pipeline for a specific
   Service»*: una tubería que no hace el trabajo, solo lo encamina.
6. **Se elige la aplicación y el servlet.** El Engine busca el **Host** (el nombre
   de dominio asociado al servidor) y el **Context** (la aplicación web
   desplegada), y dentro de él el servlet cuyo mapeo coincide con la URL pedida.
7. **El servlet trabaja.** Lee los datos con `HttpServletRequest` (parámetros,
   cabeceras, cuerpo) y escribe la respuesta con `HttpServletResponse` (código de
   estado, cabeceras, HTML o JSON).
8. **La respuesta vuelve.** servlet → Context → Engine → conector → cliente.
9. **Ciclo de vida.** Tomcat crea el servlet cuando lo necesita, lo reutiliza para
   las peticiones siguientes y lo destruye al detenerse o al recargar la
   aplicación.
10. **También sirve estáticos.** El conector HTTP *«enables Catalina to function as
    a stand-alone web server, in addition to its ability to execute servlets and
    JSP pages»*: HTML, CSS e imágenes se sirven sin escribir Java.

**Idea clave:** la separación entre servlet y contenedor es lo que hace útil a
Tomcat. La documentación de arquitectura lo resume en una frase: *«A Context
represents a web application»* (véase *Introduction*: *«In a nutshell, a Context is
a web application»*). Tu aplicación no abre sockets ni gestiona hilos: eso es
trabajo del contenedor.

## 3. Para qué sirve y cuándo se utiliza

- Sirve para **ejecutar código Java en el servidor** cada vez que llega una
  petición HTTP.
- Sirve para **servir archivos estáticos** (HTML, CSS, imágenes) además de
  ejecutar servlets y JSP.
- Se usa cuando una aplicación web Java (o un framework como **Spring Boot**)
  necesita un servidor que ejecute servlets y JSP.
- Se usa para **aprender qué hay por dentro de Spring Boot**: un proyecto Spring
  Boot arranca con Tomcat embebido, así que conocer Tomcat ayuda a entender los
  puertos, los hilos y el ciclo de vida de una petición.
- Se usa en clase para entender los **mecanismos de ejecución del servidor**: un
  proceso persistente con un grupo de hilos que atiende muchas peticiones, frente
  a un proceso por petición como hacía CGI (Tomcat mantiene documentación propia
  sobre CGI).

Las piezas que aparecen en la configuración:

| Pieza | Qué es según la documentación de Tomcat |
|---|---|
| **Server** | el contenedor completo (*«the whole container»*) |
| **Service** | une uno o más conectores a exactamente un Engine |
| **Connector** | gestiona la comunicación con el cliente |
| **Engine** | la tubería de procesamiento de peticiones del Service |
| **Host** | la asociación de un nombre de red al servidor |
| **Context** | una aplicación web |

## 4. Ejemplo práctico relacionado con DAW

Una mini aplicación de saludo:

- La aplicación se llama `saludos` y está desplegada en `webapps/saludos`.
- El usuario abre `http://localhost:8080/saludos/hola?nombre=Ana`.
- Tomcat ve la URL `/hola`, busca el servlet mapeado en `/hola` y lo ejecuta.
- El servlet lee el parámetro `nombre` y responde con `<h1>Hola, Ana</h1>`.

Resultado esperado en el navegador: un encabezado con el texto «Hola, Ana».
Fíjate en las dos partes de la URL: `/saludos` es el **contexto** (la aplicación) y
`/hola` es el **servlet**. En esta sesión **no se ha arrancado Tomcat** ni se ha
ejecutado el código: la descripción es la esperada según la documentación.

## 5. Código pequeño comentado

```java
// En Tomcat 10+ los imports son jakarta.servlet.*
// (en Tomcat 9 y anteriores eran javax.servlet.*)
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.PrintWriter;

@WebServlet("/hola")                 // esta URL llama a este servlet
public class HolaServlet extends HttpServlet {

    protected void doGet(HttpServletRequest req,
                         HttpServletResponse resp) {
        String nombre = req.getParameter("nombre");   // dato de la URL
        resp.setContentType("text/html");            // qué tipo de respuesta
        PrintWriter out = resp.getWriter();
        out.println("<h1>Hola, " + nombre + "</h1>"); // cuerpo de la respuesta
    }
}
```

El mismo mapeo se puede hacer en `web.xml` con `<servlet>` y `<servlet-mapping>`,
sin anotaciones. Con anotaciones es más corto y es lo habitual hoy.

## 6. Diagrama (Mermaid)

Recorrido de una petición por dentro de Tomcat:

```mermaid
flowchart TD
  Cliente["Navegador o cliente HTTP"] -->|"1. Petición HTTP"| Conector
  subgraph Tomcat["Tomcat (Catalina)"]
    Conector["Conector: escucha en un puerto TCP"] -->|"2. Entrega la petición"| Engine["Engine"]
    Engine -->|"3. Busca la aplicación"| Context["Context (aplicación web)"]
    Context -->|"4. Ejecuta el servlet"| Servlet["Servlet Java"]
    Servlet -->|"5. Escribe la respuesta"| Context
    Context -->|"6. Respuesta"| Engine
  end
  Engine -->|"7. Respuesta HTTP"| Cliente
```

Ciclo de vida de un servlet:

```mermaid
stateDiagram-v2
  [*] --> Cargado: Tomcat arranca o recarga la aplicación
  Cargado --> Listo: init()
  Listo --> Atendiendo: llega una petición
  Atendiendo --> Atendiendo: service() -> doGet() o doPost()
  Atendiendo --> Destruido: Tomcat se detiene
  Destruido --> [*]
```

> Los diagramas **no se validan automáticamente**: ábrelos en Obsidian, en GitHub
> o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **Servlet ≠ contenedor servlet**: el servlet es la clase Java que responde; el
  contenedor (Tomcat/Catalina) es quien la carga, la ejecuta y le pasa los objetos
  de petición y respuesta.
- **Tomcat ≠ servidor web estático** (Nginx, Apache HTTP Server): un servidor
  estático solo devuelve archivos; Tomcat además ejecuta código Java. Para cargas
  altas se suele poner Nginx delante y Tomcat detrás.
- **Tomcat ≠ Apache HTTP Server**: son proyectos distintos, aunque los dos los
  mantiene Apache. Nombres parecidos, funciones distintas.
- **Tomcat solo ≠ Tomcat embebido**: en Spring Boot no instalas Tomcat aparte:
  viene dentro del `.jar` y arranca con la aplicación.
- **Servlet ≠ controlador Spring**: el controlador (`@RestController`) es una capa
  por encima del servlet. Spring traduce la URL y los parámetros por ti y devuelve
  JSON, pero por dentro sigue habiendo un servlet (el `DispatcherServlet`).
- **JSP ≠ servlet**: una JSP es una página que Tomcat traduce a un servlet la
  primera vez que se usa.

## 8. Errores frecuentes

- **Confundir `javax.servlet` con `jakarta.servlet`**: desde Tomcat 10 los imports
  son `jakarta.*`. Copiar código antiguo con `javax.*` y no entender por qué falla
  es el error clásico.
- **Cambiar `server.xml` y no reiniciar**: la configuración se lee al arrancar; si
  no reinicias, el cambio no tiene efecto.
- **Guardar datos de una petición en atributos del servlet**: Tomcat crea **una**
  instancia y varios hilos la usan a la vez, así que dos peticiones se pisan los
  datos. Guarda el estado en la petición o en la sesión, no en el servlet.
- **Olvidar el nombre del contexto**: si la aplicación es `saludos`, la URL es
  `/saludos/hola`, no `/hola`.
- **Puerto ocupado**: si el 8080 está en uso, Tomcat no arranca; hay que cambiar el
  puerto en `server.xml`.
- **Pensar que Tomcat solo devuelve HTML**: puede devolver JSON, XML, imágenes o
  lo que escriba el servlet.

## 9. Tres preguntas de repaso

1. ¿Qué diferencia hay entre un servlet y el contenedor servlet?
2. ¿Cuántas instancias de un servlet crea Tomcat para atender muchas peticiones a
   la vez, y qué consecuencias tiene eso?
3. En la URL `http://localhost:8080/saludos/hola?nombre=Ana`, ¿qué parte es el
   contexto y qué parte identifica al servlet?

### Respuestas

1. El servlet es la clase Java que responde a la petición; el contenedor
   (Catalina) es quien lo carga, lo ejecuta y le da los objetos
   `HttpServletRequest` y `HttpServletResponse`. Sin contenedor, el servlet no
   recibe peticiones.
2. Crea **una** instancia y la comparten varios hilos, uno por petición. Por eso no
   se deben guardar datos de una petición en atributos del servlet: dos peticiones
   simultáneas escribirían en el mismo sitio.
3. El contexto es `/saludos` (la aplicación desplegada) y `/hola` es la ruta que
   identifica al servlet. `?nombre=Ana` es un parámetro que lee el servlet con
   `getParameter("nombre")`.

## 10. Términos relacionados

- [HTTP](http.md) — el protocolo que hablan el cliente y Tomcat.
- [Códigos de estado HTTP](codigos-estado.md) — el número que el servlet escribe en
  la respuesta.
- [SSR vs CSR](ssr-vs-csr.md) — dónde se genera el HTML que acaba respondiendo el
  servlet.
- [Bean (Spring Boot)](beans-spring.md) — los objetos que Spring crea junto al
  Tomcat embebido.
- [Anotaciones de Spring Boot para una API REST](anotaciones-api-rest-spring.md) —
  las anotaciones que Spring coloca por encima del servlet.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear fichas propias para: JSP, CGI, Spring Boot, Nginx, web.xml.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (documentación oficial de Apache Tomcat 10.1.62):
  - [Introduction](https://tomcat.apache.org/tomcat-10.1-doc/introduction.html)
    (terminología: *«a Context is a web application»*).
  - [Architecture: Overview](https://tomcat.apache.org/tomcat-10.1-doc/architecture/overview.html)
    (Server, Service, Engine, Host, Context y Connector; que Tomcat es la
    implementación de referencia de la especificación de servlets).
  - [Architecture: Request Process Flow](https://tomcat.apache.org/tomcat-10.1-doc/architecture/requestProcess.html)
    (endpoint → protocolo → adaptador Coyote, entrada común de todo el
    procesamiento servlet).
  - [The HTTP Connector](https://tomcat.apache.org/tomcat-10.1-doc/config/http.html)
    (Catalina como servidor web independiente; creación de hilos hasta
    `maxThreads`, 200 por defecto).
  - [Setup](https://tomcat.apache.org/tomcat-10.1-doc/setup.html) y
    [CGI](https://tomcat.apache.org/tomcat-10.1-doc/cgi-howto.html) (que la
    documentación de Tomcat mantiene, además, una guía de CGI).
- Límites:
  - **No se ha arrancado Tomcat ni se ha ejecutado el código** de ejemplo en esta
    sesión: el resultado de la sección 4 es el esperado según la documentación.
  - Los valores citados (`maxThreads` = 200, la estructura de `server.xml`) son de
    la documentación de Tomcat 10.1 y pueden variar en otras versiones.
  - La afirmación sobre `DispatcherServlet` y el funcionamiento interno de Spring
    Boot no se ha comprobado en un proyecto real aquí.
  - La comparación con CGI es conocimiento de fondo: Tomcat documenta CGI, pero la
    ficha no ha ejecutado ninguno de los dos modelos.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- reservado para la estudiante. No borrar ni sobrescribir. -->