---
termino: Códigos de estado HTTP
fecha_creacion: 2026-10-08
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [http, api, errores, servidor, php, respuestas]
---

# Códigos de estado HTTP

## 1. Definición breve

El **código de estado** es el número de tres cifras que va en la primera línea de
la respuesta del servidor y que resume qué ha pasado con la petición: si se ha
atendido, si hay que dar un paso más o si ha fallado.

```text
HTTP/1.1 404 Not Found
         ^^^ el código
        ^^^^^^^^^^^ la frase que lo acompaña
```

MDN lo resume en una línea: *«Los códigos de estado de respuesta HTTP indican si se
ha completado satisfactoriamente una solicitud HTTP específica»*.

Resuelve un problema de comunicación: la petición y la respuesta viajan mucho antes
de que nadie sepa si funcionaron. El código es la forma corta y estándar de que el
servidor le diga al cliente (y a quien programa enfrente) qué debe hacer a
continuación.

## 2. Explicación paso a paso

1. **Llega la petición.** El cliente manda método, ruta, cabeceras y, si procede,
   cuerpo. El servidor la lee completa.
2. **El servidor decide cómo ha ido.** Procesa la petición: busca el archivo,
   consulta la base de datos, valida los datos o detecta un fallo.
3. **Escribe la línea de estado.** Primera línea de la respuesta, con tres partes:
   la versión del protocolo, el código de tres cifras y una frase explicativa
   opcional (`HTTP/1.1 200 OK`).
4. **Elige el código por su clase.** El primer dígito indica la clase de respuesta.
   El RFC 9110 lo dice así: *«The first digit of the status code defines the class
   of response. The last two digits do not have any categorization role»*.
5. **Añade las cabeceras que correspondan.** `Content-Type`, `Location`,
   `Allow`, `Retry-After`, `WWW-Authenticate`… Cada código tiene cabeceras propias
   que lo completan.
6. **El cuerpo es independiente.** La respuesta puede llevar HTML, JSON, una
   imagen o nada (`204`). El cuerpo no cambia lo que significa el código.
7. **El cliente actúa según el código.** Lo usa para decidir: seguir, redirigir,
   guardar en caché, volver a intentar, pedir credenciales o mostrar un error.
8. **Si el código no se conoce, se usa su clase.** El RFC 9112 lo expresa de esta
   manera: la respuesta se interpreta *«in light of the semantics defined for that
   status code, if the status code is recognized by that recipient, or in
   accordance with the class of that status code when the specific code is
   unrecognized»*.

**Idea clave:** la clase es más importante que el número concreto. Un cliente bien
escrito solo necesita entender el primer dígito para comportarse correctamente ante
un código que nunca ha visto.

## 3. Para qué sirve y cuándo se utiliza

- Sirve para que el **navegador** sepa qué hacer: recargar, redirigir, mostrar un
  error, descargar un PDF o reenviar la petición.
- Sirve para que tu **JavaScript, PHP o Java** reaccionen: `fetch` devuelve la
  respuesta con su código y tú decides qué pintar.
- Sirve para **depurar**: un 500 apunta al servidor; un 404, a la petición. Sin
  esa distinción no sabes dónde mirar.
- Sirve de **contrato en una API REST**: el cliente y el servidor se comunican
  con métodos, rutas y códigos, sin compartir código.
- Se usa en cada respuesta, siempre, incluso cuando no hay cuerpo: un `204` dice
  «todo bien y no hay nada que devolver».

Las cinco clases que define el RFC 9110:

| Clase | Significado | Traducción práctica |
|---|---|---|
| **1xx** | *Informational* | recibido; el proceso continúa (raro verlo en el navegador) |
| **2xx** | *Successful* | la petición se atendió |
| **3xx** | *Redirection* | hay que dar un paso más, normalmente seguir otra URI |
| **4xx** | *Client Error* | la petición estaba mal o no está permitida |
| **5xx** | *Server Error* | la petición era válida, pero el servidor falló |

Los códigos que más verás en DAW:

| Código | Frase | Cuándo se usa |
|---|---|---|
| **200** | OK | la petición se atendió y hay contenido |
| **201** | Created | se ha creado un recurso; la URI nueva va en `Location` |
| **204** | No Content | atendida, sin cuerpo que devolver |
| **301** | Moved Permanently | el recurso cambió de URI de forma definitiva |
| **302** | Found | cambio temporal: sigue usando la URI original |
| **304** | Not Modified | la copia en caché todavía sirve |
| **400** | Bad Request | la petición está mal formada |
| **401** | Unauthorized | faltan credenciales válidas; el servidor debe enviar `WWW-Authenticate` |
| **403** | Forbidden | la persona está identificada, pero no tiene permiso |
| **404** | Not Found | no existe el recurso o el servidor no quiere decir que existe |
| **405** | Method Not Allowed | el método no vale para ese recurso (debe enviar `Allow`) |
| **409** | Conflict | choca con el estado actual (email repetido, versión desfasada) |
| **418** | *(sin uso)* | código reservado: la broma de abril quedó inutilizada |
| **422** | Unprocessable Content | se entiende, pero el contenido no se puede procesar |
| **429** | Too Many Requests | demasiadas peticiones: hay que esperar (RFC 6585) |
| **500** | Internal Server Error | fallo del servidor al procesarla |
| **502** | Bad Gateway | el servidor intermedio recibió una respuesta inválida |
| **503** | Service Unavailable | el servidor no puede atenderla ahora |
| **504** | Gateway Timeout | el servidor intermedio no obtuvo respuesta a tiempo |

