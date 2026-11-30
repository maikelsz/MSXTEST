# MSX1 Hardware Tester 64K

ROM de diagnóstico automático para **MSX1** que sustituye por completo a la BIOS y al BASIC. Arranca directamente, ejecuta **14 pruebas de hardware sin teclado ni interacción** y muestra un listado con el resultado de cada prueba y un informe final. Se distribuye en dos imágenes equivalentes: **32 KB** para EPROM 27C256/27256 y **16 KB** para EPROM 27C128. El tester detecta y prueba la RAM principal hasta **64 KB**.

## Tabla de contenidos

- [Estado](#estado)
- [Variantes de ROM](#variantes-de-rom)
- [Qué hace](#qué-hace)
- [Pruebas incluidas](#pruebas-incluidas)
- [Capturas](#capturas)
- [Dirección y datos en binario](#dirección-y-datos-en-binario)
- [Inicio rápido](#inicio-rápido)
  - [1. Grabar la EPROM](#1-grabar-la-eprom)
    - [1.1 Variante de 32 KB](#11-variante-de-32-kb)
    - [1.2 Variante de 16 KB](#12-variante-de-16-kb)
  - [2. Instalar](#2-instalar)
  - [3. Encender](#3-encender)
- [Compilar](#compilar)
- [Validar](#validar)
  - [Metodología reproducible en emuladores](validation/README.md)
- [Comprobación cruzada en emuladores](#comprobación-cruzada-en-emuladores)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Documentación](#documentación)
- [Compatibilidad](#compatibilidad)
- [Limitaciones conocidas](#limitaciones-conocidas)
- [Licencia y créditos](#licencia-y-créditos)

![Lista con todas las pruebas PASO](docs/img/03_lista_todo_ok.png)

## Estado

- **Versión:** 1.1.1 (2026-11-29)
- **ROM de 32 KB:** [`build/MSX1TEST32K.ROM`](build/MSX1TEST32K.ROM) — 32 768 bytes, checksum `$DE7B`, SHA-256 `DC338C762F1D561EC7032A326FADE7020331DB4F6EF303A9690D1B049BE73611`.
- **ROM de 16 KB:** [`build/MSX1TEST16K.ROM`](build/MSX1TEST16K.ROM) — 16 384 bytes, checksum `$DD7F`, SHA-256 `9EF9EE4D5D853033F492B32831F183B1EA87EAA12F6E9A3F737E7E5E1BD50E5C`.
- **Imagen de 16 KB rellenada:** [`build/MSX1TEST16_32K.ROM`](build/MSX1TEST16_32K.ROM) — 32 768 bytes, mitad superior a `$FF`, para emuladores que exigen BIOS de 32 KB y para 27C256.
- **Formato:** imágenes raw, sin cabecera ni byteswap. La de 32 KB se mapea en `$0000-$7FFF`; la de 16 KB, en `$0000-$3FFF`.
- **RAM probada:** 16 KB, 32 KB y 64 KB (63 KB de cobertura real en máquinas de 64 KB).
- **Validación:** emu198x-msx 0.48.5 (16, 32 y 64 KB) y comprobación cruzada de las dos variantes en openMSX 22.0 y blueMSX 2.8.2 (16, 32 y 64 KB). En todos los casos, 13/13 pruebas reales en `PASO` (ver [Comprobación cruzada en emuladores](#comprobación-cruzada-en-emuladores)).
- **Pendiente:** prueba en hardware real. El diseño es compatible con MSX1 estándar, pero no se ha probado en una máquina física.

## Variantes de ROM

Las dos variantes se generan desde el mismo código fuente y ejecutan exactamente las mismas pruebas. Solo cambian el tamaño de la imagen, la posición del checksum y el texto de título/versión (`32K` o `16K`).

| Imagen | Tamaño | EPROM | Mapa | Checksum | Uso |
|---|---:|---|---|---|---|
| `MSX1TEST32K.ROM` | 32 768 B | 27C256 / 27256 | `$0000-$7FFF` | `$DE7B` en `$7FFE-$7FFF` | Variante principal. Zócalo de 32 KB. |
| `MSX1TEST16K.ROM` | 16 384 B | 27C128 | `$0000-$3FFF` | `$DD7F` en `$3FFE-$3FFF` | Equipos con zócalo nativo de 16 KB. |
| `MSX1TEST16_32K.ROM` | 32 768 B | 27C256 / 27256 | `$0000-$7FFF` | `$DD7F` en `$3FFE-$3FFF` | Variante 16 KB rellenada con `$FF`, para emuladores y zócalos de 32 KB. |

### 27C128 en un zócalo de 32 KB

Un **27C128** no es directamente compatible con un zócalo preparado para **27C256**:

- En el 27C128, el pin 27 es **`/PGM`**.
- En el 27C256, el pin 27 es **`A14`**.

Si se inserta un 27C128 en un zócalo de 32 KB sin adaptación, `A14` queda conectado a `/PGM` y la mitad superior del espacio de direcciones no se comporta como espera el zócalo. Para usar la imagen de 16 KB en un zócalo de 32 KB hay dos opciones:

1. Usar un **adaptador 27C128 → 27C256** que lleve `/PGM` y `VPP` a VCC y deje `A14` sin usar.
2. Grabar la imagen rellenada `MSX1TEST16_32K.ROM` en un **27C256**.

En un zócalo nativo de 16 KB, el 27C128 se inserta directamente. Esta diferencia de pines es la única que no se puede validar sin hardware real.

## Qué hace

1. Toma el control en el reset, sin BIOS ni BASIC.
2. Detecta la RAM disponible (16 KB o 32 KB), coloca la pila y el área de trabajo en la parte alta y, durante la prueba 03, comprueba si la máquina tiene realmente 64 KB.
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
| 03 | RAM principal 16/32/64 KB (patrones + direcciones) | ROM, CPU | Sí |
| 04 | VDP presencia (flag de VBlank) | ROM, CPU | Sí |
| 05 | VRAM 16 KB | ROM, CPU, VDP | Sí |
| 06 | VDP modo 0 (texto) | ROM, CPU, VDP | No |
| 07 | VDP modo 2 (gráfico) | ROM, CPU, VDP | No |
| 08 | VDP sprites (colisión) | ROM, CPU, VDP | No |
| 09 | VDP interrupción | ROM, CPU, VDP | No |
| 10 | PSG sonido (registros + tono 440 Hz) | ROM, CPU | No |
| 11 | Teclado (matriz estable, sin teclas) | ROM, CPU | No |
| 12 | Joystick (dos puertos, líneas estables) | ROM, CPU, PSG | No |
| 13 | Slots / RAM extra (32/64 KB) | ROM, CPU, RAM | No |
| 14 | Informe final | — | — |

La prueba 03 trabaja en dos fases: primero verifica la mitad alta con cuatro patrones y líneas de dirección; solo si esa fase pasa, copia una rutina a `$F000` (zona ya verificada), mapea las cuatro páginas a RAM y prueba la mitad baja. Así se detectan y prueban los 64 KB sin ejecutar código desde RAM no verificada. En máquinas de 16 KB la fase de 64 KB no se intenta; en máquinas de 32 KB se comprueba y se descarta.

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

| Informe final en máquina de 64 KB | Fallo fatal en la mitad baja de 64 KB |
|---|---|
| ![Informe 64K](docs/img/11_informe_64k.png) | ![Fallo RAM 64K](docs/img/12_fallo_ram_64k.png) |

| openMSX 22.0 16 KB | openMSX 22.0 32 KB | openMSX 22.0 64 KB |
|---|---|---|
| ![openMSX 16K](docs/img/14_openmsx_16k.png) | ![openMSX 32K](docs/img/15_openmsx_32k.png) | ![openMSX 64K](docs/img/13_openmsx_64k.png) |

| blueMSX 16 KB | blueMSX 32 KB | blueMSX 64 KB |
|---|---|---|
| ![blueMSX 16K](docs/img/16_bluemsx_16k.png) | ![blueMSX 32K](docs/img/17_bluemsx_32k.png) | ![blueMSX 64K](docs/img/18_bluemsx_64k.png) |

Variante de 16 KB (título `MSX1 HARDWARE TESTER 16K`):

| Listado 16 KB | Informe 16 KB | Informe 16 KB en máquina de 64 KB |
|---|---|---|
| ![Listado 16K](docs/img/19_16k_lista.png) | ![Informe 16K](docs/img/20_16k_informe.png) | ![Informe 16K en 64K](docs/img/21_16k_informe_64k.png) |

Comprobación cruzada de la variante de 16 KB en openMSX 22.0:

| 16 KB | 32 KB | 64 KB |
|---|---|---|
| ![openMSX 16K variante 16K](docs/img/22_openmsx_16k_variant.png) | ![openMSX 32K variante 16K](docs/img/23_openmsx_32k_variant.png) | ![openMSX 64K variante 16K](docs/img/24_openmsx_64k_variant.png) |

Comprobación cruzada de la variante de 16 KB en blueMSX 2.8.2:

| 16 KB | 32 KB | 64 KB |
|---|---|---|
| ![blueMSX 16K variante 16K](docs/img/25_bluemsx_16k_variant.png) | ![blueMSX 32K variante 16K](docs/img/26_bluemsx_32k_variant.png) | ![blueMSX 64K variante 16K](docs/img/27_bluemsx_64k_variant.png) |

| Listado 16 KB en openMSX 22.0 |
|---|
| ![Listado 16K openMSX](docs/img/28_openmsx_16k_variant_lista.png) |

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

En una máquina de 64 KB, un fallo en la mitad baja también se muestra con 16 bits:

```text
DIRECCION: 0300 B16:0000 0011 0000 0000   <- RAM baja, 16 bits (A15..A0)
ESPERADO: 55 B8:0101 0101
LEIDO:    00 B8:0000 0000
```

- **`B16`**: 16 bits del bus de direcciones de la RAM (`A15-A0`).
- **`B14`**: 14 bits de dirección de la VRAM del TMS9918 (`A13-A0`).
- **`B8`**: 8 bits del dato esperado o leído, para comparar bit a bit.
- Todos los valores binarios se agrupan en nibbles.
- El resto de pruebas no muestran estos campos porque su dirección no corresponde a un bus de memoria.

Ejemplo: si siempre falla el bit `A10`, el patrón binario lo hará evidente y se puede seguir la línea hasta el chip correspondiente.

## Inicio rápido

### 1. Grabar la EPROM

#### 1.1 Variante de 32 KB

- EPROM: **27C256** (o 27256) de 32 KB.
- Grabadora: offset **0**, sin byteswap, sin relleno adicional.
- Archivo: `build/MSX1TEST32K.ROM` (32 768 bytes exactos).
- Checksum: **`$DE7B`** en `$7FFE-$7FFF`; los dos últimos bytes de la imagen son `7B DE`.
- Verificar después de grabar. La ROM ocupa 32 KB, pero prueba equipos con 16, 32 o 64 KB de RAM.

#### 1.2 Variante de 16 KB

- EPROM: **27C128** de 16 KB.
- Grabadora: offset **0**, sin byteswap, sin relleno adicional.
- Archivo: `build/MSX1TEST16K.ROM` (16 384 bytes exactos).
- Checksum: **`$DD7F`** en `$3FFE-$3FFF`; los dos últimos bytes de la imagen son `7F DD`.
- Zócalo: úsala en un zócalo nativo de 16 KB. Para un zócalo de 32 KB, usa un adaptador 27C128 → 27C256 o graba `build/MSX1TEST16_32K.ROM` en un 27C256 (ver [27C128 en un zócalo de 32 KB](#27c128-en-un-zócalo-de-32-kb)).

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

El script ensambla las dos variantes desde el mismo código, rellena cada imagen hasta su tamaño, calcula la suma y la guarda en su posición:

- 32 KB: suma de `$0000-$7FFD` en `$7FFE-$7FFF`.
- 16 KB: suma de `$0000-$3FFD` en `$3FFE-$3FFF`.
- Genera además `build/MSX1TEST16_32K.ROM`, con la variante de 16 KB y la mitad superior a `$FF`.

La salida incluye las sumas y su verificación:

```text
ROM32K: build\MSX1TEST32K.ROM (32768 bytes)
SUMA32K: $DE7B
GUARD32K: $DE7B  OK
ROM16K: build\MSX1TEST16K.ROM (16384 bytes)
SUMA16K: $DD7F
GUARD16K: $DD7F  OK
ROM16P: build\MSX1TEST16_32K.ROM (32768 bytes, mitad superior $FF)
```

## Validar

Con `emu198x-msx` instalado en `tools/emu198x-msx/`:

```bash
python validation/run_all.py
```

La validación comprueba:

- compilación y checksums de las dos variantes;
- secuencia completa con las 13 pruebas reales en `PASO` en una máquina de 16 KB (variantes de 32 KB y de 16 KB);
- secuencia completa en una máquina de 32 KB, con `RAM: 32K SLOT 0` (variantes de 32 KB y de 16 KB);
- secuencia completa en una máquina de 64 KB, con `RAM: 64K SLOT 1` (variantes de 32 KB y de 16 KB);
- fallo fatal inyectado en RAM (detalle y parada) en ambas variantes;
- fallo fatal inyectado en la mitad baja de una máquina de 64 KB (dirección `$0300`) en ambas variantes;
- fallo no fatal inyectado en joystick (detalle, continuación e informe con fallo) en ambas variantes;
- omisión por dependencia (PSG falla → joystick `OMITIDO`) en ambas variantes;
- fallo fatal de VRAM inyectado de forma sintética (detalle con bus `B14`) en ambas variantes;
- captura de audio y tono de 440 Hz en ambas variantes;
- capturas en `docs/img/`, incluidas `19`–`28` de la variante de 16 KB y su comprobación cruzada.

La metodología completa de los tres emuladores, con modelos, rutas, SHA-1,
tiempos de captura y resultados esperados, está en
[`validation/README.md`](validation/README.md). La comprobación de openMSX 22.0
se automatiza con:

```bash
python validation/openmsx22_check.py
```

La comprobación de blueMSX 2.8.2 es manual; el procedimiento paso a paso está
en la misma guía.

También se puede ejecutar el emulador a mano:

```bash
tools/emu198x-msx/emu198x-msx.exe --bios build/MSX1TEST32K.ROM \
    --headless --frames 600 --screenshot build/final.png
```

## Comprobación cruzada en emuladores

Además de la validación automática, las **dos variantes** se ejecutaron en **openMSX 22.0** y **blueMSX 2.8.2** con configuraciones de **16, 32 y 64 KB**. En las 18 combinaciones (dos variantes × tres emuladores × tres tamaños) el resultado fue el mismo: **13 pruebas reales en `PASO`, 0 falladas, 0 omitidas** e informe `TODO OK - EQUIPO CORRECTO`.

Variante de 32 KB:

| Emulador | Versión | Modelo | RAM | Informe | Evidencia |
|---|---|---:|---:|---|---|
| emu198x-msx | 0.48.5 | Sony HB-10P | 16 KB | `RAM: 16K SLOT 0` | `docs/img/04_informe_todo_ok.png` |
| emu198x-msx | 0.48.5 | Yamaha CX5M | 32 KB | `RAM: 32K SLOT 0` | validación automática |
| emu198x-msx | 0.48.5 | Mitsubishi ML-F80 | 64 KB | `RAM: 64K SLOT 1` | `docs/img/11_informe_64k.png` |
| openMSX | 22.0 | Philips VG 8000/00 | 16 KB | `RAM: 16K SLOT 0` | `docs/img/14_openmsx_16k.png` |
| openMSX | 22.0 | Yamaha CX5M | 32 KB | `RAM: 32K SLOT 0` | `docs/img/15_openmsx_32k.png` |
| openMSX | 22.0 | Mitsubishi ML-F80 | 64 KB | `RAM: 64K SLOT 1` | `docs/img/13_openmsx_64k.png` |
| blueMSX | 2.8.2 | Philips VG-8000 | 16 KB | `RAM: 16K SLOT 0` | `docs/img/16_bluemsx_16k.png` |
| blueMSX | 2.8.2 | Yamaha CX5M-1 | 32 KB | `RAM: 32K SLOT 3` | `docs/img/17_bluemsx_32k.png` |
| blueMSX | 2.8.2 | Mitsubishi ML-F80 | 64 KB | `RAM: 64K SLOT 1` | `docs/img/18_bluemsx_64k.png` |

Variante de 16 KB:

| Emulador | Versión | Modelo | RAM | Informe | Evidencia |
|---|---|---:|---:|---|---|
| emu198x-msx | 0.48.5 | Sony HB-10P | 16 KB | `RAM: 16K SLOT 0` | `docs/img/20_16k_informe.png` |
| emu198x-msx | 0.48.5 | Yamaha CX5M | 32 KB | `RAM: 32K SLOT 0` | validación automática |
| emu198x-msx | 0.48.5 | Mitsubishi ML-F80 | 64 KB | `RAM: 64K SLOT 1` | `docs/img/21_16k_informe_64k.png` |
| openMSX | 22.0 | Philips VG 8000/00 | 16 KB | `RAM: 16K SLOT 0` | `docs/img/22_openmsx_16k_variant.png` |
| openMSX | 22.0 | Yamaha CX5M | 32 KB | `RAM: 32K SLOT 0` | `docs/img/23_openmsx_32k_variant.png` |
| openMSX | 22.0 | Mitsubishi ML-F80 | 64 KB | `RAM: 64K SLOT 1` | `docs/img/24_openmsx_64k_variant.png` |
| blueMSX | 2.8.2 | Philips VG-8000 | 16 KB | `RAM: 16K SLOT 0` | `docs/img/25_bluemsx_16k_variant.png` |
| blueMSX | 2.8.2 | Yamaha CX5M-1 | 32 KB | `RAM: 32K SLOT 3` | `docs/img/26_bluemsx_32k_variant.png` |
| blueMSX | 2.8.2 | Mitsubishi ML-F80 | 64 KB | `RAM: 64K SLOT 1` | `docs/img/27_bluemsx_64k_variant.png` |

En openMSX y blueMSX solo se sustituyó la BIOS de cada máquina por la ROM del tester; no se cambió el tamaño de RAM declarado por el modelo. En **openMSX 22.0** la **Sony HB-10P** pasó a declarar 64 KB con espejo de memoria, así que la configuración de 16 KB se probó con **Philips VG 8000/00** (16 KB en el slot 0); para 32 y 64 KB se usan **Yamaha CX5M** y **Mitsubishi ML-F80**. En blueMSX 2.8.2 la máquina `MSX - Sony HB-10P` también declara 64 KB en su `config.ini`, por lo que la configuración de 16 KB se probó con **Philips VG-8000**; para 32 y 64 KB se usan **Yamaha CX5M-1** y **Mitsubishi ML-F80**.

La **variante de 16 KB** se cargó en los emuladores con `MSX1TEST16_32K.ROM`, que conserva el checksum en `$3FFE-$3FFF` y rellena la mitad superior con `$FF`, porque openMSX, blueMSX y emu198x-msx esperan una BIOS de 32 KB. Las capturas `19`–`28` documentan esta variante, incluido el título `MSX1 HARDWARE TESTER 16K`.

## Estructura del proyecto

```text
src/
  msx1test.asm      vectores, tamaño 32K y checksum
  msx1test16.asm    vectores, tamaño 16K y checksum para 27C128
  hw.asm            arranque, detección de RAM, VDP, PSG, teclado, retardos
  tests.asm         las 14 pruebas, la rutina de 64K y el manejador de IRQ
  ui.asm            listado, celdas de estado, detalle, informe y motor
  data.asm          tablas de dependencias/fatal, textos y mensajes
  list.asm          listado y nombres (generado)
  font.asm          fuente 8x8 (generado)
tools/
  build.py          ensambla las dos variantes y parchea sus checksums
  make_font.py      regenera font.asm desde font8x8_basic
  make_list.py      regenera list.asm
  check_tone.py     analiza el WAV y mide el tono
  emu198x-msx/      emulador de la validación automática (no versionado)
  openmsx/          openMSX 22.0 para la comprobación cruzada (no versionado)
  blueMSX/          blueMSX 2.8.2 para la comprobación cruzada (no versionado)
validation/
  README.md         metodología reproducible de los tres emuladores
  openmsx22_check.py comprobación cruzada automática en openMSX 22.0
  all_pass.json     secuencia completa en 16 KB (32K)
  all_pass_32k.json secuencia completa en 32 KB (32K, Yamaha CX5M)
  all_pass_64k.json secuencia completa en 64 KB (32K, Mitsubishi ML-F80)
  16k_all_pass.json secuencia completa en 16 KB (16K)
  16k_all_pass_32k.json secuencia completa en 32 KB (16K)
  16k_all_pass_64k.json secuencia completa en 64 KB (16K)
  fault_ram.json    fallo fatal de RAM (32K)
  fault_ram64.json  fallo fatal en la mitad baja de 64 KB (32K)
  fault_joy.json    fallo no fatal de joystick (32K)
  fault_skip.json   omisión por dependencia (32K)
  fault_vram.json   fallo fatal de VRAM (32K, inyección sintética)
  16k_fault_*.json  los mismos fallos sobre la variante 16K
  run_all.py        validación completa de ambas variantes
docs/
  img/              capturas de evidencia
  audio/            tono de 440 Hz
build/
  MSX1TEST32K.ROM     ROM final de 32 KB
  MSX1TEST16K.ROM     ROM final de 16 KB para 27C128
  MSX1TEST16_32K.ROM  variante 16 KB rellenada para emuladores/27C256
```

## Documentación

- [`MANUAL.md`](MANUAL.md) — manual mínimo de usuario: grabación, uso y lectura de pantallas.
- [`DESARROLLO.md`](DESARROLLO.md) — documentación de desarrollo: arquitectura, mapa de memoria, pruebas, validación y limitaciones.
- [`CHANGELOG.md`](CHANGELOG.md) — cambios y versiones, de la más reciente a la más antigua.
- [`PLAN_DESARROLLO.md`](PLAN_DESARROLLO.md) — plan inicial y decisiones de análisis.

## Compatibilidad

Las **dos variantes** se han ejecutado en:

- **emu198x-msx 0.48.5** — base de pruebas de desarrollo y validación automática headless. Modelos usados: Sony HB-10P (16 KB), Yamaha CX5M (32 KB) y Mitsubishi ML-F80 (64 KB).
- **openMSX 22.0** — comprobación cruzada con Philips VG 8000/00 (16 KB), Yamaha CX5M (32 KB) y Mitsubishi ML-F80 (64 KB).
- **blueMSX 2.8.2** — comprobación cruzada con Philips VG-8000 (16 KB), Yamaha CX5M-1 (32 KB) y Mitsubishi ML-F80 (64 KB).

La variante de 16 KB se cargó en los tres emuladores como `MSX1TEST16_32K.ROM`, que conserva el checksum en `$3FFE-$3FFF` y rellena la mitad superior con `$FF`, porque esperan una BIOS de 32 KB. La validación automática del repositorio (`validation/run_all.py`) cubre las dos variantes sobre emu198x-msx. En las 18 combinaciones (dos variantes × tres emuladores × tres tamaños de RAM) el informe fue `TODO OK - EQUIPO CORRECTO`, con 13 pruebas en `PASO`, 0 falladas y 0 omitidas.

## Limitaciones conocidas

- **No probado en hardware real todavía.** La validación es en emulador: emu198x-msx 0.48.5, openMSX 22.0 y blueMSX 2.8.2, con las dos variantes y configuraciones de 16, 32 y 64 KB.
- **27C128 en zócalo de 32 KB:** el pin 27 es `/PGM` en el 27C128 y `A14` en el 27C256. Sin un adaptador que lleve `/PGM` y `VPP` a VCC, no se puede insertar directamente; para zócalos de 32 KB se recomienda la imagen rellenada en un 27C256.
- **Cobertura de RAM:** en una máquina de 64 KB se prueban 63 KB. Quedan fuera los 512 bytes iniciales (`$0000-$01FF`) y los 512 finales (`$FE00-$FFFF`), ocupados por la pila y el área de trabajo.
- **Detección de 64 KB:** se hace durante la prueba 03, después de verificar la mitad alta. Hasta ese momento el tester solo usa la RAM detectada al arrancar (16 KB o 32 KB).
- **Seguridad de la rutina de 64 KB:** la rutina se copia a `$F000`, dentro de la mitad alta ya verificada; no se ejecuta código desde RAM sin probar.
- La prueba de PSG lee registros del AY-3-8910. Si una máquina concreta tiene el PSG configurado solo para escritura, la prueba puede fallar aunque el sonido funcione; el fallo es no fatal.
- La prueba de teclado es pasiva: detecta filas atascadas o inestables, no requiere pulsar teclas. Un teclado ausente con las líneas flotando a `$00` puede marcar `FALLO`; es no fatal.
- La prueba de slots solo comprueba los 4 slots primarios y la RAM detectada; no analiza subslots ni mappers.
- **Configuraciones de los emuladores:** openMSX 22.0 cambió la Sony HB-10P a 64 KB, por lo que la prueba de 16 KB se hizo con Philips VG 8000/00 (16 KB en el slot 0). blueMSX 2.8.2 también declara 64 KB en `MSX - Sony HB-10P`; para 16 KB se usó Philips VG-8000. emu198x-msx usa Sony HB-10P para 16 KB.
- El checksum es una suma de 16 bits, no un CRC criptográfico.

## Licencia y créditos

- Código del tester: uso libre para diagnóstico y reparación; sin garantía.
- Fuente 8x8: `font8x8_basic`, de dominio público (Daniel Hepper / proyecto font8x8).
- Ensamblador: [asMSX](https://github.com/antoniovillena/asMSX) 1.2.0.
- Emulador de desarrollo: [emu198x](https://github.com/emu198x/emu198x).
- Comprobación cruzada: [openMSX 22.0](https://openmsx.org/) y [blueMSX 2.8.2](https://bluemsx.com/).
- Referencias técnicas: MSX Wiki, datasheets TMS9918A y AY-3-8910.

Las ROMs originales de BIOS/BASIC de MSX son propiedad de sus titulares; este proyecto no las incluye.
