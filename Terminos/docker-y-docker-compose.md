---
termino: Docker y Docker Compose
fecha_creacion: 2026-12-01
fecha_actualizacion: 2026-12-01
estado: revisado
etiquetas: [docker, contenedores, despliegue, desarrollo]
---

# Docker y Docker Compose

## 1. Definición breve

**Docker** empaqueta una aplicación junto con todo lo que necesita para
funcionar (sistema base, runtime, librerías y código) en una **imagen**. De esa
imagen se pueden poner en marcha **contenedores** que se comportan igual en
cualquier máquina que tenga Docker.

**Docker Compose** es la herramienta para aplicaciones con **varias piezas**: se
definen todos los servicios (la app, la base de datos, la caché…) en un único
archivo YAML y se arrancan juntos con un solo comando.

En una frase: Docker resuelve el «en mi máquina funciona»; Compose resuelve el
«tengo que levantar tres programas a la vez».

## 2. Explicación paso a paso

**Con Docker (una sola pieza)**

1. Escribes un `Dockerfile`: la receta de la imagen (imagen base, copiar el
   código, instalar dependencias y comando de arranque).
2. Construyes la imagen con `docker build`. La imagen es de solo lectura y se
   compone de capas.
3. Pones en marcha el contenedor con `docker run`. El contenedor es un proceso
   aislado, con su propio sistema de archivos y su vista de los procesos.
4. Si el contenedor escribe datos, esos van a su capa de escritura: al borrar el
   contenedor se pierden. Para conservarlos se usan volúmenes.

**Con Docker Compose (varias piezas)**

1. Escribes `docker-compose.yml`: un servicio por pieza (`app`, `db`), con su
   imagen o su ruta de construcción, sus puertos, sus variables y sus volúmenes.
2. Compose crea una red para esos servicios, así que se llaman por su nombre
   (`db`), no por IP.
3. Ejecutas `docker compose up`. Compose construye lo que falte, descarga las
   imágenes, crea la red y arranca todos los servicios en el orden correcto.
4. Con `docker compose ps` ves el estado, con `docker compose logs` los registros
   y con `docker compose down` paras todo y eliminas la red que creó.

## 3. Para qué sirve y cuándo se utilizar

- **Docker** sirve para que el entorno no dependa del ordenador: el mismo
  contenedor corre en tu portátil, en el servidor de pruebas y en producción.
- Sirve también para aislar dependencias: dos proyectos pueden usar versiones
  distintas de Java, Node o Python sin pelearse.
- **Compose** sirve para levantar de una vez una aplicación completa (API, base
  de datos, cliente) y para dejar escrito el arquitectura del proyecto.
- Se usa Compose en desarrollo, pruebas, integración continua y también en
  servidores pequeños: define servicios, redes y volúmenes en un solo archivo y
  gestiona su ciclo de vida (arrancar, parar, reconstruir, ver registros).
- Regla práctica: una sola pieza → Docker basta; dos o más piezas que tienen que
  hablar entre sí → Compose.

## 4. Ejemplo práctico relacionado con DAW

Una API REST con su base de datos:

- El servicio `app` se construye desde el `Dockerfile` del proyecto y publica el
  puerto 8080 en el tuyo.
- El servicio `db` usa una imagen oficial de MySQL y guarda los datos en un
  volumen para que no se pierdan al reiniciar.
- La aplicación se conecta a la base escribiendo `db` como nombre de máquina:
  Compose crea la red y resuelve ese nombre.

```yaml
services:
  app:
    build: .                 # construye desde el Dockerfile de esta carpeta
    ports:
      - "8080:8080"          # tu puerto 8080 → el puerto 8080 del contenedor
    environment:
      DB_HOST: db            # nombre del servicio, resuelto por Compose
    depends_on:
      - db
  db:
    image: mysql:8            # imagen oficial de Docker Hub, sin Dockerfile
    environment:
      MYSQL_ROOT_PASSWORD: ejemplo   # valor de prueba, nunca uno real
    volumes:
      - datos:/var/lib/mysql  # los datos sobreviven al contenedor
volumes:
  datos:
```

Con eso, `docker compose up` levanta las dos piezas: primera descarga o genera
las imágenes, después crea la red y los contenedores.

## 5. Código pequeño comentado

`Dockerfile` de la aplicación:

```dockerfile
FROM amazoncorretto:21                 # imagen base con el runtime de Java
WORKDIR /app
COPY target/*.jar app.jar              # copia el jar generado por Maven
EXPOSE 8080                            # documenta el puerto que usa la app
ENTRYPOINT ["java", "-jar", "app.jar"] # comando al arrancar el contenedor
```

Y el archivo de Compose que lo acompaña (versión mínima, la del apartado 4):
solo dos servicios, sus puertos, una variable de entorno y un volumen.

## 6. Diagrama (Mermaid)

Una imagen, varios contenedores:

```mermaid
flowchart TD
  subgraph Imagen["Imagen (solo lectura, en capas)"]
    L1["Capas: sistema base + runtime + dependencias + código"]
  end
  Imagen --> C1["Contenedor 1 (con su capa de escritura)"]
  Imagen --> C2["Contenedor 2 (con su capa de escritura)"]
```

