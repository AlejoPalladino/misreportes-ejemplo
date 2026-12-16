# Mis Reportes · prototipo navegable

Prototipo de Mis Reportes (Municipalidad de Tres de Febrero), en HTML, CSS y JavaScript, sin frameworks ni servidor propio.
Se recorre completo: la página pública, el ingreso, Mis Reportes, el paso a paso del reporte, Mi barrio, las obras y Mi cuenta.

## Qué es real y qué es de ejemplo

- **Real:**
  - mapas de OpenStreetMap;
  - la ubicación del dispositivo (con el permiso del navegador);
  - la búsqueda de direcciones con Nominatim, el buscador de OpenStreetMap.
- **De ejemplo:** el ingreso (sirve cualquier DNI de 7 u 8 números y cualquier clave), los reportes, los números, las fechas y los datos de las obras.
- **Lo que hacés queda guardado en tu navegador:** un reporte que enviás aparece en Mis reportes y en el mapa de Mi barrio. «Restablecer ejemplo» lo borra.
- **Hace falta internet** para ver los mapas y buscar direcciones.

## Páginas

- `index.html`: la página pública (información, alertas e ingreso).
- `mis-reportes.html`: el ingreso con DNI y, después, Inicio, Mis reportes, Detalle, Mi barrio, Obras, Mi cuenta y Ayuda.
- `nuevo-reporte.html`: el paso a paso para hacer un reporte.
- `vendor/leaflet/`: la librería del mapa (Leaflet 1.9.4, licencia BSD-2).
- `img/` y `obimg/`: la foto del inicio y los renders de las obras.


