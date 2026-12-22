# Travel World · Web móvil y escritorio

Exportación de Godot 4.7.2 sin hilos. Requiere navegador moderno con WebGL 2 y DecompressionStream para gzip. Se descargan unos 47 MB para abrir el menú y 48 MB adicionales al jugar o entrar en una sala.

## Despliegue en play.devloom.cloud

1. Obtén main en un directorio de versión nuevo. En un clon existente usa git pull --ff-only. Verifica con sha256sum -c SHA256SUMS desde la raíz.
2. Publica solo web/ en el sitio HTTPS existente. Mantén las rutas de invitación. Cambia de versión de manera atómica y conserva la versión anterior para revertir si hace falta.
3. Sirve los tres .bin (motor, menu, partida) como application/octet-stream **sin Content-Encoding**. El cliente los descomprime. No requieren unirlos, renombrarlos, Git LFS, archivos .pck ni index.wasm por separado. El motor WebAssembly está en motor-*.bin. Actualiza cualquier script que compruebe los nombres de la versión anterior.
4. Para los .bin con hash usa Cache-Control public, max-age=31536000, immutable. Revalida index.html e index.js y conserva los parámetros de consulta. Mantén accesibles los paquetes anteriores mientras haya sesiones activas.
5. Habilita el origen HTTPS de play.devloom.cloud en la API y en WebSocket. Si hay CSP, conserva WebAssembly y permite conexiones a https://api.devloom.cloud y wss://game.devloom.cloud.
6. Si modificaste Nginx, valida con nginx -t antes de recargar. Comprueba que los .bin devuelvan HTTP 200, que cargue el menú y que Jugar abra el tablero.

Para una prueba local desde el repositorio ejecuta python3 -m http.server 8080 --bind 127.0.0.1 --directory web y visita http://127.0.0.1:8080/.

El repositorio contiene el cliente compilado. El servidor y el proyecto editable están separados.
