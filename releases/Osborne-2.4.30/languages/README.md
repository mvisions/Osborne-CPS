# Paquetes de idiomas Osborne 2.4.30

## Desde el CPS web

Abre [Osborne CPS](https://mvisions.github.io/Osborne-CPS/) en Chrome o Edge, conecta la radio por USB y entra en **Idiomas**. El CPS obtiene el manifiesto y descarga el idioma seleccionado desde GitHub Pages; no tienes que descargar los archivos manualmente. Pulsa **Escribir en la radio** para instalarlo.

El ruso y el chino también necesitan `cjk.bin`. El CPS lo carga e instala automáticamente cuando hace falta, incluso después de actualizar el firmware.

## Uso sin conexión

En una copia local del CPS, selecciona la carpeta `languages/` o el archivo `.json` correspondiente. Para ruso o chino incluye también `cjk.bin`. El inglés (`en.json`) sirve como referencia y ya viene integrado en el firmware.

`cjk.bin` incluye su licencia OFL. `manifest.json` enumera los paquetes publicados y sus sumas de comprobación.

Idiomas incluidos: alemán (`de`), español (`es`), francés (`fr`), inglés de referencia (`en`), italiano (`it`), ruso (`ru`), turco (`tr`) y chino (`zh`). Los siete paquetes traducidos tienen las claves actuales de `en.json`, conservan los especificadores de formato y caben en el slot de 16 KB.
