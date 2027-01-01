# Osborne CPS 3.6.49 · Firmware 2.6.47

Abre [Osborne CPS 3.6.49](osborne-cps-3.6.49.html). Antes de modificar el walkie, lee la radio y guarda una copia del archivo original. Para usar los perfiles regionales en la radio, instala el firmware 2.6.47 incluido en el paquete. Abrir el CPS no actualiza el walkie.

## General

Abre **General → Temas del CPS** para cambiar el aspecto del programa. El selector solo aparece en esa pestaña y no modifica la radio.

## Firmware

Con Internet, tanto la web como el HTML descargado cargan el paquete al conectar una radio Osborne o abrir **Firmware**. El botón superior se resalta si la versión disponible es más reciente que la detectada en la radio. Para escribir hay que pulsar **Actualizar Osborne → Actualizar** y elegir la carpeta de recuperación. Sin Internet, selecciona la carpeta `rtu` del paquete completo.

## DMR Tier III · recepción experimental

1. En **Canales** crea o selecciona una memoria DMR para el canal de control. No conviertas un repetidor convencional. Guarda antes una copia de la configuración.
2. Abre **DMR Tier III**, selecciona esa memoria y activa **DMR Tier III · RX**. Introduce la frecuencia TSCC, el número de portadora de control (LPCN entre 1 y 4094), la separación, el código de color y la ranura del sistema. Se admite una lista de grupos opcional.
3. Solo se siguen llamadas de grupo sin cifrar en planes lineales. Al activar se fija solo recepción y se desactivan VOX, roaming, modo directo y ahorro. Desactivar Tier III no reactiva esas opciones. En la radio, selecciona la memoria sin escanear: T3 CC indica control y T3 RX, tráfico.

## ACARS

1. En **ACARS**, selecciona un continente o **Todas las regiones**. Se filtran los 18 preajustes del firmware; no garantizan cobertura ni actividad local. África, Sudamérica y Antártida solo tienen la frecuencia mundial en este catálogo.
2. Elige una frecuencia para rellenar **Rx MHz** o selecciona **Manual** e introduce entre 118.00000 y 136.99750 MHz. La recepción es AM y no habilita transmisión.
3. **Aplicar** actualiza el perfil del archivo en edición. **Automático** vuelve al último mensaje o a 131.550 MHz. Ni cambiar de continente ni pulsar estos botones escribe en el walkie. Guarda el archivo o escribe la configuración por separado.
4. En el firmware compatible, abre **Utilidades → ACARS → Mensajes** para usar el perfil. También puedes elegir **EU**, **AS**, **AF**, **NA**, **SA**, **OC** o **AN**. Si eliges el continente guardado, se usa tu frecuencia. El mando y las flechas recorren los preajustes; la entrada numérica es temporal.

## NOAA

- **Satélites**: selecciona continente y NOAA-20 o NOAA-21. Se rellenan los datos orbitales si hay datos recientes válidos. Pulsa **Añadir** o **Actualizar**. La región organiza la lista, no restringe los pases. Configura hora y posición en la radio. No se reciben imágenes por satélite.
- **Radio del tiempo**: configura la escucha terrestre y la región inicial. Cada zona `WX-` usa hasta siete canales AM/FM en el orden de **Zonas**. Las alertas SAME corresponden al modo NOAA terrestre.

Consulta las [notas](RELEASE-NOTES-v3.6.49.md) y las [sumas SHA-256](SHA256SUMS.txt).
