---
termino: "GenerationType: estrategias de generación de IDs"
fecha_creacion: 2026-10-28
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [spring, jpa, hibernate, base-de-datos, ids, clave-primaria, comparativa]
---

# GenerationType: estrategias de generación de IDs

> Ficha **comparativa** de las cuatro estrategias de `GenerationType` en JPA:
> `IDENTITY`, `SEQUENCE`, `TABLE` y `AUTO`. En Spring Boot se usan igual que
> en cualquier proyecto JPA, porque Spring Boot no las inventa: las ejecuta
> Hibernate.

## 1. Definición breve

`GenerationType` es un **enum de JPA** que indica **quién genera el valor de
la clave primaria** de una entidad. Se escribe dentro de la anotación
`@GeneratedValue`:

```java
@GeneratedValue(strategy = GenerationType.IDENTITY)
```

Las cuatro opciones que define JPA son `IDENTITY`, `SEQUENCE`, `TABLE` y
`AUTO`. La guía de Hibernate menciona además `UUID` para identificadores de
ese tipo.

Resuelve el problema de conseguir identificadores únicos sin que los escribas
tú a mano: cada estrategia apoya el trabajo en una pieza distinta de la base
de datos (una columna, una secuencia o una tabla), y esa elección cambia
cuándo se conoce el id y si se pueden agrupar las inserciones.

## 2. Explicación paso a paso

1. **Marcas el campo con `@Id`** para decir que es la clave primaria de la
   entidad.
2. **Añades `@GeneratedValue`** para decir que ese valor no lo escribes tú.
3. **Eliges la estrategia.** Cada una usa una pieza distinta de la base de
   datos, así que el esquema necesario cambia con la elección.
4. **Hibernate pide o calcula el id.** Con `SEQUENCE` y `TABLE` lo conoce
   antes del `INSERT`; con `IDENTITY` lo conoce después, porque la columna lo
   genera al insertar la fila.
5. **La base de datos debe tener la pieza** que la estrategia necesita: la
   columna autoincremental, la secuencia o la tabla de contadores. Si no
   existe, el arranque o la primera inserción falla.
6. **Con `SEQUENCE` y `TABLE` entra en juego un optimizador.** Hibernate puede
   reservar un bloque de identificadores y repartirlos en memoria, de forma
   que no habla con la base de datos en cada inserción. El tamaño del bloque
   se configura con `allocationSize`.
7. **Si usas `@SequenceGenerator` o `@TableGenerator`**, el nombre que pones
   en `generator = "..."` tiene que coincidir con el `name` del generador.
8. **Al guardar la entidad, el objeto ya lleva el id** en el campo anotado,
   y puedes usarlo para, por ejemplo, devolverlo en la respuesta de la API.

**Idea clave:**

