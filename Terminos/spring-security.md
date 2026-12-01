---
termino: Spring Security
fecha_creacion: 2026-12-01
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [seguridad, spring, spring-boot, java, autenticacion, autorizacion, http]
---

# Spring Security

## 1. Definición breve

**Spring Security** es el framework de Spring que se encarga de tres cosas:
quién entra en la aplicación (**autenticación**), qué puede hacer cada persona
dentro (**autorización**) y la protección frente a ataques habituales (CSRF,
cabeceras de seguridad, peticiones mal formadas).

La documentación oficial lo resume así: *«Spring Security is a framework that
provides authentication, authorization, and protection against common attacks.
With first class support for securing both imperative and reactive applications,
it is the de-facto standard for securing Spring-based applications»*
([Spring Security — Overview](https://docs.spring.io/spring-security/reference/index.html)).

## 2. Explicación paso a paso

1. Añades la dependencia de Spring Security al proyecto. En una app Spring Boot
   basta con tenerla en el classpath: a partir de ese momento **todo lo que
   publiques queda protegido**, no solo lo configures a mano.
2. El contenedor de servlets (por ejemplo [Tomcat](tomcat-servlet.md)) crea una
   cadena de filtros (`FilterChain`) con los filtros y el servlet que deben
   atender la petición, según la ruta. En una app Spring MVC el servlet es el
   `DispatcherServlet`.
3. Un filtro llamado `DelegatingFilterProxy` hace de puente entre el contenedor
   de servlets y el contexto de Spring: el contenedor registra filtros por su
   cuenta y no conoce los beans de Spring, así que delega el trabajo en un bean
   que sí es un filtro.
4. Ese bean es `FilterChainProxy`, el punto de entrada de Spring Security. Elige
   la primera `SecurityFilterChain` que coincide con la petición (puede haber
   varias, por ejemplo una para `/api/**` con tokens y otra para la web con
   formulario).
5. Los filtros de seguridad de esa cadena se ejecutan **en orden**: primero la
   protección contra ataques, después la autenticación y al final la
   autorización. La documentación muestra este resultado para una configuración
   con `csrf`, `httpBasic`, `formLogin` y `authorizeHttpRequests`:
   `CsrfFilter` → `BasicAuthenticationFilter` y
   `UsernamePasswordAuthenticationFilter` → `AuthorizationFilter`
   ([Servlet Architecture](https://docs.spring.io/spring-security/reference/servlet/architecture.html)).
6. Si todo va bien, la petición continúa hacia el `DispatcherServlet` y el
   controlador responde con normalidad.
7. Si falla, el `ExceptionTranslationFilter` convierte las excepciones en
   respuestas HTTP: si no hay sesión, pide credenciales (401 en una API o
   redirección al formulario de login); si hay sesión pero sin permiso, responde
   403. Guarda además la petición original en un `RequestCache` para repetirla
   cuando el usuario se autentique.

**Idea clave:** la parte servlet de Spring Security está construida sobre los
filtros de servlet, no sobre el controlador. Por eso la seguridad se aplica
*antes* de llegar a tu código: *«Spring Security's Servlet support is based on
Servlet Filters»* (misma página de arquitectura).

## 3. Para qué sirve y cuándo se utiliza

- Sirve para **identificar al usuario**: formulario de login, HTTP Basic, token,
  OAuth2, SAML2, passkeys.
- Sirve para **restringir el acceso**: qué rutas y qué métodos puede usar cada
  perfil (`permitAll`, `hasRole`, `hasAuthority`…).
- Sirve para **defender la app sin escribir tú la defensa**: token anti-CSRF,
  cabeceras de seguridad y cortafuegos de peticiones.
- Se usa **siempre** que la aplicación tenga usuarios, zonas privadas o una API
  pública. En un proyecto Spring Boot se añade desde el principio, no al final.
- Se usa en **aplicaciones servlet** (Spring MVC) y también en **aplicaciones
  reactivas** (WebFlux), con la misma idea y clases distintas.

Autenticación y autorización no son lo mismo:

| Pregunta que responde | Concepto | Ejemplo en DAW |
|---|---|---|
| ¿Quién eres? | Autenticación | Login con usuario y contraseña |
| ¿Qué puedes hacer? | Autorización | Solo un administrador entra en `/admin/**` |

## 4. Ejemplo práctico relacionado con DAW

Una API de tareas con dos zonas: `/api/publicos/**` abierta y
`/api/privados/**` que exige sesión. Con la configuración de la sección 5:

```text
GET /api/publicos/estado        → 200 + {"estado":"ok"}      (permitAll)
GET /api/privados/tareas        → 401 + cabecera WWW-Authenticate
                                   (no hay sesión: pide credenciales)
GET /api/privados/tareas        → 200 + [{"id":1,"titulo":"Comprar pan"}]
                                   (con credenciales válidas)
```

La diferencia entre 401 y 403 importa al depurar: 401 significa «no sé quién
eres», 403 significa «sé quién eres, pero no puedes entrar».Más detalle en
[Códigos de estado HTTP](codigos-estado.md).

Este ejemplo **no se ha ejecutado**: muestra el comportamiento que documenta
Spring Security, no una sesión real de esta ficha.

## 5. Código pequeño comentado

Configuración mínima con bean `SecurityFilterChain`, que es el estilo actual de
Spring Security 7:

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(Customizer.withDefaults())          // token anti-CSRF activado
            .httpBasic(Customizer.withDefaults())     // login con usuario y clave
            .authorizeHttpRequests(authorize -> authorize
                .requestMatchers("/api/publicos/**").permitAll() // zona abierta
                .anyRequest().authenticated()                     // resto: con sesión
            );
        return http.build();
    }

}
```

Las reglas de `authorizeHttpRequests` se leen **en orden** y se aplica la
primera que coincide: si la ruta empieza por `/api/publicos/`, pasa; cualquier
otra petición requiere autenticación.

Reglas de la DSL que más se usan: `permitAll`, `denyAll`, `hasAuthority("USER")`,
`hasRole("ADMIN")` (añade el prefijo `ROLE_` por ti), `hasAnyRole`, `access(...)`
para lógica propia ([Authorize HTTP Requests](https://docs.spring.io/spring-security/reference/servlet/authorization/authorize-http-requests.html)).

## 6. Diagrama (Mermaid)

Recorrido de una petición por la cadena de filtros:

```mermaid
sequenceDiagram
    participant C as Cliente
    participant T as Contenedor de servlets
    participant P as FilterChainProxy
    participant F as Filtros de seguridad
    participant D as DispatcherServlet
    C->>T: GET /api/privados/tareas
    T->>P: crea la FilterChain
    P->>F: elige la SecurityFilterChain que coincida
    F->>F: CsrfFilter (proteccion)
    F->>F: filtros de autenticacion
    F->>F: AuthorizationFilter
    alt Sin credenciales o sin permiso
        F-->>C: 401 (no autenticado) o 403 (sin permiso)
    else Con credenciales y permiso
        F->>D: continua la cadena
        D-->>C: 200 + JSON
    end
```

Y qué pasa cuando la petición llega sin sesión a una zona privada:

```mermaid
flowchart TD
  A[Pido una zona privada sin sesion] --> B[AuthorizationFilter: no autenticado]
  B --> C[ExceptionTranslationFilter detecta<br/>que no hay sesion]
  C --> D[Guarda la peticion en RequestCache]
  D --> E[Pide credenciales: AuthenticationEntryPoint]
  E --> F[Envio usuario y contrasena]
  F --> G[El filtro de autenticacion valida<br/>y guarda el SecurityContext]
  G --> H[RequestCacheAwareFilter repite<br/>la peticion guardada]
  H --> I[AuthorizationFilter: si tiene permiso]
  I --> J[200 + JSON]
```

> Los dos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **Autenticación ≠ autorización**: la primera prueba quién eres, la segunda qué
  se te permite hacer. Puedes estar autenticado y recibir un 403.
- **Spring Security ≠ Spring Authorization Server**: el framework protege una
  aplicación; el servidor de autorización emite tokens para otras aplicaciones
  (OAuth2). Son proyectos distintos de Spring.
- **Filtro ≠ servlet**: los filtros envuelven la petición antes del servlet; el
  servlet es el que ejecuta tu controlador. Por eso Spring Security se configura
  con filtros y no dentro del controlador. Ver [Tomcat Servlet](tomcat-servlet.md).
- **`SecurityFilterChain` ≠ `FilterChain` del contenedor**: la cadena del
  contenedor es de servlets y filtros; la `SecurityFilterChain` es la lista de
  filtros de seguridad que Spring Security aplica a esa petición.
- **Spring Security ≠ solo el login**: el login es una parte. Las reglas de
  autorización, el token anti-CSRF y las cabeceras de seguridad también son
  Spring Security.
- **`permitAll` ≠ `ignoring()`**: la documentación recomienda `permitAll` porque
  así Spring Security sigue escribiendo las cabeceras de seguridad; con
  `ignoring()` la petición se salta toda la cadena.

## 8. Errores frecuentes

- **Olvidarse de `permitAll` en la zona pública**: como Spring Security exige
  autenticación en todas las peticiones por defecto, el CSS, el registro o el
  estado de salud devuelven 401. Añade las rutas públicas antes de `anyRequest()`.
- **Poner las reglas en el orden equivocado**: se aplica la primera que coincide.
  Si `anyRequest()` va delante, las reglas de debajo no se ejecutan nunca.
- **Desactivar CSRF «para que funcione»**: en una web con formulario deja el
  ataque vuelto a abrir. Ver [CSRF](csrf.md).
- **Confundir 401 y 403 al depurar**: 401 es problema de autenticación (no hay
  sesión o credenciales inválidas); 403 es de autorización (falta el rol).
- **Declarar un filtro propio como bean sin más**: Spring Boot lo registra
  también en el contenedor y el filtro se ejecuta dos veces. La documentación
  propone declarar un `FilterRegistrationBean` con `setEnabled(false)` para que
  solo lo añada `HttpSecurity`.
- **Añadir un filtro propio en el sitio equivocado**: el orden importa. Un filtro
  de autenticación va después de `LogoutFilter`; uno de autorización, después de
  `AnonymousAuthenticationFilter`.
- **Esperar respuestas explicativas**: Spring Security no pone el motivo en el
  cuerpo de la respuesta. Para ver por qué rechaza una petición hay que subir el
  log: `logging.level.org.springframework.security=TRACE`.

## 9. Tres preguntas de repaso

1. ¿Qué tres funciones cubre Spring Security según su documentación?
2. En una app Spring MVC, ¿en qué punto de la petición actúa Spring Security?
3. ¿Qué diferencia hay entre un 401 y un 403 que devuelve Spring Security?
4. ¿Por qué las reglas de `authorizeHttpRequests` se escriben de la más concreta
   a la más general?

### Respuestas

1. Autenticación, autorización y protección frente a ataques habituales (CSRF,
   cabeceras de seguridad y peticiones peligrosas).
2. En los filtros de servlet, antes de llegar al `DispatcherServlet`: entra por
   `FilterChainProxy`, elige la `SecurityFilterChain` que coincide y ejecuta sus
   filtros (protección, autenticación, autorización).
3. El 401 significa que la petición no está autenticada: Spring Security pide
   credenciales. El 403 significa que está autenticada pero no tiene permiso: no
   hay nada que pedir, la decisión ya está tomada.
4. Porque se aplica la primera regla que coincide con la petición. Si
   `anyRequest()` fuese la primera, las reglas específicas de debajo nunca se
   evaluarían.

## 10. Términos relacionados

- [Tomcat Servlet](tomcat-servlet.md) — el contenedor que ejecuta los filtros y
  el servlet por donde entra la petición.
- [HTTP](http.md) — el protocolo cuyas peticiones, cabeceras y códigos de estado
  maneja Spring Security.
- [Códigos de estado HTTP](codigos-estado.md) — 401 y 403, los dos códigos que
  devuelve Spring Security.
- [CSRF](csrf.md) — uno de los ataques que Spring Security bloquea con su token.
- [Beans de Spring](beans-spring.md) — la `SecurityFilterChain` es un bean que se
  configura con `@Bean`.
- [Anotaciones de Spring Boot para una API REST](anotaciones-api-rest-spring.md) —
  las rutas que Spring Security protege.
- [GlobalExceptionHandler en Spring Boot](globalexceptionhandler.md) — los errores
  de la aplicación, distintos de los de seguridad.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: autenticación, autorización, roles y
permisos, JWT, OAuth2, sesiones HTTP.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas el 2026-12-01:
  - [Spring Security — Overview](https://docs.spring.io/spring-security/reference/index.html)
    (definición de authentication, authorization y protection against common
    attacks; «de-facto standard for securing Spring-based applications»).
  - [Spring Security — Servlet Architecture](https://docs.spring.io/spring-security/reference/servlet/architecture.html)
    (filtros de servlet, `DelegatingFilterProxy`, `FilterChainProxy`,
    `SecurityFilterChain`, orden de filtros, `ExceptionTranslationFilter`,
    `RequestCache`, logging a nivel TRACE).
  - [Spring Security — Authorize HTTP Requests](https://docs.spring.io/spring-security/reference/servlet/authorization/authorize-http-requests.html)
    (`requestMatchers`, `permitAll`, `denyAll`, `hasAuthority`, `hasRole`,
    orden de las reglas, `AuthorizationFilter` el último, todos los despachos
    autorizados, `permitAll` frente a `ignoring`).
  - Secciones relacionadas de la misma referencia, para ampliar:
    [Authentication](https://docs.spring.io/spring-security/reference/features/authentication/index.html),
    [Password Storage](https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html),
    [Protection Against Exploits](https://docs.spring.io/spring-security/reference/features/exploits/index.html).
- Límites:
  - Las páginas consultadas corresponden a la versión **7.2.0** de Spring
    Security, la que publica la documentación hoy. En otras versiones los
    nombres de métodos y los filtros pueden variar.
  - Ningún código de esta ficha se ha compilado ni ejecutado: los ejemplos están
    tomados de la documentación oficial y las respuestas HTTP descritas son las
    esperadas según esa documentación, no el resultado de una prueba real.
  - Los métodos exactos de autenticación (formulario, básica, OAuth2, SAML2,
    passkeys) solo se enumeran: cada uno tiene su propia página de referencia y
    merece ficha aparte.
  - La configuración de usuarios concretos (en memoria, JDBC, `UserDetailsService`)
    no se desarrolla: pertenece a la ficha de autenticación pendiente.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->