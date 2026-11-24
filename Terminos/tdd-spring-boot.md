---
termino: TDD (Spring Boot)
fecha_creacion: 2026-11-24
fecha_actualizacion: 2026-11-24
estado: revisado
etiquetas: [tdd, pruebas, spring-boot, java, junit, mockmvc]
---

# TDD (Spring Boot)

## 1. Definición breve

**TDD** son las siglas de *Test Driven Development* (desarrollo guiado por
pruebas). Es un procedimiento donde **escribes primero una prueba que falla**,
luego escribes el código mínimo para que pase, y por último limpias el código
sin romper la prueba.

En Spring Boot se escribe con **JUnit 5** y, para probar controladores web,
con **MockMvc**.

## 2. Explicación paso a paso

1. **Red.** Escribes una prueba para un comportamiento que aún no existe.
   Ejecutas la prueba y debe fallar (rojo). Así compruebas que la prueba
   realmente detecta la ausencia del comportamiento.
2. **Green.** Escribes el código mínimo (una clase, un método, un controlador)
   para hacer que la prueba pase. Ejecutas de nuevo y debe pasar (verde).
3. **Refactor.** Mejoras el código (nombres, duplicación, estructura) manteniendo
   las pruebas verdes. Si una prueba se rompe, deshaces el cambio.
4. **Repite.** Eliges el siguiente comportamiento pequeño y vuelves al paso 1.

La idea clave: **nunca escribes código de producción sin antes una prueba que lo exija**.

## 3. Para qué sirve y cuándo se utiliza

- Sirve para **definir el comportamiento antes de programarlo**: la prueba es
  la especificación.
- Sirve para **tener una red de seguridad**: cuando cambias el código, las
  pruebas te avisan si algo se rompe.
- Se usa cuando añades una funcionalidad nueva: un endpoint, un servicio, un
  repositorio.
- Se usa en Spring Boot con `spring-boot-starter-test` (JUnit 5, MockMvc,
  assertions).
- **No** sirve para escribir las pruebas al final, solo para justificar que el
  código funciona: eso ya no es TDD.

## 4. Ejemplo práctico relacionado con DAW

Una web de tareas permite crear una tarea con título. El primer comportamiento:
una tarea nueva debe guardarse con el título dado.

```text
1. Prueba (Red): POST /api/tareas con título "Comprar pan", espero 201 y que
   devuelva el título "Comprar pan".
2. Ejecutar: la prueba falla porque no existe el endpoint.
3. Código (Green): crear TareaController con @PostMapping y un servicio que
   guarde la tarea.
4. Ejecutar: la prueba pasa.
5. Refactor: extraer la validación de título a un método separado, las pruebas
   siguen verdes.
```

## 5. Código pequeño comentado

```java
@SpringBootTest
@AutoConfigureMockMvc
class TareaControllerTest {

    @Autowired
    private MockMvc mvc;                         // (1) llama a los endpoints como HTTP

    @Test
    void crearTareaDevuelve201YElTitulo() throws Exception {
        // (2) Red primero: esta prueba falla si no hay endpoint
        mvc.perform(post("/api/tareas")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"titulo\":\"Comprar pan\"}"))
            .andExpect(status().isCreated())     // (3) espera 201 Created
            .andExpect(jsonPath("$.titulo").value("Comprar pan"));
    }
}
```

1. `MockMvc` simula peticiones HTTP sin arrancar un servidor real.
2. En TDD escribes esta prueba antes del controlador.
3. `jsonPath` comprueba el cuerpo de la respuesta.

## 6. Diagrama (Mermaid)

```mermaid
flowchart LR
  A["Red: prueba que falla"] --> B["Green: código mínimo que pasa"]
  B --> C["Refactor: limpiar código"]
  C -->|"pruebas siguen verdes"| D["Siguiente comportamiento"]
  D --> A
```