> «How a persistence provider interprets the AUTO generation type is left up
> to the provider. The default behavior is to look at the Java type of the
> identifier attribute, plus what the underlying database supports.»
>
> — [Hibernate ORM 6.6, «Interpreting AUTO»](https://docs.jboss.org/hibernate/orm/6.6/userguide/html_single/Hibernate_User_Guide.html#identifiers-generators-auto),
> consultada el 1 de diciembre de 2026. Traducción: «Cómo interpreta el
> proveedor de persistencia el tipo de generación AUTO queda a criterio del
> proveedor. El comportamiento por defecto es mirar el tipo Java del
> identificador y lo que admita la base de datos subyacente.»

La misma página concreta qué hace Hibernate con un id numérico: usa su
`SequenceStyleGenerator`, «which resolves to a SEQUENCE generation if the
underlying database supports sequences and a table-based generation
otherwise» (que se resuelve en generación por secuencia si la base de datos
admite secuencias y en generación por tabla en caso contrario).

## 3. Para qué sirve y cuándo se utiliza

- Sirve para **obtener identificadores únicos** sin escribirlos a mano ni
  calcularlos en la aplicación.
- Sirve para **adaptar la entidad a la base de datos** de cada entorno: la
  misma clase Java se mapea distinto sobre MySQL que sobre PostgreSQL.
- Sirve para **mejorar el rendimiento de las inserciones masivas** cuando se
  elige una estrategia que permite agrupar los `INSERT`.
- Se usa `IDENTITY` en MySQL y SQL Server, donde la columna autoincremental
  es la forma natural.
- Se usa `SEQUENCE` en PostgreSQL, Oracle o H2, y siempre que se inserten
  muchos registros y quieras agrupar inserciones.
- Se usa `TABLE` cuando la base de datos no tiene secuencias ni columnas
  autoincrementales, o cuando se busca portabilidad.
- Se usa `AUTO` en prácticas y prototipos, cediendo la decisión a Hibernate.

Tabla comparativa de las cuatro estrategias:

| Estrategia | Quién genera el id | Cuándo se conoce | ¿Permite lotes de `INSERT`? | Qué necesita la base de datos | Cuándo se usa |
|---|---|---|---|---|---|
| `IDENTITY` | La columna autoincremental | Después del `INSERT` | No | Columna autoincremental (`AUTO_INCREMENT`, `IDENTITY`) | MySQL y SQL Server; casos sencillos |
| `SEQUENCE` | Una secuencia de la base de datos | Antes del `INSERT` | Sí | Una secuencia | PostgreSQL, Oracle, H2; inserciones masivas |
| `TABLE` | Una tabla de contadores | Antes del `INSERT` | Sí, por bloques | Una tabla con contadores | Bases sin secuencias; portabilidad |
| `AUTO` | Hibernate decide | Depende de lo que elija | Depende | Lo que elija Hibernate | Prácticas y prototipos |

**`AUTO` no significa «lo elige la base de datos»**: significa «lo elige el
proveedor JPA», que en Spring Boot es Hibernate. La decisión se toma al
arrancar, según el tipo del id y lo que admita la base de datos.

## 4. Ejemplo práctico relacionado con DAW

Tienes una API de tareas con una entidad `Tarea` y un campo `id` de tipo
`Long`. En clase usas dos bases de datos distintas:

- En **MySQL** eliges `IDENTITY`, porque MySQL no tiene secuencias y la
  columna se declara `AUTO_INCREMENT`. Al guardar una tarea, el id se conoce
  después del `INSERT`: primero se inserta la fila y después Hibernate lee el
  valor generado.
- En **PostgreSQL** eliges `SEQUENCE`. Hibernate pide el siguiente valor a la
  secuencia antes de insertar, así que conoce el id de antemano y puede
  agrupar varias inserciones en un solo lote.
- En un ejercicio rápido usas `AUTO` y dejas que Hibernate decida.

Resultado esperado: el código Java de la entidad es casi el mismo en los tres
casos, pero el esquema que necesita la base de datos cambia. Con `SEQUENCE` y
el `allocationSize` por defecto, los ids no salen como 1, 2, 3...: se reparten
por bloques, así que es normal ver saltos.

**Este ejemplo no se ha ejecutado**: no se ha arrancado ningún proyecto ni se
ha comparado el resultado en MySQL y PostgreSQL en esta sesión.

## 5. Código pequeño comentado

Entidad mínima con `IDENTITY` y las variantes para el mismo campo:

```java
@Entity
public class Tarea {

    @Id                                                       // (1) clave primaria
    @GeneratedValue(strategy = GenerationType.IDENTITY)       // (2) la genera la columna
    private Long id;

    private String titulo;
}

// (3) PostgreSQL, Oracle o H2: secuencia propia
@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "tarea_seq")
@SequenceGenerator(name = "tarea_seq", sequenceName = "tarea_seq", allocationSize = 1)

// (4) Cualquier base de datos: tabla de contadores
@GeneratedValue(strategy = GenerationType.TABLE, generator = "tarea_tabla")
@TableGenerator(name = "tarea_tabla", table = "contadores")

// (5) Hibernate decide (opción por defecto si no pones strategy)
@GeneratedValue(strategy = GenerationType.AUTO)
```

1. `@Id` marca el campo que identifica cada fila de la tabla.
2. `@GeneratedValue` indica que el valor no lo asignas tú. Con `IDENTITY`, la
   columna autoincremental lo genera y Hibernate lo lee después del `INSERT`.
3. `generator` conecta con el `@SequenceGenerator` del mismo `name`. Si no
   pones secuencia concreta, Hibernate deduce el nombre de la tabla (por
   ejemplo, `tarea_seq` para una entidad mapeada a la tabla `tarea`).
4. La tabla de contadores guarda, por cada entidad, el último valor usado.
5. `AUTO` deja la decisión en manos de Hibernate.

`allocationSize = 1` significa «reserva un id cada vez». Si no lo pones, JPA
reserva bloques de **50** por defecto, así que verás grupos de ids seguidos y
saltos entre grupos.

## 6. Diagrama (Mermaid)

Cómo se elige la estrategia:

```mermaid
flowchart TD
  A["@GeneratedValue(strategy = ?)"] --> B{"¿Qué estrategia?"}
  B -->|AUTO| C["Hibernate decide"]
  C --> C1["Id numérico y BD con secuencias:<br/>SequenceStyleGenerator"]
  C --> C2["Id numérico sin secuencias:<br/>tabla de contadores"]
  C --> C3["Id UUID:<br/>generador de UUID"]
  B -->|IDENTITY| D["Columna autoincremental"]
  D --> D1["INSERT primero, id después"]
  D1 --> D2["Sin batching de INSERT"]
  B -->|SEQUENCE| E["Secuencia de la BD"]
  E --> E1["Pide el valor antes del INSERT"]
  E1 --> E2["Permite batching"]
  B -->|TABLE| F["Tabla de contadores"]
  F --> F1["Lee y actualiza la fila de contador"]
  F1 --> F2["Portable, pero más lenta"]
```

Diferencia entre `IDENTITY` y `SEQUENCE` al guardar una entidad:

```mermaid
sequenceDiagram
  participant H as Hibernate
  participant D as Base de datos
  Note over H,D: IDENTITY
  H->>D: INSERT sin id
  D-->>H: id generado por la columna
  Note over H,D: SEQUENCE
  H->>D: SELECT nextval de la secuencia
  D-->>H: 51
  H->>D: INSERT con id = 51
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **`AUTO` ≠ «lo decide la base de datos»**: lo decide Hibernate. Según la
  documentación de Hibernate 6.6, un id numérico usa secuencia si la base de
  datos la admite y una tabla de contadores si no; un id `UUID` usa el
  generador de UUID.
- **`@GeneratedValue` ≠ `AUTO_INCREMENT`**: la anotación es de JPA y vive en
  la clase Java; `AUTO_INCREMENT` es una propiedad de la columna en MySQL.
- **`IDENTITY` de JPA ≠ `IDENTITY` de SQL Server**: se llaman igual, pero una
  es una estrategia de Java y la otra un tipo de columna de SQL Server.
- **`SEQUENCE` ≠ `TABLE`**: las dos conocen el id antes del `INSERT`, pero una
  usa un objeto secuencia nativo de la base de datos y la otra una tabla con
  contadores que Hibernate lee y actualiza.
- **`allocationSize` ≠ «salto de ids por error»**: Hibernate reserva un bloque
  de ids y los reparte en memoria. Ves ids seguidos dentro del bloque; el
  salto aparece al pasar al bloque siguiente o al reiniciar la aplicación.
- **JPA ≠ Hibernate**: JPA es la norma (las anotaciones); Hibernate es la
  implementación que las ejecuta en Spring Boot.

## 8. Errores frecuentes

- **Usar `AUTO` sin saber qué hace y cambiar de base de datos**: el esquema
  generado puede pasar de secuencia a tabla sin que toques el código Java, y
  las diferencias aparecen en el peor momento.
- **Esperar ids 1, 2, 3 con `SEQUENCE` o `TABLE`**: con el valor por defecto
  de `allocationSize` (50), los ids se reparten por bloques. Si ves saltos,
  no está roto; fija `allocationSize = 1` si necesitas ids correlativos.
- **Usar `IDENTITY` y esperar inserciones por lote**: la base de datos necesita
  insertar primero para devolver el id, así que Hibernate no puede agrupar los
  `INSERT`. Si insertas miles de filas, `SEQUENCE` rinde mejor.
- **Pedir `SEQUENCE` en MySQL creyendo que MySQL tiene secuencias**: no las
  tiene; Hibernate puede simularlas con una tabla mediante su
  `SequenceStyleGenerator`, pero el rendimiento no es el de una secuencia
  nativa.
- **Poner `@SequenceGenerator` con un nombre distinto al de `generator`**: la
  anotación no encuentra el generador y la aplicación falla al arrancar.
- **Confiar en `spring.jpa.hibernate.ddl-auto=update` en producción**: sirve
  para practicar, pero no sustituye a una migración controlada con
  [Flyway](flyway-spring-boot.md) o Liquibase.

## 9. Tres preguntas de repaso

1. ¿Qué diferencia hay entre `IDENTITY` y `SEQUENCE` en el momento de conocer
   el id?
2. ¿Qué hace realmente `GenerationType.AUTO` en Hibernate?
3. ¿Por qué `TABLE` suele ser más lenta que `SEQUENCE`?

### Respuestas

1. Con `IDENTITY` el id se conoce **después** del `INSERT`, porque lo genera
   la columna autoincremental de la fila que se acaba de insertar. Con
   `SEQUENCE` se conoce **antes**, porque Hibernate pide el siguiente valor a
   la secuencia y luego inserta con ese valor.
2. Deja que Hibernate elija. Según la documentación de Hibernate 6.6, la
   decisión se basa en el tipo Java del identificador y en lo que admita la
   base de datos: un id numérico usa secuencia si la base la admite y una
   tabla de contadores si no; un id `UUID` usa el generador de UUID.
3. Porque cada bloque de ids exige leer y actualizar una fila de la tabla de
   contadores, normalmente con un bloqueo (`SELECT ... FOR UPDATE`). Una
   secuencia nativa está pensada para entregar valores rápido y sin ese
   bloqueo, así que `TABLE` es portable pero más lento.

## 10. Términos relacionados

- [ORM](orm.md) — capa que traduce objetos Java a tablas.
- [Bean (Spring Boot)](beans-spring.md) — objeto que Spring crea y gestiona.
- [Anotaciones de Spring Boot para una API REST](anotaciones-api-rest-spring.md)
  — las anotaciones `@` que ya usas en el controlador.
- [Flyway Spring Boot](flyway-spring-boot.md) — forma controlada de crear y
  cambiar las tablas, secuencias y columnas que necesitan estas estrategias.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear fichas propias para: JPA, Hibernate, entidad, clave
primaria, secuencia y migración.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas el 1 de diciembre de 2026 (documentación de Hibernate
  ORM 6.6, guía de usuario):
  - [Generated identifier values](https://docs.jboss.org/hibernate/orm/6.6/userguide/html_single/Hibernate_User_Guide.html#identifiers-generators)
    — qué es `@GeneratedValue` y los valores de `GenerationType`.
  - [Interpreting AUTO](https://docs.jboss.org/hibernate/orm/6.6/userguide/html_single/Hibernate_User_Guide.html#identifiers-generators-auto)
    — la decisión de Hibernate según el tipo del id y la base de datos.
  - [Using sequences](https://docs.jboss.org/hibernate/orm/6.6/userguide/html_single/Hibernate_User_Guide.html#identifiers-generators-sequence)
    — `@SequenceGenerator` y `allocationSize`.
  - [Using IDENTITY columns](https://docs.jboss.org/hibernate/orm/6.6/userguide/html_single/Hibernate_User_Guide.html#identifiers-generators-identity)
    — el id se conoce después del `INSERT` y no hay batching.
  - [Using the table identifier generator](https://docs.jboss.org/hibernate/orm/6.6/userguide/html_single/Hibernate_User_Guide.html#identifiers-generators-table)
    — la tabla de contadores y su nombre implícito.
  - [Optimizers](https://docs.jboss.org/hibernate/orm/6.6/userguide/html_single/Hibernate_User_Guide.html#identifiers-generators-optimizer)
    — Reserva de bloques de identificadores.
- Límites:
  - **No se ha ejecutado ningún proyecto** de Spring Boot ni ninguna consulta
    en esta sesión: el código y las tablas son ejemplos, no resultados
    comprobados.
  - El comportamiento exacto depende de la versión de Spring Boot, de
    Hibernate y de la base de datos. Lo descrito sigue la documentación de
    Hibernate 6.6.
  - El valor por defecto de `allocationSize` (50) se ha mantenido de la ficha
    original porque es el valor que define la especificación de Jakarta
    Persistence, pero no se ha comprobado de nuevo en la documentación durante
    esta reescritura ni ejecutando código.
  - La afirmación de que `TABLE` bloquea la fila de contador con un
    `SELECT ... FOR UPDATE` es una descripción del comportamiento habitual
    del generador, tomada de la ficha original; no se ha verificado en el
    SQL generado.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->