## 4. Ejemplo práctico relacionado con DAW

Un registro de usuario en una aplicación hecha con PHP. Se manda el formulario con
un email que ya existe:

```text
Petición:  POST /registro HTTP/1.1
           Content-Type: application/x-www-form-urlencoded
           email=ana@example.org&clave=********

Resultado esperado: 409 Conflict
           El email ya está registrado y el formulario lo puede avisar
```

Si el email es nuevo y todo va bien:

```text
Resultado esperado: 201 Created
           Location: /usuarios/1
           Cuerpo: {"id":1,"email":"ana@example.org"}
```

Si el PHP falla por una variable mal escrita:

```text
Resultado esperado: 500 Internal Server Error
           Sin detalles en la respuesta: el detalle va al log del servidor
```

Estas salidas son **ilustrativas**: en esta sesión no se ha ejecutado ninguna
petición. Describen lo que documenta el RFC 9110 para cada código.

## 5. Código pequeño comentado

En PHP, con la función oficial `http_response_code()`, cuyo comportamiento (devolver
el código anterior al fijarlo) está documentado en el manual:

```php
// http_response_code(N) fija el código y devuelve el que había antes
$antes = http_response_code(404);      // ahora la respuesta será un 404
echo 'No hemos encontrado ese producto';

// Al crear un recurso, el 201 va acompañado de la URI del recurso nuevo
$resultado = guardar_usuario($_POST['email']);
if ($resultado === true) {
    http_response_code(201);           // 201 = recurso creado
    header('Location: /usuarios/' . $resultado);  // dónde está lo nuevo
}
```

El manual documenta este comportamiento con este resultado: al ejecutar
`http_response_code(404)` y después `http_response_code()`, la salida es `int(200)`
y luego `int(404)`. Es una transcripción del ejemplo del manual, **no una ejecución
propia**.

## 6. Diagrama (Mermaid)

El primer dígito manda: la clase decide dónde mirar el problema.

```mermaid
flowchart TD
  A[Petición del cliente] --> B{Qué clase responde<br/>el servidor}
  B -->|1xx| C[Recibido,<br/>sigue trabajando]
  B -->|2xx| D[Todo bien<br/>200, 201, 204]
  B -->|3xx| E[Hay que dar otro paso<br/>301, 302, 304]
  B -->|4xx| F[La petición está mal<br/>400, 401, 403, 404]
  B -->|5xx| G[El servidor falló<br/>500, 502, 503]
  F -.-> H[Reviso mi código<br/>o mis datos]
  G -.-> I[Reviso el log<br/>del servidor]
```

Una redirección, paso a paso:

```mermaid
sequenceDiagram
  participant N as Navegador
  participant S as Servidor
  N->>S: GET /inicio
  S-->>N: 301 Moved Permanently + Location: /
  Note over N: el navegador guarda que /inicio va a /
  N->>S: GET /
  S-->>N: 200 OK con el HTML
```

> Los diagramas **no se validan automáticamente**: ábrelos en Obsidian, en GitHub
> o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **401 ≠ 403**: el 401 dice «no sé quién eres» y debe ir acompañado de
  `WWW-Authenticate`; volver a identificarse puede resolverlo. El 403 dice «sé
  quién eres, pero no puedes»: identificarse otra vez no cambia nada. El nombre
  «Unauthorized» del 401 despista, porque habla de **autenticación**, no de
  autorización.
- **404 ≠ 500 ≠ 502**: el 404 es que el recurso no existe (o el servidor prefiere
  no decir que existe); el 500 es que el servidor se rompió al procesar algo que
  sí existía; el 502 es que un servidor intermedio recibió una respuesta inválida
  de otro servidor.
- **301 ≠ 302 ≠ 307 ≠ 308**: 301 y 308 son permanentes; 302 y 307, temporales. La
  diferencia práctica: con 307 el navegador **no** debe cambiar de método (un
  `POST` se repite como `POST`), mientras que con 302 los navegadores lo cambiaron
  históricamente a `GET`.
- **Código de estado ≠ página de error**: el 404 es un número en la línea de
  estado; la «página 404» es el HTML que tú enseñas cuando lo recibes.
