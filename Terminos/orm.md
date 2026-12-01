---
termino: ORM
fecha_creacion: 2026-10-01
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [base-de-datos, php, objetos, sql, patron, java, jpa]
---

# ORM

## 1. Definición breve

**ORM** son las siglas de *Object-Relational Mapping* («mapeo entre objetos y
relaciones»). Es una capa que hace de traductora: te permite trabajar con
**objetos** de tu lenguaje de programación y el ORM se encarga de convertirlos en
filas y columnas de una base de datos relacional (MySQL, PostgreSQL, SQLite…).

El problema que resuelve: los datos viven en tablas (filas y columnas) y el
código vive en objetos (clases con propiedades y métodos). Las dos formas no se
parecen, y traducirlas a mano en cada consulta es repetitivo y da errores. El ORM
pone la traducción en un solo sitio.

> **Aviso de significado:** en marketing, «ORM» también quiere decir
> *Optimización de Ventas Relacionales* (la gestión comercial de los contactos
> interesados en un producto). En este
> glosario solo se explica el sentido técnico de programación.

## 2. Explicación paso a paso

1. **Tienes clases, no sentencias SQL.** En PHP, Java o Python los datos son
   objetos: una clase `Usuario` con `nombre` y `email`.
2. **Tienes tablas, no clases.** En la base de datos los mismos datos son una
   fila de la tabla `usuarios` con las columnas `nombre` y `email`.
3. **Declaras la correspondencia.** Escribes una clase de entidad y la marcas con
   la anotación o el atributo del ORM (`#[ORM\Entity]` en Doctrine,
   `@Entity` en JPA). Ahí describes qué campo corresponde a qué columna.
4. **Guardas objetos.** Escribes `$repo->save($usuario)` (Doctrine) o
   `em.persist(usuario)` (JPA) y el ORM genera el `INSERT` correspondiente.
5. **El ORM lee los metadatos** (la descripción de tus clases) y construye el SQL
   con los parámetros correctos; no concatenas valores a mano.
6. **Al leer, devuelve objetos.** Un `SELECT` se ejecuta dentro del ORM y el
   resultado llega como objetos ya rellenos, sin recorrer filas una a una.
7. **Gestiona las relaciones.** Si un usuario tiene pedidos, el ORM sabe cargarlos
   (a veces solo cuando los pides: *lazy*; otras veces de golpe: *eager*).
8. **En Java pasa igual.** Hibernate es el ORM de Java y JPA es el estándar que
   implementa; Spring Boot lo configura por defecto (véase
   [EntityManager](entity-manager.md)).

**Dato importante:** un ORM **no reemplaza a SQL**. Está por encima y acaba
usando SQL. Por eso conviene seguir aprendiendo SQL: para depurar, para las
consultas complejas y para entender la lentitud de una consulta.

**Idea clave:**

