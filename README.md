# ÓRBITA

Tienda web de ÓRBITA: mini CD llavero y cuadros de pared con NFC, hechos en Honduras.
HTML, CSS y JavaScript puro, sin dependencias.

## Estructura

```
index.html      → Estructura: portada, cómo funciona, qué incluye, catálogo y contacto
css/styles.css  → Estilos con la paleta oficial (negro tinta, crema cálido, dorado)
js/script.js    → Carrusel, datos de contacto, catálogo, filtros, búsqueda y carrito
img/            → Fotos de producto e imágenes ilustrativas
fonts/          → Fraunces, Work Sans e IBM Plex Mono con sus licencias SIL OFL
```

## Cómo verla

Abre `index.html` en el navegador (doble clic).

## Personalizar

Para cambiar la portada, edita los bloques `.hero__slide` de `index.html`.
La primera foto usa `src` y las demás usan `data-src` para descargarse cuando se muestran.
Actualiza también la etiqueta `data-label`, el texto alternativo y las dimensiones.
El carrusel se pausa al elegir una foto y respeta las preferencias de movimiento reducido y ahorro de datos.

Los cuadros `cuadro-horizontes.webp` y `cuadro-caminos.webp` son imágenes ilustrativas generadas a partir de la colección de referencia.

- **Contacto:** objeto `CONTACT` al inicio de `js/script.js` (WhatsApp, Instagram, TikTok, correo).
  Se actualiza en toda la página y en los pedidos.
- **Productos y precios:** lista `PRODUCTS` en `js/script.js`.
- **Colores:** variables en `:root` de `css/styles.css` (modo claro y oscuro).

## Pedidos

El carrito arma un mensaje con los productos y el subtotal y lo abre en WhatsApp
al número configurado en `CONTACT.whatsapp`.
