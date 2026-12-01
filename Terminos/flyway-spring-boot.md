---
termino: Flyway Spring Boot
fecha_creacion: 2026-10-22
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [flyway, spring-boot, java, base-de-datos, migraciones, sql]
---

# Flyway Spring Boot

## 1. Definición breve

**Flyway** es una herramienta de migración de bases de datos: aplica cambios
del esquema mediante scripts SQL numerados y versionados. **Flyway Spring
Boot** es ese mismo Flyway integrado en Spring Boot, de forma que las
migraciones pendientes se ejecutan solas al arrancar la aplicación.

Resuelve un problema muy concreto: sin Flyway, los cambios del esquema se
aplican a mano y el portátil, el servidor de clase y producción acaban con
tablas distintas. Con Flyway, el mismo script se ejecuta en el mismo orden
en todos los entornos y queda registrado cuáles se han aplicado ya.

Nota sobre el nombre: los scripts se llaman *versioned* (versionados) y su
nombre empieza por `V`; también existen los *repeatable* (`R`), que se
vuelven a ejecutar cuando cambian, y los *undo* (`U`), que deshacen una
versión concreta. En esta ficha se tratan los versionados, que son los que
se usan a diario. La palabra *migración* se usa aquí en el sentido de
«cambio versionado del esquema», no de «mover los datos a otro servidor».

## 2. Explicación paso a paso

1. **Añades la dependencia de Flyway.** Sin ella, Spring Boot no configura
   nada. En Spring Boot 4 se usa el *starter* `spring-boot-starter-flyway`,
   que cubre las bases de datos en memoria y en archivo. Para PostgreSQL o
   MySQL hace falta además el módulo específico
   (`org.flywaydb:flyway-database-postgresql` u `org.flywaydb:flyway-mysql`).
2. **Escribes los scripts de migración.** Van en
   `src/main/resources/db/migration` y se llaman
   `V1__crear_tabla_pedidos.sql`, `V2__anadir_columna_estado.sql` y así
   sucesivamente. La `V` marca que el script es versionado, el número fija el
   orden y los dos guiones bajos `__` separan la versión de la descripción.
3. **Spring Boot arranca y configura Flyway.** Spring detecta Flyway en el
   *classpath* y lo autoconfigura con el `DataSource` principal de la
   aplicación (el marcado como `@Primary`), es decir, con la misma conexión
   que usa el resto del proyecto.
4. **Flyway busca su tabla de historial.** Si no existe, la crea. Se llama
   `flyway_schema_history` y guarda, por cada migración aplicada, la versión,
   la descripción, la *checksum*, quién la aplicó y cuándo.
5. **Compara los scripts del classpath con el historial.** Las versiones que
   ya están apuntadas se saltan; las que faltan se ejecutan en orden
   ascendente.
6. **Cada migración se ejecuta dentro de una transacción.** Si un script
   falla, Flyway guarda el error con sus detalles, marca la migración como
   fallida y revierte lo que haya podido.
7. **Spring Boot llama a `Flyway.migrate()` durante el arranque**, como parte
   del arranque del contexto de aplicación, antes de que la aplicación
   empiece a recibir peticiones.
8. **El arranque es idempotente.** En el siguiente arranque no se repite
   ninguna migración ya aplicada, así que la operación se puede ejecutar
   todas las veces que haga falta.
9. **Si editas un script ya aplicado, la *checksum* no coincide** y Flyway
   detiene el arranque con un error. La corrección se hace con una migración
   nueva, no tocando la antigua.

**Idea clave:**

