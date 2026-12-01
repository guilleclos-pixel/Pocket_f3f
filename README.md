# Pocket_f3f 1.3 — HelloRadio V15 / SF (T3)

## Estado / Status
El usuario confirma el 1 de diciembre de 2026 que SF funciona y que, con T3, alabeo y profundidad responden bien en ambos sentidos en su HelloRadio V15. Firmware comunicado: pre-2.12.2 selfbuild (91ced152). Es una validación de manejo por el usuario, no una certificación de todas las funciones o versiones de firmware. Audio, manga completa y rendimiento no se han vuelto a confirmar en esta sesión.

User-tested controls and SF reset on a HelloRadio V15, reported firmware pre-2.12.2 selfbuild (91ced152). Full-race/audio/performance validation on this radio is not yet documented.

## Descarga / Download
[Download installable ZIP](https://github.com/guilleclos-pixel/Pocket_f3f/archive/refs/heads/v15-sf.zip)

Unzip, open the enclosing folder, and copy WIDGETS/F3FV15T3 and SOUNDS to the SD root. Select F3FV15T3. Open with the spring-loaded SF button RELEASED; pressing it resets the flight once. Holding does not repeat. Existing sounds need not be replaced.

Descomprimir, copiar WIDGETS/F3FV15T3 y SOUNDS a la raíz de la SD y seleccionar F3FV15T3. Abrir con SF suelto. Mantener la versión de RadioMaster para comparar. Esta rama es independiente: no modifica main ni la TEST10 de referencia.

## Firmware workaround
The radio displayed EQ true for the test 0.5 == 0. EdgeTX documented this float/integer equality bug in [fix #7611](https://github.com/EdgeTX/edgetx/pull/7611). Positive stick fractions were mistaken for zero by the neutral check, while negative inputs worked. T3 uses ordering comparisons for the neutral check. CA and CE show the calculated responses; EQ is the diagnostic comparison. No firmware flashing is needed for this script workaround; other firmware bugs are outside its scope.

La T3 evita esa comparación defectuosa. No cambia ganancias ni física de TEST10. Se mantiene el archivo T3 exacto probado por el usuario.

## Credits
Pocket_f3f — guilleclos-pixel. MIT; see LICENSE. Flyby audio: see AUDIO_LICENSE.md.
