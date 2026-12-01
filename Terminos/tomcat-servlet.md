---
termino: Tomcat Servlet
fecha_creacion: 2026-12-01
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [tomcat, servlet, servidor, java]
---

# Tomcat Servlet

## 1. Definición breve

Tomcat es un **servidor web escrito en Java** que hace de **contenedor de
servlets**: escucha en un puerto, recibe peticiones HTTP y se las pasa a
**servlets** (clases Java que generan la respuesta).
El contenedor servlet de Tomcat se llama **Catalina**.

## 2. Explicación paso a paso

1. **Arranque**: Tomcat lee su configuración (`conf/server.xml`), abre los
   conectores (puertos TCP) y despliega las aplicaciones que están en `webapps/`.
2. **Llega la petición**: el navegador (o cualquier cliente HTTP) envía una
   petición: línea de petición, cabeceras y, si la hay, cuerpo.
3. **El conector la acepta**: el conector (componente **Coyote**) recibe la
   conexión y le dedica un hilo. Cada petición consume un hilo mientras se
   procesa.
4. **Entra en el motor**: el conector entrega la petición al **Engine**, que es
   la tubería de procesamiento de peticiones del servidor.
5. **Se elige la aplicación y el servlet**: el Engine busca el **Host** (el
   nombre de dominio) y el **Context** (la aplicación web desplegada), y dentro
   de él el servlet cuyo mapeo coincide con la URL pedida.
6. **El servlet trabaja**: el servlet lee los datos con `HttpServletRequest`
   (parámetros, cabeceras, cuerpo) y escribe la respuesta con
   `HttpServletResponse` (código de estado, cabeceras, HTML o JSON).
7. **La respuesta vuelve**: servlet → Context → Engine → conector → cliente.
8. **Fin de la vida del servlet**: Tomcat crea el servlet cuando lo necesita, lo
   reutiliza para las siguientes peticiones y lo destruye al detenerse o al
   recargar la aplicación.

## 3. Para qué sirve y cuándo se utiliza

- Sirve para **ejecutar código Java en el servidor** cada vez que llega una
  petición HTTP.
- También sirve **archivos estáticos** (HTML, CSS, imágenes): el conector HTTP
  permite que Catalina funcione como servidor web independiente.
- Se usa cuando una aplicación web Java (o un framework como **Spring Boot**) que
  necesita un servidor que ejecute servlets y JSP.
- Se usa para **aprender qué hay por dentro** de Spring Boot: un proyecto Spring
  Boot arranca con Tomcat embebido, así que conocer Tomcat ayuda a entender los
  puertos, los hilos y el ciclo de vida de una petición.
- En clase encaja con los **mecanismos de ejecución del servidor**: Tomcat es un
  proceso persistente que atiende muchas peticiones con un grupo de hilos, en
  lugar de crear un proceso por petición como hacía CGI.

## 4. Ejemplo práctico relacionado con DAW

Una mini aplicación de saludo:

- La aplicación se llama `saludos` y está desplegada en `webapps/saludos`.
- El usuario abre `http://localhost:8080/saludos/hola?nombre=Ana`.
- Tomcat ve la URL `/hola`, busca el servlet mapeado en `/hola` y lo ejecuta.
- El servlet lee el parámetro `nombre` y responde con
  `<h1>Hola, Ana</h1>`.

Fíjate en las dos partes de la URL: `/saludos` es el **contexto** (la
aplicación) y `/hola` es el **servlet**.

## 5. Código pequeño comentado

```java
// En Tomcat 10+ los imports son jakarta.servlet.*
// (en Tomcat 9 y anteriores eran javax.servlet.*).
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
        resp.setContentType("text/html");
        PrintWriter out = resp.getWriter();
        out.println("<h1>Hola, " + nombre + "</h1>"); // respuesta
    }
}
```

El mismo mapeo se puede hacer en `web.xml` con `<servlet>` y
`<servlet-mapping>`, sin anotaciones. Con anotaciones es más corto y es lo
habitual hoy.

## 6. Diagrama (Mermaid)

Recorrido de una petición por dentro de Tomcat:

