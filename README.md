# Panel para iPad (iOS 9.3.5)

Estado (30-12-2026): etapas 1 (reloj, fecha, clima, calendario) y 2 (fotos) escritas. Probada solo la página en un navegador moderno con datos ficticios; faltan el script real y el iPad.

## Arquitectura
- `index.html` (ES5) en GitHub Pages. No contiene claves.
- Google Apps Script (`Codigo.gs`) lee Google Calendar y el clima (Open-Meteo) y responde por JSONP.
- Las credenciales de Google no se introducen en el iPad.

## Puesta en marcha
1. En el iPad, abrir https://script.google.com y una web de github.io. Si github.io da error de certificado, instalar en el iPad el certificado raíz ISRG Root X1 de Let's Encrypt (perfil).
2. En script.google.com crear un proyecto, pegar `Codigo.gs`, cambiar CLAVE.
3. Implementar > Nueva implementación > Aplicación web. Ejecutar como: yo. Acceso: cualquier usuario. Autorizar y copiar la URL que termina en /exec.
4. Subir `index.html` a un repositorio de GitHub y activar Pages.
5. En el iPad abrir `https://USUARIO.github.io/REPO/?api=URL_EXEC&clave=LA_CLAVE`, "Añadir a pantalla de inicio" y abrir desde el icono.
6. Ajustes > Pantalla y brillo > Bloqueo automático: Nunca. Mantener conectado a la corriente.

Quien tenga la URL y la clave puede ver los próximos eventos: no compartir esa dirección ni publicarla en el repositorio.

## Fotos
- Carpeta: https://drive.google.com/drive/folders/1MmD6rD-Jt2DLWaVgfMgPg5BFztELYKdT (vacía el 30-12-2026).
- El script elige una al azar cada minuto y la envía reducida. No hace falta que la carpeta sea pública (ahora permite ver a cualquiera con el enlace).
- Se usa Drive porque la API de Google Photos ya no permite leer álbumes ajenos a la app.

## Pendiente
- Spotify (etapa 3): el usuario confirma que tiene Premium.
- Ajustes estéticos.
