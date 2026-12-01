---
termino: HTTP
fecha_creacion: 2026-10-01
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [ejemplo, redes, web, protocolo, cliente-servidor, sin-estado]
---

# HTTP

> **Ficha de demostración.** Sirve para mostrar cómo queda una ficha terminada.
> No procede de ninguna clase: es un ejemplo creado para probar el sistema.
> El índice general la señala como «ficha de demostración, marcada como ejemplo»
> (véase [Glosario](../Glosario.md)).

## 1. Definición breve

HTTP (*Hypertext Transfer Protocol*, «protocolo de transferencia de hipertexto»)
es el conjunto de reglas con el que un **cliente** (normalmente el navegador) y un
**servidor** intercambian mensajes en la web: el cliente pide un recurso y el
servidor contesta con una respuesta.

El nombre viene de su origen: se diseñó para transferir documentos de hipertexto
(HTML) entre ordenadores. Hoy transporta también JSON, imágenes, vídeo y datos de
formularios, pero el mecanismo no ha cambiado: una petición y una respuesta.

Resuelve un problema concreto: dos programas cualesquiera tienen que ponerse de
acuerdo en cómo se formula una petición y en cómo se interpreta la respuesta, sin
saber cómo está programado el otro. HTTP fija ese formato (método, ruta, versión,
cabeceras, código de estado y cuerpo) y lo mantiene estable desde 1990.

## 2. Explicación paso a paso

1. **Escribes una dirección.** El navegador separa la URL en sus partes: esquema
   (`http` o `https`), nombre de dominio, puerto, ruta y parámetros.
2. **Se resuelve el dominio.** Un servicio distinto, el DNS, traduce
   `ejemplo.com` en una dirección IP. Este paso es previo a HTTP: HTTP trabaja ya
   con la dirección resuelta.
3. **Se abre una conexión.** El cliente abre una conexión TCP con el puerto del
   servidor (80 para HTTP, 443 para HTTPS). HTTP no define cómo se abre, solo la
   usa.
4. **Se envía la petición.** Un mensaje de texto con una línea de petición
   (método, ruta y versión), cabeceras opcionales y, en métodos como `POST`, un
   cuerpo con datos.
5. **El servidor la interpreta.** Según el método y la ruta, decide qué hacer:
   devolver un archivo, consultar la base de datos o rechazar la petición.
6. **El servidor contesta.** Envía un mensaje con la línea de estado (versión,
   código de tres cifras y frase explicativa), cabeceras y, si procede, un cuerpo.
7. **El cliente interpreta el código.** Un 200 muestra la página, un 302 la vuelve
   a pedir en otra dirección, un 404 avisa de que no existe.
8. **Se piden los recursos necesarios.** El HTML recibido suele referenciar CSS,
   JavaScript e imágenes: cada uno se pide con su propia petición HTTP.
9. **La conexión se cierra o se reutiliza.** Desde HTTP/1.1 la conexión puede
   mantenerse abierta y servir varias peticiones seguidas.

