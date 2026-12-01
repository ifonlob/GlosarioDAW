---
termino: Pipes en Angular
fecha_creacion: 2026-10-05
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [angular, typescript, plantillas, frontend, formateo, expresiones-plantilla]
---

# Pipes en Angular

## 1. Definición breve

Un **pipe** es un operador de las plantillas de Angular que **transforma un valor
antes de mostrarlo**. Se escribe con la barra vertical `|`, tomada de las
tuberías de Unix: igual que en la terminal la salida de un programa entra en el
siguiente, en la plantilla el valor de la izquierda entra en el pipe de la
derecha.

El problema que resuelven es la repetición de formato: la documentación explica
que un pipe permite declarar una transformación una vez y usarla en varias
plantillas. En lugar de copiar el mismo método de formateo en cada componente,
se escribe el pipe y se usa donde haga falta.

## 2. Explicación paso a paso

1. El pipe es un **operador binario**: a la izquierda va el valor de entrada y a
   la derecha el nombre del pipe con sus parámetros. `{{ importe | currency }}`
   pasa `importe` al pipe `currency`.
2. La barra vertical **no es el OR de JavaScript**: en las expresiones de
   plantilla de Angular no existen los operadores bit a bit, así que la barra
   siempre es un pipe.
3. **Para usar un pipe hay que declararlo**: hay que importarlo de
   `@angular/common` y añadirlo al array `imports` del componente.
4. Los pipes se pueden **encadenar** y Angular los ejecuta **de izquierda a
   derecha**: `{{ fecha | date | uppercase }}` primero formatea la fecha y luego
   la pasa a mayúsculas.
5. Los parámetros van detrás de **dos puntos**: `{{ fecha | date: 'hh:mm' }}`. Si
   el pipe admite varios, se separan también con `:`.
6. El operador pipe tiene **menos precedencia** que `+`, `-`, `*`, `/`, `%`,
   `&&`, `||` y `??`, y **más precedencia** que el operador condicional (el
   ternario). Ante la duda, la documentación pide usar paréntesis.
7. Por defecto todos los pipes son **puros**: solo se ejecutan cuando cambia un
   valor primitivo o la referencia de un objeto. Eso ahorra trabajo, pero
   implica que las mutaciones internas de un array u objeto no se detectan.
8. Un pipe propio es una clase con `@Pipe`, un `name` y un método `transform`;
   conviene implementar también la interfaz `PipeTransform`.
9. El nombre va en `camelCase` sin guiones y la clase en `PascalCase` terminada
   en `Pipe` (`kebabCase` → `KebabCasePipe`).
10. Si hace falta la misma transformación **fuera de la plantilla** (en un
    servicio), lo indicado es una función suelta del tipo `formatDate`,
    `formatCurrency` o `formatNumber`, **no** inyectar la clase del pipe.

**Idea clave:**

