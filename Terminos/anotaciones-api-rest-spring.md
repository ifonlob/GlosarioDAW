---
termino: Anotaciones de Spring Boot para una API REST
fecha_creacion: 2026-10-20
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [spring-boot, spring, api-rest, anotaciones, java, json, http]
---

# Anotaciones de Spring Boot para una API REST

> En el material de clase se les llama «etiquetas». En el código y en la
> documentación oficial se llaman **anotaciones**: empiezan por `@` y se escriben
> delante de una clase, un método o un parámetro. Una anotación no es un
> comentario: Spring la lee en tiempo de ejecución y cambia el comportamiento de
> la aplicación.

## 1. Definición breve

Una **anotación** es una marca que le dice a Spring qué hacer con la clase, el
método o el parámetro que tiene debajo. En una API REST, un grupo pequeño de
anotaciones conecta una URL y un verbo HTTP con un método Java, recoge los datos
de la petición y devuelve la respuesta en JSON.

El problema que resuelve: sin ellas habría que escribir a mano el análisis de la
URL, la lectura de la query y de las cabeceras, la conversión de JSON a objetos
y la elección del código de estado. Las anotaciones delegan todo eso en Spring.

## 2. Explicación paso a paso

1. **Marcas la clase principal** con `@SpringBootApplication`. Con esa única
   anotación se activan la autoconfiguración, el escaneo de componentes y la
   configuración propia de Spring Boot.
2. **Declaras el controlador** con `@RestController`. A partir de ahí, la clase
   es un bean que devuelve datos (normalmente JSON) en lugar de vistas HTML.
3. **Asignas la ruta base** con `@RequestMapping` en la clase, por ejemplo
   `/api/pedidos`, para no repetirla en cada método.
4. **Asignas verbo y ruta a cada método** con `@GetMapping`, `@PostMapping`,
   `@PutMapping`, `@PatchMapping` o `@DeleteMapping`. Un método solo atiende las
   peticiones que coinciden con su verbo y su ruta.
5. **Recoges los datos de la petición** con `@PathVariable` (valores dentro de la
   ruta), `@RequestParam` (query o formulario), `@RequestHeader` (cabeceras) y
   `@RequestBody` (cuerpo JSON completo).
6. **Validas la entrada** con `@Valid` sobre el parámetro, junto a las reglas de
   Jakarta Bean Validation (`@NotBlank`, `@Min`, `@Positive`).
7. **Respondes**. El valor devuelto se convierte a JSON (Jackson); el código de
   estado puede fijarse con `@ResponseStatus` o devolviendo un `ResponseEntity`.
8. **Centralizas los errores** con `@RestControllerAdvice` y `@ExceptionHandler`
   para que cualquier excepción se convierta en una respuesta JSON con su código.

**Idea clave:**