Compose arranca el stack completo:

```mermaid
flowchart LR
  N["Navegador"] -->|"localhost:8080"| APP["Servicio app"]
  APP -->|"jdbc:mysql://db:3306"| DB["Servicio db"]
  subgraph Red["Red creada por Compose"]
    APP
    DB
  end
  DB --> V[("Volumen: datos persistentes")]
```

## 7. Conceptos con los que se suele confundir

- **Imagen y contenedor**: la imagen es la plantilla de solo lectura (miles de
  capas apiladas); el contenedor es la imagen en ejecución, con encima una capa
  de escritura suya. Borrar el contenedor no borra la imagen, y borrar un
  contenedor sí borra lo que escribió.
- **Contenedor y máquina virtual**: una VM arranca su propio sistema operativo
  completo con su kernel; un contenedor es un proceso que comparte el kernel de
  la máquina. Por eso un contenedor arranca en segundos y pesa mucho menos.
- **Docker y Docker Desktop**: Docker Engine es el motor que crea y ejecuta
  contenedores; Docker Desktop es la aplicación de escritorio que lo instala y
  administra (en Windows y macOS lo ejecuta dentro de una máquina virtual Linux).
- **Docker y Docker Compose**: Docker maneja un contenedor cada vez; Compose
  maneja un grupo de contenedores declarados en YAML.
- **Registry, repositorio y tag**: el registry es el servicio que guarda
  imágenes (Docker Hub); el repositorio es la colección con nombre de una app;
  el tag identifica una imagen concreta dentro del repositorio (una versión).

## 8. Errores frecuentes

- **Guardar los datos dentro del contenedor**: al recrearlo se pierden. Usa un
  volumen o un montaje para bases de datos y subidas.
- **Pensar que el contenedor es una máquina virtual**: no lo es; si apagas la
  máquina, los contenedores se paran y su capa de escritura puede desaparecer.
- **Ejecutar `docker compose up` en la carpeta equivocada**: Compose solo lee el
  `docker-compose.yml` del directorio actual (o el que indiques con `-f`).
- **Fiarse de `latest`**: el tag puede apuntar a otra imagen mañana. Fija
  versiones (`mysql:8`, `node:22-slim`) si quieres repetir el entorno.
- **Escribir secretos reales en el `docker-compose.yml`**: usa variables de
  entorno externas o un gestor de secretos; un archivo versionado se lee.
- **Crear un contenedor por pieza a mano y olvidar la red**: con Compose los
  servicios se llaman por nombre; si levantas contenedores suelos tienes que
  configurar la red tú.

## 9. Tres preguntas de repaso

1. ¿Qué diferencia hay entre una imagen y un contenedor?
2. ¿Qué añade Docker Compose sobre los comandos de Docker?
3. ¿Por qué los datos de una base de datos deben ir en un volumen?

### Respuestas

1. La imagen es la plantilla de solo lectura; el contenedor es esa imagen en
   ejecución, con una capa de escritura propia.
2. Define en un único archivo YAML varios servicios con sus redes y volúmenes, y
   los arranca, consulta y detiene todos juntos con un solo comando.
3. Porque lo que escribe el contenedor vive en su capa de escritura: si borras o
   recreas el contenedor, esos datos desaparecen. Un volumen los conserva.

## 10. Términos relacionados

- [HTTP](Terminos/http.md) — el protocolo con el que se hablan el navegador y el
  contenedor de la aplicación.
- [Tomcat Servlet](Terminos/tomcat-servlet.md) — un servidor Java como los que
  suelen empaquetarse en una imagen.
- [CI/CD](Terminos/ci-cd.md) — la automatización que construye la imagen y la
  publica tras cada cambio.
- [¿Qué es un contenedor? (Docker Learn)](https://docs.docker.com/learn/content/what-is-a-container/) —
  guía oficial sobre contenedores e imágenes.
- [Docker Compose](https://docs.docker.com/compose/) — documentación oficial de
  Compose.

## 11. Fuentes y límites de la explicación

- Fuentes consultadas (documentación oficial de Docker):
  - [What is a container?](https://docs.docker.com/learn/content/what-is-a-container/)
    (contenedor como proceso aislado, imagen inmutable por capas, writable
    layer, registry/repositorio/tag, contenedores frente a máquinas virtuales).
  - [Docker Compose](https://docs.docker.com/compose/) (definir y ejecutar
    aplicaciones multi-contenedor con un archivo YAML y comandos de ciclo de
    vida).
- Límites: **no** se ha construido una imagen ni ejecutado `docker compose` en
  esta sesión; el `Dockerfile` y el `docker-compose.yml` son ejemplos
  ilustrativos, no se han comprobado. No se indica versión concreta de Docker.
  Los diagramas **necesitan comprobación visual** (no se validan
  automáticamente).

## 12. Mis notas

<!-- reservado para la estudiante. No borrar ni sobrescribir. -->