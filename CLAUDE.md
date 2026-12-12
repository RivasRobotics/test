# Bicis CDMX

Página web responsiva (app no oficial) que muestra en un mapa las estaciones de Ecobici de la Ciudad de México con disponibilidad en tiempo real. Publicada con GitHub Pages desde la rama `main` (carpeta raíz): https://rivasrobotics.github.io/test/

El usuario habla español: responde y escribe textos de la interfaz en español de México.

## Estructura

- `index.html` — toda la app (HTML, CSS y JS en un solo archivo, sin build).
- `README.md` — descripción y cómo publicar.
- `.nojekyll` — evita que GitHub Pages procese el sitio con Jekyll.

## Cómo funciona

- Mapa: Leaflet 1.9.4 desde cdnjs. Mosaicos de OpenStreetMap (`tile.openstreetmap.org`), sin API key. **No usar CARTO** (ahora pide API key). En modo oscuro los mosaicos se invierten con CSS (`.tiles-dark`).
- Datos: feed GBFS abierto de Ecobici, sin llave, con CORS abierto:
  - `https://gbfs.mex.lyftbikes.com/gbfs/es/station_information.json`
  - `https://gbfs.mex.lyftbikes.com/gbfs/es/station_status.json` (se consulta cada 15 s, `REFRESH_MS`)
- Pines: `L.divIcon` con el número de bicis disponibles. Colores: verde 4+, ámbar 1–3, rojo 0, gris fuera de servicio. Con zoom < 15 se encogen a puntos (clase `.far`).
- Actividad en vivo: cada lectura se compara con la anterior (`detectChanges`). Menos bicis = alguien tomó → **pulso rojo** "−n". Más bicis = alguien devolvió → **pulso verde** "+n". Los eventos se reparten al azar dentro del intervalo para que se vean continuos; cada evento aparece a la vez en el mapa (`pulse`) y en el feed "Actividad en vivo" (`feedHTML`), y la franja "En vivo" suma los últimos 10 min.
- Lista: estaciones más cercanas a tu ubicación (botón de ubicación) o al centro del mapa; búsqueda por nombre o número; favoritas en `localStorage` (prefijo `bicis.`).
- Detalle de estación: bicis mecánicas/eléctricas, anclajes libres, capacidad, último reporte y "Cómo llegar" (Google Maps a pie).
- Layout: hoja inferior deslizable en móvil; panel lateral fijo de 390 px desde 900 px.
- El aviso "No se pudo actualizar" solo aparece tras 2 fallos seguidos (`S.fails`).

## Decisiones

- Se quitó el selector "Tomar bici / Dejar bici": los pines siempre muestran bicis disponibles (`S.mode` fijo en `'bikes'`).
- Cuidado con nombres de clase genéricos: una clase `.empty` global rompió los pines rojos (`.pin.empty`). El texto vacío del feed usa `.noev`.
- Todo valor que viene del feed se escapa con `esc()` antes de meterlo al HTML.

## Probar

```bash
python3 -m http.server 8000   # luego abre http://localhost:8000
```
GitHub Pages publica cada push a `main` en 1–2 minutos.

## Ideas pendientes

- Capa opcional con la ubicación de los postes del C5 o de los radares de Fotocívicas (datos abiertos de datos.cdmx.gob.mx; no hay video público).
- Sonido opcional al haber movimiento, modo pantalla completa solo con animaciones, ranking de estaciones con más movimiento.
