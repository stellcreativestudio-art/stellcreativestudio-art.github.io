# Stell Creative Studio

## Archivos del sitio

- STELL.html: página principal HTML5.
- assets/css/stell.css: estilos, animaciones y adaptación responsive.
- assets/js/stell.js: navegación, paneles, demos y formulario de cotización.

Extrae el paquete completo y abre STELL.html en el navegador; mantén la carpeta assets junto al HTML.

## Navegación

La portada permanece como página base. Los enlaces de navegación muestran las secciones como paneles superpuestos con fondo desenfocado, transición de entrada, botón Volver, cierre con clic fuera y Escape. El panel contiene una sola sección y permite desplazarse por su contenido.

## Cotizaciones y correo

Sin proveedor configurado, el formulario crea un borrador mailto a kendallsanchez76@gmail.com; el visitante confirma el envío desde su correo.

Cuando exista un backend o función serverless, define STELL_QUOTE_ENDPOINT en assets/js/stell.js con una ruta HTTPS. El navegador envía POST JSON con name, email, phone, service, language, music, method, budget y details. El endpoint responde 2xx con JSON {"ok":true} para confirmar. El servidor debe validar los datos, limitar envíos, guardar credenciales fuera del frontend y fijar del lado servidor el destinatario kendallsanchez76@gmail.com.
