# Desarrollo de Plataformas Web

## Ambiente de desarrollo con Docker Compose: Apache, PHP y MariaDB

Este repositorio proporciona un ambiente local para desarrollar aplicaciones web con PHP y MariaDB mediante Docker Compose. Está dirigido a estudiantes de la asignatura **Desarrollo de Plataformas Web**.

El propósito no es únicamente ejecutar una aplicación mediante un comando, sino comprender cómo se integran el servidor web, el intérprete de PHP, el motor de base de datos y las herramientas de administración. La infraestructura se define junto con el código fuente para facilitar su distribución, mantenimiento y reproducción en diferentes equipos.

## 1. Objetivos de aprendizaje

- Comprender la arquitectura cliente-servidor de una aplicación web dinámica.
- Identificar las responsabilidades de Apache, PHP, MariaDB y phpMyAdmin.
- Construir y ejecutar un ambiente de desarrollo utilizando Docker Compose.
- Comprender los conceptos de imagen, contenedor, red, puerto y montaje de directorios.
- Establecer conexiones entre PHP y MariaDB mediante `mysqli` o PDO.
- Diferenciar el código fuente, los datos persistentes y la configuración de infraestructura.
- Comparar Docker con otros mecanismos de configuración de ambientes web.

## 2. Tres escenarios para desarrollar aplicaciones PHP

PHP puede ejecutarse en diferentes ambientes. No existe una única herramienta obligatoria para desarrollar aplicaciones web.

| Característica | XAMPP | Instalación nativa en Linux | Docker Compose |
| --- | --- | --- | --- |
| Estrategia | Paquete integrado | Componentes instalados individualmente | Servicios en contenedores |
| Servidor web | Apache | Apache2 | Apache en contenedor |
| PHP | Incluido | Instalado mediante paquetes | Imagen de PHP |
| Base de datos | MariaDB incluida | MariaDB o MySQL instalado por separado | MariaDB en contenedor |
| Administración | Herramientas de XAMPP | Servicios del sistema operativo | Docker Compose |
| Directorio de trabajo | `/opt/lampp/htdocs/` | `/var/www/html/` | `./app/` en este repositorio |
| Configuración | Archivos de XAMPP | Archivos del sistema | `Dockerfile` y `docker-compose.yml` |
| Reproducibilidad | Depende de la versión y configuración | Depende de los paquetes y ajustes instalados | Alta con versiones y configuración controladas |

XAMPP facilita la puesta en marcha inicial. La instalación nativa permite estudiar la configuración e integración de los componentes. Docker Compose permite definir y distribuir un ambiente de trabajo con servicios aislados y una configuración compartida.

**La lógica de una aplicación PHP puede mantenerse entre estos escenarios, aunque las versiones, extensiones y parámetros de conexión pueden variar. Automatizar la infraestructura no elimina la necesidad de comprenderla.**

## 3. Componentes del ambiente

| Componente | Versión o imagen base | Responsabilidad |
| --- | --- | --- |
| Apache + PHP | `php:8.2-apache` | Recibir peticiones HTTP y ejecutar código PHP |
| MariaDB | `mariadb:10.6` | Almacenar y consultar datos relacionales |
| phpMyAdmin | `phpmyadmin/phpmyadmin` | Administrar MariaDB mediante una interfaz web |
| Docker Compose | Plugin de Docker | Construir, iniciar y coordinar los servicios |

El servicio `web` se construye mediante un `Dockerfile` que incorpora las extensiones de PHP necesarias para establecer conexiones con MariaDB. Las versiones indicadas corresponden a las seleccionadas para esta práctica; las etiquetas de imagen pueden recibir actualizaciones.

## 4. Arquitectura