- **Código de estado ≠ método**: el código dice qué pasó, no cómo se pidió. Dos
  peticiones distintas con el mismo camino y método distinto pueden acabar en 200
  y en 405.
- **418 no es una broma utilizable**: el RFC 9110 lo considera código sin uso y
  reservado precisamente porque se usó como broma con demasiada frecuencia.

## 8. Errores frecuentes

- **Devolver siempre 200 y meter el error dentro del JSON**: el navegador, los
  proxies y las herramientas de monitorización usan el código para decidir. Si
  todo es 200, nadie detecta el fallo.
- **Poner 403 cuando debería ser 401** (o al revés): quien programa enfrente no
  sabrá si debe pedir credenciales o rendirse.
- **Usar 500 para un error del formulario**: si falta el email, la petición del
  cliente estaba mal: toca 400 o 422. El 5xx es para fallos del servidor.
- **Usar 302 cuando el cambio es definitivo**: el navegador vuelve a pedir la URL
  antigua en cada visita. Un 301 le evita el viaje y le permite cachearlo.
- **Escribir 404 en lugar de 403 para ocultar un recurso privado**: es una
  práctica que el RFC 9110 reconoce (*«or is not willing to disclose that one
  exists»*), pero conviene hacerlo a propósito y no por descuido.
- **Inventar códigos propios como 999**: el RFC 9112 obliga a interpretar un
  código desconocido según su clase, así que un 999 se leería como un 5xx. Usa los
  códigos registrados.

## 9. Tres preguntas de repaso

1. ¿Qué diferencia hay entre un error 4xx y un 5xx a la hora de depurar?
2. ¿Qué diferencia real hay entre 401 y 403?
3. ¿Por qué no es buena idea inventar un código como 999?

### Respuestas

1. Un 4xx significa que la petición estaba mal hecha: la ruta no existe, faltan
   campos, el JSON está roto o no hay permiso. La corrección está en el cliente.
   Un 5xx significa que la petición era válida pero el servidor falló al
   procesarla, así que la corrección está en el servidor y la pista en su log.
2. El 401 es «no sé quién eres»: faltan credenciales o no son válidas, y el
   servidor debe acompañarlo con `WWW-Authenticate`; volver a identificarse puede
   resolverlo. El 403 es «sé quién eres, pero no tienes permiso»: identificarse
   otra vez no cambia el resultado.
3. Porque un cliente bien escrito interpreta un código que no conoce por su
   clase, es decir, por el primer dígito. Un 999 empezaría por 9 y se trataría
   como un 5xx, que no es lo que pretendía quien lo inventó. Además, los
   intermediarios y las herramientas solo distinguen las clases conocidas.

## 10. Términos relacionados

- [HTTP](http.md) — qué es una petición y una respuesta, y de dónde sale la línea
  de estado.
- [Evolución del protocolo HTTP](versiones-http.md) — desde qué versión existen
  los códigos de estado.
- [SSR vs CSR](ssr-vs-csr.md) — el mismo 200 puede traer HTML ya escrito o un
  `index.html` vacío.
- [GlobalExceptionHandler en Spring Boot](globalexceptionhandler.md) — convertir
  errores de Java en estos códigos y en JSON.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear fichas propias para: API, REST, métodos HTTP, HTTPS,
cabeceras HTTP.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (documentación oficial):
  - [MDN — Códigos de estado HTTP](https://developer.mozilla.org/es/docs/Web/HTTP/Reference/Status)
    (lista y descripción de los códigos en español).
  - [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
    (sección 15: clases; 15.3, 15.4, 15.5 y 15.6 con el significado de cada código;
    sección 15.5.5, el 404 que también oculta un recurso que existe; sección
    15.5.19, el 418 reservado).
  - [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112.html#section-4)
    (sección 4: la línea de estado, la frase opcional y el tratamiento de los
    códigos desconocidos por su clase).
  - [RFC 6585](https://www.rfc-editor.org/rfc/rfc6585.html) (429 y otros códigos
    que no están en el RFC 9110).
  - [PHP — http_response_code()](https://www.php.net/manual/es/function.http-response-code.php)
    (firma, comportamiento de devolver el código anterior y la salida documentada
    del ejemplo).
- Límites:
  - Los códigos concretos son **extensiones registradas** en el registro del IANA:
    el RFC 9110 define las clases y algunos códigos, y obliga a registrar las
    extensiones. Esta ficha usa los códigos registrados más habituales.
  - **No se ha ejecutado ninguna petición** ni código PHP en esta sesión: los
    ejemplos de las secciones 4 y 5 son transcripciones o ilustraciones, y la
    salida del manual de PHP está citada, no comprobada en local.
  - El nombre de la frase que acompaña al código (`Not Found`, `No Content`…) es
    una convención: el RFC 9112 la define como opcional y los clientes no deben
    fiarse de ella.
  - No se ha comprobado el comportamiento de navegadores concretos con 302 frente
    a 307: lo descrito es lo que dicen los RFC.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->