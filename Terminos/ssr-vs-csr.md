---
termino: SSR vs CSR
fecha_creacion: 2026-12-01
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [renderizado, frontend, servidor, navegador]
---

# SSR vs CSR

## 1. Definición breve

**SSR** (*server-side rendering*, renderizado en el servidor): el servidor
genera el HTML con el contenido ya dentro y lo envía listo para mostrar.

**CSR** (*client-side rendering*, renderizado en el cliente): el servidor envía
un HTML casi vacío y un archivo JavaScript; es el **navegador** el que genera el
HTML y pinta el contenido.

No son técnicas exclusivas: se pueden usar juntas en la misma aplicación. Lo
habitual hoy es **SSR para la primera carga** (para que se vea algo rápido y lo
puedan leer los buscadores) y **CSR a partir de ahí** (para navegar sin recargar).

## 2. Explicación paso a paso

**Cómo funciona SSR**

1. El navegador pide una URL, por ejemplo `/tareas`.
2. El servidor recibe la petición y busca los datos que necesita (consulta a la
   base de datos o a otra API).
3. El servidor **construye el HTML** con esos datos ya escritos dentro.
4. Envía ese HTML: llega casi completo, así que el navegador lo pinta enseguida.
5. Después se descarga el JavaScript, que se limita a **activar** lo que ya se
   ve (botones, formularios). Ese paso se llama *hidratación*.

**Cómo funciona CSR**

1. El navegador pide la misma URL `/tareas`.
2. El servidor responde con un HTML que casi no tiene contenido: solo un
   contenedor vacío (por ejemplo `<div id="root"></div>`) y el enlace al
   `bundle.js`.
3. El navegador descarga y ejecuta ese JavaScript.
4. El JavaScript pide los datos a una API (`/api/tareas`) y recibe JSON.
5. Con esos datos crea el HTML en memoria y lo inserta en la página usando el
   DOM. Entonces se ve el contenido.

La diferencia esencial: **en SSR el HTML se escribe en el servidor; en CSR lo
escribe el JavaScript del navegador.**

## 3. Para qué sirve y cuándo se utiliza

- **SSR** sirve para que la primera carga muestre contenido cuanto antes. Se usa
  cuando importa el **SEO** (que los buscadores lean el texto), cuando hay
  contenido público que deben leer también las vistas de previa de las redes
  sociales, y cuando se quiere que la página sea usable aunque el JavaScript
  falle o esté desactivado.
- **CSR** sirve para que la aplicación sea muy interactiva: navegar entre
  secciones sin recargar la página y responder al instante. Se usa en aplicaciones
  tipo panel de control, correo, tableros, etc.
- **Juntos**: SSR para la primera pantalla y CSR para todo lo demás. Es lo que
  hacen los frameworks modernos (React, Vue, Angular, Svelte ofrecen SSR).

Ventajas de SSR, según la documentación de MDN:

- **Accesibilidad**: la página es utilizable sin JavaScript (aunque sin
  interactividad).
- **Buscadores y previsualizaciones**: los rastreadores leen el contenido sin
  ejecutar JavaScript. Los buscadores grandes sí ejecutan JavaScript, pero las
  herramientas que generan la vista previa al compartir un enlace suelen no
  hacerlo.
- **Rendimiento**: el servidor sabe de antemano qué datos necesita y puede
  pedirlos todos de una vez; en CSR el cliente a veces descubre las dependencias
  mientras pinta y encadena peticiones una detrás de otra.

Ventajas de CSR:

- **Interactividad**: los cambios de página no recargan todo.
- **Menos carga en el servidor**: tras la carga inicial, las siguientes
  actualizaciones piden solo datos (JSON) a la API, no páginas HTML completas.

Las dos técnicas tienen **costes de rendimiento**, y por eso se combinan.

## 4. Ejemplo práctico relacionado con DAW

Una lista de tareas con una API REST hecha con Spring Boot:

- **SSR** (por ejemplo con Thymeleaf en el servidor): al abrir `/tareas`, el
  servidor consulta la base de datos, escribe el `<ul>` con las tareas y lo
  envía. El usuario ve la lista en cuanto llega el HTML.
- **CSR** (Angular o React): al abrir `/tareas`, el servidor solo envía el
  `index.html` y los archivos JavaScript. El navegador ejecuta la app, esta hace
  `GET /api/tasks`, recibe JSON y pinta la lista. Durante unos instantes la
  pantalla está vacía o con un "cargando".
- **Mixto**: la primera pantalla la escribe el servidor (para que se vea rápido
  y la indexen) y los clics siguientes los gestiona el navegador sin recargar.

## 5. Código pequeño comentado

Lo que devuelve el servidor en SSR: el contenido ya está en el HTML.

```html
<ul id="tareas">
  <li>Comprar pan</li>
  <li>Estudiar DAW</li>
</ul>
```

Lo que devuelve el servidor en CSR: un HTML vacío y un script.

```html
<div id="tareas"></div>
<script src="bundle.js"></script>
```

Y el JavaScript de CSR pide los datos y pinta:

```js
const respuesta = await fetch('/api/tasks');   // pide los datos
const tareas = await respuesta.json();         // los convierte de JSON
const lista = document.getElementById('tareas');
tareas.forEach(t => {
  const li = document.createElement('li');
  li.textContent = t.titulo;
  lista.appendChild(li);                       // crea el HTML en el navegador
});
```

## 6. Diagrama (Mermaid)

SSR: el servidor escribe el HTML.