> «A single `@SpringBootApplication` annotation can be used to enable those
> three features, that is: `@EnableAutoConfiguration`: enable Spring Boot's
> auto-configuration mechanism; `@ComponentScan`: enable `@Component` scan on
> the package where the application is located; `@SpringBootConfiguration`:
> enable registration of extra beans in the context or the import of additional
> configuration classes.»
> («Una única anotación `@SpringBootApplication` puede usarse para activar esas
> tres características: `@EnableAutoConfiguration` activa el mecanismo de
> autoconfiguración de Spring Boot; `@ComponentScan` activa el escaneo de
> `@Component` en el paquete donde está la aplicación; `@SpringBootConfiguration`
> permite registrar beans adicionales en el contexto o importar clases de
> configuración.»)
> — [Spring Boot — Using the @SpringBootApplication Annotation](https://docs.spring.io/spring-boot/reference/using/using-the-springbootapplication-annotation.html)

La anotación del arranque es la que pone en marcha todo lo demás: sin ella, el
controlador no se registra y sus rutas no responden.

### Las anotaciones, una a una

| Anotación | Dónde va | Qué hace |
|---|---|---|
| `@SpringBootApplication` | Clase principal | Arranca Spring Boot: autoconfiguración, escaneo de componentes y configuración. |
| `@RestController` | Clase | Controlador REST. Equivale a `@Controller` + `@ResponseBody`: cada método devuelve el cuerpo de la respuesta. |
| `@RequestMapping` | Clase o método | Asigna una ruta. En la clase se usa como prefijo común. |
| `@GetMapping` | Método | Atiende peticiones GET. Atajo de `@RequestMapping(method = RequestMethod.GET)`. |
| `@PostMapping` | Método | Atiende peticiones POST, las que suelen crear un recurso. |
| `@PutMapping` | Método | Atiende peticiones PUT, que sustituyen un recurso completo. |
| `@PatchMapping` | Método | Atiende peticiones PATCH, que modifican solo una parte del recurso. |
| `@DeleteMapping` | Método | Atiende peticiones DELETE, que borran un recurso. |
| `@PathVariable` | Parámetro | Recoge un valor que forma parte de la ruta: el `7` de `/pedidos/7`. |
| `@RequestParam` | Parámetro | Recoge un valor de la query o de un formulario: `?pagina=1`. |
| `@RequestHeader` | Parámetro | Recoge una cabecera HTTP, por ejemplo `Authorization` o `User-Agent`. |
| `@RequestBody` | Parámetro | Lee el cuerpo de la petición y lo convierte de JSON a objeto Java. |
| `@ResponseStatus` | Método | Fija el código HTTP de la respuesta, por ejemplo `201 Created`. |
| `@Valid` | Parámetro | Activa las reglas de validación (`@NotBlank`, `@Min`…) sobre el objeto recibido. |
| `@RestControllerAdvice` | Clase | Aplica sus manejadores de errores a todos los controladores y devuelve JSON. |
| `@ExceptionHandler` | Método | Indica qué excepción atiende ese método y qué respuesta devuelve. |

### Las que no son de la capa web

`@Service`, `@Repository`, `@Component`, `@Configuration` y `@Bean` declaran
**beans** (objetos que Spring crea y gestiona), pero no conectan URLs con
métodos. Se explican en [Bean (Spring Boot)](beans-spring.md). `@Autowired`
tampoco es necesaria cuando la inyección se hace por constructor y hay un único
constructor.

## 3. Para qué sirve y cuándo se utiliza

- Sirve para **unir el mundo HTTP con Java**: una URL y un verbo pasan a ser una
  llamada a un método del controlador.
- Sirve para **leer la petición sin analizarla a mano**: la ruta, la query, las
  cabeceras y el cuerpo JSON llegan como parámetros del método.
- Sirve para **responder en JSON con el código correcto** sin escribir la
  serialización ni el estado a mano.
- Sirve para **validar la entrada** y para **unificar los errores** de todos los
  endpoints en un solo sitio.
- Se usa al crear **controladores REST**, endpoints de una API, validación de
  entrada y manejo común de errores.
- Se usa de forma distinta según el verbo:

| Verbo | Anotación | Uso típico | Respuesta esperada |
|---|---|---|---|
| GET | `@GetMapping` | Leer un recurso o una lista | `200 OK` con el JSON del recurso |
| POST | `@PostMapping` | Crear un recurso | `201 Created` con el recurso creado |
| PUT | `@PutMapping` | Sustituir un recurso completo | `200 OK` con el recurso |
| PATCH | `@PatchMapping` | Modificar parte de un recurso | `200 OK` con el recurso |
| DELETE | `@DeleteMapping` | Borrar un recurso | `204 No Content` sin cuerpo |

## 4. Ejemplo práctico relacionado con DAW

Contexto: la API de pedidos. El frontend necesita consultar un pedido concreto y
crear pedidos nuevos. El controlador mínimo es este:

```java
@RestController
@RequestMapping("/api/pedidos")
public class PedidoController {

    @GetMapping("/{id}")
    public PedidoDTO ver(@PathVariable Long id) { ... }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public PedidoDTO crear(@Valid @RequestBody PedidoEntradaDTO entrada) { ... }
}
```

Con ese código:

- `GET /api/pedidos/7` llama a `ver(7)` y responde `200 OK`.
- `POST /api/pedidos` con un JSON en el cuerpo llama a `crear(...)` y responde
  `201 Created`.

Respuesta de `GET /api/pedidos/7`:

```json
{
  "id": 7,
  "cliente": "Ana Ruiz",
  "total": 120.50,
  "estado": "ENVIADO"
}
```

Cuerpo enviado en `POST /api/pedidos`:

```json
{
  "cliente": "Luis Vera",
  "total": 89.99
}
```

Respuesta del `POST`, con el `id` asignado por la base de datos:

```json
{
  "id": 42,
  "cliente": "Luis Vera",
  "total": 89.99,
  "estado": "NUEVO"
}
```

**Estas respuestas no se han ejecutado**: no se ha arrancado la aplicación en
esta sesión. Los JSON son una escritura a mano del resultado esperado para un
DTO con esos campos.

## 5. Código pequeño comentado

```java
@RestController                        // 1. clase bean que devuelve JSON
@RequestMapping("/api/pedidos")        // 2. prefijo común de todas las rutas
public class PedidoController {

    private final PedidoService servicio;   // 3. dependencia inyectada por Spring

    public PedidoController(PedidoService servicio) {
        this.servicio = servicio;
    }

    @GetMapping("/{id}")              // 4. atiende GET /api/pedidos/7
    public PedidoDTO ver(@PathVariable Long id) {   // 5. el 7 de la ruta
        return servicio.buscar(id);    // 6. 200 OK si el pedido existe
    }

    @PostMapping                       // 7. atiende POST /api/pedidos
    @ResponseStatus(HttpStatus.CREATED)              // 8. responde 201
    public PedidoDTO crear(@Valid @RequestBody PedidoEntradaDTO entrada) {
        return servicio.guardar(entrada);            // 9. JSON → objeto Java
    }
}
```

1. `@RestController` registra la clase como bean web y hace que el valor
   devuelto sea el cuerpo de la respuesta, no el nombre de una vista.
2. `@RequestMapping` en la clase evita repetir `/api/pedidos` en cada método.
3. El servicio es otro bean; Spring lo inyecta por constructor.
4. `@GetMapping` limita el método a las peticiones GET de esa ruta.
5. `@PathVariable` toma el valor de la ruta; si no se envía, la petición no
   coincide con este método.
6. Si el pedido no existe, una excepción lleva la respuesta a `404`, como se ve
   en [GlobalExceptionHandler en Spring Boot](globalexceptionhandler.md).
7. `@PostMapping` sin ruta adicional atiende la ruta base de la clase.
8. `@ResponseStatus` fija el código; sin él la respuesta sería `200 OK`.
9. `@RequestBody` convierte el JSON recibido en el objeto que declara el DTO de
   entrada; `@Valid` aplica las reglas antes de entrar en el método.

Un error común se centraliza así:

```java
@RestControllerAdvice
public class ApiErrores {

    @ExceptionHandler(PedidoNoEncontrada.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ErrorResponse noEncontrado(PedidoNoEncontrada e) {
        return new ErrorResponse("No existe el pedido " + e.getId());  // 404 + JSON
    }
}
```

## 6. Diagrama (Mermaid)

```mermaid
flowchart TD
  A["Cliente: navegador, curl o Insomnia"] -->|"POST /api/pedidos + JSON"| B["DispatcherServlet"]
  B --> C{"¿Qué método tiene<br/>esa ruta y ese verbo?"}
  C -->|"@RequestMapping + @PostMapping"| D["Método del controlador"]
  D --> E["@RequestBody:<br/>JSON → objeto Java"]
  D --> F["@PathVariable / @RequestParam /<br/>@RequestHeader: datos sueltos"]
  E --> G{"@Valid:<br/>¿datos correctos?"}
  G -->|No| H["@RestControllerAdvice +<br/>@ExceptionHandler → 400"]
  G -->|Sí| I["Lógica del servicio<br/>y respuesta"]
  F --> I
  I --> J["@ResponseStatus o ResponseEntity:<br/>200, 201, 204..."]
  J --> K["Jackson convierte el objeto<br/>en JSON"]
  K --> A
  H --> A
```

```mermaid
sequenceDiagram
  participant C as Cliente
  participant S as DispatcherServlet
  participant PC as PedidoController
  participant PS as PedidoService
  participant DB as Base de datos
  C->>S: GET /api/pedidos/7
  S->>PC: @GetMapping("/{id}") + @PathVariable
  PC->>PS: buscar(7)
  PS->>DB: consulta del pedido
  DB-->>PS: datos
  PS-->>PC: PedidoDTO
  PC-->>S: objeto a serializar
  S-->>C: 200 OK + {"id":7,...}
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **Anotación ≠ comentario**: un comentario explica el código para quien lo lee;
  una anotación la lee Spring y cambia el comportamiento de la aplicación.
- **`@RestController` ≠ `@Controller`**: el primero devuelve datos (JSON); el
  segundo devuelve el nombre de una vista HTML (por ejemplo, Thymeleaf).
- **`@PathVariable` ≠ `@RequestParam`**: el primero va dentro de la ruta
  (`/pedidos/7`); el segundo va en la query (`?pagina=1`). `@RequestMapping`
  admite varios verbos; las anotaciones `...Mapping` son atajos para uno solo.
- **`@RequestBody` ≠ `@RequestParam`**: `@RequestBody` lee el cuerpo JSON
  completo; `@RequestParam` lee un valor suelto de la query o de un formulario.
- **`ResponseEntity` ≠ `@ResponseStatus`**: `ResponseEntity` es una clase que
  permite elegir estado, cabeceras y cuerpo; `@ResponseStatus` es una anotación
  que solo fija el código. `@Valid`, por su parte, no es una regla: solo activa
  las reglas (`@NotBlank`, `@NotNull`, `@Min`).

## 8. Errores frecuentes

- **Usar `@Controller` pensando que devuelve JSON**: devuelve una vista y la
  respuesta no es la esperada. Para una API REST se usa `@RestController`.
- **Olvidar `@RequestBody` al crear**: el JSON de entrada no se convierte en
  objeto y el parámetro llega vacío o la petición falla.
- **Marcar un parámetro como obligatorio y no enviarlo**: `@RequestParam` y
  `@RequestHeader` son obligatorios por defecto; si faltan, la respuesta es
  `400 Bad Request`.
- **Creer que `@Valid` valida solo**: sin reglas (`@NotBlank`, `@Min`) y sin la
  dependencia `spring-boot-starter-validation`, no hay nada que comprobar.
- **Usar `@ControllerAdvice` en una API**: sus métodos pueden intentar devolver
  una vista. Para JSON se usa `@RestControllerAdvice`, como se ve en
  [GlobalExceptionHandler en Spring Boot](globalexceptionhandler.md).
- **Devolver la entidad con todos sus campos**: expone datos internos y sensibles.
  Es mejor devolver un DTO, como se explica en [DTO](dtos.md).

## 9. Tres preguntas de repaso

1. ¿Qué dos anotaciones se usan para declarar un controlador REST y su ruta base?
2. ¿Cuál es la diferencia entre `@PathVariable` y `@RequestParam`?
3. ¿Qué hace `@RequestBody`, qué añade `@Valid` y qué código de estado conviene
   devolver al crear un recurso?

### Respuestas

1. `@RestController` en la clase y `@RequestMapping("/api/pedidos")` para el
   prefijo común. Cada método añade su verbo con `@GetMapping`, `@PostMapping`,
   `@PutMapping`, `@PatchMapping` o `@DeleteMapping`.
2. `@PathVariable` recoge un valor que forma parte de la ruta, como el `7` de
   `/pedidos/7`. `@RequestParam` recoge un valor de la query, como `pagina` en
   `/pedidos?pagina=1`.
3. `@RequestBody` lee el cuerpo de la petición y lo convierte de JSON a objeto
   Java. `@Valid` activa las reglas de validación sobre ese objeto; si no se
   cumplen, Spring responde `400 Bad Request` por defecto. Al crear un recurso
   conviene responder `201 Created` con `@ResponseStatus` o con un
   `ResponseEntity`.

## 10. Términos relacionados

- [Bean (Spring Boot)](beans-spring.md) — el controlador es un bean más del
  contenedor.
- [DTO (Data Transfer Object)](dtos.md) — el objeto recomendado para devolver los
  datos en JSON.
- [Códigos de estado HTTP](codigos-estado.md) — qué significa cada código que
  devuelve el controlador.
- [HTTP](http.md) — el protocolo y los verbos que las anotaciones conectan con
  métodos Java.
- [GlobalExceptionHandler en Spring Boot](globalexceptionhandler.md) — el patrón
  que centraliza los errores con `@RestControllerAdvice`.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: `@RequestPart`, `@CookieValue`,
`@CrossOrigin` y configuración de Jackson.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (documentación oficial):
  - [Spring Boot — Using the @SpringBootApplication Annotation](https://docs.spring.io/spring-boot/reference/using/using-the-springbootapplication-annotation.html):
    las tres funciones que activa la anotación (cita traducida en la sección 2).
  - [Spring Framework — Mapping Requests](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-requestmapping.html):
    `@RequestMapping` y las anotaciones por verbo.
  - [Spring Framework — Declaration](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann.html):
    declaración de controladores.
  - [Spring Framework — Method Arguments](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/arguments.html):
    los parámetros de método (`@PathVariable`, `@RequestParam`, `@RequestBody`,
    `@RequestHeader`).
  - [Spring Framework — Validation](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-validation.html):
    `@Valid` y la validación de entrada.
  - [Spring Framework — Controller Advice](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-advice.html):
    `@RestControllerAdvice` y `@ExceptionHandler`.
- Límites:
  - Las páginas consultadas el 2026-12-01 corresponden a Spring Framework 7.1.0
    y Spring Boot 4.2.0. Las anotaciones explicadas existen también en versiones
    3.x, pero no se ha comprobado el proyecto concreto de clase.
  - **No se ha creado ni ejecutado** ningún proyecto: los fragmentos no se han
    compilado y los JSON de la sección 4 son el resultado esperado escrito a
    mano, no una salida real.
  - La lista no es exhaustiva: hay más anotaciones (`@RequestPart`,
    `@CookieValue`, `@CrossOrigin`, `@ModelAttribute`, etc.) que no se explican
    aquí.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->