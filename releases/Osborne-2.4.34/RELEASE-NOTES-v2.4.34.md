# Osborne CPS and Firmware 2.4.34

- The CPS sidebar adds **Ir a casa**, where you can read the radio's saved GPS locations, add new points, edit their names or coordinates, remove entries, and write changes back to the radio.
- Firmware 2.4.34 adds **Ir a casa** to Utilities. Opening it enables GPS if it was off. It stores up to eight named destinations in the radio's custom data.
- Fixes a hang when opening the **Utilidades / Utilities** submenu on action-only items.
- The firmware image is size-optimized for the CK803S application flash area; the CPS flasher can install it without exceeding the available memory.
- Navigation shows a course-relative arrow while walking, a person and house icon, horizontal distance and a ten-segment proximity meter: 100% within 5 m (GPS arrival tolerance), 90% at 20 m, 80% at 100 m, and fewer segments farther away. The radio has no magnetic compass; while stationary it asks you to walk to establish course.
- SOS Morse asks for confirmation from the menu; SK2+1 starts it directly. One Morse SOS is sent only on the active analog FM channel, with normal transmit checks; the display flashes white/black in time with the Morse and the same tone is audible from the speaker.
- The new CPS and firmware strings are translated in eight languages, including English, Spanish, Russian and Chinese. The CPS language ZIP and SHA-256 sums are included.
- TETRA Voice operation and visual design from 2.4.33 are retained. The firmware source repository includes the attributed TETRA ACELP codebook data under the maintainer's redistribution authorization.

The firmware is built for CK803S. SOS transmission, GPS navigation and display behavior still require validation on a physical radio.
