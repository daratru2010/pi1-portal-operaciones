# Arquitectura técnica

El proyecto se ejecuta en Debian con Docker Compose. Nginx Proxy Manager (NPM) recibe las solicitudes HTTPS y las distribuye mediante la red Docker compartida. Los usuarios acceden desde cualquier navegador, sin túnel SSH. El panel administrativo de NPM permanece en loopback.

## Diagrama de arquitectura

```mermaid
flowchart TD
    C["Navegador HTTPS"] --> N["Nginx Proxy Manager"]
    subgraph proxy["Red Docker proxy"]
        N --> P["Portal · Nginx:80"]
        N --> K["Uptime Kuma:3001"]
        N --> B["BookStack:80"]
        N --> W["Wiki.js:3000"]
    end
    subgraph datos["Red del proyecto Compose"]
        B --> M[("MariaDB")]
        W --> D[("PostgreSQL")]
        K --> V[("Volumen Kuma")]
    end
    K -. comprobaciones HTTP .-> P
    K -. comprobaciones HTTPS .-> N
```

## Enrutamiento

| Servicio | URL del proyecto | Destino de NPM |
|---|---|---|
| Portal | https://pi1.brokenpc.es/ | pi1-portal:80 |
| Monitorización | https://monitor.pi1.brokenpc.es/ | pi1-kuma:3001 |
| Documentación | https://docs.pi1.brokenpc.es/ | pi1-bookstack:80 |
| Wiki | https://wiki.pi1.brokenpc.es/ | pi1-wikijs:3000 |

NPM termina TLS y reenvía las peticiones HTTP internamente. BookStack tiene configurada su URL pública HTTPS. Los cuatro servicios disponen de puertos de diagnóstico ligados a loopback; las bases de datos no tienen puertos publicados.

## Persistencia y relaciones

| Componente | Dato persistente | Almacenamiento |
|---|---|---|
| Portal | HTML | Directorio montado en lectura |
| Kuma | Monitores e histórico | Volumen kuma |
| BookStack | Libros, páginas y usuarios | Volumen mariadb |
| BookStack | Configuración y archivos | Volumen bookstack |
| Wiki.js | Páginas, revisiones y configuración | Volumen postgres |

La autenticación corresponde a cada aplicación. Las cuentas iniciales deben configurarse antes de abrir el acceso público. Las credenciales y APP_KEY se mantienen en el fichero privado .env, fuera de GitHub.
