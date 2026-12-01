# Changelog — MSX1 Hardware Tester 64K

Todos los cambios del proyecto consolidados por versiones, de la más reciente a la más antigua.

---

## [1.2.0] — 2026-12-01

Añade una **versión completa en inglés** del tester, con las mismas pruebas, comportamiento y soporte de RAM que la versión española. Las dos versiones se mantienen en paralelo para 32 KB y 16 KB. La versión española de 32 KB y 16 KB se mantiene **byte a byte idéntica** a la 1.1.1.

### Añadido

- Puntos de entrada en inglés:
  - `src/msx1test_en.asm` para 32 KB;
  - `src/msx1test16_en.asm` para 16 KB.
- Selección de idioma con `ROM_EN` (`0` = español, `1` = inglés) y tablas bilingües en `src/data.asm`, `src/list.asm` y `tools/make_list.py`.
- `tools/build.py` genera las cuatro variantes y las dos imágenes rellenadas:
  - `build/MSX1TEST32K_es.ROM` y `build/MSX1TEST32K_en.ROM`;
  - `build/MSX1TEST16K_es.ROM` y `build/MSX1TEST16K_en.ROM`;
  - `build/MSX1TEST16_32K_es.ROM` y `build/MSX1TEST16_32K_en.ROM`.
- Validación bilingüe:
  - `validation/run_all.py` ejecuta las cuatro variantes en 16, 32 y 64 KB, las inyecciones de fallo, las capturas y el audio, y termina con `RESULTADO: TODO OK (espanol e ingles)`;
  - `validation/openmsx22_check.py` comprueba las seis combinaciones españolas, el listado de 16 KB y dos combinaciones inglesas (32 KB y 16 KB), y termina con `RESULTADO: TODO OK (openMSX 22.0, 6 combinaciones ES + 2 EN + listado)`.
- Capturas inglesas:
  - `docs/img/29_en_lista.png`;
  - `docs/img/30_en_informe.png`;
  - `docs/img/31_openmsx_32k_en.png`;
  - `docs/img/32_openmsx_16k_en.png`.
- Audio inglés: `docs/audio/tono_440_en.wav`.
- `MANUAL.md` incluye la sección **1.1 Idiomas** con la tabla de terminología ES/EN.
- README, MANUAL, DESARROLLO, PLAN_DESARROLLO y `validation/README.md` describen las dos versiones, los seis archivos finales, sus checksums y su validación.

### Cambiado

- La versión del proyecto pasa a **1.2.0**.
- Las imágenes finales usan sufijo de idioma: `_es` para español y `_en` para inglés.
- `.gitignore` conserva los seis archivos finales.
- La validación automática cubre las cuatro variantes; los guiones JSON se comparten entre idiomas y las capturas inglesas se redirigen a `build/en_*`.
- La documentación de estructura, build, checksums, comprobación cruzada y limitaciones se actualiza para ES/EN.

### Validación

- **Español (sin cambios de contenido):**
  - 32 KB: 32 768 bytes, checksum `$DE7B`, SHA-256 `DC338C762F1D561EC7032A326FADE7020331DB4F6EF303A9690D1B049BE73611`.
  - 16 KB: 16 384 bytes, checksum `$DD7F`, SHA-256 `9EF9EE4D5D853033F492B32831F183B1EA87EAA12F6E9A3F737E7E5E1BD50E5C`.
  - 16 KB rellenada: SHA-1 `6EB8AF83E9C02AD9BE139A098020BD333927C2F5`.
- **Inglés:**
  - 32 KB: 32 768 bytes, checksum `$BDF0`, SHA-256 `EAA00FFD92448A0542AD04DFD453B6902E97CB5EB89BBA38F0ABA23A358059FF`, SHA-1 `A66FC8DD8E8AEDED32795B802BF1D37358FCCA7A`.
  - 16 KB: 16 384 bytes, checksum `$BCF4`, SHA-256 `17FDF0E70441E24D5DC62EACE7ABF07DEBF72C1310BABFD1B8391BDD70AC52BC`.
  - 16 KB rellenada: SHA-1 `7F1C83DE8A666EE77993028E222A043B477245F8`.
