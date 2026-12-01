---
termino: Diferencia entre package.json y package-lock.json
fecha_creacion: 2026-10-20
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [node, npm, dependencias, lockfile, proyecto, reproducibilidad]
---

# Diferencia entre package.json y package-lock.json

## 1. Definición breve

**`package.json`** es el **manifiesto** del proyecto: dice cómo se llama, qué
scripts tiene y qué dependencias quiere, escritas como **rangos** de versión
(por ejemplo `^4.18.0`, «compatible con 4.18.0»).

**`package-lock.json`** es la **foto exacta** de la instalación: registra las
versiones concretas que se instalaron, de dónde salió cada paquete y su huella
de integridad, para que cualquier equipo obtenga el mismo árbol de paquetes.

El problema que resuelven juntos es el «en mi máquina funciona»: sin el lock,
dos instalaciones del mismo proyecto pueden acabar con versiones distintas de
las mismas librerías.

> Nota de nombre: npm viene de **Node Package Manager**, el gestor de paquetes
> de Node.js. *Lock* significa «cerrojo»: el archivo cierra (fija) lo que se
> instaló.

## 2. Explicación paso a paso

1. Creas el manifiesto con `npm init` (o a mano). Guarda el nombre, la versión,
   los scripts y los bloques `dependencies` y `devDependencies`.
2. Instalas una dependencia: `npm install express`. npm lee `package.json`,
   busca en el registro una versión que cumpla el rango pedido y la descarga.
3. npm resuelve también las dependencias de esas dependencias (las transitivas)
   hasta completar el árbol entero de paquetes.
4. Al terminar, npm **genera o actualiza** `package-lock.json` con el resultado
   exacto: no se escribe a mano.
5. Guardas los dos archivos en el repositorio. El lock está pensado para eso.
6. Otra persona clona el repositorio y ejecuta `npm ci`: instala justo lo que
   dice el lock, sin volver a resolver nada.
7. Si alguien cambia una dependencia con `npm install`, el lock se actualiza y el
   cambio aparece en el *diff* del repositorio.
8. En la integración continua se usa `npm ci`: si el lock y el manifiesto no
   encajan, falla en vez de reescribir el lock.

