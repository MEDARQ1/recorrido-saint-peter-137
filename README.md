# Recorrido virtual 360, Saint Peter Apartamentos, 137 m²

Página web estática: no necesita instalación ni compilación.

- `index.html`: la página, con todo el código (HTML, CSS y JavaScript)
- `img/`: panorámicas 360 (`7.jpg`) y su versión pequeña (`7s.jpg`)
- `media/`: logo, plano, video del televisor y máscaras de las plantas

## Verlo en el computador

El navegador bloquea las imágenes si se abre `index.html` con doble clic. Hay que servir la carpeta:

    python3 -m http.server 8000

y abrir http://localhost:8000

## Publicarlo con GitHub Pages

Settings > Pages > Deploy from a branch > `main` y `/ (root)` > Save.

## Cambiar contenido

- Música: agregar `media/musica.mp3` y poner `MUSICA=true` en `index.html`
- Video de los televisores: reemplazar `media/tv.mp4` y `media/tv.webm` (el mismo video en los dos formatos)
- Ambientes, textos y puntos de avance: lista `S` dentro de `index.html`

El video de los televisores está hecho con los renders del proyecto.
