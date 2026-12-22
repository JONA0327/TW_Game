# Travel World · Prueba web

Exportación de Godot 4.7.2 para WebGL 2, sin hilos. La carpeta pública es **web/**. No requiere instalar Godot, Node, npm ni Git LFS en el VPS.

## Publicar en play.devloom.cloud

1. Clona la rama main en un directorio nuevo fuera de la raíz pública.
2. Ejecuta `sha256sum -c SHA256SUMS` desde la raíz del clon.
3. Configura el sitio HTTPS de play.devloom.cloud para servir únicamente el contenido de `web/`. Mantén los demás sitios y las rutas de invitación existentes. Si hay otra versión publicada, respáldala antes de activar esta.
4. Comprueba que Nginx use `application/wasm` para .wasm, JavaScript para .js y `application/octet-stream` para .bin. Evita el caché prolongado de esta prueba. Publica todos los archivos juntos para impedir que se mezclen versiones.
5. Valida con `nginx -t` antes de recargar Nginx. Abre el sitio y prueba Jugar. Revisa que las tres partes .bin y el .wasm respondan con HTTP 200.

El cargador de index.js lee game-0.bin, game-1.bin y game-2.bin en orden. No hace falta unirlos ni crear index.pck. Conserva el cargador modificado al actualizar la versión.

Para jugar en línea, permite el origen HTTPS de play.devloom.cloud en la API y el servidor WebSocket. Si usas CSP, revisa los permisos de WebAssembly y las conexiones a https://api.devloom.cloud y wss://game.devloom.cloud.

## Prueba local

Desde la raíz del repositorio ejecuta `python3 -m http.server 8080 --bind 127.0.0.1 --directory web` y abre http://127.0.0.1:8080/ en Chrome. El juego necesita HTTP o HTTPS.

Esta publicación contiene el cliente compilado con texturas adaptadas a web. El servidor de partidas y el proyecto editable se mantienen por separado.
