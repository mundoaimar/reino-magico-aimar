# El Reino Mágico de la Princesa Aimar

Juego infantil hecho con HTML, CSS y JavaScript puros. No utiliza librerías ni necesita conexión a internet después de la primera carga. La guía de grabaciones y los nombres de todos los audios están en [audio/README.md](audio/README.md).

## Archivos

- `index.html`: juego completo, estilos y lógica.
- `manifest.json`: instalación como aplicación web.
- `icon.svg`: icono original de la aplicación.
- `service-worker.js`: caché para volver a jugar sin conexión.
- `audio/`: grabaciones opcionales en MP3; si no están, se usa la voz del navegador.

El progreso, las estrellas, los regalitos y los niveles se guardan en el almacenamiento local del dispositivo. Cada tipo de aventura lleva su propio avance; los niveles se abren en orden.

## Publicar gratis con Netlify Drop

1. Descarga o copia la carpeta completa del juego a tu computadora. Conserva `index.html`, `manifest.json`, `service-worker.js` y la carpeta `audio`.
2. Entra en [Netlify Drop](https://app.netlify.com/drop) e inicia sesión o crea una cuenta gratuita.
3. Arrastra la carpeta del proyecto (o una carpeta ZIP con estos archivos en su raíz) a la zona de publicación.
4. Abre el enlace HTTPS generado. En una tablet, usa «Añadir a pantalla de inicio» o «Instalar aplicación» desde el menú del navegador.
5. Abre el juego una vez con internet para guardar sus archivos; después podrá abrirse sin conexión.

## Publicar gratis con GitHub Pages

1. Crea un repositorio nuevo en GitHub y sube todos los archivos manteniendo la misma estructura.
2. En el repositorio, abre **Settings → Pages**.
3. En **Build and deployment**, elige **Deploy from a branch**; selecciona `main` y la carpeta `/ (root)`, y guarda.
4. Espera a que GitHub publique el sitio y abre la URL HTTPS que aparece en esa página.
5. En la tablet, visita la URL, abre el juego una vez y elige «Añadir a pantalla de inicio» o «Instalar aplicación».

## Probar en tu computadora

Abre esta carpeta con cualquier servidor web local (por ejemplo, Live Server en VS Code) y visita la dirección `localhost` que te indique. El modo PWA necesita `localhost` o HTTPS; abrir directamente el archivo con doble clic no permite instalar ni usar el service worker. La síntesis de voz y los archivos MP3 se prueban desde el navegador. Para usar una grabación, colócala en `audio/` con el nombre exacto indicado en `audio/README.md`.
