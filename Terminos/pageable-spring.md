---
termino: Pageable en Spring Boot
fecha_creacion: 2026-11-24
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [spring-boot, spring-data-jpa, paginacion, java, api-rest]
---

# Pageable en Spring Boot

## 1. Definición breve

**Pageable** es un objeto de Spring Data que **describe una página** de
resultados: qué número de página quieres, cuántos elementos por página y en
qué orden. No trae los datos; es la **petición** de paginación. El resultado
llega en un objeto **Page<T>**.

Resuelve el problema de devolver miles de filas de golpe: en vez de pedir
toda la tabla, el cliente pide «la página 1 de 10» y la base de datos solo
lee esas filas.

Nota sobre el nombre: *pageable* se traduce como «paginable», algo que se
puede dividir en páginas. No confundir el nombre con la clase concreta:
`Pageable` es una interfaz y `PageRequest` es una clase que la implementa.

## 2. Explicación paso a paso

1. **El cliente pide una página en la URL.** Por ejemplo:
   `GET /api/pedidos?page=0&size=20&sort=fecha,desc`.
2. **Spring MVC convierte esos parámetros en un `Pageable`.** Spring Boot
   activa el soporte web de Spring Data, que registra un
   `PageableHandlerMethodArgumentResolver`: el controlador solo declara un
   parámetro `Pageable` y Spring lo rellena.
3. **Los parámetros se leen con su nombre por defecto**: `page` para el número
   de página, `size` para el tamaño y `sort` para el orden.
4. **Si el cliente no los manda, se usan los valores por defecto**: `page` 0 y
   `size` 20. Es equivalente a un `PageRequest.of(0, 20)`.
5. **El controlador pasa el `Pageable` al repositorio.** Los repositorios de
   Spring Data JPA aceptan `Pageable` en métodos como `findAll(pageable)` o
   `findByCliente(nombre, pageable)`.
6. **Spring Data genera el SQL correspondiente**: un límite y un desplazamiento
   (`LIMIT`/`OFFSET` en PostgreSQL o MySQL) más el `ORDER BY`. Si el método
   devuelve `Page`, añade además una consulta `COUNT` para saber cuántos
   resultados hay en total.
7. **La base de datos devuelve solo esa página.** Spring la envuelve en un
   `Page<T>` con el contenido y los metadatos: total de elementos, total de
   páginas, página actual, tamaño y si hay página siguiente.
8. **El JSON de salida lleva el contenido y los metadatos**, para que el
   frontend pueda dibujar el paginador sin hacer otra consulta.

**Idea clave:**