```mermaid
flowchart TD
  Cliente["Navegador o cliente HTTP"] -->|"1. Petición HTTP"| Conector
  subgraph Tomcat["Tomcat (Catalina)"]
    Conector["Conector Coyote: escucha en un puerto TCP"] -->|"2. Entrega la petición"| Engine["Engine"]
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

## 7. Conceptos con los que se suele confundir

- **Servlet vs contenedor servlet**: el servlet es la clase Java que responde; el
  contenedor (Tomcat/Catalina) es quien la carga, la ejecuta y le pasa los
  objetos de petición y respuesta.
- **Tomcat vs servidor web** (Nginx, Apache HTTP Server): un servidor web
  estático solo devuelve archivos; Tomcat además ejecuta código Java. Para el
  tráfico de alta carga se suele poner Nginx delante y Tomcat detrás.
- **Tomcat vs Apache HTTP Server**: son proyectos distintos, aunque los dos los
  mantiene Apache. Nombres parecidos, funciones distintas.
- **Tomcat solo vs Tomcat embebido**: en Spring Boot no instalas Tomcat aparte:
  viene dentro del `.jar` y arranca con la aplicación.
- **Servlet vs controlador Spring**: el controlador (`@RestController`) es una
  capa por encima del servlet. Spring traduce la URL y los parámetros por ti y
  devuelve JSON, pero por dentro sigue habiendo un servlet (el
  `DispatcherServlet`).

## 8. Errores frecuentes

- **Confundir `javax.servlet` con `jakarta.servlet`**: desde Tomcat 10 los
  imports son `jakarta.*`. Copiar código antiguo con `javax.*` y no entender por
  qué falla es el error clásico.
- **Cambiar `server.xml` y no reiniciar**: la configuración se lee al arrancar;
  si no reinicias, el cambio no tiene efecto.
- **Crear que cada petición crea un servlet nuevo**: Tomcat crea **una**
  instancia y varios hilos la usan a la vez. Guardar datos en atributos del
  servlet es un error de concurrencia (dos peticiones se pisan).
- **Olvidar el nombre del contexto**: si la aplicación es `saludos`, la URL es
  `/saludos/hola`, no `/hola`.
- **Puerto ocupado**: si el 8080 está en uso, Tomcat no arranca; hay que cambiar
  el puerto en `server.xml`.
- **Pensar que Tomcat solo devuelve HTML**: puede devolver JSON, XML, imágenes o
  lo que escriba el servlet.

## 9. Tres preguntas de repaso

1. ¿Qué diferencia hay entre un servlet y el contenedor servlet?
2. ¿Cuántas instancias de un servlet crea Tomcat para atender muchas peticiones
   a la vez, y qué consecuencias tiene eso?
3. En la URL `http://localhost:8080/saludos/hola?nombre=Ana`, ¿qué parte es el
   contexto y qué parte identifica al servlet?

### Respuestas

1. El servlet es la clase Java que responde; el contenedor (Catalina) es quien
   lo carga, lo ejecuta y le da los objetos `HttpServletRequest` y
   `HttpServletResponse`.
2. Crea **una** instancia y la comparten varios hilos (uno por petición). Por eso
   no se deben guardar datos de una petición en atributos del servlet.
3. El contexto es `/saludos` (la aplicación desplegada) y `/hola` es la ruta que
   identifica al servlet. `?nombre=Ana` es un parámetro que lee el servlet.

## 10. Términos relacionados

- [HTTP](Terminos/http.md) — el protocolo que hablan el cliente y Tomcat.
- [Códigos de estado HTTP](Terminos/codigos-estado.md) — el número que el
  servlet escribe en la respuesta.
- [Anotaciones de Spring Boot para una API REST](Terminos/anotaciones-api-rest-spring.md) —
  las anotaciones que Spring coloca por encima del servlet.
- [SSR vs CSR](Terminos/ssr-vs-csr.md) — dónde se genera el HTML que acaba
  respondiendo el servidor.
- [Mecanismos de ejecución del servidor](../Resumenes/mecanismos-ejecucion-servidor.md) —
  proceso persistente y hilos frente a CGI.
- [Infraestructura web](../Resumenes/infraestructura-web.md) — servidor web,
  proxy inverso y contenedores como Tomcat.
- [Documentación oficial de Apache Tomcat](https://tomcat.apache.org/tomcat-10.1-doc/) —
  manual de la versión 10.1.

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (documentación oficial de Apache Tomcat 10.1, versión
  10.1.62 de noviembre de 2026):
  - [Introduction](https://tomcat.apache.org/tomcat-10.1-doc/introduction.html)
    (carpetas `bin`, `conf`, `logs`, `webapps`; `CATALINA_HOME` y
    `CATALINA_BASE`; la configuración se lee al arrancar).
  - [Architecture: Overview](https://tomcat.apache.org/tomcat-10.1-doc/architecture/overview.html)
    (Server, Service, Engine, Host, Context y Connector; un Context es una
    aplicación web).
  - [Architecture: Request Process Flow](https://tomcat.apache.org/tomcat-10.1-doc/architecture/requestProcess.html)
    (endpoint → protocolo → adaptador Coyote, entrada común de todo el
    procesamiento servlet).
  - [The HTTP Connector](https://tomcat.apache.org/tomcat-10.1-doc/config/http.html)
    (el conector HTTP permite a Catalina funcionar como servidor web
    independiente; cada petición necesita un hilo).
- Límites: **no** se ha arrancado Tomcat ni se ha ejecutado el código de ejemplo
  en esta sesión. Los valores por defecto citados son de la documentación de
  Tomcat 10.1 y pueden variar en otras versiones. Los diagramas **necesitan
  comprobación visual** (no se validan automáticamente).

## 12. Mis notas

<!-- reservado para la estudiante. No borrar ni sobrescribir. -->