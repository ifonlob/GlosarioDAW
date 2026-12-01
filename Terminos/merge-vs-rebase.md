---
termino: Merge vs Rebase
fecha_creacion: 2026-10-13
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [git, ramas, repositorio, historia, comparativa, control-de-versiones]
---

# Merge vs Rebase

> Ficha **comparativa**: enfrenta las dos formas de juntar ramas sobre el mismo
> ejemplo. El detalle de cada operación está en [Merge](merge.md) y
> [Rebase](rebase.md); aquí se decide cuál usar y por qué.

## 1. Definición breve

Las dos órdenes integran el trabajo de una rama en otra, pero cambian la
historia de forma distinta:

- **Merge** (fusión): **añade** un commit de fusión con dos padres y conserva
  tal cual la historia de las dos ramas.
- **Rebase** (reorganizar): **reescribe** los commits de tu rama y los reproduce
  sobre la otra rama, dejando la historia en línea recta.

El problema que resuelven es el mismo —juntar dos caminos que divergieron—, pero
no cuesta lo mismo: una conserva, la otra reescribe.

## 2. Explicación paso a paso

Para ver la diferencia hay que usar **el mismo ejemplo** en las dos: la rama
`main` tiene los commits A-B-C y la rama `login` (que partió de A) tiene D-E.

1. **Con merge.** Te pones en la rama que recibe (`git checkout main`) y lanzas
   `git merge login`. Git busca el ancestro común (A) y comprueba qué cambió
   cada lado desde entonces.
2. Git aplica los cambios que no se pisan y crea un **commit de fusión** (M) con
   dos padres: la punta de `main` (C) y la punta de `login` (E). La historia
   queda bifurcada, con los dos caminos a la vista.
3. **Con rebase.** Te pones en tu rama de trabajo (`git checkout login`) y
   lanzas `git rebase main`. Git toma los commits que `main` no tiene (D y E),
   los reproduce uno a uno sobre C y mueve tu rama al resultado.
4. El resultado son commits **nuevos** (D' y E'), con otro identificador, sobre
   una base nueva. La historia queda en línea recta: A-B-C-D'-E'.
5. **Consecuencia en el historial.** Con merge se ve de dónde vino cada cambio
   y cuándo se integró. Con rebase se ve una sola línea, como si hubieras
   escrito todo el trabajo ya sobre el `main` actual.
6. **Consecuencia al subir cambios.** Con merge, `git push` normal funciona
   siempre: añades commits, no los cambias. Con rebase de una rama ya publicada,
   el push será **rechazado**, porque el remoto tiene los commits antiguos (D y
   E) que tu rama ya no tiene.

Resumen en una frase: **merge conserva el historial, rebase lo reescribe**.

