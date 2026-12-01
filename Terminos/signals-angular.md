---
termino: Signals en Angular
fecha_creacion: 2026-10-05
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [angular, typescript, estado, reactividad, frontend, signals]
---

# Signals en Angular

## 1. Definición breve

Un **signal** es un envoltorio alrededor de un valor que avisa a los
consumidores interesados cuando ese valor cambia. La documentación añade que un
signal puede contener cualquier valor, desde tipos primitivos hasta estructuras
de datos complejas.

Con los signals se gestiona el **estado** de la aplicación: los datos que cambian
con el tiempo (el carrito, un formulario, si un panel está abierto). La capacidad
de reaccionar a esos cambios se llama **reactividad**, y el sistema de Angular la
describe como un seguimiento detallado de cómo y dónde se usa el estado, para
optimizar las actualizaciones.

En lugar de repintar la pantalla entera y comprobar todo a mano, cada pieza
declara de qué valores depende y Angular sabe exactamente qué tiene que
actualizar cuando uno de ellos cambia.

## 2. Explicación paso a paso

1. **Crear**: se llama a la función `signal(valorInicial)` y devuelve un signal
   escribible. El valor inicial puede ser un número, un texto, un array o un
   objeto.
2. **Leer**: un signal **es una función**. Para leer su valor se le llama con
   paréntesis: `count()`. Ese detalle es la clave del sistema: es lo que permite
   a Angular saber **dónde** se ha leído el signal.
3. **Cambiar**: los signals escribibles tienen `.set(nuevoValor)` para fijar un
   valor y `.update(v => ...)` para calcular el nuevo a partir del anterior.
4. **Solo lectura**: `asReadonly()` devuelve una versión que se puede leer pero
   no modificar. Es la forma habitual de exponer el estado de un servicio sin
   que nadie lo cambie desde fuera.
5. **Derivar**: `computed()` crea un signal de solo lectura cuyo valor se
   calcula a partir de otros. Se evalúa de forma perezosa y guarda el resultado
   en memoria: solo recalcula si cambia algo de lo que lee.
6. **Dependencias dinámicas**: en un `computed` solo se registran los signals que
   se leen de verdad. Si una rama del `if` no se ejecuta, sus signals no cuentan.
7. **Contexto reactivo**: es el estado en el que Angular vigila las lecturas para
   crear dependencias. Entra en ese contexto al evaluar un `computed`, al
   ejecutar un `effect`, al renderizar una plantilla y en algunos casos más.
8. **Efectos secundarios**: `effect()` ejecuta código cuando cambian los signals
   que lee dentro. Está pensado para hablar con APIs que no son reactivas
   (`localStorage`, `console.log`, una librería externa), no para derivar valores.
9. **Límite del contexto**: el contexto reactivo solo está activo en código
   síncrono. Una lectura que ocurre después de un `await` **no** se registra como
   dependencia: hay que leer el signal antes del `await` y guardarlo en una
   variable.
10. **Sin dependencias**: `untracked()` permite leer un signal dentro de un
    `computed` o un `effect` sin crear la dependencia, para los casos en que la
    lectura es incidental.

**Idea clave:**

