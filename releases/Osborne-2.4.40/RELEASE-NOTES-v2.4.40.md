# Osborne CPS 2.4.40

## Español

- Corrige el selector de recuperación: se abre directamente desde el clic de actualizar/instalar, sin un cuadro de confirmación intermedio que Chromium pueda rechazar.
- El Flasher pide permiso para crear una carpeta nueva en el PC antes de instalar firmware. Guarda allí una copia de la imagen y dos checkpoints alternos; no sobrescribe archivos existentes.
- El selector de carpeta se abre directamente desde el clic de actualización, evitando el bloqueo de activación de Chrome/Edge tras un cuadro de confirmación intermedio.
- Añade el botón **Continuar instalación interrumpida**. Tras un corte eléctrico, lee el checkpoint válido más reciente, verifica la imagen guardada y comprueba los CRC de los sectores de la radio antes de escribir solo los que faltan.
- La recuperación se hace a través del bootloader del chip, para poder reparar una aplicación que ya no arranca.
- Reorganiza el Flasher en secciones claras: actualización, recuperación, instalación, copias/restauración y opciones avanzadas. El registro queda plegado por defecto.

## English

- Fixes the recovery folder picker: it opens directly from the update/install click, without an intermediate confirmation dialog that Chromium could reject.
- Before a firmware write, the Flasher asks permission to create a new PC folder. It stores a firmware image and two alternating checkpoints there, without overwriting existing files.
- The folder picker opens directly from the update click, avoiding Chrome/Edge's lost-user-activation block after an intermediate confirmation dialog.
- Adds **Continue interrupted installation**. After a power cut, it reads the newest valid checkpoint, verifies the saved image, and checks radio sector CRCs before writing only the sectors that differ.
- Recovery uses the chip bootloader, so it can repair an application that no longer starts.
- Reorganizes the Flasher into clear update, recovery, install, backup/restore, and advanced sections. The log is collapsed by default.
