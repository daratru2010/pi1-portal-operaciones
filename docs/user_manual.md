# Manual de usuario

## Acceso

Abrir [Portal PI-1](https://pi1.brokenpc.es/) desde un navegador. Las tarjetas llevan a [Uptime Kuma](https://monitor.pi1.brokenpc.es/), [BookStack](https://docs.pi1.brokenpc.es/) y [Wiki.js](https://wiki.pi1.brokenpc.es/). Cada aplicación utiliza su autenticación propia. En una instalación de ejemplo, utilizar los dominios configurados en la guía de despliegue.

## Uptime Kuma

Iniciar sesión como administrador autorizado. En Añadir monitor, seleccionar HTTP(s), introducir una URL HTTPS del portal, configurar el intervalo de 60 segundos y mantener la verificación TLS activada. Guardar y comprobar el estado. Repetir para los servicios públicos. Para distinguir problemas de proxy de problemas internos, añadir monitores TCP de los destinos Docker cuando sea necesario.

## BookStack

Iniciar sesión con una cuenta autorizada. Organizar la documentación en estantes, libros, capítulos y páginas. Crear o editar una página, guardar y comprobar que el contenido persiste. El acceso a las funciones depende del rol asignado.

## Wiki.js

Iniciar sesión con una cuenta autorizada. Crear una página, asignar una ruta y editar el contenido en Markdown. Guardar y comprobar su acceso e historial. Usar permisos de grupos para proteger la documentación privada.

## Resolución de problemas

| Síntoma | Comprobación |
|---|---|
| HTTP 401 del proxy o diálogo del navegador | Revisar la lista de acceso de NPM; distinguirla de la autenticación propia de la aplicación. |
| Redirección a otro dominio | Verificar destinos de NPM y URL pública de BookStack y Wiki.js. |
| HTTP 502 | Comprobar contenedores, puertos y red proxy. |
| Error TLS | Revisar DNS y certificado, sin ignorar errores de validación. |
| Página no disponible tras reinicio | Revisar volúmenes, bases de datos y logs del servicio. |

```bash
sudo docker compose ps
sudo docker exec nginx-proxy-manager nginx -t
curl -sS -I https://pi1.brokenpc.es/
sudo docker compose logs --tail=50 bookstack wikijs
```

## Prueba controlada de recuperación

En un entorno de prueba, y solo con autorización del responsable, detener el portal, esperar al sondeo de Kuma y volver a iniciarlo. Registrar las horas reales de caída y recuperación. No realizar esta prueba sobre un servicio público sin planificar la interrupción.

```bash
sudo docker compose stop portal
# Esperar al siguiente sondeo y registrar la incidencia.
sudo docker compose start portal
sudo docker compose ps
```

Las capturas de funcionamiento y la bitácora se entregan por separado. Los resultados de la prueba de caída deben registrarse cuando se ejecute; no se presupone que se haya realizado.
