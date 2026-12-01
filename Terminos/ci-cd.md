---
termino: CI/CD
fecha_creacion: 2026-10-01
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [devops, git, pruebas, despliegue, automatizacion, github-actions]
---

# CI/CD

## 1. Definición breve

**CI/CD** son las siglas de dos prácticas que se usan juntas:

- **CI** = *Continuous Integration* (integración continua).
- **CD** = *Continuous Delivery* (entrega continua).

Sirven para **comprobar y publicar el código automáticamente** cada vez que
alguien lo sube al repositorio, en lugar de hacerlo a mano cada cierto tiempo.
Resuelven un problema antiguo: integrar el trabajo de varias personas a mano es
lento e imprevisible, y los errores aparecen cuando ya nadie recuerda qué cambió.

> **Ojo con la sigla CD:** también se usa para *Continuous Deployment* (despliegue
> continuo). La diferencia está en el paso 8 de la sección 2: en *Delivery* la
> publicación a producción la decide una persona; en *Deployment* ocurre sola en
> cuanto pasan todas las pruebas. Muchas personas usan «CI/CD» para las dos.

## 2. Explicación paso a paso

1. El equipo trabaja en **ramas** (copias paralelas del proyecto) y sube sus
   cambios a un repositorio Git con frecuencia, no una vez por semana.
2. Cada persona mantiene su copia al día y comprueba en local antes de subir:
   bajar los cambios de los demás, resolver conflictos y ejecutar las pruebas.
3. Alguien hace un `push` a la rama principal (`main`). Ese evento **dispara** la
   parte de **CI**: un servicio automático descarga el código en una máquina
   limpia y ejecuta la compilación y las pruebas.
4. La CI no se limita a compilar: instala dependencias, aplica migraciones de
   base de datos si hace falta, ejecuta los tests y puede pasar también el
   [linter](linter.md), que detecta problemas de estilo y de buenas prácticas.
5. Si algo falla, el commit queda en rojo y el equipo recibe el aviso. Arreglar
   el build roto es la prioridad del momento, no una tarea para después.
6. Si todo está en verde, la integración se considera completa: el código de
   todos convive en una sola rama y funciona allí, no solo en el ordenador de
   quien lo escribió.
7. La parte de **CD** va más allá: deja el código **listo para publicar** en
   cualquier momento, empaquetado y con la configuración de producción. La
   publicación a producción es una decisión de negocio, no un accidente.
8. Con *Continuous Delivery*, una persona pulsa «publicar» cuando toca. Con
   *Continuous Deployment*, la publicación ocurre sola en cuanto todas las
   verificaciones automáticas están en verde.
9. El resultado es que pasar de «funciona en mi ordenador» a «está en la web»
   deja de ser un trámite largo y arriesgado que se hace una vez al mes.

