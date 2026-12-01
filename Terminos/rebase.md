---
termino: Rebase
fecha_creacion: 2026-10-06
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [git, ramas, repositorio, historia, control-de-versiones]
---

# Rebase

## 1. Definición breve

`git rebase` **vuelve a aplicar** tus commits encima de otra rama: coge los
cambios que introdujiste y los reproduce, uno a uno, sobre una base nueva. Tu
historia queda **recta** (lineal), pero los commits resultantes son **nuevos**:
tienen otro identificador.

Resuelve un problema concreto: tu rama se ha quedado atrás respecto a `main` y
quieras ponerte al día sin dejar un «nudo» de commit de fusión en el historial,
sobre todo antes de abrir una solicitud de cambios (*pull request*).

> Nota de nombre: *rebase* es «volver a basar», cambiar la base sobre la que se
> apoyan tus commits. La documentación de `git-rebase` lo define como
> *"Transplant a series of commits onto a different starting point"*
> («trasplantar una serie de commits a un punto de partida diferente»).

## 2. Explicación paso a paso

Mismo ejemplo que las fichas [Merge](merge.md) y
[Merge vs Rebase](merge-vs-rebase.md): `main` tiene A-B-C y la rama `login`
(que partió de A) tiene D-E.

1. Te pones en tu rama de trabajo: `git checkout login`. Siempre se rebase
   **desde** la rama cuyos commits se van a mover, no desde la que recibe.
2. Lanzas el rebase contra la rama base: `git rebase main`.
3. Git hace una lista de los commits de tu rama que **no tienen equivalente**
   en `main`: los que añadiste desde que te separaste de ella (D y E).
4. Git se coloca en la punta de `main` con el equivalente de
   `git checkout --detach main`, es decir, sin estar en ninguna rama.
5. Git **reproduce** esos commits uno a uno y en orden, como si aplicaras
   `git cherry-pick` con cada uno. Cada commit reaplicado recibe un **nuevo
   identificador** (D' y E').
6. Cuando termina, mueve tu rama `login` al último commit reproducido. La
   historia queda en línea recta: A-B-C-D'-E'.
7. Si al reproducir un commit hay **conflicto**, Git se para en el primer
   commit problemático y deja las marcas en el archivo. No sigue de largo.
8. Resuelves igual que en un merge: editas, borras marcas, `git add` y luego
   `git rebase --continue`. Si te arrepientes,
   `git rebase --abort` devuelve la rama a su estado original.
9. Cuando todo acaba, Git pone tu rama en el commit final y ya puedes
   comprobarlo con `git log --oneline` o continuar con
   `git push --force-with-lease` si la rama ya estaba publicada (véase §8).

