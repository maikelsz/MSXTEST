# Changelog — MSX1 Hardware Tester 32K

Todos los cambios del proyecto consolidados en una única versión, de la más reciente a la más antigua.

---

## [1.0.0] — 2026-11-28

Primera versión completa y validada en emu198x-msx, openMSX y blueMSX. Todo el desarrollo (arranque, pruebas, pantallas, validación y documentación) se consolida aquí.

### Añadido

#### Núcleo y arranque

- ROM de **32 768 bytes** que sustituye por completo a BIOS + BASIC, mapeada en `$0000-$7FFF` y grabable en EPROM 27C256/27256.
- Punto de entrada en `$0000`, vector de IRQ en `$0038`, NMI en `$0066` y código a partir de `$0100`.
- Arranque sin BIOS: `DI`, pila provisional, configuración del PPI 8255 y páginas en el slot 0.
- Detección automática de RAM en los cuatro slots primarios:
  - 32 KB en `$8000-$FFFF`;
  - 16 KB altos en `$C000-$FFFF`;
  - 16 KB bajos en `$8000-$BFFF`.
- Colocación de la pila en `RAMTOP` y del área de trabajo en `RAMTOP-$100`.
- Ruta de emergencia `NO_RAM` sin pila, con mensaje en pantalla y `HALT`.
- Rutinas de espera por tramas (`WAIT_FRAME`, `DELAY_FRAMES`) y retardo largo por software.

#### Vídeo y pantallas

- Inicialización del VDP en modo texto 40×24.
- Fuente 8×8 de 96 caracteres ASCII `$20-$7F`, generada desde `font8x8_basic` (dominio público) e invertida para el orden de bits del VDP.
- Copia de la fuente a VRAM `$0100`.
- Rutinas `VDP_SET_WRITE`, `VDP_SET_READ`, `FILL_VRAM`, `COPY_VRAM`, `PRINT_AT`, `PUTSTR`, `ROWADDR`, `PRINT_DEC2`, `PRINT_HEX` y `PRINT_BIN`.
- Listado completo de 14 entradas con estados `ESPERA`, `CURSO`, `PASO`, `FALLO` y `OMITIDO`.
- Línea de progreso `PROGRESO: nn/14  FALLOS: nn`.
- Pantalla de detalle de fallo con prueba, código, dirección, esperado, leído, causa probable, RAM/slot y aviso.
- En fallos de RAM y VRAM, la dirección incluye el bus de direcciones en binario (`B16` para RAM, `B14` para VRAM) y los valores esperado/leído incluyen su byte en binario (`B8`), agrupados en nibbles, para localizar el chip y el bit afectado.
- Parada con `FALLO FATAL - SISTEMA DETENIDO` en fallos fatales.
- Cuenta atrás de 3 segundos y continuación en fallos no fatales.
- Informe final con total, pasadas, falladas, omitidas, resultado global, lista de fallos y RAM/slot.
- Mensaje de emergencia sin RAM.

#### Pruebas

- **01 ROM / arranque:** suma de `$0000-$7FFD` y comparación con `$7FFE-$7FFF`.
- **02 CPU Z80:** 18 subpruebas de instrucciones, flags, pila, registros alternativos, `DAA`, `EXX`, `CPL` y desplazamientos.
- **03 RAM principal:** patrones `$55`, `$AA`, `$00`, `$FF` y prueba de líneas de dirección.
- **04 VDP presencia:** espera del cambio 0→1 del flag de VBlank.
- **05 VRAM 16K:** escritura/lectura de 16 KB con patrón `L XOR H`.
- **06 VDP modo 0:** nombre, color, patrón y última celda de la tabla de nombres.
- **07 VDP modo 2:** cinco bancos de VRAM.
- **08 VDP sprites:** atributos de dos sprites y detección de colisión.
- **09 VDP interrupción:** contador de IRQ con `IM 1` y `EI`.
- **10 PSG sonido:** lectura/escritura de registros 0, 1, 7 y 8, y tono de 440 Hz durante 60 tramas.
- **11 Teclado:** doble lectura de las 9 filas de la matriz; detecta filas a `$00` o inestables sin requerir pulsaciones.
- **12 Joystick:** doble lectura de los dos puertos usando los registros 14/15 del PSG.
- **13 Slots / RAM:** firma de ROM, registro `$A8` y máscara de slots con RAM.
- **14 Informe final:** espera 120 tramas y muestra el resumen.

#### Motor de pruebas

- Tabla de estados de 14 bytes en `IX+0`.
- Motor `RUN_TEST` con tabla de punteros.
- Tabla de dependencias `PREREQ_TABLE` con máscara de 16 bits.
- Tabla de fatalidad `FATAL_TABLE`.
- Estado `OMITIDO` para pruebas dependientes de una prueba fallida.
- Actualización de la celda de estado durante la ejecución y redibujado completo tras cada prueba.
- Contadores de pasadas, falladas y omitidas.

#### Herramientas

