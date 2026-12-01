---
termino: SSR vs CSR
fecha_creacion: 2026-12-01
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [renderizado, frontend, servidor, navegador, hidratacion, seo]
---

# SSR vs CSR

## 1. Definición breve

**SSR** (*server-side rendering*, renderizado en el servidor): el servidor genera
el HTML con el contenido ya dentro y lo envía listo para mostrar.

**CSR** (*client-side rendering*, renderizado en el cliente): el servidor envía un
HTML casi vacío y un archivo JavaScript; es el **navegador** el que genera el HTML
y pinta el contenido.

No son técnicas exclusivas: se pueden usar juntas en la misma aplicación. MDN lo
dice sin rodeos: *«Both techniques are not mutually exclusive and can be used
together in the same application»*. Lo habitual hoy es **SSR para la primera
carga** (para que se vea algo pronto y lo puedan leer los buscadores) y **CSR a
partir de ahí** (para navegar sin recargar).

## 2. Explicación paso a paso

**Cómo funciona SSR**

1. El navegador pide una URL, por ejemplo `/tareas`.
2. El servidor recibe la petición y busca los datos que necesita (consulta a la
   base de datos o a otra API).
3. El servidor **construye el HTML** con esos datos ya escritos dentro.
4. Envía ese HTML: llega casi completo, así que el navegador lo pinta enseguida.
5. Después se descarga el JavaScript, que se limita a **activar** lo que ya se ve
   (botones, formularios). Ese paso se llama *hidratación*.

**Cómo funciona CSR**

1. El navegador pide la misma URL `/tareas`.
2. El servidor responde con un HTML que casi no tiene contenido: solo un
   contenedor vacío (por ejemplo `<div id="root"></div>`) y el enlace al
   `bundle.js`.
3. El navegador descarga y ejecuta ese JavaScript.
4. El JavaScript pide los datos a una API (`/api/tasks`) y recibe JSON.
5. Con esos datos crea el HTML en memoria y lo inserta en la página usando el
   DOM. Entonces se ve el contenido.

La diferencia esencial: **en SSR el HTML se escribe en el servidor; en CSR lo
escribe el JavaScript del navegador.**

