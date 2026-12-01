# AGENTS.md — GlosarioDAW

Instrucciones permanentes para OpenCode y otros agentes que trabajen en este repositorio. Se aplican a la raíz del proyecto y prevalecen las convenciones generales cuando describen una regla específica de GlosarioDAW.

## 1. Propósito y audiencia

GlosarioDAW es un glosario de Desarrollo de Aplicaciones Web para estudiantes de nivel principiante. El contenido se mantiene como archivos Markdown y se consulta desde Obsidian, GitHub y el sitio web generado con MkDocs Material.

La documentación debe ayudar a:

- Entender y repasar conceptos de DAW.
- Crear fichas nuevas sin duplicar conceptos existentes.
- Mantener, validar y publicar el sitio documental.

Escribe en español claro y preciso. Conserva los nombres técnicos habituales en inglés cuando sean los usados por la tecnología, y explica su significado en español la primera vez que aparezcan. La audiencia es principiante, pero no simplifiques hasta perder exactitud.

## 2. Fuente de verdad y estructura

Antes de cambiar contenido, consulta los archivos reales del repositorio. No des por cierta una descripción del README si contradice las plantillas, los scripts o la configuración actual.

Estructura conocida:

```text
GlosarioDAW/
├── AGENTS.md
├── README.md
├── Glosario.md
├── Entrada/
│   ├── pendientes.md
│   └── PDF/
├── Plantillas/
│   └── termino.md
├── Terminos/
├── mkdocs.yml
├── requirements.txt
├── scripts/
│   ├── prepare_docs.py
│   ├── generate_indexes.py
│   └── validate_docs.py
├── docs/                 # generado; no editar manualmente
├── site/                 # generado; no editar ni versionar
└── .github/workflows/
```

Reglas de autoridad:

- `Terminos/` contiene las fichas fuente del glosario.
- `Plantillas/termino.md` define la estructura exacta de cada ficha.
- `Glosario.md` es el índice alfabético de fichas para la consulta en Markdown y Obsidian.
- `mkdocs.yml`, `requirements.txt`, `scripts/` y `.github/workflows/` definen cómo se prepara, valida, construye y publica el sitio.
- `docs/` es una copia preparada por los scripts y `site/` es la salida de MkDocs. Ambos son generados. No los uses como fuente de verdad.

No inventes rutas, scripts, opciones de línea de comandos, campos YAML ni comportamientos. Comprueba los archivos antes de documentarlos o utilizarlos.

## 3. Reglas para editar el repositorio

1. Haz cambios en los archivos fuente, plantillas, scripts o configuración que correspondan. No corrijas manualmente el resultado generado en `docs/` o `site/`.
2. Antes de crear una ficha, busca el término en `Terminos/` y en `Glosario.md`, incluyendo variantes razonables de escritura. Si ya existe, amplía la ficha existente en lugar de crear un duplicado.
3. Mantén una ficha por concepto. No mezcles varios conceptos independientes en una misma ficha.
4. Después de crear, renombrar o eliminar una ficha, actualiza `Glosario.md` y conserva su orden alfabético. Ejecuta el flujo de generación y validación del proyecto.
5. Respeta las convenciones de nombres de archivo, enlaces internos y frontmatter que ya utilicen las fichas cercanas y las plantillas. No introduzcas una convención nueva sin necesidad.
6. No cambies la estructura de las plantillas, la navegación, los metadatos ni el flujo de publicación como parte de una tarea de contenido, salvo que la petición lo requiera expresamente.
7. No añadas dependencias, cambies versiones, instales paquetes ni alteres la configuración de GitHub Pages sin autorización expresa.
8. No hagas commits, pushes, publicaciones ni operaciones destructivas salvo que el usuario lo solicite.

## 4. Fichas de términos

Al crear o ampliar un término:

