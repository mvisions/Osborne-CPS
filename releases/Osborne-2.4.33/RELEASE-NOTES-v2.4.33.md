# Osborne 2.4.33

## Actualización automática del CPS

El CPS toma cada hora la última release estable de DM32-Osborne-Firmware. Las nuevas versiones se instalan sin cambiar el CPS si incluyen `osbornedmr.bin`, `updater.bin`, `dumper.bin` y `VERSION.txt` con los nombres previstos.

- Mantiene los cambios grÃ¡ficos, el CPS, el manual y los idiomas de 2.4.32.
- TETRA Voice estÃ¡ disponible en VFO y canales.
- El canal TETRA conserva TMO/DMO en la ficha del canal; `*` mantenido alterna TMO/DMO solo en el VFO.
- El firmware conserva el bloque TETRA ACELP restaurado en 2.4.32 para la reproducciÃ³n de voz.
- La fuente oficial Open Source está en [DM32-Osborne-Firmware](https://github.com/mvisions/DM32-Osborne-Firmware/releases/tag/v2.4.33); el paquete CPS conserva una copia ZIP. Los datos de codebook ACELP de terceros no se incluyen en el código fuente.

La compilaciÃ³n CK803S incluye el receptor TETRA y el decodificador ACELP. La validaciÃ³n final de RF/voz requiere probar el equipo fÃ­sico.
