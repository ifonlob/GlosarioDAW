---
termino: GlobalExceptionHandler en Spring Boot
fecha_creacion: 2026-10-20
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [spring-boot, spring, excepciones, manejo-errores, api-rest, java]
---

# GlobalExceptionHandler en Spring Boot

> **Aviso importante:** `GlobalExceptionHandler` **no es una anotación ni una
> clase de Spring**. Es un **nombre habitual** para una clase propia que se
> marca con `@RestControllerAdvice` y que contiene métodos con
> `@ExceptionHandler`.

## 1. Definición breve

`GlobalExceptionHandler` es el nombre que se le suele dar a una clase de
Spring Boot que **recoge las excepciones de todos los controladores** y las
convierte en una respuesta HTTP con un formato común, normalmente JSON.

Resuelve dos problemas de golpe. Primero, evita repetir el mismo bloque
`try`/`catch` en cada método de cada controlador. Segundo, da a todos los
errores de la API la misma forma, para que el cliente sepa siempre dónde
mirar el código y el mensaje del fallo.

Nota sobre el nombre: la palabra *global* indica que la clase atiende a todos
los controladores, no solo a uno. La clase podría llamarse
`ManejadorDeErrores` y funcionaría igual: lo que importa son las anotaciones
`@RestControllerAdvice` y `@ExceptionHandler`, no el nombre del archivo.

## 2. Explicación paso a paso

1. **Un controlador lanza una excepción** en vez de resolver el error con
   `try`/`catch`. Por ejemplo: `throw new TaskNoEncontrada(id);`.
2. **Spring MVC captura la excepción** durante el procesamiento de la
   petición y busca quién sabe atenderla.
3. **Primero mira los manejadores locales**, es decir, los métodos
   `@ExceptionHandler` declarados dentro del propio controlador.
4. **Después mira los globales**, los declarados en clases anotadas con
   `@ControllerAdvice` o `@RestControllerAdvice`, como `GlobalExceptionHandler`.
5. **Elige el método más específico** para el tipo de excepción: uno que
   atienda `TaskNoEncontrada` gana a otro que atienda `Exception`.
6. **El método construye la respuesta**: el código HTTP (con `@ResponseStatus`
   o devolviendo un `ResponseEntity`) y el cuerpo del error.
7. **Spring serializea el objeto** que devuelve el método y lo escribe como
   cuerpo de la respuesta, en JSON si la API habla JSON.
8. **Si no hay ningún manejador** para esa excepción, Spring Boot responde con
   su error por defecto, que lleva más detalle interno del que conviene.

**Idea clave:**

> «`@RestControllerAdvice` is a shortcut annotation that combines
> `@ControllerAdvice` with `@ResponseBody`, in effect simply an
> `@ControllerAdvice` whose exception handler methods render to the response
> body.»
>
> — [Spring Framework, «Controller Advice»](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-advice.html),
> consultada el 1 de diciembre de 2026. Traducción: «`@RestControllerAdvice`
> es una anotación atajo que combina `@ControllerAdvice` con `@ResponseBody`:
> en la práctica, un `@ControllerAdvice` cuyos métodos de manejo de excepciones
> se escriben directamente en el cuerpo de la respuesta.»

La misma página aclara el orden de aplicación: *«Global `@ExceptionHandler`
methods, from an `@ControllerAdvice`, are applied after local ones, from the
`@Controller`»* (los métodos globales se aplican después de los locales). Ese
detalle explica por qué un manejador del controlador gana siempre al de
`GlobalExceptionHandler`.

## 3. Para qué sirve y cuándo se utiliza

- Sirve para que **todos los errores tengan la misma forma**, por ejemplo
  `{ "codigo": "TASK_NOT_FOUND", "mensaje": "No existe la tarea 7" }`.
- Sirve para **no repetir `try`/`catch`** en cada método de cada controlador.
- Sirve para **elegir bien el código HTTP**: un dato que no existe es un 404,
  un dato inválido es un 400, y un fallo inesperado del servidor es un 500.
