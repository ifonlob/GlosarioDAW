---
termino: Pageable en Spring Boot
fecha_creacion: 2026-11-24
fecha_actualizacion: 2026-11-24
estado: revisado
etiquetas: [spring-boot, spring-data-jpa, paginacion, java, api-rest]
---

# Pageable en Spring Boot

## 1. Definición breve

**Pageable** es un objeto de Spring Data que **describe una página** de
resultados: qué número de página quieres, cuántos elementos por página y en qué
orden. No trae los datos; es la **petición** de paginación. El resultado llega
en un objeto **Page<T>**.

> «Pageable» se traduce como «paginable»: algo que se puede dividir en páginas.

## 2. Explicación paso a paso

1. **El cliente pide una página.** Por ejemplo:
   `GET /api/pedidos?page=1&size=10&sort=fecha,desc`.
2. **Spring MVC lo convierte en un `Pageable`.** Spring Boot activa el soporte
   web de Spring Data y registra un conversor que lee `page`, `size` y `sort` de
   la URL. El controlador solo recibe un parámetro `Pageable`.
3. **El controlador lo pasa al repositorio.** El repositorio de Spring Data JPA
   acepta `Pageable` en métodos como `findAll(pageable)` o
   `findByCliente(nombre, pageable)`.
4. **Spring Data genera el SQL.** Añade un límite y un desplazamiento
   (`LIMIT`/`OFFSET` o su equivalente) y, para `Page`, además una consulta
   `COUNT` para saber cuántos resultados hay en total.
5. **La base de datos devuelve solo esa página.** Spring la envuelve en un
   `Page<T>` con el contenido y los datos de paginación: total de elementos,
   total de páginas, página actual, tamaño, si hay siguiente…

La idea clave: **tú pides «la página 1 de 10» y la base de datos no devuelve
toda la tabla**.

## 3. Para qué sirve y cuándo se utiliza

- Sirve para **no cargar miles de filas** de golpe en una tabla o en una API.
- Sirve para **ordenar** los resultados desde la propia petición (`sort`).
- Se usa en listados: pedidos, clientes, productos, mensajes, historial…
- Se usa cuando el frontend muestra una tabla con paginador o un «scroll
  infinito» (en ese caso, a veces basta con `Slice`).
- Se usa en APIs REST que deben responder rápido y con un tamaño de respuesta
  predecible.

## 4. Ejemplo práctico relacionado con DAW

Una pantalla de pedidos en Angular muestra una tabla con un paginador. Al
cargar, pide la primera página de 20 pedidos ordenados por fecha descendente:

```text
GET /api/pedidos?page=0&size=20&sort=fecha,desc
```

El servidor responde con un JSON parecido a este:

```json
{
  "content": [ { "id": 1, "cliente": "Ana", "total": 30.5 } ],
  "page": { "size": 20, "number": 0, "totalElements": 57, "totalPages": 3 }
}
```

Con `totalPages` y `number`, Angular puede dibujar el paginador. **Ojo:** en
Spring la primera página es la `0`, no la `1`.

## 5. Código pequeño comentado

```java
public interface PedidoRepository extends JpaRepository<Pedido, Long> {
    // (1) El repositorio ya hereda findAll(Pageable).
    Page<Pedido> findByCliente(String cliente, Pageable pageable);
}

@RestController
@RequestMapping("/api/pedidos")
class PedidoController {
    private final PedidoRepository repo;

    PedidoController(PedidoRepository repo) { this.repo = repo; }

    @GetMapping
    Page<Pedido> listar(@RequestParam String cliente, Pageable pageable) {
        // (2) Spring ya ha construido el Pageable desde la URL.
        return repo.findByCliente(cliente, pageable); // (3) devuelve Page
    }
}
```

1. `JpaRepository` incluye `findAll(Pageable)` y `findAll(Pageable, Sort)`.
2. El `Pageable` se rellena con `page`, `size` y `sort`; no hace falta leerlos
   a mano con `@RequestParam`.
3. `Page` contiene `content` y los metadatos de paginación.

Si no quieres depender de la URL, puedes crear uno a mano:

```java
Pageable pagina = PageRequest.of(1, 10, Sort.by("fecha").descending());
```

Y si quieres valores por defecto en el controlador:

```java
@GetMapping
Page<Pedido> listar(
    @PageableDefault(size = 20, sort = "fecha", direction = Sort.Direction.DESC)
    Pageable pageable) { ... }
```

## 6. Diagrama (Mermaid)

```mermaid
flowchart LR
  A["GET /api/pedidos?page=1&size=10&sort=fecha,desc"] --> B["Spring MVC<br/>conversor de Pageable"]
  B --> C["Pageable<br/>página 1, 10 elementos, orden"]
  C --> D["Controlador"]
  D --> E["Repositorio Spring Data"]
  E --> F["SQL con LIMIT/OFFSET<br/>+ consulta COUNT"]
  F --> G[(Base de datos)]
  G --> H["Page de Pedido<br/>contenido + totales"]
```

