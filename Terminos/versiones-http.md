---
termino: Evolución del protocolo HTTP
fecha_creacion: 2026-10-08
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [http, redes, protocolo, rendimiento, web, versiones]
---

# Evolución del protocolo HTTP

## 1. Definición breve

Las **versiones de HTTP** (0.9, 1.0, 1.1, 2 y 3) son las revisiones del protocolo
con el que navegador y servidor se comunican. Cada versión **conserva** lo que
hacía la anterior y añade algo: primero cabeceras y códigos de estado, después
conexiones que no se cierran, y por último un formato binario y multiplexado.

El problema que resuelve la evolución es siempre el mismo: una página web pide
muchos recursos, y cada petición cuesta tiempo. Las versiones nuevas reducen las
esperas y el volumen transmitido, no cambian el significado de `GET` ni de `404`.

> Esta ficha trata de las **versiones** del protocolo. Si lo que buscas son los
> **métodos** (`GET`, `POST`, `PUT`, `DELETE`…), eso es otra cuestión: se explican
> en la ficha de [HTTP](http.md).

## 2. Explicación paso a paso

1. **HTTP/0.9, el protocolo de una sola línea.** Solo existía `GET`, no había
   cabeceras, ni códigos de estado, ni versión en la petición. MDN lo describe
   así: *«HTTP/0.9 no usa cabeceras HTTP, con lo cual únicamente es posible
   transmitir archivos HTML, y ningún otro tipo de archivos»*. El RFC 9110
   confirma el origen: *«HTTP began as a trivial mechanism for low-latency
   requests, with a single method (GET)»*.
2. **HTTP/1.0 (RFC 1945, mayo de 1996).** Llegan las **cabeceras** en peticiones
   y respuestas, los **códigos de estado** y el método `POST`. Gracias a
   `Content-Type` ya no solo viaja HTML. MDN advierte que este documento es
   informativo, no un estándar oficial.
3. **HTTP/1.1 (RFC 2068, enero de 1997).** La conexión se **reutiliza** en lugar
   de abrirse por cada petición, se formaliza el *pipelining*, se permiten
   respuestas divididas en partes (`chunked`) y la cabecera `Host` permite
   alojar varios dominios en una misma dirección IP.
4. **Dos revisiones y una refundición.** HTTP/1.1 se revisó en el RFC 2616 (junio
   de 1999) y en los RFC 7230 a 7235 (junio de 2014). Desde junio de 2022 la
   semántica la define el RFC 9110, la caché el RFC 9111 y el formato y la
   gestión de conexión de HTTP/1.1 el RFC 9112.
5. **HTTP/2 (RFC 7540, mayo de 2015; sustituido por el RFC 9113, junio de 2022).**
   El mensaje pasa a ser **binario**, se **comprimen las cabeceras** (HPACK) y
   varias peticiones pueden ir **multiplexadas** por la misma conexión. Su base
   fue el protocolo experimental SPDY de Google.
6. **HTTP/3 (RFC 9114, junio de 2022).** HTTP ya no viaja sobre TCP, sino sobre
   **QUIC**, que va sobre UDP e incorpora TLS 1.3. La diferencia práctica
   aparece cuando se pierde un paquete: con HTTP/2 todas las peticiones
   multiplexadas se detienen; con HTTP/3 solo se detiene la afectada.
7. **La versión se negocia.** El cliente anuncia lo que sabe hablar (en HTTP/2 y
   HTTP/3 mediante ALPN durante el saludo TLS; en versiones antiguas, con el
   mecanismo de actualización). Si no hay acuerdo, se usa una versión anterior
   sin que la página deje de funcionar.
8. **La semántica no cambia entre versiones.** Lo que significa `GET`, `404` o
   `Content-Type` es el mismo en HTTP/1.1, HTTP/2 y HTTP/3. Lo que cambia es el
   formato del mensaje «en el cable».

