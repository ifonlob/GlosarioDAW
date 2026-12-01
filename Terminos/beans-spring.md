---
termino: Bean (Spring Boot)
fecha_creacion: 2026-10-13
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [spring, spring-boot, java, ioc, inyeccion-dependencias, contenedor-ioc]
---

# Bean (Spring Boot)

## 1. Definición breve

Un **bean** es un objeto de Java que el contenedor de Spring **crea, configura y
gestiona** por ti, en lugar de que lo construyas tú con `new`. Si una clase está
registrada en el contenedor (por una anotación como `@Service` o por un método
`@Bean`), los objetos que Spring fabrica a partir de ella son beans.

El problema que resuelve: en una aplicación real hay muchos objetos que dependen
unos de otros. Construirlos a mano significa decidir el orden, pasar los
parámetros correctos y acordarte de cada uno. El contenedor lo hace al arrancar,
y te entrega los objetos ya conectados cuando los pides.

Nota sobre el nombre: la palabra viene de los **JavaBean**, una convención
antigua de Java (getters, setters, constructor vacío). En Spring el significado
cambió: hoy un bean es cualquier objeto gestionado por el contenedor, tenga o no
getters. El parecido en el nombre es histórico, no técnico.

## 2. Explicación paso a paso

1. **Spring Boot arranca.** La clase con `@SpringBootApplication` se ejecuta y se
   pone en marcha la autoconfiguración y el escaneo de componentes. A partir de
   aquí, el contenedor (el *ApplicationContext*) empieza a trabajar.
2. **El contenedor escanea el classpath.** Busca clases candidatas en el paquete
   de la clase principal y sus subpaquetes. Una clase es candidata si lleva una
   anotación del tipo `@Component`, `@Service`, `@Repository`, `@Controller`,
   `@RestController` o `@Configuration`.
3. **Lee cada clase y guarda una bean definition.** La bean definition es la
   «receta»: la clase, su ámbito (scope), cómo se construye, qué valores recibe y
   a qué interfaces responde.
4. **Instancia los objetos.** Spring hace el equivalente a `new` usando la receta.
   Por defecto crea una sola instancia por bean (ámbito *singleton*) y la guarda.
5. **Resuelve las dependencias.** Si el bean necesita otro objeto, el contenedor
   busca el bean que lo satisface (por tipo) y se lo inyecta, normalmente por
   constructor. Este paso se repite hasta que no queda ninguna dependencia suelta.
6. **Ejecuta la inicialización.** Se llaman los métodos anotados con
   `@PostConstruct`, si los hay.
7. **El bean queda listo.** Desde ese momento, cualquier parte de la aplicación
   que lo pida recibe esa misma instancia; nadie vuelve a escribirlo con `new`.
8. **Al cerrar la aplicación**, el contenedor avisa a los beans con
   `@PreDestroy` para que liberen recursos (conexiones, ficheros abiertos).

**Idea clave:**

