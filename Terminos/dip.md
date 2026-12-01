---
termino: DIP (Dependency Inversion Principle)
fecha_creacion: 2026-10-17
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [spring, spring-boot, java, solid, arquitectura, dip]
---

# DIP (Dependency Inversion Principle)

## 1. Definición breve

**DIP** significa *Dependency Inversion Principle* («principio de inversión de
dependencias») y es el quinto principio de **SOLID**, el conjunto de cinco reglas
para escribir código que se pueda cambiar sin romperse. Dice dos cosas:

1. El código de **alto nivel** (las reglas del negocio: pedidos, clientes,
   facturas) no debe depender del código de **bajo nivel** (los detalles técnicos:
   la base de datos, Hibernate, un servidor de correo).
2. Los dos deben depender de una **abstracción** (normalmente una interfaz) que
   declara **qué** se necesita, no **cómo** se hace.

El problema que resuelve: cuando la lógica del negocio conoce los detalles
técnicos, cambiar de base de datos o probar sin ella obliga a tocar la lógica.
Con el DIP, el detalle se vuelve intercambiable.

## 2. Explicación paso a paso

El ejemplo es la aplicación de pedidos del módulo: un servicio que guarda pedidos
y un repositorio que escribe en la base de datos.

1. **Sin DIP**, el servicio pide la clase concreta:
   `PedidoService(JpaPedidoRepository repo)`. La lógica del negocio queda atada a
   JPA para siempre.
2. **Defines la abstracción en el lado del negocio.** Crea la interfaz
   `PedidoRepository` con los métodos que el servicio necesita: `guardar` y
   `buscarPorId`. La interfaz vive cerca del dominio, no en el paquete del
   detalle.
3. **La implementación técnica obedece a esa interfaz.** `JpaPedidoRepository`
   implementa `PedidoRepository` y usa Hibernate por dentro, pero no aporta
   métodos nuevos al contrato que ve el servicio.
4. **El servicio declara solo la interfaz** en su constructor. Ya no sabe qué
   tecnología hay detrás.
5. **Spring conecta las piezas.** El contenedor inyecta en el servicio la
   implementación que esté registrada (véase [Bean (Spring Boot)](beans-spring.md)).
6. **Para cambiar de base de datos** escribes otra clase que implemente
   `PedidoRepository`: el servicio no cambia.
7. **Para probar sin base de datos** escribes `PedidoRepositoryFalso`, que guarda
   en un `Map`, y en el test se lo pasas al servicio a mano.
8. **Revisas el sentido de las flechas.** Si la interfaz tiene métodos como
   `executeSql` o `getConnection`, la abstracción ha bajado al nivel del detalle y
   el DIP no se cumple.

**Idea clave:**

