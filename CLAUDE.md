# Web de Inguebor Jiménez Makeup

Maquilladora profesional de Piura, Perú. Todo el texto va en español, en la voz de Inguebor.

## Estructura
- `index.html`: estilos, HTML y lógica. `img/`: fotos y animal print.
- Vistas por hash: la web (`#inicio`, `#novias`, `#servicios`, `#trabajos`, `#reservar`, `#sobremi`, `#preguntas`) y la agenda (`#agenda`).
- `SV`: servicios y minutos por persona. `VIAJE`: minutos libres entre citas. `seed()`: datos de ejemplo.
- `HP`: fotos de la portada. `GA`: galería con su filtro. `FQ`: preguntas frecuentes.
- `#noche`: reloj que avanza de 8 p. m. a 5 a. m. al bajar, basado en un testimonio real.
- `chispa()`: destellos de la portada y de la confirmación. Todo se apaga con movimiento reducido.
- `libres(fecha)`: horas en que la clienta puede estar lista, sin cruces con otras citas.
- `S`: horario, días cerrados y citas. Se guarda en `localStorage`.

## Marca
Referencia de estructura: sthefymaquilla.com. Solo inspiración: no copiar sus textos, fotos ni logo. No inventar cifras, reseñas ni certificaciones.
Negro #14110F, nude #E3CABF, rojo labial #A81E45, fondo #F6EEEA. Títulos en Yeseva One, texto en Figtree.

## Pendiente para la versión real
1. Base de datos compartida para citas y horario, con control de cruces en el servidor.
2. Clave para la agenda: nadie más debe ver nombres ni celulares de clientas.
3. Conexión con Google Calendar: crear la cita al confirmar y leer las horas ocupadas.
4. Confirmar con Inguebor duración de servicios, horario, precios y permiso de uso de las fotos.
5. Quitar la franja de demostración, los datos de ejemplo y la etiqueta `noindex`.

No guardar claves ni datos de clientas en este repositorio.
