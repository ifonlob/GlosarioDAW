---
termino: DAO (Data Access Object)
fecha_creacion: 2026-11-10
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [dao, patron, base-de-datos, persistencia, java, spring, spring-data]
---

# DAO (Data Access Object)

## 1. Definición breve

**DAO** son las siglas de *Data Access Object* («objeto de acceso a datos»). Es
una clase, o más habitualmente una interfaz con su implementación, cuya única
tarea es **hablar con el almacén de datos**: guardar, buscar, modificar y borrar.

El problema que resuelve: sin un DAO, el SQL y los detalles de la base de datos
se reparten por controladores, servicios y plantillas, y cualquier cambio de una
tabla obliga a buscar consultas por todo el proyecto. El DAO concentra ese acceso
en un solo sitio y habla el idioma del negocio («guarda este pedido»), no el de
la base de datos.

## 2. Explicación paso a paso

1. **Eliges las operaciones** con palabras del negocio: «guardar un pedido»,
   «buscar un pedido por id», «listar los pedidos de un cliente».
2. **Escribes la interfaz** con esos métodos. La interfaz es el contrato que verá
   el resto de la aplicación.
3. **Escribes la implementación** que sí conoce el detalle técnico: SQL, JPA, un
   fichero o una API externa. Por ejemplo, `JpaPedidoDao`.
4. **Registras la implementación como bean** con `@Repository`. Spring la crea y
   la conecta (véase [Bean (Spring Boot)](beans-spring.md)).
5. **El servicio usa la interfaz**, no la implementación. Así no sabe si los datos
   están en MySQL, en PostgreSQL o en memoria.
6. **El DAO devuelve objetos del dominio**, no filas ni `ResultSet`: el resto del
   código no debería ver detalles de la base de datos.
7. **Puedes tener una segunda implementación** para los tests, en memoria, sin
   base de datos.
8. **Si cambia la tecnología de almacenamiento**, cambias el DAO. El servicio y
   el controlador no se tocan.

**Idea clave:**

