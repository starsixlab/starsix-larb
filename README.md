# Starsix Larb

Sitio estático (HTML/CSS/JS puro, sin frameworks ni build step) listo para subir a GitHub y desplegar en Vercel.

## Estructura
```
index.html          → página de inicio
about.html           → acerca de
contact.html         → formulario de contacto (aún no conectado a un correo real)
privacy.html         → política de privacidad (plantilla, completar datos reales)
style.css            → estilos
script.js            → menú móvil
articulos/           → los 4 artículos publicados
```

## Cómo subirlo a GitHub (sin usar la terminal)

1. Entrá a github.com con tu cuenta y creá un repositorio nuevo (botón **New**), por ejemplo `starsix-larb`. No marques "Add a README" si vas a subir esta carpeta completa.
2. Dentro del repositorio vacío, hacé clic en **uploading an existing file**.
3. Arrastrá todos los archivos y carpetas de este proyecto (manteniendo la carpeta `articulos/` tal cual) y confirmá el commit.

## Cómo desplegarlo en Vercel

1. Entrá a vercel.com e iniciá sesión con tu cuenta de GitHub.
2. Hacé clic en **Add New → Project**.
3. Elegí el repositorio `starsix-larb` que acabás de subir.
4. Como es un sitio estático, no hace falta configurar ningún "Build Command": dejá todo por defecto y hacé clic en **Deploy**.
5. En un par de minutos Vercel te da una URL pública (algo como `starsix-larb.vercel.app`).

## Antes de pedir Google AdSense

- Completá los datos reales (correo de contacto, etc.) en `privacy.html`.
- Conviene tener el sitio publicado unos días y, si podés, con algo de tráfico real antes de solicitar la revisión de AdSense.
- Ad Manager **no** es el paso indicado para un sitio nuevo: está pensado para editores grandes. Para un sitio como este, el programa correcto es **Google AdSense** (adsense.google.com).