**Idea clave:** la definición de Martin Fowler sigue siendo la referencia:
*«Continuous Integration is a software development practice where each member of
a team merges their changes into a codebase together with their colleagues
changes at least daily. Each of these integrations is verified by an automated
build (including test) to detect integration errors as quickly as possible»*
([martinfowler.com](https://martinfowler.com/articles/continuousIntegration.html)).
Sobre el resto del camino añade que *«The aim of Continuous Delivery is that the
product should always be in a state where we can release the latest build»*.

## 3. Para qué sirve y cuándo se utiliza

Sirve para:

- **Detectar errores pronto**: una integración rota se ve en minutos, cuando el
  cambio que la causó es el único sospechoso.
- **No romper lo que ya funciona**: cada cambio se comprueba contra todo el
  proyecto, no solo contra la parte que se ha tocado.
- **Publicar con menos riesgo y más rápido**: publicar deja de ser una operación
  especial que solo sabe hacer una persona.
- **Dar información al equipo**: el estado de la rama principal es público, y
  todos pueden ver qué está verde y qué no.

Se usa cuando:

- El proyecto tiene más de una persona aportando código.
- Se quiere publicar con frecuencia sin que cada publicación sea una aventura.
- Incluso trabajando solo: la CI ejecuta las pruebas en una máquina limpia, que
  es justo el entorno que no tienes en tu ordenador.

Herramientas habituales: **GitHub Actions**, **GitLab CI/CD**, **Jenkins** y
**CircleCI**. Fowler las menciona como ejemplos de servicios de integración
continua que vigilan la rama principal.

Las dos patas del término, comparadas:

| Práctica | Qué comprueba | Termina cuando | Quién decide publicar |
| --- | --- | --- | --- |
| CI | Que el código integrado compila y pasa las pruebas | El build está en verde | — |
| Continuous Delivery | Que el código está listo para publicarse | Hay un artefacto desplegable | Una persona |
| Continuous Deployment | Lo mismo, y publica solo | Está en producción | Nadie: es automático |

## 4. Ejemplo práctico relacionado con DAW

Contexto: una tienda online con el carrito en PHP y pruebas con PHPUnit. Alguien
cambia el cálculo del IVA en `total.php` y hace push.

```text
1. Push a main: el evento dispara el flujo de trabajo de GitHub Actions.
2. La máquina de GitHub descarga el código e instala dependencias (composer install).
3. PHPUnit se ejecuta: un test falla.
   - Expected: 121.00 €, Received: 120.00 €  (el test comparaba el total con IVA)
4. El commit queda en rojo y el equipo recibe el aviso.
5. Se corrige el redondeo y se hace push otra vez.
6. La ejecución termina en verde: composer install + phpunit sin fallos.
7. El flujo deja el paquete listo; la publicación a producción la decide una persona.
```

Resultado esperado: el usuario de la tienda nunca ve el cálculo incorrecto en
producción, porque la rama principal no avanza con el test en rojo. Esta
secuencia es una reconstrucción del comportamiento de un flujo típico; no se ha
ejecutado ningún flujo de trabajo real en esta reescritura.

## 5. Código pequeño comentado

CI/CD se define en un archivo de configuración, no en código de aplicación. Este
es un flujo de **GitHub Actions** simplificado, basado en el ejemplo de la guía
oficial (los archivos de flujo viven en `.github/workflows/`):

```yaml
name: CI                            # nombre del flujo que se ve en GitHub
on: [push]                          # se dispara en cada push
jobs:
  probar:                           # un trabajo con un nombre
    runs-on: ubuntu-latest          # máquina limpia que ejecuta los pasos
    steps:
      - uses: actions/checkout@v6   # descarga el código del repositorio
      - run: composer install       # instala las dependencias de PHP
      - run: vendor/bin/phpunit     # ejecuta las pruebas
```

Si `vendor/bin/phpunit` termina con algún test en rojo, el paso falla y el commit
completo queda marcado como fallido. Si todo pasa, el trabajo queda en verde y la
integración se da por completa.

## 6. Diagrama (Mermaid)

El camino de un cambio desde el push hasta la publicación:

```mermaid
flowchart TD
  A[Push a la rama principal] --> B[El servicio de CI descarga el código]
  B --> C[Instala dependencias y compila]
  C --> D{Ejecuta pruebas y linter: ¿todo en verde?}
  D -->|No, falla| E[Commit en rojo y aviso al equipo]
  E --> F[Se corrige y se hace push otra vez]
  F --> B
  D -->|Sí| G[Integración completa: el código es sano]
  G --> H[CD: deja el paquete listo para publicar]
  H --> I{¿Continuous Delivery o Deployment?}
  I -->|Delivery| J[Una persona pulsa publicar]
  I -->|Deployment| K[Se publica solo]
  J --> L[Producción]
  K --> L
```

La diferencia entre las dos formas de CD:

```mermaid
flowchart LR
  subgraph Deliv["Continuous Delivery: listo, pero con persona"]
    A1[Todo en verde] --> B1[Una persona autoriza]
    B1 --> C1[Publicar]
  end
  subgraph Dep["Continuous Deployment: listo y automático"]
    A2[Todo en verde] --> C2[Se publica solo]
  end
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian, en
> GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **CI y CD no son sinónimos.** CI es comprobar que el código de todos integra y
  funciona en la rama principal. CD es dejar ese código listo para publicar. La
  barra «CI/CD» cubre las dos cosas, pero son actividades distintas.
- **Continuous Deployment ≠ Continuous Delivery**: en *Deployment* la publicación
  ocurre sin intervención humana; en *Delivery* alguien autoriza. Fowler lo
  resume diciendo que Delivery asegura que publicar es posible y que es un
  requisito previo de Deployment.
- **Git ≠ CI/CD**: Git es el sistema de control de versiones donde vive el
  código. CI/CD es lo que se hace *encima* de Git con la automatización: la
  comprobación y la publicación.
- **Pipeline ≠ servidor**: el *pipeline* es la secuencia de pasos (instalar,
  compilar, probar, empaquetar, publicar). El servidor o runner es la máquina que
  ejecuta esos pasos.
- **Un test ≠ CI**: un test es una comprobación concreta. CI es el proceso
  completo que lanza todos los tests en cada cambio y bloquea la rama si alguno
  falla.
- **CI/CD ≠ entrega continua de valor**: publicar con frecuencia no garantiza
  publicar lo útil. La frecuencia es del pipeline; el valor lo decide el
  [backlog](backlog.md) y la revisión con el cliente.

## 8. Errores frecuentes

- **Subir código directamente a producción a mano**: si hay CI, el código debería
  pasar primero por las pruebas. Saltarse el proceso quita todo el valor al
  pipeline y deja la rama principal sin vigilar.
- **Cambiar el test para que pase en vez de arreglar el código**: si el test
  detecta un fallo real y se modifica el test, el error se esconde y vuelve en
  producción. El test rojo es información, no un obstáculo.
- **No vigilar la rama principal**: si las pruebas no se ejecutan en `main`, la
  rama puede romperse sin que nadie se entere hasta que alguien baja el código.
  Fowler dedica una práctica entera a que cada push debe disparar un build.
- **Publicar desde el ordenador de cada persona**: si cada uno despliega desde su
  máquina, nadie sabe qué versión hay en producción ni cómo reproducirla. La
  publicación sale siempre del mismo sitio, el pipeline.
- **Esperar a tener la web «terminada» para automatizar**: CI/CD sirve desde el
  primer commit, cuando el proyecto es pequeño y los fallos salen baratos.
  Añadirlo al final significa añadirlo cuando ya duele.
- **Dejar el build roto «para después»**: con la rama en rojo, todo el equipo
  trabaja sobre una base que nadie ha comprobado. Arreglar el build es la
  prioridad mientras esté rojo.

## 9. Tres preguntas de repaso

1. ¿Qué diferencia hay entre Continuous Integration y Continuous Delivery?
2. ¿Qué diferencia hay entre Continuous Delivery y Continuous Deployment?
3. ¿Por qué se dice que con CI/CD hay menos errores en producción?

### Respuestas

1. CI es integrar el código de todos en la rama principal con frecuencia, como
   mínimo una vez al día, y comprobar cada integración con una compilación y unas
   pruebas automáticas. CD es dejar ese código en un estado en el que publicar
   sea posible en cualquier momento, de forma que publicar sea una decisión de
   negocio y no una operación de emergencia.
2. Las dos dejan el código listo para publicarse. En *Delivery* la publicación
   final la autoriza una persona; en *Deployment* la publicación ocurre sola en
   cuanto todas las verificaciones automáticas pasan. Delivery es un requisito
   previo de Deployment, no su contrario.
3. Porque los errores se detectan en el momento en que se introducen, cuando el
   cambio que los causó es el único sospechoso y arreglarlo cuesta minutos.
   Además, con Continuous Deployment nada llega a producción sin haber pasado
   todas las verificaciones del pipeline.

## 10. Términos relacionados

- [Linter](linter.md) — el análisis de estilo y de buenas prácticas suele ser un
  paso más del pipeline.
- [Backlog](backlog.md) — el trabajo que se integra y publica viene de la lista
  ordenada del producto.
- [HTTP](http.md) — el protocolo que usa la web que se publica con CI/CD.
- [ORM](orm.md) — la capa de datos típica del lado servidor de estas
  aplicaciones.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: Git en profundidad, repositorio, pruebas
automáticas, pipeline y despliegue.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (comprobadas el 2026-12-01):
  - [Martin Fowler — Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html):
    la definición de CI, las prácticas (cada push dispara un build, arreglar los
    builds rojos de inmediato) y la distinción entre Delivery y Deployment.
  - [GitHub Docs — Inicio rápido para Acciones de GitHub](https://docs.github.com/es/actions/writing-workflows/quickstart):
    la descripción del producto («una plataforma de integración y despliegue
    continuos (IC/DC)») y el flujo de ejemplo con `actions/checkout@v6` en
    `.github/workflows/`.
- Límites:
  - No se ha ejecutado ni configurado ningún flujo de trabajo en esta sesión: el
    YAML de la sección 5 es un ejemplo recortado de la guía enlazada, no un
    fichero probado en un repositorio real.
  - Se explica solo GitHub Actions como ejemplo. GitLab CI/CD, Jenkins y
    CircleCI merecen ficha propia si los necesitas.
  - La versión exacta de las acciones cambia con el tiempo: la que aparece en el
  ejemplo es la que usaba la guía oficial al consultarla, y conviene comprobarla
  antes de usarla.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->