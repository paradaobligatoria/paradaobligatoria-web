# Web de Parada Obligatoria

Web hecha con Astro. Es gratis de alojar en Netlify y se actualiza sola cada vez que cambiáis algo en GitHub.

## Cómo añadir una parada nueva (lo único que tendréis que tocar)
1. Abrid `src/data/paradas.json` en GitHub (botón del lápiz para editar).
2. Copiad un bloque `{ ... }` entero y cambiad los datos:
   - `slug`: nombre corto sin tildes ni espacios (ej. `bar-pepe-tijola`). Será la dirección de la ficha.
   - `reel`: el código del reel. En `instagram.com/reel/DbdOYc9xE6g/` el código es `DbdOYc9xE6g`.
   - `lat` y `lon`: en Google Maps, mantened pulsado el sitio y copiad los dos números.
   - `img`: la foto de portada, subida a `public/img/reels/`.
   - `categoria`: Comer, Pueblos, Rutas o Planes.
3. Guardad («Commit changes»). En 1-2 minutos está en la web.

## Opiniones con ticket
Llegan a Netlify > vuestro sitio > Forms > «opiniones», con la foto del ticket. Desde ahí se pueden descargar y avisar por email.

## Pendiente antes de anunciar la web
- Textos legales (`src/pages/legal/`): aviso legal, privacidad, cookies y bases del sorteo.
- Cambiar `site` en `astro.config.mjs` cuando tengáis dominio.
- Sustituir las imágenes de `public/img/reels/` por portadas a buena calidad.

## Probar en vuestro ordenador (opcional)
`npm install` y luego `npm run dev`, y abrid http://localhost:4321
