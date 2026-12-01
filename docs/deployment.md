# Guía de despliegue en Debian

La guía reconstruye la arquitectura funcional con una portada mínima equivalente. La interfaz personalizada original no se publica como código fuente. Ejecutar en un entorno nuevo; no aplicar sobre otro despliegue sin revisar sus redes, puertos y volúmenes.

## 1. Requisitos

Debian con Docker Engine y Compose v2 instalados, acceso sudo, Bash, OpenSSL, curl, DNS administrable y dominio propio. Permitir TCP 80/443 hacia el proxy para HTTPS público. Mantener el panel administrativo fuera de Internet.

```bash
docker --version
docker compose version
sudo ss -lntp
mkdir -p ~/pi1-portal-operaciones/portal
cd ~/pi1-portal-operaciones
sudo docker network inspect proxy >/dev/null 2>&1 || sudo docker network create proxy
```

## 2. Variables privadas

Generar un fichero nuevo. El siguiente bloque se detiene si ya existe un .env.

```bash
(
set -eu
umask 077
test ! -e .env
read -rp 'Usuario técnico de bases de datos: ' login
[[ $login =~ ^[a-z][a-z0-9_]{0,30}$ && $login != root && $login != postgres && $login != mysql && $login != mariadb && $login != pg_* ]]
printf '%s\n' \
  "DB_LOGIN=$login" "PI_UID=$(id -u)" "PI_GID=$(id -g)" \
  "BOOK_PASS=$(openssl rand -hex 32)" \
  "WIKI_PASS=$(openssl rand -hex 32)" \
  "ROOT_PASS=$(openssl rand -hex 32)" \
  "APP_KEY=base64:$(openssl rand -base64 32)" > .env
chmod 600 .env
)
```

Estructura de referencia; no utilizar los marcadores como contraseñas:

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

## 3. Docker Compose

Crear compose.yaml con el contenido siguiente, derivado del archivo original. Las etiquetas de las imágenes pueden cambiar con futuras actualizaciones.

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
      MARIADB_USER: ${DB_LOGIN:?Genera el fichero .env}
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

Crear compose.override.yaml para conectar las aplicaciones a la red proxy. Sustituir pi1.example.org por un dominio propio.

```yaml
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
      APP_URL: https://docs.pi1.example.org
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

## 4. Portada funcional

Crear portal/index.html con los siguientes enlaces, sustituyendo el dominio de ejemplo en los tres destinos.

```html
<!doctype html>
<html lang="es">
<head><meta charset="utf-8"><title>Portal PI-1</title></head>
<body>
<h1>Portal de operaciones PI-1</h1>
<ul>
<li><a href="https://monitor.pi1.example.org/">Uptime Kuma</a></li>
<li><a href="https://docs.pi1.example.org/">BookStack</a></li>
<li><a href="https://wiki.pi1.example.org/">Wiki.js</a></li>
</ul>
</body>
</html>
```

## 5. Arranque

```bash
sudo docker compose config --quiet
sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs --tail=50 bookstack mariadb
sudo docker compose logs --tail=50 wikijs postgres
```

No publicar salidas completas de variables de entorno. Si falla el arranque, revisar disponibilidad de puertos, permisos y estado de las bases de datos. Las migraciones iniciales pueden tardar.

## 6. Proxy inverso y HTTPS

Si ya existe NPM conectado a la red proxy, reutilizarlo. Si no existe y los puertos 80/443 están libres, se puede instalar un NPM independiente:

```bash
sudo docker run -d --name nginx-proxy-manager \
  --restart unless-stopped --network proxy \
  -p 80:80 -p 443:443 -p 127.0.0.1:81:81 \
  -v npm-data:/data -v npm-letsencrypt:/etc/letsencrypt \
  jc21/nginx-proxy-manager:2.17.1
```

Administrar NPM a través de un túnel SSH desde el equipo autorizado, sustituyendo ADMIN y SERVIDOR por los datos propios:

```bash
ssh -N -L 8181:127.0.0.1:81 ADMIN@SERVIDOR
```

Abrir http://localhost:8181 y completar la configuración administrativa. Cambiar cualquier credencial inicial. Crear registros DNS A (y AAAA únicamente si existe conectividad IPv6 correcta) para los cuatro nombres, apuntando al servidor.

En NPM, crear cuatro Proxy Hosts con esquema HTTP:

| Dominio de ejemplo | Forward Hostname | Forward Port |
|---|---|---:|
| pi1.example.org | pi1-portal | 80 |
| monitor.pi1.example.org | pi1-kuma | 3001 |
| docs.pi1.example.org | pi1-bookstack | 80 |
| wiki.pi1.example.org | pi1-wikijs | 3000 |

Activar soporte WebSocket para Kuma y Wiki.js. Solicitar certificados Let's Encrypt y activar Force SSL. Durante la primera configuración, restringir el acceso de las aplicaciones a administradores mediante listas de acceso por IP. No abrir los asistentes iniciales al público. Completar las altas, sustituir credenciales iniciales y verificar permisos de invitados antes de retirar la restricción temporal. El portal puede ser público; las aplicaciones deben mantener autenticación interna.

## 7. Validación

```bash
sudo docker compose ps
sudo docker exec nginx-proxy-manager nginx -t
for puerto in 18100 18101 18102 18103; do
  curl -sS -o /dev/null -w '%{http_code}\n' "http://127.0.0.1:$puerto/"
done
for host in pi1 monitor.pi1 docs.pi1 wiki.pi1; do
  curl -sS -L --max-redirs 5 --max-time 20 -o /dev/null \
    -w '%{http_code} %{url_effective} TLS=%{ssl_verify_result}\n' \
    "https://$host.example.org/"
done
```

Sustituir example.org por el dominio propio. Un HTTP 200 no demuestra por sí solo el inicio de sesión; comprobar cada aplicación con una cuenta autorizada. En el despliegue original se comprobó la respuesta directa de los cuatro servicios (200, 302, 302 y 200) y su pertenencia a la red proxy mediante Docker. La prueba de una instalación limpia de esta guía queda pendiente.

## 8. Mantenimiento

Utilizar sudo docker compose stop y sudo docker compose start para pausar y reanudar sin eliminar volúmenes. Conservar copias seguras de los datos persistentes y del .env. No utilizar docker compose down -v sobre datos que deban conservarse. Las copias de seguridad y la restauración deben verificarse aparte.
