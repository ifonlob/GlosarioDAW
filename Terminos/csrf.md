---
termino: CSRF
fecha_creacion: 2026-10-23
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [seguridad, web, http, cookies, owasp, ataque, sesion, tokens]
---

# CSRF

## 1. Definición breve

**CSRF** (*Cross-Site Request Forgery*, «falsificación de petición en sitios
cruzados») es un ataque en el que una web maliciosa consigue que **tu navegador**
envíe una petición a otra web donde tienes la sesión abierta, sin que tú quieras.

MDN lo define en una frase: *«In a cross-site request forgery (CSRF) attack, an
attacker tricks the user or the browser into making an HTTP request to the target
site from a malicious site. The request includes the user's credentials and causes
the server to carry out some harmful action, thinking that the user intended it»*.

El nombre describe el truco: la petición es auténtica (lleva tu cookie de sesión),
pero está **falsificada** en su origen. Resuelve, para el atacante, el problema de
que no puede robarte la cookie: no la necesita, la usa donde está.

## 2. Explicación paso a paso

**Mecanismo del ataque**

1. **Tienes la sesión abierta.** Entras en una web de confianza (tu banco, el
   campus virtual) y el servidor te da una **cookie de sesión** para reconocerte.
2. **Sin cerrar sesión, visitas otra web.** Puede llegar por un enlace, un
   anuncio o una búsqueda. La web la controla el atacante.
3. **Esa web esconde una petición.** Un formulario oculto (`<form>` con campos
   `hidden`), una etiqueta `<img>` o una llamada `fetch()` apuntan al banco. Los
   datos (destinatario, cantidad, email nuevo) los elige el atacante.
4. **La petición se envía sola.** Con `<script>document.forms[0].submit();</script>`
   o con la simple carga de la imagen, el navegador lanza la petición sin que
   pulses nada.
5. **El navegador añade tu cookie.** Las cookies se envían automáticamente al
   dominio al que pertenecen. El navegador no distingue si la petición nació en una
   página legítima o en una maliciosa.
6. **El servidor obedece.** Ve una cookie válida, cree que la petición la has hecho
   tú y ejecuta la acción: una transferencia, un cambio de correo, un borrado.

**Cómo lo evitan los frameworks**

1. **Token CSRF sincronizado.** Cuando el servidor envía una página, incrusta un
   valor impredecible (el token). La página legítima lo devuelve en cada petición
   que cambia datos y el servidor solo ejecuta la petición si coincide. MDN lo
   explica así: *«when the server serves a page, it embeds an unpredictable value
   in the page, called the CSRF token… the server can then check the token value
   and carries out the request only if it matches»*. El atacante no puede leer el
   token porque pertenece a otra página.
2. **Comprobar el origen con `Sec-Fetch-Site`.** Los navegadores añaden cabeceras
   de *fetch metadata* que dicen si la petición es `same-origin`, `same-site`,
   `cross-site` o la inició la persona. El servidor rechaza las que no espera.
3. **Evitar las peticiones «simples».** Las peticiones con `Content-Type` simple
   (`application/x-www-form-urlencoded`, por ejemplo) se pueden enviar desde otro
   sitio sin comprobación previa. Si la API exige `application/json` o una
   cabecera personalizada, el navegador obliga a una preflight CORS que bloquea el
   envío silencioso.
4. **`SameSite` como defensa en profundidad.** El atributo de la cookie
   (`Lax`, `Strict` o `None`) indica al navegador cuándo debe enviarla en
   peticiones cruzadas. MDN lo presenta como capa adicional, no como defensa
   única: *«the SameSite cookie attribute, which can be used to provide defense in
   depth alongside either of the previous methods»*.

En la práctica, los frameworks lo aplican por ti: activan el token en los
formularios que generan, añaden la comprobación de origen en el middleware y
rechazan con `403 Forbidden` lo que no pasa el filtro.

**Idea clave:** MDN resume las tres condiciones que hacen posible el ataque: la web
*«uses HTTP requests to change some state on the server»*, *«uses only cookies to
validate that the request came from an authenticated user»* y *«uses only
parameters in the request that an attacker can predict»*. Quitar cualquiera de las
tres rompe el ataque.

## 3. Para qué sirve y cuándo se utiliza

- Sirve para **nombrar el ataque** y hablar de sus defensas con precisión.
- Se estudia en cualquier web con **sesión y formularios**: banca, tiendas, campus
  virtual, paneles de administración.
