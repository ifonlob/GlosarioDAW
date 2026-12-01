# Glosario

Índice de todas las fichas, en orden alfabético. Los enlaces son Markdown
relativos, así que funcionan en Obsidian y en cualquier otro editor.

- [Angular standalone vs Ng Module](Terminos/angular-standalone-vs-ngmodule.md) — las dos formas de organizar el código de Angular.
- [Anotaciones de Spring Boot para una API REST](Terminos/anotaciones-api-rest-spring.md) — las etiquetas `@` que conectan URLs, datos y respuestas JSON.
- [Backlog](Terminos/backlog.md) — lista ordenada de todo lo que falta por hacer en un proyecto.
- [Bean (Spring Boot)](Terminos/beans-spring.md) — objeto Java que Spring crea y gestiona por ti.
- [CI/CD](Terminos/ci-cd.md) — comprobar y publicar el código automáticamente en cada cambio.
- [Códigos de estado HTTP](Terminos/codigos-estado.md) — número de tres cifras que resume la respuesta del servidor.
- [CSRF](Terminos/csrf.md) — ataque que usa tu sesión abierta para enviar peticiones que tú no pediste.
- [DAO (Data Access Object)](Terminos/dao.md) — clase que guarda y recupera datos; el resto de la app no escribe SQL.
- [DIP (Dependency Inversion Principle)](Terminos/dip.md) — la regla de SOLID que hace que la lógica de negocio dependa de interfaces y no de la base de datos.
- [Docker y Docker Compose](Terminos/docker-y-docker-compose.md) — empaquetar la app con sus dependencias y arrancar todas sus piezas con un solo archivo YAML.
- [Directivas de Angular (resumen)](Terminos/directivas-angular.md) — qué son y cuáles se usan a diario, con los bloques `@if`, `@for` y `@switch`.
- [DTO (Data Transfer Object)](Terminos/dtos.md) — clase simple que solo transporta datos.
- [EntityManager](Terminos/entity-manager.md) — el objeto de JPA que gestiona entidades y pide a Hibernate el SQL.
- [Evolución del protocolo HTTP](Terminos/versiones-http.md) — qué cambió entre HTTP/0.9, 1.0, 1.1, 2 y 3.
- [Flyway Spring Boot](Terminos/flyway-spring-boot.md) — aplicar cambios versionados a la base de datos al arrancar.
- [GenerationType: estrategias de generación de IDs](Terminos/generationtype-estrategias-ids.md) — IDENTITY, SEQUENCE, TABLE y AUTO: quién genera el id y qué cambia.
- [GlobalExceptionHandler en Spring Boot](Terminos/globalexceptionhandler.md) — clase que recoge los errores de todos los controladores y responde JSON.
- [HTTP](Terminos/http.md) — ficha de demostración, marcada como ejemplo.
- [@Input y @Output con EventEmitter en Angular](Terminos/input-output-eventemitter-angular.md) — cómo un hijo recibe datos del padre y le avisa.
- [Linter](Terminos/linter.md) — programa que analiza el código y avisa de problemas.
- [Merge](Terminos/merge.md) — juntar dos ramas conservando el historial.
- [Merge vs Rebase](Terminos/merge-vs-rebase.md) — las dos formas de juntar ramas y en qué se diferencian.
- [ORM](Terminos/orm.md) — capa que traduce entre objetos y tablas de la base de datos.
- [Package.json vs package-lock.json](Terminos/package-json-vs-package-lock.md) — lo que pides frente a lo que se instaló exactamente.
- [Pageable en Spring Boot](Terminos/pageable-spring.md) — pedir los resultados por páginas y con orden desde la URL.
- [Pipes en Angular](Terminos/pipes-angular.md) — transformar y formatear valores con el operador `|`.
- [Rebase](Terminos/rebase.md) — reaplicar tus commits sobre otra rama; reescribe la historia.
- [Refactorización](Terminos/refactorizacion.md) — mejorar la estructura interna sin cambiar lo que hace.
- [Signals en Angular](Terminos/signals-angular.md) — estado que avisa a la pantalla cuando cambia.
- [Sniffing](Terminos/sniffing.md) — leer el tráfico de red o generar la documentación de una API.
- [Spring Security](Terminos/spring-security.md) — quién entra en la app, qué puede hacer cada uno y defensa frente a ataques habituales.
- [SSR vs CSR](Terminos/ssr-vs-csr.md) — renderizar la página en el servidor o en el navegador del cliente.
- [TDD (Spring Boot)](Terminos/tdd-spring-boot.md) — escribir primero la prueba, luego el código mínimo que la pase, y refactorizar.
- [Tomcat Servlet](Terminos/tomcat-servlet.md) — contenedor servlet de Java: escucha en un puerto y ejecuta servlets para responder peticiones HTTP.

## Para crear una ficha nueva

Escribe en el chat:

```text
/glosario <término> — contexto: <lo que pasó en clase> — duda: <tu duda>
```

El comando comprueba el índice, crea o amplía `Terminos/<termino>.md`, actualiza
esta lista y te explica el término en el chat con un diagrama.

## Para repasar

```text
/repaso                       → global: todos los términos, uno a uno
/repaso <término | AAAA-MM-DD>
```

Entrada opcional en [Entrada/pendientes.md](Entrada/pendientes.md) para apuntar
en clase sin parar a explicar nada.
