# Community-MOD

A custom VPinFE playfield theme designed for cabinets, featuring full-screen playfield media, an animated bottom wheel arc, live high-score rankings, star ratings, alphabetical jump letters, feature badges, and table media overlays.

![Community-MOD on a cabinet](preview.png)

## Demo Video

Watch the theme in action on YouTube: [VpinFE - Community MOD Theme](https://www.youtube.com/watch?v=zSen7SEU4EQ)

## Features & Layout

* **Wheel & Audio Feedback:** Displays up to seven wheel images along a bottom arc with smooth transition animations, scaled selection highlight, and a click sound effect (`audio/click.wav`) on selection changes.
* **Alphabetical Jump Letters:** Briefly shows a large letter indicator (`img/letters/<char>.png`) above the main wheel when jumping across starting letters during navigation.
* **Star Ratings:** Renders a 5-star rating bar (`★` / `☆`) above the features block using the player's personal rating (`0–10` scaled to `0–5`) with fallback to the community rating when available.
* **Table Feature Badges:** Automatically detects and lists active table capabilities (`nFozzy`, `Fleep`, `SSF`, `FastFlips`, `LUT`, `Scorbit`, `FlexDMD`).
* **NVRAM High-Score Ranking:** Displays up to five lines from the table's recorded high scores (such as `GC` Grand Champion and `#1`–`#5` entries) once read by VPinFE.
* **Table Info Card (Lore Box):** Shows the table title, release year, authors, and a highlighted `ROM - <rom>` tag.
* **Cabinet Thumbnail, Instruction Card & Manufacturer Logo:** Displays the cabinet image, instruction card media, and manufacturer logo (`img/makers/<slug>.png`) when available for the selected table.
* **Quick JSON Debug Copy (`F8`):** Pressing `F8` copies the current table/entry JSON payload to the clipboard.

## Install

Open **Themes** in the Console, find **Community-MOD**, and press **Install**. Then press **Make Active** and restart VPinFE. It needs **VPinFE 3.0** or later.

## Updating Versions

Increment `"version"` (and update `"description"` if desired) inside `manifest.json` whenever you release changes to the theme, then reload or restart VPinFE so updated CSS/JS assets take effect.

---

# Community-MOD (Español)

Tema personalizado de VPinFE diseñado para muebles virtuales (*cabinets*), con vista de *playfield* a pantalla completa, arco inferior animado de ruedas, ranking de puntuaciones en vivo, valoración por estrellas, letras de salto alfabético, insignias técnicas y superposiciones gráficas de la mesa.

## Características y Diseño

* **Rueda y Efecto de Sonido:** Muestra hasta siete imágenes de rueda en un arco inferior con animaciones suaves, resaltado ampliado de la mesa seleccionada y sonido de clic (`audio/click.wav`) al cambiar de selección.
* **Letras de Salto Alfabético:** Muestra brevemente una letra grande (`img/letters/<letra>.png`) sobre la rueda principal al cambiar de letra inicial durante la navegación.
* **Valoración por Estrellas:** Dibuja una barra de 5 estrellas (`★` / `☆`) encima del bloque de características usando la valoración personal (`0–10` escalada a `0–5`) y recurriendo a la valoración de la comunidad si está disponible.
* **Insignias Técnicas de la Mesa:** Detecta y muestra automáticamente las características activas de cada mesa (`nFozzy`, `Fleep`, `SSF`, `FastFlips`, `LUT`, `Scorbit`, `FlexDMD`).
* **Ranking de Puntuaciones (NVRAM):** Muestra hasta cinco líneas con los récords registrados en la mesa (`GC` Grand Champion y puestos `#1`–`#5`) una vez leídos por VPinFE.
* **Tarjeta de Información de la Mesa:** Muestra el título de la mesa, año de lanzamiento, autores y la etiqueta resaltada `ROM - <rom>`.
* **Miniatura del Mueble, Tarjeta de Instrucciones y Logo del Fabricante:** Muestra la imagen del mueble (*cabinet*), la tarjeta de instrucciones y el logotipo del fabricante (`img/makers/<slug>.png`) cuando están disponibles para la mesa seleccionada.
* **Copia Rápida de JSON para Depuración (`F8`):** Al pulsar `F8` se copia al portapapeles el objeto JSON completo de la mesa seleccionada.

## Instalación

Abre **Themes** en la consola de VPinFE, busca **Community-MOD** y pulsa **Install**. Después pulsa **Make Active** y reinicia VPinFE. Requiere **VPinFE 3.0** o superior.

## Actualización de Versiones

Incrementa el campo `"version"` (y actualiza `"description"` si lo deseas) dentro de `manifest.json` cada vez que apliques cambios en el tema, y recarga o reinicia VPinFE para que se apliquen los archivos CSS/JS actualizados.