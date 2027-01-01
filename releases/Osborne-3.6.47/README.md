# Osborne CPS 3.6.47 · Firmware 2.6.46

Abre [Osborne CPS 3.6.47](osborne-cps-3.6.47.html). Antes de modificar el walkie, lee la radio y guarda una copia del archivo original. Para usar los perfiles regionales en la radio, instala el firmware 2.6.46 incluido en el paquete. Abrir el CPS no actualiza el walkie.

## Firmware

Con Internet, tanto la web como el HTML descargado cargan el paquete al conectar una radio Osborne o abrir **Firmware**. El botón superior se resalta si la versión disponible es más reciente que la detectada en la radio. Para escribir hay que pulsar **Actualizar Osborne → Actualizar** y elegir la carpeta de recuperación. Sin Internet, selecciona la carpeta `rtu` del paquete completo.

## ACARS

1. En **ACARS**, selecciona un continente o **Todas las regiones**. Se filtran los 18 preajustes del firmware; no garantizan cobertura ni actividad local. África, Sudamérica y Antártida solo tienen la frecuencia mundial en este catálogo.
2. Elige una frecuencia para rellenar **Rx MHz** o selecciona **Manual** e introduce entre 118.00000 y 136.99750 MHz. La recepción es AM y no habilita transmisión.
3. **Aplicar** actualiza el perfil del archivo en edición. **Automático** vuelve al último mensaje o a 131.550 MHz. Ni cambiar de continente ni pulsar estos botones escribe en el walkie. Guarda el archivo o escribe la configuración por separado.
4. En el firmware compatible, abre **Utilidades → ACARS → Mensajes** para usar el perfil. También puedes elegir **EU**, **AS**, **AF**, **NA**, **SA**, **OC** o **AN**. Si eliges el continente guardado, se usa tu frecuencia. El mando y las flechas recorren los preajustes; la entrada numérica es temporal.

## NOAA

- **Satélites**: selecciona continente y NOAA-20 o NOAA-21. Se rellenan los datos orbitales si hay datos recientes válidos. Pulsa **Añadir** o **Actualizar**. La región organiza la lista, no restringe los pases. Configura hora y posición en la radio. No se reciben imágenes por satélite.
- **Radio del tiempo**: configura la escucha terrestre y la región inicial. Cada zona `WX-` usa hasta siete canales AM/FM en el orden de **Zonas**. Las alertas SAME corresponden al modo NOAA terrestre.

Consulta las [notas](RELEASE-NOTES-v3.6.47.md) y las [sumas SHA-256](SHA256SUMS.txt).
