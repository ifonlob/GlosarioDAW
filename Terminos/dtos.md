---
termino: DTO (Data Transfer Object)
fecha_creacion: 2026-10-13
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [dto, json, http, spring, java, arquitectura]
---

# DTO (Data Transfer Object)

## 1. Definición breve

Un **DTO** es una clase simple que existe solo para **transportar datos** entre
el servidor y el cliente: lleva campos y poco más, sin lógica de negocio. No
representa una tabla ni una regla del negocio; representa «los datos que entran o
salen por aquí».

El problema que resuelve: la entidad tiene a menudo más campos de los que se
deben enseñar (hashes de contraseña, fechas internas, claves técnicas) y una
forma que no siempre encaja con lo que el cliente necesita. El DTO permite elegir
qué sale y con qué forma.

Nota sobre el nombre: *Data Transfer Object* («objeto de transferencia de
datos»). El patrón se describió en el libro *Patterns of Enterprise Application
Architecture*, de Martin Fowler.

## 2. Explicación paso a paso

1. **Miras la entidad.** La entidad `Pedido` tiene campos de la base de datos:
   `id`, `cliente`, `total`, `estado`, `fechaCreacion`, `ultimaModificacion`.
2. **Miras al cliente.** El frontend solo necesita `id`, `cliente`, `total` y
   `estado` para pintar la lista de pedidos.
3. **Creas el DTO de salida.** Una clase `PedidoDTO` con exactamente esos cuatro
   campos, normalmente como `record` (clase inmutable de Java).
4. **Creas el DTO de entrada** cuando el cliente manda datos. El cliente no debe
   decidir el `id` ni la fecha de creación, así que `PedidoEntradaDTO` tiene
   solo los campos que se aceptan: `cliente` y `total`.
5. **Mapeas de entidad a DTO.** En el borde de la aplicación copias los campos
   necesarios: `new PedidoDTO(p.getId(), p.getCliente(), ...)`.
6. **Mapeas de DTO a entidad.** Al recibir datos, los copias al objeto del
   dominio: `new Pedido(entrada.cliente(), entrada.total())`.
7. **Spring serializa el DTO a JSON.** El intercambio por la red es texto JSON; el
   DTO es el objeto de Java que se convierte en ese texto.
8. **Puedes tener varios DTO para la misma entidad.** Un DTO resumido para la
   lista y otro detallado para la ficha, cada uno con los campos justos.

**Idea clave:**