**Idea clave:** Pro Git destaca que el resultado final es el mismo y solo cambia
el historial: *"Cabe destacar que, la instantánea (snapshot) apuntada por la
confirmación (commit) final, tanto si es producto de una reorganización (rebase)
como si lo es de una fusión (merge), es exactamente la misma instantánea; lo
único diferente es el historial"*
([Pro Git ES](https://git-scm.com/book/es/v2/Ramificaciones-en-Git-Reorganizar-el-Trabajo-Realizado)).

La regla que decide cuál usar también está ahí: *"Nunca reorganices
confirmaciones de cambio (commits) que hayas enviado (push) a un repositorio
público"*.

## 3. Para qué sirve y cuándo se utiliza

- **Merge** se usa cuando la rama **ya está publicada** o cuando trabajan
  varias personas sobre la misma rama: es la opción segura, porque no borra
  nada de lo que los demás ya tienen.
- **Merge** se usa para integrar en `main` el trabajo terminado: el commit de
  fusión deja marcado el punto exacto de la integración.
- **Rebase** se usa en ramas **propias y todavía sin publicar**, para dejar la
  historia limpia antes de abrir una solicitud de cambios.
- **Rebase** se usa para ponerse al día con `main` sin dejar un commit de fusión
  de por medio en cada actualización.
- **Rebase interactivo** (`git rebase -i`) se usa para limpiar la lista de
  commits antes de compartirla: reordenar, unir o corregir mensajes.

Comparación directa:

| Aspecto | Merge | Rebase |
|---|---|---|
| Historia final | Bifurcada, con commit de fusión | Lineal, sin commit de fusión |
| Commits de tu rama | Se conservan (D, E) | Se reescriben (D', E') |
| Identificadores | Los antiguos siguen válidos | Son nuevos |
| Push de rama publicada | Funciona normal | Será rechazado |
| Riesgo para el equipo | Bajo | Alto si la rama es compartida |
| Dónde se ejecuta | En la rama que recibe (`main`) | En tu rama de trabajo (`login`) |

Regla práctica: **si la rama ya la tiene alguien más, merge; si la rama es solo
tuya, rebase**.

## 4. Ejemplo práctico relacionado con DAW

Misma web de tareas: la rama `login` (D = crea el formulario, E = muestra el
error) parte de A. Mientras tanto, `main` recibió B (página «Acerca de») y C
(pie de página corregido).

```bash
# Opción A: la rama login es solo tuya y aún no la has subido
$ git checkout login
Switched to branch 'login'
$ git rebase main
Successfully rebased and updated refs/heads/login.    # (1) historia recta
```

La línea (1) indica que D y E se reprodujeron sobre C y que `login` apunta a los
commits nuevos. Al abrir la solicitud de cambios, el equipo ve una historia
limpia: A-B-C-D'-E'.

```bash
# Opción B: la rama login ya está subida y la revisan otras personas
$ git checkout main
Already on 'main'
$ git merge login
Merge made by the 'ort' strategy.                     # (2) commit de fusión
 login.php | 34 ++++++++++++++++++++++++++++++++++
 1 file changed, 34 insertions(+)
```

La línea (2) indica que Git creó el commit de fusión sin tocar los commits que
los demás ya tienen. Ambas opciones dejan **el mismo código** en `main`; cambia
el historial y lo que puedes subir después.

*Estas salidas son ilustrativas y no se han ejecutado en esta sesión; se
describen a partir de la documentación enlazada en §11.*

## 5. Código pequeño comentado

```text
# ANTES:   main:  A─B─C          login:  A─D─E

# git merge login   (ejecutado desde main)
# DESPUÉS: main:  A─B─C──M        login:  A─D─E
#                    ↑ M = commit de fusión con dos padres (C y E)
#                      D y E siguen existiendo, con el mismo identificador

# git rebase main   (ejecutado desde login)
# DESPUÉS: main:  A─B─C           login:  A─B─C─D'─E'
#                                           ↑ D' y E' son commits NUEVOS
#                                             D y E dejan de estar en la rama
```

La misma comparación, vista con el comando que muestra el historial:

```bash
git log --oneline --graph -6        # (1) tras el merge
# *   9f2c1ab (main) Merge branch 'login'      # commit de fusión
# |\
# | * e5d3a20 Muestra el error en pantalla     # E, intacto
# | * b7a4e01 Crea el formulario de sesión     # D, intacto
# * | c3d2f11 Corrige el pie de página        # C
# |/
# * 58ac0d3 Estructura inicial                # A

git log --oneline -6                # (2) tras el rebase
# 0a91c4d (login) Muestra el error en pantalla # E' (id nuevo)
# e5f0001 Crea el formulario de inicio de sesión # D' (id nuevo)
# c3d2f11 (main) Corrige el pie de página       # C
# a1b0c99 Añade la página "Acerca de"           # B
# 58ac0d3 Estructura inicial                    # A
```

La diferencia salta a la vista: tras el merge hay una bifurcación y dos líneas
que se cruzan en el commit de fusión; tras el rebase, seis commits en columna y
ninguna rama en el gráfico.

## 6. Diagrama (Mermaid)

```mermaid
flowchart TD
  A["Partida común<br/>main: A─B─C<br/>login: A─D─E"] --> B{¿La rama login<br/>está publicada?}

  B -->|No, es solo tuya| R1["git rebase main<br/>(desde login)"]
  R1 --> R2["Git reproduce D y E<br/>como D' y E' sobre C"]
  R2 --> R3["Historia recta:<br/>A─B─C─D'─E'"]

  B -->|Sí, la comparten| M1["git merge login<br/>(desde main)"]
  M1 --> M2["Commit de fusión M<br/>con dos padres: C y E"]
  M2 --> M3["Historia bifurcada:<br/>A─B─C──M"]

  R3 --> N1["Push normal:<br/>será rechazado si ya estaba subida"]
  M3 --> N2["Push normal:<br/>correcto, no cambia nada previo"]
```

```mermaid
sequenceDiagram
    participant Dev as Desarrolladora
    participant Git as Git
    Note over Dev,Git: Caso merge (rama publicada)
    Dev->>Git: git checkout main
    Dev->>Git: git merge login
    Git-->>Dev: Merge made by the 'ort' strategy
    Note over Dev,Git: Caso rebase (rama propia)
    Dev->>Git: git checkout login
    Dev->>Git: git rebase main
    Git-->>Dev: Successfully rebased and updated refs/heads/login
    Dev->>Git: git push (rama ya subida)
    Git-->>Dev: rejected (los commits antiguos ya no coinciden)
```

> El primer diagrama muestra la decisión práctica: la rama publicada lleva al
> merge y la propia al rebase, con las consecuencias al subir. El segundo
> compara el diálogo con Git en los dos casos.
>
> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **[Merge](merge.md) ≠ [Rebase](rebase.md)**: el primero añade un commit de
  fusión y conserva la historia; el segundo reescribe tus commits y los deja en
  línea recta. Con los mismos cambios, el código final es idéntico.
- **Elegir merge o rebase ≠ elegir `git pull` o `git pull --rebase`**: esa
  elección es solo cómo traer los cambios del remoto a tu rama; no sustituye la
  decisión de cómo integrar tu trabajo en `main`.
- **Rebase ≠ `git commit --amend`**: `--amend` cambia el último commit; el
  rebase actúa sobre una lista de commits.
- **Commit de fusión ≠ historial lineal**: son los dos resultados posibles de
  juntar ramas, no dos nombres para lo mismo.
- **«Mismo código» ≠ «mismo historial»**: mucha gente cree que cambiar de método
  cambia el programa. Lo que cambia es el registro de cómo se llegó ahí.

## 8. Errores frecuentes

- **Rebasear una rama que ya está publicada**: los commits antiguos dejan de
  estar en tu rama y quien los descargó se queda con trabajo huérfano. La regla
  oficial es clara: *"Nunca reorganices confirmaciones de cambio (commits) que
  hayas enviado (push) a un repositorio público"*
  ([Pro Git ES](https://git-scm.com/book/es/v2/Ramificaciones-en-Git-Reorganizar-el-Trabajo-Realizado)).
- **Forzar el push con `--force` para salir del paso**: pisa el remoto sin
  comprobar. Si de verdad hace falta, `git push --force-with-lease` falla cuando
  el remoto cambió desde tu última sincronización
  ([git-push](https://git-scm.com/docs/git-push)).
- **Usar las dos órdenes por rutina sobre la misma rama**: un día merge, otro
  día rebase, sin criterio. Decide primero si la rama está publicada y mantén el
  criterio.
- **Rebasear `main` u otra rama compartida**: el rebase es para ramas de trabajo
  propias; en ramas compartidas rompe la copia de los demás.
- **Creer que con rebase el código queda distinto**: no. La instantánea final es
  la misma; lo único diferente es el historial (Pro Git ES, cita en §2).
- **Confundir `git rebase -i HEAD~3` con «los tres últimos archivos»**: son tres
  **commits**, que pueden tocar muchos archivos cada uno.

## 9. Tres preguntas de repaso

1. ¿Qué hace cada orden con los commits de tu rama: se conservan o se reescriben?
2. ¿Por qué el push será rechazado después de un rebase de una rama publicada?
3. Si el código final es el mismo, ¿qué gana cada opción?

### Respuestas

1. Merge los conserva: los commits D y E siguen en el historial con su
   identificador, y se añade un commit de fusión con dos padres. Rebase los
   reescribe: se crean commits nuevos (D' y E') sobre otra base y los antiguos
   dejan de estar en la rama, así que cambian los identificadores.
2. Porque el remoto todavía tiene los commits antiguos y tu rama ha sido
   reescrita encima de otra base. Git rechaza el push para no sobrescribir sin
   más el historial que otros pueden haber descargado; la salida documentada es
   un push con `--force-with-lease`, y solo si eres la única persona que trabaja
   en esa rama.
3. Merge gana trazabilidad: se ve de dónde vino cada cambio y cuándo se integró,
   y no rompe la copia de nadie. Rebase gana legibilidad: una historia recta,
   sin ruido de fusiones, más fácil de leer y de revisar. Ninguna cambia el
   código resultante.

## 10. Términos relacionados

- [Merge](merge.md) — fusión: conserva el historial y crea un commit con dos
  padres.
- [Rebase](rebase.md) — reorganización: reescribe tus commits sobre otra base.
- [CI/CD](ci-cd.md) — los procesos automáticos comprueban el código justo
  después de fusionar.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: rama, commit, ancestro común, pull
request.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas en esta sesión (textos comprobados literalmente):
  - [Pro Git (ES) — Reorganizar el trabajo realizado](https://git-scm.com/book/es/v2/Ramificaciones-en-Git-Reorganizar-el-Trabajo-Realizado):
    la cita sobre la misma instantánea final con historial distinto y la regla
    de no reorganizar commits ya enviados.
  - [git-merge — documentación de referencia](https://git-scm.com/docs/git-merge):
    el commit de fusión con dos padres y el avance rápido.
  - [git-rebase — documentación de referencia](https://git-scm.com/docs/git-rebase):
    la reproducción de commits uno a uno sobre otra base.
  - [git-push — documentación de referencia](https://git-scm.com/docs/git-push):
    comportamiento de `--force-with-lease`.
- Límites:
  - **No se ha ejecutado ningún comando de Git en esta sesión.** Las salidas de
    las secciones 4 y 5 son transcripciones verosímiles, no capturas reales.
  - Los IDs de commit (A, B, C, D, E, M, D', E') y los hashes son **inventados**
    para el ejemplo.
  - No se ha comprobado el mensaje exacto de rechazo de `git push` tras un
    rebase en una versión concreta de Git; se describe su causa, no su texto
    literal.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->