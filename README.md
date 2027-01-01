# Recorrido virtual 360, Saint Peter Apartamentos, 137 m²

Página web estática: no necesita instalación ni compilación.

- `index.html`: la página, con todo el código (HTML, CSS y JavaScript)
- `img/`: panorámicas 360 (`7.jpg`) y su versión pequeña (`7s.jpg`)
- `media/`: logo, plano, video de respaldo del televisor y máscaras de las plantas

## Verlo en el computador

El navegador bloquea las imágenes si se abre `index.html` con doble clic. Hay que servir la carpeta:

    python3 -m http.server 8000

y abrir http://localhost:8000

## Publicarlo con GitHub Pages

Settings > Pages > Deploy from a branch > `main` y `/ (root)` > Save.

## Cambiar contenido

- Video de los televisores: viene de YouTube; cambiar `YT_ID` en `index.html`. Si YouTube no carga, se ve `media/tv.mp4`, hecho con los renders
- Música: viene de SoundCloud; cambiar el número de la pista en el `iframe` con id `sc`
- Ambientes, textos y puntos de avance: lista `S` dentro de `index.html`

La música y el tráiler se reproducen desde los canales oficiales y no están copiados en este repositorio. Necesitan internet.