> «`page`: Page you want to retrieve. 0-indexed and defaults to 0.» ·
> «`size`: Size of the page you want to retrieve. Defaults to 20.» ·
> «`sort`: Properties that should be sorted by in the format
> `property,property(,ASC|DESC)(,IgnoreCase)`. The default sort direction is
> case-sensitive ascending.»
>
> — [Spring Data Commons, «Spring Data Extensions»](https://docs.spring.io/spring-data/commons/reference/repositories/core-extensions.html),
> tabla «Request parameters evaluated for `Pageable` instances», consultada el
> 1 de diciembre de 2026. Traducción: «`page`: la página que quieres obtener,
> indexada desde 0 y con valor por defecto 0. `size`: el tamaño de la página
> que quieres obtener, 20 por defecto. `sort`: las propiedades por las que
> ordenar, en el formato `propiedad,propiedad(,ASC|DESC)(,IgnoreCase)`.»

La misma página deja dos avisos que conviene tener presentes:

- «The default `Pageable` passed into the method is equivalent to a
  `PageRequest.of(0, 20)`».
- «`Sort.Order` instances resolved from request parameters are plain transfer
  objects carrying property names as is, without any validation against the
  domain model. Applications are responsible for verifying these values to
  prevent unintended sorting.» Es decir: Spring no comprueba que el campo de
  ordenación exista; quien debe validarlo es la aplicación.

## 3. Para qué sirve y cuándo se utiliza

- Sirve para **no cargar miles de filas** de golpe en un listado.
- Sirve para **ordenar** los resultados desde la propia petición, con el
  parámetro `sort`.
- Sirve para que el frontend **pueda dibujar un paginador**, porque la
  respuesta incluye el total de páginas.
- Se usa en listados de una aplicación web: pedidos, clientes, productos,
  mensajes, historial.
- Se usa cuando el frontend usa paginador o *scroll* infinito; en el segundo
  caso a veces basta con `Slice`, que no cuenta el total.
- Se usa en APIs REST que deben responder con un tamaño de respuesta
  predecible.

Cómo se pide la paginación desde la URL y qué parámetros acepta:

| Parámetro | Qué indica | Valor por defecto | Ejemplo |
|---|---|---|---|
| `page` | Número de página, **empieza en 0** | `0` | `page=2` |
| `size` | Elementos por página | `20` | `size=10` |
| `sort` | Propiedad de orden, dirección y sensibilidad a mayúsculas, separadas por comas. Se puede repetir para ordenar por varios campos | sin orden | `sort=fecha,desc`, `sort=apellidos,asc` |

Ejemplos de peticiones válidas:

```text
GET /api/pedidos                       # página 0, tamaño 20, sin orden
GET /api/pedidos?page=1&size=10        # segunda página de 10
GET /api/pedidos?sort=fecha,desc       # orden por fecha descendente
GET /api/pedidos?sort=cliente&sort=fecha,desc   # orden por dos campos
```

Propiedades de Spring Boot para ajustar el comportamiento (valores
comprobados en la documentación de Spring Boot 4.2.0):

| Propiedad | Efecto | Valor por defecto |
|---|---|---|
| `spring.data.web.pageable.page-parameter` | Nombre del parámetro de página | `page` |
| `spring.data.web.pageable.size-parameter` | Nombre del parámetro de tamaño | `size` |
| `spring.data.sort.sort-parameter` | Nombre del parámetro de orden | `sort` |
| `spring.data.web.pageable.default-page-size` | Tamaño por defecto | `20` |
| `spring.data.web.pageable.max-page-size` | Tamaño máximo aceptado | `2000` |
| `spring.data.web.pageable.one-indexed-parameters` | Numerar las páginas desde 1 | `false` |
| `spring.data.web.pageable.prefix` | Prefijo para los parámetros | sin prefijo |
| `spring.data.web.pageable.serialization-mode` | Cómo se serializa `Page` | `direct` |

## 4. Ejemplo práctico relacionado con DAW

Una pantalla de pedidos en Angular muestra una tabla con un paginador. Al
cargar, pide la primera página de 20 pedidos ordenados por fecha descendente:

```text
GET /api/pedidos?page=0&size=20&sort=fecha,desc
```

El servidor responde con un JSON parecido a este:

```json
{
  "content": [
    { "id": 1, "cliente": "Ana", "total": 30.5 },
    { "id": 2, "cliente": "Luis", "total": 12.0 }
  ],
  "page": {
    "size": 20,
    "number": 0,
    "totalElements": 57,
    "totalPages": 3
  }
}
```

Con `totalPages` y `number`, la aplicación puede dibujar el paginador y saber
cuántas páginas quedan. **Ojo:** en Spring la primera página es la `0`, no la
`1`. Si el cliente pide `page=1`, recibe la segunda.

**Este ejemplo no se ha ejecutado en esta sesión**: no se ha arrancado ningún
proyecto de Spring Boot. El JSON mostrado sigue la estructura que publica la
documentación de Spring Data para `PagedModel`, con dos elementos de relleno.

## 5. Código pequeño comentado

```java
public interface PedidoRepository extends JpaRepository<Pedido, Long> {
    // (1) El repositorio ya hereda findAll(Pageable).
    Page<Pedido> findByCliente(String cliente, Pageable pageable); // (2)
}

@RestController
@RequestMapping("/api/pedidos")
class PedidoController {

    private final PedidoRepository repo;

    PedidoController(PedidoRepository repo) { this.repo = repo; }

    @GetMapping
    Page<Pedido> listar(@RequestParam String cliente, Pageable pageable) { // (3)
        return repo.findByCliente(cliente, pageable); // (4) devuelve Page
    }
}
```

1. `JpaRepository` incluye `findAll(Pageable)` y `findAll(Pageable, Sort)`, así
   que no hay que declararlos.
2. Los métodos de consulta derivados del nombre aceptan un `Pageable` como
   último parámetro y devuelven `Page` o `Slice`.
3. Spring rellena el `Pageable` desde la URL: `page`, `size` y `sort`. No hace
   falta leerlos a mano con `@RequestParam`.
4. `Page` contiene `content` (los elementos de la página) y los metadatos de
   paginación.

Si no quieres depender de la URL, puedes crear el `Pageable` a mano:

```java
Pageable pagina = PageRequest.of(1, 10, Sort.by("fecha").descending());
```

Y si quieres valores por defecto propios cuando el cliente no manda nada:

```java
@GetMapping
Page<Pedido> listar(
    @PageableDefault(size = 20, sort = "fecha", direction = Sort.Direction.DESC)
    Pageable pageable) { ... }
```

## 6. Diagrama (Mermaid)

El recorrido de una petición paginada:

```mermaid
flowchart LR
  A["GET /api/pedidos?page=0&size=20&sort=fecha,desc"] --> B["Spring MVC:<br/>PageableHandlerMethodArgumentResolver"]
  B --> C["Pageable:<br/>página 0, 20 elementos, orden"]
  C --> D["Controlador"]
  D --> E["Repositorio Spring Data"]
  E --> F["SQL con LIMIT/OFFSET<br/>+ ORDER BY + COUNT"]
  F --> G[(Base de datos)]
  G --> H["Page de Pedido:<br/>contenido + totales"]
  H --> I["JSON para el cliente"]
```

Y el detalle de las dos consultas que lanza un método que devuelve `Page`:

```mermaid
sequenceDiagram
  participant C as Controlador
  participant R as Repositorio
  participant DB as Base de datos
  C->>R: findByCliente("Ana", pageable)
  R->>DB: SELECT ... ORDER BY fecha DESC LIMIT 20 OFFSET 0
  DB-->>R: 20 filas
  R->>DB: SELECT COUNT(*) con el mismo filtro
  DB-->>R: 57
  R-->>C: Page con content, totalElements 57 y totalPages 3
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **`Pageable` ≠ `Page`**: `Pageable` es la **petición** (qué página quiero);
  `Page` es la **respuesta** (qué datos hay y cuántos en total).
- **`Pageable` ≠ `PageRequest`**: `Pageable` es la interfaz; `PageRequest` es
  una clase que la implementa y se crea con `PageRequest.of(...)`.
- **Página 0 ≠ página 1**: por defecto `page=0` es la primera página. Si el
  cliente empieza a contar en 1, se puede activar
  `spring.data.web.pageable.one-indexed-parameters=true`.
- **`Page` ≠ `Slice`**: `Page` lanza una consulta `COUNT` para saber el total;
  `Slice` solo sabe si hay página siguiente y se usa en *scroll* infinito.
- **Paginación ≠ HTTP 206**: `206 Partial Content` sirve para rangos de bytes
  de un archivo, no para páginas de una lista. Una página normal responde
  `200`.
- **`Pageable` ≠ `Sort`**: `Pageable` ya lleva dentro el orden. No declares a
  la vez un parámetro `Pageable` y otro `Sort` en el mismo método: Spring Data
  rechaza esa combinación.
- **Devolver `Page` ≠ devolver `PagedModel`**: `Page` es un tipo del dominio de
  Spring Data y su JSON puede cambiar entre versiones; `PagedModel` es la
  representación estable que recomienda la documentación.

## 8. Errores frecuentes

- **Pedir `page=1` creyendo que es la primera**: devuelve la segunda. Hay que
  documentar que se empieza en 0 o activar el modo de índices desde 1.
- **Pedir `size=100000`**: Spring Boot recorta el tamaño al máximo permitido
  (por defecto **2000**) y puede devolver menos de lo esperado. Mejor
  configurar `spring.data.web.pageable.max-page-size` si necesitas otro
  límite.
- **Ordenar por un campo que no existe**: salta un error de propiedad
  (`PropertyReferenceException`) y la API puede responder `500`. Spring no
  valida los campos de ordenación que llegan por la URL, así que conviene
  comprobarlos o limitarlos a una lista permitida.
- **Devolver `PageImpl` directamente**: la documentación de Spring Data avisa
  de que el JSON puede cambiar entre versiones. Para una API estable se usa
  `PagedModel` o se activa la traducción automática con
  `spring.data.web.pageable.serialization-mode=via-dto`.
- **Usar `Page` en tablas enormes**: el `COUNT` puede costar más que la propia
  consulta. Si no necesitas el total, usa `Slice`.
- **Páginas muy profundas**: un `OFFSET` muy grande es lento porque la base de
  datos ha recorrido todas las filas anteriores antes de devolver las de la
  página.
- **Pasar un `Pageable` nulo**: los métodos de Spring Data esperan un valor no
  nulo. Si no quieres paginar, usa `Pageable.unpaged()`.

## 9. Tres preguntas de repaso

1. ¿Qué diferencia hay entre `Pageable` y `Page`?
2. ¿Qué consulta extra hace normalmente `Page` que `Slice` no hace?
3. Si pides `GET /api/pedidos?page=2&size=10`, ¿qué elementos devuelve?
4. ¿Qué parámetros acepta Spring para pedir una página y con qué valores por
   defecto?

### Respuestas

1. `Pageable` es la petición: número de página, tamaño y orden. `Page` es el
   resultado: el contenido de esa página más los metadatos (total de elementos,
   total de páginas y página actual).
2. Una consulta `COUNT` para saber cuántos elementos hay en total. `Slice` solo
   comprueba si existe una página siguiente, por eso suele ser más barato.
3. Los elementos del 21 al 30, porque las páginas empiezan en `0`: la página 0
   son los 10 primeros, la 1 los siguientes 10 y la 2 los siguientes.
4. Acepta `page` (número de página, desde 0, por defecto 0), `size` (elementos
   por página, 20 por defecto) y `sort` (propiedad y dirección, por ejemplo
   `sort=fecha,desc`, que se puede repetir para ordenar por varios campos). Los
   nombres se pueden cambiar con las propiedades `page-parameter`,
   `size-parameter` y `sort-parameter`.

## 10. Términos relacionados

- [Anotaciones de Spring Boot para una API REST](anotaciones-api-rest-spring.md)
  — cómo llega la petición HTTP al controlador que recibe el `Pageable`.
- [EntityManager](entity-manager.md) — el objeto que hay por debajo de Spring
  Data JPA cuando se ejecuta la consulta paginada.
- [DAO (Data Access Object)](dao.md) — la idea de separar el acceso a datos que
  aquí hace el repositorio.
- [ORM](orm.md) — la capa que traduce objetos y tablas.
- [Códigos de estado HTTP](codigos-estado.md) — por qué una página se responde
  con `200` y no con `206`.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: `Page`, `Slice`, `PageRequest`,
`Sort` y `@PageableDefault`.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas el 1 de diciembre de 2026 (documentación oficial):
  - [Spring Data Commons — Spring Data Extensions](https://docs.spring.io/spring-data/commons/reference/repositories/core-extensions.html)
    (Spring Data Commons 4.2.0): cómo Spring MVC convierte los parámetros de la
    URL en `Pageable`, la tabla de parámetros (`page`, `size`, `sort`) con sus
    valores por defecto, el `PageRequest.of(0, 20)` equivalente, el aviso de no
    serializar `PageImpl` directamente y la estructura JSON de `PagedModel`.
  - [Spring Data JPA — Defining Query Methods](https://docs.spring.io/spring-data/jpa/reference/repositories/query-methods-details.html):
    `Page` frente a `Slice`, la consulta `COUNT` adicional y las combinaciones
    de parámetros no válidas (`Pageable` con `Sort`).
  - [Spring Boot — Common Application Properties](https://docs.spring.io/spring-boot/appendix/application-properties/index.html)
    (Spring Boot 4.2.0): `spring.data.web.pageable.default-page-size` (20),
    `max-page-size` (2000), `one-indexed-parameters` (false),
    `page-parameter`, `size-parameter`, `prefix` y `serialization-mode`.
- Límites:
  - **No se ha creado ni ejecutado ningún proyecto** de Spring Boot en esta
    sesión: el código es un ejemplo de cómo se escribe, sin comprobar que
    compile ni qué SQL genera.
  - Los valores por defecto se han comprobado en la documentación de Spring
    Boot 4.2.0 y Spring Data Commons 4.2.0. En otras versiones pueden cambiar;
    conviene revisar la documentación de la versión que se use.
  - No se ha probado cómo traduce Hibernate el `LIMIT`/`OFFSET` en cada motor
    de base de datos.
  - El ejemplo de `@PageableDefault` de la sección 5 se ha mantenido de la
    ficha original y no se ha compilado.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->