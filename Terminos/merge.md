---
termino: Merge
fecha_creacion: 2026-10-06
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [git, ramas, repositorio, conflictos, control-de-versiones]
---

# Merge

## 1. Definición breve

`git merge` es la orden de Git que **junta el trabajo de dos ramas** en una
sola, conservando el historial de las dos: el resultado es un **commit de
fusión** (*merge commit*), un commit con **dos padres**.

Resuelve un problema cotidiano: dos personas (o dos tareas) avanzan en paralelo
sobre el mismo proyecto y, en algún momento, hay que reunir las dos mitades sin
perder nada de ninguna.

> Nota de nombre: en inglés *merge* significa «fusionar». En programación
> también se usa para «combinar» en general (por ejemplo, unir dos listas ya
> ordenadas). En este glosario, «merge» se refiere siempre a la orden
> `git merge`.

## 2. Explicación paso a paso

Ejemplo que se usa en las tres fichas de Git: la rama `main` tiene los commits
A-B-C y la rama `login` (que partió de A) tiene los commits D-E.

1. Te situas en la rama que **recibe** el trabajo. En el ejemplo, en `main`:
   `git checkout main`.
2. Lanzas la fusión contra la otra rama: `git merge login`. Git necesita dos
   puntas: donde estás ahora (`main`) y la que nombras (`login`).
3. Git busca el **ancestro común**: el último commit que las dos ramas
   comparten (A). Puedes verlo con `git merge-base main login`.
4. Git hace una **fusión a tres bandas**: compara el ancestro común con cada
   una de las dos puntas para saber qué cambió cada lado desde que se separaron.
5. Los cambios que **no se pisan** se aplican solos. Git reúne todo en una
   nueva instantánea (*snapshot*) del proyecto.
6. Si las dos ramas tocaron **las mismas líneas** del mismo archivo, aparece un
   **conflicto**: Git se para, deja marcas en el archivo y espera tu decisión.
   No fusiona nada hasta que tú resuelvas.
7. Resuelves el conflicto a mano: editas el archivo, borras las marcas, haces
   `git add` del archivo afectado y terminas con `git commit`.
8. Si no hay conflicto y las historias ya habían divergido, Git crea el commit
   de fusión, con dos padres. La historia queda bifurcada: se ve de dónde vino
   cada trozo.
9. Caso especial: si `main` no se había movido desde que nació `login`, no hace
   falta ningún commit de fusión. Git hace un **avance rápido**
   (*fast-forward*): solo mueve el puntero de `main`. Si quieres el commit de
   fusión incluso en ese caso, usa `--no-ff`.