- **emu198x-msx 0.48.5:** las cuatro variantes en 16, 32 y 64 KB, con 13/13 pruebas reales en `PASO`/`PASS`, 0 falladas y 0 omitidas; fallos fatales y no fatales, omisión por dependencia, detalle binario y tono de 440 Hz en ambos idiomas.
- **openMSX 22.0:** 6 combinaciones españolas + 2 inglesas + listado, todas correctas.
- **blueMSX 2.8.2:** se mantienen las 6 combinaciones españolas de la 1.1.1. No se repitió con la versión inglesa por la falta de las BIOS originales descrita en las limitaciones.

### Limitaciones conocidas

- Sigue pendiente la prueba en hardware real para las cuatro variantes.
- **BIOS de blueMSX:** las BIOS de las tres máquinas de `tools/blueMSX/Machines/` contienen la ROM del tester y los `.bak` existentes son copias del tester, no de la BIOS original. Hay que restaurarlas desde el medio de instalación o una copia externa antes de volver a usar blueMSX con las BIOS originales. `tools/blueMSX/` no se versiona.
- **27C128 en zócalo de 32 KB:** se mantiene la limitación del pin 27 (`/PGM` frente a `A14`); para zócalos de 32 KB se recomienda la imagen rellenada en un 27C256 o un adaptador.

---

## [1.1.1] — 2026-11-29

Revalidación completa con **openMSX 22.0** y documentación del procedimiento reproducible de los tres emuladores. Las dos imágenes de ROM se mantienen **byte a byte idénticas** a la versión 1.1.0: cambian la validación, las capturas y la documentación, no el firmware.

### Añadido

- `validation/openmsx22_check.py`: comprobación automática de las **seis combinaciones** (dos variantes × 16, 32 y 64 KB) en openMSX 22.0, más la captura del listado de la variante de 16 KB.
- `validation/README.md`: metodología reproducible de los tres emuladores, con versiones, modelos, comandos, sustitución de BIOS, SHA-1, tiempos de captura, criterios de éxito y resultados esperados.
- Entorno aislado de openMSX en `build/openmsx22_home` y `build/openmsx22_share`, con los XML de máquina parcheados por SHA-1; `tools/openmsx/` no se modifica.
- Relleno de 16 KB a `$FF` para el slot SFG-01 que declara el Yamaha CX5M de openMSX.

### Cambiado

- La versión del proyecto pasa a **1.1.1**.
- Las imágenes finales se renombran para indicar el tamaño en el propio nombre: `build/MSX1TEST.ROM` → `build/MSX1TEST32K.ROM` y `build/MSX1TEST16.ROM` → `build/MSX1TEST16K.ROM`. `build/MSX1TEST16_32K.ROM` conserva su nombre. El contenido y los hashes no cambian.
- `tools/build.py`, `validation/run_all.py`, `validation/openmsx22_check.py` y `.gitignore` usan los nombres nuevos.
- openMSX pasa de **16.0** a **22.0** en README, MANUAL, DESARROLLO, PLAN_DESARROLLO y este changelog.
- El modelo de 16 KB en openMSX 22.0 es **Philips VG 8000/00**: la Sony HB-10P pasó a declarar 64 KB con espejo de memoria en esta versión.
- Capturas de openMSX regeneradas: `13_openmsx_64k.png`, `14_openmsx_16k.png`, `15_openmsx_32k.png`, `22_openmsx_16k_variant.png`, `23_openmsx_32k_variant.png`, `24_openmsx_64k_variant.png` y `28_openmsx_16k_variant_lista.png`.
- La captura `28` muestra el listado de la variante de 16 KB con `PROGRESO: 02/14`.
- README y MANUAL enlazan la metodología reproducible y describen el cambio de modelo.
- DESARROLLO reescribe la sección 9.7 con subsecciones para emu198x-msx 0.48.5, openMSX 22.0 y blueMSX 2.8.2, incluidos los tiempos de captura y la lectura de VRAM sin OCR.