```mermaid
sequenceDiagram
  participant D as Desarrollador
  participant T as Prueba (JUnit 5)
  participant C as Código Spring Boot
  D->>T: escribe prueba para nuevo comportamiento
  T-->>D: falla (rojo)
  D->>C: escribe código mínimo
  T->>C: ejecuta pruebas
  C-->>T: pasa (verde)
  D->>C: refactor
  T->>C: siguen pasando
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **TDD ≠ escribir pruebas al final**: en TDD la prueba va primero; escribir
  pruebas después es simplemente pruebas, no TDD.
- **TDD ≠ pruebas unitarias solamente**: se puede usar TDD con pruebas de
  integración (MockMvc) o de capa de repositorio (`@DataJpaTest`).
- **TDD ≠ cubrir al 100 %**: el objetivo es guiar el diseño, no alcanzar una
  métrica de cobertura.
- **MockMvc ≠ servidor real**: MockMvc simula peticiones HTTP en memoria; no
  levanta Tomcat ni hace peticiones de red.

## 8. Errores frecuentes

- **Escribir todo el código antes de la primera prueba**: entonces la prueba no
  guía nada. Empieza siempre por una prueba pequeña que falle.
- **Hacer la prueba demasiado grande**: prueba un comportamiento pequeño a la
  vez; si no, es difícil saber qué falló.
- **Dejar pruebas rotas "para después"**: en verde no se avanza; arreglas la
  prueba antes de seguir.
- **Refactorizar sin pruebas verdes**: si rompes algo en refactor y no tienes
  pruebas, no lo sabrás. Siempre refactor con las pruebas pasando.
- **Probar la implementación en vez del comportamiento**: prueba qué hace el
  endpoint, no qué método interno llama.

## 9. Tres preguntas de repaso

1. ¿En qué orden se hacen los tres pasos del ciclo TDD?
2. ¿Qué significa que una prueba esté en "rojo" y por qué es necesario?
3. ¿Qué herramienta de Spring Boot se usa para probar endpoints web como peticiones HTTP?

### Respuestas

1. **Red** (prueba que falla), **Green** (código mínimo para que pase),
   **Refactor** (limpiar manteniendo las pruebas verdes).
2. "Rojo" significa que la prueba falla. Es necesario para confirmar que la
   prueba detecta realmente la ausencia del comportamiento y no pasa por error.
3. **MockMvc** (con `@AutoConfigureMockMvc`) simula peticiones HTTP a los
   controladores de Spring Boot sin arrancar un servidor.

## 10. Términos relacionados

- [Bean (Spring Boot)](beans-spring.md) — los controladores y servicios que se
  prueban son beans gestionados por Spring.
- [Controladores REST](../Resumenes/controladores-rest.md) — `@RestController`
  y endpoints que se prueban con MockMvc.
- [Capa de servicio](../Resumenes/capa-servicios.md) — la lógica de negocio que
  se testa en TDD.
- [GlobalExceptionHandler en Spring Boot](globalexceptionhandler.md) — se testa
  que los errores se traduzcan a JSON y códigos HTTP correctos.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: JUnit 5, MockMvc, `@DataJpaTest`,
assertions y cobertura de pruebas.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (documentación oficial):
  - [Spring Boot — Testing](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#features.testing):
    `spring-boot-starter-test`, JUnit 5, MockMvc y `@DataJpaTest`.
  - [Spring Framework — Spring MVC Test](https://docs.spring.io/spring-framework/docs/current/reference/html/testing.html#spring-mvc-test-framework):
    MockMvc para pruebas de controladores web.
- Límites:
  - **No se ha creado ni ejecutado ningún proyecto** de Spring Boot en esta
    sesión: el código es un ejemplo de cómo se escribe, sin comprobar que
    compile.
  - No se ha comprobado el comportamiento con una versión concreta de JUnit 5
    ni de Spring Boot; las anotaciones pueden variar entre versiones.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->