- Se revisa en **auditorías de seguridad**: la OWASP mantiene una guía de
  prevención que es la referencia habitual.
- Se aplica **siempre que haya una acción que cambie datos** en el servidor:
  transferir, cambiar correo, borrar, dar de alta.
- Se usa **menos en las API sin sesión**: si la autenticación va en una cabecera
  `Authorization` que el navegador no añade solo, el ataque pierde su vehículo.

| Defensa | Qué aporta | Límite |
|---|---|---|
| Token CSRF sincronizado | Valor impredecible que la web maliciosa no puede leer | Hay que enviarlo en cada acción y compararlo en el servidor |
| Token por doble envío (*double-submit cookie*) | No guarda estado en el servidor | Más débil si hay un subdominio comprometido |
| `Sec-Fetch-Site` | El navegador informa del origen de la petición | Depende de que el navegador lo envíe |
| No usar peticiones «simples» | Fuerza una preflight CORS | Solo vale para peticiones hechas con JavaScript |
| `SameSite` en la cookie | El navegador no la manda en muchos casos cruzados | Defensa en profundidad, no única |
| No usar `GET` para cambiar datos | Quita el vector más fácil (`<img>`, enlaces) | No protege los `POST` por sí solo |

## 4. Ejemplo práctico relacionado con DAW

El campus virtual tiene una acción `POST /cambiar-email`. Si la sesión se
identifica solo con una cookie, una web maliciosa puede incluir este formulario
oculto:

```html
<form action="https://campus.example.org/cambiar-email" method="POST">
  <input type="hidden" name="email" value="atacante@ejemplo.com">
</form>
<script>document.forms[0].submit();</script>
```

Al cargar la página, el navegador manda la petición con tu cookie y el correo de
tu cuenta cambia sin que hayas escrito nada. Resultado esperado **sin defensa**:
`200 OK` y el correo cambiado.

El formulario legítimo, en cambio, incluye un campo oculto con el token:

```html
<form action="/cambiar-email" method="POST">
  <input type="hidden" name="csrf_token" value="8f3a9c1e-…">
  <input type="email" name="email">
  <button>Guardar</button>
</form>
```

Resultado esperado **con defensa**: la petición del atacante no lleva el token, el
servidor responde `403 Forbidden` y no cambia nada.

Ninguno de los dos casos se ha ejecutado en esta sesión: son ilustraciones del
mecanismo.

## 5. Código pequeño comentado

La comprobación mínima del lado del servidor, en PHP (lógica ilustrativa):

```php
session_start();                                  // la sesión guarda el token
$tokenRecibido = $_POST['csrf_token'] ?? '';      // lo que llega en el formulario
$tokenGuardado = $_SESSION['csrf_token'] ?? '';

if (!hash_equals($tokenGuardado, $tokenRecibido)) {
    http_response_code(403);                      // no coincide: se rechaza
    exit('Petición no válida');
}
// Si coincide, se continúa: el origen es esta misma web
cambiar_email($_SESSION['usuario_id'], $_POST['email']);
```

`hash_equals()` compara sin revelar por temporización cuánto se parecen las dos
cadenas. El valor del token lo genera el framework al servir la página; la
aplicación solo lo guarda y lo compara.

## 6. Diagrama (Mermaid)

El ataque, paso a paso:

```mermaid
sequenceDiagram
  actor U as Usuaria
  participant M as Web maliciosa
  participant N as Navegador
  participant S as Servidor del banco
  U->>S: Inicia sesión
  S-->>N: Cookie de sesión
  U->>M: Visita la web maliciosa
  M-->>N: HTML con formulario oculto
  N->>S: POST /transferir (con la cookie)
  S-->>N: 200 OK: transferencia hecha
  Note over S: El servidor cree que la petición<br/>la hizo la usuaria
```

La defensa con token:

```mermaid
flowchart TD
  A["Petición que cambia datos"] --> B{¿Lleva token CSRF válido?}
  B -->|No| C["403 Forbidden<br/>no se ejecuta nada"]
  B -->|Sí| D{¿El origen es el esperado?}
  D -->|No| C
  D -->|Sí| E["Se ejecuta la acción"]
```

> Los diagramas **no se validan automáticamente**: ábrelos en Obsidian, en GitHub
> o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **CSRF ≠ XSS**: en XSS el atacante ejecuta su JavaScript *dentro* de tu web y
  puede leer lo que hay en ella; en CSRF solo consigue que tu navegador envíe una
  petición desde otra web. Un XSS puede leer el token CSRF y anular esa defensa.