```mermaid
flowchart LR
    B[Navegador]
    C[Cliente de base de datos local]
    subgraph H[Máquina anfitriona]
        A[Directorio app/]
        D[Directorio mysql_data/]
        subgraph N[Red Docker: devnet]
            W[web: Apache + PHP - 80]
            M[db: MariaDB - 3306]
            P[phpmyadmin - 80]
            W -->|db:3306| M
            P -->|db:3306| M
        end
        A ---|Bind mount| W
        D ---|Bind mount| M
    end
    B -->|localhost:8080| W
    B -->|localhost:8081| P
    C -->|localhost:3310| M
```

Cada servicio cumple una responsabilidad diferente. El navegador se comunica con Apache o phpMyAdmin mediante HTTP. PHP y phpMyAdmin se conectan al motor MariaDB mediante la red interna de Docker.

## 5. Requisitos previos

- Git.
- Docker Engine en Linux o Docker Desktop, según el sistema operativo.
- Docker Compose disponible mediante el comando `docker compose`.
- Un editor de código fuente.
- Conexión a Internet para descargar el repositorio y las imágenes iniciales.
- Puertos `8080`, `8081` y `3310` disponibles en la máquina anfitriona.

Verificar las herramientas:

```bash
git --version
docker --version
docker compose version
docker info
```

En Linux, verificar los puertos antes de iniciar el ambiente:

```bash
sudo ss -ltnp | grep -E ':(8080|8081|3310)[[:space:]]'
```

Si no se presentan coincidencias, no se observan servicios TCP escuchando en esos puertos en ese momento.

> No es necesario instalar XAMPP, Apache2, PHP ni MariaDB de manera independiente para utilizar este repositorio. Docker proporciona los componentes necesarios para esta práctica.

## 6. Obtener el repositorio

### Opción A: realizar un fork (recomendado para estudiantes)