> «In Spring, the objects that form the backbone of your application and that
> are managed by the Spring IoC container are called beans. A bean is an object
> that is instantiated, assembled, and managed by a Spring IoC container.»
> («En Spring, los objetos que forman la columna vertebral de tu aplicación y
> que son gestionados por el contenedor IoC de Spring se llaman beans. Un bean
> es un objeto que es instanciado, ensamblado y gestionado por un contenedor IoC
> de Spring.»)
> — [Spring Framework — Introduction to the Spring IoC Container and Beans](https://docs.spring.io/spring-framework/reference/core/beans/introduction.html)

La frase contiene la definición completa. Lo importante es «managed» (gestionado):
quien controla la vida del objeto es el contenedor, no tu código.

## 3. Para qué sirve y cuándo se utiliza

- Sirve para **no escribir `new` ni ordenar la construcción** de los objetos de
  la aplicación.
- Sirve para **cambiar una implementación sin tocar el código que la usa**: si
  el servicio pide una interfaz, mañana se le puede dar otra clase que la
  implemente (la idea que desarrolla el [DIP](dip.md)).
- Sirve para **añadir comportamiento sin modificar la clase**: el contenedor
  entrega a menudo un envoltorio (proxy) alrededor del bean, y eso es lo que hace
  funcionar anotaciones como `@Transactional` sin que la clase sepa nada de
  transacciones.
- Sirve para **probar**: se puede sustituir un bean real por otro de prueba.
- Se usa en **servicios, repositorios y controladores** de una aplicación Spring
  Boot, es decir, en casi toda la aplicación menos en las clases de datos
  simples (DTO, entidades).

Las anotaciones más habituales para declarar beans:

| Anotación | Se pone en | Para qué se usa |
|---|---|---|
| `@Component` | Clase | Genérica: marca la clase como bean de Spring. |
| `@Service` | Clase | Bean de lógica de negocio. Es un `@Component` con semántica. |
| `@Repository` | Clase | Bean de acceso a datos; Spring traduce además excepciones de base de datos. |
| `@Controller` | Clase | Bean web que devuelve vistas HTML. |
| `@RestController` | Clase | Bean web que devuelve datos (JSON); es `@Controller` + `@ResponseBody`. |
| `@Configuration` | Clase | Clase que contiene métodos `@Bean` para crear objetos a mano. |
| `@Bean` | Método | Registra como bean el objeto que devuelve ese método. |

## 4. Ejemplo práctico relacionado con DAW

Contexto: la aplicación de pedidos del módulo. Un cliente pide el pedido 7 y la
aplicación responde con sus datos en JSON.

Recorrido:

```text
1. GET /api/pedidos/7 llega al Tomcat embebido.
2. El controlador (PedidoController, un bean) recibe la petición.
3. Llama a PedidoService.buscar(7), otro bean que ya tiene dentro.
4. El servicio llama a PedidoRepository.findById(7), otro bean más.
5. El repositorio consulta la base de datos y devuelve la entidad Pedido.
6. El controlador devuelve el pedido: 200 OK con el JSON.
```

Ninguna de esas cuatro piezas se ha creado con `new` en el código: el contenedor
las fabricó al arrancar y las conectó entre sí.

Resultado esperado de la respuesta:

```json
{
  "id": 7,
  "cliente": "Ana Ruiz",
  "total": 120.50,
  "estado": "ENVIADO"
}
```

**Estos recorridos no se han ejecutado**: no se ha arrancado ninguna aplicación
en esta sesión. El flujo descrito es el que corresponde a una aplicación Spring
Boot estándar con Spring MVC y Spring Data JPA, pero no está comprobado con el
proyecto concreto de clase.

## 5. Código pequeño comentado

```java
@Service                                    // (1) esta clase es un bean de negocio
public class PedidoService {

    private final PedidoRepository repo;    // (2) dependencia: la pido, no la creo

    public PedidoService(PedidoRepository repo) {  // (3) Spring la inyecta aquí
        this.repo = repo;                   // (4) ya conectada y funcionando
    }

    public Pedido buscar(Long id) {
        return repo.findById(id)            // (5) el bean repositorio hace el trabajo
                   .orElseThrow(() -> new PedidoNoEncontrada(id));
    }
}
```

Comentarios:

1. `@Service` registra la clase en el contenedor; en el arranque Spring fabrica
   el objeto.
2. El campo es `final`: es la forma habitual de dejar claro que el objeto no
   cambia y que lo entrega el contenedor.
3. La inyección por constructor es la recomendada: hace visible qué necesita el
   bean y permite crear el objeto a mano en un test.
4. Sin `@Autowired` hace falta esta anotación cuando hay un único constructor.
5. El bean solo usa la interfaz `PedidoRepository`; no sabe qué implementación
   le ha tocado.

## 6. Diagrama (Mermaid)

```mermaid
flowchart TD
  A["Arranca la aplicación<br/>(@SpringBootApplication)"] --> B["El contenedor escanea<br/>el classpath"]
  B --> C{"¿La clase tiene anotación?<br/>@Component @Service @Repository<br/>@Controller @Configuration"}
  C -->|No| Z["Clase normal:<br/>la creas tú con new"]
  C -->|Sí| D["Se guarda la bean definition:<br/>la receta del objeto"]
  D --> E["Spring instancia el bean<br/>(una vez: ámbito singleton)"]
  E --> F["Busca qué más necesita<br/>ese bean"]
  F --> G["Inyecta las dependencias<br/>por constructor o setter"]
  G --> H["@PostConstruct<br/>inicialización"]
  H --> I["Bean listo dentro<br/>del contenedor IoC"]
  I --> J["Cuando lo pides,<br/>recibes esa instancia"]
```

```mermaid
sequenceDiagram
  participant C as Cliente
  participant PC as PedidoController
  participant PS as PedidoService
  participant PR as PedidoRepository
  participant DB as Base de datos
  C->>PC: GET /api/pedidos/7
  Note over PC,PS: los tres son beans ya creados al arrancar
  PC->>PS: buscar(7)
  PS->>PR: findById(7)
  PR->>DB: SELECT ...
  DB-->>PR: fila del pedido
  PR-->>PS: entidad Pedido
  PS-->>PC: Pedido
  PC-->>C: 200 OK + JSON
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **Bean de Spring ≠ JavaBean**: un JavaBean es una convención antigua de Java
  (getters, setters, constructor sin argumentos y `Serializable`). Un bean de
  Spring es cualquier objeto que crea y gestiona el contenedor, con o sin
  getters.
- **Bean ≠ contenedor IoC**: el contenedor (`ApplicationContext`) es quien crea,
  guarda y busca los beans; el bean es cada uno de los objetos que contiene. El
  bean es el contenido; el contenedor es la estantería.
- **Bean ≠ dependencia**: la dependencia es lo que un bean necesita (por ejemplo
  el repositorio); el bean es quien la recibe ya construida.
- **Bean ≠ DIP**: el concepto de bean describe *quién gestiona el objeto*
  (Spring); el DIP describe *de qué tipo* conviene pedir las dependencias
  (abstracciones, no clases concretas). Se explica en [DIP](dip.md).
- **`@Component` ≠ `@Bean`**: `@Component` marca una clase tuya para que Spring
  la registre; `@Bean` es un método dentro de una clase `@Configuration` que
  devuelve un objeto ya construido por ti, útil cuando la clase no es tuya (por
  ejemplo, una librería).

## 8. Errores frecuentes

- **Hacer `new` de una dependencia dentro de un bean**: el objeto creado a mano
  queda fuera del contenedor, sin inyección, sin proxies y sin comportamiento
  transaccional. Pasa al construirlo en el constructor.
- **Dejar la clase fuera del paquete escaneado**: el contenedor solo busca desde
  el paquete de la clase principal hacia abajo. Una clase en un paquete hermano
  no se registra y la aplicación falla al no encontrar el bean.
- **Inyectar la clase concreta en vez de la interfaz**: el código queda atado a
  una implementación y cuesta cambiarlo o probarlo. Pide la interfaz.
- **Guardar estado en un bean singleton**: el bean se comparte entre peticiones
  y usuarios. Un campo que cambia en cada petición produce datos cruzados. Usa
  objetos locales o declara el ámbito (`@RequestScope`, `@SessionScope`).
- **Esperar un bean nuevo en cada petición**: con el ámbito por defecto
  (singleton) siempre recibes la misma instancia. No es un error en sí, pero
  sorprende cuando se guarda información de la petición.
- **Usar inyección por campo (`@Autowired` sobre el atributo)**: funciona, pero
  esconde las dependencias de quien lee la clase y complica crear el objeto en un
  test sin Spring. Prefiere el constructor.

## 9. Tres preguntas de repaso

1. ¿Qué tiene que ocurrir para que los objetos de una clase sean beans de Spring?
2. ¿Qué diferencia hay entre un bean de Spring y el contenedor IoC?
3. ¿Por qué se recomienda inyectar las dependencias por constructor?

### Respuestas

1. La clase tiene que estar dentro del paquete que escanea el contenedor y llevar
   una anotación que la registre (`@Component`, `@Service`, `@Repository`,
   `@Controller`, `@RestController`, `@Configuration`), o estar declarada en un
   método `@Bean`. Si no, es una clase normal que se construye con `new`.
2. El contenedor IoC (`ApplicationContext`) es el componente que crea, guarda,
   busca y destruye los beans. El bean es cada objeto individual que él gestiona.
   Sin contenedor no hay beans; el contenedor no existiría sin objetos que
   gestionar.
3. Porque las dependencias quedan a la vista en el constructor, los campos pueden
   ser `final`, el bean no se puede crear a medias y en un test se puede
   instanciar la clase pasándole dobles a mano, sin necesidad de levantar el
   contenedor de Spring.

## 10. Términos relacionados

- [DIP (Dependency Inversion Principle)](dip.md) — el criterio para decidir de
  qué tipo pedir las dependencias que Spring inyecta en los beans.
- [ORM](orm.md) — la capa que usan los repositorios, que suelen ser beans, para
  hablar con la base de datos.
- [DAO (Data Access Object)](dao.md) — un patrón de organización del acceso a
  datos; sus implementaciones se registran como beans.
- [EntityManager](entity-manager.md) — pieza de JPA que Spring Boot inyecta y
  gestiona como parte de la infraestructura.
- [Anotaciones de Spring Boot para una API REST](anotaciones-api-rest-spring.md)
  — las anotaciones que convierten una clase en controlador y en bean web.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: contenedor IoC, inyección de
dependencias, `@Autowired` y ámbitos o scopes de un bean.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (documentación oficial):
  - [Spring Framework — Introduction to the Spring IoC Container and Beans](https://docs.spring.io/spring-framework/reference/core/beans/introduction.html):
    definición de bean, bean definition y contenedor IoC (cita traducida en la
    sección 2).
  - [Spring Framework — Container Overview](https://docs.spring.io/spring-framework/reference/core/beans/basics.html):
    cómo se instancian los beans y cómo se inyectan sus dependencias.
  - [Spring Framework — Bean Scopes](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html):
    el ámbito singleton por defecto y los ámbitos web.
  - [Spring Framework — Using the `@Bean` Annotation](https://docs.spring.io/spring-framework/reference/core/beans/java/bean-annotation.html):
    el método `@Bean` como alternativa a las anotaciones de clase.
  - [Spring Boot — Using the @SpringBootApplication Annotation](https://docs.spring.io/spring-boot/reference/using/using-the-springbootapplication-annotation.html):
    la anotación que activa la autoconfiguración y el escaneo de componentes.
- Límites:
  - Las páginas de Spring consultadas el 2026-12-01 corresponden a Spring
    Framework 7.1.0 y Spring Boot 4.2.0. Las anotaciones explicadas existen
    también en versiones 3.x del proyecto de clase, pero no se ha comprobado el
    proyecto concreto.
  - **No se ha creado ni ejecutado ningún proyecto** en esta sesión: el código de
    las secciones 4 y 5 es un ejemplo de cómo se escribe, sin comprobar que
    compile ni que la aplicación arranque.
  - La lista de anotaciones no es exhaustiva: hay más formas de declarar beans.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->