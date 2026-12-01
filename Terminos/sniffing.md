---
termino: Sniffing
fecha_creacion: 2026-10-13
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [redes, seguridad, http, spring, api, inspeccion, openapi, captura]
---

# Sniffing

> La palabra *sniffing* («olfatear») se usa en DAW con **dos significados
> distintos**. Esta ficha explica los dos, cada uno en su contexto, sin mezclarlos:
> La ficha se divide en dos apartados: **A. Sniffing de paquetes de red** y
> **B. API sniffing: generar la documentación de una API**. Léelos por separado:
> no tienen nada que ver entre sí salvo el nombre.
> La idea común es «olfatear» algo para ver qué contiene; lo que se olfatea es
> completamente distinto.

## 1. Definición breve

**A. Sniffing de paquetes**: **capturar y leer el tráfico de red** que pasa por un
equipo para ver qué datos viajan: cabeceras, peticiones, contraseñas que van sin
cifrar. Es una actividad de red, no de aplicación.

**B. API sniffing**: una herramienta **lee el código de la aplicación** y
**genera sola la documentación de la API** (qué endpoints hay, qué datos entran y
qué se devuelve). Es una actividad de desarrollo, no de red.

No hay relación técnica entre ambas: comparten solo la metáfora de «mirar dentro
de algo para entenderlo».

## 2. Explicación paso a paso

### A. Sniffing de paquetes de red

1. **Los datos viajan en paquetes.** En una red, la información se parte en
   «trozos» que circulan independientemente.
2. **Un analizador los pone a la vista.** La documentación de Wireshark lo
   describe así: *«Wireshark is a network packet analyzer. A network packet
   analyzer presents captured packet data in as much detail as possible»*.
3. **Se elige la interfaz.** El analizador se engancha a una tarjeta de red y
   captura los paquetes que pasan por ella. Para ver más que el tráfico dirigido a
   tu propio equipo se usa el modo promiscuo de la tarjeta.
4. **Se aplica un filtro.** Sin filtro se captura todo. Con un filtro por
   protocolo, por dirección o por puerto se reduce lo que se guarda.
5. **Se lee el resultado.** Se examinan los paquetes: cabeceras HTTP, direcciones,
   puertos, tamaños, y el contenido de lo que no va cifrado.
6. **Se interpreta.** Lo que se vea indica qué hacer: usar HTTPS, cerrar un
   puerto, corregir una petición que viaja con datos sensibles.

### B. API sniffing: generar la documentación de una API

1. **La API está en el código.** Controladores, anotaciones y clases de datos
   describen qué rutas existen y qué entra y sale por ellas.
2. **Una librería lee ese código.** La documentación de springdoc-openapi lo
   explica textualmente: *«springdoc-openapi works by examining an application at
   runtime to infer API semantics based on spring configurations, class
   structure and various annotations»*.
3. **Se deduce la descripción.** De ahí salen las rutas, los parámetros, los
   cuerpos de petición y respuesta y los códigos de estado previstos.
4. **Se genera el documento.** Se produce un archivo OpenAPI en JSON o YAML y una
   interfaz web para probar cada endpoint.
5. **Se puede completar a mano.** La documentación generada se puede ampliar con
   anotaciones o editando el archivo, pero la base se mantiene sincronizada con el
   código.

**Idea clave:** en A olfateas la **red**; en B olfateas el **código**. En A el
riesgo es la privacidad (ves datos que no te pertenecen); en B el riesgo es la
exactitud (documentas lo que hay, no lo que debería haber).

## 3. Para qué sirve y cuándo se utiliza

**A. Sniffing de paquetes**

- Sirve para **diagnosticar problemas de red**: si una petición sale, si la
  respuesta vuelve, si algo se retransmite.
- Sirve para **comprobar la seguridad de tu propia web**: ver si manda datos
  sensibles en claro.
- Sirve para **aprender**: ver en directo la petición y la respuesta reales de
  [HTTP](http.md) que en los libros aparecen esquematizadas.
- Se usa **siempre con autorización**: capturar el tráfico de una red que no es
  tuya está prohibido en muchos países.

**B. API sniffing**

- Sirve para **documentar la API sin escribir la documentación a mano**.
- Sirve para **probarla desde el navegador**, sin Postman ni código de prueba.
- Se usa en **desarrollo y pruebas**, y como documentación para otras personas del
  equipo.
- Ayuda a mantener el documento **al día** cuando cambia el código.

