# Seguridad del sitio Structiar

Sitio estático: sin inicio de sesión, sin base de datos y sin servidor propio. Los pagos y la agenda los procesan Stripe, PayPal y Calendly en sus propias páginas.

- **Precios**: se fijan en Stripe y en PayPal, nunca en esta página. Nunca vuelvas a poner un botón de PayPal con el monto escrito en el código.
- **Claves**: no hay claves secretas en el sitio ni en su historial. Las claves secretas de Stripe o PayPal (las que empiezan por `sk_` o los "secret") nunca van en este repositorio.
- **Política de seguridad** (`index.html` y `_headers`): solo se cargan recursos propios y de Calendly; los scripts van en `main.js`, nunca en línea. Si agregas otro servicio, súmalo a la política en los dos lugares.
- **Cabeceras**: `_headers` funciona en Netlify y Cloudflare Pages. En GitHub Pages no se aplican: activa "Enforce HTTPS" y considera poner Cloudflare delante.
- **Publicación**: sube solo `index.html`, `styles.css`, `main.js`, `_headers` y `assets/`. Nunca la carpeta `.git` ni archivos `.env`.
