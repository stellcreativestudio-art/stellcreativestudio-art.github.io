# Stell Creative Studio — Sitio Web con Carrito e IA

## Contenido del paquete

- `STELL.html`: Página principal con el catálogo, el carrito de pedidos y el asistente virtual con IA.
- `assets/css/stell.css`: Estilos del sitio, carrito lateral y ventana del chatbot.
- `assets/js/stell.js`: Lógica del catálogo, demos, carrito de pedidos y conexión con el backend.
- `apps_script_SOLO_EN_GOOGLE/Codigo.gs`: Código del servidor para Google Apps Script (envío de correos desde `stellcreativestudio@gmail.com` con copia oculta a `Krystellcabalceta@gmail.com` y conexión segura a la IA).

> **Importante de seguridad:** Cuando subas la página a Cloudflare Pages, Netlify o GitHub Pages, sube únicamente `STELL.html` (puedes renombrarlo a `index.html`) y la carpeta `assets/`. **NO subas** la carpeta `apps_script_SOLO_EN_GOOGLE/` al hosting público para mantener privada tu API Key.

## Pasos para activarlo (3 minutos)

1. Inicia sesión en [script.google.com](https://script.google.com) con la cuenta **`stellcreativestudio@gmail.com`**.
2. Haz clic en **Nuevo proyecto**, borra el contenido inicial y pega todo el código de `apps_script_SOLO_EN_GOOGLE/Codigo.gs`.
3. Guarda el proyecto y haz clic en **Implementar > Nueva implementación > Aplicación web**:
   - **Ejecutar como:** Yo (`stellcreativestudio@gmail.com`)
   - **Quién tiene acceso:** Cualquier usuario
4. Autoriza los permisos cuando Google lo solicite y copia la **URL de la aplicación web** (termina en `/exec`).
5. Abre `assets/js/stell.js`, busca la línea:
   ```javascript
   const STELL_APPS_SCRIPT_URL='';
   ```
   y pega tu URL entre las comillas.
6. Guarda los cambios y abre `STELL.html` o súbelo a tu hosting gratuito (Cloudflare Pages, Netlify o GitHub Pages).

## Estado de conexión

- `STELL_APPS_SCRIPT_URL` ya está configurada en `assets/js/stell.js` con tu implementación `/exec`.
- Recuerda que en Google Apps Script el acceso debe estar configurado como **Cualquier usuario** y ejecutado como **`stellcreativestudio@gmail.com`**.
