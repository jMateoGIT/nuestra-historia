# Nuestra historia · el juego 💕

Regalo de cumpleaños para Andrea: una web-juego (estética *scrapbook*) que recorre nuestra historia,
desde los celestinos hasta el 2 de diciembre de 2026, y termina con un vale rasca-y-gana.

Todo está en **un único `index.html`** (HTML + CSS + JavaScript sin dependencias; solo carga las
fuentes *Caveat* y *Nunito* de Google Fonts). Funciona en el móvil y en el ordenador.

## Cómo abrirlo

- **En local:** doble clic en `index.html` (se abre en el navegador).
- **Publicarlo con GitHub Pages:** en el repositorio → *Settings* → *Pages* → *Build and deployment*
  → *Source: Deploy from a branch* → rama `main`, carpeta `/ (root)` → *Save*.
  En 1-2 minutos estará en `https://<tu-usuario>.github.io/<nombre-del-repo>/`.
- Alternativa rápida: arrastra la carpeta a <https://app.netlify.com/drop>.

## Controles y ayudas

- **☰ (o tecla `M`)**: menú con todas las escenas para saltar a cualquiera. Al saltar, la barra de
  enamoramiento se ajusta al valor de referencia de esa escena.
- **🔊**: silencio. Todo el sonido se genera con Web Audio (no hay archivos de audio).
- El progreso se guarda solo (localStorage). Al volver a abrir, la portada ofrece *Continuar*.
- Si falla 3 veces seguidas un minijuego de acción (Odi, la carretera o el kayak) aparece **Modo fácil 💕**.

## Imágenes opcionales (`assets/`)

El juego no necesita ninguna imagen: si no existen, dibuja sustitutos. Si quieres usar fotos reales:

| Archivo | Dónde sale |
|---|---|
| `assets/outfit-real.jpg`, `assets/outfit-2.jpg`, `assets/outfit-3.jpg` | Escena «¿Qué me pongo?». Solo se usan si existen **las tres** (si no, se verían distintas y sería trampa). `outfit-real` es el correcto. |
| `assets/celestinos/ella-guapa.jpg`, `ella-normal.jpg`, `ella-fea.jpg` | Fotos de Andrea que Jorge le enseña a Jesús. |
| `assets/celestinos/el-guapa.jpg`, `el-normal.jpg`, `el-fea.jpg` | Fotos de Jesús que Cristina le enseña a Andrea. |

Formato vertical (3:4) recomendado. ⚠️ Si el repositorio es público, las fotos también lo serán.

## Cambiar textos, respuestas y dificultad

Abre `index.html` y busca `const CONFIG = {` (está al principio del `<script>`). Ahí están:

- `ella`, `mote`, `titulo`, `textoPortada`, `mensajeFinal`.
- `personajes`: rasgos de cada uno (color de pelo, piel, ojos, peinado, barba, gafas…). Los cambios se
  propagan a todas las escenas.
- `colorOdi`, `colorLeo`: color de los perros.
- `conversacion`: todas las preguntas de la noche del 4 de octubre (`correctas` son los índices de las
  opciones buenas, empezando en 0) y `umbralConversacion` (50).
- `chat`: los mensajes del Instagram. `mensajeElla`: el mensaje de la escena «¡Ella escribe!».
- `cita1`, `cita2`, `cine`, `cenaCasa`: preguntas de los sitios (la correcta es `correcta`).
- `odi`, `carretera`, `kayak` (+ sus versiones `…Facil`): duración, velocidad, objetivo de puntos, etc.
- `cumpleEl`: el día y el mes de su cumpleaños (26 de abril).
- `series`: las carátulas parodia del sofá y lo que vota Jesús (`el: true` = ❤️).
- `vale`: el texto del vale final.

Al final de `CONFIG` está `ESCENAS_META`: el orden de las escenas, su fecha y el valor de referencia de
la barra (`ref`).