**Idea clave:** HTTP no guarda información entre peticiones. El RFC 9110 lo
enuncia así: *«HTTP is defined as a stateless protocol, meaning that each request
message's semantics can be understood in isolation, and that the relationship
between connections and messages on them has no impact on the interpretation of
those messages»* ([RFC 9110, sección 3.3](https://www.rfc-editor.org/rfc/rfc9110.html#section-3.3)).
Si el servidor necesita saber quién eres, esa información tiene que viajar en cada
petición: por ejemplo en una cookie.

## 3. Para qué sirve y cuándo se utiliza

- Sirve para **pedir recursos**: páginas HTML, hojas de estilo, scripts, imágenes,
  vídeos y ficheros.
- Sirve para **enviar datos**: formularios de contacto, altas de usuario, compras,
  peticiones a una API.
- Sirve para **comprobar sin descargar** (`HEAD`) y para **borrar o modificar**
  recursos concretos.
- Se usa **siempre que un programa habla con un servidor web**: el navegador, una
  app móvil, un script en PHP, una llamada `fetch()` desde JavaScript o un cliente
  de línea de comandos como `curl`.
- Se usa en las **APIs REST**, donde cliente y servidor se comunican solo con
  métodos, rutas, cabeceras y códigos de estado.

Los métodos que más se ven en DAW:

| Método | Para qué se usa | ¿Modifica datos en el servidor? |
|---|---|---|
| `GET` | Pedir un recurso | No |
| `HEAD` | Pedir solo las cabeceras de un recurso | No |
| `POST` | Enviar datos para que el servidor los procese | Sí |
| `PUT` | Guardar un recurso completo en una ruta | Sí |
| `PATCH` | Cambiar parte de un recurso | Sí |
| `DELETE` | Borrar un recurso | Sí |

Los métodos `GET` y `HEAD` son *seguros* (*safe*) según el RFC 9110: no deben
cambiar el estado del servidor. El resto no lo es, y de ahí se derivan las
protecciones contra ataques como el [CSRF](csrf.md).

## 4. Ejemplo práctico relacionado con DAW

Una tienda online con un formulario de inicio de sesión.

1. La clienta abre `https://tienda.example.org/login`.
2. El navegador manda `GET /login` y recibe el HTML del formulario.
3. Al pulsar «Entrar», el navegador manda `POST /login` con el usuario y la
   contraseña en el cuerpo de la petición, no en la URL.
4. Si la contraseña es correcta, el servidor responde `302 Found` con una
   cabecera `Location: /mi-cuenta` y una cookie de sesión; si no, responde
   `401 Unauthorized`.
5. El navegador sigue la redirección y pide `/mi-cuenta`, ahora con la cookie.

Resultado esperado, tal y como lo mostraría `curl -i` (salida ilustrativa, **no
ejecutada** en esta sesión):

```text
POST /login HTTP/1.1
Host: tienda.example.org
Content-Type: application/x-www-form-urlencoded

usuario=ana&clave=********

HTTP/1.1 302 Found
Location: /mi-cuenta
Set-Cookie: sesion=…; Secure; HttpOnly
```

## 5. Código pequeño comentado

Una petición y su respuesta escritas a mano, para ver cada parte del mensaje:

```text
GET /productos/7 HTTP/1.1       # método, ruta y versión del protocolo
Host: tienda.example.org        # obligatorio en HTTP/1.1: a qué servidor pregunto
Accept-Language: es             # prefiero la respuesta en español
User-Agent: navegador-ejemplo   # quién soy yo

HTTP/1.1 200 OK                 # línea de estado: versión, código y frase
Content-Type: application/json  # el cuerpo que viene es JSON
Content-Length: 48              # tamaño del cuerpo en bytes

{"id":7,"nombre":"Cuaderno","precio":4.5}   # cuerpo: los datos
```

## 6. Diagrama (Mermaid)

Intercambio básico entre cliente y servidor:

```mermaid
sequenceDiagram
  participant N as Navegador
  participant S as Servidor
  N->>S: GET /productos/7
  S-->>N: 200 OK con el JSON
  N->>S: GET /estilos.css
  S-->>N: 200 OK con el CSS
  Note over N,S: Cada recurso es una petición nueva
```

HTTP no recuerda: quien necesita identificar a la persona tiene que añadirlo
en cada petición.

```mermaid
flowchart LR
  P1["Petición 1<br/>sin cookie"] --> S["Servidor"]
  P2["Petición 2<br/>con cookie de sesión"] --> S
  S --> R["Respuesta"]

```

> Los diagramas **no se validan automáticamente**: ábrelos en Obsidian, en GitHub
> o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **HTTP ≠ HTTPS**: HTTPS es HTTP sobre TLS (Transport Layer Security), el
  protocolo que cifra la comunicación. Los mensajes son los mismos; cambia el
  canal por el que viajan y el puerto (443 en lugar de 80).
- **HTTP ≠ HTML**: HTML es el contenido que suele viajar dentro del cuerpo de la
  respuesta. HTTP no sabe qué es HTML: transporta lo que le den, incluido JSON.
- **HTTP ≠ API**: una API es una interfaz de programación, un acuerdo sobre qué
  operaciones ofrece un servidor. HTTP es el transporte que se suele usar para
  llamarla.
- **HTTP ≠ URL**: la URL identifica un recurso; HTTP es el protocolo con el que
  se pide y se recibe.
- **HTTP ≠ WebSocket**: WebSocket es otro protocolo distinto, pensado para
  mantener un canal abierto en los dos sentidos. HTTP es petición-respuesta.

## 8. Errores frecuentes

- **Confundir 404 con 500**: el 404 significa «no existe ese recurso» y apunta a
  la petición; el 500 significa «el servidor falló al procesar algo que sí
  existía». Mirar dónde corresponde ahorra horas.
- **Meter datos sensibles en la URL**: la URL se guarda en el historial, en los
  registros del servidor y en los proxies. Usa el cuerpo de la petición y HTTPS.
- **Creer que HTTP guarda estado**: entre dos peticiones no se guarda nada; para
  identificar a la persona hay que usar una cookie, una cabecera u otro
  mecanismo añadido.
- **Enviar el cuerpo sin `Content-Type`**: el servidor no sabe cómo interpretar
  `usuario=ana&clave=…` si no se declara
  `application/x-www-form-urlencoded` o `application/json`.
- **Usar `GET` para acciones que cambian datos**: un `GET` debería ser seguro.
  Además de ser incorrecto, facilita ataques como el [CSRF](csrf.md).
- **Suponer que enviar una petición garantiza que llegó**: la conexión puede
  fallar a mitad. El protocolo tiene códigos y cabeceras para eso, pero la
  aplicación debe decidir qué hace si no hay respuesta.

## 9. Tres preguntas de repaso

1. ¿Quién inicia la comunicación en HTTP y qué mensajes intercambian?
2. ¿Qué significa que HTTP sea un protocolo sin estado?
3. ¿Qué partes tiene una petición HTTP y qué partes tiene una respuesta?

### Respuestas

1. Siempre inicia el cliente, normalmente el navegador. Envía un mensaje de
   petición y recibe un mensaje de respuesta; el servidor no empieza una
   conversación por su cuenta.
2. Significa que el servidor no guarda información de una petición a la
   siguiente: cada petición se puede entender por sí sola. Si la aplicación
   necesita identificar a la persona, esa información tiene que viajar en cada
   petición, por ejemplo en una cookie.
3. La petición lleva una línea de petición (método, ruta y versión), cabeceras
   opcionales y, si el método lo permite, un cuerpo con datos. La respuesta lleva
   una línea de estado (versión, código de tres cifras y frase), cabeceras y, si
   procede, un cuerpo con el recurso pedido.

## 10. Términos relacionados

- [Evolución del protocolo HTTP](versiones-http.md) — qué cambió entre HTTP/0.9,
  1.0, 1.1, 2 y 3.
- [Códigos de estado HTTP](codigos-estado.md) — las cinco clases de códigos que
  contiene la línea de estado.
- [CSRF](csrf.md) — un ataque que abusa justamente de las cookies que HTTP no
  controla.
- [Tomcat Servlet](tomcat-servlet.md) — un servidor que recibe estas peticiones y
  las entrega a clases Java.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear fichas propias para: API, JSON, HTTPS, cookie, métodos HTTP,
DNS.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (documentación oficial):
  - [MDN — Generalidades del protocolo HTTP](https://developer.mozilla.org/es/docs/Web/HTTP/Guides/Overview)
    (definición, arquitectura cliente-servidor, ausencia de estado, flujo de una
    sesión y formato de los mensajes).
  - [MDN — Mensajes HTTP](https://developer.mozilla.org/es/docs/Web/HTTP/Guides/Messages)
    (partes de una petición y de una respuesta).
  - [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
    (sección 3.3, HTTP como protocolo sin estado; sección 9, definición de los
    métodos y cuáles son seguros).
- Límites:
  - **No se ha ejecutado ninguna petición** en esta sesión: el ejemplo de la
    sección 4 y el bloque de la sección 5 son transcripciones ilustrativas, no una
    salida real de un servidor.
  - Los pasos de DNS y de apertura de la conexión TCP se incluyen como contexto:
    el RFC 9110 los menciona como capas inferiores, pero no los define.
  - No se ha comprobado el comportamiento de HTTP/2 ni de HTTP/3 más allá de lo
    que dice la documentación enlazada.
  - El contraste con WebSocket del apartado 7 es conocimiento general: no se ha
    enlazado una fuente concreta para esa afirmación.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->