---
termino: Angular standalone vs Ng Module
fecha_creacion: 2026-10-05
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [angular, typescript, frontend, componentes, modulos, organizacion-codigo]
---

# Angular standalone vs Ng Module

## 1. Definición breve

**Ng Module** (módulo de Angular, `@NgModule`) y **standalone** (independiente) son
las dos formas que tiene Angular de organizar una aplicación y de decirle a cada
componente qué otros componentes, directivas y pipes puede usar en su plantilla.

El problema que resuelven es único: cuando en una plantilla aparece `| currency` o
`@if`, Angular necesita saber de dónde sale esa pieza. Con un Ng Module la
respuesta está en una clase contenedora que vive en otro archivo. Con un
componente **standalone** la respuesta está en el propio componente, en el array
`imports` de su decorador `@Component`.

Sobre los nombres: `Ng` es el prefijo que Angular pone a sus propias piezas
(`@NgModule`, `NgIf`, `NgFor`), y *standalone* es un adjetivo inglés que significa
«independiente, que se sostiene solo».

## 2. Explicación paso a paso

1. Un componente es una clase de TypeScript con su plantilla HTML. Esa plantilla
   usa piezas ajenas: otros componentes, directivas como `@if` y pipes como
   `currency`. Angular no reconoce esas piezas si no se declaran en algún sitio.
2. **Ng Module**: una clase con el decorador `@NgModule` y unas propiedades de
   metadatos. `declarations` dice «estas piezas son mías», `imports` dice «estas
   las uso yo», `exports` dice «estas las dejo ver a quien me importe» y
   `providers` dice «estos servicios aporto al inyector».
3. Para declararse dentro de un módulo, la pieza tiene que estar marcada con
   `standalone: false`. Si no lo está, Angular no la acepta en `declarations`.
4. **Standalone**: el array `imports` del propio `@Component` es la única lista
   que hace falta. No hay clase contenedora: cada pieza alista lo que usa y se
   usa directamente en la plantilla.
5. Desde **Angular 19** los componentes se crean standalone por defecto. En
   versiones anteriores a la 19.0.0, la opción `standalone` valía `false` si no
   se escribía a mano.
6. Los arrays tienen reglas distintas: el `imports` de un NgModule acepta otros
   NgModules y también piezas standalone; `declarations` solo acepta piezas con
   `standalone: false`; `exports` puede reexportar lo declarado y también lo
   importado.
7. Angular detecta si la misma pieza se declara en dos NgModules distintos y lo
   reporta como error.
8. El arranque de la aplicación también tiene dos versiones:
   `bootstrapApplication(App)` frente a
   `platformBrowser().bootstrapModule(AppModule)`.
9. Las dos formas conviven: un componente standalone puede aparecer en el
   `imports` de un NgModule, y un archivo creado con Angular 19 o superior ya
   nace standalone sin escribir `standalone: true`.
10. La migración no es «todo o nada»: la guía oficial permite convertir carpetas
    o rutas concretas del proyecto y dejar el resto intacto.

**Idea clave:**

