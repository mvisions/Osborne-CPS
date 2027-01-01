# Osborne CPS 3.6.47 · Firmware 2.6.46

- Corrige la detección automática del firmware: las versiones de CPS y firmware se comprueban por separado. No hace falta reinstalar el firmware si ya tienes 2.6.46.
- El botón superior **Firmware** abre el actualizador y se resalta cuando el paquete es más reciente que la versión detectada en la radio.
- La [web](https://mvisions.github.io/Osborne-CPS/) y el HTML descargado cargan el paquete con Internet. Sin conexión a Internet, elige la carpeta `rtu` del paquete completo. La carga del paquete nunca inicia por sí sola la escritura.
- Guarda una copia de tu configuración antes de actualizar la radio. Este cambio solo afecta al CPS.

## English

- Firmware detection now checks firmware versions independently of the CPS. The web and standalone HTML can both load the published package. The Firmware button opens the updater and highlights newer firmware when the radio is connected.
- No radio firmware changes. Back up your codeplug before updating. Loading the package does not start flashing.
