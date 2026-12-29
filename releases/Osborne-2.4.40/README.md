# Osborne CPS 2.4.40

CPS web and firmware tools for Baofeng DM-32/DM-32UV (HR_C7000 / CK803S).

- Firmware: follows the latest stable DM32-Osborne-Firmware release.
- Flasher: asks permission to create a new recovery folder on the PC before writing firmware; it stores the prepared image and alternating checkpoints without overwriting existing files.
- After power loss, **Continue interrupted installation** reads the latest valid checkpoint, verifies the saved firmware, and rechecks radio sector CRCs before writing only mismatches through the chip bootloader.
- The Flasher has separate update, recovery, install, backup/restore, advanced, and expandable log sections.

See `RELEASE-NOTES-v2.4.40.md` and `SHA256SUMS.txt`.