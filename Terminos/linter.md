---
termino: Linter
fecha_creacion: 2026-10-06
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [calidad-codigo, herramientas, javascript, php, estilo, analisis-estatico]
---

# Linter

## 1. Definición breve

Un **linter** es una herramienta que analiza el código fuente **sin ejecutarlo**
(análisis estático) y avisa de lo que incumple una lista de reglas: errores que
todavía no han fallado, malas prácticas y problemas de estilo. Resuelve un
problema concreto: una parte de los fallos y de las discusiones de equipo se
detectan leyendo el código, no probándolo.

El nombre viene de *lint*, la «pelusa» que suelta la tela: la herramienta quita
la pelusa del código. El lint original era un programa para el lenguaje C, de
finales de los años setenta, que avisaba de construcciones sospechosas aunque el
compilador las aceptara.

## 2. Explicación paso a paso

1. Instalas el linter del lenguaje en el que trabajas: ESLint para JavaScript,
   PHP_CodeSniffer para PHP, Ruff para Python, Stylelint para CSS.
2. Creas el archivo de configuración del proyecto. Ahí se declaran las **reglas**
   y su nivel: `error` (la comprobación falla) o `warn` (avisa, pero no falla).
3. Empiezas con un conjunto pequeño de reglas, normalmente una guía de estilo
   conocida más unas pocas reglas propias. Cada regla se entiende como una
   pregunta concreta sobre el código: «¿está definida esta variable?», «¿lleva
   punto y coma esta línea?».
4. Ejecutas el linter: desde el editor (subrayado mientras escribes), desde la
   terminal (`npx eslint .`) o desde el pipeline de [CI/CD](ci-cd.md).
5. El linter convierte cada archivo en un árbol de sintaxis y lo recoce
   comprobando regla por regla. Nunca ejecuta tu programa: por eso detecta
   cosas que un fallo en tiempo de ejecución mostraría demasiado tarde.
6. Lees el informe. Cada línea indica el archivo, la línea, la regla y la
   severidad; el texto exacto depende del formateador de salida que elijas.
7. Corriges a mano los errores reales. Las reglas de estilo ofrecen arreglo
   automático con la opción `--fix`.
8. Revisas los cambios que ha hecho `--fix` antes de confirmarlos: nadie debe
   publicar en el repositorio un diff que no ha mirado.
9. Ajustas la configuración con el tiempo: añades reglas, desactivas las que
   molestan y dejas escrito por qué, para que el siguiente entienda el criterio.