- Lee primero `Plantillas/termino.md` y una o dos fichas relacionadas para conocer la estructura y el nivel de profundidad vigentes.
- Conserva las 12 secciones y sus encabezados definidos por la plantilla. No reconstruyas los encabezados de memoria ni añadas secciones porque parezcan útiles.
- Mantén el alcance de un concepto principal por ficha.
- Incluye al menos un diagrama Mermaid, escrito en un bloque de código `mermaid` y coherente con la explicación.
- Utiliza ejemplos mínimos y verificables. Explica qué muestran y qué resultado se espera cuando proceda.
- Define los términos previos que una persona principiante necesite para entender la explicación.
- Distingue la definición del concepto, su funcionamiento, sus usos y sus límites según las secciones de la plantilla.
- Añade fuentes fiables cuando el contenido dependa de documentación externa. Prioriza documentación oficial y enlaza la página concreta que respalda la afirmación.
- No presentes una suposición, analogía o simplificación como si fuera una regla técnica.
- Respeta el frontmatter y los valores permitidos por las fichas existentes y la plantilla.
- El estado actual del proyecto es `estado: revisado` para las fichas creadas. No inventes estados como `pendiente` o `borrador` sin un cambio explícito del flujo.

La sección **«Mis notas»** pertenece a la autora. Nunca la borres, la sustituyas, la resumas ni la sobrescribas. Si amplías una ficha existente, conserva íntegramente esa sección y su contenido.

## 5. Comando de repaso

El flujo `/repasar` es una actividad de consulta y evaluación, no de edición:

- `/repasar` repasa los términos disponibles, uno por uno.
- `/repasar <término>` se limita al término indicado.
- `/repasar AAAA-MM-DD` limita el repaso a los términos de esa fecha.
- Formula una pregunta y espera la respuesta antes de corregirla.
- Después de la respuesta, explica qué está bien, qué debe corregirse y qué sección de la ficha conviene releer.
- No modifiques fichas, índices ni estados durante un repaso.

Comprueba la sintaxis real de los comandos y las fichas existentes antes de asumir cómo se asignan las fechas o cómo se seleccionan los términos.

## 6. Estilo editorial y formato

- Escribe para estudiantes principiantes de DAW con un tono didáctico, profesional y natural.
- Empieza por responder qué es el concepto y para qué sirve; desarrolla después el funcionamiento y los detalles necesarios siguiendo la plantilla.
- Usa frases directas, párrafos breves y encabezados descriptivos.
- Mantén una terminología estable: utiliza el mismo nombre para el mismo concepto en toda la ficha y en los enlaces.
- Explica las siglas en su primera aparición, salvo que sean parte del vocabulario básico del módulo.
- Usa listas para enumeraciones o procedimientos y tablas cuando sea útil comparar datos con los mismos atributos.
- Los bloques de código deben indicar el lenguaje cuando corresponda. Los ejemplos deben ser pequeños, legibles y relevantes para DAW.
- Distingue los ejemplos ilustrativos de los que se hayan ejecutado y comprobado. No afirmes que un ejemplo funciona si no se ha verificado.
- Utiliza Markdown compatible con Obsidian, GitHub y MkDocs Material. Comprueba los enlaces y la sintaxis de los elementos que dependan del renderizador.
- Los diagramas deben escribirse en Mermaid para que puedan versionarse junto al texto. Comprueba visualmente los diagramas: la validación del proyecto no garantiza que todos se rendericen correctamente.
- Evita adornos, emojis, frases de relleno, repeticiones, adjetivos promocionales y explicaciones que no aporten información comprobable.
- No uses texto genérico de asistente, como «espero que te sirva», dentro de los documentos.

## 7. Privacidad y seguridad

- No incluyas contraseñas, tokens, claves API, cookies de sesión ni valores secretos en Markdown, ejemplos, diagramas, capturas o logs.
- No copies datos personales reales a ejemplos. Utiliza nombres y valores ficticios.
- No publiques el contenido de `Entrada/PDF/` ni incorpores sus archivos originales a la navegación de MkDocs.
- Antes de añadir un archivo a Git, comprueba que no contiene datos privados ni material que deba permanecer fuera del repositorio.
- Si detectas un secreto en un archivo versionado, no lo reproduzcas en la respuesta ni lo muevas a otro documento. Informa de su ubicación de forma segura.

## 8. Flujo de trabajo y validación

Para comprender una tarea de documentación:

1. Lee este `AGENTS.md`.
2. Revisa `README.md` y `Glosario.md` para entender el estado visible del proyecto.
3. Consulta las plantillas, una muestra de fichas y los scripts relacionados con el cambio.
4. Comprueba `mkdocs.yml`, `requirements.txt` o el workflow cuando la tarea afecte a la publicación.
5. Redacta solo afirmaciones respaldadas por el material de origen, los archivos del repositorio o fuentes fiables identificadas.

