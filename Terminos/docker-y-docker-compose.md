---
termino: Docker y Docker Compose
fecha_creacion: 2026-12-01
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [docker, docker-compose, contenedores, imagenes, redes, volumenes, despliegue, desarrollo]
---

# Docker y Docker Compose

## 1. Definición breve

**Docker** empaqueta una aplicación junto con todo lo que necesita para
funcionar (sistema base, *runtime*, librerías y código) en una **imagen**. De
esa imagen se pueden poner en marcha **contenedores** que se comportan igual
en cualquier máquina que tenga Docker.

**Docker Compose** es la herramienta para aplicaciones con **varias piezas**:
se definen todos los servicios (la aplicación, la base de datos, la caché) en
un único archivo YAML y se arrancan juntos con un solo comando.

En una frase: Docker resuelve el «en mi máquina funciona»; Compose resuelve el
«tengo que levantar tres programas a la vez».

## 2. Explicación paso a paso

**Con Docker (una sola pieza):**

1. **Escribes un `Dockerfile`**: la receta de la imagen. Indica la imagen
   base, qué código copiar, cómo instalar las dependencias y qué comando se
   ejecuta al arrancar el contenedor.
2. **Construyes la imagen con `docker build`.** La imagen es de solo lectura y
   se compone de capas apiladas: cada capa añade o cambia archivos sobre la
   anterior.
3. **Pones en marcha el contenedor con `docker run`.** El contenedor es un
   proceso aislado, con su propio sistema de archivos y su propia vista de los
   procesos, la red y el nombre de máquina.
4. **Lo que escribe el contenedor va a su capa de escritura.** Si borras el
   contenedor, esos datos desaparecen. Para conservarlos se usan volúmenes o
   montajes, que viven fuera del contenedor.

**Con Docker Compose (varias piezas):**

5. **Escribes `docker-compose.yml`**: un servicio por pieza (`app`, `db`), con
   su imagen o su ruta de construcción, sus puertos, sus variables de entorno
   y sus volúmenes.
6. **Compose crea una red para esos servicios.** Dentro de ella, los servicios
   se llaman por su nombre (`db`), no por una dirección IP.
7. **Ejecutas `docker compose up`.** Compose construye lo que falte, descarga
   las imágenes que no tengas, crea la red y arranca todos los servicios.
8. **Consultas el estado con `docker compose ps`** y los registros con
   `docker compose logs`.
9. **Paras todo con `docker compose down`**, que elimina los contenedores y la
   red que creó Compose. Los volúmenes con nombre se conservan salvo que pidas
   su borrado.

**Idea clave:**