**Idea clave:** la documentación de npm lo resume en una frase: *"package-lock.json
is automatically generated for any operations where npm modifies either the
node_modules tree, or package.json. It describes the exact tree that was
generated, such that subsequent installs are able to generate identical trees,
regardless of intermediate dependency updates"* («se genera automáticamente para
cualquier operación en la que npm modifica el árbol de node_modules o
package.json; describe el árbol exacto que se generó, de modo que las
instalaciones siguientes puedan generar árboles idénticos, aunque haya habido
actualizaciones intermedias»)
([package-lock.json](https://docs.npmjs.com/cli/v10/configuring-npm/package-lock-json)).

Y sobre su utilidad principal: *"Describe a single representation of a
dependency tree such that teammates, deployments, and continuous integration are
guaranteed to install exactly the same dependencies"* («describe una única
representación del árbol de dependencias, de modo que el equipo, los despliegues
y la integración continua instalen exactamente las mismas dependencias»).

## 3. Para qué sirve y cuándo se utiliza

- `package.json` sirve para **declarar** el proyecto: nombre, versión, scripts
  (`dev`, `start`, `test`) y dependencias con rangos de versión.
- `package.json` es el archivo que lees para saber **qué usa** el proyecto y
  para añadir o quitar dependencias con `npm install` / `npm uninstall`.
- `package-lock.json` sirve para **repetir** una instalación idéntica en otro
  ordenador, en un servidor o en la integración continua.
- `package-lock.json` sirve para **revisar** cambios de dependencias en un
  *diff*: si alguien actualiza una librería, se ve la versión exacta que entró.
- Se usan **juntos** en cualquier proyecto con npm: el manifiesto para la
  intención, el lock para el resultado.

Comparación directa:

| Aspecto | `package.json` | `package-lock.json` |
|---|---|---|
| Qué contiene | Intención: rangos (`^4.18.0`) | Resultado: versiones exactas (`4.18.2`) |
| Versiones | Rangos compatibles | Una versión fija por paquete |
| Se edita a mano | Sí, es el manifiesto del proyecto | No, lo genera npm |
| Se sube al repositorio | Sí | Sí |
| Quién lo produce | La persona que desarrolla | npm, en cada instalación |
| Dónde actúa | Al resolver (`npm install`) | Al instalar (`npm ci`) |

## 4. Ejemplo práctico relacionado con DAW

Una mini API de tareas con Express. El manifiesto pide una versión compatible:

```json
{
  "name": "tareas-daw",
  "version": "1.0.0",
  "scripts": { "dev": "node server.js" },
  "dependencies": { "express": "^4.18.0" }
}
```

El lock guarda lo que se instaló de verdad (aquí resumido, con una sola entrada;
un lock real contiene todas las del árbol):

```json
{
  "name": "tareas-daw",
  "lockfileVersion": 3,
  "packages": {
    "node_modules/express": {
      "version": "4.18.2",
      "resolved": "https://registry.npmjs.org/express/-/express-4.18.2.tgz"
    }
  }
}
```

Lo que muestra cada parte: `"express": "^4.18.0"` es una petición, cualquier
4.x desde 4.18.0 sirve; `"version": "4.18.2"` es un hecho, esa es la que quedó
instalada; `resolved` dice de dónde se descargó el paquete; y en el lock real
aparece además `integrity`, un hash que comprueba que el paquete descargado es
exactamente el esperado.

Al instalar, npm informa del resultado y del lock actualizado:

```bash
$ npm install express
added 58 packages, and audited 59 packages in 3s
found 0 vulnerabilities
```

*Este proyecto y sus salidas son un ejemplo no ejecutado en esta sesión: se
describen a partir de la documentación enlazada en §11. Las versiones de Express
son las de una distribución real, pero el número de paquetes puede variar.*

## 5. Código pequeño comentado

```bash
npm init -y                 # (1) crea package.json con valores por defecto
npm install express         # (2) añade express al manifiesto (rango ^4.x)
                            #     y crea/actualiza package-lock.json
npm ci                      # (3) instala EXACTAMENTE lo que dice el lock
                            #     y nunca escribe en package.json ni en el lock
```

Qué hace cada uno con los dos archivos, que es la diferencia que importa:

- `npm install`: **puede cambiar** el lock si las versiones permitidas por los
  rangos han cambiado en el registro desde la última vez.
- `npm ci`: es más estricto. La documentación dice que *"The project must have
  an existing package-lock.json or npm-shrinkwrap.json"* y que *"If dependencies
  in the package lock do not match those in package.json, npm ci will exit with
  an error, instead of updating the package lock"*
  ([npm ci](https://docs.npmjs.com/cli/v10/commands/npm-ci)). Es decir: si no
  encajan, falla; no los arregla.
- `npm ci` también borra `node_modules` antes de empezar (*"If a node_modules is
  already present, it will be automatically removed before npm ci begins its
  install"*) y solo permite instalar proyectos enteros, no paquetes sueltos
  (*"npm ci can only install entire projects at a time"*).

Por eso `npm ci` es la orden de los flujos automáticos (véase
[CI/CD](ci-cd.md)) y `npm install` la del día a día.

## 6. Diagrama (Mermaid)

```mermaid
flowchart LR
  subgraph M["package.json: el manifiesto (intención)"]
    M1["express: ^4.18.0<br/>(rango permitido)"]
  end
  subgraph L["package-lock.json: la foto exacta (resultado)"]
    L1["express: 4.18.2<br/>URL + hash de integridad"]
  end
  M1 -->|"npm install resuelve<br/>y escribe el lock"| L1
  L1 -->|"npm ci instala<br/>tal cual, sin resolver"| N["node_modules idéntico<br/>en todos los equipos"]
```

```mermaid
sequenceDiagram
    participant Dev as Desarrolladora
    participant NPM as npm
    participant Reg as Registro npm
    participant Disk as node_modules/
    Dev->>NPM: npm install express
    NPM->>Reg: busca una versión que cumpla ^4.18.0
    Reg-->>NPM: 4.18.2
    NPM->>Disk: descarga express 4.18.2 y sus dependencias
    NPM->>NPM: escribe package-lock.json con el árbol exacto
    Note over Dev,Reg: Otra persona, otro día
    Dev->>NPM: npm ci
    NPM->>NPM: lee el lock; si no encaja con package.json, falla
    NPM->>Disk: borra node_modules y reinstala lo que dice el lock
```

> El primer diagrama muestra la relación entre los dos archivos: el manifiesto
> pide, el lock fija, `npm ci` reproduce. El segundo muestra quién hace qué
> durante una instalación y durante una instalación limpia.
>
> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **`package.json` ≠ `package-lock.json`**: el primero pide con rangos y lo
  escribes tú; el segundo fija lo que se instaló exactamente y lo genera npm.
- **`package-lock.json` ≠ `node_modules/`**: el lock es la **receta** (texto que
  se versiona); `node_modules` son los **archivos instalados** en disco, que no
  se suben al repositorio y se pueden borrar y regenerar.
- **`package-lock.json` ≠ `npm-shrinkwrap.json`**: tienen el mismo formato, pero
  el shrinkwrap sí se puede publicar. La documentación aclara que *"If both
  package-lock.json and npm-shrinkwrap.json are present in the root of a
  project, npm-shrinkwrap.json will take precedence and package-lock.json will
  be ignored"*
  ([package-lock.json](https://docs.npmjs.com/cli/v10/configuring-npm/package-lock-json)).
- **Rango con `^` ≠ versión exacta**: `^4.18.0` acepta cualquier 4.x desde
  4.18.0; `4.18.2` es una sola versión. La documentación de `package.json`
  describe `^version` como *"Compatible with version"*
  ([package.json](https://docs.npmjs.com/cli/v10/configuring-npm/package-json)).
- **Lock ≠ archivo de configuración**: no cambia el comportamiento del proyecto;
  describe la instalación. La configuración vive en `package.json`, en scripts o
  en archivos como `.npmrc`.

## 8. Errores frecuentes

- **Añadir `package-lock.json` al `.gitignore`**: cada persona resuelve versiones
  distintas y aparecen fallos que solo pasan en una máquina. El lock existe
  justo para evitar eso y la documentación dice que está pensado para
  commitirse (*"This file is intended to be committed into source
  repositories"*).
- **Editar el lock a mano**: se desincroniza del manifiesto y de lo que hay en
  disco. Los cambios se hacen con `npm install` y npm reescribe el lock.
- **Borrar el lock para «arreglar» un conflicto de Git**: pierdes la garantía de
  instalación idéntica. Prueba antes `npm install`, revisa el resultado y ejecuta
  las pruebas antes de confirmar.
- **Usar `npm install` en la integración continua en lugar de `npm ci`**:
  `npm install` puede mover versiones dentro de los rangos; `npm ci` busca una
  instalación repetible y falla si el lock no encaja con el manifiesto.
- **Subir `node_modules/` al repositorio**: pesa muchísimo y duplica lo que ya
  dice el lock. Se ignora en `.gitignore` y se regenera con `npm ci`.
- **Pensar que el lock instala**: el lock describe; quien instala es
  `npm ci` o `npm install`. Sin una de las dos órdenes, `node_modules` no
  aparece.

## 9. Tres preguntas de repaso

1. ¿Cuál de los dos archivos pide versiones con rangos y cuál guarda la versión
   exacta?
2. ¿Por qué conviene subir `package-lock.json` al repositorio?
3. ¿Qué hace `npm ci` si `package.json` y el lock no están de acuerdo?

### Respuestas

1. `package.json` pide con rangos (por ejemplo `^4.18.0`, que acepta cualquier
   4.x desde 4.18.0). `package-lock.json` guarda la versión exacta que quedó
   instalada (por ejemplo 4.18.2), además del origen (`resolved`) y la huella
   (`integrity`).
2. Para que todas las personas, los despliegues y la integración continua
   instalen el mismo árbol de dependencias. Sin el lock, cada instalación
   resuelve dentro de los rangos permitidos y puede acabar con versiones
   distintas, con fallos que solo aparecen en algunos equipos.
3. Falla con un error y no modifica el lock: es lo que dicen las fuentes
   enlazadas. `npm install`, en cambio, puede actualizarlo; por eso `npm ci` es
   la orden de los flujos automáticos, donde se quiere una instalación
   repetible y no una resolución nueva.

## 10. Términos relacionados

- [CI/CD](ci-cd.md) — los flujos automáticos usan el lock con `npm ci` para
  instalar siempre lo mismo.
- [Linter](linter.md) — otra herramienta automática que se apoya en la
  configuración del proyecto.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: npm, Node.js, semver, dependencia
transitiva.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas en esta sesión (textos comprobados literalmente):
  - [npm Docs — package.json](https://docs.npmjs.com/cli/v10/configuring-npm/package-json):
    `dependencies` como objeto que asigna un nombre de paquete a un rango de
    versión, y el significado de `^version` («compatible con»).
  - [npm Docs — package-lock.json](https://docs.npmjs.com/cli/v10/configuring-npm/package-lock-json):
    generación automática, árbol exacto reproducible, commitirse en el
    repositorio, diferencia con `npm-shrinkwrap.json` y los campos `resolved` e
    `integrity`.
  - [npm Docs — npm ci](https://docs.npmjs.com/cli/v10/commands/npm-ci):
    exigencia de lock previo, error si no encaja con `package.json`, borrado de
    `node_modules` e instalación solo de proyectos completos.
- Límites:
  - **No se ha ejecutado npm en esta sesión**: los comandos, los archivos y las
    salidas son ejemplos tomados de la documentación enlazada, no resultados
    reales de una terminal.
  - El fragmento del lock está **resumido**: un lock real incluye todas las
    entradas del árbol, con `integrity` y más campos.
  - La documentación consultada es la de npm v10; el número de versión del lock
    (`lockfileVersion`) depende de la versión de npm que lo generó.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->