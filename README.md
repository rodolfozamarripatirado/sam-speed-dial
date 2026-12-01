# SAM Speed Dial — primera rebanada

PoC del Speed Dial de SAM según `SAM-SD-001`. Implementa la rebanada mínima acordada y, encima, alta en modal con imagen, grupos, foto editable e importación del export de Opera.

- Sitio publicado: <https://sam-speed-dial-6wishq.freebuff.site>
- Repositorio: <https://github.com/rodolfozamarripatirado/sam-speed-dial>

> El sitio no tiene inicio de sesión: cualquiera con el enlace puede ver, agregar, editar y borrar accesos. No lo uses con datos personales hasta añadir autenticación.

## Qué incluye

- **Tarjeta `+`** en la rejilla que abre un modal para dar de alta un acceso.
- **La tarjeta es solo la imagen.** El título y el dominio no se pintan encima: aparecen en el tooltip al pasar el cursor (`title` + `aria-label`).
- **Foto editable por tarjeta.** Cada tarjeta tiene dos acciones al pasar el cursor: `✎` abre el mismo modal en modo edición (título, URL, grupo y foto) y `×` borra. Si no hay foto se muestra un monograma.
- La foto cubre el **100% de la tarjeta** con `object-fit: cover`: se recorta al tamaño de la tarjeta sin deformarse ni dejar márgenes.
- **Importación del export de Opera.** El botón «Importar bookmarks» lee el archivo `bookmarks_*.html` en el navegador, toma solo la carpeta `Speed Dials`, convierte cada subcarpeta en un grupo y usa el ícono incrustado en el export para generar la portada de cada tarjeta. Los accesos sin ícono reciben una portada generada con el dominio. Lo que ya existe no se duplica (se compara por URL), así que se puede relanzar para continuar o completar una importación.
- Los archivos del export **no se suben**: solo se envía cada acceso y su portada. El archivo original no se modifica.
- **Grupos.** Cada grupo ocupa una sola tarjeta 1×1 con una mezcla de las fotos de adentro, su nombre y el número de accesos. Al pulsarla se abre un modal con todas sus tarjetas, igual en el móvil y en la pantalla grande. Un grupo nuevo se crea escribiendo su nombre y los existentes se reutilizan sin duplicarse (sin distinguir mayúsculas). Cada tarjeta se cambia de grupo desde `✎` (el selector «Grupo»).
- **Agrupar tarjetas.** El botón «Agrupar tarjetas» activa el modo de selección: se pulsan las tarjetas que se quieren juntar y «Crear tarjeta con N» pide un nombre; esas tarjetas pasan a un grupo nuevo, que aparece como una tarjeta más. Las tarjetas de dentro se siguen abriendo y editando una por una desde el modal.
- **Tamaño por tarjeta.** En `✎` se elige el ancho (1 a 6 columnas) y el alto (1 a 6 filas), así que hay desde 1×1 hasta 6×6. El tamaño se guarda y la cuadrícula se reacomoda sola. Los tamaños son solo para pantalla grande: en el móvil todo se ve 1×1 con 3 columnas, para que quepan muchas tarjetas de un vistazo.
- **Arrastrar tarjetas.** Se arrastra una tarjeta y se suelta en el borde izquierdo o derecho de otra para colocarla justo antes o después, y sobre una tarjeta de grupo para meterla dentro. En el móvil el arrastre empieza con una pulsación mantenida, para no estorbar al desplazamiento.
- **Agrupar arrastrando.** Al soltar una tarjeta **encima** de otra (en el centro) se pide el nombre y se crea un grupo con las dos.
- **Posición por tarjeta.** En `✎`, «← Mover antes» y «Mover después →» siguen disponibles como alternativa al arrastre, sin cerrar el modal.
- **Orden de los grupos.** Se arrastra la propia tarjeta del grupo para colocarla antes o después de otro; el orden queda guardado en el servidor.
- **Fondo animado.** Un SVG pequeño (`public/fondo-v1.svg`) con auras que se desplazan y estrellas que titilan. El servidor lo entrega con caché de un año, así que el navegador lo descarga la primera vez y después usa su copia local, sin volver a bajarlo. Con «reducir movimiento» activado en el sistema no se muestra.
- Validación de esquema `http://` / `https://`, longitud de campos, URLs sin credenciales y títulos sin caracteres de control.
- Las imágenes se validan por **contenido** (firma del archivo), no por extensión ni por el tipo declarado: PNG, JPG, WEBP o GIF hasta 2 MB. SVG y cualquier otro formato se rechazan.
- Si una imagen pesa más de 400 KB o supera 1200 px de lado, el navegador la reduce antes de subirla.
- SQL parametrizado en todas las consultas. Los títulos se pintan con `textContent`, nunca con `innerHTML`.
- Base de datos y bucket son bindings del Worker: no hay cadena de conexión ni secreto alguno en el navegador.
- Posición calculada dentro del propio `INSERT`, para que dos altas simultáneas no se sobrescriban.
- Al reemplazar o quitar una foto se borra la anterior del bucket; al borrar la tarjeta, también.
- Caída de base de datos → `503` con mensaje genérico, sin detalles internos.
- Base de datos y despliegue dedicados, separados de SAM OMS/RAG.

