# Quiz de estudio con Astro

Aplicacion web para practicar preguntas de parcial con tres formatos:

- Multiple choice con soporte para una o varias respuestas correctas.
- Codigo + multiple choice, donde el codigo queda fijo y se navega por subpreguntas.
- Unir con flechas usando lineas SVG.

## Como personalizar

Edita estos archivos:

- [src/data/questions.json](src/data/questions.json) para cargar tus propias preguntas.
- [src/pages/index.astro](src/pages/index.astro) si quieres cambiar la logica de navegacion o la UI.
- [src/components/Layout.astro](src/components/Layout.astro) para ajustar tipografia, colores y layout base.

## Estructura del JSON

Cada pregunta tiene un `type`:

- `multiple_choice`: opciones con `correct: true/false`.
- `code_group`: `code` + `children` (subpreguntas). Cada hijo es `code_mc` y mantiene `correct`.
- `matching`: pares `matches` con `correct: true` para definir el mapeo correcto.

Mantiene `n <= 10` opciones por pregunta y hasta `n <= 10` respuestas correctas.

## Comandos

- `npm install`
- `npm run dev`
- `npm run build`
- `npm run preview`