### Validación

- **openMSX 22.0:** 6 combinaciones correctas, 13/13 pruebas reales en `PASO`, 0 falladas y 0 omitidas.
  - Philips VG 8000/00: `RAM: 16K SLOT 0`.
  - Yamaha CX5M: `RAM: 32K SLOT 0`.
  - Mitsubishi ML-F80: `RAM: 64K SLOT 1`.
- `python validation/openmsx22_check.py` termina con `RESULTADO: TODO OK (openMSX 22.0, 6 combinaciones + listado)`.
- `python validation/run_all.py` termina con `RESULTADO: TODO OK`: las dos variantes, 16/32/64 KB, inyecciones de fallo y audio siguen pasando.
- Total de la matriz de validación: **18 combinaciones** (2 variantes × 3 emuladores × 3 tamaños de RAM), todas con informe `TODO OK - EQUIPO CORRECTO`.
- ROMs sin cambios:
  - 32 KB: SHA-256 `DC338C762F1D561EC7032A326FADE7020331DB4F6EF303A9690D1B049BE73611`, checksum `$DE7B`.
  - 16 KB: SHA-256 `9EF9EE4D5D853033F492B32831F183B1EA87EAA12F6E9A3F737E7E5E1BD50E5C`, checksum `$DD7F`.
  - 16 KB rellenada a 32 KB: SHA-1 `6EB8AF83E9C02AD9BE139A098020BD333927C2F5`.

### Limitaciones conocidas

- Sigue pendiente la prueba en hardware real para ambas variantes.
- **BIOS de blueMSX:** las BIOS de las tres máquinas de `tools/blueMSX/Machines/` contienen actualmente la ROM del tester y los `.bak` existentes son copias del tester, no de la BIOS original. Hay que restaurarlas desde el medio de instalación o una copia externa antes de volver a usar blueMSX con las BIOS originales. `tools/blueMSX/` no se versiona.
- La captura `-raw` de openMSX 22.0 usa un framebuffer con retraso: el listado se lee de la VRAM a los 5 s y se captura a los 15 s; pausar a los 5 s produce una imagen negra.

---

## [1.1.0] — 2026-11-29

Añade una variante de **16 KB para EPROM 27C128** generada desde el mismo código que la ROM de 32 KB, con su propio checksum, build, validación y documentación. La ROM de 32 KB se mantiene byte a byte idéntica a la versión 1.0.0.

### Añadido

- `src/msx1test16.asm`: punto de entrada de la variante de 16 KB, con `.SIZE 16`, `ROM16K=1` y checksum en `$3FFE-$3FFF`.
- `build/MSX1TEST16K.ROM`: imagen raw de **16 384 bytes** para 27C128, checksum **`$DD7F`**.
- `build/MSX1TEST16_32K.ROM`: imagen de 16 KB rellenada con `$FF` hasta 32 KB, para emuladores que exigen una BIOS de 32 KB y para 27C256.
- `tools/build.py` genera las dos variantes, parchea y verifica ambos checksums y crea la imagen rellenada.
- `src/tests.asm` usa `ROM_SUM_END`, `ROM_SUM_LO` y `ROM_SUM_HI` para que la prueba 01 funcione con ambos tamaños.
- `src/data.asm` elige el título y la versión con `IF (ROM16K)`:
  - `MSX1 HARDWARE TESTER 16K`;
  - `MSX1 TESTER 16K - 2026`.
- Guiones de validación de la variante de 16 KB:
  - `validation/16k_all_pass.json`;
  - `validation/16k_all_pass_64k.json`;
  - `validation/16k_fault_ram.json`;
  - `validation/16k_fault_ram64.json`;
  - `validation/16k_fault_joy.json`;
  - `validation/16k_fault_skip.json`;
  - `validation/16k_fault_vram.json`.
- `validation/all_pass_32k.json` y `validation/16k_all_pass_32k.json`: secuencia completa en una máquina de 32 KB (Yamaha CX5M) para las dos variantes.
- `validation/run_all.py` valida las dos variantes, sus checksums, sus capturas y su audio.
- Capturas de la variante de 16 KB:
  - `docs/img/19_16k_lista.png`;
  - `docs/img/20_16k_informe.png`;
  - `docs/img/21_16k_informe_64k.png`.
