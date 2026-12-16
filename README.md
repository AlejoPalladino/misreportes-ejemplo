# Mis Reportes · prototipo navegable

Prototipo de Mis Reportes (Municipalidad de Tres de Febrero), en HTML, CSS y JavaScript, sin frameworks ni servidor propio.
Se recorre completo: la página pública, el ingreso, Mis Reportes, el paso a paso del reporte, Mi barrio, las obras y Mi cuenta.

## Qué es real y qué es de ejemplo

- **Real:**
  - mapas de OpenStreetMap;
  - la ubicación del dispositivo (con el permiso del navegador);
  - la búsqueda de direcciones con Nominatim, el buscador de OpenStreetMap.
- **De ejemplo:** el ingreso (sirve cualquier DNI de 7 u 8 números y cualquier clave), los reportes, los números, las fechas y los datos de las obras.
- **Lo que hacés queda guardado en tu navegador:** un reporte que enviás aparece en Mis reportes y en el mapa de Mi barrio. Para empezar de cero, borrá los datos del sitio en el navegador.
- **No hay barras de prueba ni simuladores:** los casos se dan solos.
  - Sin conexión al enviar → aviso de que no se pudo enviar, que se va cuando vuelve internet.
  - Un archivo que no es una foto válida → la foto queda con error y se puede enviar sin ella.
  - Sin permiso de ubicación o GPS impreciso → los avisos de ubicación.
- **Hace falta internet** para ver los mapas y buscar direcciones.

## Páginas

- `index.html`: la página pública (información, alertas e ingreso).
- `mis-reportes.html`: el ingreso con DNI y, después, Inicio, Mis reportes, Detalle, Mi barrio, Obras, Mi cuenta y Ayuda.
- `nuevo-reporte.html`: el paso a paso para hacer un reporte.
- `vendor/leaflet/`: la librería del mapa (Leaflet 1.9.4, licencia BSD-2).
- `img/` y `obimg/`: la foto del inicio y los renders de las obras.

## Verlo en la compu

La forma más fiel es publicarlo (ver abajo). En la compu se abre `index.html` con el navegador. Si los mapas o la búsqueda de direcciones no cargan así, abrí la carpeta con una extensión de servidor local, por ejemplo Live Server de VS Code.

## Publicarlo en GitHub Pages

1. Creá un repositorio en GitHub, por ejemplo `mis-reportes`.
2. Tocá **Add file → Upload files** y arrastrá **todo el contenido** de esta carpeta (no la carpeta en sí), incluido `.nojekyll`. Confirmá con **Commit changes**.
3. Andá a **Settings → Pages**. En **Source** elegí **Deploy from a branch**, rama **main** y carpeta **/ (root)**. Guardá.
4. En uno o dos minutos aparece el link, con la forma `https://USUARIO.github.io/mis-reportes/`.

Con una cuenta gratuita, el sitio queda público para cualquiera que tenga el link. La etiqueta `noindex` y `robots.txt` piden a los buscadores que no lo indexen.
