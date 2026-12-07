VIBEBOX PWA — INSTRUCCIONES

Contenido:
- index.html: panel VibeBox.
- manifest.webmanifest: identidad e instalación.
- sw.js: caché básica para abrir el panel sin conexión después de la primera visita.
- icons/: iconos de la aplicación.

PUBLICAR:
1. Sube TODO el contenido de esta carpeta a un hosting estático que ofrezca HTTPS.
   Ejemplos: Netlify, Cloudflare Pages o GitHub Pages.
2. Publica la carpeta raíz (donde están index.html, 
manifest.webmanifest y sw.js).
3. Abre la URL HTTPS en Chrome para Android.
4. En el menú de Chrome, elige "Instalar aplicación" o "Agregar a pantalla principal".

IMPORTANTE SOBRE LOS DATOS:
- La app conserva el almacenamiento local del navegador (localStorage).
- El almacenamiento de la página abierta como archivo content:// NO se transfiere automáticamente al nuevo dominio web. Exporta o copia los datos antes de cambiar, si necesitas conservarlos.
- Los datos no se sincronizan entre celulares ni usuarios.
- Los correos y contraseñas asignados a cada cliente se guardan en localStorage del navegador. La clave aparece oculta y solo se revela al tocar Mostrar, pero NO está cifrada y cualquier persona con acceso al navegador o a sus herramientas puede verla. No compartas el dispositivo ni el perfil del navegador; para proteger credenciales de verdad se requiere inicio de sesión privado y backend con cifrado.
- Para uso multiusuario o manejo seguro de contraseñas se necesita autenticación y una base de datos/backend con almacenamiento cifrado.

Actualizaciones:
- Cuando publiques una nueva versión, cambia CACHE_NAME en sw.js (por ejemplo, vibebox-shell-v2) para renovar la caché.
