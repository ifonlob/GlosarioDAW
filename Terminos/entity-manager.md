---
termino: EntityManager
fecha_creacion: 2026-11-12
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [jpa, hibernate, spring-boot, java, persistencia, sql]
---

# EntityManager

## 1. Definición breve

**EntityManager** es el objeto de JPA que **gestiona las entidades** de tu
aplicación: las guarda, las busca, las modifica y las borra. No escribe el SQL a
mano; se lo pide al proveedor de JPA (normalmente **Hibernate**, que Spring Boot
incluye) cuando toca hablar con la base de datos.

El problema que resuelve: trabajar directamente con filas y sentencias SQL
obliga a traducir cada resultado a objetos y a controlar a mano qué se ha
modificado. El EntityManager mantiene las entidades bajo su control y sincroniza
los cambios con la base de datos en el momento adecuado.

> EntityManager no es exclusivo de Spring Boot: pertenece al estándar **JPA**
> (Jakarta Persistence). Spring Boot solo lo configura y te lo inyecta.

## 2. Explicación paso a paso

1. **Tienes una entidad.** Una clase Java con `@Entity` representa una tabla. Por
   ejemplo, `Pedido` representa la tabla `pedido`.
2. **El EntityManager abre un contexto de persistencia.** Es una «caja» en
   memoria donde viven las entidades que está controlando. Para un mismo
   identificador hay una sola instancia dentro de la caja.
3. **Le pides operaciones.** `persist` añade una entidad nueva, `find` busca por
   identificador, `remove` la borra y `merge` vuelve a conectar una entidad que se
   había quedado fuera.
4. **Los cambios se acumulan.** Si cambias un campo de una entidad gestionada, el
   EntityManager lo detecta. Todavía no ha tocado la base de datos.
5. **Al hacer `flush` o `commit` se genera el SQL.** Hibernate escribe los
   `INSERT`, `UPDATE` o `DELETE` y los envía. En Spring Boot, el `commit` lo
   provoca el final de un método `@Transactional`.
6. **Al leer, puede no consultar nada.** Si la entidad ya está en el contexto de
   persistencia, `find` la devuelve de memoria.
7. **El contexto se cierra con la transacción.** Las entidades quedan separadas
   (*detached*): sus datos se conservan, pero sus relaciones perezosas ya no se
   pueden cargar.
8. **Spring te lo inyecta.** No se crea con `new`: el contenedor lo configuran el
   arranque de Spring Boot y la autoconfiguración de JPA.

**Idea clave:**