```mermaid
flowchart TD
  N["Navegador"] -->|"1. GET /tareas"| S["Servidor"]
  S -->|"2. Pide los datos"| DB[("Base de datos")]
  DB -->|"3. Devuelve los datos"| S
  S -->|"4. HTML completo con las tareas"| N
  N -->|"5. Pinta enseguida"| U["El usuario ve la lista"]
```

CSR: el navegador escribe el HTML.

```mermaid
flowchart TD
  N["Navegador"] -->|"1. GET /tareas"| S["Servidor"]
  S -->|"2. HTML casi vacío + bundle.js"| N
  N -->|"3. Ejecuta el JavaScript"| N
  N -->|"4. GET /api/tasks"| API["Servidor de datos"]
  API -->|"5. JSON"| N
  N -->|"6. Crea el HTML con el DOM"| U["El usuario ve la lista"]
```

Combinación habitual: SSR la primera vez, CSR después.

```mermaid
flowchart LR
  subgraph Primera["Primera carga (SSR)"]
    A["Servidor envía HTML con contenido"]
  end
  subgraph Despues["Después (CSR)"]
    B["Hidratación: el JS toma el control"]
    C["Cambios de ruta sin recargar"]
  end
  A --> B --> C
```

## 7. Conceptos con los que se suele confundir

- **SPA y CSR**: una SPA (aplicación de una sola página) carga un único documento
  HTML y va cambiando su contenido con JavaScript. Suele usar CSR, pero no es lo
  mismo: la SPA es el tipo de aplicación y CSR es la forma de renderizar. Una
  SPA puede renderizarse en el servidor.
- **SSR y SSG** (sitio estático generado): en SSG el HTML se genera **al
  construir** el sitio, no en cada petición. Es SSR "congelado": no hay servidor
  que escriba HTML por cada visita.
- **Hidratación**: paso en el que el JavaScript del navegador "toma el control"
  del HTML que trajo del servidor y añade la interactividad.
- **Renderizar** y **cargar**: una página CSR puede "cargar" rápido (pocos KB) y
  sin embargo tardar en *mostrar* algo, porque el contenido se pinta después.

## 8. Errores frecuentes

- **Pensar que CSR es gratis para el SEO**: los buscadores grandes ejecutan
  JavaScript, pero las previsualizaciones de redes sociales y algunos rastreadores
  no. Si el contenido importa, hace falta SSR (o generación estática).
- **Pensar que SSR significa "sin JavaScript"**: la página SSR se ve antes, pero
  los botones y el enrutado siguen necesitando JavaScript.
- **Pensar que SSR y CSR se excluyen**: se combinan sin problema.
- **Comparar sin medir**: SSR tarda más en responder el servidor (tiene que
  buscar datos y escribir HTML) y CSR tarda más en mostrar contenido. Dónde
  conviene cada uno depende de cada app.
- **Confundir velocidad de descarga con velocidad de uso**: en CSR baja muy
  poco HTML, pero el usuario no ve nada útil hasta que se ejecuta el JavaScript.

## 9. Tres preguntas de repaso

1. ¿Quién escribe el HTML en SSR y quién en CSR?
2. ¿Qué problema tiene el CSR para los buscadores y las previsualizaciones de
   enlaces?
3. ¿Qué es la hidratación y en qué técnica se produce?

### Respuestas

1. En SSR lo escribe el servidor; en CSR lo escribe el JavaScript que se ejecuta
   en el navegador.
2. Que el contenido no está en el HTML recibido, sino que se genera después; hay
   rastreadores que no ejecutan JavaScript y no ven nada. La solución es SSR o
   generar el HTML en el momento de construir el sitio.
3. Es el paso en el que el JavaScript del navegador toma el control del HTML que
   envió el servidor (SSR) para añadir interactividad.

## 10. Términos relacionados

- [HTTP](Terminos/http.md) — el protocolo que transporta la petición y la
  respuesta.
- [Códigos de estado HTTP](Terminos/codigos-estado.md) — el 200 que llega con el
  HTML o el JSON.
- [Tomcat Servlet](Terminos/tomcat-servlet.md) — el servlet que, en Java, escribe
  el HTML en una aplicación con SSR.
- [Anotaciones de Spring Boot para una API REST](Terminos/anotaciones-api-rest-spring.md) —
  la API JSON que consume una aplicación CSR.
- [Server-side rendering (SSR) en MDN](https://developer.mozilla.org/en-US/docs/Glossary/SSR) —
  definición oficial.
- [Client-side rendering (CSR) en MDN](https://developer.mozilla.org/en-US/docs/Glossary/CSR) —
  definición oficial.
- [SPA en MDN](https://developer.mozilla.org/en-US/docs/Glossary/SPA) —
  qué es una aplicación de una sola página.

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (documentación de MDN):
  - [Server-side rendering (SSR)](https://developer.mozilla.org/en-US/docs/Glossary/SSR)
  - [Client-side rendering (CSR)](https://developer.mozilla.org/en-US/docs/Glossary/CSR)
  - [SPA (Single-page application)](https://developer.mozilla.org/en-US/docs/Glossary/SPA)
- Límites: **no** se ha probado con un framework real (React, Vue, Angular,
  Svelte) ni medido ningún tiempo de carga; no se ha comprobado el
  comportamiento de buscadores concretos. Los diagramas **necesitan comprobación
  visual** (no se validan automáticamente).

## 12. Mis notas

<!-- reservado para la estudiante. No borrar ni sobrescribir. -->