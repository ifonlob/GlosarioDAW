---
termino: Backlog
fecha_creacion: 2026-10-02
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [scrum, gestion-de-proyectos, producto, agilidad, historias-de-usuario]
---

# Backlog

## 1. Definición breve

El **backlog** es la lista ordenada de todo lo que falta por hacer en un
proyecto. En Scrum (un marco de trabajo para organizar el trabajo en equipo) se
llama **Product Backlog** y es la lista de lo que hace falta para mejorar el
producto. Resuelve un problema de siempre: las peticiones llegan sin parar y
nunca hay tiempo para todas, así que hace falta un sitio único donde vivan,
ordenadas, para decidir qué se hace primero.

El nombre también significa en español «retraso» o «lo dejado para después», pero
como término de gestión no es un retraso: es una herramienta de trabajo que se
revisa y se reordena de forma continua.

## 2. Explicación paso a paso

1. Aparece una petición o una idea: el cliente quiere filtrar productos por
   precio, el equipo detecta que falta registrar usuarios. La escribe quien la
   tiene, pero la lista es una sola para todo el proyecto.
2. La petición se añade al Product Backlog como un **elemento**: una historia de
   usuario («como cliente, quiero filtrar los productos por precio») o una tarea
   técnica, con la descripción mínima para entenderla.
3. Se **refina**: se clarifica qué significa, se divide si es demasiado grande y
   se le añaden detalles como la descripción, el orden y el tamaño. El refinamiento
   es una actividad continua, no una reunión única.
4. Se **ordena**: lo más valioso arriba, lo menos valioso abajo. El orden lo
   decide el Product Owner, la persona responsable de maximizar el valor del
   producto; el equipo de desarrollo consulta, pero no reordena por su cuenta.
5. En la planificación del Sprint, el equipo elige los elementos que puede
   terminar y crea el plan para entregarlos. Esa selección con su plan es el
   **Sprint Backlog**.
6. Durante el Sprint, el Sprint Backlog se actualiza cada día conforme se aprende;
   el Product Backlog se sigue refinando según hace falta y no se congela.
7. Al terminar el Sprint, la revisión muestra lo entregado y el feedback puede
   generar elementos nuevos, cambiar prioridades o reordenar la lista.
8. Lo que no ha cumplido la definición de terminado vuelve al Product Backlog
   para más adelante: nunca se pierde, pero tampoco se cuela como terminado.

