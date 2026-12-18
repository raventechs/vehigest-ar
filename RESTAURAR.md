# Rodix — punto de restauración

**Versión estable de referencia (alfa): v1.9.7** — marcada con la rama de git `alfa-estable-v1.9.7` (commit 90db83e, 18/12/2026, antes de «Chofer a cargo»).

Hasta ahí Rodix andaba perfecto. Si la v1.10 diera problemas, para volver:

1. App: en GitHub, repo `vehigest-ar` → copiar el `index.html` y `sw-rodix.js` de la rama `alfa-estable-v1.9.7` (o pedirle a Claude «volvé Rodix a alfa-estable-v1.9.7»). Subir el número de caché del service worker para que los celulares se actualicen.
2. Reglas: Firebase vehigest-ar → Firestore → Reglas → pegar el archivo completo `reglas/rodix-v1.9.2-ALFA-ESTABLE.rules` → Publicar.
3. Los datos de los clientes no se tocan en ningún caso: la v1.10 solo agrega colecciones nuevas (kmLog, combustible, novedades, pendientes, codigos).
