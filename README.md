# Osborne CPS

Web CPS, firmware y paquetes de idioma para radios compatibles Osborne.

## Usar el CPS web

Abre [Osborne CPS](https://mvisions.github.io/Osborne-CPS/) en Chrome o Edge y conecta la radio por USB. El CPS obtiene el firmware y los idiomas publicados desde este sitio; no hace falta descargar los paquetes por separado. En **Firmware**, pulsa **Actualizar Osborne** para escribir el firmware en la radio. Consulta el [manual ilustrado](https://mvisions.github.io/Osborne-CPS/manual/) para aprender a navegar por el CPS, programar canales y usar las funciones básicas de la radio.

La versión actual es [Osborne CPS 3.5.45](https://github.com/mvisions/Osborne-CPS/releases/tag/v3.5.45). Incluye botones compactos con iconos, temas propios del CPS y vistas ampliadas para las secciones que necesitan más espacio. La personalización del walkie se mantiene en **Temas**.

## Donaciones

¿Te resulta útil Osborne? Puedes apoyar su mantenimiento y desarrollo con una [donación por PayPal](https://paypal.me/recmega/10).

## Actualizacion automatica del firmware

El CPS sincroniza cada hora la ultima release estable de [DM32-Osborne-Firmware](https://github.com/mvisions/DM32-Osborne-Firmware). Para que el firmware se instale automaticamente, cada release debe adjuntar `osbornedmr.bin`, `updater.bin`, `dumper.bin` y `VERSION.txt` con esos nombres.

## Idiomas

El CPS carga automáticamente el manifiesto y los paquetes de idioma. Incluye alemán, español, francés, inglés de referencia, italiano, ruso, turco y chino. Ruso y chino usan `cjk.bin`; el CPS lo instala automáticamente cuando se necesita, también después de actualizar firmware.

Consulta [las instrucciones de idiomas](releases/Osborne-3.5.45/languages/README.md) y las [notas de versión](releases/Osborne-3.5.45/RELEASE-NOTES-v3.5.45.md).

## Código fuente del firmware

La fuente pública del firmware está en [DM32-Osborne-Firmware](https://github.com/mvisions/DM32-Osborne-Firmware), con la release correspondiente en la etiqueta `v2.5.45`.

## Publicación

GitHub Actions publica en GitHub Pages el CPS, el firmware y los idiomas de la versión estable más reciente. Mantén cada paquete en `releases/Osborne-x.y.z/` y publica una Release con el HTML del CPS para que las instalaciones existentes puedan detectar la actualización.

## Flasher 2.5.45

El Flasher solicita permiso para crear una carpeta de recuperación en el PC, guarda una copia del firmware y checkpoints alternos, y añade **Continuar instalación interrumpida**. El registro queda plegado para ocupar menos espacio.