> Este diagrama **no se ha validado automáticamente**: ábrelo en Obsidian, en
> GitHub o en mermaid.live para comprobar que se ve bien.

## 7. Conceptos con los que se suele confundir

- **`Pageable` ≠ `Page`**: `Pageable` es la **petición** (qué página quiero);
  `Page` es la **respuesta** (qué datos y cuántos hay en total).
- **`Pageable` ≠ `PageRequest`**: `Pageable` es la interfaz; `PageRequest` es
  una clase que la implementa. Se crea con `PageRequest.of(...)`.
- **Página 0 ≠ página 1**: por defecto, `page=0` es la primera página. Si el
  cliente empieza a contar en 1, se puede activar
  `spring.data.web.pageable.one-indexed-parameters`.
- **`Page` ≠ `Slice`**: `Page` lanza una consulta `COUNT` para saber el total;
  `Slice` solo sabe si hay página siguiente y se usa en scroll infinito.
- **Paginación ≠ HTTP 206**: `206 Partial Content` sirve para rangos de bytes
  de un archivo, no para páginas de una lista. Una página normal responde `200`.
- **`Pageable` ≠ `Sort`**: `Pageable` ya lleva dentro el orden. No declares a la
  vez un parámetro `Pageable` y otro `Sort` en el mismo método.

## 8. Errores frecuentes

- **Pedir `page=1` creyendo que es la primera**: devuelve la segunda. Hay que
  documentar que se empieza en `0` o activar el modo de índices desde 1.
- **Pedir `size=100000`**: Spring Boot recorta el tamaño al máximo permitido
  (por defecto **2000**) y puede devolver menos de lo esperado. Mejor configurar
  `spring.data.web.pageable.max-page-size`.
- **Ordenar por un campo que no existe**: salta un error de propiedad
  (`PropertyReferenceException`) y la API puede responder `500`. Conviene
  validar o limitar los campos de ordenación.
- **Devolver `PageImpl` directamente**: Spring avisa de que el JSON puede
  cambiar entre versiones. Para una API estable se usa `PagedModel` o se activa
  `spring.data.web.pageable.serialization-mode=via-dto`.
- **Usar `Page` en tablas enormes**: el `COUNT` puede ser más caro que la
  propia consulta. Si no necesitas el total, usa `Slice`.
- **Páginas muy profundas**: un `OFFSET` muy grande es lento porque la base de
  datos recorrió muchas filas antes de devolver las de la página.
- **Pasar un `Pageable` nulo**: los métodos de Spring Data esperan un valor no
  nulo. Si no quieres paginar, usa `Pageable.unpaged()`.

## 9. Tres preguntas de repaso

1. ¿Qué diferencia hay entre `Pageable` y `Page`?
2. ¿Qué consulta extra hace normalmente `Page` que `Slice` no hace?
3. Si pides `GET /api/pedidos?page=2&size=10`, ¿qué elementos devuelve?

### Respuestas

1. `Pageable` es la petición: número de página, tamaño y orden. `Page` es el
   resultado: el contenido de esa página más los metadatos (total de elementos,
   total de páginas, etc.).
2. Una consulta `COUNT` para saber cuántos elementos hay en total. `Slice` solo
   comprueba si existe una página siguiente, por eso suele ser más barato.
3. Los elementos del 21 al 30, porque las páginas empiezan en `0`: la página 0
   son los 10 primeros, la 1 los siguientes 10 y la 2 los siguientes.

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

- Fuentes consultadas (documentación oficial):
  - [Spring Data Commons — Spring Data Extensions](https://docs.spring.io/spring-data/commons/reference/repositories/core-extensions.html):
    cómo Spring MVC convierte los parámetros de la URL en `Pageable`, que
    `page` empieza en `0` y `size` vale `20` por defecto, el formato de `sort`,
    y el aviso de no serializar `PageImpl` directamente.
  - [Spring Data JPA — Defining Query Methods](https://docs.spring.io/spring-data/jpa/reference/repositories/query-methods-details.html):
    `Page` frente a `Slice`, la consulta `COUNT` adicional y las combinaciones
    de parámetros no válidas (`Pageable` con `Sort`).
  - [Spring Boot — Common Application Properties](https://docs.spring.io/spring-boot/appendix/application-properties/index.html):
    `spring.data.web.pageable.default-page-size` (20),
    `max-page-size` (2000), `one-indexed-parameters` (false) y
    `serialization-mode` (direct).
- Límites:
  - **No se ha creado ni ejecutado ningún proyecto** de Spring Boot en esta
    sesión: el código es un ejemplo de cómo se escribe, sin comprobar que
    compile.
  - Los datos por defecto se han comprobado en la documentación actual
    (Spring Boot 4.2). En otras versiones pueden cambiar; conviene revisar la
    documentación de la versión que uses.
  - No se ha probado cómo traduce Hibernate el `LIMIT`/`OFFSET` en cada motor
    de base de datos.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->
