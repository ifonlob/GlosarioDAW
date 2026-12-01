---
termino: Directivas de Angular (resumen)
fecha_creacion: 2026-10-05
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [angular, typescript, plantillas, frontend, control-flow, dom]
---

# Directivas de Angular (resumen)

## 1. Definición breve

Las **directivas** son las piezas que dan comportamiento a los elementos de una
plantilla de Angular: la documentación las describe como directivas que añaden
comportamiento a elementos y componentes, y que pueden cambiar cómo se ve un
elemento, cómo se comporta o cómo encaja en el DOM (el árbol de la pantalla).

El problema que resuelven es la repetición: si veinte botones necesitan el mismo
comportamiento, la lógica se escribe una vez en una directiva y se aplica como un
atributo más. El nombre viene del latín *dirigere* («dirigir»): una directiva
dirige lo que hace un elemento de la plantilla.

Angular tiene tres tipos de directivas: los **componentes** (con plantilla
propia), las **de atributo** y las **estructurales**. En el uso diario manda el
tercer grupo, y desde Angular 17 especialmente los **bloques de control de flujo**
`@if`, `@for` y `@switch`.

## 2. Explicación paso a paso

1. La plantilla de un componente es HTML con extras de Angular: `{{ }}` para
   mostrar valores, `[ ]` para enlazar propiedades y `( )` para escuchar eventos.
   Las directivas son otra de esas extras.
2. **Componentes**: son directivas con plantilla propia. Cuando escribes
   `<app-producto>` en una plantilla, estás usando una directiva de este tipo.
3. **Directivas de atributo**: se escriben como un atributo cualquiera y cambian
   el aspecto o el comportamiento del elemento, sin añadir nada nuevo a la
   pantalla. Ejemplo clásico: `[ngClass]`.
4. **Directivas estructurales**: la documentación las define como directivas que
   se aplican a un `<ng-template>` y que pintan o no su contenido. La forma corta
   es el asterisco: `<div *ngIf="x">`, que Angular transforma en un
   `<ng-template>` que envuelve al elemento.
5. Desde **Angular 17** existen los **bloques de control de flujo**
   (`@if`, `@for`, `@switch`), integrados en la propia plantilla. Para
   condiciones y repeticiones del día a día, la guía de directivas estructurales
   dice que uses estos bloques.
6. `@if` admite `@else if` y `@else`, y puede guardar el resultado de la
   condición en una variable con `as` para no repetir la expresión.
7. `@for` recorre una lista y **exige** la expresión `track`, que le dice a
   Angular qué identifica a cada elemento. Después del bloque puede ir `@empty`
   para el caso de lista vacía.
8. `@switch` compara con igualdad estricta (`===`), no tiene *fallthrough* (no
   hace falta `break`) y admite un `@default`.
9. Dentro de `@for` hay variables implícitas: `$index`, `$first`, `$last`,
   `$even`, `$odd` y `$count`.
10. Los bloques `@` vienen ya en la plantilla: **no hace falta importar
    `CommonModule`** para usarlos.

**Idea clave:**

