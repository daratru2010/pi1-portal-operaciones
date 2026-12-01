# Uso del portal y prueba de recuperación

1. Abre el túnel descrito en la guía de despliegue y entra en http://127.0.0.1:18100. Desde la portada puedes abrir cualquiera de las tres herramientas.
2. En la primera entrada en Kuma, elige SQLite si aparece el selector de base de datos. Crea tu cuenta con credenciales propias.
3. Añade un monitor HTTP(s), llámalo «Portal PI-1» y escribe `http://portal/`. Guarda y espera al primer resultado correcto. Toma la captura inicial.
4. En la carpeta del proyecto, ejecuta el primer comando de abajo. Espera al siguiente sondeo (y a los reintentos configurados). Captura el estado caído con la hora visible. Si el monitor sigue en verde, comprueba su URL y el intervalo.
5. Ejecuta el segundo comando, comprueba la recuperación en Kuma y recarga la web. Anota en Wiki.js las horas reales, la causa conocida y la intervención.

```bash
sudo docker compose stop portal
# Tras observar y capturar la caída:
sudo docker compose start portal
```

Si el navegador no llega a ninguna herramienta, comprueba el túnel. Si solo falla una, prueba su puerto desde el VPS con scripts/comprobar.sh y consulta sus logs. Un HTTP 200 confirma que se sirve la página; para validar cada wiki guarda y vuelve a abrir una página.