> «An object that carries data between processes in order to reduce the number
> of method calls.» («Un objeto que transporta datos entre procesos para reducir
> el número de llamadas a métodos.»)
> — [Martin Fowler — Data Transfer Object](https://martinfowler.com/eaaCatalog/dataTransferObject.html)

La definición original hablaba de procesos remotos. En una API REST moderna se
aplica igual: el DTO transporta los datos por HTTP, y como añade el propio Fowler
en una nota de 2013, «encapsula el mecanismo de serialización» para dejarlo
fuera del resto del código.

## 3. Para qué sirve y cuándo se utiliza

- Sirve para **no filtrar datos internos**: la contraseña, el hash o los campos
  técnicos se quedan fuera del JSON.
- Sirve para **elegir la forma de los datos según quien los consume**: el DTO de
  la aplicación web no tiene por qué ser el de una API pública.
- Sirve para **validar la entrada** campo a campo, sin tocar la entidad.
- Sirve para **desacoplar la API de la base de datos**: si cambia la tabla, solo
  cambia el mapeo, no el contrato con el cliente.
- Se usa en **APIs REST** y en el intercambio entre backend y frontend.
- No siempre hace falta: en una aplicación muy pequeña devolver la entidad puede
  valer. En cuanto la entidad sale por una API, conviene el DTO.

Tabla comparativa:

| Concepto | Qué es | Ejemplo en la app de pedidos |
|---|---|---|
| Entidad | Objeto que se guarda en la base de datos, con todos sus campos | `Pedido` |
| [Bean de Spring](beans-spring.md) | Objeto que crea y gestiona el contenedor | `PedidoService` |
| DTO | Objeto que solo transporta datos hacia dentro o hacia fuera | `PedidoDTO` |
| JSON | El texto que viaja por la red, resultado de serializar el DTO | `{"id":7,...}` |

Las cuatro cosas pueden coincidir en un objeto pequeño, pero son categorías
distintas: «bean» habla de quién gestiona el objeto, «DTO» de para qué sirve y
«JSON» del formato de texto.

## 4. Ejemplo práctico relacionado con DAW

Contexto: la aplicación de pedidos. El frontend muestra una lista y, al pulsar
una ficha, el detalle. La entidad `Pedido` tiene también `fechaCreacion`,
`ultimaModificacion` y `notasInternas`, que no deben salir en la lista.

El controlador devuelve el DTO:

```java
@GetMapping("/{id}")
public PedidoDTO ver(@PathVariable Long id) {
    Pedido pedido = servicio.buscar(id);
    return new PedidoDTO(
        pedido.getId(),
        pedido.getCliente(),
        pedido.getTotal(),
        pedido.getEstado()
    );
}
```

El JSON que ve el frontend con `GET /api/pedidos/7`:

```json
{
  "id": 7,
  "cliente": "Ana Ruiz",
  "total": 120.50,
  "estado": "ENVIADO"
}
```

`fechaCreacion`, `ultimaModificacion` y `notasInternas` no aparecen: el DTO de
salida no los declara.

**Estos recorridos no se han ejecutado**: no se ha arrancado ninguna aplicación
en esta sesión. El JSON es el resultado esperado escrito a mano.

## 5. Código pequeño comentado

```java
// (1) DTO de salida: solo lo que se devuelve
public record PedidoDTO(
    Long id,
    String cliente,
    double total,
    String estado
) { }

// (2) DTO de entrada: solo lo que se acepta; el cliente no manda el id
public record PedidoEntradaDTO(
    @NotBlank String cliente,
    @Positive double total
) { }

// (3) Mapeo de entrada: del DTO a la entidad
Pedido pedido = new Pedido(entrada.cliente(), entrada.total());

// (4) Mapeo de salida: de la entidad al DTO
PedidoDTO dto = new PedidoDTO(
    pedido.getId(), pedido.getCliente(),
    pedido.getTotal(), pedido.getEstado()
);
```

1. Un `record` declara solo campos inmutables, con constructor, `equals`,
   `toString` y lectura ya escritos. Es la forma corta de escribir un DTO en Java
   moderno.
2. Las reglas de validación (`@NotBlank`, `@Positive`) viven en el DTO de
   entrada; la entidad no necesita conocerlas.
3. El mapeo hacia dentro puede ser un método estático o una librería de mapeo.
4. El mapeo hacia fuera se hace en el controlador o en el servicio; si se repite
   en muchos sitios, se extrae a un método propio.

## 6. Diagrama (Mermaid)

```mermaid
flowchart LR
  DB[(Base de datos)] --> E["Entidad Pedido<br/>con TODOS los campos"]
  E --> M["Mapeo:<br/>copio solo lo necesario"]
  M --> D["PedidoDTO<br/>id, cliente, total, estado"]
  D --> J["JSON<br/>lo que ve el cliente"]
  J --> F["Frontend"]

  C["Cliente manda JSON"] --> DI["PedidoEntradaDTO<br/>se valida campo a campo"]
  DI --> MM["Mapeo:<br/>DTO → entidad"]
  MM --> E
```

```mermaid
sequenceDiagram
  participant C as Cliente
  participant PC as PedidoController
  participant PS as PedidoService
  participant DB as Base de datos
  C->>PC: GET /api/pedidos/7
  PC->>PS: buscar(7)
  PS->>DB: consulta
  DB-->>PS: entidad Pedido completa
  PS-->>PC: entidad Pedido
  Note over PC: PedidoDTO = mapeo de la entidad
  PC-->>C: 200 OK + JSON del DTO
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **DTO ≠ entidad**: la entidad representa una fila de la tabla y la gestiona el
  ORM; el DTO es solo un transporte. Puede haber varios DTO para una entidad.
- **DTO ≠ JSON**: el JSON es el texto que viaja por la red; el DTO es el objeto
  de Java que se convierte en ese texto (serialización) y del texto en objeto
  (deserialización).
- **DTO ≠ [bean de Spring](beans-spring.md)**: «bean» describe quién gestiona el
  objeto (el contenedor); «DTO» describe para qué sirve (transportar datos). Un
  DTO no se anota con `@Service` ni con `@Repository`.
- **DTO ≠ value object (objeto de valor)**: un value object es un concepto del
  dominio identificado por su valor (por ejemplo, una dirección o un importe);
  el DTO no tiene identidad ni reglas del dominio.
- **DTO ≠ `Map<String, Object>`**: usar un mapa como transporte quita la
  comprobación de tipos y los campos dejan de ser explícitos. Un DTO declara sus
  campos.

## 8. Errores frecuentes

- **Devolver la entidad directamente**: el JSON acaba filtrando `passwordHash`,
  identificadores internos o cualquier campo que luego no se quiere ver en las
  herramientas de desarrollo del navegador.
- **Olvidar el mapeo al revés**: si se guarda el DTO recibido tal cual o se
  copian solo algunos campos, faltan datos obligatorios de la entidad.
- **Meter lógica de negocio en el DTO**: un DTO con métodos que consultan la base
  de datos o calculan reglas del negocio deja de ser un DTO.
- **Usar la misma clase para entrada y salida**: al crear hay que aceptar campos
  que al leer no se devuelven (por ejemplo, la contraseña) y al revés.
- **Repetir el mapeo a mano en cada controlador**: cuando el mismo mapeo aparece
  en diez métodos, cualquier cambio de campo obliga a tocar diez sitios. Conviene
  extraer el mapeo a un método o usar una librería.
- **Fiarlo todo a los nombres de campo**: si el JSON usa otro idioma o otra forma
  que la clase Java, hay que decirlo con anotaciones (`@JsonProperty`) o el campo
  no se rellena.

## 9. Tres preguntas de repaso

1. ¿Para qué sirve un DTO y qué pasaría si devolvieras la entidad directamente?
2. ¿Cuál es la diferencia entre el DTO y el JSON que ve el cliente?
3. ¿Es lo mismo un DTO que un value object?

### Respuestas

1. Un DTO sirve para decidir qué datos salen del servidor y con qué forma: se
   eligen los campos que se exponen y se puede adaptar al consumidor. Si se
   devuelve la entidad directamente, todo lo que tenga (campos sensibles o
   internos incluidos) acaba en la respuesta.
2. El JSON es el texto que viaja por la red. El DTO es el objeto de Java que
   Spring convierte en ese texto al serializarlo, y del texto en objeto cuando
   llega una petición.
3. No. Un value object es un concepto del dominio identificado por su valor, con
   reglas propias. El DTO no tiene reglas del dominio ni identidad: solo lleva
   datos de un sitio a otro.

## 10. Términos relacionados

- [Bean (Spring Boot)](beans-spring.md) — el DTO no es un bean de negocio; los
  beans son los servicios y repositorios.
- [ORM](orm.md) — el ORM trabaja con entidades; el DTO se usa justo en el borde,
  para no sacarlas de la aplicación.
- [Anotaciones de Spring Boot para una API REST](anotaciones-api-rest-spring.md)
  — `@RequestBody` y `@ResponseBody` conectan el DTO con la petición y la
  respuesta.
- [HTTP](http.md) — el DTO se serializa para viajar en el cuerpo de la respuesta
  HTTP.
- [DAO (Data Access Object)](dao.md) — el DAO devuelve entidades; el DTO las
  transforma para el cliente.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: entidad, serialización, mapeo de objetos
y librerías de mapeo.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas:
  - [Martin Fowler — Data Transfer Object](https://martinfowler.com/eaaCatalog/dataTransferObject.html):
    definición del patrón y la nota de 2013 sobre la serialización.
  - [Spring Framework — Jackson JSON](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/jackson.html):
    conversión de objetos a JSON y de JSON a objetos en Spring MVC.
  - [Spring Framework — HTTP Message Conversion](https://docs.spring.io/spring-framework/reference/web/webmvc/message-converters.html):
    cómo se elige el conversor del cuerpo de la petición y de la respuesta.
- Límites:
  - **No se ha ejecutado ningún proyecto** en esta sesión: el código de las
    secciones 4 y 5 es un ejemplo de cómo se escribe, sin comprobar que compile.
  - El uso de `record` como clase DTO requiere Java 16 o posterior; con versiones
    anteriores se usaría una clase normal con getters y setters.
  - La validación con `@NotBlank` y `@Positive` necesita la dependencia
    `spring-boot-starter-validation`; no se ha comprobado su configuración en un
    proyecto real.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->