### Preparar el entorno

Desde la raíz del repositorio, el procedimiento documentado para crear el entorno e instalar dependencias es:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

No repitas la instalación si el entorno ya está preparado y no hay una razón concreta para hacerlo.

### Previsualizar

Con el entorno activado:

```bash
python3 -m mkdocs serve
```

La previsualización se sirve en `http://127.0.0.1:8000` según la configuración documentada del proyecto.

### Construir y validar

Después de modificar fichas, índices o el contenido publicado, ejecuta desde la raíz:

```bash
bash scripts/build_local.sh
```

Este flujo ejecuta la preparación de `docs/`, la generación de índices, la validación de documentos y `mkdocs build --strict`. Es el control integrado preferido antes de dar por terminado un cambio documental.

`mkdocs build --strict` debe fallar ante avisos. No ocultes, ignores ni rebajes una advertencia para conseguir una compilación correcta. Investiga el origen y corrige el archivo fuente o la configuración que corresponda.

Si no puedes ejecutar el flujo, indícalo explícitamente. No afirmes que la documentación está validada, que la compilación ha pasado o que el sitio se ha publicado sin haberlo comprobado.

### Mermaid

La validación automatizada no comprueba por sí sola todos los diagramas Mermaid. Revisa visualmente los diagramas modificados en Obsidian, GitHub o Mermaid Live Editor. Si no puedes hacerlo, señala esa limitación.

## 9. Publicación

La publicación documentada se activa mediante un `push` a `main`, que inicia `.github/workflows/deploy-docs.yml` y publica el sitio en GitHub Pages. No hagas `push` ni publiques por iniciativa propia.

La configuración inicial de Pages requiere que el repositorio tenga seleccionado `Settings → Pages → Source: GitHub Actions`. No afirmes que la publicación está operativa sin comprobar el workflow y el estado real de GitHub Pages.

## 10. Uso de las skills de documentación

Carga la skill instalada que corresponda a la tarea. No invoques todas las skills para cada cambio ni copies sus manuales completos dentro de este archivo.

Excepción para el comando `/glosario`: cuando se ejecute `/glosario` (definido en `.opencode/commands/glosario.md`), carga las cinco skills de la tabla siguientes antes de redactar y sigue tanto sus instrucciones como este `AGENTS.md`. Esta excepción prevalece sobre la regla general de no invocar todas las skills.

| Skill                             | Cuándo utilizarla                                                                                                                              |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `technical-writing`               | Diseñar o redactar documentación técnica, decidir su estructura y mejorar la utilidad para el lector.                                          |
| `technical-documentation`         | Crear o revisar documentación del proyecto y mantenerla alineada con las fuentes reales.                                                       |
| `writing-technical-documentation` | Documentar a partir de evidencias del repositorio, auditar documentación, comprobar referencias y preparar guías o instrucciones.              |
| `writing-and-editing`             | Revisar claridad, organización, legibilidad y estilo una vez que el contenido técnico esté establecido.                                        |
| `docs-architect`                  | Diseñar manuales extensos o documentación de arquitectura cuando la complejidad del proyecto lo justifique. No usarla para una ficha sencilla. |

Las reglas específicas de este `AGENTS.md`, las plantillas del proyecto y el contenido real del repositorio prevalecen sobre ejemplos genéricos de las skills. Si una skill propone una estructura distinta, conserva la estructura de GlosarioDAW salvo que el usuario solicite cambiarla.

## 11. Criterio de finalización

Antes de terminar una tarea, comprueba lo siguiente:

- Los cambios están en los archivos fuente correctos.
- Se han respetado las plantillas y el frontmatter.
- No se ha duplicado un término.
- `Glosario.md` conserva el orden alfabético cuando corresponda.
- La sección «Mis notas» permanece intacta.
- Los PDF de entrada no se han incorporado al sitio publicado.
- Los enlaces, bloques de código y diagramas modificados se han revisado.
- `bash scripts/build_local.sh` ha terminado correctamente, o se ha indicado por qué no se pudo ejecutar.
- La respuesta final resume los archivos modificados, las comprobaciones realizadas y las limitaciones pendientes. No declares como hecho ninguna comprobación que no se haya ejecutado.
