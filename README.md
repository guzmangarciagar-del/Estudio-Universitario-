# MAREA — Web de proyecto europeo

Plantilla de una sola página (`index.html`, sin dependencias de build) pensada para un proyecto financiado por la Unión Europea (estilo Horizonte Europa). Todo el contenido es ficticio: nombre del proyecto, socios, importes, número de convenio, etc. Sustitúyelo por los datos reales de tu proyecto antes de publicarlo.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub y sube `index.html` (y este `README.md` si quieres).
2. En el repositorio: **Settings → Pages**.
3. En "Build and deployment", selecciona **Deploy from a branch**.
4. Elige la rama `main` y la carpeta `/ (root)` → **Save**.
5. Espera 1–2 minutos. La web quedará publicada en:
   `https://TU-USUARIO.github.io/TU-REPOSITORIO/`

## Personalizar

Todo está en un único archivo `index.html`:
- **Tokens de diseño** (colores, tipografías): arriba del todo del `<style>`, en `:root`.
- **Textos**: busca las secciones `<section id="...">` (misión, paquetes, consorcio, impacto, noticias, financiación, contacto).
- **Socios y mapa de nodos**: en `#inicio` (hero) y `#consorcio` — cambia coordenadas, banderas y nombres.
- **Logotipo / emblema UE**: son SVG inline, fáciles de recolorear o sustituir.

No usa frameworks ni build steps: puedes editarlo directamente y refrescar el navegador.