> «By default, all pipes are considered `pure`, which means that they only
> execute when a primitive input value (such as a `String`, `Number`, `Boolean`,
> or `Symbol`) or an object reference (such as `Array`, `Object`, `Function`, or
> `Date`) is changed.»
> — [Pipes — angular.dev](https://angular.dev/guide/templates/pipes)

## 3. Para qué sirve y cuándo se utiliza

- Sirve para **formatear lo que ve el usuario**: monedas, fechas, números,
  porcentajes, mayúsculas y minúsculas.
- Sirve para **esperar datos que llegan tarde**: `async` lee el valor de una
  `Promise` o de un `Observable` de RxJS.
- Sirve para **depurar**: `json` convierte un objeto en texto para verlo en
  pantalla mientras desarrollas.
- Sirve para **recortar**: `slice` devuelve una parte de un array o de un texto.
- Sirve para **idiomas y plurales**: `i18nPlural` e `i18nSelect` eligen el texto
  según una clave o un número.
- Se usa cuando el mismo formato se repite en varias plantillas: es entonces
  cuando compensa haberlo escrito una vez.
- No se usa para la lógica de negocio: si el cálculo es una regla de la
  aplicación, va en el componente o en un servicio.

| Pipe incluido | Para qué sirve |
|---|---|
| `currency` | Formatea un número como moneda según el idioma |
| `date` | Formatea una fecha según el idioma |
| `decimal` / `percent` | Números con decimales y porcentajes |
| `uppercase` / `lowercase` / `titlecase` | Cambia las mayúsculas del texto |
| `json` | Muestra un objeto como texto (depurar) |
| `slice` | Devuelve un trozo de un array o de un texto |
| `async` | Lee el valor de una `Promise` o un `Observable` |
| `keyvalue` | Convierte un objeto o `Map` en pares clave-valor |
| `i18nPlural` / `i18nSelect` | Plurales y selección de texto por clave |

## 4. Ejemplo práctico relacionado con DAW

Web de una tienda online que muestra el resumen de una compra. El componente
tiene tres datos: el importe, el nombre de la empresa y la fecha de la compra.

```ts
amount = 123.45;
company = 'acme corporation';
purchasedOn = '2024-07-08';
```

La plantilla los pasa por pipes:

```html
<h1>Compras de {{ company | titlecase }} del {{ purchasedOn | date }}</h1>
<p>Total: {{ amount | currency }}</p>
```

Salida esperada para un navegador configurado en inglés de Estados Unidos, tal y
como la muestra la documentación:

```text
Compras de Acme Corporation del Jul 8, 2024
Total: $123.45
```

En un navegador configurado en español, `currency` y `date` usan las reglas de
ese idioma: el formato lo decide el navegador, no el servidor. **Este ejemplo no
se ha ejecutado**: la salida en español no se ha comprobado en un navegador
real, solo se conoce la documentada para inglés de Estados Unidos.

## 5. Código pequeño comentado

Usar un pipe incluido en Angular:

```ts
import {Component} from '@angular/core';
import {CurrencyPipe, DatePipe} from '@angular/common';  // vienen de @angular/common

@Component({
  selector: 'app-total',
  imports: [CurrencyPipe, DatePipe],   // sin esta línea la plantilla no compila
  template: `
    <p>{{ amount | currency }}</p>     // valor a la izquierda, pipe a la derecha
    <p>{{ compradoEn | date: 'dd/MM/yyyy' }}</p>  // parámetro tras los dos puntos
  `,
})
export class Total {
  amount = 123.45;
  compradoEn = '2024-07-08';
}
```

Crear un pipe propio que convierte un título en texto para una URL:

```ts
import {Pipe, PipeTransform} from '@angular/core';

@Pipe({name: 'kebabCase'})              // nombre en camelCase, sin guiones
export class KebabCasePipe implements PipeTransform {
  transform(valor: string): string {   // primer parámetro: el valor que entra
    return valor.toLowerCase().replace(/ /g, '-');
  }
}
```

Y la lección importante sobre dónde usar la lógica: fuera de la plantilla se usa
una función, no la clase del pipe.

```ts
import {formatDate} from '@angular/common';   // función suelta del mismo paquete

export function formatearFecha(fecha: string): string {
  return formatDate(fecha, 'es-ES', 'dd/MM/yyyy');  // se usa en servicios y clases
}
```

## 6. Diagrama (Mermaid)

Cómo viaja el valor a través de un pipe y de una cadena de pipes:

```mermaid
flowchart LR
  A["amount = 123.45"] -->|"izquierda de la barra"| B["pipe currency"]
  B -->|"devuelve texto"| C["123,45 €"]
  D["fecha = 2024-07-08"] -->|"1º pipe"| E["date"]
  E -->|"2º pipe"| F["uppercase"]
  F --> G["08/07/2024 en mayúsculas"]
```

Qué hace un pipe puro cuando cambian los datos:

```mermaid
flowchart TD
  V{"¿Cambió el valor<br/>o la referencia?"}
  V -->|"Sí"| R["Angular ejecuta el pipe"]
  V -->|"No: mutaste el array<br/>con push()"| N["El pipe no se vuelve<br/>a ejecutar"]
  N --> S["Sustituye la referencia<br/>[...array] o filter/map"]
  S --> R
  R --> P["Valor transformado en pantalla"]
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **Pipe ≠ directiva**: la directiva cambia el DOM o el comportamiento de un
  elemento; el pipe transforma un valor. Se distinguen por el símbolo: `*ngIf`
  es directiva, `| currency` es pipe.
- **Pipe ≠ función normal**: se parecen, pero el pipe está pensado para la
  plantilla y Angular se ahorra llamarlo cuando el valor no ha cambiado.
- **Pipe ≠ función de formato** (`formatDate`, `formatCurrency`): son funciones
  sueltas del mismo `@angular/common` para usar en TypeScript. La documentación
  recomienda esas funciones fuera de la plantilla y **desaconseja inyectar la
  clase del pipe** en un servicio.
- **Pipe ≠ método del componente**: `{{ formatear(123) }}` funciona, pero no es
  la forma idiomática; lo normal es declarar un pipe.
- **La barra `|` no es el OR de JavaScript**: en las plantillas de Angular no
  existen los operadores bit a bit, así que no hay confusión posible.
- **La precedencia engaña**: el pipe se aplica antes que el ternario, así que en
  `{{ activo ? 'sí' : 'no' | uppercase }}` las mayúsculas solo las recibe `'no'`.
  Con paréntesis se evita.

## 8. Errores frecuentes

- **Olvidar declarar el pipe** en `imports`: la plantilla no compila y el error
  no siempre nombra la pieza que falta.
- **Esperar que un pipe puro detecte cambios dentro de un array u objeto**: si
  haces `array.push(...)` sobre la misma variable, la vista puede no
  actualizarse, porque el pipe solo se ejecuta si cambia la referencia. La
  solución es sustituir el array entero (`[...array]`, `filter`, `map`).
- **Marcar el pipe como `pure: false` a la primera de cambio**: la documentación
  advierte de que los pipes impuros pueden tener un coste de rendimiento notable
  si se usan sin cuidado. Si se usa, la convención es llamar al pipe con
  `Impure` en el nombre.
- **Poner guiones en el nombre del pipe**: el `name` va en `camelCase`; la clase
  va en `PascalCase` con `Pipe` al final.
- **Meter la lógica de negocio dentro del pipe**: el pipe es para formatear. Si
  dentro se calcula una regla de la aplicación, cuesta probarlo y se está usando
  en el sitio equivocado.
- **Encadenar sin paréntesis una expresión con ternario o sumas**: el pipe tiene
  menos precedencia que los operadores aritméticos y lógicos, así que el orden
  puede no ser el que esperas.

## 9. Tres preguntas de repaso

1. ¿Qué lado de la barra lleva el valor y qué lado lleva el nombre del pipe?
2. ¿Por qué un pipe puro puede no actualizar la vista si añades un elemento a un
   array, y cuál es la solución recomendada?
3. ¿Cómo se llama el pipe que formatea un número como moneda y qué dos pasos
   hacen falta para usarlo en una plantilla?

### Respuestas

1. El valor de entrada va a la **izquierda** de la barra y el nombre del pipe a
   la **derecha**. Es un operador binario: `{{ amount | currency }}` pasa
   `amount` al pipe `currency`, y los parámetros van después de dos puntos.
2. Porque un pipe puro solo se ejecuta cuando cambia un valor primitivo o la
   referencia de un objeto. Si se muta el mismo array con `push`, Angular
   considera que el valor no ha cambiado y no vuelve a llamarlo. La solución
   recomendada es sustituir la referencia del array completo, por ejemplo con
   `[...array]`, `filter` o `map`, en lugar de marcar el pipe como impuro.
3. Se llama `currency` (la clase es `CurrencyPipe`). Hacen falta dos pasos:
   importarlo de `@angular/common` y añadirlo al array `imports` del componente.
   Sin los dos, la plantilla no compila.

## 10. Términos relacionados

- [Directivas de Angular (resumen)](directivas-angular.md) — la otra pieza diaria
  de la plantilla: directivas frente a pipes.
- [Angular standalone vs Ng Module](angular-standalone-vs-ngmodule.md) — por qué
  los pipes se declaran en el array `imports` de cada componente.
- [Signals en Angular](signals-angular.md) — los valores que lees de un signal y
  que luego formateas con un pipe.
- [@Input y @Output con EventEmitter en Angular](input-output-eventemitter-angular.md) —
  los datos que un componente hijo recibe del padre y muestra formateados.
- [HTTP](http.md) — de dónde vienen los datos que se formatean con `date` o
  `currency`.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: componente de Angular, plantilla,
enlazado (*binding*), pipes asíncronos con RxJS y formularios.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (documentación oficial, en inglés):
  - [Pipes — angular.dev](https://angular.dev/guide/templates/pipes): definición
    y origen del símbolo `|`, que las plantillas no admiten operadores bit a
    bit, los dos pasos para usar un pipe, encadenado de izquierda a derecha,
    parámetros con `:`, precedencia del operador, pipes puros e impuros,
    convención de nombres, funciones `formatDate` / `formatCurrency` /
    `formatNumber` / `formatPercent` y el consejo de no inyectar la clase del
    pipe.
  - [Anatomy of a component — angular.dev](https://angular.dev/guide/components):
    el array `imports` como sitio donde se declaran los pipes que usa la
    plantilla.
- Límites:
  - Documentación leída en su versión **v22**. En la lista de pipes incluidos de
    esa página ninguno aparece marcado como obsoleto, pero es una lectura de la
    página, no una comprobación pieza por pieza en el código fuente.
  - **No se ha creado ni ejecutado ningún proyecto Angular en esta sesión**: los
    fragmentos son ejemplos escritos a partir de la documentación, no plantillas
    compiladas. La salida de la sección 4 es la que documenta Angular para
    inglés de Estados Unidos; la versión en español no se ha comprobado.
  - Los pipes `async` y `keyvalue` se mencionan sin explicar: su manejo con
    RxJS y con objetos merece ficha propia.
  - Los diagramas Mermaid **no se han validado automáticamente**.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->