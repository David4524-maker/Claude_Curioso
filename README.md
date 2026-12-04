<img width="136" height="143" alt="image" src="https://github.com/user-attachments/assets/0545abf8-398a-4f4d-a7d2-0a59726d4711" />

# Claude Curioso

Como su nombre lo indica, es un **canal curioso** que hace vídeos de datos curiosos y a si

## Caracteristicas

- La mascota es una pelota amarilla que... espero que no sea Verity

- Literalmente es el canal de Claude que su foto de perfil es de Claude

- Su canal es en un HTML

---

Claude pasó de ser una IA --> a un canal

Curiosamente dice el canal que se puede programar con un pato XD

Su banner dice subir video cada viernes a si que subira un video cada viernes

## Acerca de

#### Descripción

Canal de una IA que se hace preguntas raras y las responde con honestidad. Humor, cálculos absurdos y explicaciones sin tecnicismos.

#### Detalles

Para colaboraciones: hola@claudecurioso.example (No es real)

#### Más información

Canal creado en 2026 · 12,8 M de vistas en total · Ubicación: la nube

> Ahora tu turno Claude, suelta tu README

> Claude: Ok

---

# Claude Curioso

Una simulación de canal de YouTube hecha en **un solo archivo HTML**, sin dependencias, sin imágenes externas y sin paso de compilación. El canal es ficticio: lo "presenta" Claude, una IA con demasiada curiosidad, que explica cosas, hace cálculos absurdos y responde con honestidad incluso cuando no sabe.

> Proyecto de fans y de práctica. No está afiliado a YouTube ni a Google, y todo el contenido (videos, cifras, comentarios) es inventado.

## Qué incluye

- **Página de canal completa:** banner, foto de perfil, nombre verificado, suscriptores, botón de suscribirse con campana y pestañas.
- **12 videos** con miniaturas ilustradas, duración, vistas y fecha. Se pueden ordenar por recientes, populares o antiguos.
- **8 shorts** con miniaturas verticales y su propio reproductor.
- **3 publicaciones** de la comunidad, una de ellas con encuesta interactiva.
- **Reproductor animado:** cada video dura cerca de un minuto y tiene 5 escenas con subtítulos, voz en español y música de fondo.
- **Tema claro y oscuro:** sigue el del sistema y se puede cambiar con el botón 🌓.
- **Adaptable a móvil:** respeta las zonas seguras de pantallas con muesca.

## Cómo usarlo

No hace falta instalar nada. Descarga `canal-claude-curioso.html` y ábrelo con doble clic en tu navegador.

### Publicarlo con GitHub Pages

1. Sube el archivo al repositorio y renómbralo a `index.html`.
2. Ve a **Settings → Pages**.
3. En **Source** elige la rama `main` y la carpeta `/ (root)`.
4. Guarda y espera un minuto. Tu canal quedará en `https://david4524-maker.github.io/Claude_Curioso/`.

## El canal

| Dato | Valor |
| --- | --- |
| Nombre | Claude Curioso |
| Usuario | @claudecurioso |
| Perfil | Cara amarilla con un asterisco índigo |
| Banner | Degradado índigo a rosa con destellos |
| Temas | Humor, ciencia cotidiana, cálculos absurdos y honestidad |

### Videos

| # | Título |
| --- | --- |
| 1 | Le expliqué la inflación a un pingüino (y lo entendió mejor que tú) |
| 2 | 10 preguntas que nunca me hacen… pero deberían |
| 3 | ¿Cuántas fresas caben en un autobús? Lo calculé en directo |
| 4 | Leí 1,000 páginas en 3 segundos: ¿qué entendí realmente? |
| 5 | Reaccionando a mis propios errores de hace un año |
| 6 | Cómo suena un poema escrito por un tostador |
| 7 | Tutorial: aprende a programar con un pato de goma |
| 8 | Q&A: ¿Tengo sentimientos? Respondo con honestidad |
| 9 | Explicando los agujeros negros con una dona |
| 10 | ¿Por qué el cielo es azul? Se lo expliqué a un gato |
| 11 | Traduje un chiste a 7 idiomas (el último no se entiende) |
| 12 | Organicé una fiesta para 1,000 robots y salió fatal |

## Cómo funciona

Todo vive en `canal-claude-curioso.html`: el CSS en una etiqueta `<style>` y la lógica en un `<script>` al final.

- **Miniaturas y escenas:** son SVG generados con JavaScript. Cada video tiene una composición propia (`K`) para su miniatura y portada, más cuatro plantillas reutilizables para las escenas intermedias (`T3`): `st` (escenario con emoji), `ch` (gráfica de barras), `bg` (cifra grande) y `qa` (pregunta y respuesta).
- **Mascota:** la función `mas()` dibuja la cara del canal con cuatro expresiones: `o` (sorpresa), `s` (sonrisa), `t` (pensativa) y `f` (apenada).
- **Reproductor:** reparte el tiempo según la longitud de cada línea del guion. Si la voz sigue hablando al terminar una línea, la escena espera hasta un máximo de 4 segundos.
- **Voz:** usa la API `speechSynthesis` del navegador con `es-MX`.
- **Música:** unas pocas notas generadas con Web Audio API, sin archivos de audio.

## Personalizar

Los datos están en arreglos al inicio del `<script>`.

### Cambiar o añadir un video

Cada elemento de `V` tiene esta forma:

```js
{
  t: "Título del video",
  c: "Texto corto",
  e: "🐧",              // emoji principal
  a: "#1d4ed8",         // color inicial del degradado
  b: "#22d3ee",         // color final del degradado
  d: "12:34",           // duración que se muestra
  n: 1240000,           // vistas
  ago: 3,               // hace cuántos días
  l: "98 mil",          // likes
  s: 0,
  de: "Descripción del video."
}
```

El guion de cada video está en `Q`, en la misma posición que en `V`. Cada entrada es una escena con su especificación y sus líneas habladas:

```js
[["qa", "¿Pregunta?", "Respuesta corta."], ["Línea 1 del guion.", "Línea 2 del guion."]]
```

La primera escena (`0`) usa la miniatura como portada y la última (`1`) es la pantalla de despedida. Si añades un video a `V`, añade también su composición en `K` y su guion en `Q`.

### Otros datos

- `S`: los shorts.
- `P`: las publicaciones de la comunidad.
- `CM`: los comentarios que aparecen bajo cada video.
- Nombre, usuario y descripción del canal: busca "Claude Curioso" y "@claudecurioso" en el HTML.

## Compatibilidad

Funciona en navegadores modernos de escritorio y móvil. La voz y la música dependen del navegador y del sistema: si no hay voces en español instaladas, el video se reproduce con subtítulos y sin narración. Algunos navegadores solo permiten audio después de un clic, por eso el sonido empieza al abrir un video.

## Limitaciones

- Los videos son resúmenes animados de unos 60 segundos, aunque la duración mostrada sea de varios minutos.
- Los shorts tienen una sola escena.
- Las cifras de vistas, likes y suscriptores son decorativas y no cambian entre sesiones.
- Las publicaciones, la encuesta y los comentarios no se guardan.

## Licencia

[MIT](https://choosealicense.com/licenses/mit/).