> «Interface used to interact with the persistence context. An `EntityManager`
> instance is associated with a persistence context. A persistence context is a
> set of entity instances in which for any persistent entity identity there is a
> unique entity instance.» («Interfaz usada para interactuar con el contexto de
> persistencia. Una instancia de `EntityManager` está asociada a un contexto de
> persistencia. Un contexto de persistencia es un conjunto de instancias de
> entidad en el que, para cualquier identidad de entidad persistente, hay una
> única instancia de entidad.»)
> — [Jakarta Persistence 3.1 — `EntityManager`](https://jakarta.ee/specifications/persistence/3.1/apidocs/jakarta.persistence/jakarta/persistence/EntityManager.html)

La definición oficial se centra en el contexto de persistencia: el EntityManager
es la puerta de entrada a esa «caja» de entidades.

## 3. Para qué sirve y cuándo se utiliza

- Sirve para **guardar y recuperar datos sin escribir SQL** en el día a día.
- Sirve para **agrupar cambios en una transacción**: o se guardan todos, o
  ninguno.
- Sirve para **lanzar consultas JPQL** (`createQuery`) o **SQL nativo**
  (`createNativeQuery`) cuando la consulta derivada no basta.
- Sirve para **detectar cambios** en las entidades gestionadas y enviarlos a la
  base de datos sin copiar campo a campo.
- Se usa en la capa de persistencia: dentro de un repositorio o de un
  [DAO](dao.md).
- En Spring Boot aparece cuando usas **Spring Data JPA** o JPA directamente.
- **No** hace falta usarlo a mano si un repositorio de Spring Data ya te da
  `save`, `findById` y `delete`: por dentro lo sigue usando.

Comparación de operaciones:

| Operación | Efecto | Cuándo llega el SQL |
|---|---|---|
| `persist(entidad)` | La entidad pasa a gestionada y se marcará como nueva | Al hacer `flush` o `commit` |
| `find(clase, id)` | Busca por clave primaria | En la llamada, salvo que esté en memoria |
| `merge(entidad)` | Copia el estado de una entidad separada al contexto | Al hacer `flush` o `commit` |
| `remove(entidad)` | Marca la entidad para borrar | Al hacer `flush` o `commit` |
| `flush()` | Sincroniza el contexto con la base de datos | Inmediato |
| `createQuery(jpql)` | Consulta en JPQL | En la llamada |

## 4. Ejemplo práctico relacionado con DAW

Contexto: la aplicación de pedidos. El cliente envía un pedido nuevo con
`POST /api/pedidos` y hay que guardarlo.

Recorrido:

```text
1. El navegador envía POST /api/pedidos con los datos
2. El controlador llama a PedidoService.crear(...)
3. El servicio crea un objeto Pedido y llama a em.persist(pedido)
4. El pedido queda gestionado en el contexto de persistencia
5. Al terminar @Transactional, Hibernate hace flush
6. Se ejecuta: INSERT INTO pedido (cliente, total, estado) VALUES (?, ?, ?)
7. La base de datos confirma y el controlador responde 201 Created
```

El servicio nunca escribió el `INSERT` ni el `UPDATE` de ningún campo.

**Este recorrido no se ha ejecutado**: no se ha arrancado ninguna aplicación en
esta sesión. El flujo descrito es el que corresponde a Spring Boot con Spring Data
JPA, pero no está comprobado con el proyecto de clase.

## 5. Código pequeño comentado

```java
@Service
public class PedidoService {

    private final EntityManager em;    // (1) Spring Boot lo inyecta

    public PedidoService(EntityManager em) {   // (2) no se crea con new
        this.em = em;
    }

    @Transactional                      // (3) abre y cierra la transacción
    public Pedido crear(Pedido pedido) {
        em.persist(pedido);             // (4) lo marca: aún no hay INSERT
        return pedido;                  // (5) al salir: flush + commit + INSERT
    }
}
```

1. `EntityManager` es un bean gestionado por Spring; la forma clásica de pedirlo
   es con `@PersistenceContext` sobre el campo, aunque la inyección por
   constructor también funciona en Spring Boot.
2. La inyección por constructor deja visible la dependencia y facilita la prueba.
3. `@Transactional` hace que Spring abra la transacción al entrar y la cierre al
   salir; ahí se genera el SQL.
4. `persist` pasa la entidad a estado gestionado.
5. El `INSERT` se ejecuta al hacer `flush` o `commit`, no en la línea del
   `persist`. Si consultas la base de datos antes, la fila no está.

## 6. Diagrama (Mermaid)

```mermaid
flowchart LR
  A["Servicio<br/>@Transactional"] -->|"persist / find / remove"| B["EntityManager"]
  B --> C["Contexto de persistencia<br/>(entidades gestionadas)"]
  C -->|"flush al hacer commit"| D["Hibernate<br/>(proveedor JPA)"]
  D -->|"genera SQL"| E[("Base de datos")]
```

```mermaid
sequenceDiagram
  participant S as Servicio
  participant E as EntityManager
  participant H as Hibernate
  participant D as Base de datos
  S->>E: persist(pedido)
  Note over E: el pedido queda gestionado en memoria
  S->>E: termina @Transactional (commit)
  E->>H: flush
  H->>D: INSERT INTO pedido ...
  D-->>H: OK
  H-->>E: entidad con id asignado
  E-->>S: pedido persistido
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **EntityManager ≠ EntityManagerFactory**: la *factory* se crea una vez y sirve
  para fabricar EntityManagers; el EntityManager es el que se usa en cada
  operación. En Spring Boot casi nunca se ve la factory.
- **EntityManager ≠ repositorio de Spring Data**: el repositorio es la interfaz
  cómoda (`save`, `findById`); por dentro usa un EntityManager.
- **EntityManager ≠ conexión JDBC**: la conexión es el cable con la base de
  datos; el EntityManager trabaja con objetos y pide conexiones cuando las
  necesita.
- **EntityManager ≠ Hibernate `Session`**: `Session` es la API propia de
  Hibernate; `EntityManager` es la API estándar de JPA. En Hibernate están
  conectadas, pero no son la misma interfaz.
- **EntityManager ≠ SQL**: no ejecuta frases SQL directamente; genera SQL a
  partir de entidades y de consultas JPQL.

## 8. Errores frecuentes

- **Usarlo fuera de una transacción**: al guardar puede saltar
  `TransactionRequiredException`. Se evita con `@Transactional` en el servicio.
- **Creer que el `INSERT` sale en la línea de `persist`**: sale al hacer
  `flush` o `commit`. Si se consulta la base de datos antes, la fila no está.
- **Usar `persist` con una entidad que ya tiene identificador**: puede fallar o
  intentar insertar de nuevo. Para actualizar se usa `merge` o se modifica una
  entidad gestionada.
- **Tocar una relación perezosa fuera del contexto**: leer una relación `LAZY`
  después de cerrar la transacción produce `LazyInitializationException`.
- **Compartir un EntityManager entre hilos**: no es seguro para concurrencia.
  Spring da uno adecuado por transacción; no se guarda en un campo `static`.
- **Crearlo con `new`**: se pierde la configuración de Spring. Se inyecta, no se
  construye a mano.

## 9. Tres preguntas de repaso

1. ¿Qué hace `em.persist(pedido)` y en qué momento aparece el `INSERT`?
2. ¿Qué diferencia hay entre `EntityManager` y `EntityManagerFactory`?
3. ¿Por qué `find` puede no lanzar ninguna consulta a la base de datos?

### Respuestas

1. Pasa el objeto a estado gestionado dentro del contexto de persistencia y lo
   marca como nuevo. El `INSERT` no sale en esa línea: Hibernate lo genera al
   hacer `flush`, que en Spring Boot suele ocurrir al terminar el método
   `@Transactional`.
2. La factory se crea una vez para la aplicación y fabrica EntityManagers. El
   EntityManager es el objeto de trabajo que gestiona las entidades de una
   operación o transacción.
3. Porque si esa entidad ya está en el contexto de persistencia, el EntityManager
   la devuelve de memoria y no necesita consultar la base de datos. Es una de las
   ventajas del contexto de persistencia.

## 10. Términos relacionados

- [ORM](orm.md) — la capa general que traduce objetos y tablas; JPA/Hibernate es
  un ORM de Java.
- [DAO (Data Access Object)](dao.md) — la clase que organiza el acceso a datos y
  que puede usar el EntityManager por dentro.
- [Bean (Spring Boot)](beans-spring.md) — el EntityManager que Spring te inyecta
  está gestionado por el contenedor.
- [GenerationType: estrategias de generación de IDs](generationtype-estrategias-ids.md)
  — quién decide el identificador de una entidad nueva.
- [Anotaciones de Spring Boot para una API REST](anotaciones-api-rest-spring.md)
  — cómo llega la petición HTTP hasta el servicio que usa el EntityManager.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: entidad JPA, contexto de persistencia,
transacción, JPQL y `@Transactional`.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (documentación oficial):
  - [Jakarta Persistence 3.1 — `EntityManager`](https://jakarta.ee/specifications/persistence/3.1/apidocs/jakarta.persistence/jakarta/persistence/EntityManager.html):
    define el EntityManager como la interfaz para interactuar con el contexto de
    persistencia, y documenta `persist`, `find`, `merge`, `remove` y `flush`
    (cita traducida en la sección 2).
  - [Spring Data JPA — Persisting Entities](https://docs.spring.io/spring-data/jpa/reference/jpa/entity-persistence.html):
    `save` usa el `EntityManager` de JPA y llama a `persist` o `merge` según si la
    entidad es nueva.
  - [Hibernate ORM User Guide — Persistence Context](https://docs.jboss.org/hibernate/orm/6.6/userguide/html_single/Hibernate_User_Guide.html#pc):
    el contexto de persistencia y las operaciones sobre entidades.
  - [Spring Boot — SQL Databases](https://docs.spring.io/spring-boot/reference/data/sql.html):
    cómo configura Spring Boot la capa de datos y JPA.
- Límites:
  - **No se ha creado ni ejecutado ningún proyecto** de Spring Boot en esta
    sesión: el código es un ejemplo de cómo se escribe, sin comprobar que
    compile.
  - Los ejemplos usan `jakarta.persistence` (Spring Boot 3 y posterior). En
    Spring Boot 2 el paquete era `javax.persistence`.
  - No se ha comprobado el comportamiento de una versión concreta de Hibernate:
    los detalles pueden cambiar entre versiones.
  - La inyección de `EntityManager` por constructor está tomada del
    funcionamiento habitual de Spring Boot; la vía de la especificación JPA es
    `@PersistenceContext`, que no se ha probado en un proyecto real.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->