| Aspecto | A. Sniffing de paquetes | B. API sniffing |
|---|---|---|
| Qué se examina | el tráfico de red | el código de la aplicación |
| Herramientas típicas | analizadores de red | generadores de OpenAPI |
| Dónde se utiliza | red y sistemas | desarrollo y pruebas |
| Riesgo principal | legal y de privacidad | que la documentación herede errores del código |
| Relación con HTTP | captura peticiones reales | describe peticiones posibles |

## 4. Ejemplo práctico relacionado con DAW

**A.** Compruebas si tu formulario de inicio de sesión manda la contraseña
protegida: abres el analizador de red, filtra por `http` y haces login. Si ves
`POST /login` con la contraseña en claro, tu web necesita **HTTPS**.

Lo que se vería, en forma de resumen (esquema, no una captura real):

```text
Origen: 192.168.1.20   Destino: 93.184.216.34
Método: POST   Ruta: /login
Host: ejemplo.com
Cuerpo: usuario=ana&clave=********    <-- dato sensible: va en claro si es HTTP
```

**B.** En un proyecto Spring Boot, con springdoc-openapi la documentación queda
generada al arrancar, sin escribirla. El propio proyecto la define como una
librería que *«helps to automate the generation of API documentation using spring
boot projects»*.

Resultado esperado: una página con la lista de endpoints, sus parámetros y la
posibilidad de probarlos desde el navegador.

No se ha ejecutado ningún analizador de red ni ningún proyecto Spring Boot en esta
sesión: las descripciones anteriores no son salidas comprobadas.

## 5. Código pequeño comentado

Lo mínimo para tener documentación automática en un proyecto Spring Boot:

```java
// Dependencia en el pom.xml: springdoc-openapi-starter-webmvc-ui
// Con eso, al arrancar, la interfaz queda disponible en /swagger-ui.html

@Configuration
public class OpenApiConfig {                 // clase de configuración
    @Bean
    public OpenAPI info() {                  // describe la API
        return new OpenAPI().info(new Info()
            .title("API de pedidos")         // nombre que se verá en el documento
            .version("1.0"));                // versión de la API
    }
}
```

Con la dependencia y este bean, los controladores anotados se leen solos y la
documentación se genera a partir de ellos. Los datos de contacto y la descripción
se pueden añadir después.

## 6. Diagrama (Mermaid)

A. Del cable al análisis:

```mermaid
flowchart TD
  subgraph RED["A. Sniffing de paquetes"]
    R1["WiFi o cable"] --> R2["Paquetes que circulan"]
    R2 --> R3["Analizador de red<br/>los captura"]
    R3 --> R4["Se leen:<br/>cabeceras, rutas, datos"]
    R4 --> R5{"¿Viaja cifrado?"}
    R5 -->|"Sí (HTTPS)"| R6["Solo se ve el destino,<br/>no el contenido"]
    R5 -->|"No (HTTP)"| R7["Se ve todo,<br/>datos sensibles incluidos"]
  end
```

B. Del código al documento:

```mermaid
flowchart TD
  A1["Código Spring:<br/>controladores y DTO"] --> A2["La librería lee el código"]
  A2 --> A3["Deduce rutas, parámetros y respuestas"]
  A3 --> A4["Genera OpenAPI<br/>+ interfaz de pruebas"]
```

> Los diagramas **no se validan automáticamente**: ábrelos en Obsidian, en GitHub
> o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **Sniffing de paquetes ≠ interceptación (man-in-the-middle)**: el sniffing
  normalmente **solo escucha**; el intermediario además **se coloca entre los dos
  equipos** y puede leer **y modificar** lo que pasa.
- **Sniffing de paquetes ≠ [códigos de estado HTTP](codigos-estado.md)**: los
  códigos de estado (`200`, `404`…) son un campo de la respuesta HTTP; el
  sniffing captura la respuesta entera.
- **Sniffing de paquetes ≠ escaneo de puertos**: el sniffing lee el tráfico que
  pasa; el escaneo de puertos busca qué puertos están abiertos en un equipo.
- **API sniffing ≠ OpenAPI**: OpenAPI es el **formato** del archivo de
  descripción; el *sniffing* es el **proceso** de generarlo leyendo el código. Se
  pueden usar los dos: generarlo y editarlo a mano.
- **API sniffing ≠ [DTO (Data Transfer Object)](dtos.md)**: el DTO es la clase que
  describe los datos; el sniffing es la técnica que la lee para documentar la API.