> «A **signal** is a wrapper around a value that notifies interested consumers
> when that value changes. Signals can contain any value, from primitives to
> complex data structures.»
> — [Angular Signals — angular.dev](https://angular.dev/guide/signals)

> «The reactive context is only active for synchronous code. Any signal reads
> that occur after an asynchronous boundary will not be tracked as dependencies.»
> — [Angular Signals — angular.dev](https://angular.dev/guide/signals)

## 3. Para qué sirve y cuándo se utiliza

- Sirve para el **estado local de un componente**: el número de artículos de un
  carrito, el texto de un buscador, si un menú está abierto.
- Sirve para los **valores derivados**: un total, un texto o un booleano que se
  calcula a partir de otros signals. Para eso está `computed`.
- Sirve para **compartir estado entre pantallas** desde un servicio, exponiendo
  una versión de solo lectura y dejando métodos para cambiarlo.
- Sirve para **reducir el trabajo de actualización**: si cambia un valor, Angular
  marca lo que depende de él en lugar de revisar todo el componente.
- Se usa `effect` solo cuando no hay forma de expresar lo que necesitas como una
  derivación: escribir en `localStorage`, avisar a una librería externa, depurar.
- No hace falta envolver todo en signals: si un valor nunca lo lee la plantilla
  ni ningún `computed`, una propiedad normal basta.

| Pieza | Se lee | Se escribe | Para qué |
|---|---|---|---|
| `signal()` | `valor()` | `.set()` / `.update()` | estado que cambia |
| `computed()` | `total()` | no se puede | valor derivado de otros |
| `.asReadonly()` | `contador()` | no se puede | exponer sin permitir cambios |
| `effect()` | no devuelve valor | no se escribe | efecto secundario |
| `input()` / `output()` | `prop()` | la pone el padre | datos que entran y salen |

## 4. Ejemplo práctico relacionado con DAW

Web de una tienda online con un carrito de dos signals: el número de artículos y
el precio unitario.

```text
1. articulos = signal(0) y precio = signal(9.99)
2. total = computed(() => precio() * articulos())  -> 0 €
3. El usuario pulsa «Añadir»: articulos.update(n => n + 1)
4. total() se recalcula y ahora vale 9.99 €
5. La plantilla muestra «1 artículo · 9,99 €» y solo se actualiza ese texto
6. El resto de la pantalla (cabecera, filtros, pie) no se vuelve a pintar
```

La salida esperada tras pulsar una vez «Añadir» es una línea con el contador en
1 y el total en 9,99 €. **Este ejemplo no se ha ejecutado**: no se ha compilado
ni abierto en un navegador ningún proyecto Angular para esta ficha.

## 5. Código pequeño comentado

Un carrito con un signal escribible y un valor derivado:

```ts
import {Component, signal, computed} from '@angular/core';

@Component({
  selector: 'app-carrito',
  template: `
    <p>{{ articulos() }} artículos · {{ total() }} €</p>  // se leen con paréntesis
    <button (click)="anadir()">Añadir</button>
  `,
})
export class Carrito {
  articulos = signal(0);                            // escribible, empieza en 0
  precio = signal(9.99);                            // otro estado independiente
  total = computed(() => this.precio() * this.articulos());  // derivado y solo lectura

  anadir() {
    this.articulos.update((n) => n + 1);            // calcula a partir del valor anterior
  }
}
```

Estado compartido desde un servicio, sin que nadie lo escriba desde fuera:

```ts
import {Injectable, signal} from '@angular/core';

@Injectable({providedIn: 'root'})
export class CarritoState {
  private readonly _articulos = signal(0);          // privado: solo esta clase lo cambia
  readonly articulos = this._articulos.asReadonly(); // público: se lee, no se escribe

  anadir() {
    this._articulos.update((n) => n + 1);           // el cambio pasa por un método
  }
}
```

Un `effect` que lee los signals **antes** del `await`, como pide la documentación:

```ts
import {Component, effect, signal} from '@angular/core';

export class Tema {
  tema = signal('claro');                           // estado observado

  constructor() {
    effect(async () => {
      const actual = this.tema();                   // lectura dentro del contexto síncrono
      await this.guardarEnServidor(actual);         // después del await, nada se rastrea
    });
  }
}
```

## 6. Diagrama (Mermaid)

Cómo fluye un cambio desde el signal hasta la pantalla:

```mermaid
flowchart TD
  U["El usuario pulsa «Añadir»"] --> S["signal articulos<br/>.update(n => n + 1)"]
  S --> A["Angular sabe quién lo leyó<br/>(contexto reactivo)"]
  A --> C["computed total<br/>se recalcula solo"]
  A --> T["La plantilla se actualiza<br/>solo ese trozo de pantalla"]
  T --> V["El usuario ve «1 artículo · 9,99 €»"]
  C --> T
```

El momento de la lectura, que es lo que decide si hay dependencia:

```mermaid
sequenceDiagram
    participant C as Componente
    participant P as Plantilla / computed
    participant S as Signal
    C->>S: se crea con signal(0)
    P->>S: lee articulos()  (contexto reactivo activo)
    S-->>P: devuelve 0 y registra la dependencia
    C->>S: articulos.update(n => n + 1)
    S-->>P: avisa: hay que volver a calcular
    P->>S: vuelve a leer articulos()
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **Signal ≠ variable normal**: una variable `let total = 0` no avisa a nadie
  cuando cambia. El signal notifica el cambio, y por eso Angular puede
  actualizar solo lo que depende de él.
- **Signal ≠ `Observable` de RxJS**: los signals son síncronos y están pensados
  para el estado: siempre tienes el valor a mano llamando a la función. Un
  `Observable` es asíncrono y representa una secuencia de valores en el tiempo.
  Se pueden combinar, pero no son lo mismo.
- **`computed` ≠ método *getter* de la clase**: un *getter* recalcula cada vez
  que se lee; un `computed` guarda el resultado en memoria y solo recalcula si
  cambió algo de lo que depende.
- **`computed` ≠ signal escribible**: un `computed` no tiene `.set()` ni
  `.update()`. Intentarlo es un error de compilación, no una excepción en tiempo
  de ejecución.
- **`effect` ≠ `computed`**: `computed` deriva un valor; `effect` ejecuta código
  con efectos secundarios. La documentación recomienda las derivaciones siempre
  que sea posible y reservar `effect` para lo que no se puede expresar como
  derivación.
- **Signal ≠ `input()`**: la función `input()` devuelve un signal de solo lectura
  que alimenta el padre, pero es el mecanismo de entrada de datos de un
  componente, no el estado interno.

## 8. Errores frecuentes

- **Olvidar los paréntesis al leer**: `{{ articulos }}` muestra el objeto signal
  en la plantilla en lugar del número. La lectura correcta es
  `{{ articulos() }}`.
- **Intentar cambiar un `computed`**: `.set()` sobre un `computed` es un error de
  compilación. El valor derivado se cambia modificando los signals de los que
  depende.
- **Meter efectos secundarios dentro de un `computed`**: un `computed` debe ser
  una función pura. Si dentro haces una petición a la API, el resultado depende
  de la red y el valor guardado en memoria deja de tener sentido. Para eso está
  `effect`.
- **Leer signals después de un `await` dentro de un `effect`**: la lectura
  ocurre fuera del contexto reactivo y no se registra, así que el `effect` no se
  vuelve a ejecutar cuando ese signal cambia. La solución es leer antes del
  `await` y guardar el valor en una variable.
- **Envolver todo en signals sin necesidad**: si el valor no lo lee la plantilla
  ni ningún `computed`, el signal no aporta nada y añade ruido.
- **Crear signals dentro de un método o de un bucle**: el signal debe crearse una
  sola vez, normalmente como propiedad del componente o del servicio, porque su
  identidad es la que mantiene las dependencias.

## 9. Tres preguntas de repaso

1. ¿Por qué un signal se lee con paréntesis (`articulos()`) y una variable normal
   no? ¿Qué gana Angular con eso?
2. ¿Cuál es la diferencia entre `computed()` y `effect()`? Pon un ejemplo de
   cuándo usar cada uno.
3. Dentro de un `effect` haces un `await` y después lees un signal. ¿Qué problema
   hay y cómo lo resuelve la documentación?

### Respuestas

1. Porque un signal es una función: llamarla lee su valor. Ese detalle es lo que
   permite a Angular anotar en qué punto del código se hizo la lectura y, por
   tanto, qué parte de la pantalla depende de ese valor. Con una variable normal
   no hay ningún punto que se pueda anotar.
2. Un `computed` deriva un valor a partir de otros signals: es de solo lectura y
   se recalcula cuando cambia lo que lee, por ejemplo
   `total = computed(() => precio() * articulos())`. Un `effect` ejecuta código
   con efectos secundarios cuando cambian los signals que lee, por ejemplo
   guardar el carrito en `localStorage`. La documentación recomienda `computed`
   siempre que se pueda y reservar `effect` para lo demás.
3. Que la lectura ocurre después de una frontera asíncrona, así que queda fuera
   del contexto reactivo y no se registra como dependencia: si ese signal cambia,
   el `effect` no se vuelve a ejecutar. La documentación propone leer el signal
   antes del `await` y guardarlo en una variable, o pasarlo como argumento de la
   función que se espera.

## 10. Términos relacionados

- [Directivas de Angular (resumen)](directivas-angular.md) — los bloques `@if` y
  `@for` que leen signals en la plantilla y reaccionan a sus cambios.
- [Pipes en Angular](pipes-angular.md) — formatean los valores que se leen de un
  signal antes de mostrarlos.
- [@Input y @Output con EventEmitter en Angular](input-output-eventemitter-angular.md) —
  la API nueva usa signals: `input()` y `output()`.
- [Angular standalone vs Ng Module](angular-standalone-vs-ngmodule.md) — los
  signals se declaran como propiedades del componente, sin módulo que los agrupe.
- [HTTP](http.md) — de dónde vienen los datos que se guardan en un signal.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: componente de Angular, estado,
reactividad, interconexión con RxJS, `linkedSignal`, `resource` y `OnPush`.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (documentación oficial, en inglés):
  - [Angular Signals (guía completa) — angular.dev](https://angular.dev/guide/signals):
    definición de signal, lectura con paréntesis, `.set()` y `.update()`,
    `asReadonly()`, `computed` con evaluación perezosa y resultado memorizado,
    dependencias dinámicas, el contexto reactivo y qué lo activa, el límite del
    código síncrono y la lectura antes del `await`, `untracked`, las funciones de
    igualdad y la combinación con `OnPush`.
  - [Signals — Angular Essentials — angular.dev](https://angular.dev/essentials/signals):
    la introducción oficial al tema, con los mismos conceptos en versión breve.
- Límites:
  - Documentación leída en su versión **v22**.
  - **No se ha creado ni ejecutado ningún proyecto Angular en esta sesión**: los
    fragmentos son ejemplos escritos a partir de la documentación, no código
    compilado. No se ha comprobado que los errores de la sección 8 ocurran tal
    como se describen.
  - Esta ficha es una introducción. `linkedSignal`, `resource` y `effect` tienen
    guías propias en la documentación y quedan fuera: la página de signals se
    limita a remitir a ellas.
  - La comparación con RxJS se apoya en que la documentación describe los signals
    como síncronos, pero **no se ha leído** la guía de interconexión entre
    signals y RxJS.
  - Los diagramas Mermaid **no se han validado automáticamente**.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->