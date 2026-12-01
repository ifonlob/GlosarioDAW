---
termino: Tomcat Servlet
fecha_creacion: 2026-12-01
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [tomcat, servlet, servidor, java]
---

# Tomcat Servlet

## 1. Definición breve

Tomcat es un servidor que ejecuta programas Java llamados servlets. Un servlet es una clase Java que responde a peticiones HTTP desde el navegador.

## 2. Explicación paso a paso

1. El navegador envía una petición HTTP al servidor.
2. Tomcat recibe la petición y busca el servlet que la atiende.
3. Tomcat ejecuta el servlet, que genera una respuesta (HTML, JSON, texto…).
4. Tomcat envía la respuesta de vuelta al navegador.

## 3. Para qué sirve y cuándo se utiliza

- Sirve para ejecutar código Java en el servidor web.
- Se usa cuando necesitas generar contenido dinámico con Java en una aplicación web.

## 4. Ejemplo práctico relacionado con DAW

Una página que muestra la fecha actual:

- El usuario pide `/fecha`.
- Tomcat ejecuta el servlet `FechaServlet`.
- El servlet devuelve el HTML con la fecha de hoy.

## 5. Código pequeño comentado

```java
import java.io.*;
import jakarta.servlet.*;
import jakarta.servlet.http.*;

public class FechaServlet extends HttpServlet {
    protected void doGet(HttpServletRequest req,
                         HttpServletResponse resp)
            throws ServletException, IOException {
        resp.setContentType("text/html");
        PrintWriter out = resp.getWriter();
        out.println("<h1>Fecha: " + new java.util.Date() + "</h1>");
    }
}
```

## 6. Diagrama (Mermaid)

```mermaid
flowchart TD
  Navegador -->|Petición HTTP| Tomcat
  Tomcat -->|Busca y ejecuta| Servlet[Servlet Java]
  Servlet -->|Genera respuesta| Tomcat
  Tomcat -->|Respuesta HTTP| Navegador
```

## 7. Conceptos con los que se suele confundir

- **Servidor web vs contenedor servlet**: un servidor web (como Apache o Nginx) sirve archivos estáticos; Tomcat también ejecuta servlets Java.
- **Servlet vs controlador Spring**: el servlet es la pieza básica de Java; Spring usa servlets por dentro pero añade capas encima.

## 8. Errores frecuentes

- Creer que Tomcat solo sirve páginas HTML: también puede devolver JSON u otros formatos.
- Olvidar que cada petición se atiende en un hilo (o grupo de hilos) dentro de Tomcat.

## 9. Tres preguntas de repaso

1. ¿Qué es un servlet?
2. ¿Qué hace Tomcat con una petición HTTP entrante?
3. ¿Quién genera la respuesta: el navegador o el servlet?

### Respuestas

1. Una clase Java que responde a peticiones HTTP en el servidor.
2. Tomcat busca el servlet correspondiente, lo ejecuta y devuelve la respuesta.
3. El servlet genera la respuesta y Tomcat la envía al navegador.

## 10. Términos relacionados

- [HTTP](Terminos/http.md) — protocolo que usan el navegador y Tomcat para comunicarse.
- [Contenedor servlet](https://tomcat.apache.org/) — rol que cumple Tomcat al ejecutar servlets.

## 11. Fuentes y límites de la explicación

- Fuentes: no consultadas; explicación redactada a partir de conocimiento general.
- Límites: no se ha comprobado el comportamiento de una versión concreta de Tomcat.

## 12. Mis notas

<!-- reservado para la estudiante. No borrar ni sobrescribir. -->