- Capturas de la comprobación cruzada de la variante de 16 KB:
  - `docs/img/22_openmsx_16k_variant.png`;
  - `docs/img/23_openmsx_32k_variant.png`;
  - `docs/img/24_openmsx_64k_variant.png`;
  - `docs/img/25_bluemsx_16k_variant.png`;
  - `docs/img/26_bluemsx_32k_variant.png`;
  - `docs/img/27_bluemsx_64k_variant.png`;
  - `docs/img/28_openmsx_16k_variant_lista.png`.
- Documentación de la variante de 16 KB, del checksum en `$3FFE-$3FFF` y del caso especial del 27C128 en zócalos de 32 KB.

### Cambiado

- La versión del proyecto pasa a **1.1.0**.
- `.gitignore` conserva las tres imágenes finales: `MSX1TEST32K.ROM`, `MSX1TEST16K.ROM` y `MSX1TEST16_32K.ROM`.
- README, MANUAL, DESARROLLO y PLAN_DESARROLLO describen las dos variantes, sus tamaños, checksums, hashes y procesos de grabación.
- La tabla de comprobación cruzada cubre las dos variantes en openMSX 16.0 y blueMSX 2.8.2 con 16, 32 y 64 KB.
- El plan de desarrollo deja de indicar que la variante de 16 KB estaba descartada.

### Validación

- **Variante de 32 KB:** sin cambios.
  - 32 768 bytes, checksum `$DE7B`.
  - SHA-256 `DC338C762F1D561EC7032A326FADE7020331DB4F6EF303A9690D1B049BE73611`.
- **Variante de 16 KB:**
  - 16 384 bytes, checksum `$DD7F`.
  - SHA-256 `9EF9EE4D5D853033F492B32831F183B1EA87EAA12F6E9A3F737E7E5E1BD50E5C`.
  - Bytes finales `7F DD` en `$3FFE-$3FFF`.
  - Código y datos terminan en `$1AFE`; quedan unos 9,2 KB libres.
- **emu198x-msx 0.48.5, Sony HB-10P (16 KB):** 13/13 pruebas en `PASO`, `RAM: 16K SLOT 0` en ambas variantes.
- **emu198x-msx 0.48.5, Yamaha CX5M (32 KB):** 13/13 pruebas en `PASO`, `RAM: 32K SLOT 0` en ambas variantes.
- **emu198x-msx 0.48.5, Mitsubishi ML-F80 (64 KB):** 13/13 pruebas en `PASO`, `RAM: 64K SLOT 1` en ambas variantes.
- **openMSX 16.0 y blueMSX 2.8.2:** las dos variantes se ejecutaron con 16, 32 y 64 KB (12 combinaciones). En todas, 13/13 pruebas en `PASO` e informe `TODO OK - EQUIPO CORRECTO`. Sumadas a las seis de emu198x-msx, son **18 combinaciones** correctas.
- Inyecciones de fallo de la variante de 16 KB:
  - fallo fatal de RAM;
  - fallo fatal en la mitad baja de 64 KB (`$0300`);
  - fallo no fatal de joystick;
  - omisión de joystick por fallo de PSG;
  - fallo fatal de VRAM con bus `B14`.
- Audio de la variante de 16 KB: tono medido en **440,37 Hz**, `TONO CORRECTO`.
- `python validation/run_all.py` termina con `RESULTADO: TODO OK`.

### Limitaciones conocidas

- **27C128 en zócalo de 32 KB:** el pin 27 es `/PGM` en el 27C128 y `A14` en el 27C256. Sin un adaptador que lleve `/PGM` y `VPP` a VCC, no se puede insertar directamente. Para zócalos de 32 KB se recomienda grabar `MSX1TEST16_32K.ROM` en un 27C256.
- Sigue pendiente la prueba en hardware real para ambas variantes.

---