> «PDO proporciona una interfaz de abstracción al *acceso a datos*, lo que
> significa que se utilizan las mismas funciones para ejecutar consultas o
> recuperar los datos independientemente de la base de datos utilizada. PDO no
> proporciona *ninguna* abstracción de *base de datos*: no reescribe el SQL, ni
> emula funcionalidades ausentes.»
> — [PHP — Manual de PDO](https://www.php.net/manual/es/book.pdo.php)

La cita marca la frontera. PDO ejecuta el SQL que tú escribes; un ORM además
*escribe* ese SQL y convierte las filas en objetos.

## 3. Para qué sirve y cuándo se utiliza

- Sirve para **no escribir SQL a mano** en el día a día y trabajar con objetos
  que se parecen al dominio (un `Pedido`, un `Usuario`).
- Sirve para **ahorrar código repetitivo**: la conversión de resultados, los
  `INSERT` y `UPDATE` de siempre.
- Sirve para **mantener el SQL en un solo sitio**: los cambios de esquema se
  gestionan con migraciones y metadatos, no con consultas repartidas por las
  clases.
- Se usa cuando el equipo trabaja con objetos y quiere que el acceso a datos sea
  homogéneo.
- Se usa en proyectos medianos y grandes, donde el volumen de consultas
  repetitivas hace que el esfuerzo de configurar el ORM salga a cuenta.
- **No** se usa cuando se necesita un informe muy complejo: los ORM permiten
  escribir SQL nativo de todos modos.

ORM habituales por lenguaje:

| Lenguaje | ORM conocido | Proyecto oficial |
|---|---|---|
| PHP | Doctrine ORM | [doctrine-project.org](https://www.doctrine-project.org/projects/orm.html) |
| PHP (Laravel) | Eloquent | Documentación de Laravel |
| Java | Hibernate (implementa JPA) | [hibernate.org/orm](https://hibernate.org/orm/) |
| Python | ORM de Django | [docs.djangoproject.com](https://docs.djangoproject.com/en/stable/topics/db/models/) |
| Node.js | Prisma | Documentación de Prisma |

## 4. Ejemplo práctico relacionado con DAW

Contexto: la web de una tienda. El usuario pide el catálogo y la página debe
listar los productos con su nombre y su precio.

Recorrido:

```text
1. El usuario pulsa "Ver catálogo"
2. El navegador pide GET /catalogo
3. El controlador pide al ORM los productos
4. El ORM ejecuta SELECT * FROM producto y devuelve objetos Producto
5. La plantilla recorre los objetos y pinta nombre y precio
6. En el HTML no hay ni una línea de SQL
```

Resultado esperado en el navegador: una tabla con una fila por producto. En el
código de la plantilla aparecen `$producto->getNombre()` y
`$producto->getPrecio()`, nunca `$fila['nombre']`.

**Este recorrido no se ha ejecutado**: no se ha arrancado ninguna aplicación en
esta sesión. El flujo descrito es el habitual con Doctrine, pero el resultado no
está comprobado.

## 5. Código pequeño comentado

Comparación rápida: **sin ORM** (PDO y SQL a mano) frente a **con ORM** (Doctrine).

```php
// SIN ORM: escribo el SQL y leo fila a fila
$sql = "SELECT nombre, email FROM usuarios WHERE activo = 1";   // SQL escrito a mano
$consulta = $pdo->query($sql);                                  // ejecuto la sentencia
foreach ($consulta as $fila) {                                  // cada fila es un array
    echo $fila['nombre'] . ' - ' . $fila['email'] . "\n";       // leo por nombre de columna
}

// CON ORM: pido objetos
$usuarios = $repo->findBy(['activo' => true]);   // el ORM escribe el SELECT
foreach ($usuarios as $u) {                      // cada elemento es un objeto Usuario
    echo $u->getNombre() . ' - ' . $u->getEmail() . "\n";   // leo con métodos
}
```

Y la clase que el ORM lee para saber a qué tabla corresponde cada campo:

```php
#[ORM\Entity]                              // esta clase es una entidad
#[ORM\Table(name: 'usuarios')]              // se guarda en la tabla usuarios
class Usuario {
    #[ORM\Id, ORM\GeneratedValue, ORM\Column]  // clave primaria autogenerada
    private ?int $id = null;

    #[ORM\Column]                            // columna normal de la tabla
    private string $nombre = '';
}
```

Las anotaciones o atributos son los metadatos: la descripción que el ORM usa para
traducir entre la clase y la tabla.

## 6. Diagrama (Mermaid)

```mermaid
flowchart LR
  A["Clase en PHP<br/>objetos"] -->|"ORM traduce"| B["SQL generado"]
  B --> C[("Base de datos<br/>tablas y filas")]
  C -->|"SELECT resultados"| B
  B -->|"ORM construye"| A
```

```mermaid
sequenceDiagram
  participant U as Usuario
  participant N as Navegador
  participant S as Servidor (controlador)
  participant O as ORM
  participant D as Base de datos
  U->>N: pulsa "Ver catálogo"
  N->>S: GET /catalogo
  S->>O: findBy(Producto)
  O->>D: SELECT * FROM producto
  D-->>O: filas
  O-->>S: objetos Producto
  S-->>N: HTML con los datos
  N-->>U: página
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **SQL**: es el lenguaje que habla con la base de datos. El ORM lo genera por
  ti; no es lo mismo.
- **PDO** (PHP Data Objects): es la interfaz de PHP para acceder a la base de
  datos. Según el manual de PHP, PDO da abstracción del **acceso a datos**, pero
  **no** reescribe el SQL: no es un ORM.
- **DAO / repositorio**: es el patrón (la forma de organizar el código) que suele
  acompañar al ORM, como se ve en [DAO](dao.md). El ORM es la herramienta; el
  repositorio, el patrón.
- **HQL / DQL / JPQL**: es el «lenguaje de consultas de los ORM». No es SQL de
  base de datos: se escriben consultas con nombres de clases y campos, y el ORM
  las traduce a SQL.
- **ORM ≠ JPA**: JPA es la especificación estándar de Java para persistencia;
  Hibernate es una implementación de esa especificación. Decir «JPA» y decir
  «Hibernate» no es exactamente lo mismo, aunque en la práctica vayan juntos en
  Spring Boot.

## 8. Errores frecuentes

- **Creer que no hace falta saber SQL**: si el ORM falla o va lento, sin SQL no
  sabes qué está pasando. Se complementa, no sustituye.
- **Consultas N+1**: pedir cien usuarios y luego los pedidos de cada uno **uno a
  uno** genera ciento una consultas y la web va muy lenta. Se resuelve cargando
  las relaciones por adelantado.
- **Dejar que el ORM adivine nombres**: hay que declarar cómo se llama cada tabla
  y cada columna; si no, el ORM busca nombres que no existen y falla.
- **Cambiar de ORM a mitad de proyecto**: cada ORM tiene su configuración y sus
  mecanismos; migrar es costoso.
- **No controlar las transacciones**: si se guardan muchos datos, hay que usar
  transacciones para que no queden guardados a medias.
- **Tratar la entidad como un DTO**: la entidad está pensada para la base de
  datos, no para la respuesta HTTP. Para la API conviene un
  [DTO](dtos.md).

## 9. Tres preguntas de repaso

1. ¿Qué dos cosas traduce entre sí un ORM y por qué hace falta?
2. ¿PDO es un ORM? ¿Qué diferencia hay?
3. ¿Qué es el problema de las consultas N+1 y por qué aparece al usar un ORM?

### Respuestas

1. Traduce entre **objetos** del lenguaje de programación (clases con
   propiedades y métodos) y **tablas** de la base de datos relacional (filas y
   columnas). Hace falta porque las dos formas de representar los datos no se
   parecen y traducirlas a mano en cada consulta es repetitivo.
2. No. PDO es una interfaz de acceso a datos: ejecuta el SQL que tú escribes,
   con las mismas funciones para cualquier base de datos. El ORM además escribe
   ese SQL y convierte las filas en objetos. El manual de PHP lo dice así: PDO
   no proporciona ninguna abstracción de base de datos.
3. Es hacer una consulta para el dato principal y, por cada resultado, otra
   consulta para sus datos relacionados. Con cien productos son ciento una
   consultas y la web va muy lenta. Se evita cargando las relaciones de golpe.

## 10. Términos relacionados

- [DAO (Data Access Object)](dao.md) — el patrón que organiza el código que usa
  el ORM; el ORM es la herramienta, el DAO la organización.
- [EntityManager](entity-manager.md) — el objeto de JPA, el ORM estándar de Java,
  con el que se trabaja en Spring Boot.
- [GenerationType: estrategias de generación de IDs](generationtype-estrategias-ids.md)
  — quién decide el identificador de una entidad nueva.
- [DTO (Data Transfer Object)](dtos.md) — el objeto que se usa en la frontera con
  el cliente, distinto de la entidad que gestiona el ORM.
- [HTTP](http.md) — el protocolo con el que el navegador pide las páginas cuyos
  datos vienen del ORM.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear fichas propias para: SQL, PDO, entidad, relación,
migraciones, transacción y JPQL.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (documentación oficial):
  - [Doctrine ORM — Object Relational Mapper](https://www.doctrine-project.org/projects/orm.html):
    definición de Doctrine como «Object-Relational-Mapper for PHP».
  - [PHP — PDO (PHP Data Objects)](https://www.php.net/manual/es/book.pdo.php):
    qué abstracción da PDO y cuál no da (cita traducida en la sección 2).
  - [Django — Object-relational mapper](https://docs.djangoproject.com/en/stable/topics/db/models/):
    el ORM de Python, enlazado desde la página oficial de Django.
  - [Hibernate ORM — User Guide](https://docs.jboss.org/hibernate/orm/6.6/userguide/html_single/Hibernate_User_Guide.html):
    el ORM de Java que implementa la especificación JPA que usa Spring Boot.
    Esta página aparece citada también en [EntityManager](entity-manager.md).
- Límites:
  - No se ha ejecutado ningún código de ejemplo en esta sesión: los fragmentos
    están escritos a partir de la documentación citada.
  - Los fragmentos de Doctrine usan atributos de PHP 8; la forma exacta depende
    de la versión.
  - La parte de Java se limita a situar Hibernate y JPA; el detalle está en
    [EntityManager](entity-manager.md) y en [DAO](dao.md).
  - Las páginas de Doctrine y del manual de PHP se comprobaron el 2026-12-01; el
    resto de enlaces se tomaron de la ficha original sin volver a abrirlos.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->