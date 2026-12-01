---
termino: TDD (Spring Boot)
fecha_creacion: 2026-11-24
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [tdd, pruebas, spring-boot, java, junit, mockmvc, red-green-refactor]
---

# TDD (Spring Boot)

## 1. Definición breve

**TDD** son las siglas de *Test Driven Development* (desarrollo guiado por
pruebas). Es un procedimiento en el que **escribes primero una prueba que falla**,
luego el código mínimo para que pase, y por último limpias el código sin romper
la prueba. Resuelve un problema de foco: en lugar de escribir mucho código y
después comprobarlo, cada paso se guía por una prueba concreta que dice qué se
espera.

El nombre lo dice todo: las pruebas guían (*drive*) el desarrollo, no lo revisan
después. En Spring Boot se escribe con **JUnit 5** y, para probar controladores
web, con **MockMvc**.

## 2. Explicación paso a paso

1. **Elige un comportamiento pequeño**, no una función entera: «una tarea nueva
   se guarda con el título que me han dado», no «el gestor de tareas completo».
2. **Red.** Escribe la prueba de ese comportamiento. Todavía no existe el código
   que la hace pasar, así que falla. Ejecutarla y verla fallar confirma que la
   prueba detecta la ausencia del comportamiento y que no pasa por error.
3. **Green.** Escribe el código mínimo para que la prueba pase: una clase, un
   método, un controlador. No más. Si te imaginas una funcionalidad que la prueba
   no pide, apúntala y no la escribas todavía.
4. Ejecuta la prueba de nuevo. Debe pasar. Este es el momento de comprobar
   también que el resto de pruebas siguen pasando.
5. **Refactor.** Mejora lo que has escrito: nombres, duplicación, estructura. Las
   pruebas verdes son la red que te permite tocar sin miedo; si una se rompe,
   deshaces el cambio.
6. Confirma que la prueba que guiaba el paso sigue verde y que no has cambiado el
   comportamiento que describe.
7. **Repite.** Elige el siguiente comportamiento pequeño y vuelta al paso 2. El
   ciclo es Red → Green → Refactor, y se recorre tantas veces como
   comportamientos tenga la función.
8. Cuando terminas, las pruebas no son documentación de última hora: son la
   especificación que has ido escribiendo, y la red de seguridad para el siguiente
   cambio.

