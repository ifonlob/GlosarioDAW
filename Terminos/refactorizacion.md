---
termino: Refactorización
fecha_creacion: 2026-10-06
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [calidad-codigo, codigo-limpio, herramientas, git]
---

# Refactorización

## 1. Definición breve

**Refactorizar** es cambiar la estructura interna de un programa para que se
entienda mejor y sea más barato de modificar, **sin cambiar lo que hace**. El
comportamiento observable se mantiene igual; lo que cambia es cómo está montado
por dentro. Resuelve un problema real: el software que se amplía sin orden se
vuelve cada vez más difícil de tocar, y cada cambio tarda más que el anterior.

El término extiende la palabra del inglés *refactoring*. Martin Fowler lo define
como sustantivo y como verbo: *«a change made to the internal structure of
software to make it easier to understand and cheaper to modify without changing
its observable behavior»*.

## 2. Explicación paso a paso

1. Comprueba que el código funciona y que tienes alguna forma rápida de
   comprobarlo: pruebas automáticas o una secuencia manual de pasos repetibles.
   Sin esa red, ningún paso posterior es verificable.
2. Busca la señal de que algo está mal diseñado. Esa señal se llama **code
   smell**: *«a surface indication that usually corresponds to a deeper problem in
   the system»* (Martin Fowler, [Code Smell](https://martinfowler.com/bliki/CodeSmell.html)).
   Un método larguísimo o mucho código repetido son olores típicos.
3. Elige **una** refactorización del catálogo y hazla: extraer un método,
   renombrar una variable, eliminar una duplicación. Una sola, y pequeña.
4. Aplica el cambio paso a paso, con el editor o la herramienta de tu lenguaje,
   y no dejes el proyecto a medias: el sistema tiene que seguir funcionando
   completo después de cada transformación.
5. Ejecuta las pruebas o repites la secuencia manual. Si el comportamiento es el
   mismo, el cambio es seguro; si no, deshaz ese paso.
6. Si algo se rompe y no sabes por qué, vuelve al último estado estable con Git.
   Un paso deshecho es un minuto perdido; un cambio grande deshecho, una tarde.
7. Repite desde el paso 3 tantas veces como haga falta. La secuencia de muchos
   cambios pequeños es la que produce una reestructuración grande sin riesgo.
8. Sepla la refactorización de la funcionalidad nueva. Cuando vayas a añadir una
   función, puedes refactorizar primero lo que estorba; luego añades la función.
   Nunca las dos cosas en el mismo paso.

**Idea clave:** la disciplina está en el tamaño de los pasos. refactoring.com lo
resume así: *«Its heart is a series of small behavior preserving
transformations. Each transformation (called a "refactoring") does little, but a
sequence of these transformations can produce a significant restructuring. Since
each refactoring is small, it's less likely to go wrong. The system is kept fully
working after each refactoring»* ([refactoring.com](https://refactoring.com/)).

## 3. Para qué sirve y cuándo se utiliza

Sirve para:

- Que el código sea legible por ti y por el resto del equipo: nombres que
  explican, funciones que hacen una sola cosa.
- Bajar el coste de ampliar el programa: si mañana cambia el IVA o la forma de
  guardar un pedido, se toca un sitio, no cinco repartidos.
- Preparar un cambio antes de hacerlo: refactorizar primero la zona que vas a
  tocar hace que añadir la funcionalidad sea más sencillo y con menos riesgo.
- Reducir el coste de las pruebas automáticas si los tests se mueven a código ya
  estructurado.

Se usa cuando:

- El código ya funciona y ahora quieres mejorar cómo está escrito.
- Un módulo cuesta entender y cada lectura se te va el doble de tiempo del que
  debería.
- Vas a añadir una funcionalidad nueva y el código actual te lo pone difícil.

La siguiente tabla separa actividades que se confunden con facilidad:

| Actividad | Qué cambia | Qué debe seguir igual | Señal de que va bien |
| --- | --- | --- | --- |
| Refactorizar | La estructura interna | El comportamiento observable | Las pruebas siguen en verde |
| Depurar | El código, para quitar un fallo | El comportamiento deseado | El fallo desaparece |
| Añadir funcionalidad | El comportamiento | — | La nueva función existe y se prueba |
| Formatear | La forma del texto | El comportamiento | El estilo es uniforme |

## 4. Ejemplo práctico relacionado con DAW

Contexto: la web de una pizzería tiene un `carrito.php` con una función
`finalizarPedido()` de unas 40 líneas que suma las líneas del pedido, aplica el
IVA, guarda el pedido en la base de datos y escribe HTML con `echo`. Funciona,
pero nadie se atreve a tocarla.

Secuencia de refactorización, en pasos pequeños:

```text
Paso 1. Extraer método: la suma pasa a calcularSubtotal($lineas).      Pruebas: verde.
Paso 2. Extraer método: el IVA pasa a aplicarIVA($subtotal).           Pruebas: verde.
Paso 3. Extraer método: el guardado pasa a guardarPedido($pedido).     Pruebas: verde.
Paso 4. Renombrar: finalizarPedido() -> completarPedido().            Pruebas: verde.
```

Resultado esperado: la página muestra exactamente lo mismo, con el mismo total y
el mismo pedido guardado; la diferencia es que el cálculo del IVA ahora vive en
una línea identificable y probada. Este ejemplo no se ha ejecutado: es una
ilustración de la secuencia de pasos, no un archivo comprobado.

## 5. Código pequeño comentado

Una refactorización clásica del catálogo: **Extraer método**
([catálogo de refactorizaciones](https://refactoring.com/catalog/)).

```php
<?php
// ANTES: una función con tres responsabilidades mezcladas
function finalizar($pedido) {
    $total = $pedido['subtotal'] * 1.21;   // calcula
    guardar($pedido);                      // guarda
    echo "Total: $total";                  // muestra
}

// DESPUÉS: la misma función, con cada responsabilidad en su sitio
function finalizar($pedido) {
    $total = calcularTotal($pedido['subtotal']); // 1. solo calcular
    guardar($pedido);                            // 2. solo guardar
    echo "Total: " . $total;                     // 3. solo mostrar
}

function calcularTotal($subtotal) {
    return $subtotal * 1.21;   // sin return devolvería null: bug silencioso
}
```

El cambio es pequeño a propósito: se ha movido una fórmula a un método con
nombre. Si algo fallara, el diff señala una sola línea como sospechosa.

## 6. Diagrama (Mermaid)

El ciclo de cada paso pequeño:

```mermaid
flowchart TD
  A[Código que funciona] --> B{¿Aparece un code smell?}
  B -->|No| Z[Sigo trabajando]
  B -->|Sí| C[Elijo UNA refactorización pequeña]
  C --> D[La aplico sin dejar el proyecto a medias]
  D --> E[Pruebo: ¿el comportamiento es el mismo?]
  E -->|Sí| F{¿Quedan más olores?}
  F -->|Sí| C
  F -->|No| G[Código más claro, mismo comportamiento]
  E -->|No| H[Deshago el paso con Git]
  H --> C
```

Por qué los pasos tienen que ser pequeños:

```mermaid
flowchart LR
  A1["Cambio grande de golpe"] -->|"¿qué parte rompió?"| B1["Fallo sin causa clara"]
  C1["Muchos cambios pequeños"] -->|"cada uno se prueba"| D1["Fallo con causa única"]
  D1 -->|"se deshace solo ese paso"| E1["Sistema estable"]
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian, en
> GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **Refactorización ≠ depurar**: depurar busca y quita el error que hace que el
  programa falle. Refactorizar parte de un programa que funciona y no altera su
  comportamiento; si al refactorizar algo falla, has encontrado un error, no has
  depurado a propósito.
- **Refactorización ≠ añadir funcionalidad**: si el programa hace algo nuevo, el
  comportamiento observable cambia y ya no es refactorización. Puedes refactorizar
  antes para preparar el cambio, pero son dos actividades separadas.
- **Refactorización ≠ optimizar**: optimizar busca que el programa vaya más
  rápido o gaste menos memoria. Puede implicar cambios de estructura, pero su
  criterio de éxito es una medida de rendimiento, no la claridad del código.
- **Refactorización ≠ reescribir desde cero**: reescribir tira el código y
  empieza otro; el riesgo es total y el comportamiento se renegocia entero.
  Refactorizar conserva el sistema funcionando en cada paso.
- **Refactorización ≠ [Linter](linter.md)**: el linter avisa de reglas que se
  incumplen y de arreglos de estilo. La refactorización es un cambio de
  estructura que decides y aplicas tú, con criterio de diseño.
- **Code smell ≠ error**: un olor de código no es un fallo; es un indicio de que
  debajo puede haber un problema de diseño. Fowler matiza que los olores *«don't
  always indicate a problem»*: a veces el código está bien como está.

## 8. Errores frecuentes

- **Refactorizar sin pruebas ni forma de comprobar**: qué pasa, que no sabes si
  has roto algo hasta que lo ve el usuario. Empieza por una prueba que cubra la
  zona que vas a tocar, aunque sea manual y repetible.
- **Mezclar refactorización y funcionalidad en el mismo cambio**: por qué pasa,
  porque cuando algo falla no se sabe cuál de las dos cosas lo causó. Haz dos
  pasos separados, con sus propias comprobaciones.
- **Hacer un cambio enorme de golpe**: si una función pasa de 40 líneas a 8 en un
  solo movimiento, nadie puede decir qué parte rompió el programa. Divide el
  cambio en transformaciones que puedas probar una a una.
- **Confundir «código más corto» con «mejor»**: la meta es que sea más fácil de
  entender y de cambiar, no que ocupe menos líneas. Un método de tres líneas con
  un nombre críptico puede ser peor que uno de diez con nombre claro.
- **Refactorizar código que va a desaparecer**: si la pantalla o el endpoint se
  van a borrar la semana que viene, el esfuerzo se pierde. Refactoriza lo que se
  queda.
- **Cambiar el comportamiento «sin querer» mientras limpias**: qué pasa, que el
  usuario final nota diferencias que nadie ha pedido. Vigila que cada paso deje
  el comportamiento igual, como pide la definición.

## 9. Tres preguntas de repaso

1. ¿Qué tiene que seguir igual después de una refactorización?
2. ¿Por qué se hacen cambios pequeños en lugar de reescribir la función entera de
   una vez?
3. ¿Cuál es la diferencia entre un code smell y un error?

### Respuestas

1. El comportamiento observable: lo que ve el usuario y lo que espera el resto
   del programa. La estructura interna es justo lo que sí puede cambiar, porque
   es la parte que no se ve desde fuera.
2. Porque cada paso pequeño se puede comprobar por separado. Si un paso rompe
   algo, se sabe exactamente qué cambio lo causó y se puede deshacer solo ese
   paso con Git; si el cambio es enorme, el fallo se convierte en una
   investigación.
3. Un error es un fallo comprobable: el programa hace algo mal. Un code smell es
   un indicio de que el diseño probablemente tiene un problema detrás; el código
   puede funcionar perfectamente y aun así oler mal, o puede oler mal y estar
   bien como está.

## 10. Términos relacionados

- [Linter](linter.md) — la herramienta que avisa de las reglas y del estilo; sus
  avisos suelen ser el punto de partida de una refactorización pequeña.
- [CI/CD](ci-cd.md) — las pruebas automáticas que se ejecutan en cada cambio son
  la red que permite refactorizar con seguridad.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: pruebas automáticas, code smell, patrón
de diseño.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (comprobadas el 2026-12-01):
  - [refactoring.com](https://refactoring.com/): la definición
    («altering its internal structure without changing its external behavior») y
    la cita sobre las transformaciones pequeñas.
  - [Martin Fowler — Definition of Refactoring](https://martinfowler.com/bliki/DefinitionOfRefactoring.html):
    la definición como sustantivo y como verbo, citada en la sección 1.
  - [Catálogo de refactorizaciones](https://refactoring.com/catalog/): la lista
    de transformaciones con nombre, entre ellas Extraer método.
  - [Martin Fowler — Code Smell](https://martinfowler.com/bliki/CodeSmell.html):
    la definición de olor de código y la matización de que no siempre indican un
    problema.
- Límites:
  - El ejemplo de PHP no se ha ejecutado: es una ilustración de la secuencia de
    pasos, no un archivo probado.
  - La idea de que refactorizar «no añade funcionalidad» es inferencia propia
    deducida de la definición: si el comportamiento observable no cambia, una
    función nueva queda fuera.
  - La tabla de la sección 3 es una síntesis didáctica para diferenciar
    actividades; no reproduce una clasificación de una fuente concreta.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->