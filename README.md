# Atril

App web para aprender piano acústico. Escucha el piano por el micrófono de la tablet y la partitura avanza cuando tocas la nota correcta.

## Qué incluye (fase 1)

- Detección guiada por la partitura: como la app sabe qué nota toca, busca sus armónicos en el sonido. Funciona con poco volumen y con ruido de fondo. Además hay un detector general (método McLeod) para avisarte cuando tocas otra nota.
- El umbral de volumen se ajusta solo al ruido de la habitación.
- Cascada de notas, como en Artie: las barras caen hacia el teclado y su largo indica cuánto mantener la tecla. Al llegar a la línea roja se espera a que toques. Incluye control de velocidad (50/75/100 %) y metrónomo opcional.
- Partitura en clave de sol y de fa como vista alternativa, con nombres de nota (Do, Re, Mi…) y digitación.
- Teclado en pantalla que ilumina la tecla que toca. Al pulsarlo suena y cuenta como si tocaras.
- 11 lecciones, desde el Do central hasta la *Oda a la alegría* con las dos manos, *Au clair de la lune* y *Jingle Bells*.
- Selector de mano: practica solo la derecha, solo la izquierda o las dos. La mano que no practicas se ve atenuada y no hace falta tocarla.
- Botón «Escuchar» para oír cómo suena cada pieza.
- Importación de partituras MusicXML (.mxl, .musicxml o .xml), como las que se descargan de MuseScore.
- Estrellas y progreso guardados en el propio dispositivo.

## Publicarla con GitHub Pages

1. En github.com, crea un repositorio **público** llamado `atril` (New repository).
2. Dentro del repositorio: **Add file → Upload files**. Sube `index.html` (y este README si quieres). Pulsa **Commit changes**.
3. Ve a **Settings → Pages**. En *Source* elige **Deploy from a branch**, rama **main**, carpeta **/ (root)**, y pulsa **Save**.
4. Al cabo de uno o dos minutos la app estará en `https://TU-USUARIO.github.io/atril/`.

## En la tablet

1. Abre esa dirección en Safari (iPad) o Chrome (Android).
2. Pulsa **Activar micrófono** y acepta el permiso.
3. Para que se abra como una app: **Compartir → Añadir a pantalla de inicio**.
4. Pon la tablet en el atril, a unos 30–60 cm de las cuerdas o de la caja. Si no reconoce las notas, sube la **Sensibilidad**. Si detecta notas que no has tocado, bájala.

## Límites de esta fase

- Si de fondo suena música con notas de piano (radio, tele, altavoz), la app no puede distinguir si una nota viene de tu piano o del altavoz. Las voces y los ruidos normales sí los tolera.

- Reconoce **una nota cada vez**. En los acordes basta con tocar una de sus notas. La detección real de acordes es la fase 2.
- La cascada espera a que aciertes, pero aún no puntúa el ritmo ni cuánto mantienes la nota.
- «Octava flexible» acepta la nota correcta en otra octava. Está activada porque los micrófonos a veces confunden octavas. Desactívala cuando quieras ser estricto.
