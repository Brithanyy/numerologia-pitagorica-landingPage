# Numerología Pitagórica · Landing page

Landing page de Sandra, numeróloga pitagórica con más de 20 años de experiencia.

## Qué tiene
- Portada con el emblema animado.
- Sección "Sobre mí".
- Por qué la Numerología Pitagórica: precisión, claridad y tradición.
- **Calculadora interactiva**: número de camino de vida (fecha de nacimiento) y de expresión (nombre completo, tabla pitagórica). El resultado lleva a WhatsApp con el número ya escrito.
- Pasos de la lectura personalizada.
- Testimonios en carrusel y preguntas frecuentes.
- Cierre con números animados en círculos y botón de reserva por WhatsApp.

## Archivos
- `index.html`: toda la página (HTML, CSS y JavaScript).
- `emblema.webp`: emblema del logo.
- `icono.webp`: logo chico del menú.
- `favicon.svg`, `favicon.ico`, `favicon-32.png`: ícono de la pestaña del navegador.
- `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest`: ícono al guardar la página en el celular.

## Configuración
Al principio del `<script>` en `index.html`:
- `WHATSAPP`: número para reservas, formato `549` + característica sin 0 + número sin 15.
- `WHATSAPP_VISIBLE`: cómo se muestra el número en la página.
- `TESTI` y `FAQ`: testimonios y preguntas frecuentes.

## Publicar en Render
New → Static Site → este repositorio. Build command: vacío. Publish directory: `.`

---
Desarrollado por Brisa Ortiz Dev.