- `tools/build.py`: ensambla con asMSX 1.2.0, rellena a 32 KB, calcula el checksum de `$0000-$7FFD`, lo escribe little-endian en `$7FFE-$7FFF` y verifica la imagen.
- `tools/make_font.py`: regenera `src/font.asm` desde `font8x8_basic.h`.
- `tools/make_list.py`: regenera `src/list.asm` con las líneas y nombres del listado.
- `tools/check_tone.py`: analiza el WAV con autocorrelación y comprueba el tono de 440 Hz.
- `validation/run_all.py`: validación completa y reproducible.
- Guiones de emulador:
  - `validation/all_pass.json`: secuencia completa y capturas;
  - `validation/fault_ram.json`: fallo fatal de RAM;
  - `validation/fault_joy.json`: fallo no fatal de joystick;
  - `validation/fault_skip.json`: fallo de PSG y omisión del joystick;
  - `validation/fault_vram.json`: fallo fatal de VRAM sintético con bus `B14`.

#### Documentación y evidencias

- `README.md` con estado, capturas, inicio rápido, compilación, validación y estructura del proyecto.
- `MANUAL.md`: manual mínimo de usuario con grabación, instalación, lectura de pantallas, códigos de fallo, solución de problemas y seguridad.
- `DESARROLLO.md`: arquitectura, mapa de memoria, área de trabajo, motor de pruebas, matriz de dependencias, compilación, validación y limitaciones.
- `PLAN_DESARROLLO.md`: análisis inicial conservado, con estado final y matriz definitiva.
- `CHANGELOG.md`: este documento.
- `.gitignore` para excluir binarios de terceros, material de referencia y artefactos generados.
- Repositorio Git local con la etiqueta `v1.0.0`.
- Evidencias en `docs/img/`:
  - listado inicial, listado en curso y listado todo OK;
  - informe final todo OK;
  - fallo fatal de RAM con bus `B16`;
  - fallo no fatal de joystick e informe con fallo;
  - listado e informe con prueba omitida;
  - fallo fatal de VRAM con bus `B14`.
- Audio en `docs/audio/tono_440.wav`.

### Cambiado

- La imagen final es **solo de 32 KB**; se descartó la variante de 16 KB del plan inicial.
- La matriz final queda en 13 pruebas reales + informe, con el orden y las dependencias definitivas.
- La prueba de joystick depende de ROM, CPU y PSG, porque usa los registros 14/15 del PSG.
- La prueba de teclado es pasiva: comprueba estabilidad de la matriz, no pulsaciones.
- El análisis del tono usa autocorrelación en lugar de FFT directa para evitar las bandas laterales del gating del emulador.
- El README, el manual y la documentación usan la versión 1.0.0 y el checksum `$6925`.
- La pantalla de detalle de RAM/VRAM muestra la dirección y su bus en binario, y el dato esperado/leído en binario.
- La estructura del proyecto queda en la raíz de `MSXTEST` (`src/`, `tools/`, `docs/`, `validation/`, `build/`, `tests/`).

### Corregido

- Errata en el README: `fATALES` → `fatales`.
- Dependencia del joystick respecto al PSG, que no estaba reflejada en la primera versión de la tabla.
- Documentación de la prueba de teclado: se aclara que es pasiva y no requiere teclas.
- Documentación del análisis del tono: se explica el uso de autocorrelación.
- Valores de checksum y versión desactualizados en la documentación.

### Validación

- ROM de 32 768 bytes, checksum `$6925`.
- SHA-256: `3114DBC08643F0A0D47F0EE482A05A5789F20040A9FF73E835AB83C8D9731C62`.
- Secuencia completa en emu198x-msx v0.48.5 (Sony HB-10P, 16 KB RAM, TMS9918, AY-3-8910):
  - 13 pruebas reales en `PASO`;
  - informe `TODO OK - EQUIPO CORRECTO`.
- Ejecución de la ROM en openMSX y blueMSX como comprobación cruzada.
- Fallo fatal de RAM inyectado: detalle y parada, con bus `B16` y datos `B8`.
- Fallo no fatal de joystick inyectado: detalle, continuación e informe con fallo.
- Omisión por dependencia: PSG fallido → joystick `OMITIDO`.
- Fallo fatal de VRAM inyectado de forma sintética: detalle con bus `B14`, datos `B8` y parada.
- Tono medido: **440,37 Hz** (error 0,08 %).
- Validación reproducible con `python validation/run_all.py`.

### Limitaciones conocidas

- Pendiente de prueba en hardware real; la validación es en emuladores (emu198x-msx, openMSX y blueMSX).
- La prueba de PSG puede fallar en máquinas con PSG de solo escritura (no fatal).
- La prueba de teclado puede fallar si no hay teclado y las líneas flotan a `$00` (no fatal).
- Solo se comprueban los cuatro slots primarios; no hay subslots ni mappers.
- No se contemplan configuraciones de 8 KB de RAM.
- El checksum es una suma de 16 bits, no un CRC criptográfico.
- No hay pruebas de disco, casete, audio de entrada ni puertos serie.