**Idea clave:** la definición oficial de MDN deja claro que la oposición es de
lugar, no de exclusividad: *«Server-side rendering (SSR) refers to the practice of
generating HTML content on the server and sending it to the client. SSR is opposed
to client-side rendering, where the client generates the HTML content using
JavaScript»* ([MDN — Server-side rendering](https://developer.mozilla.org/en-US/docs/Glossary/SSR)).

## 3. Para qué sirve y cuándo se utiliza

- Sirve para que la **primera carga muestre contenido cuanto antes**: el HTML ya
  trae el texto dentro.
- Sirve para que los **rastreadores** y las vistas de previa de los enlaces puedan
  leer el texto sin ejecutar JavaScript.
- Sirve para que la página sea **usable aunque JavaScript falle** o esté
  desactivado (sin interactividad, pero con contenido).
- Sirve para que la aplicación sea **muy interactiva**: navegar entre secciones sin
  recargar y responder al instante.
- Sirve para **reducir la carga del servidor**: tras la carga inicial, las
  siguientes actualizaciones piden solo datos (JSON), no páginas HTML completas.
- Se usa combinada: SSR en la primera pantalla y CSR después. Es lo que ofrecen
  los frameworks modernos (React, Vue, Angular, Svelte).

| Aspecto | SSR | CSR |
|---|---|---|
| Quién escribe el HTML | el servidor | el JavaScript del navegador |
| Primera carga | contenido visible en cuanto llega el HTML | se ve contenido tras descargar y ejecutar el JS |
| Buscadores y previas de enlaces | leen el contenido directamente | necesitan ejecutar JavaScript |
| Sin JavaScript | el contenido se ve, sin interactividad | no se ve nada |
| Interactividad después | requiere hidratación y enrutado en cliente | navegación sin recargar |
| Carga del servidor | construye HTML en cada petición | tras la carga inicial, envía solo datos |
| Dónde aparece el error | en el servidor (log) | en la consola del navegador |

## 4. Ejemplo práctico relacionado con DAW

Una lista de tareas con una API REST.

- **SSR** (por ejemplo con Thymeleaf sobre un servlet): al abrir `/tareas`, el
  servidor consulta la base de datos, escribe el `<ul>` con las tareas y lo envía.
  Resultado esperado: el usuario ve la lista en cuanto llega el HTML.
- **CSR** (Angular o React): al abrir `/tareas`, el servidor solo envía el
  `index.html` y los archivos JavaScript. El navegador ejecuta la app, esta hace
  `GET /api/tasks`, recibe JSON y pinta la lista. Resultado esperado: durante unos
  instantes la pantalla está vacía o con un aviso de «cargando».
- **Mixto**: la primera pantalla la escribe el servidor y los clics siguientes los
  gestiona el navegador sin recargar.

**No se ha ejecutado ningún proyecto** con estas técnicas en esta sesión: las
descripciones anteriores son el comportamiento documentado, no una prueba.

## 5. Código pequeño comentado

Lo que devuelve el servidor en SSR, con una plantilla Thymeleaf: el contenido ya
está en el HTML.

```html
<ul id="tareas">
  <li th:each="t : ${tareas}" th:text="${t.titulo}">Comprar pan</li>
</ul>
<!-- El valor de ${tareas} lo calcula el servidor antes de enviar el HTML -->
```

Lo que devuelve el servidor en CSR: un HTML vacío y un script.

```html
<div id="tareas"></div>
<script src="bundle.js"></script>
<!-- El contenido no está aquí: lo escribirá bundle.js en el navegador -->
```

Y el JavaScript de CSR pide los datos y pinta:

```js
const respuesta = await fetch('/api/tasks');   // pide los datos al servidor
const tareas = await respuesta.json();         // convierte el JSON recibido
const lista = document.getElementById('tareas');
tareas.forEach(t => {
  const li = document.createElement('li');     // crea el elemento en memoria
  li.textContent = t.titulo;                   // escribe el texto
  lista.appendChild(li);                       // lo inserta en la página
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
  S -->|"6. Después descarga el JS y se hidrata"| N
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

> Los diagramas **no se validan automáticamente**: ábrelos en Obsidian, en GitHub
> o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **SPA (Single-page application) ≠ CSR**: una SPA carga un único documento HTML y
  va cambiando su contenido con JavaScript. Suele usar CSR, pero no es lo mismo:
  la SPA es el tipo de aplicación y CSR es la forma de renderizar. MDN lo advierte
  en su página de CSR: *«single-page applications do not require the site to be
  CSR»*.
- **SSR ≠ SSG** (*static site generation*): en SSG el HTML se genera **al
  construir** el sitio, no en cada petición. MDN describe el SSG como un software
  que genera sitios estáticos *«do not have server-side logic, so for any given
  URL, all users will receive the same content»*. Es SSR «congelado»: no hay
  servidor que escriba HTML en cada visita.
- **Hidratación ≠ renderizado**: la hidratación es el paso en el que el JavaScript
  del navegador toma el control del HTML que envió el servidor y añade
  interactividad. No vuelve a escribir la página desde cero.
- **Cargar ≠ mostrar**: una página CSR puede descargar pocos bytes y tardar en
  *mostrar* algo, porque el contenido se pinta después. Una SSR descarga más y
  muestra antes.
- **SSR ≠ «sin JavaScript»**: la página SSR se ve antes, pero los botones y el
  enrutado siguen necesitando JavaScript.

## 8. Errores frecuentes

- **Pensar que CSR es gratis para el SEO**: los buscadores grandes ejecutan
  JavaScript, pero las vistas de previa de los enlaces y algunos rastreadores no.
  Si el contenido importa, hace falta SSR o generación estática.
- **Pensar que SSR significa «sin JavaScript»**: sin JavaScript la página se ve,
  pero no funciona. La hidratación es obligatoria para la interacción.
- **Pensar que SSR y CSR se excluyen**: se combinan sin problema y es lo que hacen
  los frameworks modernos.
- **Comparar sin medir**: SSR tarda más en responder el servidor (busca datos y
  escribe HTML) y CSR tarda más en mostrar contenido. Dónde conviene cada uno
  depende de cada aplicación.
- **Hidratar mal**: si el HTML del servidor y el que genera el cliente no coinciden,
  el navegador descarta el trabajo del servidor y vuelve a pintar. El resultado es
  que se paga el SSR sin aprovecharlo.
- **Confundir la lentitud de la API con la del renderizado**: si `/api/tasks` tarda
  dos segundos, la página CSR tardará dos segundos tenga el renderizado que tenga.

## 9. Tres preguntas de repaso

1. ¿Quién escribe el HTML en SSR y quién en CSR?
2. ¿Qué problema tiene el CSR para los buscadores y las vistas de previa de
   enlaces?
3. ¿Qué es la hidratación y en qué técnica se produce?

### Respuestas

1. En SSR lo escribe el servidor, antes de enviar la respuesta; en CSR lo escribe
   el JavaScript que se ejecuta en el navegador, después de recibir los datos.
2. Que el contenido no está en el HTML recibido, sino que se genera después. Hay
   rastreadores y herramientas de vista previa que no ejecutan JavaScript y no ven
   nada. La solución es SSR o generar el HTML al construir el sitio.
3. Es el paso en el que el JavaScript del navegador toma el control del HTML que
   envió el servidor para añadir interactividad. Ocurre en las aplicaciones que
   usan SSR y luego CSR en la misma página.

## 10. Términos relacionados

- [Tomcat Servlet](tomcat-servlet.md) — el servlet que, en Java, escribe el HTML en
  una aplicación con SSR.
- [Anotaciones de Spring Boot para una API REST](anotaciones-api-rest-spring.md) —
  la API JSON que consume una aplicación CSR.
- [Códigos de estado HTTP](codigos-estado.md) — el 200 que llega con el HTML o con
  el JSON.
- [HTTP](http.md) — el protocolo que transporta la petición y la respuesta.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear fichas propias para: SPA, SSG, hidratación, Thymeleaf,
Single-page application.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (documentación oficial):
  - [MDN — Server-side rendering (SSR)](https://developer.mozilla.org/en-US/docs/Glossary/SSR)
    (definición, beneficios de accesibilidad, rastreadores y rendimiento, y la
    combinación con CSR).
  - [MDN — Client-side rendering (CSR)](https://developer.mozilla.org/en-US/docs/Glossary/CSR)
    (definición, HTML de una app CSR pura, beneficios de interactividad y carga
    del servidor, y la nota sobre las SPA).
  - [MDN — Static site generator (SSG)](https://developer.mozilla.org/en-US/docs/Glossary/SSG)
    (qué es un sitio estático y qué lo diferencia del SSR).
- Límites:
  - **No se ha probado con un framework real** (React, Vue, Angular, Svelte) ni se
    ha medido ningún tiempo de carga: no hay cifras propias en esta ficha.
  - Las afirmaciones sobre buscadores y vistas de previa se han tomado de MDN. No
    se ha comprobado el comportamiento de un rastreador concreto.
  - No se ha comprobado en un proyecto real el fallo de hidratación descrito en el
    apartado 8: es una descripción del mecanismo, no un caso observado.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- reservado para la estudiante. No borrar ni sobrescribir. -->