1. Acceder al [repositorio original](https://github.com/taw-desarrollo-plataformas-web/docker-compose-apache-php-bd).
2. Seleccionar **Fork** para crear una copia en la cuenta personal de GitHub.
3. Clonar el repositorio personal, reemplazando `USUARIO_GITHUB` por el nombre de usuario correspondiente.

```bash
git clone https://github.com/USUARIO_GITHUB/docker-compose-apache-php-bd.git
cd docker-compose-apache-php-bd
```

### Opción B: clonar el repositorio original

```bash
git clone https://github.com/taw-desarrollo-plataformas-web/docker-compose-apache-php-bd.git
cd docker-compose-apache-php-bd
```

Clonar el repositorio original permite ejecutar y modificar el código localmente, pero no concede permisos para enviar cambios al repositorio de la organización.

## 7. Estructura del proyecto

```text
docker-compose-apache-php-bd/
├── app/                  # Código fuente de las aplicaciones PHP
├── Dockerfile            # Construcción de la imagen Apache + PHP
├── docker-compose.yml    # Definición de servicios, redes y montajes
├── .gitignore            # Archivos y directorios excluidos de Git
├── README.md             # Documentación
└── mysql_data/           # Datos de MariaDB (generados al ejecutar el entorno)
```

El directorio `app/` forma parte del repositorio y constituye el espacio de trabajo de los estudiantes. El directorio `mysql_data/` se genera al iniciar el ambiente y no debe incorporarse a Git.

## 8. Comprender el Dockerfile

El archivo `Dockerfile` de la configuración propuesta contiene:

```dockerfile
FROM php:8.2-apache

RUN docker-php-ext-install mysqli pdo_mysql

RUN a2enmod rewrite
```

- `FROM`: establece la imagen base, que incluye Apache y PHP 8.2.
- `RUN docker-php-ext-install`: incorpora `mysqli` y el controlador `pdo_mysql` para acceder a MariaDB o MySQL desde PHP.
- `RUN a2enmod rewrite`: habilita el módulo de reescritura de URL de Apache. Si una aplicación utiliza reglas en `.htaccess`, puede necesitar también una configuración adicional de `AllowOverride`.

Este archivo es necesario porque el servicio `web` utiliza `build: .` en lugar de ejecutar directamente la imagen base.

## 9. Comprender docker-compose.yml

El archivo define tres servicios conectados a una red común: `web`, `db` y `phpmyadmin`.

### 9.1. Servicio web

```yaml
web:
  build: .
  container_name: apache_php
  ports:
    - "8080:80"
  volumes:
    - ./app:/var/www/html
  depends_on:
    - db
  environment:
    APACHE_DOCUMENT_ROOT: /var/www/html
  networks:
    - devnet
```

`build: .` indica que Docker construye la imagen utilizando el `Dockerfile` de la raíz del repositorio. `8080:80` publica el puerto interno de Apache en el puerto 8080 del anfitrión.

El montaje `./app:/var/www/html` permite que Apache lea los archivos del directorio local `app/`. `/var/www/html` es el DocumentRoot predeterminado de la imagen base; la variable `APACHE_DOCUMENT_ROOT` es redundante en este caso y, por sí sola, no modifica la configuración de Apache.

### 9.2. Servicio de base de datos

```yaml
db:
  image: mariadb:10.6
  container_name: mariadb_dev
  restart: always
  environment:
    MYSQL_ROOT_PASSWORD: rootpass
    MYSQL_DATABASE: mydb
    MYSQL_USER: myuser
    MYSQL_PASSWORD: mypass
  volumes:
    - ./mysql_data:/var/lib/mysql
  ports:
    - "3310:3306"
  networks:
    - devnet
```

MariaDB utiliza internamente el puerto `3306`. El puerto `3310` permite acceder al servicio desde la máquina anfitriona. Las variables de entorno crean la base de datos y el usuario durante la inicialización de un directorio de datos vacío; cambiar estas variables después no actualiza automáticamente una base ya inicializada.

### 9.3. Servicio phpMyAdmin

```yaml
phpmyadmin:
  image: phpmyadmin/phpmyadmin
  container_name: phpmyadmin_dev
  restart: always
  ports:
    - "8081:80"
  environment:
    PMA_HOST: db
    PMA_USER: root
    PMA_PASSWORD: rootpass
  depends_on:
    - db
  networks:
    - devnet
```

phpMyAdmin se conecta a MariaDB mediante el nombre del servicio `db`. En esta práctica se configura el acceso automático como administrador (`root`). phpMyAdmin es una aplicación de administración, no un motor de base de datos.

### 9.4. Red de comunicación

```yaml
networks:
  devnet:
    driver: bridge
```

La red `devnet` permite que los servicios se comuniquen utilizando sus nombres. Por ejemplo, PHP puede conectarse a MariaDB con `db:3306`, sin conocer su dirección IP.

`depends_on` establece el orden de inicio de los servicios, pero no garantiza que MariaDB haya terminado de inicializarse. Si la conexión falla durante los primeros instantes, revisar los registros antes de volver a probar.

> La clave superior `version: '3.8'`, si está presente, puede omitirse en Docker Compose moderno. Una advertencia de obsolescencia no significa que los servicios hayan fallado.

## 10. Construir e iniciar el ambiente

Ejecutar desde la raíz del repositorio:

```bash
docker compose config
docker compose up -d --build
```

- `config`: valida y muestra la configuración efectiva.
- `up`: crea e inicia los servicios.
- `-d`: ejecuta los contenedores en segundo plano.
- `--build`: construye la imagen del servicio `web` antes de iniciar.

La primera ejecución puede requerir la descarga de imágenes y la compilación de extensiones PHP.

Verificar el estado de los servicios:

```bash
docker compose ps
```

Consultar los registros:

```bash
docker compose logs -f
```

Utilizar `Ctrl+C` para dejar de visualizar los registros; los contenedores iniciados con `-d` permanecen activos.

## 11. Acceso a los servicios

| Servicio | Acceso desde el anfitrión | Puerto interno |
| --- | --- | --- |
| Apache + PHP | [http://localhost:8080](http://localhost:8080) | `80` |
| phpMyAdmin | [http://localhost:8081](http://localhost:8081) | `80` |
| MariaDB | `127.0.0.1:3310` | `3306` |

### Verificar PHP

```bash
docker compose exec web php -v
docker compose exec web php -m
```

## 11. Desarrollar aplicaciones en app/

No es necesario copiar archivos al interior de los contenedores. Los estudiantes deben trabajar directamente en el directorio `app/` del repositorio.

Por ejemplo, crear `app/ejemplo01/index.php`:

```php
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Desarrollo de Plataformas Web</title>
</head>
<body>
    <h1>Mi primera aplicación PHP</h1>
    <?php
        echo '<p>PHP se ejecuta en el servidor.</p>';
        echo '<p>Versión: ' . PHP_VERSION . '</p>';
    ?>
</body>
</html>
```

Acceder a [http://localhost:8080/ejemplo01/](http://localhost:8080/ejemplo01/).

Se pueden organizar varios ejemplos en el mismo ambiente:

```text
app/
├── ejemplo01/
│   └── index.php
├── ejemplo02/
│   └── index.php
└── ejemplo03/
    └── index.php
```

| Directorio local | URL |
| --- | --- |
| `app/` | `http://localhost:8080/` |
| `app/ejemplo01/` | `http://localhost:8080/ejemplo01/` |
| `app/ejemplo02/` | `http://localhost:8080/ejemplo02/` |

El nombre `app` no aparece en la URL porque su contenido está montado directamente en la raíz del servidor web.

**No es necesario reconstruir la imagen ni reiniciar los contenedores por cada cambio en el código PHP.** El montaje permite que los cambios locales estén disponibles directamente en el contenedor; basta con recargar la página.

## 12. Comandos de uso frecuente

| Comando | Propósito |
| --- | --- |
| `docker compose up -d --build` | Construir e iniciar el ambiente |
| `docker compose up -d` | Crear o iniciar los servicios |
| `docker compose ps` | Consultar el estado de los servicios |
| `docker compose logs web` | Consultar registros de Apache/PHP |
| `docker compose logs db` | Consultar registros de MariaDB |
| `docker compose exec web bash` | Acceder a la terminal del contenedor web |
| `docker compose stop` | Detener los contenedores sin eliminarlos |
| `docker compose start` | Iniciar contenedores previamente detenidos |
| `docker compose down` | Eliminar los contenedores y la red del proyecto, conservando los directorios locales |

Utilizar `docker compose up -d --build` después de modificar el `Dockerfile`. Los cambios ordinarios en `app/` no requieren reconstrucción.

## 13. Solución de problemas frecuentes

| Problema | Qué revisar |
| --- | --- |
| `permission denied ... docker.sock` | Verificar que Docker esté activo y que el usuario tenga permisos de acceso. En Linux, el grupo `docker` otorga privilegios equivalentes a root; seguir la configuración autorizada por el docente. |
| `port is already allocated` | Verificar si los puertos 8080, 8081 o 3310 están ocupados. |
| `failed to read dockerfile` | Confirmar que existe `Dockerfile` en la raíz del repositorio y que se ejecuta desde el directorio correcto. |
| `container name ... is already in use` | Comprobar si otra copia del ambiente está usando los nombres fijos de contenedor. Detenerla antes de iniciar esta copia. |
| Error 404 o 403 | Verificar la ruta del archivo dentro de `app/`, la URL y los permisos de lectura. |
| `Class "mysqli" not found` o `could not find driver` | Comprobar las extensiones PHP y reconstruir la imagen con el Dockerfile. |
| `Connection refused` | Revisar `docker compose logs db` y verificar que MariaDB esté disponible. |
| `Access denied for user` | Comprobar las credenciales y considerar si `mysql_data/` ya fue inicializado con otras contraseñas. |
----
**Desarrollo de Plataformas Web** · Universidad Técnica Particular de Loja (UTPL)

> Una herramienta puede simplificar un proceso, pero no debería sustituir la comprensión del proceso. La formación profesional implica conocer, comparar y justificar las alternativas tecnológicas disponibles.