> «Angular has three primary types of directives: *Components* — Define reusable
> UI with their own template. *Attribute directives* — Change the appearance or
> behavior of an element, component, or another directive. *Structural
> directives* — Change the DOM layout by adding and removing DOM elements.»
> — [Directives — angular.dev](https://angular.dev/guide/directives)

> «The `track` expression allows Angular to maintain a relationship between your
> data and the DOM nodes on the page. This allows Angular to optimize performance
> by executing the minimum necessary DOM operations when the data changes.»
> — [Control flow — angular.dev](https://angular.dev/guide/templates/control-flow)

## 3. Para qué sirve y cuándo se utiliza

- Sirve para **reutilizar comportamiento**: la misma lógica se escribe una vez en
  la directiva y se aplica como atributo en todos los elementos que la necesiten.
- Sirve para **decidir qué se ve**: condiciones, listas y casos alternativos sin
  ensuciar el componente con banderas y nodos creados a mano.
- Sirve para **cambiar el aspecto según los datos**: clases y estilos que
  dependen del estado.
- Se usa `@if` cuando un trozo de pantalla depende de una condición verdadera o
  falsa.
- Se usa `@for` cuando hay que pintar un elemento por cada dato de una lista,
  con `@empty` para el caso de que no haya ninguno.
- Se usa `@switch` cuando hay varias opciones excluyentes entre sí.
- Se usa una directiva de atributo propia cuando el comportamiento no lo cubren
  los bloques: por ejemplo, marcar un elemento al pasar el ratón por encima.

| Necesidad en la plantilla | Pieza que usar |
|---|---|
| Mostrar u ocultar algo | `@if` · `@else if` · `@else` |
| Repetir por cada dato | `@for` + `track`, con `@empty` |
| Elegir entre varios casos | `@switch` · `@case` · `@default` |
| Añadir o quitar clases | `[class]` · `[class.error]` (o `[ngClass]`) |
| Comportamiento reutilizable propio | Directiva de atributo con `@Directive` |

## 4. Ejemplo práctico relacionado con DAW

Web de una tienda online que lista los productos de una categoría y avisa cuando
no hay ninguno. La plantilla del componente recibe `productos` (un array) y
`categoria` (un texto).

```text
1. La API devuelve 3 productos con id, nombre, stock y precio
2. @for pinta un <article> por producto, y track p.id le sirve a Angular
   para saber qué nodo del DOM corresponde a cada producto
3. @empty muestra «No hay productos en esta categoría» si el array está vacío
4. @if oculta el botón de compra cuando p.stock === 0
5. [class.agotado] marca el artículo agotado con la clase CSS
6. Salida esperada (3 productos, el último sin stock):
   - artículo con nombre, precio y botón «Comprar»
   - artículo con nombre, precio y botón «Comprar»
   - artículo con nombre, precio y clase «agotado», sin botón
```

**Este ejemplo no se ha ejecutado**: es una descripción de la salida esperada,
no el resultado de una aplicación en marcha.

## 5. Código pequeño comentado

Lista con `@for`, `track` y `@empty` (plantilla HTML):

```html
@for (p of productos; track p.id) {      <!-- recorre la lista; track obligatorio -->
  <article [class.agotado]="p.stock === 0">
    <h3>{{ p.nombre }}</h3>
    <p>{{ p.precio | currency }}</p>
  </article>
} @empty {                               <!-- se pinta solo si no hay productos -->
  <p>No hay productos en esta categoría.</p>
}
```

Condición con `@if` y guardado del resultado en una variable:

```html
@if (usuario; as u) {                    <!-- guarda el valor si existe -->
  <p>Hola, {{ u.nombre }}</p>
} @else {
  <p>Inicia sesión para ver tus pedidos.</p>
}
```

Varias opciones excluyentes con `@switch`:

```html
@switch (rol) {                          <!-- compara con === -->
  @case ('admin') { <app-panel-admin /> }
  @case ('cliente') { <app-panel-cliente /> }
  @default { <app-panel-invitado /> }    <!-- si no coincide ningún caso -->
}
```

Una directiva de atributo propia, para no repetir la misma lógica en cada
elemento (clase TypeScript con `@Directive`):

```ts
import {Directive, signal} from '@angular/core';

@Directive({
  selector: '[appMarca]',                       // se usa como atributo
  host: {
    '(mouseenter)': 'marcado.set(true)',       // escucha eventos del elemento
    '[class.marca]': 'marcado()',               // enlaza la clase al valor
  },
})
export class MarcaDirective {
  protected marcado = signal(false);           // estado interno de la directiva
}
```

## 6. Diagrama (Mermaid)

Los tres tipos de directivas y qué cambia cada uno:

```mermaid
flowchart TD
  T{"¿Qué tipo de directiva?"}
  T -->|"Componente"| C["Tiene plantilla propia<br/><app-producto>"]
  T -->|"Atributo"| A["Cambia aspecto o comportamiento<br/>[ngClass], [appMarca]"]
  T -->|"Estructural"| S["Añade o quita del DOM<br/>@if · @for · @switch"]
  S -->|"por debajo"| G["<ng-template> que se pinta o no"]
```

Cómo trabaja `@for` con `track`:

```mermaid
flowchart LR
  L["Lista de productos<br/>[{id: 1}, {id: 2}, {id: 3}]"] -->|"track p.id"| M["Angular mantiene la relación<br/>dato ↔ nodo del DOM"]
  M -->|"cambia un dato"| U["Toca solo ese nodo"]
  M -->|"lista vacía"| E["Pinta el bloque @empty"]
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **Directiva ≠ pipe**: la directiva cambia el DOM o el comportamiento de un
  elemento; el pipe transforma un valor para mostrarlo. Se distinguen por el
  símbolo: `*ngIf` es directiva, `| currency` es pipe.
- **Directiva estructural ≠ componente**: el componente tiene su propia
  plantilla; la directiva estructural solo decide si el contenido de un
  `<ng-template>` se pinta o no.
- **`*ngIf` (directiva) ≠ `@if` (bloque)**: `*ngIf` está marcada como obsoleta
  desde Angular 20 («usa el bloque `@if` en su lugar»); los bloques `@` vienen ya
  en la plantilla y no necesitan `CommonModule`.
- **`@for` ≠ `*ngFor`**: hacen lo mismo, pero en `@for` el `track` va dentro del
  bloque y en `*ngFor` se usa `trackBy`. Además, `@for` prioriza la reutilización
  de la vista: si cambia una propiedad usada en `track` pero el objeto es el
  mismo, actualiza los enlaces en vez de destruir y recrear el elemento.
- **`[ngClass]` ≠ `[class.agotado]`**: hacen cosas parecidas, pero la
  documentación ofrece una migración oficial de `[ngClass]` a los enlaces de
  clase nativos, que son la forma recomendada para los casos sencillos.
- **Sintaxis `*` ≠ sin límites**: con el asterisco solo se puede aplicar **una**
  directiva estructural por elemento, porque Angular despliega un único
  `<ng-template>`. Si hacen falta dos, se envuelve con `<ng-container>`.

## 8. Errores frecuentes

- **Olvidar `track` en `@for`**: Angular no compila y pide la expresión. Sin un
  `track` bien elegido tampoco sabe qué nodo corresponde a cada dato, así que
  actualiza más DOM del necesario.
- **Usar `track item` (el objeto entero) por comodidad**: la documentación
  desaconseja esta opción porque compara por referencia (`===`) y puede
  ralentizar bastante las actualizaciones. Lo habitual es `track item.id`.
- **Pensar que `@for` es un bucle `for` de contar números**: recorre los
  elementos de una colección, no cuenta hasta N. Para un número fijo de
  repeticiones hace falta una lista.
- **Poner dos directivas estructurales con asterisco en el mismo elemento**:
  solo se admite una por elemento. Se arregla envolviendo con `<ng-container>`.
- **Comparar mal en `@switch`**: la comparación es con `===`, así que `'1'` y `1`
  no son el mismo caso. Conviene normalizar el valor antes de comparar.
- **Quedarse en `*ngIf` y `*ngFor` por costumbre**: funcionan, pero están
  marcadas como obsoletas desde Angular 20 y hay una migración oficial
  (`ng generate @angular/core:control-flow`) que las convierte en bloques.

## 9. Tres preguntas de repaso

1. ¿Cuál es la diferencia entre una directiva de atributo y una estructural?
2. ¿Por qué `track` es obligatorio dentro de `@for` y qué valor conviene
   ponerle?
3. Si una plantilla usa `*ngIf` en un proyecto con Angular 20, ¿qué ocurre y con
   qué comando oficial se migra?

### Respuestas

1. La directiva de atributo cambia el aspecto o el comportamiento de un elemento
   sin añadir nada nuevo al DOM (por ejemplo `[ngClass]`). La estructural decide
   si un contenido se pinta o no, añadiendo o quitando elementos del DOM; por
   debajo aplica sobre un `<ng-template>`.
2. Porque `track` es lo que permite a Angular mantener la relación entre cada
   dato y su nodo del DOM, y así hacer el mínimo número de operaciones cuando
   cambia la lista. Conviene usar una propiedad que identifique a cada elemento
   de forma única, normalmente `item.id`; usar el objeto entero se desaconseja
   porque la comparación es por referencia.
3. `*ngIf` está marcada como obsoleta desde la versión 20 («usa el bloque `@if`
   en su lugar», con intención de eliminarla en una versión mayor futura), pero
   sigue funcionando. La migración oficial es el comando
   `ng generate @angular/core:control-flow`, que convierte las plantillas a
   `@if` / `@for` / `@switch`.

## 10. Términos relacionados

- [Angular standalone vs Ng Module](angular-standalone-vs-ngmodule.md) — por qué
  los bloques `@` ya no necesitan `CommonModule`.
- [Pipes en Angular](pipes-angular.md) — la otra pieza diaria de la plantilla:
  transformar valores con `|`.
- [Signals en Angular](signals-angular.md) — los valores que leen `@if` y `@for`
  y que disparan la actualización.
- [@Input y @Output con EventEmitter en Angular](input-output-eventemitter-angular.md) —
  los datos que llegan de un componente padre y se pintan con estos bloques.
- [HTTP](http.md) — de dónde vienen las listas que recorre `@for`.
- [ORM](orm.md) — la capa del servidor que construye esos datos.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: componente de Angular, plantilla,
enlazado (*binding*), `ng-template`, `ng-container`, directivas estructurales
propias y formularios.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (documentación oficial, en inglés):
  - [Directives — angular.dev](https://angular.dev/guide/directives): los tres
    tipos de directivas y cuándo usar una directiva propia.
  - [Structural directives — angular.dev](https://angular.dev/guide/directives/structural-directives):
    la definición sobre `<ng-template>`, el asterisco como forma corta, el
    apartado «una directiva estructural por elemento» y el uso de
    `<ng-container>`; también la recomendación de usar los bloques de control de
    flujo para el día a día.
  - [Control flow — angular.dev](https://angular.dev/guide/templates/control-flow):
    `@if` con `as`, `@for` con `track` y `@empty`, las variables `$index`,
    `$first`, `$last`, `$even`, `$odd` y `$count`, `@switch` con comparación
    estricta y sin *fallthrough*.
  - [Migration to Control Flow syntax — angular.dev](https://angular.dev/reference/migrations/control-flow):
    disponibilidad desde la versión 17, que la sintaxis va integrada en la
    plantilla y no requiere `CommonModule`, y el comando
    `ng generate @angular/core:control-flow`.
  - [NgIf — API — angular.dev](https://angular.dev/api/common/NgIf):
    «deprecated since v20.0», «Use the `@if` block instead. Intent to remove in a
    future major release», y que la forma abreviada se despliega en un
    `<ng-template>`.
  - [NgClass to Class — angular.dev](https://angular.dev/reference/migrations/ngclass-to-class):
    migración oficial de `[ngClass]` a `[class]` con
    `ng generate @angular/core:ngclass-to-class`.
- Límites:
  - Documentación leída en su versión **v22**. Lo de «obsoletas desde la v20»
    es lo que afirma la página de la API de `NgIf`, no una prueba hecha aquí.
  - **No se ha creado ni ejecutado ningún proyecto Angular en esta sesión**: los
    fragmentos son ejemplos escritos a partir de la documentación, no plantillas
    compiladas. No se ha comprobado que los errores de la sección 8 ocurran tal
    como se describen.
  - Crear directivas estructurales propias (con `TemplateRef` y
    `ViewContainerRef`) se menciona como posibilidad real pero no se desarrolla:
    la guía oficial lo trata en su propio apartado.
  - `@defer` (carga diferida) y `@boundary` existen ya en la documentación y
    quedan fuera: son temas con ficha propia.
  - Los diagramas Mermaid **no se han validado automáticamente**.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->