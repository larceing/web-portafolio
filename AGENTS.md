# AGENTS.md (larceing/web-portafolio)

La web pública de Arce Data Lab, en español, inglés y chino. HTML, CSS y JavaScript generados por `construir.js`, servidos por nginx.

Antes de tocar nada, lee el `README.md` y, en `larceing/servidor` (solo lectura), `docs/README.md` y `docs/NUEVA_APP.md`.

- **El diseño es público y propio: no sigue el del framework.** Solo cambia si lo pide el responsable.
- El HTML no se edita a mano: se cambia `construir.js`, `contenido.en.js`, `contenido.zh.js` o `novedades.js` y se ejecuta
  `node construir.js`. GitHub avisa si falta subir lo generado.
- Todas las direcciones son relativas, porque la web vive en `arcedatalab.com` y también en `/web/`.
- Se enchufa al servidor solo con `servidor.json`. Nada del servidor aquí.
- Las cabeceras de seguridad están en `cabeceras.conf`. Cada `location` con su `add_header` tiene que incluirlo.
- Las novedades se piden a n8n. Si no contesta, se ve la copia de `novedades.js`.
- Ningún dato, cifra ni captura de clientes. Ningún secreto en el repo ni en un chat.
- DEV antes que PRO; a PRO solo cuando lo diga el responsable.

## Excepciones al estándar

- No tiene panel, entrada, base de datos ni API: es una web estática. Por eso no lleva el menú, el botón «Aplicaciones» ni el modo oscuro.
