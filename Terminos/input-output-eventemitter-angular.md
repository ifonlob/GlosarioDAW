---
termino: @Input y @Output con EventEmitter en Angular
fecha_creacion: 2026-10-05
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [angular, typescript, componentes, comunicacion, frontend, eventos]
---

# @Input y @Output con EventEmitter en Angular

## 1. Definición breve

`@Input` y `@Output` son las dos direcciones en las que **un componente habla con
el componente que lo usa**:

- **`@Input`**: el padre **le pasa datos** al hijo.
- **`@Output`**: el hijo **le avisa** al padre de que algo ha pasado.

El problema que resuelven es el acoplamiento: un componente hijo no debería saber
nada de la pantalla que lo contiene. Se limita a declarar qué datos acepta y qué
eventos propios emite, y quien lo use decide qué hacer con ellos. Los nombres
vienen de los decoradores de Angular; `EventEmitter` es la clase clásica con la
que se construyen los outputs («emisor de eventos»).

## 2. Explicación paso a paso

1. **El padre pasa el dato**: en su plantilla escribe
   `<app-hijo [dato]="valor">`. Los **corchetes** significan «esto es un input del
   hijo». La dirección es hacia abajo.
2. **El hijo lo acepta**: declara la propiedad con el decorador `@Input()` o con
   la función `input()`. A partir de ahí, el valor se usa como uno más dentro del
   hijo.
3. Los inputs se registran **en tiempo de compilación**: la documentación afirma
   que Angular los registra de forma estática y que no se pueden añadir ni
   quitar en tiempo de ejecución.
4. Un input puede ser **obligatorio** con `input.required()` (o
   `@Input({required: true})`). Si se usa el componente sin ese dato, Angular
   informa del error al compilar, no cuando la aplicación ya está en marcha.
5. **El hijo avisa**: declara la propiedad con `@Output()` acompañada de
   `new EventEmitter<Tipo>()`, o con la función `output<Tipo>()`.
6. **El hijo emite**: cuando ocurre algo, llama a `this.evento.emit(dato)`. El
   dato puede ser un valor primitivo o un objeto.
7. **El padre escucha**: en su plantilla escribe
   `<app-hijo (evento)="manejar($event)">`. Los **paréntesis** significan «esto
   es un output del hijo» y `$event` es la variable con el dato emitido.
8. Los eventos personalizados **no suben por el DOM**: solo los recibe el
   componente que los declara en su plantilla, no los niveles superiores del
   HTML.
9. Los nombres de los outputs van en `camelCase` y la documentación pide evitar
   el prefijo `on` y las colisiones con eventos nativos del navegador.
10. Las dos API conviven: la documentación recomienda las funciones `input()` y
    `output()` para proyectos nuevos y mantiene los decoradores como soportados.

**Idea clave:**