> «The central interface in the Spring Data repository abstraction is
> `Repository`. It takes the domain class to manage as well as the identifier
> type of the domain class as type arguments.» («La interfaz central de la
> abstracción de repositorio de Spring Data es `Repository`. Recibe como
> argumentos de tipo la clase del dominio que gestiona y el tipo de su
> identificador.»)
> — [Spring Data JPA — Core concepts](https://docs.spring.io/spring-data/jpa/reference/repositories/core-concepts.html)

En Spring Boot no hace falta escribir la implementación a mano: declaras una
interfaz que extiende `JpaRepository` y Spring Data escribe la implementación por
ti, con operaciones como `save`, `findById`, `findAll` y `delete`. El DAO
sigue siendo la idea de fondo; Spring Data es la forma cómoda de aplicarla.

## 3. Para qué sirve y cuándo se utiliza

- Sirve para **no repartir SQL** por controladores, servicios y plantillas.
- Sirve para **cambiar de base de datos** (o de tecnología) con menos cambios.
- Sirve para **probar sin base de datos**: se usa un DAO falso en memoria.
- Sirve para **traducir excepciones** de base de datos a errores del mismo tipo
  (eso hace `@Repository`).
- Se usa en aplicaciones por capas: controlador → servicio → DAO → base de datos.
- En Spring Boot, los repositorios de Spring Data (`JpaRepository`) hacen este
  papel con menos código.
- **No** hace falta en un script de veinte líneas que lee un fichero una vez.

Comparación de las piezas que se confunden con más frecuencia:

| Pieza | Qué es | Ejemplo en la app de pedidos |
|---|---|---|
| DAO | Interfaz + implementación que organiza el acceso a datos | `PedidoDao` / `JpaPedidoDao` |
| Repositorio (Spring Data) | Interfaz que Spring implementa sola | `PedidoRepository extends JpaRepository` |
| [ORM](orm.md) | Herramienta que traduce objetos y tablas | Hibernate / JPA |
| [EntityManager](entity-manager.md) | Objeto de JPA que ejecuta las operaciones | `em.persist(pedido)` |

## 4. Ejemplo práctico relacionado con DAW

Contexto: la aplicación de pedidos. El navegador pide `GET /api/pedidos/7` y hay
que mostrar ese pedido.

Recorrido:

```text
1. El navegador pide GET /api/pedidos/7
2. El controlador llama a PedidoService.buscar(7)
3. El servicio llama a pedidoDao.buscarPorId(7)
4. El DAO ejecuta la búsqueda: SELECT p FROM Pedido p WHERE p.id = 7
5. El DAO devuelve el objeto Pedido
6. El controlador responde con el DTO del pedido en JSON
```

Ni el controlador ni el servicio saben cómo se ha escrito esa consulta ni qué
base de datos la responde. Si mañana se añade un segundo DAO que lea de un
fichero, el servicio no cambia.

Con Spring Data, los pasos 3 a 5 se reducen a declarar la interfaz:

```java
public interface PedidoRepository extends JpaRepository<Pedido, Long> { }
```

y el servicio llama a `pedidoRepository.findById(7)`.

**Estos recorridos no se han ejecutado**: no se ha arrancado ninguna aplicación
en esta sesión. El flujo descrito corresponde a una aplicación Spring Boot
estándar, pero no está comprobado con el proyecto de clase.

## 5. Código pequeño comentado

```java
// (1) La interfaz habla el idioma del negocio, no el de SQL
public interface PedidoDao {
    Pedido buscarPorId(Long id);
    void guardar(Pedido pedido);
}

// (2) La implementación es la que conoce el detalle técnico
@Repository
public class JpaPedidoDao implements PedidoDao {

    private final EntityManager em;              // (3) Spring lo inyecta

    public JpaPedidoDao(EntityManager em) {
        this.em = em;
    }

    @Override
    public Pedido buscarPorId(Long id) {
        return em.find(Pedido.class, id);        // (4) detalle técnico de JPA
    }

    @Override
    @Transactional                              // (5) la escritura necesita transacción
    public void guardar(Pedido pedido) {
        em.persist(pedido);                     // (6) el INSERT sale al hacer commit
    }
}
```

1. El servicio solo verá `PedidoDao`; esta interfaz es la frontera entre el
   negocio y el detalle (la idea del [DIP](dip.md)).
2. `@Repository` registra la implementación como bean y activa la traducción de
   excepciones de base de datos.
3. `EntityManager` es el objeto de JPA que ejecuta las operaciones; se explica en
   [EntityManager](entity-manager.md).
4. `find` busca por clave primaria y devuelve el objeto ya montado.
5. `@Transactional` abre la transacción: sin ella, las escrituras fallan con
   `TransactionRequiredException`.
6. `persist` marca la entidad como gestionada; el `INSERT` se ejecuta al hacer
   `flush` o `commit`, no en esta línea.

## 6. Diagrama (Mermaid)

```mermaid
flowchart LR
  C["Controlador<br/>(HTTP)"] --> S["Servicio<br/>(reglas del negocio)"]
  S -->|"pide datos"| D["PedidoDao<br/>(interfaz)"]
  D -->|"implementa"| J["JpaPedidoDao<br/>(detalle: JPA/SQL)"]
  J --> DB[(Base de datos)]

  T["PedidoDaoFalso<br/>(para tests)"] -.->|"también implementa"| D
```

```mermaid
sequenceDiagram
  participant S as PedidoService
  participant I as PedidoDao (interfaz)
  participant J as JpaPedidoDao
  participant DB as Base de datos
  S->>I: buscarPorId(7)
  Note over I: el servicio no sabe qué implementación hay detrás
  I->>J: buscarPorId(7)
  J->>DB: SELECT p FROM Pedido WHERE id = 7
  DB-->>J: fila
  J-->>S: objeto Pedido
```

> El servicio solo conoce la interfaz `PedidoDao`. La base de datos queda
> escondida detrás de ella, y en un test se puede cambiar por un DAO falso.
>
> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **DAO ≠ ORM**: el ORM es la herramienta que traduce objetos a tablas; el DAO es
  la clase que organiza el acceso a los datos. Un DAO puede usar un ORM por
  dentro o escribir SQL a mano.
- **DAO ≠ repositorio**: se parecen mucho y a menudo se usan como sinónimos. El
  repositorio suele hablar en términos del dominio («guarda este pedido»); el DAO
  está más pegado al almacén («inserta esta fila»). En Spring Boot la frontera
  práctica es que el repositorio lo escribe Spring Data.
- **DAO ≠ DTO**: el [DTO](dtos.md) transporta datos hacia fuera; el DAO los
  guarda y los recupera.
- **DAO ≠ entidad**: la entidad es el dato (`Pedido`); el DAO es quien lo lee y
  lo escribe.
- **DAO ≠ «DAO descentralizada»**: en el mundo de las criptomonedas, DAO
  significa *Decentralized Autonomous Organization*. Este glosario solo explica
  el sentido de programación.

## 8. Errores frecuentes

- **Poner SQL en el controlador o en el servicio**: cuando cambia una tabla hay
  que buscar el SQL por todo el proyecto.
- **Devolver filas sueltas o `ResultSet`**: el resto del código se llena de
  detalles de la base de datos. Mejor devolver objetos del dominio.
- **Meter reglas de negocio en el DAO**: el DAO guarda y busca; las reglas van en
  el servicio.
- **No cerrar la conexión ni controlar la transacción**: la aplicación se queda
  sin conexiones o guarda datos a medias. Con Spring, delega en `@Transactional`.
- **Crear un DAO a mano cuando Spring Data ya lo resuelve**: en Spring Boot,
  muchas veces basta con extender `JpaRepository`. Escribir la implementación a
  mano tiene sentido cuando la consulta es muy específica.
- **Nombrar el DAO como la tabla** (`PedidosTableDao`): mejor usar el nombre del
  concepto (`PedidoDao`).

## 9. Tres preguntas de repaso

1. ¿Qué significa DAO y cuál es su única responsabilidad?
2. ¿Por qué el servicio debería usar la interfaz `PedidoDao` y no `JpaPedidoDao`?
3. ¿En qué se diferencia un DAO de un ORM y de un repositorio de Spring Data?

### Respuestas

1. *Data Access Object*, «objeto de acceso a datos». Su responsabilidad es
   guardar, buscar, modificar y borrar datos en el almacén; no decide reglas del
   negocio ni prepara respuestas HTTP.
2. Porque así el servicio no depende de la tecnología. Se puede cambiar la
   implementación (MySQL, un fichero, memoria) o usar un DAO falso en los tests
   sin tocar el servicio. Es la idea que explica el [DIP](dip.md).
3. El ORM es una herramienta que traduce objetos a tablas y genera SQL; el DAO es
   una forma de organizar el código para que el acceso a datos esté en un solo
   sitio, y puede usar un ORM por dentro. El repositorio de Spring Data es la
   versión lista para usar: declaras la interfaz y el framework escribe la
   implementación.

## 10. Términos relacionados

- [ORM](orm.md) — la capa que traduce objetos y tablas; el DAO puede apoyarse en
  ella.
- [EntityManager](entity-manager.md) — el objeto de JPA que usa la implementación
  del DAO para hablar con la base de datos.
- [DIP (Dependency Inversion Principle)](dip.md) — por qué el servicio depende de
  la interfaz y no de la implementación.
- [DTO (Data Transfer Object)](dtos.md) — objeto que transporta datos, frente al
  DAO, que los guarda.
- [Bean (Spring Boot)](beans-spring.md) — un DAO anotado con `@Repository` es un
  bean que Spring crea y conecta.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: repositorio de Spring Data, capa de
persistencia, transacción y conexión a base de datos.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas:
  - [Spring Data JPA — Core concepts](https://docs.spring.io/spring-data/jpa/reference/repositories/core-concepts.html):
    la interfaz `Repository` como centro de la abstracción y los métodos CRUD
    (`save`, `findById`, `findAll`, `delete`); la cita traducida está en la
    sección 2.
  - [Spring Data JPA — Persisting Entities](https://docs.spring.io/spring-data/jpa/reference/jpa/entity-persistence.html):
    `save` usa el `EntityManager` de JPA y llama a `persist` o `merge` según si la
    entidad es nueva.
  - [Baeldung — The DAO Pattern in Java](https://www.baeldung.com/java-dao-pattern):
    el DAO como patrón que aísla la lógica de negocio de la persistencia mediante
    una API abstracta, y su implementación con JPA.
- La página clásica del patrón DAO en Oracle
  (`oracle.com/java/technologies/dataaccessobject.html`) respondió **403** en una
  consulta anterior; no se usa como fuente y no se ha vuelto a intentar.
- Límites:
  - **No se ha creado ni ejecutado ningún proyecto** en esta sesión: el código es
    un ejemplo de cómo se escribe, sin comprobar que compile.
  - La diferencia entre «DAO» y «repositorio» depende del autor y del proyecto;
    aquí se explica de forma sencilla.
  - El diagrama Mermaid no se ha validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->