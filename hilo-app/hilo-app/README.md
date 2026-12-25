# Hilo — Tu armario, bien combinado

App minimalista de ropa **100 % local, sin IA y coste 0 €**. Funciona incluso sin conexión.

## Contenido de esta carpeta
- `index.html` — Aplicación completa (con soporte de **tiempo real gratis via Open-Meteo**).
- `manifest.json` — Configuración PWA para instalar en iPhone y Android.
- `sw.js` — Service Worker para uso sin conexión.
- `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` — Iconos de la app.

## Cómo instalarla en tu móvil (gratis)

Los navegadores móviles requieren servir la carpeta por HTTPS para permitir instalarla como app:

1. **Opción más rápida (Netlify Drop):** arrastra la carpeta `hilo-app` en [app.netlify.com/drop](https://app.netlify.com/drop) y te da una URL `https://...` al instante.
2. **Opción permanente (GitHub Pages):** sube estos archivos a un repositorio de GitHub y activa *Settings → Pages*.

Después abre esa URL en tu móvil:
- **iPhone (Safari):** pulsa el botón **Compartir** → **Añadir a pantalla de inicio**.
- **Android (Chrome):** pulsa el menú `⋮` → **Instalar aplicación** (o *Añadir a pantalla de inicio*).

Tu ropa, fotos y carpetas se guardan en **IndexedDB** dentro de tu propio teléfono (sin servidores ni nube). Usa **Ajustes → Exportar JSON** de vez en cuando si quieres copia de seguridad.