## 8. Errores frecuentes

- **Pensar que el sniffing de paquetes solo lo hacen atacantes**: es una
  herramienta de diagnóstico legítima. Lo ilegal es usarla en redes ajenas sin
  permiso.
- **Creer que «HTTPS cifra el wifi»**: HTTPS cifra la comunicación entre el
  navegador y el servidor. En una red abierta, el tráfico entre equipos de la misma
  red sigue sin proteger.
- **Enviar datos sensibles en la URL**: van al historial, a los registros del
  servidor y a los proxies intermedios. Mejor en el cuerpo de la petición.
- **Fiarse de la documentación autogenerada sin revisarla**: si el código está mal
  descrito, la documentación también lo estará. Generarla no garantiza que sea
  correcta.
- **Usar la interfaz de pruebas en producción**: la interfaz permite enviar
  peticiones reales. Se protege o se desactiva fuera del entorno de desarrollo.
- **Confundir los dos sentidos al hablar**: «hacer sniffing» en red y «sniffing de
  una API» son tareas distintas, con herramientas distintas.

## 9. Tres preguntas de repaso

1. ¿Qué diferencia hay entre sniffing de paquetes y un ataque de intermediario?
2. ¿Por qué usar HTTPS evita que el sniffing revele el contenido de tus datos?
3. ¿Qué aporta el «API sniffing» frente a escribir la documentación a mano?

### Respuestas

1. El sniffing de paquetes normalmente **solo escucha**: copia lo que pasa por la
   red sin tocarlo. El intermediario además **se coloca entre los dos equipos** y
   puede leer **y modificar** lo que pasa, lo que es mucho más grave.
2. HTTPS cifra la comunicación entre el navegador y el servidor. Con el cifrado, el
   analizador ve a qué dirección se conectan y poco más, pero **no el contenido**.
   Sin HTTPS, el paquete llega en texto legible.
3. Que la documentación se genera **sola a partir del código**: no hay que
   escribirla, así que se actualiza cuando el código cambia. Eso no garantiza que
   sea correcta: hay que revisarla.

## 10. Términos relacionados

- [HTTP](http.md) — el protocolo cuyo tráfico se captura en el sentido A.
- [Códigos de estado HTTP](codigos-estado.md) — un campo concreto de la petición
  que se ve al capturarla.
- [DTO (Data Transfer Object)](dtos.md) — de aquí saca la herramienta los datos
  que describen la API.
- [Anotaciones de Spring Boot para una API REST](anotaciones-api-rest-spring.md) —
  las anotaciones que la herramienta lee para deducir la API.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear fichas propias para: HTTPS, paquete de red, OpenAPI,
dirección IP, escaneo de puertos.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (documentación oficial):
  - [Wireshark User's Guide — Introduction](https://www.wireshark.org/docs/wsug_html_chunked/ChapterIntroduction.html)
    (qué es un analizador de paquetes y qué aporta una captura).
  - [springdoc-openapi — documentación](https://springdoc.org/) (qué hace la
    librería: examina la aplicación en tiempo de ejecución para deducir la
    semántica de la API y genera documentación en JSON, YAML y HTML).
  - [MDN — Generalidades del protocolo HTTP](https://developer.mozilla.org/es/docs/Web/HTTP/Guides/Overview)
    (que HTTP se transmite sobre TCP o sobre el protocolo cifrado TLS).
- Límites:
  - **No se ha ejecutado ninguna herramienta** (analizador de red ni proyecto
    Spring Boot) en esta sesión: el ejemplo de la sección A y el de la sección B
    describen lo que harían esas herramientas, no una salida comprobada.
  - El ejemplo con `usuario=ana&clave=********` es un **esquema inventado**, no una
    captura real.
  - La afirmación sobre el **modo promiscuo** de la tarjeta de red no está
    respaldada por una fuente enlazada en esta ficha: es conocimiento general de
    redes.
  - Sobre HTTPS solo se afirma lo general que dice MDN: no se ha capturado ni
    medido nada para comprobarlo.
  - Las leyes sobre la captura de tráfico ajeno varían de un país a otro.
  - Las rutas concretas de la interfaz de springdoc (`/swagger-ui.html`,
    `/v3/api-docs`) no se han comprobado en esta sesión.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- Sección reservada para la estudiante. No borrar ni sobrescribir. -->