**Idea clave:** la documentación de ESLint describe la herramienta en los mismos
términos: *«ESLint is a configurable JavaScript linter. It helps you find and fix
problems in your JavaScript code. Problems can be anything from potential runtime
bugs, to not following best practices, to styling issues»*
([Core Concepts](https://eslint.org/docs/latest/use/core-concepts/)). Sobre las
reglas añade que *«a rule validates if your code meets a certain expectation»*, y
sobre los arreglos automáticos, que *«Fixes safely correct the violation without
changing application logic»*.

## 3. Para qué sirve y cuándo se utiliza

Sirve para:

- Detectar errores **antes de ejecutar**: una variable sin definir, un `==`
  donde hacía falta comparar valor y tipo, una llave que no cierra.
- Que todo el equipo escriba con el mismo estilo, sin discutir el formato en cada
  revisión de código.
- Hacer de red de seguridad automática: el linter se ejecuta solo en cada cambio
  y avisa de lo que se ha colado.
- Aprender detalles del lenguaje: muchos avisos explican la regla que se está
  incumpliendo y enlazan la razón.

Se usa cuando:

- Terminas un cambio y quieres comprobarlo antes de entregarlo.
- Te incorporas a un proyecto ajeno: ejecutar el linter muestra en segundos si el
  código sigue sus convenciones.
- Configuras el pipeline de CI/CD: el paso del linter es de los más rápidos y de
  los que información da por minuto.

Herramientas frecuentes por lenguaje:

| Lenguaje o tipo de archivo | Herramienta |
| --- | --- |
| JavaScript y TypeScript | [ESLint](https://eslint.org/docs/latest/use/) |
| CSS | [Stylelint](https://stylelint.io/) |
| PHP | [PHP_CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer) |
| Python | [Ruff](https://docs.astral.sh/ruff/) |

Dónde se suele ejecutar:

| Momento | Cómo se ejecuta |
| --- | --- |
| Mientras escribes | Extensión del editor (subraya el problema) |
| Antes de confirmar | Terminal o tarea del proyecto |
| En cada push | Paso del pipeline de CI/CD |

## 4. Ejemplo práctico relacionado con DAW

Contexto: una web de tienda con el front-end en JavaScript. En la práctica de
clase, el archivo `carrito.js` calcula el total del pedido y aplica el cupón de
descuento. Tiene tres problemas que el equipo quiere ver antes de entregar: una
función que no está definida, un `==` que compara número y cadena, y una variable
que se declara y no se usa.

Comando y salida del linter (formato `stylish`, el de por defecto; esta salida es
ilustrativa y **no se ha ejecutado** en esta reescritura):

```bash
npx eslint carrito.js
```

```text
/practicas/tienda/js/carrito.js
  11:5   error    'calcularEnvio' is not defined         no-undef
  19:12  error    Expected '===' and instead saw '=='    eqeqeq
  24:7   warning  'temporal' is assigned a value but never used  no-unused-vars

✖ 3 problems (2 errors, 1 warning)
```

Resultado esperado después de corregir: la ejecución termina sin problemas
(`✖ 0 problems`) y el comportamiento de la página no cambia, salvo que el
descuento ahora compara valores del mismo tipo. El error `no-undef` es el
interesante: habría provocado un fallo en el navegador del usuario en cuanto
alguien llegara a esa línea.

## 5. Código pequeño comentado

Configuración actual de ESLint (configuración plana, `eslint.config.js`):

```javascript
export default [
  {
    files: ["**/*.js"],        // a qué archivos se aplican estas reglas
    rules: {
      "no-undef": "error",     // usar algo que no está definido rompe el programa
      "no-unused-vars": "warn", // declarar y no usar distrae al lector
      eqeqeq: "error",         // obliga a === para comparar valor y tipo
    },
  },
];
```

Y cómo se ejecuta desde la terminal del proyecto:

```bash
npx eslint .          # lista los problemas encontrados
npx eslint . --fix    # arregla solo las reglas que tienen arreglo automático
```

Cada regla se puede ajustar con opciones. Por ejemplo, exigir punto y coma al
final de cada sentencia se escribiría `semi: ["error", "always"]`, donde el
primer elemento es la severidad y el segundo la opción concreta de la regla.

## 6. Diagrama (Mermaid)

El bucle de trabajo con un linter:

```mermaid
flowchart TD
  A[Escribo o cambio código] --> B[El linter recorre el árbol de sintaxis]
  B --> C{¿Incumple alguna regla?}
  C -->|Sí, severidad error| D[Corrijo yo a mano]
  C -->|Sí, solo estilo| E["--fix lo corrige solo"]
  C -->|No| F[Comprobación en verde]
  E --> G[Reviso el diff antes de confirmar]
  G --> B
  D --> B
  F --> H[Subo el código al repositorio]
```

Los tres lugares donde se ejecuta la misma comprobación:

```mermaid
flowchart LR
  R[Mismas reglas del proyecto] --> A1[Editor del desarrollador]
  R --> A2[Terminal antes de confirmar]
  R --> A3[Pipeline de CI/CD en cada push]
  A1 -->|"avisa mientras escribe"| F1[Corrección inmediata]
  A2 -->|"informe completo"| F1
  A3 -->|"impide avanzar con errores"| F1
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian, en
> GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **Linter ≠ formateador**: el formateador (por ejemplo Prettier) reescribe el
  archivo entero con un estilo único y decide por ti cómo queda cada línea. El
  linter no decide el estilo: comprueba reglas y avisa. Los dos se complementan y
  suelen usarse juntos.
- **Linter ≠ compilador**: el compilador rechaza el código que no puede
  traducirse a máquina. El linter revisa código que compila y se ejecuta, pero
  que está mal escrito o encierra un error probable.
- **Linter ≠ pruebas automáticas**: las pruebas ejecutan el programa y comprueban
  que hace lo que debe. El linter solo lee la forma del código; una regla como
  `eqeqeq` avisa de un riesgo, no demuestra que el cálculo sea correcto.
- **Linter ≠ [Refactorización](refactorizacion.md)**: el linter avisa de lo que
  incumple; la refactorización es el cambio de estructura que haces tú para que
  el código se entienda mejor. El linter puede señalar el sitio, pero no
  reorganiza el diseño.
- **Linter ≠ analizador de tipos**: herramientas como el compilador de TypeScript
  comprueban los tipos de los datos en todo el programa. Un linter puede usar ese
  análisis, pero sus reglas se definen una a una en la configuración.

## 8. Errores frecuentes

- **Activar todas las reglas desde el primer día**: pasa que el informe trae
  cientos de avisos, nadie lo lee y la herramienta deja de servir. Empieza con un
  conjunto pequeño y ve añadiendo reglas cuando el equipo las entienda.
- **Ignorar los avisos de estilo «porque no rompen nada»**: el ruido continuo de
  avisos sin mirar hace que tampoco se miren los errores reales que van mezclados
  en el mismo informe.
- **Usar `--fix` sin revisar el diff**: el arreglo automático corrige el estilo
  sin cambiar la lógica, pero sigue siendo un cambio en el repositorio. Confirma
  los cambios después de haberlos leído.
- **Copiar la configuración de otro proyecto tal cual**: las reglas ajenas
  asumen convenciones que tu código quizá no cumple ni necesita. Revisa qué
  activas y por qué.
- **Confiar en que el linter garantiza que el código funciona**: el linter no
  ejecuta el programa. La corrección la demuestran las pruebas automáticas; el
  linter reduce una clase concreta de problemas.
- **Silenciar un aviso con un comentario de desactivación y no volver a mirarlo**:
  cada desactivación debe tener un motivo escrito al lado, o se convierte en
  basura que nadie se atreve a quitar.

## 9. Tres preguntas de repaso

1. ¿Qué diferencia hay entre un linter y un formateador?
2. ¿Qué tipo de problema no puede detectar un linter?
3. ¿Por qué conviene empezar con pocas reglas en lugar de activar todas?

### Respuestas

1. El linter comprueba el código contra una lista de reglas configurables y avisa
   de lo que se incumple, con distintos niveles de severidad. El formateador, en
   cambio, reescribe el archivo aplicando un estilo único y decide por su cuenta
   cómo debe quedar cada línea.
2. No puede detectar que la lógica haga lo correcto, porque no ejecuta el
   programa. Puede avisar de síntomas de error, como usar una variable sin
   definir o comparar con `==`, pero la comprobación de que el resultado es el
   esperado corresponde a las pruebas automáticas.
3. Un informe con cientos de avisos se aprende a ignorar. Con pocas reglas, cada
   aviso se lee y se corrige; cuando el equipo las tiene asumidas se añaden más,
   y el crecimiento no degrada la calidad del informe.

## 10. Términos relacionados

- [Refactorización](refactorizacion.md) — el cambio de estructura que haces para
  limpiar el código que el linter u otra revisión te ha señalado.
- [CI/CD](ci-cd.md) — el paso del linter se ejecuta solo en cada cambio gracias a
  la integración continua.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: formateador, análisis estático, pruebas
automáticas.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (comprobadas el 2026-12-01):
  - [ESLint — Core Concepts](https://eslint.org/docs/latest/use/core-concepts/):
    definición de linter, de regla y de los arreglos automáticos (`--fix`).
  - [ESLint — Command Line Interface Reference](https://eslint.org/docs/latest/use/command-line-interface):
    ejecución desde la terminal.
  - Guías y repositorios de herramientas conservados de la versión anterior:
    [PHP_CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer),
    [Ruff](https://docs.astral.sh/ruff/), [Stylelint](https://stylelint.io/) y
    [Prettier](https://prettier.io/docs/index.html), usados para el contraste con
    el formateador.
- Límites:
  - No se ha ejecutado ESLint ni ningún otro linter en esta sesión: la salida de
    la sección 4 es una reconstrucción del formato típico, no una ejecución real.
  - La afirmación de que un linter no puede detectar que la lógica sea correcta
    es inferencia propia: se deduce de que el análisis es estático y se basa en
    reglas, y de que la documentación de ESLint no enumera lo que no detecta.
  - La nota histórica sobre el programa `lint` para C procede de referencias
    generales; no se ha contrastado con una fuente primaria en esta reescritura.
  - La sintaxis de `eslint.config.js` corresponde a la configuración plana actual;
    los proyectos antiguos usaban `.eslintrc.json` o `.eslintrc`.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->