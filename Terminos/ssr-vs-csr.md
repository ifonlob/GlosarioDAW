---
termino: SSR vs CSR
fecha_creacion: 2026-12-01
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [renderizado, frontend, servidor, navegador]
---

# SSR vs CSR

## 1. Definición breve

SSR es renderizado en el servidor; CSR es renderizado en el navegador del cliente. Ambos sirven para mostrar una página web, pero en sitios distintos.

## 2. Explicación paso a paso

1. El navegador pide una URL al servidor.
2. En SSR, el servidor prepara el HTML completo y lo envía listo para mostrar.
3. En CSR, el servidor envía solo un esqueleto y un archivo JavaScript.
4. El navegador ejecuta ese JavaScript y construye la página por sí mismo.

## 3. Para qué sirve y cuándo se utiliza

- Sirve para decidir quién genera el HTML que ve el usuario.
- SSR se usa cuando importa cargar rápido la primera vez y el SEO.
- CSR se usa para apps interactivas que cambian mucho sin recargar.

## 4. Ejemplo práctico relacionado con DAW

Una lista de tareas:

- SSR: al entrar, el servidor ya envía el HTML con las tareas pintadas.
- CSR: al entrar, se ve una pantalla en blanco un instante y el navegador pinta las tareas con JavaScript.

## 5. Código pequeño comentado

```html
<!-- SSR: el servidor ya rellena este HTML -->
<ul>
  <li>Comprar pan</li>
  <li>Estudiar DAW</li>
</ul>
```

```js
// CSR: el navegador pinta así la lista tras ejecutar JavaScript
const lista = document.getElementById('tareas');
tareas.forEach(t => {
  const li = document.createElement('li');
  li.textContent = t;
  lista.appendChild(li);
});
```

## 6. Diagrama (Mermaid)

```mermaid
flowchart TD
  Usuario -->|Pide URL| Navegador
  Navegador -->|Petición| Servidor
  Servidor -->|HTML listo| SSR[SSR: se muestra enseguida]
  Servidor -->|JS + esqueleto| CSR[CSR: el navegador pinta]
  SSR --> Usuario
  CSR --> Usuario
```

## 7. Conceptos con los que se suele confundir

- **SPA (Single Page Application)**: suele usar CSR, pero no es lo mismo; la SPA es la app de una sola página y CSR es cómo se renderiza.
- **Hidratación**: paso en el que el navegador "activa" el HTML que trajo del servidor en SSR.

## 8. Errores frecuentes

- Creer que SSR y CSR se excluyen: pueden combinarse (SSR para la primera carga, CSR tras ella).
- Olvidar que en CSR el contenido inicial no está en el HTML, por eso los buscadores lo ven mal si no hay SSR.

## 9. Tres preguntas de repaso

1. ¿Quién genera el HTML en SSR?
2. ¿En qué momento se pinta la página en CSR?
3. ¿Cuál de los dos carga más rápido la primera vez?

### Respuestas

1. El servidor genera el HTML completo y lo envía listo.
2. El navegador lo pinta tras ejecutar el JavaScript descargado.
3. SSR, porque el servidor ya envía el HTML listo para mostrar.

## 10. Términos relacionados

- [SPA](https://developer.mozilla.org/es/docs/Glossary/SPA) — app de una sola página, a menudo renderizada con CSR.
- [HTTP](Terminos/http.md) — protocolo que lleva la petición y la respuesta.

## 11. Fuentes y límites de la explicación

- Fuentes: no consultadas; explicación redactada a partir de conocimiento general.
- Límites: no se ha verificado el comportamiento de motores de búsqueda concretos ni de frameworks específicos.

## 12. Mis notas

<!-- reservado para la estudiante. No borrar ni sobrescribir. -->