**Idea clave:** la documentación de Spring respalda la práctica de forma directa:
*«The Spring team advocates test-driven development (TDD)»*
([Spring Framework — Testing](https://docs.spring.io/spring-framework/reference/testing.html)).
Martin Fowler describe la esencia en una frase: TDD es *«a practice that
instructs us to never write new code unless it fixes a test that we've written
just before»* ([martinfowler.com](https://martinfowler.com/articles/continuousIntegration.html)).

## 3. Para qué sirve y cuándo se utiliza

Sirve para:

- **Definir el comportamiento antes de programarlo**: la prueba es la
  especificación, escrita en código que se ejecuta.
- **Tener una red de seguridad**: cuando cambias el código, las pruebas te avisan
  si algo se rompe. Esto es lo que hace posible refactorizar sin miedo.
- **Avanzar en pasos pequeños**: cada ciclo termina con algo que funciona y está
  comprobado, no con una semana de código sin probar.
- **Descubrir el diseño**: escribir la prueba primero obliga a decidir cómo se
  usará el código desde fuera, antes de decidir cómo se guarda por dentro.

Se usa cuando:

- Añades una funcionalidad nueva: un endpoint, un servicio, una consulta al
  repositorio.
- Corriges un error: primero una prueba que reproduce el fallo, luego el arreglo.
- Trabajas con Spring Boot, donde `spring-boot-starter-test` trae JUnit 5,
  AssertJ y el soporte de pruebas ya configurado.

No sirve para:

- Justificar al final que el código funciona. Escribir las pruebas después es
  útil, pero no es TDD: la prueba ya no ha guiado ninguna decisión.
- Alcanzar una métrica de cobertura. La cobertura es un efecto, no el objetivo.
- Sustituir la revisión con el cliente: una prueba verde no garantiza que lo que
  has construido sea lo que se pedía.

Las tres fases del ciclo, comparadas:

| Fase | Qué se hace | Señal de que va bien |
| --- | --- | --- |
| Red | Escribir la prueba del comportamiento que falta | La prueba falla por el motivo esperado |
| Green | Escribir el código mínimo para que pase | La prueba pasa, y las demás también |
| Refactor | Limpiar sin cambiar el comportamiento | Sigue todo en verde |

## 4. Ejemplo práctico relacionado con DAW

Contexto: una app web de tareas con Spring Boot. El primer comportamiento que se
quiere es que crear una tarea con título devuelva el estado `201 Created` y la
tarea con su título.

```text
1. Red: se escribe la prueba (ver sección 5) y se ejecuta.
   Resultado: falla, porque /api/tareas todavía no existe.
2. Green: se crea TareaController con @PostMapping("/api/tareas") y un servicio
   que guarde la tarea. Se ejecuta la prueba: pasa.
3. Refactor: se extrae la validación del título a un método separado, para que el
   controlador no acumule responsabilidades.
   Resultado: las pruebas siguen pasando.
```

Resultado esperado con MockMvc, si el proyecto se ejecutara: una petición `POST`
a `/api/tareas` con cuerpo `{"titulo":"Comprar pan"}` devuelve el estado 201 y un
JSON que contiene `"titulo":"Comprar pan"`.

**No se ha creado ni ejecutado ningún proyecto** de Spring Boot en esta
reescritura: el código es un ejemplo de cómo se escribe, no un proyecto
comprobado. Las versiones concretas de Spring Boot, JUnit y de sus anotaciones no
se han verificado.

## 5. Código pequeño comentado

La prueba que guía el primer comportamiento, con MockMvc:

```java
@SpringBootTest
@AutoConfigureMockMvc
class TareaControllerTest {

    @Autowired
    private MockMvc mvc;                      // (1) cliente HTTP simulado

    @Test
    void crearTareaDevuelve201YElTitulo() throws Exception {
        // (2) esta prueba se escribe antes de que exista el endpoint
        mvc.perform(post("/api/tareas")                   // petición POST
                .contentType(MediaType.APPLICATION_JSON)  // cuerpo en JSON
                .content("{\"titulo\":\"Comprar pan\"}")) // datos de la tarea
            .andExpect(status().isCreated())              // (3) espera 201
            .andExpect(jsonPath("$.titulo")               // lee el campo titulo
                .value("Comprar pan"));                   // del JSON devuelto
    }
}
```

1. `MockMvc` atiende la petición con el flujo completo de Spring MVC, pero con
   objetos de petición y respuesta simulados en memoria: *«performs full Spring
   MVC request handling but via mock request and response objects instead of a
   running server»* (Spring Framework, [MockMvc](https://docs.spring.io/spring-framework/reference/testing/mockmvc.html)).
2. En TDD esta prueba existía antes del controlador: por eso el primer paso es
   rojo.
3. `jsonPath` comprueba el cuerpo de la respuesta, no solo el código de estado.

`@SpringBootTest` no arranca un servidor por defecto: usa un entorno simulado, y
con `@AutoConfigureMockMvc` MockMvc queda listo para inyectarse. Si se quisiera un
servidor real, habría que cambiar el entorno con `webEnvironment` (por ejemplo
`RANDOM_PORT`).

## 6. Diagrama (Mermaid)

El ciclo Red → Green → Refactor:

```mermaid
flowchart LR
  A["Red: prueba que falla"] --> B["Green: código mínimo que pasa"]
  B --> C["Refactor: limpiar el código"]
  C -->|"siguen verdes"| D["Siguiente comportamiento"]
  D --> A
  C -->|"se rompe una prueba"| E["Deshacer el cambio"]
  E --> C
```

Quién habla con quién en un ciclo:

```mermaid
sequenceDiagram
  participant D as Desarrollador
  participant T as Prueba (JUnit 5)
  participant C as Código Spring Boot
  D->>T: escribe la prueba del comportamiento que falta
  T-->>D: falla (rojo) con el motivo esperado
  D->>C: escribe el código mínimo
  T->>C: ejecuta las pruebas
  C-->>T: pasa (verde)
  D->>C: refactor: renombrar, extraer, quitar duplicados
  T->>C: vuelve a ejecutar las pruebas
  C-->>T: siguen pasando
  D->>T: siguiente comportamiento
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian, en
> GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **TDD ≠ escribir las pruebas al final**: en TDD la prueba se escribe antes del
  código de producción y guía su diseño. Escribir pruebas después es una buena
  práctica distinta, y no produce el mismo efecto en el diseño.
- **TDD ≠ solo pruebas unitarias**: el ciclo vale para cualquier nivel. En Spring
  Boot se aplica con pruebas de integración mediante MockMvc, con
  `@DataJpaTest` para la capa de repositorio o con `@SpringBootTest`.
- **TDD ≠ cobertura del 100 %**: el objetivo es guiar el diseño y tener red de
  seguridad. Perseguir una métrica lleva a escribir pruebas que no comprueban
  nada con tal de subir el porcentaje.
- **MockMvc ≠ servidor real**: MockMvc ejecuta el flujo de Spring MVC con objetos
  simulados y no arranca el servidor embebido ni abre un puerto. Una prueba
  end-to-end con servidor real es otra cosa, útil pero más lenta.
- **TDD ≠ [Refactorización](refactorizacion.md) completa**: la fase Refactor del
  ciclo son limpiezas pequeñas con las pruebas en verde. La refactorización como
  disciplina cubre también cambios mayores, con el mismo principio de no alterar
  el comportamiento.

## 8. Errores frecuentes

- **Escribir todo el código antes de la primera prueba**: qué pasa, que la prueba
  llega tarde y se limita a confirmar lo que ya has decidido. Empieza por una
  prueba pequeña que falle, aunque escribir código sin prueba resulte más
  rápido al principio.
- **Hacer la prueba demasiado grande**: si una prueba cubre media función, cuando
  falla no sabes qué la ha roto. Prueba un comportamiento pequeño cada vez.
- **Dejar pruebas rojas «para después»**: en rojo no se avanza; una suite con
  fallos pierde su valor de red de seguridad. El rojo se arregla o se deshace el
  cambio que lo causó.
- **Refactorizar con pruebas en rojo**: si el punto de partida ya falla, cualquier
  cosa que toques empeora la situación sin que se note. Refactoriza solo con todo
  en verde.
- **Probar la implementación en vez del comportamiento**: una prueba que
  comprueba qué método interno se ha llamado se rompe con cualquier limpieza.
  Comprueba qué hace el endpoint, no cómo está montado por dentro.
- **Fixture enorme «por si acaso»**: pasa que la prueba prepara medio contexto
  que no necesita y tarda segundos en arrancar. Prepara solo lo que el
  comportamiento describe.

## 9. Tres preguntas de repaso

1. ¿En qué orden se hacen los tres pasos del ciclo TDD y qué se comprueba en cada
   uno?
2. ¿Qué significa que una prueba esté en rojo y por qué es un paso necesario y no
   un fallo del proceso?
3. ¿Qué herramienta de Spring Boot se usa para probar endpoints web como
   peticiones HTTP y qué servidor utiliza?

### Respuestas

1. Primero **Red**: se escribe la prueba del comportamiento que falta y se
   comprueba que falla por el motivo esperado. Después **Green**: se escribe el
   código mínimo para que pase y se comprueba que pasa. Por último
   **Refactor**: se limpia el código manteniendo el comportamiento y se comprueba
   que las pruebas siguen verdes.
2. Rojo significa que la prueba falla. Es necesario porque confirma que la prueba
   detecta de verdad la ausencia del comportamiento; sin verla fallar primero, una
   prueba que pasa puede estar pasando por una razón equivocada, como un error
   que se traga el fallo.
3. **MockMvc**, con `@AutoConfigureMockMvc` sobre una prueba `@SpringBootTest`.
   Realiza el flujo completo de Spring MVC con objetos de petición y respuesta
   simulados en memoria, así que no arranca el servidor embebido ni escucha en
   ningún puerto.

## 10. Términos relacionados

- [Refactorización](refactorizacion.md) — la fase Refactor del ciclo aplica el
  mismo principio: cambiar la estructura sin cambiar el comportamiento.
- [Bean (Spring Boot)](beans-spring.md) — los controladores y servicios que se
  prueban son beans gestionados por el contenedor de Spring.
- [GlobalExceptionHandler en Spring Boot](globalexceptionhandler.md) — se prueba
  que los errores se traduzcan a JSON y a códigos HTTP correctos.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: JUnit 5, MockMvc en detalle, `@DataJpaTest`,
AssertJ y cobertura de pruebas.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (comprobadas el 2026-12-01):
  - [Spring Boot — Testing](https://docs.spring.io/spring-boot/reference/testing/index.html):
    `spring-boot-starter-test`, los módulos de prueba y qué librerías incluye el
    starter.
  - [Spring Boot — Testing Spring Boot Applications](https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html):
    `@SpringBootTest` no arranca servidor por defecto y los entornos (`MOCK`,
    `RANDOM_PORT`, `DEFINED_PORT`, `NONE`).
  - [Spring Framework — Testing](https://docs.spring.io/spring-framework/reference/testing.html):
    *«The Spring team advocates test-driven development (TDD)»*.
  - [Spring Framework — MockMvc](https://docs.spring.io/spring-framework/reference/testing/mockmvc.html):
    el procesamiento completo de Spring MVC con objetos simulados en lugar de un
    servidor en marcha.
  - [Martin Fowler — Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html):
    la descripción de TDD como no escribir código nuevo sin una prueba recién
    escrita.
- Límites:
  - **No se ha creado ni ejecutado ningún proyecto** de Spring Boot en esta
    sesión: el código de las secciones 4 y 5 es un ejemplo de cómo se escribe,
    sin comprobar que compile ni que las aserciones pasen.
  - Las versiones de Spring Boot y del resto de dependencias no se han
    comprobado; las anotaciones y las APIs de prueba han cambiado entre versiones
    mayores (la documentación consultada corresponde a las versiones estables
    publicadas al redactar esta ficha).
  - La distinción entre los niveles de prueba (unitaria, integración, end-to-end)
    es una síntesis didáctica; la casuística completa depende de cada proyecto.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->