## [1.0.0] — 2026-11-29

Primera versión completa y validada en emu198x-msx 0.48.5, openMSX 16.0 y blueMSX 2.8.2. Todo el desarrollo (arranque, pruebas, pantallas, validación y documentación) se consolida aquí, incluida la detección y prueba de RAM de 64 KB.

### Añadido

#### Núcleo y arranque

- ROM de **32 768 bytes** que sustituye por completo a BIOS + BASIC, mapeada en `$0000-$7FFF` y grabable en EPROM 27C256/27256.
- Punto de entrada en `$0000`, vector de IRQ en `$0038`, NMI en `$0066` y código a partir de `$0100`.
- Arranque sin BIOS: `DI`, pila provisional, configuración del PPI 8255 y páginas en el slot 0.
- Detección automática de RAM en los cuatro slots primarios:
  - 32 KB en `$8000-$FFFF`;
  - 16 KB altos en `$C000-$FFFF`;
  - 16 KB bajos en `$8000-$BFFF`.
- Detección y prueba de **64 KB** durante la prueba 03:
  - primero se verifica la mitad alta de 32 KB;
  - solo si pasa, se copia la rutina `RAM64_CODE` a `$F000`, dentro de la zona ya verificada;
  - se mapean las cuatro páginas al slot de RAM y se comprueban firmas en `$0000`/`$0001` y `$7FFE`/`$7FFF`;
  - si existen, se actualiza `WS_RAMSIZE=64`, `WS_RAMBOT=$0000`, `WS_RAMTOP=$FFFF` y se prueba `$0200-$81FF` con cuatro patrones y líneas de dirección;
  - en 16 KB no se intenta; en 32 KB se descarta con `A=2`; en 64 KB se actualiza el informe.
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
- **03 RAM principal:** fase alta con patrones `$55`, `$AA`, `$00`, `$FF` y prueba de líneas de dirección; si pasa, comprobación y fase baja de 64 KB con los mismos patrones. Cobertura de 63 KB en equipos de 64 KB.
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
  - `validation/all_pass.json`: secuencia completa en 16 KB y capturas;
  - `validation/all_pass_64k.json`: secuencia completa en 64 KB (Mitsubishi ML-F80);
  - `validation/fault_ram.json`: fallo fatal de RAM;
  - `validation/fault_ram64.json`: fallo fatal en la mitad baja de 64 KB (`$0300`);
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
  - fallo fatal de VRAM con bus `B14`;
  - informe final en máquina de 64 KB (`RAM: 64K SLOT 1`);
  - fallo fatal en la mitad baja de 64 KB (`$0300`);
  - comprobación cruzada en openMSX 16.0: 16 KB, 32 KB y 64 KB (`13`–`15`);
  - comprobación cruzada en blueMSX 2.8.2: 16 KB, 32 KB y 64 KB (`16`–`18`).
- Audio en `docs/audio/tono_440.wav`.

### Cambiado

- La imagen final es **solo de 32 KB**; se descartó la variante de 16 KB del plan inicial.
- La matriz final queda en 13 pruebas reales + informe, con el orden y las dependencias definitivas.
- La prueba de joystick depende de ROM, CPU y PSG, porque usa los registros 14/15 del PSG.
- La prueba de teclado es pasiva: comprueba estabilidad de la matriz, no pulsaciones.
- El análisis del tono usa autocorrelación en lugar de FFT directa para evitar las bandas laterales del gating del emulador.
- El README, el manual y la documentación usan la versión 1.0.0 y el checksum `$DE7B`.
- La pantalla de detalle de RAM/VRAM muestra la dirección y su bus en binario, y el dato esperado/leído en binario; los fallos de la mitad baja de 64 KB usan `B16`.
- La documentación y los títulos pasan a “MSX1 Hardware Tester 64K” para reflejar la cobertura de RAM, aunque la imagen siga siendo de 32 KB.
- La estructura del proyecto queda en la raíz de `MSXTEST` (`src/`, `tools/`, `docs/`, `validation/`, `build/`, `tests/`).
- La documentación incluye las versiones usadas (emu198x-msx 0.48.5, openMSX 16.0 y blueMSX 2.8.2) y una tabla de comprobación cruzada con los modelos y tamaños de RAM.

