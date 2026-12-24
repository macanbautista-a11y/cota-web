# Página web de Cota

- `sitio/`: la página. Todo lo que está acá se publica.
- `sitio/index.html`: textos y diseño.
- `sitio/img/`: imágenes, siempre en calidad original (no comprimir ni achicar).
- `.github/workflows/publicar.yml`: publica la página en GitHub Pages.
- `wrangler.jsonc`: configuración lista por si se pasa a Cloudflare.

Cada cambio guardado en la rama `main` se publica solo.
No borrar la etiqueta `google-site-verification` de `index.html` ni el archivo `sitio/google145772753d67a90a.html`: son de Google Search Console.

Contadores de visitas (los dos sin cookies):
- Contador simple: el número se ve en https://hits.sh/macanbautista-a11y.github.io/cota-web/
- GoatCounter: código de sitio `cota`. Empieza a contar cuando se abre la cuenta con ese código.
