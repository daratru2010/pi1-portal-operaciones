# Arquitectura

El navegador de Windows llega a los puertos de loopback de Debian mediante un túnel SSH. Los enlaces del portal abren las interfaces directamente en el navegador. Dentro de la red de Compose, el nombre de servicio resuelve por DNS. Por eso el monitor consulta el puerto 80 de portal.

```mermaid
flowchart TD
    PC["Navegador en Windows"] --> SSH["Túnel SSH a sauron"]
    SSH --> N["18100 · Nginx"]
    SSH --> K["18101 · Uptime Kuma"]
    SSH --> B["18102 · BookStack"]
    SSH --> W["18103 · Wiki.js"]
    K -->|HTTP| N
    B --> M["MariaDB · 3306"]
    W --> P["PostgreSQL · 5432"]
```

| Componente | Dato persistente | Ubicación |
|---|---|---|
| Nginx | HTML versionado | Carpeta portal montada en lectura |
| Kuma | Monitores e histórico | Volumen kuma |
| BookStack | Libros, páginas y usuarios | Volumen mariadb |
| BookStack | Configuración y ficheros subidos | Volumen bookstack |
| Wiki.js | Páginas, revisiones y configuración | Volumen postgres |

Compose añade el prefijo del proyecto a redes y volúmenes. Las bases de datos solo tienen acceso por la red de Compose. La clave APP_KEY y las credenciales se conservan en .env, fuera de Git.