## Estructura

```
worker.js          API + esquema/migración (D1) y almacenamiento de imágenes (R2)
public/index.html  página, modal y botón de importación
public/app.js      render, edición, generación de portadas y parser del export
public/styles.css  estilos
public/fondo-v1.svg fondo animado que el navegador descarga una vez
manifest.json      manifiesto de despliegue del Worker con assets estáticos
test/local.mjs     arnés que ejecuta el Worker contra SQLite en memoria + R2 simulado
```

## Correr las pruebas

```bash
npm test
```

31 comprobaciones con un shim mínimo de D1 y R2 sobre `node:sqlite`. Cubre: siembra inicial, alta válida, rechazo de `javascript:` / `data:` / `file:`, títulos vacíos, credenciales en la URL, cuerpo no-JSON, alta multipart con grupo e imagen, reutilización de grupos sin duplicar, reordenar grupos arriba/abajo con el orden restaurado y validación de la dirección, rechazo de SVG y de archivos que mienten sobre su tipo, límite de 2 MB, imagen inexistente, borrado de la imagen junto con la tarjeta, `PATCH` que cambia título/URL/grupo y reemplaza la foto borrando la anterior, `PATCH` con `removeImage`, validación y `404` en `PATCH`, altas concurrentes con posiciones únicas, borrado persistente, reinicio sin duplicar datos, migración de una base con el esquema anterior, `503` genérico ante caída de la base, agrupar tarjetas (contenido, grupo heredado, validaciones de cantidad/existencia/anidado), mover una tarjeta dentro de su rejilla y validar la dirección, guardar y validar el tamaño, sacar una tarjeta de la agrupación al cambiarle el grupo, deshacer la agrupación sin borrar las tarjetas y crear un grupo con las tarjetas elegidas (contenido y validaciones).

## API

