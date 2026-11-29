# MSX1 Hardware Tester 32K

ROM de diagnóstico automático para **MSX1** que sustituye por completo a la BIOS y al BASIC. Arranca directamente, ejecuta **14 pruebas de hardware sin teclado ni interacción** y muestra un listado con el resultado de cada prueba y un informe final.

## Tabla de contenidos

- [Estado](#estado)
- [Qué hace](#qué-hace)
- [Pruebas incluidas](#pruebas-incluidas)
- [Capturas](#capturas)
- [Dirección y datos en binario](#dirección-y-datos-en-binario)
- [Inicio rápido](#inicio-rápido)
  - [1. Grabar la EPROM](#1-grabar-la-eprom)
  - [2. Instalar](#2-instalar)
  - [3. Encender](#3-encender)
- [Compilar](#compilar)
- [Validar](#validar)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Documentación](#documentación)
- [Compatibilidad](#compatibilidad)
- [Limitaciones conocidas](#limitaciones-conocidas)
- [Licencia y créditos](#licencia-y-créditos)

![Lista con todas las pruebas PASO](docs/img/03_lista_todo_ok.png)

## Estado

- **Versión:** 1.0.0 (2026-11-28)
- **ROM:** [`build/MSX1TEST.ROM`](build/MSX1TEST.ROM) — 32 768 bytes
- **Checksum:** `$6925` (se recalcula en cada compilación)
- **SHA-256:** `3114DBC08643F0A0D47F0EE482A05A5789F20040A9FF73E835AB83C8D9731C62`
- **Formato:** imagen raw de 32 KB para EPROM 27C256/27256, mapeada en `$0000-$7FFF`
- **Validación:** emu198x-msx v0.48.5 (Sony HB-10P, 16 KB RAM, VDP TMS9918, PSG AY-3-8910), openMSX y blueMSX
- **Pendiente:** prueba en hardware real. El diseño es compatible con MSX1 estándar, pero no se ha probado en una máquina física.

## Qué hace

1. Toma el control en el reset, sin BIOS ni BASIC.
2. Detecta la RAM disponible y coloca la pila y el área de trabajo en la parte alta.
3. Dibuja el listado completo de pruebas con estado `ESPERA`.
4. Ejecuta las pruebas en orden, respetando dependencias:
   - si una prueba previa falla, las dependientes se marcan `OMITIDO`;
   - los fallos **fatales** muestran detalle y detienen el equipo;
   - los fallos **no fatales** muestran detalle 3 segundos y continúan.
5. Vuelve al listado tras cada prueba y actualiza `PASO`, `FALLO` u `OMITIDO`.
6. Termina con un **INFORME FINAL**: total, pasadas, falladas, omitidas y resultado global.

## Pruebas incluidas

| # | Prueba | Depende de | Fatal |
|---|---|---|---|
| 01 | ROM / arranque (checksum) | — | Sí |
| 02 | CPU Z80 (18 subpruebas) | ROM | Sí |
| 03 | RAM principal (patrones + direcciones) | ROM, CPU | Sí |
| 04 | VDP presencia (flag de VBlank) | ROM, CPU | Sí |
| 05 | VRAM 16 KB | ROM, CPU, VDP | Sí |
| 06 | VDP modo 0 (texto) | ROM, CPU, VDP | No |
| 07 | VDP modo 2 (gráfico) | ROM, CPU, VDP | No |
| 08 | VDP sprites (colisión) | ROM, CPU, VDP | No |
| 09 | VDP interrupción | ROM, CPU, VDP | No |
| 10 | PSG sonido (registros + tono 440 Hz) | ROM, CPU | No |
| 11 | Teclado (matriz estable, sin teclas) | ROM, CPU | No |
| 12 | Joystick (dos puertos, líneas estables) | ROM, CPU, PSG | No |
| 13 | Slots / RAM extra | ROM, CPU, RAM | No |
| 14 | Informe final | — | — |

## Capturas

| Listado inicial | Pruebas en curso |
|---|---|
| ![Listado inicial](docs/img/01_lista_inicial.png) | ![Pruebas en curso](docs/img/02_lista_en_curso.png) |

| Todo OK | Informe final |
|---|---|
| ![Lista todo OK](docs/img/03_lista_todo_ok.png) | ![Informe todo OK](docs/img/04_informe_todo_ok.png) |

| Fallo fatal de RAM | Fallo no fatal de joystick |
|---|---|
| ![Fallo fatal](docs/img/05_fallo_fatal_ram.png) | ![Fallo no fatal](docs/img/06_fallo_no_fatal_joystick.png) |

| Informe con fallo | Lista con prueba omitida |
|---|---|
| ![Informe con fallo](docs/img/07_informe_con_fallo.png) | ![Lista con omitido](docs/img/08_lista_con_omitido.png) |

| Fallo fatal de VRAM con bus `B14` |
|---|
| ![Fallo VRAM](docs/img/10_fallo_vram_binario.png) |

El audio del tono de 440 Hz está en [`docs/audio/tono_440.wav`](docs/audio/tono_440.wav). La comprobación automática mide **440,37 Hz** (error 0,08 %).

## Dirección y datos en binario

Cuando falla la **RAM principal** o la **VRAM**, la pantalla de detalle muestra la dirección y los valores esperado/leído en hexadecimal, cada uno seguido de su representación binaria. Esto permite localizar el chip o la línea concreta que falla.

```text
DIRECCION: 8200 B16:1000 0010 0000 0000   <- RAM, 16 bits (A15..A0)
ESPERADO: 55 B8:0101 0101                 <- dato esperado, 8 bits
LEIDO:    FF B8:1111 1111                 <- dato leído, 8 bits
```

```text
DIRECCION: 0208 B14:00 0010 0000 1000     <- VRAM, 14 bits (A13..A0)
ESPERADO: AA B8:1010 1010
LEIDO:    55 B8:0101 0101
```

- **`B16`**: 16 bits del bus de direcciones de la RAM (`A15-A0`).
- **`B14`**: 14 bits de dirección de la VRAM del TMS9918 (`A13-A0`).
- **`B8`**: 8 bits del dato esperado o leído, para comparar bit a bit.
- Todos los valores binarios se agrupan en nibbles.
- El resto de pruebas no muestran estos campos porque su dirección no corresponde a un bus de memoria.

Ejemplo: si siempre falla el bit `A10`, el patrón binario lo hará evidente y se puede seguir la línea hasta el chip correspondiente.

## Inicio rápido

### 1. Grabar la EPROM

- EPROM: **27C256** (o 27256) de 32 KB.
- Grabadora: offset **0**, sin byteswap, sin relleno adicional.
- Archivo: `build/MSX1TEST.ROM` (32 768 bytes exactos).
- Verificar después de grabar.

### 2. Instalar

- **Apagar** el equipo y desconectar la corriente.
- Localizar la ROM principal (BIOS + BASIC) y sustituirla por la EPROM grabada.
- Respetar la orientación (muesca/pin 1) y las precauciones antiestáticas.

> Esta ROM **no arranca BASIC**: es un tester. Para volver a usar el equipo, reinstalar la ROM original.

### 3. Encender

No hace falta teclado, joystick ni pulsar nada. En unos segundos aparece el listado y comienza la secuencia. Al final queda el informe final en pantalla.

## Compilar

Requisitos:

- Python 3.
- `asMSX` 1.2.0 en `tools/asmsx.exe` (Windows) o en el `PATH`.

```bash
python tools/build.py
```

El script ensambla `src/msx1test.asm`, rellena hasta 32 KB, calcula la suma de `$0000-$7FFD` y la guarda en `$7FFE-$7FFF`. La salida incluye la suma y la verificación:

```text
ROM   : .../build/MSX1TEST.ROM (32768 bytes)
SUMA  : $6925
GUARD.: $6925  OK
```

## Validar

Con `emu198x-msx` instalado en `tools/emu198x-msx/`:

```bash
python validation/run_all.py
```

La validación comprueba:

- compilación y checksum;
- secuencia completa con las 13 pruebas reales en `PASO`;
- fallo fatal inyectado en RAM (detalle y parada);
- fallo no fatal inyectado en joystick (detalle, continuación e informe con fallo);
- omisión por dependencia (PSG falla → joystick `OMITIDO`);
- fallo fatal de VRAM inyectado de forma sintética (detalle con bus `B14`);
- captura de audio y tono de 440 Hz;
- capturas en `docs/img/`.

También se puede ejecutar el emulador a mano:

```bash
tools/emu198x-msx/emu198x-msx.exe --bios build/MSX1TEST.ROM \
    --headless --frames 600 --screenshot build/final.png
```

## Estructura del proyecto

```text
src/
  msx1test.asm      vectores, tamaño 32K y checksum
  hw.asm            arranque, detección de RAM, VDP, PSG, teclado, retardos
  tests.asm         las 14 pruebas y el manejador de IRQ
  ui.asm            listado, celdas de estado, detalle, informe y motor
  data.asm          tablas de dependencias/fatal, textos y mensajes
  list.asm          listado y nombres (generado)
  font.asm          fuente 8x8 (generado)
tools/
  build.py          ensambla y parchea el checksum
  make_font.py      regenera font.asm desde font8x8_basic
  make_list.py      regenera list.asm
  check_tone.py     analiza el WAV y mide el tono
validation/
  all_pass.json     secuencia completa
  fault_ram.json    fallo fatal de RAM
  fault_joy.json    fallo no fatal de joystick
  fault_skip.json   omisión por dependencia
  fault_vram.json   fallo fatal de VRAM (inyección sintética)
  run_all.py        validación completa
docs/
  img/              capturas de evidencia
  audio/            tono de 440 Hz
build/
  MSX1TEST.ROM      ROM final de 32 KB
```

## Documentación

- [`MANUAL.md`](MANUAL.md) — manual mínimo de usuario: grabación, uso y lectura de pantallas.
- [`DESARROLLO.md`](DESARROLLO.md) — documentación de desarrollo: arquitectura, mapa de memoria, pruebas, validación y limitaciones.
- [`CHANGELOG.md`](CHANGELOG.md) — cambios y versiones, de la más reciente a la más antigua.
- [`PLAN_DESARROLLO.md`](PLAN_DESARROLLO.md) — plan inicial y decisiones de análisis.

## Compatibilidad

La ROM se ha ejecutado en:

- **emu198x-msx v0.48.5** — base de pruebas de desarrollo y validación automática headless.
- **openMSX** — comprobación cruzada en un emulador independiente.
- **blueMSX** — comprobación cruzada en un emulador independiente.

La validación automática del repositorio (`validation/run_all.py`) se ejecuta sobre emu198x-msx. openMSX y blueMSX se usaron para confirmar que la ROM también arranca y ejecuta la secuencia fuera del entorno de desarrollo.

## Limitaciones conocidas

- **No probado en hardware real todavía.** La validación es en emulador (emu198x-msx, openMSX y blueMSX).
- La prueba de PSG lee registros del AY-3-8910. Si una máquina concreta tiene el PSG configurado solo para escritura, la prueba puede fallar aunque el sonido funcione; el fallo es no fatal.
- La prueba de teclado es pasiva: detecta filas atascadas o inestables, no requiere pulsar teclas. Un teclado ausente con las líneas flotando a `$00` puede marcar `FALLO`; es no fatal.
- La prueba de slots solo comprueba los 4 slots primarios y la RAM detectada; no analiza subslots ni mappers.
- El checksum es una suma de 16 bits, no un CRC criptográfico.

## Licencia y créditos

- Código del tester: uso libre para diagnóstico y reparación; sin garantía.
- Fuente 8x8: `font8x8_basic`, de dominio público (Daniel Hepper / proyecto font8x8).
- Ensamblador: [asMSX](https://github.com/antoniovillena/asMSX) 1.2.0.
- Emulador de desarrollo: [emu198x](https://github.com/emu198x/emu198x).
- Comprobación cruzada: [openMSX](https://openmsx.org/) y [blueMSX](https://bluemsx.com/).
- Referencias técnicas: MSX Wiki, datasheets TMS9918A y AY-3-8910.

Las ROMs originales de BIOS/BASIC de MSX son propiedad de sus titulares; este proyecto no las incluye.
