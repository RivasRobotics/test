# Bicis CDMX — mapa en vivo de Ecobici

Página web responsiva que muestra las estaciones de Ecobici con bicis y anclajes disponibles en tiempo real. Usa el feed abierto GBFS de Ecobici:

- `https://gbfs.mex.lyftbikes.com/gbfs/es/station_information.json` (nombre, ubicación, capacidad)
- `https://gbfs.mex.lyftbikes.com/gbfs/es/station_status.json` (disponibilidad, se refresca cada 60 s)

## Qué hace

- Mapa con un pin por estación y el número disponible (verde 4+, ámbar 1–3, rojo 0, gris fuera de servicio).
- Modo **Tomar bici** / **Dejar bici** (cambia entre bicis y anclajes libres).
- Botón de ubicación: ordena las estaciones por cercanía.
- Búsqueda por nombre o número de estación.
- Detalle de estación: bicis mecánicas y eléctricas, anclajes, capacidad, último reporte y "Cómo llegar" (Google Maps a pie).
- Favoritas guardadas en el teléfono.
- Hoja inferior deslizable en el celular y panel lateral en pantallas grandes.

## Publicación

Se publica con GitHub Pages desde la rama `main` (carpeta raíz). Toda la página está en `index.html`.

Probar en tu computadora:
```bash
python3 -m http.server 8000   # luego abre http://localhost:8000
```

## Si el navegador bloquea los datos (CORS)

La app lee el feed directamente desde el navegador. Si en la consola ves un error de CORS, pon un mini proxy, por ejemplo un Cloudflare Worker gratuito:

```js
export default {
  async fetch(req) {
    const path = new URL(req.url).pathname;           // p. ej. /station_status.json
    const r = await fetch('https://gbfs.mex.lyftbikes.com/gbfs/es' + path);
    return new Response(r.body, { headers: {
      'content-type': 'application/json',
      'access-control-allow-origin': '*',
      'cache-control': 'max-age=30'
    }});
  }
};
```
Luego cambia `BASE` en `index.html` por la URL de tu worker (terminada en `/`).

## Créditos

Datos: Ecobici CDMX (GBFS). Mapa: © OpenStreetMap, © CARTO. App no oficial, sin relación con Ecobici ni con Lyft.