- **CSRF ≠ CORS**: CORS decide si JavaScript puede **leer** respuestas de otro
  origen. No impide que un formulario envíe una petición cruzada, así que no es
  una defensa CSRF por sí sola.
- **Token CSRF ≠ cookie de sesión**: la cookie dice *quién eres*; el token
  demuestra que la petición salió de tu página y no de un formulario ajeno.
- **`SameSite` ≠ solución completa**: `Lax` no cubre todos los casos y `SameSite`
  protege entre sitios, no entre orígenes del mismo sitio. MDN lo trata como
  defensa en profundidad.
- **CSRF ≠ robo de sesión**: el atacante no obtiene tu cookie ni tu contraseña.
  Usa tu sesión como mensajero mientras la tengas abierta.

## 8. Errores frecuentes

- **Usar `GET` para cambiar datos**: un enlace o una etiqueta `<img>` pueden
  disparar la acción sin formulario. Las acciones que modifican algo van con
  `POST`, `PUT`, `PATCH` o `DELETE`.
- **Confiar solo en `SameSite`**: es una capa más, no la defensa única. Si se
  cambia la configuración de la cookie, la protección desaparece.
- **Poner el token en la URL**: acaba en el historial, en los registros del
  servidor y en la cabecera `Referer`. Va en un campo oculto del formulario o en
  una cabecera.
- **Desactivar la protección CSRF porque da `403`**: el síntoma suele ser que el
  token no se está enviando. Primero se arregla el envío; apagar la defensa en una
  web con sesión deja la puerta abierta.
- **Usar el mismo token para siempre**: si el token no cambia, una petición
  capturada puede reproducirse. Los frameworks lo renuevan por petición o por
  sesión con caducidad.
- **Creer que el token protege de todo**: no evita XSS ni sustituye a comprobar
  permisos en el servidor.

## 9. Tres preguntas de repaso

1. ¿Qué tres condiciones suelen hacer posible un ataque CSRF?
2. ¿Por qué el navegador envía tu cookie aunque la petición salga de otra web?
3. ¿Qué comprueba el servidor cuando recibe un token CSRF?

### Respuestas

1. Que la acción cambie datos en el servidor, que la sesión se identifique solo
   con cookies y que los parámetros de la petición sean predecibles para el
   atacante. Son las tres condiciones que enumera MDN.
2. Porque las cookies se envían automáticamente al dominio al que pertenecen: el
   navegador no distingue si la petición nació en una página legítima o en una
   maliciosa. Por eso la petición llega con credenciales válidas.
3. Comprueba que el token recibido existe y coincide con el asociado a la sesión
   de esa persona. Si falta o no coincide, rechaza la petición, normalmente con
   `403 Forbidden`.

## 10. Términos relacionados

- [HTTP](http.md) — el protocolo por el que viajan la petición, la cookie y el
  token.
- [Códigos de estado HTTP](codigos-estado.md) — el `403` que suele devolver una
  petición rechazada por CSRF.
- [Anotaciones de Spring Boot para una API REST](anotaciones-api-rest-spring.md) —
  dónde se configura la protección en una aplicación Spring.
- [Sniffing](sniffing.md) — qué se ve si alguien captura la petición que el ataque
  envía.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear fichas propias para: cookie de sesión, XSS, CORS, `SameSite`,
token CSRF.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (documentación oficial):
  - [MDN — Cross-site request forgery (CSRF)](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF)
    (definición del ataque, ejemplo de formulario oculto, las tres condiciones,
    las tres defensas principales y el papel de `SameSite`).
  - [OWASP — Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
    (patrón de token sincronizado, doble envío de cookie, cabeceras de *fetch
    metadata*, verificación del origen, `SameSite` y CSRF en formularios de
    inicio de sesión).
- Límites:
  - **No se ha ejecutado ni probado ningún ataque** ni ningún código en esta
    sesión: los ejemplos de las secciones 4 y 5 son ilustrativos.
  - No se ha comprobado el comportamiento de Spring Security en un proyecto real:
    lo relacionado con frameworks se ha mantenido en términos generales a partir
    de la documentación citada.
  - No se detallan las variantes avanzadas (doble envío de cookie firmado, CSRF
    del lado del cliente) más allá de nombrarlas en la tabla.
  - La afirmación de que `hash_equals()` evita revelar información por
    temporización es conocimiento general de PHP: no se ha medido.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->