**Idea clave:** la mejora más visible de HTTP/1.1 respecto a HTTP/1.0 es la
conexión que no se cierra. El RFC 9112 lo dice literalmente: *«HTTP/1.1 defaults
to the use of "persistent connections", allowing multiple requests and responses
to be carried over a single connection»* ([RFC 9112, sección 9.3](https://www.rfc-editor.org/rfc/rfc9112.html#section-9.3)).
El RFC 9112 recoge además, en su sección 3.2, el requisito que hizo posible la web
moderna: *«A client MUST send a Host header field in all HTTP/1.1 request
messages»*.

## 3. Para qué sirve y cuándo se utiliza

- Sirve para entender por qué una web con muchas imágenes va **lenta aunque el
  servidor sea rápido**: el cuello de botella está en cómo viajan las peticiones.
- Sirve para interpretar lo que muestra el navegador: en Chrome DevTools, la
  columna *Protocol* indica *«the protocol of the request (for example, h2 for
  HTTP/2, h3 for HTTP/3, etc)»*.
- Sirve para saber si un cambio de versión puede arreglar algo: si la lentitud
  está en una consulta a la base de datos, cambiar de versión no la arregla.
- Se usa como **conocimiento de fondo** en DAW: tu HTML, tu PHP y tus servlets
  son los mismos en cualquiera de las versiones.
- Se consulta al configurar el servidor: Nginx, Apache o Tomcat se configuran
  para ofrecer HTTP/2 o HTTP/3 además de HTTP/1.1.

Comparación de las versiones:

| Versión | Norma | Transporte | Formato del mensaje | Novedad principal |
|---|---|---|---|---|
| HTTP/0.9 | sin RFC (origen en 1990) | TCP | texto, una línea | solo `GET`, sin cabeceras |
| HTTP/1.0 | RFC 1945 (1996) | TCP | texto | cabeceras y códigos de estado |
| HTTP/1.1 | RFC 2068 (1997) y revisiones | TCP | texto | conexión persistente, `Host`, `chunked` |
| HTTP/2 | RFC 7540 (2015), RFC 9113 (2022) | TCP (+TLS) | binario | multiplexación y compresión de cabeceras |
| HTTP/3 | RFC 9114 (2022) | QUIC sobre UDP (+TLS 1.3) | binario | streams independientes, sin bloqueo en cadena |

## 4. Ejemplo práctico relacionado con DAW

Una portada de tienda con **30 imágenes**. Qué ocurre con cada versión:

```text
HTTP/0.9:  no se puede: sin cabeceras no se puede distinguir una imagen de
           un HTML, y la respuesta solo transmite HTML.
HTTP/1.0:  30 peticiones, cada una abre y cierra su conexión TCP.
HTTP/1.1:  30 peticiones sobre la misma conexión, en orden.
HTTP/2:    30 peticiones entrelazadas en una sola conexión, sin orden obligado.
HTTP/3:    igual que HTTP/2, pero un paquete perdido solo detiene su stream.
```

El resultado que ve la clienta es el mismo en los cuatro casos: la página aparece.
Lo que cambia es cuánto tarda. **Aquí no se ha medido ningún tiempo**: la tabla
describe el comportamiento que documentan los RFC, no una prueba ejecutada.

## 5. Código pequeño comentado

Cómo se ve el mismo mensaje en cada familia de versiones (ilustrativo):

```text
# HTTP/1.1: texto plano, se puede leer y escribir a mano
GET /index.html HTTP/1.1        # método, ruta y versión
Host: ejemplo.com               # obligatorio desde HTTP/1.1

# HTTP/2 y HTTP/3: binario, con tramas (frames) que no se leen en un editor
# frame | longitud | tipo | flags | id de stream | payload
# el id de stream es lo que permite varias peticiones a la vez (multiplexación)

# HTTP/2 y HTTP/3 conservan la semántica: el mismo GET sigue siendo un GET
```

MDN describe el cambio de formato en una frase: *«Es un protocolo binario, en
contraposición a estar formado por cadenas de texto»*.

## 6. Diagrama (Mermaid)

Línea de tiempo de las versiones:

```mermaid
flowchart TD
  A["HTTP/0.9<br/>solo GET, sin cabeceras"] --> B["HTTP/1.0 · 1996<br/>cabeceras y códigos de estado"]
  B --> C["HTTP/1.1 · 1997<br/>conexión persistente y Host"]
  C --> D["HTTP/2 · 2015<br/>binario, multiplexado, HPACK"]
  D --> E["HTTP/3 · 2022<br/>sobre QUIC, streams independientes"]
  E -.-> F["La semántica:<br/>GET, POST, 404 no cambian"]
```

Qué pasa cuando se pierde un paquete:

```mermaid
sequenceDiagram
  participant C as Cliente
  participant S as Servidor
  Note over C,S: HTTP/2 (sobre TCP)
  C->>S: stream 1, stream 3, stream 5 (entrelazados)
  S-->>C: se pierde un paquete de la red
  Note over C,S: las tres peticiones esperan la retransmisión
  Note over C,S: HTTP/3 (sobre QUIC)
  C->>S: stream 1, stream 3, stream 5 (entrelazados)
  S-->>C: se pierde un paquete de la red
  Note over C,S: solo el stream afectado espera; los demás siguen
```

> Los diagramas **no se validan automáticamente**: ábrelos en Obsidian, en GitHub
> o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **Versión de HTTP ≠ método HTTP**: la versión dice **cómo viaja** el mensaje
  (0.9, 1.0, 1.1, 2, 3); el método dice **qué pides** (`GET`, `POST`, `DELETE`).
- **HTTP/2 ≠ HTTPS**: la `S` de HTTPS significa que la comunicación va cifrada
  con TLS. Se puede usar HTTP/2 con HTTPS (es lo habitual) o HTTP/1.1 con HTTPS.
- **HTTP/3 ≠ QUIC**: HTTP/3 es el mapeo de la semántica de HTTP sobre QUIC; QUIC
  es el protocolo de transporte. El RFC 9114 se titula, precisamente, *HTTP/3* y
  su sección 1.2 se llama *Delegation to QUIC*.
- **Versión del protocolo ≠ versión del servidor**: Nginx, Apache o Tomcat pueden
  hablar HTTP/1.1 con un cliente antiguo y HTTP/2 con uno moderno, en el mismo
  proceso.
- **`h2` y `h3` ≠ métodos ni versiones de aplicación**: son las etiquetas que usa
  Chrome DevTools para mostrar la versión negociada.

## 8. Errores frecuentes

- **Pensar que hay que reescribir la aplicación para HTTP/2**: no. El modelo de
  petición y respuesta es el mismo; solo cambia el formato del mensaje. MDN lo
  resume diciendo que el uso de HTTP/1.1 o HTTP/2 es transparente para los
  sitios.
- **Esperar que HTTP/3 arregle una web lenta**: si el problema es una consulta
  mal hecha o una imagen de 8 MB, ninguna versión lo soluciona.
- **Confiar en las cifras de adopción**: los porcentajes que publica MDN
  dependen de fuentes externas y cambian cada mes. No los tomes como algo
  estable.
- **Olvidar que HTTP/2 necesita TLS en la práctica**: los navegadores solo
  ofrecen HTTP/2 sobre conexión cifrada, así que «activar HTTP/2» implica tener
  certificado.
- **Intentar escribir a mano un mensaje HTTP/2**: es binario y comprime
  cabeceras. Para depurar se usa la vista del navegador o un proxy que lo
  reconstruya.
- **Confundir *pipelining* con multiplexación**: el *pipelining* de HTTP/1.1
  enviaba varias peticiones en orden y tuvo problemas de implementación; la
  multiplexación de HTTP/2 entrelaza tramas con identificador de stream.

## 9. Tres preguntas de repaso

1. ¿Qué aportó HTTP/1.0 que no tenía HTTP/0.9?
2. ¿Qué dos cosas introduce HTTP/2 respecto a HTTP/1.1?
3. ¿Tu código PHP o tus servlets son distintos en HTTP/1.1 y en HTTP/3?

### Respuestas

1. Las cabeceras, tanto en peticiones como en respuestas, y los códigos de
   estado. Gracias a ellas la respuesta puede decir qué tipo de contenido envía y
   si la petición fue correcta. También aparece el método `POST`, según el RFC
   1945.
2. Un formato de mensaje binario, que no se puede leer como texto, y la
   multiplexación: varias peticiones y respuestas viajando a la vez por la misma
   conexión, con sus cabeceras comprimidas (HPACK).
3. No. La semántica es común a todas las versiones: un `GET` es un `GET` y un
   `404` es un `404`. Cambia el formato con el que el mensaje viaja por la red,
   no lo que tu aplicación escribe.

## 10. Términos relacionados

- [HTTP](http.md) — el protocolo en general: qué es una petición y una respuesta.
- [Códigos de estado HTTP](codigos-estado.md) — desde qué versión existen los
  códigos de estado.
- [Tomcat Servlet](tomcat-servlet.md) — un servidor que negocia estas versiones y
  ejecuta servlets.
- [Sniffing](sniffing.md) — qué se ve al capturar el tráfico de estas peticiones.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear fichas propias para: HTTPS, TLS, TCP, UDP, QUIC, cabeceras
HTTP.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (documentación oficial):
  - [MDN — Evolución del protocolo HTTP](https://developer.mozilla.org/es/docs/Web/HTTP/Guides/Evolution_of_HTTP)
    (HTTP/0.9 y HTTP/1.0, las mejoras de HTTP/1.1, el binario de HTTP/2 y el
    origen en SPDY).
  - [RFC 1945 — HTTP/1.0](https://datatracker.ietf.org/doc/html/rfc1945)
    (mayo de 1996).
  - [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
    (sección 1.2, historia: HTTP/1.1 en 1997, revisado en 1999 y en 2014;
    HTTP/2 y HTTP/3 sobre QUIC).
  - [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112.html)
    (sección 9.3, conexiones persistentes; sección 3.2, cabecera `Host`
    obligatoria).
  - [RFC 9113 — HTTP/2](https://www.rfc-editor.org/rfc/rfc9113.html) (junio de
    2022; sustituye al RFC 7540 de 2015).
  - [RFC 9114 — HTTP/3](https://www.rfc-editor.org/rfc/rfc9114.html) (junio de
    2022; sección 1.1, el bloqueo que provoca la pérdida de un paquete en HTTP/2;
    sección 1.2, delegación en QUIC).
  - [RFC 9000 — QUIC](https://datatracker.ietf.org/doc/html/rfc9000) (*«One of the
    benefits of QUIC is avoidance of head-of-line blocking across multiple
    streams»*).
  - [Chrome DevTools — referencia de Network](https://developer.chrome.com/docs/devtools/network/reference)
    (la columna *Protocol* muestra `h2` o `h3`).
- Límites:
  - Las fechas de HTTP/1.0, HTTP/1.1, HTTP/2 y HTTP/3 se han tomado de la
    portada del RFC correspondiente. MDN da noviembre de 1996 para HTTP/1.0: aquí
    se usa mayo de 1996, que es lo que dice el RFC 1945.
  - **HTTP/0.9 no tiene RFC propio**: su descripción se ha tomado de MDN y del
    resumen histórico del RFC 9110. La fecha exacta de 0.9 no está fijada en
    ninguna fuente primaria.
  - La página de evolución de MDN en español **no menciona HTTP/3 ni QUIC**: lo
    relacionado con HTTP/3 procede de los RFC.
  - **No se ha medido ningún tiempo de carga** ni se ha capturado tráfico en esta
    sesión: la comparación de la sección 4 es la descripción del comportamiento
    documentado, no un resultado medido.
  - No se ha comprobado la negociación ALPN en un servidor real.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->