**Idea clave:** la documentación de `git-merge` dice de la orden:
*"Incorporates changes from the named commits (since the time their histories
diverged from the current branch) into the current branch"*
(«incorpora los cambios de los commits nombrados —desde el momento en que sus
historias divergieron de la rama actual— en la rama actual»)
([git-merge](https://git-scm.com/docs/git-merge)). Y sobre el resultado de una
fusión verdadera: *"Except in a fast-forward merge (see above), the branches to
be merged must be tied together by a merge commit that has both of them as its
parents"* («salvo en una fusión con avance rápido, las ramas fusionadas quedan
unidas por un commit de fusión que tiene a ambas como padres»).

Pro Git lo explica en español con el mecanismo de comparación: *"Git realizará
una fusión a tres bandas, utilizando las dos instantáneas apuntadas por el
extremo de cada una de las ramas y por el ancestro común a ambas"*
([Pro Git ES](https://git-scm.com/book/es/v2/Ramificaciones-en-Git-Procedimientos-Básicos-para-Ramificar-y-Fusionar)).

## 3. Para qué sirve y cuándo se utiliza

- Sirve para **incorporar el trabajo de una rama** en otra (la función
  principal).
- Sirve para **integrar cambios de varias personas** que trabajan en paralelo
  sobre el mismo repositorio.
- Sirve para **cerrar una tarea**: cuando la rama `login` está probada, se
  fusiona en `main` y normalmente se borra la rama.
- Se usa cuando la rama **ya está publicada** (la has subido al repositorio
  remoto): merge es la opción segura porque no cambia los commits que los demás
  ya tienen.
- Se usa en integración continua, donde cada cambio se comprueba justo después
  de fusionar (véase [CI/CD](ci-cd.md)).

Dos resultados posibles, según haya divergido o no la historia:

| Situación | Resultado | Commit nuevo |
|---|---|---|
| `main` no avanzó desde que nació `login` | **Avance rápido** (*fast-forward*): solo se mueve el puntero | Ninguno |
| Las dos ramas divergieron | **Commit de fusión** con dos padres | Sí (el de fusión) |
| Cambios en las mismas líneas | **Conflicto**: Git se para y espera | Sí, tras resolverlo |

## 4. Ejemplo práctico relacionado con DAW

Proyecto de una web de tareas. En `main` están los commits B (añade la página
«Acerca de») y C (corrige el pie de página). En la rama `login` están D (crea
el formulario de inicio de sesión) y E (muestra el error en pantalla). La rama
`login` ya está probada y toca fusionarla en `main`.

```bash
# Fusión sin conflictos: el caso más habitual
$ git checkout main
Already on 'main'                                # ya estaba situada en main

$ git merge login
Merge made by the 'ort' strategy.                # (1) estrategia usada por Git
 login.php | 34 ++++++++++++++++++++++++++++++++++  # (2) archivos tocados
 1 file changed, 34 insertions(+)                # (3) resumen de líneas
```

La salida explica tres cosas: qué estrategia usó Git para unir los cambios
(`ort`), qué archivos entraron en la fusión y cuántas líneas se añadieron o
borraron. Si el formulario hubiera tocado también el pie de página, la misma
línea habría aparecido en las dos ramas y la salida cambiaría:

```bash
$ git merge login
Auto-merging pie.php                             # Git intenta fusionar solo
CONFLICT (content): Merge conflict in pie.php    # las mismas líneas cambiaron
Automatic merge failed; fix conflicts and then commit the result.
# El merge quedó A MEDIAS: hay que resolver y terminar con git commit.
```

Mientras el conflicto está abierto, `git status` marca el archivo como sin
resolver:

```bash
$ git status
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   pie.php
```

*Estas salidas son ilustrativas y no se han ejecutado en esta sesión: se
describen a partir de la documentación enlazada en §11.*

## 5. Código pequeño comentado

Así se ve un conflicto dentro del archivo. Git usa el estilo del programa
`merge` de RCS, con dos bloques y un separador:

```text
<<<<<<< HEAD:pie.php              # (1) versión de la rama donde estoy: main
  $anio = date("Y");             #     main pone el año actual
=======                          # (2) separador que añade Git
  $anio = 2026;                  # (3) versión que trae la rama login
>>>>>>> login:pie.php            # (4) fin del bloque en conflicto
```

Las tres líneas de marca se borran a mano y se deja el contenido decidido. Si
interesan las dos cosas (el año actual por defecto), la resolución sería
`$anio = date("Y");` y la marca de la rama `login` desaparece. Después:
`git add pie.php` y `git commit`.

Después de resolver, conviene comprobar la historia resultante:

```bash
git log --oneline --graph -6   # (1) historial resumido con gráfico
# *   9f2c1ab (HEAD -> main) Merge branch 'login'   # (2) commit de fusión (M)
# |\
# | * e5d3a20 (login) Muestra el error en pantalla    # (3) commit E
# | * b7a4e01 Crea el formulario de inicio de sesión  # (4) commit D
# * | c3d2f11 Corrige el pie de página                # (5) commit C
# * | a1b0c99 Añade la página "Acerca de"             # (6) commit B
# |/
# * 58ac0d3 Estructura inicial del proyecto           # (7) ancestro común (A)
```

El grafo muestra lo esencial: el commit de fusión (2) tiene **dos padres**, C
(5) y E (3), y por eso la historia se abre en forma de bifurcación. La línea
vertical del commit E retrocede hasta el ancestro común A (7).

## 6. Diagrama (Mermaid)

```mermaid
flowchart TD
  A["main: A─B─C"] --> M{"git merge login<br/>(ejecutado desde main)"}
  B["login: A─D─E"] --> M
  M --> C["Buscar el ancestro común: A<br/>git merge-base main login"]
  C --> D["Fusión a tres bandas:<br/>A vs B─C y A vs D─E"]
  D --> E{¿Las dos ramas tocaron<br/>las mismas líneas?}
  E -->|No| F["Nueva instantánea +<br/>commit de fusión M"]
  E -->|Sí| G["Conflicto: Git se para<br/>y deja marcas en el archivo"]
  G --> H["Edito, git add y git commit"]
  H --> F
  F --> I["main queda en M<br/>con dos padres: C y E"]
```

```mermaid
sequenceDiagram
    participant Dev as Desarrolladora
    participant Git as Git
    Dev->>Git: git checkout main
    Git-->>Dev: Already on 'main'
    Dev->>Git: git merge login
    Git-->>Git: busca el ancestro común (A)
    Git-->>Dev: Auto-merging pie.php
    Git-->>Dev: CONFLICT (content): Merge conflict in pie.php
    Dev->>Dev: edita el archivo y borra las marcas
    Dev->>Git: git add pie.php
    Dev->>Git: git commit
    Git-->>Dev: [main 9f2c1ab] Merge branch 'login'
```

> Los diagramas explican el proceso completo: el primero muestra el camino de
> los commits y el segundo, el diálogo de comandos y respuestas entre la
> desarrolladora y Git durante un conflicto.
>
> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **Merge ≠ [Rebase](rebase.md)**: merge **añade** un commit de fusión y deja
  intactos los commits anteriores; rebase **reescribe** los commits de tu rama
  para colocarlos en línea recta sobre la otra rama.
- **Merge ≠ pull**: `git pull` es un atajo que trae los cambios del remoto
  (`git fetch`) y los fusiona. Merge es la operación de fondo; pull, el mando a
  distancia.
- **Commit de fusión ≠ commit normal**: el de fusión tiene **dos padres**; un
  commit normal tiene uno. Por eso la historia se bifurca.
- **Conflicto ≠ error**: un conflicto es Git pidiendo una decisión sobre una
  línea que las dos ramas cambiaron. El código no está roto; está sin decidir.
- **Avance rápido ≠ fusión verdadera**: en el avance rápido Git solo mueve el
  puntero y no crea commit, así que no hay bifurcación que dejar registrada.

## 8. Errores frecuentes

- **Hacer `git add .` sin revisar qué estaba en conflicto**: marca como
  resueltos archivos que ni has abierto, con las marcas dentro todavía. Mira
  antes `git status` y añade archivo por archivo.
- **Resolver quedándose con el bloque entero de un lado**: borras el trabajo de
  la otra rama sin querer. La documentación lo deja claro: *"Git cannot randomly
  pick one side over the other, and asks you to resolve it by leaving what both
  sides did to that area"* ([git-merge](https://git-scm.com/docs/git-merge)).
  Decide el contenido final, no el ganador.
- **Cancelar un conflicto con `git reset --hard`**: tira también tus cambios
  locales sin guardar. Para abandonar la fusión está `git merge --abort`, que la
  documentación describe como *"equivalent to git reset --merge"*
  ([git-merge](https://git-scm.com/docs/git-merge)).
- **Olvidar el `git commit` después de resolver**: el merge se queda a medias,
  con el commit de fusión pendiente, y cada comando nuevo insiste en ello.
  Termina siempre la fusión.
- **Fusionar con cambios sin confirmar en el working tree**: Git se detiene sin
  hacer nada si esos cambios pisan archivos que la fusión necesita actualizar
  (*"git pull and git merge will stop without doing anything when local
  uncommitted changes overlap with files that git pull/git merge may need to
  update"*, [git-merge](https://git-scm.com/docs/git-merge)). Guarda con
  `git commit` o aparta con `git stash` antes de fusionar.
- **Mezclar el commit de fusión con arreglos de código**: si al resolver
  aprovechas para cambiar otra cosa, queda mezclado en el commit de fusión y es
  difícil de deshacer. Haz los arreglos en un commit aparte.

## 9. Tres preguntas de repaso

1. ¿Qué es el ancestro común y para qué lo busca Git antes de fusionar?
2. ¿Cómo se distingue un commit de fusión de un commit normal en el historial?
3. ¿Qué hace Git cuando las dos ramas han cambiado las mismas líneas y qué
   tienes que hacer tú?

### Respuestas

1. Es el último commit que las dos ramas tienen en común, el punto desde el que
   cada una siguió su camino. Git lo usa como referencia para la fusión a tres
   bandas: compara el ancestro con cada punta y así sabe qué aportó cada lado
   sin confundir un cambio con una desaparición.
2. Por sus dos padres: el commit de fusión apunta a la punta de la rama que
   recibía y a la de la rama que se incorporó. En `git log --graph` se ve como
   un commit con dos líneas que entran por arriba y salen por abajo.
3. Se para y marca el archivo con los dos bloques en conflicto y el separador,
   sin elegir ninguno por ti. Tienes que editar el archivo, dejar el contenido
   correcto, borrar las marcas, hacer `git add` y terminar con `git commit`.

## 10. Términos relacionados

- [Rebase](rebase.md) — la otra forma de juntar ramas: reescribe la historia en
  lugar de conservarla.
- [Merge vs Rebase](merge-vs-rebase.md) — comparativa de las dos operaciones
  sobre el mismo ejemplo.
- [CI/CD](ci-cd.md) — los merges son el punto donde se comprueba el código
  recién unido.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: rama, commit, ancestro común, avance
rápido, conflicto.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas en esta sesión (textos comprobados literalmente):
  - [git-merge — documentación de referencia](https://git-scm.com/docs/git-merge):
    descripción de la orden, secciones *TRUE MERGE* (commit con dos padres),
    *FAST-FORWARD MERGE*, *PRE-MERGE CHECKS*, *HOW CONFLICTS ARE PRESENTED*
    (estilo de los marcadores) y las opciones `--no-ff`, `--ff-only` y
    `--abort`.
  - [Pro Git (ES) — Procedimientos básicos para ramificar y fusionar](https://git-scm.com/book/es/v2/Ramificaciones-en-Git-Procedimientos-Básicos-para-Ramificar-y-Fusionar):
    la fusión a tres bandas, el commit con más de un padre y el avance rápido.
- Límites:
  - **No se ha ejecutado ningún comando de Git en esta sesión.** Las salidas de
    las secciones 4 y 5 son transcripciones verosímiles de lo que muestra Git,
    escritas a partir de la documentación; no son capturas reales.
  - Los hashes, los nombres de archivo (`pie.php`, `login.php`) y los IDs de
    commit (A, B, C, D, E) son **inventados** para el ejemplo.
  - No se ha probado la resolución de un conflicto real ni el comportamiento
    exacto de la estrategia `ort`; la ficha solo describe lo que documentan las
    fuentes.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->