- Sirve para **no filtrar detalles internos**: el mensaje técnico y la traza
  van al log; al cliente le llega un mensaje entendible.
- Se usa en **APIs REST** que devuelven JSON y necesitan códigos HTTP
  coherentes entre todos sus endpoints.
- Se usa también para **validaciones de entrada**: cuando falla una
  anotación como `@Valid`, Spring lanza
  `MethodArgumentNotValidException`, que se puede traducir a un 400 con la
  lista de campos que fallan.

Correspondencia habitual entre excepción y código de respuesta:

| Situación | Excepción típica | Código HTTP sugerido |
|---|---|---|
| Recurso no encontrado | Excepción propia (por ejemplo, `TaskNoEncontrada`) | 404 Not Found |
| Cuerpo o parámetro inválido | `MethodArgumentNotValidException` | 400 Bad Request |
| Método no permitido | `HttpRequestMethodNotSupportedException` | 405 Method Not Allowed |
| Tipo de contenido no admitido | `HttpMediaTypeNotSupportedException` | 415 Unsupported Media Type |
| Error inesperado | `Exception` | 500 Internal Server Error |

La tabla es una guía de diseño, no una lista cerrada: cada API decide qué
excepciones propias trata y con qué código responde.

## 4. Ejemplo práctico relacionado con DAW

Una API de tareas. El cliente pide `GET /api/tasks/7` y no existe ninguna
tarea con id 7. El controlador no devuelve `null`: lanza una excepción propia
y deja que el manejador global decida la respuesta.

```java
@RestController
@RequestMapping("/api/tasks")
class TaskController {

    private final TaskRepository repo;

    TaskController(TaskRepository repo) { this.repo = repo; }

    @GetMapping("/{id}")
    Task get(@PathVariable Long id) {
        return repo.findById(id)
            .orElseThrow(() -> new TaskNoEncontrada(id));
    }
}
```

Respuesta esperada en el cliente:

```json
{
  "codigo": "TASK_NOT_FOUND",
  "mensaje": "No existe la tarea con id 7"
}
```

El código HTTP es `404 Not Found`. El cliente recibe JSON, no una traza de
Java con nombres de clases ni rutas del servidor.

**Este ejemplo no se ha ejecutado en esta sesión**: no se ha creado ni
arrancado ningún proyecto de Spring Boot. La respuesta mostrada es la que se
espera según la documentación enlazada, no una salida observada.

## 5. Código pequeño comentado

```java
@RestControllerAdvice                            // (1) atiende a todos los controladores
public class GlobalExceptionHandler {

    @ExceptionHandler(TaskNoEncontrada.class)    // (2) qué excepción atiende
    @ResponseStatus(HttpStatus.NOT_FOUND)        // (3) código HTTP de la respuesta
    public ErrorResponse noEncontrada(TaskNoEncontrada e) {
        return new ErrorResponse("TASK_NOT_FOUND", e.getMessage()); // (4) cuerpo JSON
    }

    @ExceptionHandler(MethodArgumentNotValidException.class) // (5) validación fallida
    public ResponseEntity<ErrorResponse> validacion(MethodArgumentNotValidException e) {
        String msg = e.getBindingResult().getAllErrors().get(0).getDefaultMessage(); // (6)
        return ResponseEntity.badRequest()
            .body(new ErrorResponse("VALIDATION_ERROR", msg)); // (7) 400 + cuerpo
    }
}
```

1. `@RestControllerAdvice` reúne `@ControllerAdvice` y `@ResponseBody`: la
   clase atiende a todos los controladores y sus métodos devuelven el objeto
   como cuerpo de la respuesta.
2. `@ExceptionHandler` indica la excepción que atiende ese método. Se puede
   poner más de uno en la misma clase.
3. `@ResponseStatus` fija el código HTTP cuando el método devuelve el objeto
   directamente, sin `ResponseEntity`.
