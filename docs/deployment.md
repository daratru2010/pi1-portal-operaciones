# Despliegue en Debian

Necesitas acceso SSH, permisos sudo, Docker Engine con el complemento Compose v2, Bash, OpenSSL, curl, iproute2 y unzip. El VPS necesita acceso saliente a los registros de imágenes. Ejecuta los comandos de servidor desde la carpeta que contiene compose.yaml. Se supone que has copiado el ZIP nuevo a tu directorio personal.

```bash
cd ~
unzip pi1-portal-operaciones.zip
cd pi1-portal-operaciones
bash scripts/inventario.sh
```

Si ya existe una carpeta con ese nombre, extrae el paquete en otro directorio vacío. Revisa memoria disponible, espacio en / y puertos 18100–18103. Si alguno está ocupado antes del primer arranque, detente y ajusta el puerto afectado en compose.yaml, APP_URL si corresponde, enlaces del portal, túnel y comprobaciones. Los contenedores de P12 pertenecen a otro proyecto.

```bash
bash scripts/preparar.sh
sudo docker compose config --quiet
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
bash scripts/comprobar.sh
```

Ejecuta preparar.sh con tu usuario habitual. Solicita el nombre de la cuenta técnica de las bases de datos y genera claves independientes. Si ya hay .env lo conserva. La validación silenciosa evita mostrar secretos. En el primer arranque las bases de datos y las migraciones pueden tardar. Si la comprobación falla, revisa el servicio afectado y repítela cuando esté listo.

```bash
sudo docker compose logs --tail=50 bookstack mariadb
sudo docker compose logs --tail=50 wikijs postgres
```

Desde Windows abre otra terminal con el mismo destino SSH que usas normalmente para sauron (sustituye el último argumento si no usas ese alias). Déjala abierta.

```console
ssh -N -o ExitOnForwardFailure=yes -L 18100:127.0.0.1:18100 -L 18101:127.0.0.1:18101 -L 18102:127.0.0.1:18102 -L 18103:127.0.0.1:18103 sauron
```

Abre http://127.0.0.1:18100. Completa las tres altas desde el navegador siguiendo los manuales. Para pausar el conjunto usa `sudo docker compose stop`; para reanudarlo, `sudo docker compose start`. Conserva los volúmenes y .env. Registra las versiones efectivas con `sudo docker compose images` al hacer la entrega, ya que las etiquetas pueden actualizarse.

## Publicación y reproducción

Crea en tu cuenta de GitHub un repositorio vacío llamado pi1-portal-operaciones. Desde la carpeta del proyecto ejecuta lo siguiente tras sustituir TU_CUENTA por tu nombre de GitHub y configurar tu identidad de Git si es la primera vez. Revisa las capturas antes de incluirlas: pueden contener correos o información del servidor.

```bash
git init -b main
git add .gitignore README.md compose.yaml docs portal scripts
git diff --cached --stat
git commit -m "Documenta y configura el portal de operaciones PI-1"
git remote add origin https://github.com/TU_CUENTA/pi1-portal-operaciones.git
git push -u origin main
```

Incluye la URL real en la portada del repositorio y en la memoria. Desde otra VM Debian con los requisitos anteriores, clona el repositorio y repite desde el inventario con un .env nuevo. Registra si las cuatro interfaces responden, si el monitor cambia de estado y cualquier corrección necesaria. GitBook aparece mencionado en el apartado A.1: si se exige su URL, importa la documentación del repositorio y añade la dirección publicada.

## Referencia de configuración: compose.yaml

```yaml
name: pi1-portal-operaciones
services:
  portal:
    image: nginx:stable-alpine
    restart: unless-stopped
    ports: ["127.0.0.1:18100:80"]
    volumes: ["./portal:/usr/share/nginx/html:ro"]
  kuma:
    image: louislam/uptime-kuma:2
    restart: unless-stopped
    ports: ["127.0.0.1:18101:3001"]
    volumes: ["kuma:/app/data"]
  mariadb:
    image: mariadb:11.4
    restart: unless-stopped
    environment:
      MARIADB_DATABASE: bookstack
      MARIADB_USER: ${DB_LOGIN:?Ejecuta preparar.sh}
      MARIADB_PASSWORD: ${BOOK_PASS:?}
      MARIADB_ROOT_PASSWORD: ${ROOT_PASS:?}
    volumes: ["mariadb:/var/lib/mysql"]
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 20
  bookstack:
    image: lscr.io/linuxserver/bookstack:latest
    restart: unless-stopped
    ports: ["127.0.0.1:18102:80"]
    depends_on:
      mariadb:
        condition: service_healthy
    environment:
      PUID: ${PI_UID:?}
      PGID: ${PI_GID:?}
      TZ: Europe/Madrid
      APP_URL: http://127.0.0.1:18102
      APP_KEY: ${APP_KEY:?}
      DB_HOST: mariadb
      DB_PORT: 3306
      DB_DATABASE: bookstack
      DB_USERNAME: ${DB_LOGIN:?}
      DB_PASSWORD: ${BOOK_PASS:?}
    volumes: ["bookstack:/config"]
  postgres:
    image: postgres:17-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: wikijs
      POSTGRES_USER: ${DB_LOGIN:?}
      POSTGRES_PASSWORD: ${WIKI_PASS:?}
    volumes: ["postgres:/var/lib/postgresql/data"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U \"$$POSTGRES_USER\" -d wikijs"]
      interval: 10s
      timeout: 5s
      retries: 20
  wikijs:
    image: ghcr.io/requarks/wiki:2
    restart: unless-stopped
    depends_on:
      postgres:
        condition: service_healthy
    ports: ["127.0.0.1:18103:3000"]
    environment:
      DB_TYPE: postgres
      DB_HOST: postgres
      DB_PORT: 5432
      DB_NAME: wikijs
      DB_USER: ${DB_LOGIN:?}
      DB_PASS: ${WIKI_PASS:?}
volumes:
  kuma:
  mariadb:
  bookstack:
  postgres:

```

## Referencia de configuración: compose.override.yaml

```yaml
# Gestionado por publicar-pi1.sh
services:
  portal:
    networks:
      default: {}
      proxy:
        aliases: [pi1-portal]
  kuma:
    networks:
      default: {}
      proxy:
        aliases: [pi1-kuma]
  bookstack:
    networks:
      default: {}
      proxy:
        aliases: [pi1-bookstack]
    environment:
      APP_URL: https://docs.pi1.brokenpc.es
  wikijs:
    networks:
      default: {}
      proxy:
        aliases: [pi1-wikijs]
networks:
  proxy:
    external: true
    name: proxy

```

## Referencia de configuración: .env.example

```dotenv
# Sustituir todos los marcadores por valores apropiados antes del despliegue.
DB_LOGIN=CAMBIAR_DB_LOGIN
PI_UID=CAMBIAR_PI_UID
PI_GID=CAMBIAR_PI_GID
BOOK_PASS=CAMBIAR_BOOK_PASS
WIKI_PASS=CAMBIAR_WIKI_PASS
ROOT_PASS=CAMBIAR_ROOT_PASS
APP_KEY=CAMBIAR_APP_KEY

```
