# GioTube Fusion

App nueva para Android TV y celulares que junta en una sola aplicación:

- **Videos**: GioTube (YouTube sin anuncios, sin cuenta, con NewPipe).
- **Música**: MusicFlow (biblioteca, reproductor con ecualizador y descargas).

Es un proyecto independiente. **No modifica ni reemplaza** a GioTube ni a MusicFlow:
tiene su propio paquete (`app.giotube.fusion`), su propia versión (1.0.41) y se instala
junto a las otras dos.

Los proyectos originales no se tocaron:

- GioTube: `Documents/TubeLibre-Rediseno/android`
- MusicFlow: `Downloads/Youtube/MusicFlow`

## Instalar

- **En el televisor, con Downloader** (de AFTVnews): abre la pestaña **URL** y escribe **giotubeapp**.
- **Enlace único (siempre baja la última versión):**
  <https://tinyurl.com/giotubeapp>
- **Descarga directa de respaldo:**
  <https://c28309208.github.io/giotube-fusion/GioTube-Fusion.apk>

El enlace corto siempre apunta al APK más reciente. No se generan enlaces nuevos por versión.

El código siempre baja la última versión publicada en GitHub
([c28309208/giotube-fusion](https://github.com/c28309208/giotube-fusion/releases)).
Para sacar una versión nueva, sube una release con el archivo llamado exactamente
`GioTube-Fusion.apk`, reemplaza también el de GitHub Pages y el mismo código sigue sirviendo.

## Cómo se usa

- En **Videos**, el riel de la izquierda tiene la entrada **Música**, que abre la sección de MusicFlow.
- En **Música**, la barra de abajo tiene la pestaña **Videos**, que vuelve a GioTube.
- **Descargar audio**:
  - En el reproductor de video, con el botón **Bajar audio**.
  - En el menú de opciones de cualquier video, con **Descargar audio**. El menú se abre manteniendo presionado OK sobre el video, o con la tecla Menú del control.
  - El audio queda en **Música › Descargar** y luego en la **Biblioteca**.

## Cómo compilar

Haz doble clic en `compilar_apk.bat`. Necesitas Android Studio instalado, porque usa su Java y su SDK.
El APK queda como `GioTube-Fusion.apk` en esta carpeta.

## Estructura

| Módulo   | Qué es |
|----------|--------|
| `:app`   | GioTube: la app que se instala y la sección Videos (código en `app.tubelibre.tv`). |
| `:music` | MusicFlow convertido en librería: la sección Música (código en `com.musicflow.app`). |

Las dos secciones se comunican por estos archivos:

- `music/.../MusicSection.kt`: abrir Música, pedir la descarga de un audio y configurar WorkManager.
- `app/.../Music.kt`: el lado de GioTube. Incluye el respaldo que baja el audio de YouTube con NewPipe.

## Detalles a tener en cuenta

- **La sección Música requiere Android 8 o superior.** En equipos más viejos los videos funcionan
  igual, pero la entrada Música y la opción Descargar audio no aparecen.
- **El audio de YouTube se baja con NewPipe**, el mismo motor con el que GioTube reproduce los
  videos. Así funciona igual en equipos de 64 y de 32 bits y no depende de que yt-dlp descifre
  YouTube con QuickJS (en una tele eso podía tardar minutos y dejar la descarga en «Descargando…»).
  yt-dlp queda como respaldo para YouTube y para las demás páginas.
- **Si una descarga se interrumpe** (el sistema cerró la app, se cortó la red…), al volver a abrir
  Música aparece como error con el botón **Reintentar**, en vez de quedarse «Descargando…» para
  siempre.
- **Las descargas se guardan en el almacenamiento interno de la app** (no en `Android/data`), y la
  biblioteca tiene una copia de seguridad en JSON. Si una tele pierde la base de datos al cerrar la
  app, al volver a abrirla se recuperan las canciones cuyos audios sigan en el disco.
- **El análisis de volumen no corre mientras hay audio sonando**, para no quitarle el decodificador
  al reproductor de video. Al volver a Videos, la música se pausa para no pelear por el audio.
- **El audio que se cortaba a los pocos segundos (1.0.37)**: la app pedía el audio en Opus, que
  YouTube entrega en WebM **sin índice**. Al fabricar el manifiesto para ExoPlayer, ese «índice»
  caía sobre el primer bloque de datos, así que el reproductor creía que la pista terminaba ahí:
  sonaban unos segundos, el video seguía y el audio se quedaba mudo. Ahora se prefiere el AAC
  (mp4a, que sí trae `sidx`) y, si hay que usar un WebM, se entrega como archivo progresivo en vez
  de manifiesto DASH. Lo mismo arregla la imagen congelada de los VP9.
- **El audio que se corta en videos largos (1.0.39)**: al pasar de 10 MB la descarga se pide por
  trozos. Si YouTube cortaba un trozo y no se conocía el tamaño total, la app devolvía "fin de
  datos" en silencio y el audio quedaba mudo a mitad del video. Ahora lanza error para que
  ExoPlayer reintente desde donde quedó (6 reintentos en vez de 3).
- **La licencia vencía antes de tiempo (1.0.39)**: el servidor puede mandar la fecha con
  microsegundos y desfase (`2029-12-03T08:04:14.123456+00:00`), que el formato anterior no podía
  leer; al no entenderla, la app usaba la fecha del token (7 días) y una renta de 3 años se veía
  vencida. Ahora se normaliza la fecha y, además, nunca se guarda una fecha MÁS CORTA que la que
  ya tenía la renta, ni se corta si el servidor contesta "expired" con la renta local vigente.
- **El audio se quedaba mudo con el video andando (1.0.41)**: el aviso de «audio terminó» sólo
  saltaba cuando el decodificador decía haber llegado al final de la pista. Si el audio se cortaba
  en silencio, sin avisar, el video seguía y no había forma de recuperarlo. Ahora el decodificador
  anota la última vez que aceptó un bloque de sonido y un vigilante (cada 5 s) compara: si el video
  lleva 10 s reproduciéndose, la pista de audio está elegida y pasan más de 6 s sin recibir sonido,
  se trata como corte y se reengancha el tramo. Además, después de varios avisos el reintento ya no
  se rinde: espacia los intentos (20 s) y sigue recuperando el audio hasta el final.
- **La biblioteca del MusicFlow original no se pasa sola**, porque es otra app con otros datos.
- **El motor de YouTube es NewPipeExtractor 0.27.1.** La 0.26.5 usaba los clientes ANDROID e IOS,
  y desde noviembre de 2026 YouTube les pide un poToken que ya no se puede generar: contestaba
  «confirma que no eres un bot» y el video no arrancaba. La 0.27.x usa sólo VISIONOS y WEB.
  Si algún día vuelve a fallar así, lo primero es revisar
  <https://github.com/TeamNewPipe/NewPipeExtractor/releases> y subir el número de versión.
- **El APK pesa unos 62 MB**, mucho más que GioTube, porque trae yt-dlp, Python y ffmpeg
  para 64 y 32 bits.