4. El objeto devuelto se convierte a JSON con Jackson. `ErrorResponse` es una
   clase simple con los campos del error.
5. `MethodArgumentNotValidException` la lanza Spring cuando falla una
   validación con `@Valid` en el cuerpo de la petición.
6. Del `BindingResult` se saca el primer mensaje de error; se puede recorrer
   la lista completa para devolver todos los campos que fallan.
7. `ResponseEntity.badRequest()` construye el 400 y `.body(...)` añade el
   cuerpo, una alternativa a `@ResponseStatus` cuando necesitas control fino.

## 6. Diagrama (Mermaid)

Qué ocurre cuando un controlador lanza una excepción:

```mermaid
flowchart TD
  A["Petición HTTP"] --> B["Controlador REST"]
  B -->|"Todo bien"| C["Respuesta 200 o 201"]
  B -->|"Lanza una excepción"| D{"¿Hay @ExceptionHandler?"}
  D -->|"Sí, en el controlador"| E["Manejador local<br/>(gana siempre)"]
  D -->|"No hay local"| F["GlobalExceptionHandler<br/>@RestControllerAdvice"]
  F --> G["Método @ExceptionHandler<br/>más específico"]
  G --> H["Código HTTP + objeto JSON"]
  E --> H
  D -->|"Ninguno"| I["Error por defecto<br/>de Spring Boot"]
  H --> J["Cliente"]
  C --> J
  I --> J
```

El mismo flujo en forma de secuencia, con el orden local → global:

```mermaid
sequenceDiagram
  participant C as Cliente
  participant TC as TaskController
  participant GEH as GlobalExceptionHandler
  C->>TC: GET /api/tasks/7
  TC->>TC: findById(7) está vacío
  TC-->>GEH: throw TaskNoEncontrada(7)
  GEH->>GEH: busca el método @ExceptionHandler
  GEH-->>C: 404 + {"codigo":"TASK_NOT_FOUND",...}
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **`GlobalExceptionHandler` ≠ anotación**: es un nombre de clase. Las
  anotaciones son `@RestControllerAdvice` y `@ExceptionHandler`. La clase
  podría llamarse `ManejadorDeErrores` y funcionaría igual.
- **`@ControllerAdvice` ≠ `@RestControllerAdvice`**: la segunda añade
  `@ResponseBody`, así que el objeto devuelto se escribe como JSON en el
  cuerpo de la respuesta. La primera puede intentar resolver una vista HTML,
  que no es lo que quieres en una API REST.
- **`@ExceptionHandler` ≠ `try`/`catch`**: el `try`/`catch` es manual y vive
  dentro de cada método; el manejador es declarativo, está centralizado y lo
  aplica Spring cuando la excepción sube.
- **Manejador global ≠ `@ResponseStatus`**: `@ResponseStatus` solo fija el
  código de un método; el manejador decide además el cuerpo y a qué excepción
  responde.
- **Capturar excepciones ≠ interceptar peticiones**: `@ControllerAdvice` no
  atiende URLs ni ve el cuerpo de las peticiones que van bien; solo reacciona
  cuando algo falla.

## 8. Errores frecuentes

- **Dejar la clase fuera del paquete escaneado**: si no está por debajo del
  paquete de la clase principal, Spring no la detecta y los errores salen con
  la respuesta por defecto. `@ControllerAdvice` es un componente y necesita
  estar en el recorrido del escaneo.
- **Usar `@ControllerAdvice` en una API**: el método puede intentar devolver
  una vista. Para JSON se usa `@RestControllerAdvice`.
- **Capturar `Exception` y devolver siempre 500**: un dato inválido es un
  400, no un fallo del servidor. Conviene tener manejadores específicos y
  dejar `Exception` como última red.
- **Devolver `e.getMessage()` o la traza completa al cliente**: el mensaje
  puede revelar nombres de clases, consultas o rutas internas. El detalle va
  al log y al cliente un mensaje genérico.
- **Olvidar el manejador en un `@WebMvcTest`**: hay que incluir la clase, por
  ejemplo `@WebMvcTest({ TaskController.class, GlobalExceptionHandler.class })`,
  o el test ve el error por defecto en lugar de la respuesta del manejador.
- **Creer que el manejador global gana siempre**: si el controlador tiene uno
  local para ese tipo de excepción, se aplica antes el local. Los globales se
  aplican después, como respaldo común.

## 9. Tres preguntas de repaso

1. ¿`GlobalExceptionHandler` es una anotación de Spring? ¿Qué es en realidad?
2. ¿Qué anotación se pone en la clase y por qué se prefiere
   `@RestControllerAdvice` en una API REST?
3. Si hay un `@ExceptionHandler` en el controlador y otro global para la misma
   excepción, ¿cuál se aplica primero?
4. ¿Qué código HTTP debería devolver la API cuando falla una validación con
   `@Valid` en el cuerpo de la petición?

### Respuestas

1. No. Es un **nombre de clase habitual**, no una anotación ni una clase del
   framework. Lo que hace que funcione son las anotaciones
   `@RestControllerAdvice` (o `@ControllerAdvice`) y `@ExceptionHandler`
   dentro de ella.
2. Se pone `@RestControllerAdvice`, porque combina `@ControllerAdvice` con
   `@ResponseBody`: el objeto que devuelve cada método se escribe como cuerpo
   JSON de la respuesta, no se interpreta como el nombre de una vista.
3. Primero el **local del controlador**. Los manejadores globales de
   `GlobalExceptionHandler` se aplican después, como respaldo común para todos
   los controladores.
4. Un `400 Bad Request`. La validación falla porque la petición del cliente no
   es correcta, así que el error es del dato enviado, no del servidor. Spring
   lanza `MethodArgumentNotValidException`, que el manejador traduce a 400 con
   los campos que fallan.

## 10. Términos relacionados

- [Anotaciones de Spring Boot para una API REST](anotaciones-api-rest-spring.md)
  — dónde encajan `@RestControllerAdvice` y `@ExceptionHandler`.
- [Códigos de estado HTTP](codigos-estado.md) — qué significa 400, 404, 405,
  415 y 500.
- [DTO (Data Transfer Object)](dtos.md) — clase simple para el cuerpo del
  error.
- [Bean (Spring Boot)](beans-spring.md) — `GlobalExceptionHandler` también es
  un bean que Spring crea y gestiona.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: validación con `@Valid` y
`MethodArgumentNotValidException`.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas el 1 de diciembre de 2026 (documentación oficial):
  - [Spring Framework — Controller Advice](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-advice.html)
    (Spring Framework 7.1.0): qué hace `@ControllerAdvice`, qué añade
    `@RestControllerAdvice` y el orden local antes que global de los
    `@ExceptionHandler`.
  - [Spring Framework — Exceptions](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-exceptionhandler.html):
    funcionamiento de `@ExceptionHandler`.
  - [Spring Framework — Error Responses](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-rest-exceptions.html):
    respuestas de error en controladores REST.
  - [Spring Boot — Servlet Web Applications](https://docs.spring.io/spring-boot/reference/web/servlet.html):
    arranque de una aplicación web servlet.
- Límites:
  - **No se ha creado ni ejecutado ningún proyecto**: los fragmentos de código
    de las secciones 4 y 5 no se han compilado ni probado.
  - La documentación consultada es de Spring Framework 7.1.0. Las anotaciones
    existen también en versiones 3.x, pero no se ha comprobado el proyecto
    concreto de clase.
  - `GlobalExceptionHandler` no aparece en la documentación oficial como clase
    de Spring: es una convención de nombre, y así se indica en la ficha.
  - La tabla de la sección 3 es una guía de diseño razonable, no una lista que
    aparezca literalmente en la documentación.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->