| Método | Ruta | Respuesta |
| --- | --- | --- |
| `GET` | `/api/entries` | `200 { entries: [...], groups: [...] }` |
| `POST` | `/api/entries` | `201 { entry, groups }`; `400` datos inválidos, `413` imagen demasiado grande, `415` formato no permitido |
| `PATCH` | `/api/entries/:id` | `200 { entry, groups }`; `404` si no existe |
| `DELETE` | `/api/entries/:id` | `204`, `404` si ya no existe. Si era una agrupación, su contenido vuelve al grupo. |
| `PATCH` | `/api/entries/:id/move` | `{ direction: "up" \| "down" }` → `200 { entries }`; `400` dirección inválida, `404` si no existe |
| `PATCH` | `/api/entries/:id/place` | `{ beforeId?, groupId?, parentId? }` → `200 { entries }`; coloca la tarjeta antes de otra o al final, y la muda de grupo o de tarjeta agrupada |
| `PATCH` | `/api/groups/:id/place` | `{ beforeId? }` → `200 { groups }`; coloca el grupo antes de otro o al final |
| `POST` | `/api/groups` | `{ name, entryIds: [...] }` → `201 { group, entries, groups }`; `400` nombre/ids inválidos, `404` si falta alguna tarjeta |
| `POST` | `/api/folders` | `{ name, entryIds: [...] }` → `201 { folder, entries, groups }`; `400` nombre/ids inválidos o anidado, `404` si falta alguna tarjeta |
| `PATCH` | `/api/folders/:id` | `{ name, groupName, size }` → `200 { folder, entries, groups }`; `404` si no existe |
| `PATCH` | `/api/groups/:id` | `{ direction: "up" \| "down" }` → `200 { groups }`; `400` dirección inválida, `404` si no existe |
| `GET` | `/api/images/:key` | imagen con `cache-control` largo y `content-type` verificado |
| `GET` | `/api/fetch-image?url=` | descarga la imagen original de un enlace público (así el GIF llega animado); `400` enlace no permitido, `413` más de 2 MB, `415` si no es PNG/JPG/WEBP/GIF |
| `POST` | `/api/translate` | `{ q, from, to }` → `200 { text, from, to }`; usa un traductor público y no depende de la base de datos |
| `POST` | `/api/transcript` | `{ url }` → `200 { platform, text, truncated }` con los subtítulos del video; `400` enlace no soportado, `422` cuando el video no tiene subtítulos legibles (TikTok sin subtítulos, Instagram y Facebook) |

Alta y edición aceptan JSON (`{ title, url, groupName, size?, removeImage? }`) o `multipart/form-data` con `title`, `url`, `groupName`, `size`, `image` y `removeImage=1`. El tamaño va como `columnas x filas` de 1 a 6 (`2x3`, `6x1`…); se siguen aceptando `normal`, `wide`, `big` y 1–3 por compatibilidad.

Cada entrada: `{ id, title, url, position, createdAt, groupId, imageUrl, parentId, isFolder, span, cols, rows }`. `parentId` apunta a la tarjeta agrupada que la contiene; `cols` y `rows` van de 1 a 6 y `span` se mantiene al día (1, 2 o 3) por compatibilidad.

## Estado frente a los criterios de aceptación de SAM-SD-001

| Criterio | Estado |
| --- | --- |
| Entradas semilla renderizan y abren | Cumplido con la importación del export real (parcial: depende de completar la importación). |
| Alta en un dispositivo aparece en otro tras recargar | Cumplido: persistencia en base de datos del servidor. |
| Borrado persiste tras recargar y reiniciar | Cumplido. |
| Altas concurrentes no se sobrescriben | Cumplido y cubierto en `npm test`. |
| Esquemas de URL inseguros rechazados | Cumplido y cubierto en `npm test`. |
| Sin secreto de base de datos en el navegador ni en logs | Cumplido: bindings del Worker, sin cadena de conexión. |
| Caída de base → respuesta genérica de no disponible | Cumplido (`503`). |
| Aislamiento respecto a SAM OMS/RAG | Cumplido: base y bucket propios. |
| Ningún servicio de pago | Cumplido (D1 y R2 dentro del plan gratuito del hosting). |
| Acceso solo por Tailscale, acceso público bloqueado | **No cumplido.** El despliegue es público (Cloudflare). |
| PostgreSQL externo gratuito con rol dedicado | **No cumplido.** Se usa Cloudflare D1 (SQLite) porque el destino de publicación no ejecuta un servidor Node/Python. |
| Revisión independiente de la evidencia | **Pendiente.** Esta implementación no se aprueba a sí misma. |

Las dos filas de infraestructura son desviaciones conscientes respecto a la spec, no olvidos. Si Tailscale y Postgres son obligatorios para la aceptación, hay que mover la misma API a ese entorno antes de aprobar.

## Fuera de alcance (diferido según la spec)

Catálogo de propósito por sitio con evidencia, tooltip de tres segundos con ficha del sitio, animación de píxeles, borrar o renombrar grupos y soporte de export de otros navegadores (solo se lee el formato de Opera/Chrome con carpeta `Speed Dials`). La agrupación, la foto editable, la importación y el reordenado de grupos se añadieron después de la revisión de la rebanada de una hora, así que quedan fuera de ese alcance acordado y de su aceptación.