> «Angular custom events do not bubble up the DOM.»
> — [Custom events with outputs — angular.dev](https://angular.dev/guide/components/outputs)

> «Angular records inputs statically at compile-time. Inputs cannot be added or
> removed at run-time.»
> — [Accepting data with input properties — angular.dev](https://angular.dev/guide/components/inputs)

## 3. Para qué sirve y cuándo se utiliza

- Sirve para que un componente hijo sea **reutilizable**: recibe datos y avisa de
  lo que pasa, sin guardar nada de la pantalla que lo usa.
- Se usa `@Input` (o `input()`) cuando el dato lo tiene el padre: una lista, un
  texto, un identificador, un booleano de configuración.
- Se usa `@Output` (o `output()`) cuando el hijo produce información que al
  padre le interesa: «han pulsado guardar», «ha cambiado el valor», «se ha
  terminado de cargar».
- Se usa `input.required()` cuando el hijo no puede funcionar sin ese dato: así
  el error aparece al compilar y no en tiempo de ejecución.
- Se usa un *alias* cuando el nombre correcto en la plantilla choca con una
  propiedad del DOM o con el nombre interno de la clase.
- La pregunta para decidir la dirección es siempre la misma: **¿quién tiene el
  dato?** Si lo tiene el padre, es un input. Si lo produce el hijo, es un output.

| Aspecto | Decoradores (clásico) | Funciones (nuevo) |
|---|---|---|
| Recibir datos | `@Input() producto!: Tipo` | `producto = input.required<Tipo>()` |
| Avisar al padre | `@Output() evento = new EventEmitter<T>()` | `evento = output<T>()` |
| Leer dentro del hijo | `this.producto` | `this.producto()` |
| Importar | `Input`, `Output`, `EventEmitter` | Nada: vienen de `@angular/core` junto al resto |
| Emitir | `this.evento.emit(dato)` | `this.evento.emit(dato)` (igual) |
| En la plantilla del padre | `[producto]` y `(evento)` | `[producto]` y `(evento)` (igual) |
| Estado | propiedad con decorador | signal de solo lectura |

## 4. Ejemplo práctico relacionado con DAW

Web de una tienda online. El componente padre tiene la lista de productos que
viene de la API y pinta uno de ellos con un componente hijo reutilizable.

```text
1. El padre recibe de la API una lista con {id, nombre, precio, stock}
2. El padre pasa cada producto al hijo: [producto]="p"
3. El hijo pinta el nombre y el precio; no sabe de dónde viene el dato
4. Al pulsar «Añadir al carrito», el hijo emite el producto
5. El padre escucha (anadidoAlCarrito) y suma el artículo a su estado
6. Salida esperada:
   pantalla del padre -> ficha con nombre, precio y botón
   tras pulsar       -> la ficha sigue igual y el contador del carrito sube
7. El mismo hijo se puede usar en otra pantalla sin cambios: solo avisa
```

**Este ejemplo no se ha ejecutado**: no se ha compilado ni abierto ninguna
aplicación; la salida descrita es la que se espera del código, no un resultado
observado.

## 5. Código pequeño comentado

El componente hijo con la API clásica de decoradores:

```ts
import {Component, Input, Output, EventEmitter} from '@angular/core';

@Component({
  selector: 'app-producto',
  template: `
    <p>{{ producto.nombre }} — {{ producto.precio }} €</p>
    <button (click)="anadir()">Añadir al carrito</button>
  `,
})
export class Producto {
  @Input() producto!: {nombre: string; precio: number};  // recibe el dato del padre
  @Output() anadidoAlCarrito = new EventEmitter<{nombre: string}>();  // declara el aviso

  anadir() {
    this.anadidoAlCarrito.emit({nombre: this.producto.nombre});  // emite el dato
  }
}
```

El padre, que manda y escucha (plantilla del componente):

```html
@for (p of productos; track p.id) {          <!-- recorre la lista de la API -->
  <app-producto
    [producto]="p"
    (anadidoAlCarrito)="sumarAlCarrito($event)"  <!-- escucha con paréntesis -->
  />
}
```

El mismo hijo con la API nueva de funciones (recomendada para código nuevo):

```ts
import {Component, input, output} from '@angular/core';

export class Producto {
  producto = input.required<{nombre: string; precio: number}>();  // obligatorio
  anadidoAlCarrito = output<{nombre: string}>();                 // sin EventEmitter

  anadir() {
    this.anadidoAlCarrito.emit({nombre: this.producto().nombre});  // se lee con paréntesis
  }
}
```

## 6. Diagrama (Mermaid)

Las dos direcciones entre padre e hijo:

```mermaid
flowchart TD
  P["Componente padre<br/>tiene los datos"] -->|"[producto]<br/>input: baja"| H["Componente hijo<br/>recibe y pinta"]
  H -->|"(anadidoAlCarrito)<br/>output: sube"| P2["El padre ejecuta<br/>sumarAlCarrito($event)"]
  P2 -->|"$event = {nombre}"| P
```

La secuencia completa de una interacción:

```mermaid
sequenceDiagram
    participant P as Componente padre
    participant H as Componente hijo
    P->>H: [producto]="p" (el dato baja)
    H->>H: pinta nombre y precio
    H->>P: (anadidoAlCarrito)="sumarAlCarrito($event)"
    Note over H: el usuario pulsa el botón
    H->>H: this.anadidoAlCarrito.emit({nombre})
    H-->>P: el evento llega con $event
    P->>P: suma el artículo al carrito
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **Input ≠ Output**: el input baja del padre al hijo y se escribe con
  corchetes; el output sube del hijo al padre y se escribe con paréntesis.
- **`@Input` ≠ variable normal del padre**: el hijo recibe el valor, pero
  escribirlo dentro del hijo no se lo comunica al padre. Para que el padre se
  entere de un cambio, el hijo necesita emitir un evento con `@Output`.
- **`EventEmitter` ≠ *callback* suelto**: `EventEmitter` es un objeto que Angular
  reconoce y conecta con la plantilla; un *callback* pasado a mano no se enlaza
  así.
- **`EventEmitter` ≠ evento del DOM**: los eventos personalizados no suben por el
  DOM. Solo escucha al hijo el componente que declara `(evento)` en su propia
  plantilla, no los niveles superiores del HTML.
- **`$event` ≠ la variable del hijo**: `$event` es la variable que crea Angular
  en la plantilla del padre para entregarle el dato emitido.
- **`@Output` ≠ `(click)`**: `(click)` es un evento nativo del navegador sobre el
  elemento; un `@Output` es un evento propio del componente, con el nombre que
  tú le pongas.

## 8. Errores frecuentes

- **Cambiar corchetes por paréntesis**: `[dato]="x"` es un input y `(evento)="y()"`
  es un output. Si te equivocas, la comunicación falla y el fallo no siempre se
  ve a simple vista.
- **Escribir en el valor recibido desde el hijo para «devolverlo»**: el valor lo
  manda la plantilla del padre, así que el cambio no se propaga. La forma
  correcta es que el hijo emita un output.
- **Olvidar el tipo en el `EventEmitter`**: `new EventEmitter()` sin `<Tipo>`
  hace que `$event` llegue sin tipo y el editor deje de avisar de los errores.
- **Poner el decorador en el sitio equivocado**: el decorador va **encima** de la
  propiedad de la clase, no dentro del objeto del `@Component`.
- **Declarar el `EventEmitter` como privado**: si la propiedad es privada, la
  plantilla del padre no puede engancharse a ella.
- **Nombrar el output como un evento del navegador** (por ejemplo `(change)`) o
  con prefijo `on`: la documentación pide nombres en `camelCase` sin prefijo `on`
  y sin colisiones con eventos del DOM, para que sepamos siempre si el enlace es
  tuyo o del navegador.

## 9. Tres preguntas de repaso

1. En la línea `<app-producto [producto]="p" (anadidoAlCarrito)="sumar($event)">`,
   ¿qué parte es input y qué parte es output, y en qué dirección viaja cada una?
2. ¿Por qué el hijo no puede modificar el valor del padre escribiendo en su
   `@Input`? ¿Qué tiene que hacer en su lugar?
3. Un componente de otro proyecto usa `@Input` y `@Output` con `EventEmitter`.
   ¿Sigue siendo válido? ¿Qué sugiere la documentación para proyectos nuevos?

### Respuestas

1. `[producto]="p"` es el input: viaja hacia abajo, del padre al hijo, y lleva el
   dato. `(anadidoAlCarrito)="sumar($event)"` es el output: viaja hacia arriba,
   del hijo al padre, y `$event` es el valor que el hijo emitió con `emit()`.
2. Porque el valor lo manda la plantilla del padre a través del enlace; escribir
   en la propiedad dentro del hijo no informa al padre de nada. Para que el
   padre se entere, el hijo tiene que emitir un evento con `@Output` (o con
   `output()`) y el padre escucharlo con `(nombre)="..."`.
3. Sí, sigue siendo válido: la documentación mantiene la API de decoradores
   soportada y dice explícitamente que `@Input` y `@Output` siguen soportados.
   Pero recomienda las funciones `input()` y `output()` para proyectos nuevos,
   porque devuelven signals de solo lectura, no hace importar `EventEmitter` a
   mano y encajan con la API reactiva de Angular.

## 10. Términos relacionados

- [Signals en Angular](signals-angular.md) — la API nueva: `input()` y `output()`
  se apoyan en los signals.
- [Directivas de Angular (resumen)](directivas-angular.md) — los bloques `@if` y
  `@for` que pintan los datos que llegan por input.
- [Pipes en Angular](pipes-angular.md) — formatean esos mismos datos en la
  plantilla del hijo.
- [Angular standalone vs Ng Module](angular-standalone-vs-ngmodule.md) — los
  componentes se declaran suyos, sin módulo que los agrupe.
- [HTTP](http.md) — de dónde vienen los datos que el padre pasa al hijo.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: componente de Angular, plantilla,
`ng-content`, *model inputs* con `model()`, `ngModel` y enlace bidireccional con
`[(...)]`.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (documentación oficial, en inglés):
  - [Accepting data with input properties — angular.dev](https://angular.dev/guide/components/inputs):
    declarar inputs con `input()`, inputs obligatorios con error en tiempo de
    compilación, registro estático de los inputs, transformaciones, *alias*, y el
    apartado final que mantiene `@Input` soportado.
  - [Custom events with outputs — angular.dev](https://angular.dev/guide/components/outputs):
    declarar outputs con `output()`, `emit()`, `$event`, que los eventos
    personalizados no suben por el DOM, los nombres en `camelCase` sin prefijo
    `on`, y el apartado final con `@Output` y `new EventEmitter()`.
- Límites:
  - Documentación leída en su versión **v22**. Las dos API se describen tal como
    las presenta la documentación en esa versión.
  - **No se ha creado ni ejecutado ningún proyecto Angular en esta sesión**: los
    fragmentos son ejemplos escritos a partir de la documentación, no código
    compilado. En particular, **no se ha comprobado** en un proyecto real lo que
    ocurre si el hijo escribe en un `@Input`: la afirmación de la sección 7 es la
    explicación habitual del mecanismo (el valor lo manda la plantilla del
    padre), no una prueba.
  - Los *model inputs* (`model()`) y el enlace bidireccional se mencionan como
    pendientes: la documentación los trata en su propio apartado y merecen ficha
    propia.
  - Los diagramas Mermaid **no se han validado automáticamente**.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->