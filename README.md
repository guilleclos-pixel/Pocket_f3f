# Pocket_f3f 1.3 — HelloRadio V15 / SF (T3)

## Estado / Status
El usuario confirma el 1 de diciembre de 2026 que SF funciona y que, con T3, alabeo y profundidad responden bien en ambos sentidos en su HelloRadio V15. Firmware comunicado: pre-2.12.2 selfbuild (91ced152). Tras comprobar voces, fluidez y una manga completa, el usuario confirma que todo funciona bien. Versión operativa según sus pruebas en esta emisora y firmware; no constituye una certificación para todas las versiones de firmware.

User-tested controls and SF reset on a HelloRadio V15, reported firmware pre-2.12.2 selfbuild (91ced152). The user subsequently confirmed successful voice, smoothness and full-race checks. Operational on this user's tested radio/firmware; other firmware versions are not certified.

## Descarga / Download
[Download installable ZIP](https://github.com/guilleclos-pixel/Pocket_f3f/archive/refs/heads/v15-sf.zip)

Unzip, open the enclosing folder, and copy WIDGETS/F3FV15T3 and SOUNDS to the SD root. Select F3FV15T3. Open with the spring-loaded SF button RELEASED; pressing it resets the flight once. Holding does not repeat. Existing sounds need not be replaced.

Descomprimir, copiar WIDGETS/F3FV15T3 y SOUNDS a la raíz de la SD y seleccionar F3FV15T3. Abrir con SF suelto. Mantener la versión de RadioMaster para comparar. Esta rama es independiente: no modifica main ni la TEST10 de referencia.

## Firmware workaround
The radio displayed EQ true for the test 0.5 == 0. EdgeTX documented this float/integer equality bug in [fix #7611](https://github.com/EdgeTX/edgetx/pull/7611). Positive stick fractions were mistaken for zero by the neutral check, while negative inputs worked. T3 uses ordering comparisons for the neutral check. The CA/CE/EQ and A/E/R on-screen diagnostics were removed after validation; FPS and flight/task information remain. No firmware flashing is needed for this script workaround; other firmware bugs are outside its scope.

La T3 evita esa comparación defectuosa. No cambia ganancias ni física de TEST10. Tras la validación se han retirado únicamente las líneas de diagnóstico de pantalla; se mantiene la lógica de vuelo y de SF probada. Para actualizar desde T3, sustituir solo WIDGETS/F3FV15T3/main.lua y reiniciar el widget; no hace falta copiar sonidos.

## Credits
Pocket_f3f — guilleclos-pixel. MIT; see LICENSE. Flyby audio: see AUDIO_LICENSE.md.