**Idea clave:** Pro Git describe el mecanismo con estas palabras: *"Haciendo que
Git vaya al ancestro común de ambas ramas (donde estás actualmente y de donde
quieres reorganizar), saque las diferencias introducidas por cada confirmación
en la rama donde estás, guarde esas diferencias en archivos temporales,
reinicie (reset) la rama actual hasta llevarla a la misma confirmación que la
rama de donde quieres reorganizar, y finalmente, vuelva a aplicar ordenadamente
los cambios"*
([Pro Git ES](https://git-scm.com/book/es/v2/Ramificaciones-en-Git-Reorganizar-el-Trabajo-Realizado)).

La documentación de `git-rebase` resume el mismo proceso en cuatro pasos:
*"Make a list of all commits on your current branch since it branched off from
\<upstream\> that do not have an equivalent commit in \<upstream\>"*, colocarse
en `<upstream>`, *"Replay the commits, one by one, in order. This is similar to
running git cherry-pick \<commit\> for each commit"* y actualizar tu rama al
último commit ([git-rebase](https://git-scm.com/docs/git-rebase)).

## 3. Para qué sirve y cuándo se utiliza

- Sirve para tener una **historia lineal y legible**, sin bifurcaciones: los
  commits del proyecto se leen como una sola línea de tiempo.
- Sirve para **ponerse al día con `main`** sin crear un commit de fusión, antes
  de abrir una *pull request* o antes de publicar.
- Sirve para **ordenar y limpiar commits** con `git rebase -i`: cambiar
  mensajes, reordenar, combinar o descartar commits antes de que otros los
  revisen.
- Sirve para que la persona que mantiene el proyecto **no tenga que integrar
  nada**: le llega una rama que se aplica limpia sobre su punta.
- Se usa en ramas **propias y todavía no publicadas** (o publicadas solo en tu
  propio espacio de trabajo).

Comandos del rebase interactivo (`git rebase -i HEAD~n` abre un editor con un
commit por línea y un verbo al principio):

| Verbo | Qué hace con ese commit |
|---|---|
| `pick` | lo aplica tal cual |
| `reword` | lo aplica y te deja cambiar el mensaje |
| `edit` | se para ahí para que hagas cambios |
| `squash` | lo combina con el anterior y une los mensajes |
| `fixup` | lo combina con el anterior y descarta su mensaje |
| `drop` | lo elimina de la lista |

## 4. Ejemplo práctico relacionado con DAW

Misma web de tareas: la rama `login` (D-E) se quedó atrás y `main` avanzó con B
y C. Como la rama todavía no la ha compartido nadie, haces rebase para dejarla
al día:

```bash
$ git checkout login
Switched to branch 'login'                 # (1) me sitúo en la rama a mover

$ git rebase main
Successfully rebased and updated refs/heads/login.   # (2) rebase terminado
```

La línea (2) es la señal de que todo fue bien: tus commits D y E se reprodujeron
sobre C y la rama `login` ya apunta a los commits nuevos. Si al reproducir E
salta un conflicto, la salida cambia por completo:

```bash
$ git rebase main
Auto-merging login.php
CONFLICT (content): Merge conflict in login.php
error: could not apply b7a4e01... Muestra el error en pantalla
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add <file>", and run "git rebase --continue".
```

Git se paró **en el commit que falló**, no al final: hay que resolver ese
commit y continuar para que siga con los siguientes. Si en cambio quieres
volver al punto de partida, `git rebase --abort` restaura la rama tal como
estaba:

```bash
$ git rebase --abort
# la rama login vuelve a sus commits D y E originales
```

*Estas salidas son ilustrativas y no se han ejecutado en esta sesión; se
describen a partir de la documentación enlazada en §11.*

## 5. Código pequeño comentado

```bash
# Estado ANTES:  main:  A─B─C
#                login: A─D─E          (D y E aún son los originales)

git rebase main        # (1) muevo D y E encima de C
#                       (2) Git los reproduce uno a uno, como cherry-pick

# Estado DESPUÉS: main:  A─B─C
#                 login: A─B─C─D'─E'   (D' y E' son commits NUEVOS)

git log --oneline login        # (3) compruebo la historia resultante
# e5f0001 (login) Muestra el error en pantalla     <- E' (id nuevo)
# 0a91c4d Crea el formulario de inicio de sesión   <- D' (id nuevo)
# c3d2f11 (main) Corrige el pie de página          <- C (intacto)

git rebase -i HEAD~2           # (4) abro los dos últimos commits para limpiarlos
```

La lista que abre el editor en (4) tiene este aspecto:

```text
pick 0a91c4d Crea el formulario de inicio de sesión
reword e5f0001 Muestra el error en pantalla    # solo cambio el mensaje
# squash combinaría los dos en un solo commit, uniendo los mensajes.
```

Lo importante de la línea (3): los identificadores de D y E ya no aparecen. Los
commits originales siguen existiendo un tiempo en el *reflog* de la rama, pero
la rama ya no apunta a ellos.

## 6. Diagrama (Mermaid)

```mermaid
flowchart TD
  A["login: A─D─E"] --> R{"git rebase main<br/>(ejecutado desde login)"}
  B["main: A─B─C"] --> R
  R --> C["Listar los commits de login<br/>sin equivalente en main: D y E"]
  C --> D["Colocarse en la punta de main<br/>(checkout --detach)"]
  D --> E["Reproducir D y E uno a uno<br/>como cherry-pick"]
  E --> F{¿Conflicto al<br/>reproducir?}
  F -->|Sí| G["Git se para en ese commit<br/>y deja las marcas"]
  G --> H["Resuelvo, git add,<br/>git rebase --continue"]
  H --> E
  F -->|No| I["Mover login al último commit<br/>reproducido"]
  I --> J["Historia lineal:<br/>A─B─C─D'─E'"]
```

```mermaid
sequenceDiagram
    participant Dev as Desarrolladora
    participant Git as Git
    Dev->>Git: git rebase main
    Git-->>Git: lista D y E y se sitúa en C
    Git-->>Dev: Auto-merging login.php
    Git-->>Dev: CONFLICT (content): Merge conflict in login.php
    Git-->>Dev: could not apply E (se para en ese commit)
    Dev->>Dev: edita login.php y borra las marcas
    Dev->>Git: git add login.php
    Dev->>Git: git rebase --continue
    Git-->>Dev: Successfully rebased and updated refs/heads/login
```

> El primer diagrama muestra el viaje de los commits: salen de la vieja base, se
> detienen si hay conflicto y acaban en línea recta sobre `main`. El segundo
> muestra el diálogo con Git cuando la reproducción falla en un commit.
>
> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **Rebase ≠ [Merge](merge.md)**: merge añade un commit con dos padres y
  conserva la historia; rebase reescribe tus commits y los deja en línea recta.
  El código final queda igual; el historial, no.
- **Rebase ≠ [Merge vs Rebase](merge-vs-rebase.md)**: la ficha comparativa
  enfrenta las dos operaciones; esta ficha explica solo el funcionamiento
  interno de rebase.
- **Rebase ≠ `git cherry-pick`**: el cherry-pick copia **un** commit que eliges
  a mano; el rebase coge **todos** los commits de tu rama y los reproduce en
  orden. Internamente, el rebase hace algo parecido a un cherry-pick por commit.
- **Rebase ≠ `git commit --amend`**: `--amend` cambia solo el último commit;
  rebase actúa sobre una lista de commits (`rebase -i`).
- **Rebase ≠ `git reset`**: reset mueve el puntero de la rama y descarta
  commits; rebase conserva el contenido de tus commits y los vuelve a aplicar
  sobre otra base. En los dos casos cambian los identificadores.

## 8. Errores frecuentes

- **Rebasear una rama ya publicada**: es el error más grave. Pro Git lo dice sin
  ambigüedades: *"Nunca reorganices confirmaciones de cambio (commits) que hayas
  enviado (push) a un repositorio público"*
  ([Pro Git ES](https://git-scm.com/book/es/v2/Ramificaciones-en-Git-Reorganizar-el-Trabajo-Realizado)).
  Quien ya descargó tus commits se queda con commits huérfanos. Antes de
  rebasear, comprueba con `git log origin/login..login` si hay commits que ya
  subiste.
- **Usar `git push --force` a ciegas**: pisa lo que haya en el remoto sin
  comprobar. La opción documentada es `git push --force-with-lease`, que falla
  si el remoto cambió desde tu última sincronización: *"This option overrides
  this restriction if the current value of the remote ref is the expected
  value. git push fails otherwise"*
  ([git-push](https://git-scm.com/docs/git-push)).
- **Rebasear con cambios sin confirmar**: Git se niega o te obliga a guardarlos,
  y puedes perder trabajo. Guarda con `git commit` (o `git stash`) antes de
  empezar.
- **Abandonar el rebase a medias**: ni `--continue` ni `--abort`. La rama se
  queda en un estado intermedio y Git lo avisa en cada comando. Decide siempre
  una de las dos salidas.
- **Confundir `git rebase -i HEAD~3` con «los tres últimos archivos»**: son
  **tres commits**, que pueden tocar muchos archivos cada uno. Revisa la lista
  antes de guardar el editor.
- **Rebasear `main` u otra rama compartida**: lo mismo que con una rama
  publicada, pero peor, porque mucha gente parte de ella. El rebase es para
  ramas de trabajo propias.

## 9. Tres preguntas de repaso

1. ¿Por qué se dice que rebase «reescribe la historia» si tus cambios no
   desaparecen?
2. ¿Qué hace Git cuando un commit no se puede reproducir limpiamente sobre la
   nueva base?
3. ¿Para qué sirve `git rebase -i` y qué diferencia hay entre `squash` y
   `fixup`?

### Respuestas

1. Porque los commits que tenías se abandonan y se crean commits nuevos, con
   otro identificador, sobre otro punto de partida. El contenido de tus cambios
   sigue ahí, pero el historial ya no es el mismo: Pro Git lo resume como
   *"estás abandonando las confirmaciones de cambio ya creadas y estás creando
   unas nuevas; que son similares, pero diferentes"*.
2. Se para en el primer commit problemático, deja las marcas de conflicto en el
   archivo y espera. Tú resuelves, marcas la resolución con `git add` y sigues
   con `git rebase --continue`; o abandonas todo con `git rebase --abort` y la
   rama vuelve a su estado original.
3. Sirve para editar la lista de commits de forma interactiva: cambiar
   mensajes, reordenarlos, combinarlos o descartarlos antes de compartirlos.
   `squash` combina el commit con el anterior y une los dos mensajes en uno;
   `fixup` hace la misma combinación pero se queda solo con el mensaje del
   primer commit.

## 10. Términos relacionados

- [Merge](merge.md) — la otra forma de juntar ramas: conserva el historial.
- [Merge vs Rebase](merge-vs-rebase.md) — cuándo elegir una u otra.
- [CI/CD](ci-cd.md) — la integración continua comprueba el código justo después
  de integrar los cambios.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: rama, commit, ancestro común, cherry-pick,
pull request, reflog.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas en esta sesión (textos comprobados literalmente):
  - [git-rebase — documentación de referencia](https://git-scm.com/docs/git-rebase):
    definición («trasplantar»), los cuatro pasos del proceso, el conflicto
    durante el rebase y `--continue`, `--abort` y `--skip`.
  - [Pro Git (ES) — Reorganizar el trabajo realizado](https://git-scm.com/book/es/v2/Ramificaciones-en-Git-Reorganizar-el-Trabajo-Realizado):
    el mecanismo paso a paso, la advertencia de no reorganizar commits ya
    enviados y la frase sobre commits «similares, pero diferentes».
  - [git-push — documentación de referencia](https://git-scm.com/docs/git-push):
    comportamiento de `--force-with-lease`.
- Límites:
  - **No se ha ejecutado ningún comando de Git en esta sesión.** Las salidas de
    las secciones 4 y 5 son transcripciones verosímiles, no capturas reales.
  - Los IDs de commit (A, B, C, D, E, D', E') y los hashes son **inventados**
    para el ejemplo.
  - No se ha probado la recuperación con `git reflog` después de un rebase; se
    menciona solo como vía documentada, sin pasos concretos.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->