> «By default, Angular components are *standalone*, meaning that you can directly
> add them to the `imports` array of other components.»
> — [Anatomy of a component — angular.dev](https://angular.dev/guide/components)

> «The Angular team recommends using standalone components instead of `NgModule`
> for all new code. Use this guide to understand existing code built with
> `@NgModule`.»
> — [NgModules — angular.dev](https://angular.dev/guide/ngmodules/overview)

## 3. Para qué sirve y cuándo se utiliza

- Sirve para que Angular sepa **de dónde sale cada pieza** que usa una plantilla,
  antes de compilarla.
- **Standalone** sirve para código nuevo: cada componente muestra de un vistazo
  qué necesita, sin saltar a otro archivo para saber de dónde viene una
  directiva o un pipe.
- **Ng Module** sirve para mantener código existente y para consumir librerías
  que todavía publican su API como módulos.
- Se usa Ng Module cuando el proyecto agrupa piezas que siempre viajan juntas
  (un módulo compartido) o cuando necesita aportar servicios con `providers`.
- Se usa standalone cuando el componente es la unidad de trabajo: es lo que
  genera Angular CLI para código nuevo desde la versión 19.
- No hay que elegir una opción para todo el proyecto: las dos se pueden mezclar
  en la misma aplicación.

| Pregunta | Ng Module | Componente standalone |
|---|---|---|
| Dónde se dice qué usa | `imports` del `@NgModule` | `imports` del `@Component` |
| Dónde se declara | `declarations` del módulo | En ningún sitio: se usa directo |
| Cómo se comparte | `exports` del módulo | El `imports` de quien lo use |
| Servicios que aporta | `providers` del módulo | `providers` del componente o del servicio |
| Arranque de la app | `bootstrapModule` | `bootstrapApplication` |
| Recomendación actual | Entender y mantener código existente | Todo el código nuevo |

## 4. Ejemplo práctico relacionado con DAW

Web de una tienda online que muestra el precio de un producto formateado como
moneda europea. Con las dos organizaciones el resultado en pantalla es el mismo;
lo que cambia es dónde se escribe la dependencia.

```text
1. El componente Precio tiene importe = 123.45 y quiere mostrarlo como 123,45 €
2. FORMA STANDALONE:
   - precio.ts        -> @Component({imports: [CurrencyPipe], ...})
   - resultado en pantalla: <p>123,45 €</p>
3. FORMA NG MODULE:
   - precio.ts        -> @Component({standalone: false, ...})
   - precio.module.ts -> declarations: [Precio], imports: [CommonModule]
   - resultado en pantalla: <p>123,45 €</p>
4. Con standalone hace falta 1 archivo; con Ng Module, 2
5. Si mañana otra pantalla quiere el mismo pipe:
   - standalone: lo importa ella también en su array imports
   - Ng Module: importa PrecioModule entero (arrastra lo que exports traiga)
```

El resultado esperado en pantalla es el mismo texto con la moneda formateada
según el idioma del navegador. **Este ejemplo no se ha ejecutado**: no se ha
creado ni compilado ningún proyecto Angular para esta ficha.

## 5. Código pequeño comentado

La misma ficha de precio escrita como componente **standalone**:

```ts
import {Component} from '@angular/core';
import {CurrencyPipe} from '@angular/common';   // el pipe viene de @angular/common

@Component({
  selector: 'app-precio',
  imports: [CurrencyPipe],                     // aquí se declara lo que usa la plantilla
  template: `<p>{{ importe | currency:'EUR' }}</p>`,
})
export class Precio {
  importe = 123.45;                            // valor que transforma el pipe
}
```

La misma ficha metida en un **Ng Module** (el componente necesita
`standalone: false`):

```ts
@Component({
  selector: 'app-precio',
  standalone: false,                           // obligatorio para poder declararlo
  template: `<p>{{ importe | currency:'EUR' }}</p>`,
})
export class Precio {
  importe = 123.45;
}
```

```ts
import {NgModule} from '@angular/core';
import {CommonModule} from '@angular/common';  // reúne pipes y directivas comunes

@NgModule({
  imports: [CommonModule],                    // «estos los uso yo»
  declarations: [Precio],                     // «este componente es mío»
  exports: [Precio],                         // «quien me importe puede usarlo»
})
export class PrecioModule {}
```

Y el arranque de la aplicación, que también tiene dos sabores:

```ts
import {bootstrapApplication} from '@angular/platform-browser';
import {App} from './app/app';

bootstrapApplication(App);                    // standalone: un componente raíz
```

```ts
import {platformBrowser} from '@angular/platform-browser';
import {AppModule} from './app/app.module';

platformBrowser().bootstrapModule(AppModule); // Ng Module: arranca desde el módulo raíz
```

## 6. Diagrama (Mermaid)

Dónde vive la lista de dependencias, que es la diferencia de verdad:

```mermaid
flowchart TD
  subgraph S["Standalone: la lista vive en el componente"]
    S1["Componente Precio<br/>@Component"] -->|"imports: [CurrencyPipe]"| S2["CurrencyPipe<br/>de @angular/common"]
  end
  subgraph N["Ng Module: la lista vive en el módulo"]
    N1["Componente Precio<br/>standalone: false"] -->|"declarations"| N2["PrecioModule"]
    N2 -->|"exports"| N3["Otro componente<br/>importa el módulo entero"]
  end
```

Cómo se decide entre una y otra:

```mermaid
flowchart TD
  D{"¿Es código nuevo?"}
  D -->|Sí| U["Componente standalone<br/>imports en @Component"]
  D -->|No: código existente<br/>o librería en NgModules| K["Mantener el Ng Module"]
  U -->|"puede convivir con"| K
  U --> B["bootstrapApplication(App)"]
  K --> B2["platformBrowser().bootstrapModule(AppModule)"]
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **Standalone ≠ «sin imports»**: significa «sin módulo que lo agrupe», no «sin
  dependencias». El array `imports` sigue siendo obligatorio para poder usar
  otras piezas en la plantilla.
- **`imports` del componente ≠ `imports` del Ng Module**: en el componente son
  las piezas que usa su plantilla; en el módulo son los módulos y piezas
  standalone que el módulo consume y puede reexportar.
- **`declarations` ≠ `exports`**: `declarations` es «esto es mío» y solo acepta
  piezas con `standalone: false`; `exports` es «esto lo dejo ver» y funciona
  sobre lo declarado y también sobre lo importado.
- **`standalone: false` ≠ «desactivar»**: no apaga nada, solo marca la pieza para
  que se pueda declarar dentro de un NgModule.
- **NgModule ≠ `CommonModule`**: `CommonModule` es un NgModule concreto que trae
  las directivas y pipes comunes (`NgIf`, `NgFor`, `CurrencyPipe`…). Con
  componentes standalone no hace falta: se importan las piezas sueltas.
- **NgModule ≠ *lazy loading*** (carga perezosa de rutas): el módulo organiza
  piezas; la carga perezosa decide qué se descarga y cuándo. Son cuestiones
  independientes que a menudo aparecen juntas en proyectos antiguos.

## 8. Errores frecuentes

- **Declarar una pieza standalone en `declarations`**: Angular no compila y avisa
  de que la pieza debe marcarse como `standalone: false`. Se quita de
  `declarations` o se marca.
- **Declarar la misma pieza en dos NgModules**: la documentación indica que
  Angular reporta un error si encuentra la misma pieza declarada más de una vez.
  La solución es quedarse con un solo módulo que la declare y la exporte.
- **Migrar con errores de compilación o sin rama limpia**: la guía pide Angular
  15.2.0 o superior, un proyecto que compile sin errores y una rama de Git
  limpia. El esquemático se apoya en análisis estático y falla si el código no
  compila.
- **Confiar en que la migración deja los tests correctos**: la guía advierte de
  que, como los tests unitarios no se compilan por adelantado (*AoT*), los
  `imports` que añade a los componentes en los tests pueden no ser enteramente
  correctos. Hay que revisarlos a mano.
- **Esperar que el esquemático borre todos los NgModules**: solo borra los que va
  a dejar un comentario `TODO` en los que no puede. Los seguros son los que no
  tienen `declarations`, `providers`, componentes de `bootstrap`, imports de
  `ModuleWithProviders` ni miembros de clase; el resto se quita a mano.
- **Creer que hay que migrar el proyecto entero de una vez**: la migración
  acepta la opción `--path` para convertir carpetas concretas y comprobar tras
  cada paso que todo sigue funcionando.

## 9. Tres preguntas de repaso

1. ¿Qué significa exactamente que un componente sea «standalone»? ¿Quiere decir
   que no necesita nada?
2. ¿En qué propiedad va cada cosa: lo que el componente usa, lo que el módulo
   declara y lo que el módulo deja ver?
3. ¿Por qué la documentación recomienda standalone y en qué situaciones conviene
   conservar un NgModule?

### Respuestas

1. Significa que la pieza no depende de un NgModule que la agrupe: se usa
   directamente y lista sus dependencias en el array `imports` de su `@Component`.
   Desde Angular 19 es el comportamiento por defecto. No quiere decir que no
   necesite nada: las dependencias siguen siendo obligatorias, solo cambia dónde
   se escriben.
2. En un componente standalone, todo se reduce al array `imports` del
   `@Component`. En un NgModule, `declarations` es lo que el módulo declara como
   suyo (exige `standalone: false`), `imports` es lo que consume y `exports` es lo
   que deja visible para los módulos y componentes que lo importen.
3. Para código nuevo porque cada pieza se entiende sola y evita archivos de
   módulo que solo repiten imports. Conviene conservar el NgModule al mantener
   código existente, al consumir librerías publicadas como módulos y cuando el
   proyecto necesita aportar servicios con `providers`.

## 10. Términos relacionados

- [Directivas de Angular (resumen)](directivas-angular.md) — las piezas de
  plantilla (`@if`, `@for`) que hay que declarar en `imports`.
- [Pipes en Angular](pipes-angular.md) — otra pieza que se alista en el array
  `imports` del componente.
- [Signals en Angular](signals-angular.md) — el estado del componente, que se
  declara como propiedades sin necesidad de módulo.
- [@Input y @Output con EventEmitter en Angular](input-output-eventemitter-angular.md) —
  la comunicación entre componentes, igual de válida con o sin NgModules.
- [HTTP](http.md) — de dónde vienen los datos que muestran los componentes.
- [CI/CD](ci-cd.md) — cómo se compila y publica una aplicación Angular.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: componente de Angular, inyección de
dependencias, `CommonModule`, carga perezosa de rutas y enrutado con el Router.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (documentación oficial, en inglés):
  - [Anatomy of a component — angular.dev](https://angular.dev/guide/components):
    el array `imports` como forma de declarar dependencias, «standalone por
    defecto» y la nota de que antes de la 19.0.0 la opción valía `false`.
  - [NgModules — angular.dev](https://angular.dev/guide/ngmodules/overview):
    definición de NgModule, `declarations`, `imports`, `exports`, `providers`,
    los patrones `forRoot`/`forChild`, el error por pieza declarada dos veces, el
    requisito de `standalone: false` y la recomendación de `bootstrapApplication`
    frente a `bootstrapModule`.
  - [Migrate an existing Angular project to standalone — angular.dev](https://angular.dev/reference/migrations/standalone):
    comando `ng generate @angular/core:standalone`, requisitos previos (Angular
    15.2.0+, compilar sin errores, rama limpia), los tres pasos, qué módulos se
    pueden borrar solos y el aviso sobre los tests unitarios.
- Límites:
  - Documentación leída en su versión **v22**. Las afirmaciones sobre versiones
    («standalone por defecto desde la 19», «Angular 15.2.0 o superior para la
    migración») proceden de estas páginas, no de una prueba hecha aquí.
  - **No se ha creado ni ejecutado ningún proyecto Angular en esta sesión**: los
    fragmentos de código son ejemplos escritos a partir de la documentación, no
    archivos compilados.
  - La comparación con la carga perezosa (*lazy loading*) de la sección 7 es una
    acotación para evitar confusiones; no se desarrolla porque corresponde a otro
    término.
  - Los diagramas Mermaid **no se han validado automáticamente**.

## 12. Mis notas

<!-- reserving esta sección para la estudiante. No borrar ni sobrescribir. -->