> «Migrate is the centerpiece of the Flyway workflow. It will scan the
> filesystem or your classpath for available migrations. It will compare them
> to the migrations that have been applied to the database. If any difference
> is found, it will migrate the database to close the gap. Executing migrate
> is idempotent and can be done safely regardless of the current version of
> the schema.»
>
> — [Redgate Flyway, «Migrations»](https://documentation.red-gate.com/flyway/flyway-concepts/migrations),
> consultada el 1 de diciembre de 2026. Traducción: «Migrate es la pieza
> central del flujo de trabajo de Flyway. Buscará en el sistema de archivos
> o en tu classpath las migraciones disponibles y las comparará con las que
> ya se han aplicado a la base de datos. Si encuentra diferencias, migrará
> la base de datos para cerrar la brecha. Ejecutar migrate es idempotente y
> se puede hacer con seguridad independientemente de la versión actual del
> esquema.»

## 3. Para qué sirve y cuándo se utiliza

- Sirve para **crear y cambiar las tablas de forma repetible**: el mismo
  script produce el mismo resultado en tu portátil, en el servidor de clase
  y en producción.
- Sirve para **saber en qué versión está cada base de datos** y qué cambios
  se han aplicado ya.
- Sirve para **trabajar en equipo sin pisarse**: cada cambio del esquema viaja
  como un archivo versionado en el repositorio.
- Se usa cuando el esquema **evoluciona con el proyecto**: nuevas tablas,
  columnas, índices, tipos o datos iniciales.
- Se usa en lugar de `spring.jpa.hibernate.ddl-auto: update` en cualquier
  entorno que no sea de prueba: `update` deduce el esquema a partir de las
  entidades y no lleva historial.
- También se puede usar Flyway sin Spring Boot, desde línea de comandos o
  con un *plugin* de Maven o Gradle; aquí se explica la integración con
  Spring Boot.

Comparación de mecanismos para construir el esquema:

| Mecanismo | Versiones | Historial | Quién escribe el SQL | Adecuado en producción |
|---|---|---|---|---|
| Flyway | Sí (`V1`, `V2`...) | Sí (`flyway_schema_history`) | Tú | Sí |
| Liquibase | Sí (*changelogs*) | Sí | Tú | Sí |
| Hibernate `ddl-auto` | No | No | Lo genera Hibernate | No |
| `schema.sql` / `data.sql` | No | No | Tú | No recomendado |

La documentación de Spring Boot aconseja usar un único mecanismo para
generar el esquema: si usas Flyway o Liquibase, deja que sean ellos solos
los que creen las tablas.

## 4. Ejemplo práctico relacionado con DAW

Una API REST de pedidos con PostgreSQL. El proyecto tiene dos migraciones
en `src/main/resources/db/migration`:

```sql
-- V1__crear_tabla_pedidos.sql
CREATE TABLE pedidos (
    id BIGSERIAL PRIMARY KEY,
    cliente VARCHAR(100) NOT NULL,
    total NUMERIC(10, 2) NOT NULL
);

-- V2__anadir_estado.sql
ALTER TABLE pedidos ADD COLUMN estado VARCHAR(20) NOT NULL DEFAULT 'PENDIENTE';
```

La primera vez que arranca la aplicación, Flyway ejecuta `V1` y `V2` y apunta
las dos en `flyway_schema_history`. Si al día siguiente añades
`V3__crear_indice_cliente.sql`, solo se ejecuta `V3`: las anteriores ya
están registradas. También puedes colocar migraciones de datos de prueba en
`src/test/resources/db/migration` (por ejemplo
`V9999__datos_prueba.sql`): se ejecutan después de las de producción y solo
cuando arrancan las pruebas.

**Este ejemplo no se ha ejecutado en esta sesión**: no se ha creado ningún
proyecto de Spring Boot ni se ha lanzado ninguna migración. La descripción
del resultado esperado se apoya en la documentación enlazada en la sección
11, no en una comprobación propia.

## 5. Código pequeño comentado

Configuración mínima en `application.yml`:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/tienda   # conexión que usará Flyway
    username: daw                                  # usuario ficticio de ejemplo
    password: daw                                  # valor de prueba, nunca uno real
  jpa:
    hibernate:
      ddl-auto: validate   # (1) Hibernate solo comprueba, no crea tablas
  flyway:
    enabled: true          # (2) Spring ejecuta Flyway al arrancar
    locations: classpath:db/migration  # (3) carpeta donde busca los scripts
```

1. Con `validate`, Hibernate comprueba al arrancar que las tablas que
   necesitan las entidades existen, pero no las crea ni las modifica. Los
   cambios del esquema los hace Flyway.
2. Spring Boot activa Flyway en cuanto lo encuentra en el classpath, así que
   `enabled: true` es lo que ocurre de todos modos. Se pone `false` solo si
   quieres desactivarlo de forma explícita.
3. Es la ruta por defecto. Solo hace falta cambiarla si guardas los scripts
   en otra carpeta, y admite una lista separada por comas.

## 6. Diagrama (Mermaid)

Qué hace Spring Boot cuando arranca con Flyway en el proyecto:

```mermaid
flowchart TD
  A["Arranca Spring Boot"] --> B{"¿Flyway está<br/>en el classpath?"}
  B -->|No| Z["La app arranca<br/>sin migraciones"]
  B -->|Sí| C["Spring autoconfigura Flyway<br/>con el DataSource principal"]
  C --> D["Lee los scripts de<br/>db/migration (V1, V2, V3...)"]
  D --> E["Consulta la tabla<br/>flyway_schema_history"]
  E --> F{"¿Hay versiones<br/>pendientes?"}
  F -->|No| G["No hace nada:<br/>la base ya está al día"]
  F -->|Sí| H["Ejecuta las pendientes<br/>en orden, una a una"]
  H --> I["Apunta cada migración:<br/>versión, checksum, autor, fecha"]
  I --> J["La app sigue arrancando<br/>con el esquema actualizado"]
  G --> J
  Z --> J
```

Qué pasa en el segundo arranque, cuando ya todo está aplicado:

```mermaid
sequenceDiagram
  participant App as Aplicación
  participant F as Flyway
  participant DB as PostgreSQL
  App->>F: migrate() al arrancar
  F->>DB: SELECT del historial flyway_schema_history
  DB-->>F: V1 y V2 aplicadas
  F->>F: Compara V1, V2 del classpath con el historial
  F-->>App: Nada que aplicar (idempotente)
  Note over App,DB: Si editas V2, la checksum ya no coincide<br/>y el arranque falla
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **Flyway ≠ Hibernate `ddl-auto`**: Hibernate crea o modifica las tablas
  deduciendo el esquema a partir de las clases Java; Flyway ejecuta scripts
  SQL escritos por ti, en un orden fijo y con historial de lo aplicado.
- **Flyway ≠ `schema.sql` / `data.sql`**: esos scripts de Spring Boot se
  ejecutan al inicio, pero no llevan versiones ni registro de lo aplicado.
  La documentación de Spring Boot no recomienda combinarlos con Flyway.
- **Flyway ≠ Liquibase**: los dos son herramientas de migración. Flyway
  trabaja sobre todo con scripts SQL versionados; Liquibase usa *changelogs*
  en XML, YAML, JSON o SQL.
- **Migración ≠ copia de seguridad**: una migración cambia el esquema, no
  guarda una copia de los datos. Si algo sale mal, hacen falta además las
  copias de seguridad de costumbre.
- **Flyway ≠ ORM**: Flyway no traduce objetos Java a tablas; solo aplica
  cambios en la base de datos. El ORM (por ejemplo, Hibernate) es otra pieza
  del proyecto.

## 8. Errores frecuentes

- **Editar una migración ya aplicada**: Flyway detecta que la *checksum*
  cambió y el arranque falla. Lo correcto es crear una migración nueva
  (`V3__corregir_algo.sql`) que haga el cambio.
- **Repetir un número de versión**: dos archivos `V2__...` provocan un error
  de versión duplicada. Cada migración necesita un número distinto.
- **Mezclar Flyway con `ddl-auto: update`**: hay dos mecanismos intentando
  cambiar el esquema a la vez. Deja `ddl-auto` en `validate` o en `none` y
  deja que mande Flyway. Ten en cuenta que, si no hay Flyway ni Liquibase y
  la base es en memoria, Spring Boot pone `create-drop` por defecto.
- **Nombre de archivo mal escrito**: faltan los dos guiones bajos o la `V`
  no está en mayúscula. El archivo se ignora o Flyway no lo reconoce.
- **No añadir el módulo de la base de datos**: con las versiones recientes,
  PostgreSQL o MySQL necesitan su módulo aparte
  (`flyway-database-postgresql`, `flyway-mysql`). Si falta, aparece un error
  de base de datos no soportada.
- **Borrar `flyway_schema_history` a mano**: Flyway cree que la base está
  vacía e intenta aplicar todo otra vez. Esa tabla es su memoria.
- **Usar `flyway clean` en producción**: `clean` borra los objetos de la base
  de datos. Es una orden destructiva que no se usa en un entorno real.

## 9. Tres preguntas de repaso

1. ¿Dónde se guardan por defecto los scripts de migración y cómo se llaman?
2. ¿Qué hace Flyway con una migración que ya se aplicó en un arranque
   anterior?
3. ¿Por qué no se debe cambiar un script `V1` que ya está en producción?
4. ¿Qué ocurre si el proyecto tiene Flyway y `ddl-auto` puesto en `update`?

### Respuestas

1. Por defecto, en `src/main/resources/db/migration` (en el *classpath*,
   `classpath:db/migration`). Los archivos siguen el patrón
   `V<número>__<nombre>.sql`, por ejemplo `V1__crear_tabla_pedidos.sql`. La
   ruta se puede cambiar con `spring.flyway.locations`.
2. La salta: ya está apuntada en la tabla `flyway_schema_history`, con su
   versión y su *checksum*. Solo se ejecutan las versiones que aún no
   aparecen en ese historial.
3. Porque Flyway guarda una *checksum* del archivo. Si cambias su contenido,
   la comprobación falla y la aplicación no arranca. Para corregir algo se
   crea una migración nueva. (Si el script todavía no se ha aplicado en
   ningún entorno, sí se puede corregir antes de ejecutarlo.)
4. Hay dos mecanismos intentando cambiar el esquema a la vez, y sus decisiones
   pueden chocar. La práctica habitual es dejar `ddl-auto` en `validate` o en
   `none` y que sea Flyway quien cree y modifique las tablas.

## 10. Términos relacionados

- [ORM](orm.md) — Hibernate y JPA se encargan de los objetos; Flyway se
  encarga del esquema.
- [Bean (Spring Boot)](beans-spring.md) — Spring Boot autoconfigura Flyway
  como un bean más y lo ejecuta al arrancar.
- [Anotaciones de Spring Boot para una API REST](anotaciones-api-rest-spring.md)
  — el resto de piezas de la API que se apoya en esas tablas.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: migración de base de datos, Liquibase
y Hibernate `ddl-auto`.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas el 1 de diciembre de 2026:
  - [Spring Boot — Database Initialization](https://docs.spring.io/spring-boot/how-to/data-initialization.html)
    (Spring Boot 4.2.0): *starter* `spring-boot-starter-flyway`, módulos
    `flyway-database-postgresql` y `flyway-mysql`, patrón
    `V<VERSION>__<NAME>.sql`, ruta `classpath:db/migration`,
    `spring.flyway.locations`, ejecución con `Flyway.migrate()` al arrancar,
    uso del `DataSource` `@Primary`, migraciones de prueba en
    `src/test/resources/db/migration` y el valor por defecto de `ddl-auto`
    según haya o no un gestor de esquema.
  - [Redgate Flyway — Migrations](https://documentation.red-gate.com/flyway/flyway-concepts/migrations):
    definición de migración, tipos (versionada, repetible, *undo*), tabla de
    historial, ejecución en orden, transacción por migración e idempotencia de
    `migrate`.
- Límites:
  - **No se ha creado ni ejecutado ningún proyecto** de Spring Boot en esta
    sesión: el código de las secciones 4 y 5 es un ejemplo, no una prueba
    real.
  - Los nombres de dependencias y los valores por defecto cambian entre
    versiones de Spring Boot y de Flyway. Lo descrito corresponde a la
    documentación de Spring Boot 4.2.0; comprueba la versión de tu proyecto.
  - El comportamiento exacto depende de la base de datos (PostgreSQL, MySQL,
    H2...). Aquí se explica el caso general.
  - No se ha consultado el material de clase para esta ficha: no hay contexto
    de clase que citar.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->