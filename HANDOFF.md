# SAM Speed Dial — nota de traspaso

Esta carpeta es una copia completa y al día del código del speed dial que está publicado en
<https://sam-speed-dial-6wishq.freebuff.site>.

## Qué contiene

| Archivo | Para qué sirve |
| --- | --- |
| `worker.js` | El servidor: guarda tarjetas, grupos, fotos y sirve la página. |
| `public/index.html` | La página: rejilla, ventanas de alta/edición, menú y ayudas. |
| `public/app.js` | Todo lo que pasa en el navegador: pintar tarjetas, carrusel, buscador, filtro, importación. |
| `public/styles.css` | Los colores, tamaños y el aspecto, incluido el móvil. |
| `public/fondo-v1.svg` | El fondo animado. |
| `test/local.mjs` | Las pruebas automáticas del servidor. |
| `manifest.json` | La receta de publicación del sitio. |
| `README.md` | La descripción larga del proyecto, función por función. |

## Lo último que se hizo (todo está ya en el sitio publicado)

- Tarjetas con imagen, grupos que se pueden abrir, arrastrar y anidar, y tamaños 1×1 a 6×6.
- Carrusel 3D en el móvil, como vista aparte.
- Buscador con dos posiciones en el interruptor diminuto de la barra: **Tarjetas** (filtra al
  escribir) e **Internet** (no filtra y la lupa busca lo escrito en Google).
- Botones Aa (traductor) y CC (transcripción), y la ventana «Cómo funciona».
- Alrededor de 54 tarjetas de prueba y las 48 pruebas automáticas del servidor en verde.

## Probar sin publicar

```bash
npm test
```

Son 48 comprobaciones del servidor contra una base de datos de mentira, en memoria.
Necesita Node 22 o más nuevo (aquí se usa `node --experimental-sqlite`).

## Cuando quieras publicar un cambio

El código no se publica solo: hay que volver a desplegar para verlo en línea. Los datos
(tarjetas, grupos y fotos que ya hay guardados) viven en el sitio, no en estos archivos, así que
el despliegue tiene que hacerse sobre **el mismo sitio** para no perderlos:

- Sitio (producción): `https://sam-speed-dial-6wishq.freebuff.site`
- Identificador del sitio: `3f2b8e14-9c47-4d55-a1e8-6c0d5b7a92f3`
- Producción: `fe455283-f592-41b1-a598-1671eaf8627d` · Vista previa: `0496d51a-299e-4174-a77d-abda47582ac1`
- El despliegue se hace con `manifest.json` y un identificador de operación nuevo cada vez.

## Avisos

- El sitio **no tiene inicio de sesión**: cualquiera con el enlace puede ver, agregar y borrar
  accesos. No lo uses con datos personales.
- Las imágenes que se suben pueden pesar hasta 2 MB y solo se aceptan PNG, JPG, WEBP o GIF.
- Versión del código: la publicada el 30 de noviembre de 2026.