> «Containers fix this by packaging an app together with everything it needs
> to run, so it runs the same way on every machine that has Docker.»
>
> — [Docker, «What is a container?»](https://docs.docker.com/learn/content/what-is-a-container/),
> consultada el 1 de diciembre de 2026. Traducción: «Los contenedores resuelven
> esto empaquetando una aplicación junto con todo lo que necesita para
> ejecutarse, de forma que funciona igual en cualquier máquina que tenga
> Docker.»

Y sobre Compose:

> «Docker Compose is a tool for defining and running multi-container
> applications... Compose simplifies the control of your entire application
> stack, making it easy to manage services, networks, and volumes in a single
> YAML configuration file. Then, with a single command, you create and start
> all the services from your configuration file.»
>
> — [Docker Compose](https://docs.docker.com/compose/), consultada el 1 de
> diciembre de 2026. Traducción: «Docker Compose es una herramienta para
> definir y ejecutar aplicaciones multi-contenedor... simplifica el control de
> toda la pila de la aplicación: gestiona servicios, redes y volúmenes en un
> único archivo de configuración YAML y, con un solo comando, crea y arranca
> todos los servicios de ese archivo.»

## 3. Para qué sirve y cuándo se utiliza

- **Docker** sirve para que el entorno no dependa del ordenador: el mismo
  contenedor corre en tu portátil, en el servidor de pruebas y en producción.
- Sirve también para aislar dependencias: dos proyectos pueden usar versiones
  distintas de Java, Node o Python sin estorbarse.
- Sirve para repartir la aplicación en piezas que se despliegan por separado:
  un contenedor para el backend, otro para la base de datos.
- **Compose** sirve para levantar de una vez una aplicación completa (API, base
  de datos, cliente) y para dejar por escrito la arquitectura del proyecto.
- Se usa Compose en desarrollo, pruebas, integración continua y también en
  servidores pequeños: define servicios, redes y volúmenes en un solo archivo y
  gestiona su ciclo de vida (arrancar, parar, reconstruir, ver registros).
- Regla práctica: una sola pieza → Docker basta; dos o más piezas que tienen
  que hablar entre sí → Compose.

Qué aporta cada pieza:

| Aspecto | Docker | Docker Compose |
|---|---|---|
| Qué defines | Una imagen con su `Dockerfile` | Varios servicios en un `docker-compose.yml` |
| Comandos principales | `docker build`, `docker run` | `docker compose up`, `docker compose down` |
| Red | La que configures a mano | Una red creada para los servicios del archivo |
| Cuándo usarlo | Una sola pieza | Dos o más piezas que se comunican |

## 4. Ejemplo práctico relacionado con DAW

Una API REST de pedidos hecha con Spring Boot que guarda los datos en MySQL.
El proyecto tiene dos piezas, así que se definen en un archivo
`docker-compose.yml` mínimo y comentado:

```yaml
services:
  app:                                # (1) la API: se construye desde el Dockerfile
    build: .                          # (2) busca el Dockerfile de esta carpeta
    ports:
      - "8080:8080"                   # (3) tu puerto 8080 → el 8080 del contenedor
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://db:3306/tienda  # (4) "db" es el nombre del servicio
      SPRING_DATASOURCE_USERNAME: daw
      SPRING_DATASOURCE_PASSWORD: daw # (5) valor de prueba, nunca uno real
    depends_on:
      - db                            # (6) arranca db antes que app
  db:                                 # (7) la base de datos: imagen oficial, sin Dockerfile
    image: mysql:8                    # (8) versión fija, no "latest"
    environment:
      MYSQL_ROOT_PASSWORD: ejemplo    # (9) valor de prueba, nunca uno real
      MYSQL_DATABASE: tienda
    volumes:
      - datos:/var/lib/mysql          # (10) los datos sobreviven al contenedor
volumes:
  datos:                              # (11) volumen con nombre, gestionado por Docker
```

Con `docker compose up` pasaría lo siguiente: Compose descarga la imagen
`mysql:8` si no la tienes, construye la imagen de `app` desde el `Dockerfile`,
crea una red y un volumen llamado `datos`, y arranca los dos servicios. La API
queda disponible en `http://localhost:8080` y se conecta a MySQL escribiendo
`db` como nombre de máquina, porque Compose resuelve ese nombre dentro de su
red. Si paras todo con `docker compose down` y vuelves a levantarlo, los datos
de MySQL siguen en el volumen.

**Este ejemplo no se ha ejecutado en esta sesión**: no se ha construido
ninguna imagen ni se ha levantado ningún contenedor. El `docker-compose.yml`
es un ejemplo ilustrativo basado en la documentación de Compose, no una
configuración comprobada.

## 5. Código pequeño comentado

`Dockerfile` de la aplicación:

```dockerfile
FROM amazoncorretto:21                       # (1) imagen base con el runtime de Java
WORKDIR /app                                 # (2) carpeta de trabajo dentro de la imagen
COPY target/*.jar app.jar                    # (3) copia el jar que genera Maven
EXPOSE 8080                                  # (4) documenta el puerto que usa la app
ENTRYPOINT ["java", "-jar", "app.jar"]       # (5) comando al arrancar el contenedor
```

1. `FROM` fija la imagen de partida. Las capas de esa imagen se reutilizan, así
   que no empaquetas el sistema operativo entero.
2. `WORKDIR` crea y selecciona el directorio de trabajo; las rutas siguientes
   son relativas a él.
3. `COPY` trae un archivo de tu proyecto a la imagen. Va después de compilar
   con Maven (`mvn package`).
4. `EXPOSE` solo documenta el puerto; quien realmente lo publica es el
   `ports` del archivo de Compose o la opción `-p` de `docker run`.
5. `ENTRYPOINT` es el proceso que se ejecuta al arrancar el contenedor. El
   contenedor vive mientras vive ese proceso.

Comandos de Compose para el ciclo de vida del ejemplo:

```bash
docker compose up -d      # construye, arranca todo en segundo plano
docker compose ps         # estado de los servicios
docker compose logs -f db # registros de la base de datos en directo
docker compose down       # para y elimina contenedores y red (no los volúmenes)
```

## 6. Diagrama (Mermaid)

Una imagen, varios contenedores:

```mermaid
flowchart TD
  subgraph Imagen["Imagen de solo lectura, en capas"]
    L1["Capa base: sistema + runtime"]
    L2["Capa: dependencias"]
    L3["Capa: código de la aplicación"]
  end
  Imagen -->|"arranca"| C1["Contenedor 1<br/>con su capa de escritura"]
  Imagen -->|"arranca"| C2["Contenedor 2<br/>con su capa de escritura"]
```

Cómo levanta Compose una aplicación de dos piezas:

```mermaid
flowchart LR
  N["Navegador"] -->|"localhost:8080"| APP["Servicio app"]
  APP -->|"jdbc:mysql://db:3306/tienda"| DB["Servicio db"]
  subgraph Red["Red creada por Compose"]
    APP
    DB
  end
  DB --> V[("Volumen datos:<br/>MySQL conserva los datos")]
```

> Estos diagramas **no se han validado automáticamente**: ábrelos en Obsidian,
> en GitHub o en mermaid.live para comprobar que se ven bien.

## 7. Conceptos con los que se suele confundir

- **Imagen y contenedor**: la imagen es la plantilla de solo lectura, formada
  por capas apiladas; el contenedor es la imagen en ejecución, con encima una
  capa de escritura propia. Borrar el contenedor no borra la imagen, y borrar
  un contenedor sí borra lo que escribió.
- **Contenedor y máquina virtual**: una VM arranca su propio sistema operativo
  completo, con su kernel; un contenedor es un proceso que comparte el kernel
  de la máquina. Por eso un contenedor arranca en segundos y pesa mucho menos,
  y por eso en Windows y macOS Docker Desktop ejecuta los contenedores Linux
  dentro de una máquina virtual Linux que él mismo gestiona.
- **Docker y Docker Desktop**: Docker Engine es el motor que crea y ejecuta
  contenedores; Docker Desktop es la aplicación de escritorio que lo instala y
  lo administra en Windows y macOS.
- **Docker y Docker Compose**: Docker maneja un contenedor cada vez; Compose
  maneja un grupo de contenedores declarados en YAML, más sus redes y
  volúmenes.
- **Registry, repositorio y tag**: el registry es el servicio que guarda
  imágenes (Docker Hub); el repositorio es la colección con nombre de una
  aplicación dentro del registry; el tag identifica una imagen concreta de ese
  repositorio, normalmente una versión.

## 8. Errores frecuentes

- **Guardar los datos dentro del contenedor**: al recrearlo se pierden. Usa un
  volumen o un montaje para bases de datos y subidas de archivos.
- **Pensar que el contenedor es una máquina virtual**: no lo es. Si apagas la
  máquina, los contenedores se paran y su capa de escritura puede desaparecer;
  planifica los volúmenes y el arranque.
- **Ejecutar `docker compose up` en la carpeta equivocada**: Compose lee el
  `docker-compose.yml` del directorio actual, salvo que indiques otro con
  `-f`.
- **Fiarse de `latest`**: el tag puede apuntar a otra imagen mañana. Fija
  versiones (`mysql:8`, `node:22-slim`) si quieres repetir el entorno.
- **Escribir secretos reales en el `docker-compose.yml`**: usa variables de
  entorno externas o un gestor de secretos; un archivo que se versiona se lee.
- **Crear un contenedor por pieza a mano y olvidar la red**: con Compose los
  servicios se llaman por nombre dentro de la red que crea; si levantas
  contenedores sueltos, la configuración de red es cosa tuya.

## 9. Tres preguntas de repaso

1. ¿Qué diferencia hay entre una imagen y un contenedor?
2. ¿Qué añade Docker Compose sobre los comandos de Docker?
3. ¿Por qué los datos de una base de datos deben ir en un volumen?
4. ¿Por qué un contenedor no es una máquina virtual?

### Respuestas

1. La imagen es la plantilla de solo lectura, formada por capas; el contenedor
   es esa imagen en ejecución, con una capa de escritura propia encima. Varios
   contenedores pueden arrancar de la misma imagen.
2. Define en un único archivo YAML varios servicios con sus redes y volúmenes,
   y los arranca, consulta y detiene todos juntos con un solo comando. Además
   crea la red que permite que los servicios se llamen por su nombre.
3. Porque lo que escribe el contenedor vive en su capa de escritura: si borras
   o recreas el contenedor, esos datos desaparecen. Un volumen los conserva
   fuera del contenedor, así que sobreviven a `docker compose down`.
4. Porque una máquina virtual arranca su propio sistema operativo completo con
   su kernel, mientras que un contenedor es un proceso que comparte el kernel
   de la máquina anfitriona. Por eso el contenedor arranca en segundos y pesa
   mucho menos, aunque su aislamiento sea más débil.

## 10. Términos relacionados

- [HTTP](http.md) — el protocolo con el que se hablan el navegador y el
  contenedor de la aplicación.
- [Tomcat Servlet](tomcat-servlet.md) — un servidor Java como los que suelen
  empaquetarse en una imagen.
- [CI/CD](ci-cd.md) — la automatización que construye la imagen y la publica
  tras cada cambio.
- [ORM](orm.md) — la capa con la que la aplicación habla con la base de datos
  que corre en el otro contenedor.
- [Glosario](../Glosario.md) — índice general.

*(Pendiente de crear ficha propia para: Dockerfile, volumen, red de Docker y
registry.)*

## 11. Fuentes y límites de la explicación

- Fuentes consultadas el 1 de diciembre de 2026 (documentación oficial de
  Docker):
  - [What is a container?](https://docs.docker.com/learn/content/what-is-a-container/):
    definición de contenedor como proceso aislado, imagen inmutable por capas,
    capa de escritura del contenedor, contenedores frente a máquinas virtuales,
    registry/repositorio/tag y Docker Official Images.
  - [Docker Compose](https://docs.docker.com/compose/): definición y ejecución
    de aplicaciones multi-contenedor con un archivo YAML, servicios/redes/
    volúmenes en un solo archivo y comandos del ciclo de vida.
- Límites:
  - **No se ha construido una imagen ni se ha ejecutado `docker compose`** en
    esta sesión: el `Dockerfile` y el `docker-compose.yml` son ejemplos
    ilustrativos, no se han comprobado.
  - No se indica una versión concreta de Docker ni de Compose; los comandos
    (`docker compose ...`) corresponden a la sintaxis actual del plugin de
    Compose, que en versiones antiguas era `docker-compose`.
  - La sintaxis exacta del `docker-compose.yml` depende de la versión del
    formato; conviene consultar la referencia del archivo de Compose para la
    versión que se use.
  - Los diagramas Mermaid no se han validado automáticamente.

## 12. Mis notas

<!-- reservado para la estudiante. No borrar ni sobrescribir. -->