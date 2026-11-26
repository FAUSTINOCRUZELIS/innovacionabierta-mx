# Innovación Abierta MX — sitio publicado

**URL:** https://faustinocruzelis.github.io/innovacionabierta-mx/
**Repositorio:** https://github.com/FAUSTINOCRUZELIS/innovacionabierta-mx (público)
**Rama publicada:** `main`, carpeta raíz (`/`). GitHub Pages reconstruye solo en 1–2 minutos tras cada push.

## Qué editar

- **Enlaces de WhatsApp y de la wiki:** bloque `CONFIG` al final de `index.html`. Un solo lugar; el resto de los botones se llenan desde ahí.
- **Textos, precios, estatus:** directamente en el HTML de cada sección (`#cosechadora`, ficha técnica, proyectos).
- **Imágenes:** reemplaza el archivo en `assets/img/` conservando el nombre; así no hay que tocar el HTML.
- **Vista previa en WhatsApp:** `og:image` ya apunta a la URL absoluta publicada (`https://faustinocruzelis.github.io/innovacionabierta-mx/assets/img/og.jpg`). Si algún día cambia el dominio, actualiza `og:image`, `og:url` y `canonical`.

## Cómo actualizar el sitio

```bash
cd innovacionabierta-mx-landing
# edita index.html o assets/
git add -A && git commit -m "actualiza landing" && git push
```

## Otros destinos

- **Netlify Drop:** arrastra esta carpeta a https://app.netlify.com/drop (sin cuenta de GitHub).
- **Dominio propio:** en el repo, Settings → Pages → Custom domain. Después actualiza `og:image`, `og:url` y `canonical`.

## En la wiki

En Notion (la página que publica Super) conviene poner arriba un enlace "Visita nuestro sitio" hacia la landing. La landing ya manda a la wiki de super.site.
