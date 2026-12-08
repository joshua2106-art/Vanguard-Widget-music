# Album Art para iCUE – compatible con YouTube Music (PWA en Edge)

Widget de iCUE para la pantalla LCD de teclados Corsair (Windows) que muestra la
**portada de la canción que está sonando**, el título y el artista.
Esta versión arregla el caso en que el widget original no mostraba portada con
**YouTube Music instalado como PWA en Microsoft Edge**.

*English: iCUE keyboard-LCD "Album Art" widget fixed to show the real cover of the
current track (YouTube Music PWA in Edge) instead of relying on an iTunes lookup.*

## Instalación

1. Ve a **Releases** (o descarga `Album_Art-ytmusic.icuewidget` desde este repositorio).
2. Instálalo en iCUE como cualquier otro widget (Windows, teclado con LCD).
3. Reproduce algo y selecciona el widget en la pantalla.

No requiere programas adicionales, scripts ni puertos abiertos.

## Qué se arregló

El widget original solo recibía título y artista desde iCUE y buscaba la portada en la
API pública de iTunes. Dentro de iCUE esa petición fallaba (`NETWORK FAIL`), y aunque
funcionara podía no coincidir con tu música, así que no aparecía imagen.

iCUE sí ofrece la miniatura de la canción (`getThumbnail`), pero con un patrón
asíncrono (id de petición + señal `asyncResponse`) y el widget la llamaba mal.
Ahora:

1. Pide la miniatura a iCUE con `mediaApi.request(provider.getThumbnail)` y acepta
   data URL, base64, ruta `file:` o URL `https:`.
2. Si iCUE no devuelve nada, usa la búsqueda en iTunes como antes.

Los cambios están en [`src/index.html`](src/index.html) y como parche en
[`src/album-art-ytmusic.patch`](src/album-art-ytmusic.patch).

## Privacidad

- Si iCUE no entrega la miniatura, se envía título/artista a la API de iTunes de Apple
  para buscar la portada.
- Se guarda un pequeño caché de URLs de portadas en el `localStorage` del widget.
- La política de contenido (CSP) solo permite conexiones a `itunes.apple.com` e imágenes
  de `*.mzstatic.com`, `data:`, `blob:` y `file:`. No se abre ningún puerto.

## Depuración

En `src/index.html` pon `MEDIA_API_DEBUG = true` para mostrar texto de diagnóstico en el LCD
(`art NATIVE` = la portada vino de iCUE; `thumb ...` = lo que devolvió `getThumbnail`).

## Créditos y licencia

El widget original y los *wrappers* de iCUE son © Corsair y se incluyen solo por
comodidad; las fuentes y los iconos tienen sus propios derechos. Ver
[`THIRD_PARTY.md`](THIRD_PARTY.md). La licencia [MIT](LICENSE) cubre únicamente las
modificaciones de este repositorio.