**Idea clave:** la Scrum Guide 2020 define el artefacto en una frase:
*«The Product Backlog is an emergent, ordered list of what is needed to improve
the product. It is the single source of work undertaken by the Scrum Team»*
([scrumguides.org](https://scrumguides.org/scrum-guide.html)). Y explica el
refinamiento como *«the act of breaking down and further defining Product Backlog
items into smaller more precise items»*.

## 3. Para qué sirve y cuándo se utiliza

Sirve para:

- **No olvidarse de nada**: cada petición que se le hace al producto queda
  registrada en un sitio que todo el equipo ve.
- **Decidir qué va primero**: cuando no hay tiempo para todo, el orden marca el
  siguiente elemento a abordar.
- **Hacer visible el estado real del proyecto**: una lista viva dice mejor que
  cualquier informe qué se ha hecho, qué se está haciendo y qué queda.
- **Preparar el trabajo antes de hacerlo**: refinar elementos significa que el
  equipo no se pone a programar algo que no entiende.

Se usa cuando:

- Se planifica el siguiente Sprint y hay que elegir en qué se trabaja.
- Llega una petición nueva del cliente y hay que colocarla en su sitio.
- Se revisa el Sprint terminado y el feedback genera trabajo nuevo.
- En proyectos pequeños de clase, como lista de «cosas que quedan por hacer»
  antes de programar, sin necesidad de ninguna herramienta especial.

Quién hace qué, según la Scrum Guide:

| Responsabilidad | Papel |
| --- | --- |
| Crear y comunicar los elementos | Product Owner (puede delegar, sigue siendo responsable) |
| Ordenar los elementos | Product Owner |
| Estimar el tamaño | El equipo de desarrollo, que va a hacer el trabajo |
| Seleccionar elementos para el Sprint | El equipo de desarrollo, en diálogo con el Product Owner |
| Gestionar el Sprint Backlog | El equipo de desarrollo |

Las tres listas que conviene distinguir:

| Lista | Contenido | Quién la gestiona |
| --- | --- | --- |
| Product Backlog | Todo lo pendiente del producto | Product Owner (responsable), equipo refina |
| Sprint Backlog | Lo elegido para el Sprint y su plan | Equipo de desarrollo |
| Lista To Do personal | Recordatorios de una persona | Cada persona |

## 4. Ejemplo práctico relacionado con DAW

Contexto: un equipo de estudiantes construye la web de una pizzería con pedidos
online. El Product Backlog al empezar tiene cuatro elementos:

```text
1. Como cliente, quiero registrarme con correo y contraseña.   (prioridad alta)
   Criterio: el registro guarda el usuario y muestra el mensaje de bienvenida.
2. Como cliente, quiero ver el menú con fotos.                (prioridad alta)
   Criterio: el menú se lee de la base de datos y cada plato tiene foto.
3. Como cliente, quiero pagar en el carrito.                  (prioridad media)
   Criterio: el carrito calcula el total y confirma el pedido.
4. Como cliente, quiero filtrar mis pedidos por fecha.        (prioridad baja)
```

En el Sprint 1 el equipo selecciona solo los elementos 1 y 2, porque calcularlos
para tres semanas es realista. Los elementos 3 y 4 siguen en el Product Backlog.

Resultado esperado al terminar el Sprint 1: la web tiene un registro que
funciona (un usuario nuevo puede entrar) y un menú que se lee de la base de
datos. La historia 3 no se ha empezado; sigue viva en la lista, con su prioridad
intacta, para el Sprint 2.

## 5. Código pequeño comentado

El backlog de un proyecto de clase puede guardarse como un archivo Markdown, sin
ninguna herramienta especial:

```markdown
# Backlog — web de la pizzería

<!-- cada línea es un elemento; el orden es la prioridad -->
- [ ] 1. Registro de usuarios        (alta)   # formulario + guardado en BD
- [ ] 2. Menú con fotos              (alta)   # leer platos e imágenes
- [ ] 3. Carrito y pago              (media)  # confirmar el pedido
- [ ] 4. Filtrar pedidos por fecha   (baja)   # historial del cliente
```

Convenciones que se respetan en el archivo:

- El número delante da el orden: quien lee la lista sabe qué va primero sin
  preguntar.
- La prioridad entre paréntesis resume el valor, pero el número manda.
- El comentario de la derecha anota el siguiente paso concreto, que es parte del
  refinamiento: qué hay que hacer para poder empezar.

## 6. Diagrama (Mermaid)

El ciclo de vida de un elemento:

```mermaid
flowchart TD
  A[Petición o idea nueva] --> B[Se escribe como elemento del Product Backlog]
  B --> C[Refinar: dividir, detallar, estimar]
  C --> D{¿Está listo para seleccionarse?}
  D -->|Sí, refinado y pequeño| E[Planificación del Sprint]
  D -->|No, demasiado grande| C
  E --> F[Sprint: el equipo lo construye]
  F --> G{¿Cumple la definición de terminado?}
  G -->|Sí| H[Entregado en la revisión del Sprint]
  G -->|No| I[Vuelve al Product Backlog]
  H -->|"el feedback genera trabajo nuevo"| A
  I --> C
```

Los estados por los que pasa un elemento:

```mermaid
stateDiagram-v2
  [*] --> Nuevo: llega la petición
  Nuevo --> Refinado: se divide y se detalla
  Refinado --> EnElSprint: el equipo lo selecciona
  EnElSprint --> Hecho: cumple la definición de terminado
  EnElSprint --> Refinado: no cumple y vuelve a la lista
  Hecho --> [*]
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian, en
> GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **Product Backlog vs. Sprint Backlog**: el Product Backlog contiene todo lo
  pendiente del producto; el Sprint Backlog contiene solo lo que el equipo se ha
  comprometido a entregar en ese Sprint, junto con el objetivo del Sprint y el
  plan para lograrlo. El Sprint Backlog se actualiza cada día; el Product Backlog
  cambia de orden, no se vacía.
- **Backlog vs. lista de tareas (To Do)**: una lista To Do es personal, se borra
  al terminar cada cosa y no dice nada del estado del proyecto. El backlog es del
  producto, es visible para todos, no se vacía al completar elementos y su orden
  es una decisión de gestión.
- **Backlog vs. «retraso»**: en español la palabra también significa lo que se ha
  dejado para después. Aquí no es un retraso: es la fuente única de trabajo del
  equipo, y estar en la lista es lo normal, no un fallo.
- **Backlog vs. pila de bugs**: un conjunto de defectos pendientes de arreglar no
  es un Product Backlog: le falta el orden por valor y el compromiso con el
  objetivo del producto. Los bugs pueden ser elementos del backlog, pero la lista
  es más que ellos.
- **Backlog vs. product goal (objetivo del producto)**: la Scrum Guide coloca el
  Product Goal dentro del Product Backlog como su compromiso. El objetivo es el
  destino a largo plazo; el backlog son las cosas que hay que hacer para
  acercarse a él.

## 8. Errores frecuentes

- **Meterlo todo sin ordenar**: pasa que la lista crece a 200 elementos sin
  prioridad y no sirve para decidir nada. Evítalo ordenando cada vez que añades
  algo y dejando que el orden refleje el valor actual.
- **Escribir elementos demasiado grandes**: «hacer la tienda completa» no se
  puede empezar ni estimar. Divídelos hasta tareas de un día o menos, que es la
  unidad con la que se puede planificar.
- **Reordenar a diario sin motivo**: si el orden cambia cada día, el equipo no
  puede contar con nada y la planificación pierde sentido. Quien ordena es el
  Product Owner, y los cambios deberían responder a información nueva, no a
  impulsos.
- **No limpiar lo terminado ni lo cancelado**: un backlog que conserva elementos
  entregados o descartados deja de reflejar la realidad y nadie se fía de él. Lo
  hecho sale; lo cancelado se borra o se archiva con una nota.
- **Refinar solo la parte de arriba**: se preparan con detalle los primeros
  elementos y el resto se queda como frases sueltas, de modo que al llegar
  semana sí y semana también toca empezar de cero. Refina también lo que viene
  después, con menos detalle. Si solo se refina la parte de arriba, al llegar la
  semana siguiente toca empezar de cero con lo que viene detrás.
- **Tratar el backlog como un contrato**: el cliente lee la lista y la entiende
  como fecha de entrega fija. La Scrum Guide llama al backlog una lista
  emergente: cambia con lo que se aprende, y comprometerse es con el Sprint, no
  con la lista entera.

## 9. Tres preguntas de repaso

1. ¿Quién decide el orden de los elementos del Product Backlog y por qué no lo
   decide el equipo de desarrollo?
2. ¿Cuál es la diferencia entre el Product Backlog y el Sprint Backlog?
3. ¿Qué significa «refinar» un elemento del Product Backlog y para qué se hace?

### Respuestas

1. Lo decide el Product Owner, porque es la persona responsable de maximizar el
   valor del producto y de comunicar el objetivo del producto. El equipo puede
   proponer y estimar, pero si cada uno reordenara por su cuenta la lista dejaría
   de reflejar una prioridad única.
2. El Product Backlog contiene todo lo pendiente del producto y nunca se cierra;
   el Sprint Backlog contiene únicamente lo que el equipo ha seleccionado para el
   Sprint, junto con el objetivo del Sprint y el plan para entregarlo. Al terminar
   el Sprint, el Sprint Backlog deja de existir y el Product Backlog sigue.
3. Refinar es dividir y definir mejor un elemento: aclarar qué significa, partirlo
   si es demasiado grande y añadirle detalles como la descripción, el orden y el
   tamaño. Se hace para que el equipo pueda seleccionarlo con confianza y empezar
   a trabajar sin tener que descubrir a mitad qué se pedía.

## 10. Términos relacionados

- [CI/CD](ci-cd.md) — al cerrar cada Sprint, publicar el código hecho suele ser
  un paso automático del pipeline.
- [HTTP](http.md) — las historias de usuario del backlog suelen acabar en
  peticiones HTTP que el navegador envía.
- [ORM](orm.md) — aparece en los elementos del backlog que guardan o consultan
  datos.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: Sprint, refinement y estimación ágil.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (comprobadas el 2026-12-01):
  - [The 2020 Scrum Guide (scrumguides.org)](https://scrumguides.org/scrum-guide.html):
    definición de Product Backlog y de refinamiento, responsabilidades del
    Product Owner y del equipo de desarrollo, y composición del Sprint Backlog.
- Límites:
  - Esta reescritura se centra en el backlog dentro de Scrum. No se explica cómo
    se aplica la misma idea en otros marcos (por ejemplo Kanban), ni se comparan
    herramientas concretas (Jira, Trello, GitHub Projects): no se ha comprobado
    ninguna.
  - El ejemplo de la pizzería y el archivo Markdown de la sección 5 son
    ilustraciones propias; no provienen de la Scrum Guide.
  - La ficha no se ha validado con un equipo real: las responsabilidades descritas
    son las del documento de Scrum, no las de un proyecto concreto.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- reserving esta sección para la estudiante. No borrar ni sobrescribir. -->