### Corregido

- Errata en el README: `fATALES` → `fatales`.
- Dependencia del joystick respecto al PSG, que no estaba reflejada en la primera versión de la tabla.
- Documentación de la prueba de teclado: se aclara que es pasiva y no requiere teclas.
- Documentación del análisis del tono: se explica el uso de autocorrelación.
- Valores de checksum y versión desactualizados en la documentación.

### Validación

- ROM de 32 768 bytes, checksum `$DE7B`.
- SHA-256: `DC338C762F1D561EC7032A326FADE7020331DB4F6EF303A9690D1B049BE73611`.
- Secuencia completa en emu198x-msx 0.48.5 (Sony HB-10P, 16 KB RAM, TMS9918, AY-3-8910):
  - 13 pruebas reales en `PASO`;
  - informe `TODO OK - EQUIPO CORRECTO`.
- Secuencia completa en Yamaha CX5M (32 KB): 13 pruebas en `PASO`, 64 KB descartado correctamente.
- Secuencia completa en Mitsubishi ML-F80 (64 KB): 13 pruebas en `PASO`, `RAM: 64K SLOT 1`.
- Comprobación cruzada en openMSX 16.0:
  - Sony HB-10P 16 KB: `RAM: 16K SLOT 0`;
  - Yamaha CX5M 32 KB: `RAM: 32K SLOT 0`;
  - Mitsubishi ML-F80 64 KB: `RAM: 64K SLOT 1`.
- Comprobación cruzada en blueMSX 2.8.2:
  - Philips VG-8000 16 KB: `RAM: 16K SLOT 0`;
  - Yamaha CX5M-1 32 KB: `RAM: 32K SLOT 3`;
  - Mitsubishi ML-F80 64 KB: `RAM: 64K SLOT 1`.
- En las nueve combinaciones (emu198x-msx, openMSX y blueMSX × 16, 32 y 64 KB): 13/13 pruebas en `PASO`, 0 falladas, 0 omitidas e informe `TODO OK - EQUIPO CORRECTO`.
- En blueMSX 2.8.2 la máquina `MSX - Sony HB-10P` declara 64 KB; la configuración de 16 KB se probó con Philips VG-8000 (16 KB nativos).
- Fallo fatal de RAM inyectado: detalle y parada, con bus `B16` y datos `B8`.
- Fallo fatal en la mitad baja de 64 KB inyectado en `$0300`: detalle y parada, con `RAM: 64K SLOT 1`.
- Fallo no fatal de joystick inyectado: detalle, continuación e informe con fallo.
- Omisión por dependencia: PSG fallido → joystick `OMITIDO`.
- Fallo fatal de VRAM inyectado de forma sintética: detalle con bus `B14`, datos `B8` y parada.
- Tono medido: **440,37 Hz** (error 0,08 %).
- Validación reproducible con `python validation/run_all.py`.

### Limitaciones conocidas

- Pendiente de prueba en hardware real; la validación es en emuladores (emu198x-msx 0.48.5, openMSX 16.0 y blueMSX 2.8.2).
- La prueba de PSG puede fallar en máquinas con PSG de solo escritura (no fatal).
- La prueba de teclado puede fallar si no hay teclado y las líneas flotan a `$00` (no fatal).
- Solo se comprueban los cuatro slots primarios; no hay subslots ni mappers.
- No se contemplan configuraciones de 8 KB de RAM.
- En 64 KB se prueban 63 KB; quedan fuera los 512 bytes iniciales (`$0000-$01FF`) y los 512 finales (`$FE00-$FFFF`, pila y área de trabajo).
- La detección de 64 KB se hace en la prueba 03, no en el arranque; si las páginas 0–1 están en otro slot, se conserva el tamaño de 32 KB.
- El checksum es una suma de 16 bits, no un CRC criptográfico.
- No hay pruebas de disco, casete, audio de entrada ni puertos serie.