> «Los módulos de alto nivel no deben depender de los módulos de bajo nivel.
> Ambos deben depender de abstracciones. Las abstracciones no deben depender de
> los detalles; los detalles deben depender de las abstracciones.»
> — Robert C. Martin, citado en [Baeldung — The Dependency Inversion Principle in Java](https://www.baeldung.com/java-dependency-inversion-principle)

La última frase es la que cambia el dibujo: el detalle (`JpaPedidoRepository`) es
quien se adapta a la abstracción, no al revés.

## 3. Para qué sirve y cuándo se utiliza

- Sirve para que la lógica de negocio **no dependa de la tecnología** que usa por
  debajo (base de datos, API externa, sistema de correos).
- Sirve para **cambiar o sustituir** una implementación sin reescribir el código
  que la usa.
- Sirve para **probar sin levantar la base de datos**: en un test se pasa un
  repositorio falso (un *mock* o *stub*).
- Sirve para **retrasar decisiones técnicas**: se puede empezar con una
  implementación en memoria y cambiarla después.
- Se usa en la frontera entre el negocio y los detalles: la capa de servicio y la
  capa de repositorio.
- Se usa en el proyecto de clase cuando el servicio declara la interfaz del
  repositorio en lugar de la clase concreta de JPA.

Comparación en la aplicación de pedidos:

| Aspecto | Sin DIP | Con DIP |
|---|---|---|
| Constructor del servicio | `PedidoService(JpaPedidoRepository repo)` | `PedidoService(PedidoRepository repo)` |
| Cambiar de base de datos | Se toca el servicio | Se escribe otra implementación |
| Test sin base de datos | Difícil: hay que levantar JPA | Fácil: se pasa `PedidoRepositoryFalso` |
| Quién depende de quién | El negocio depende del detalle | El detalle depende de la abstracción |

## 4. Ejemplo práctico relacionado con DAW

Contexto: un test de la aplicación de pedidos. Hay que comprobar que al crear un
pedido el servicio lo guarda una sola vez, sin tocar MySQL.

```java
// El servicio recibe cualquier cosa que implemente PedidoRepository
PedidoRepository falso = new PedidoRepositoryFalso();   // guarda en un Map
PedidoService servicio = new PedidoService(falso);

Pedido creado = servicio.nuevoPedido(1L);

// el servicio ha funcionado sin base de datos
assert falso.buscarPorId(1L).equals(creado);
```

Si el servicio pidiera `JpaPedidoRepository`, este test necesitaría una base de
datos arrancada. Con el DIP, el test usa el doble y comprueba la regla del
negocio.

**Este ejemplo no se ha ejecutado**: no se ha compilado ni arrancado en esta
sesión. Es la forma habitual de escribir la prueba con JUnit, pero el resultado
no está verificado.

## 5. Código pequeño comentado

```java
// (1) La abstracción: la declara quien la necesita, cerca del negocio
public interface PedidoRepository {
    void guardar(Pedido pedido);
    Pedido buscarPorId(Long id);
}

// (2) El detalle: implementación con JPA (nivel bajo)
@Repository
public class JpaPedidoRepository implements PedidoRepository {
    // usa EntityManager, Hibernate, la entidad...
}

// (3) Otra implementación para tests: sin base de datos, en memoria
public class PedidoRepositoryFalso implements PedidoRepository {
    private final Map<Long, Pedido> datos = new HashMap<>();
    public void guardar(Pedido p) { datos.put(p.getId(), p); }
    public Pedido buscarPorId(Long id) { return datos.get(id); }
}

// (4) El servicio solo conoce la abstracción
public PedidoService(PedidoRepository repo) { this.repo = repo; }

// Error típico: pedir la clase concreta rompe el principio
// private final JpaPedidoRepository repo;   <-- NO hagas esto
```

1. La interfaz tiene los métodos que el negocio necesita, con sus tipos del
   dominio. Si tuviera que cambiar por culpa de un detalle técnico, estaría mal
   colocada.
2. La implementación conoce JPA, pero el resto de la aplicación no.
3. La implementación falsa permite probar el servicio en milisegundos.
4. Con esta firma, cambiar de implementación es escribir una clase nueva: el
   servicio no se toca.

## 6. Diagrama (Mermaid)

```mermaid
flowchart LR
  subgraph Sin["Sin DIP: el negocio depende del detalle"]
    S1["PedidoService<br/>(lógica)"] -->|"new y usa"| D1["JpaPedidoRepository<br/>(detalle: JPA)"]
  end
  subgraph Con["Con DIP: los dos dependen de la abstracción"]
    S2["PedidoService<br/>(lógica)"] -->|"usa"| A["PedidoRepository<br/>(interfaz)"]
    D2["JpaPedidoRepository"] -->|"implementa"| A
    D3["PedidoRepositoryFalso<br/>(test)"] -->|"implementa"| A
  end
```

```mermaid
sequenceDiagram
  participant T as Test
  participant S as PedidoService
  participant I as PedidoRepository (interfaz)
  participant F as PedidoRepositoryFalso
  T->>S: new PedidoService(falso)
  T->>S: nuevoPedido(1)
  S->>I: guardar(pedido)
  Note over I: no sabe que es el doble
  I->>F: guardar(pedido) en memoria
  S-->>T: pedido creado
```

> Las flechas muestran a quién depende cada pieza. Arriba, la lógica está atada a
> la tecnología. Abajo, la dependencia está **invertida**: el detalle obedece a la
> abstracción.
>
> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **DIP ≠ inyección de dependencias (DI)**: la DI es el *mecanismo* por el que
  Spring pasa el objeto al constructor; el DIP es el *criterio de diseño* que
  decides dónde poner la interfaz. Se puede usar DI sin DIP (inyectando una clase
  concreta) y cumplir el DIP sin Spring, pasando la implementación a mano.
- **DIP ≠ IoC (inversión de control)**: IoC es *quién lleva el control* (el
  contenedor crea los objetos). DIP es *hacia qué depende tu código* (una
  abstracción).
- **DIP ≠ «poner una interfaz»**: la interfaz debe pertenecer al lado que la
  necesita y estar cerca de su dominio. Si la interfaz vive en el paquete del
  repositorio, la abstracción sigue dependiendo del detalle.
- **DIP ≠ SRP**: la SRP (*Single Responsibility Principle*) dice que una clase
  tenga un único motivo para cambiar; el DIP habla de la dirección de las
  dependencias. Son principios distintos de SOLID.
- **DIP ≠ abstraer todo**: el principio se aplica donde hay un cambio probable o
  una frontera técnica, no en cada clase del proyecto.

## 8. Errores frecuentes

- **Crear la interfaz «por si acaso»**, sin ninguna segunda implementación
  posible: queda una capa vacía que no aporta nada.
- **Colocar la interfaz junto a la implementación** (por ejemplo, dentro del
  paquete `repository`): entonces la abstracción ya depende del detalle.
- **Inyectar la clase concreta** en el constructor:
  `PedidoService(JpaPedidoRepository)`. Funciona, pero ata el negocio a JPA y
  rompe el DIP.
- **Abstracción demasiado amplia**: pedir `Connection` o `EntityManager` en vez de
  `PedidoRepository` baja el nivel del detalle hasta el dominio y hace la interfaz
  inútil.
- **Confundir DIP con «poner interfaces por todos lados»**: el principio se
  aplica donde hay un cambio probable o una frontera técnica, no en cada clase.
- **Dejar la interfaz definida por el detalle**: si cada método de la interfaz
  copia una firma de Hibernate, la abstracción describe la tecnología, no el
  negocio.

## 9. Tres preguntas de repaso

1. ¿Qué dos reglas escribe el DIP sobre módulos de alto y bajo nivel?
2. ¿Basta con crear una interfaz e inyectarla para estar cumpliendo el DIP?
3. ¿Por qué el DIP ayuda a hacer tests?

### Respuestas

1. Que los módulos de alto nivel no dependan de los de bajo nivel, y que ambos
   dependan de abstracciones; y que las abstracciones no dependan de los detalles,
   sino al revés.
2. No. La interfaz debe pertenecer al lado que la necesita (el dominio, cerca de
   la lógica de negocio) y tener un nivel de abstracción cercano a ese dominio.
   Si la interfaz vive en el paquete del detalle o solo copia su firma, la
   dependencia sigue yendo hacia el detalle.
3. Porque el servicio se puede probar con una implementación falsa (mock o stub)
   que devuelve lo que se quiera, sin levantar la base de datos ni el contenedor
   de Spring.

## 10. Términos relacionados

- [Bean (Spring Boot)](beans-spring.md) — el contenedor IoC que crea los beans e
  inyecta las dependencias que declara el servicio.
- [ORM](orm.md) — la capa de detalle que el repositorio esconde detrás de la
  interfaz.
- [EntityManager](entity-manager.md) — el detalle técnico más concreto que la
  abstracción mantiene fuera del servicio.
- [DAO (Data Access Object)](dao.md) — el patrón que organiza el acceso a datos y
  que el DIP protege con una interfaz.
- [DTO (Data Transfer Object)](dtos.md) — otra abstracción (de transporte) usada
  en la capa de servicio.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: SOLID completo, inyección de
dependencias, contenedor IoC y mocks.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas:
  - [Baeldung — The Dependency Inversion Principle in Java](https://www.baeldung.com/java-dependency-inversion-principle):
    que el DIP es el quinto principio de SOLID, que no es lo mismo que DI ni que
    IoC, y las dos formas de colocar la abstracción (junto al componente de alto
    nivel o en una capa aparte). Contiene la cita de Robert C. Martin traducida
    en la sección 2.
  - Definición original de Robert C. Martin en su libro *Agile Software
    Development: Principles, Patterns, and Practices*.
  - [Spring Framework — Dependency Injection](https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html):
    qué es la inyección de dependencias, sus dos variantes (constructor y setter)
    y que se apoya en las interfaces para poder probar con dobles.
- Límites:
  - No se ha creado ni ejecutado ningún proyecto de Spring Boot en esta sesión:
    el código de las secciones 4 y 5 es un ejemplo de cómo se escribe, sin
    comprobar que compile.
  - La frase de Robert C. Martin es una cita literal en inglés de la fuente
    citada, traducida al principio.
  - El término «alto nivel / bajo nivel» es una simplificación: en un proyecto
    real la frontera exacta depende del diseño.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->