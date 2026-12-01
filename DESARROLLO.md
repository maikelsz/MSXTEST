# MSX1 Hardware Tester 64K — Documentación de desarrollo

**Versión:** 1.2.0<br>
**Fecha:** 2026-12-01<br>
**Estado:** implementado, compilado y validado en emu198x-msx 0.48.5 con las variantes en español e inglés, de 32 KB y 16 KB, en 16, 32 y 64 KB; las variantes españolas se comprobaron también en openMSX 22.0 y blueMSX 2.8.2, y las inglesas en openMSX 22.0. Pendiente de prueba en hardware real.

---

## Contenido

- [1. Objetivo y alcance](#1-objetivo-y-alcance)
- [2. Arquitectura](#2-arquitectura)
  - [2.1 Organización del código](#21-organización-del-código)
  - [2.2 Secuencia de arranque](#22-secuencia-de-arranque)
- [3. Mapa de memoria](#3-mapa-de-memoria)
  - [3.1 ROM](#31-rom)
  - [3.2 Detección de RAM](#32-detección-de-ram)
  - [3.3 Área de trabajo](#33-área-de-trabajo)
- [4. Salida de vídeo](#4-salida-de-vídeo)
  - [4.1 Modo texto](#41-modo-texto)
  - [4.2 Rutinas auxiliares](#42-rutinas-auxiliares)
  - [4.3 Pantallas](#43-pantallas)
- [5. Motor de pruebas](#5-motor-de-pruebas)
  - [5.1 Estados](#51-estados)
  - [5.2 Bucle principal](#52-bucle-principal)
  - [5.3 Dependencias y fatalidad](#53-dependencias-y-fatalidad)
  - [5.4 Tiempos](#54-tiempos)
- [6. Pruebas](#6-pruebas)
  - [6.1 ROM / arranque](#61-rom--arranque)
  - [6.2 CPU Z80](#62-cpu-z80)
  - [6.3 RAM principal](#63-ram-principal)
  - [6.4 VDP presencia](#64-vdp-presencia)
  - [6.5 VRAM 16K](#65-vram-16k)
  - [6.6 VDP modo 0](#66-vdp-modo-0)
  - [6.7 VDP modo 2](#67-vdp-modo-2)
  - [6.8 VDP sprites](#68-vdp-sprites)
  - [6.9 VDP interrupción](#69-vdp-interrupción)
  - [6.10 PSG sonido](#610-psg-sonido)
  - [6.11 Teclado](#611-teclado)
  - [6.12 Joystick](#612-joystick)
  - [6.13 Slots / RAM](#613-slots--ram)
  - [6.14 Informe final](#614-informe-final)
- [7. PSG y audio](#7-psg-y-audio)
- [8. Compilación](#8-compilación)
  - [8.1 Ensamblador](#81-ensamblador)
  - [8.2 Script de build](#82-script-de-build)
  - [8.3 Generadores](#83-generadores)
- [9. Validación](#9-validación)
  - [9.1 Emuladores](#91-emuladores)
  - [9.2 Guiones de validación](#92-guiones-de-validación)
  - [9.3 Inyección de fallos](#93-inyección-de-fallos)
  - [9.4 Resultados esperados](#94-resultados-esperados)
  - [9.5 Comprobación del tono](#95-comprobación-del-tono)
  - [9.6 Validación completa](#96-validación-completa)
  - [9.7 Comprobación cruzada y metodología reproducible](#97-comprobación-cruzada-y-metodología-reproducible)
    - [9.7.1 emu198x-msx 0.48.5](#971-emu198x-msx-0485)
    - [9.7.2 openMSX 22.0](#972-openmsx-220)
    - [9.7.3 blueMSX 2.8.2](#973-bluemsx-282)
    - [9.7.4 Resultados y evidencias](#974-resultados-y-evidencias)
  - [9.8 Evidencias](#98-evidencias)
  - [9.9 Variante de 16 KB](#99-variante-de-16-kb)
- [10. Limitaciones y consideraciones para hardware real](#10-limitaciones-y-consideraciones-para-hardware-real)
- [11. Posibles mejoras](#11-posibles-mejoras)
- [12. Referencias](#12-referencias)

---

## 1. Objetivo y alcance

El proyecto implementa una ROM de diagnóstico para **MSX1** que sustituye por completo a la ROM principal (BIOS + BASIC). La ROM:

- se distribuye en **dos idiomas** (español e inglés) y **dos tamaños** equivalentes: **32 KB** en `$0000-$7FFF` (EPROM 27C256/27256) y **16 KB** en `$0000-$3FFF` (EPROM 27C128);
- arranca sin BIOS, sin BASIC y sin teclado;
- detecta y prueba la RAM principal de **16, 32 o 64 KB**;
- ejecuta **13 pruebas reales** y una pantalla final de informe;
- muestra el listado completo antes de empezar y actualiza cada estado;
- respeta dependencias entre pruebas;
- detiene el equipo con detalle en los fallos fatales;
- continúa tras los fallos no fatales;
- deja el sistema detenido al terminar, sin volver a BASIC.

El objetivo es servir como herramienta de diagnóstico y reparación, no como BIOS de uso diario.

---

## 2. Arquitectura

### 2.1 Organización del código

| Archivo | Contenido |
|---|---|
| `src/msx1test.asm` | Punto de entrada español de 32 KB, vectores de reset/IRQ/NMI, tamaño de 32K y reserva del checksum. |
| `src/msx1test16.asm` | Punto de entrada español de 16 KB para 27C128: mismo código, tamaño de 16K y checksum en `$3FFE-$3FFF`. |
| `src/msx1test_en.asm` | Punto de entrada inglés de 32 KB: igual que `msx1test.asm` con `ROM_EN=1`. |
| `src/msx1test16_en.asm` | Punto de entrada inglés de 16 KB: igual que `msx1test16.asm` con `ROM_EN=1`. |
| `src/hw.asm` | Arranque, detección de RAM, configuración del PPI, rutinas VDP, PSG, joystick, impresión y retardos. |
| `src/tests.asm` | Las 14 rutinas de prueba, la rutina de comprobación de 64 KB y el manejador de interrupción del VDP. |
| `src/ui.asm` | Listado, celdas de estado, pantalla de detalle, informe final y bucle principal. |
| `src/data.asm` | Tablas de dependencias/fatalidad, textos ES/EN, mensajes, pistas y datos del VDP. |
| `src/list.asm` | Nombres y líneas del listado en español e inglés. Generado por `tools/make_list.py`. |
| `src/font.asm` | Fuente 8×8 para ASCII `$20-$7F`. Generada por `tools/make_font.py`. |
| `tools/build.py` | Ensambla las cuatro variantes (ES/EN × 32/16 KB), rellena cada una hasta su tamaño, calcula y verifica sus checksums; genera también las dos imágenes de 16 KB rellenadas a 32 KB. |
| `tools/check_tone.py` | Analiza un WAV y mide la frecuencia del tono del PSG. |
| `validation/run_all.py` | Validación completa y reproducible en emulador. |
| `validation/*.json` | Guiones de ejecución, capturas e inyección de fallos. |

### 2.2 Secuencia de arranque

1. `DI` y `SP=$FFFF` (pila provisional; todavía no se usa `CALL`).
2. Configuración del PPI 8255: puerto A salida (registro de slots), puerto B entrada (teclado), puerto C salida. Se escribe `$82` en `$AB`.
3. Se ponen las cuatro páginas en el slot 0 para que la ROM siga visible.
4. Detección de RAM:
   - se prueba `$C000-$FFFF` en los cuatro slots primarios;
   - si hay RAM en página 3, se mapean las páginas 2 y 3 al mismo slot y se comprueba si también responde `$8000`;
   - si no hay RAM en página 3, se prueba `$8000-$BFFF` en los cuatro slots;
   - si no se encuentra RAM, se salta a `NO_RAM`.
5. Con RAM válida se coloca la pila en `RAMTOP`, se fija `IX=RAMTOP-$100` y se rellena el área de trabajo.
6. `IM 1`, inicialización del VDP en modo texto y salto a `MAIN`.
7. Durante la prueba 03, si la máquina arrancó como 32 KB, se ejecuta la comprobación de 64 KB; si tiene 64 KB, se actualizan `WS_RAMSIZE`, `WS_RAMBOT` y `WS_RAMTOP` antes de continuar.

`NO_RAM` es una ruta de emergencia que **no usa pila ni `CALL`**: inicializa el VDP, copia la fuente, escribe `NO SE DETECTA RAM - SISTEMA BLOQUEADO` y queda en `HALT`.

---

## 3. Mapa de memoria

### 3.1 ROM

La variante de 32 KB se mapea en `$0000-$7FFF`:

| Rango | Uso |
|---|---|
| `$0000-$0002` | `JP INIT` (firma `$C3` que comprueba la prueba de slots). |
| `$0003-$0037` | Relleno. |
| `$0038-$003A` | `JP IRQ_HANDLER`. |
| `$003B-$0065` | Relleno. |
| `$0066` | `RETN` (NMI). |
| `$0067-$00FF` | Relleno. |
| `$0100-$1AFD` | Código, tablas, textos y fuente (aprox.; depende del build). |
| `$1AFE-$7FFD` | Relleno a `$00`. |
| `$7FFE-$7FFF` | Checksum de 16 bits little-endian. |

La variante de 16 KB se mapea en `$0000-$3FFF`:

| Rango | Uso |
|---|---|
| `$0000-$0002` | `JP INIT`. |
| `$0003-$0037` | Relleno. |
| `$0038-$003A` | `JP IRQ_HANDLER`. |
| `$003B-$0065` | Relleno. |
| `$0066` | `RETN` (NMI). |
| `$0067-$00FF` | Relleno. |
| `$0100-$1AFD` | Mismo código, tablas, textos y fuente que la variante de 32 KB. |
| `$1AFE-$3FFD` | Relleno a `$00`. |
| `$3FFE-$3FFF` | Checksum de 16 bits little-endian. |

El código es común a los dos idiomas; solo cambian las tablas de textos y nombres del listado. En español la fuente `FONT` empieza en `$17FE` y el código termina en `$1AFE`; en inglés empieza en `$179D` y termina en `$1A9D`, unas decenas de bytes antes. La variante de 32 KB deja unos 25,2 KB libres antes del checksum; la de 16 KB, unos 9,2 KB. También cambian el tamaño de la imagen, la posición del checksum y los textos de título/versión (`32K` o `16K`).

### 3.2 Detección de RAM

| Caso | Rango | Pila | IX | `WS_RAMSIZE` | Cuándo |
|---|---|---|---|---|---|
| 32 KB | `$8000-$FFFF` | `$FFFF` | `$FEFF` | 32 | Arranque. |
| 16 KB altos | `$C000-$FFFF` | `$FFFF` | `$FEFF` | 16 | Arranque. |
| 16 KB bajos | `$8000-$BFFF` | `$BFFF` | `$BEFF` | 16 | Arranque. |
| 64 KB | `$0000-$FFFF` | `$FFFF` | `$FEFF` | 64 | Prueba 03, tras verificar la mitad alta. |
| Sin RAM | — | — | — | — | Arranque. |

La detección inicial usa los patrones `$55`/`$AA` y una comprobación de pila (`PUSH`/`POP`). El modelo Sony HB-10P entra por el caso de 16 KB altos, con `IX=$FEFF`; el Yamaha CX5M entra por 32 KB y el Mitsubishi ML-F80 se detecta como 32 KB y se amplía a 64 KB durante la prueba 03.

**Estrategia de 64 KB.** La ROM ocupa las páginas 0 y 1, así que la mitad baja no se puede probar directamente. El orden es deliberadamente conservador:

1. La prueba 03 verifica primero la mitad alta (`$8200-$FDFF` en un equipo de 32/64 KB) con cuatro patrones y líneas de dirección.
2. Solo si esa fase pasa, `RAM64_CHECK` copia `RAM64_CODE` a `$F000`, zona que acaba de ser verificada. Nunca se copia código a RAM sin probar.
3. La rutina mapea las cuatro páginas al slot de RAM y comprueba firmas en `$0000`/`$0001` y `$7FFE`/`$7FFF`.
4. Si las firmas pasan, marca `WS_RAMSIZE=64`, `WS_RAMBOT=$0000`, `WS_RAMTOP=$FFFF` y prueba `$0200-$81FF` con los cuatro patrones y la prueba `L XOR H`.
5. Restaura las páginas 0–1 al slot 0 y devuelve `A=0` (64 KB OK), `A=1` (fallo) o `A=2` (no hay 64 KB).

En un equipo de 16 KB no se intenta la fase de 64 KB. En uno de 32 KB, la firma de `$0000` falla y la rutina devuelve `A=2`, por lo que el informe sigue mostrando 32 KB. La cobertura total en 64 KB es de **63 KB** (`$0200-$FDFF`): quedan fuera `$0000-$01FF` (margen de seguridad) y `$FE00-$FFFF` (pila y área de trabajo).

### 3.3 Área de trabajo

`IX` apunta al inicio de la tabla de estados. Los desplazamientos son fijos:

| Offset | Símbolo | Bytes | Uso |
|---:|---|---:|---|
| 0 | `WS_STATUS` | 14 | Estado de cada prueba (0–4). |
| 14 | `WS_CUR` | 1 | Prueba actual. |
| 15 | `WS_ERR` | 1 | Código de fallo. |
| 16 | `WS_RAMBOT` | 2 | Inicio de la RAM detectada. |
| 18 | `WS_RAMTOP` | 2 | Fin de la RAM detectada. |
| 20 | `WS_RAMSLOT` | 1 | Slot de la RAM detectada. |
| 21 | `WS_IRQCNT` | 1 | Contador de IRQ del VDP. |
| 22 | `WS_TMP` | 1 | Temporal. |
| 24 | `WS_ADDR` | 2 | Dirección del fallo. |
| 26 | `WS_EXP` | 1 | Valor esperado. |
| 27 | `WS_ACT` | 1 | Valor leído. |
| 28 | `WS_SLOTS` | 1 | Máscara de slots con RAM. |
| 29 | `WS_RAMSIZE` | 1 | RAM detectada en KB. |
| 30 | `WS_PASS` | 1 | Contador de pruebas `PASO`. |
| 31 | `WS_FAIL` | 1 | Contador de pruebas `FALLO`. |
| 32 | `WS_SKIP` | 1 | Contador de pruebas `OMITIDO`. |
| 33 | `WS_FATAL` | 1 | 1 si el fallo actual es fatal. |
| 34 | `WS_START` | 2 | Reservado. |
| 36 | `WS_LEN` | 2 | Reservado. |
| 40 | `WS_KB` | 9 | Primera lectura de la matriz de teclado. |
| 49 | `WS_KB2` | 9 | Segunda lectura de la matriz. |

Con `IX=$FEFF` (casos de 16 KB altos, 32 KB y 64 KB), la tabla de estados ocupa `$FEFF-$FF0C` y los contadores quedan en `$FF1D-$FF20`. La validación lee 40 bytes desde `$FEFF` para comprobar estados y contadores. En 64 KB, `WS_RAMBOT`/`WS_RAMTOP` pasan a `$0000`/`$FFFF`, pero `IX` y la pila siguen en `$FEFF`/`$FFFF`.

---

## 4. Salida de vídeo

### 4.1 Modo texto

El VDP se inicializa en modo texto de 40×24 con estos registros:

| Registro | Valor | Función |
|---|---:|---|
| R0 | `$00` | Modo texto, sin ajustes extra. |
| R1 | `$D0` | 16 KB VRAM, display activo, IRQ de VBlank activa. |
| R2 | `$06` | Tabla de nombres en `$1800`. |
| R3 | `$80` | Tabla de colores en `$2000`. |
| R4 | `$00` | Tabla de patrones en `$0000`. |
| R5 | `$36` | Atributos de sprites en `$1B00`. |
| R6 | `$07` | Patrones de sprites en `$3800`. |
| R7 | `$F4` | Color de fondo y borde. |

Mapa de VRAM usado:

| Rango | Uso |
|---|---|
| `$0000-$00FF` | Patrones del sistema (no se usan para texto). |
| `$0100-$03FF` | Fuente 8×8, 96 caracteres ASCII `$20-$7F`. |
| `$1800-$1BBF` | Tabla de nombres (40×24). |
| `$1B00-$1B7F` | Atributos de sprites (prueba de sprites). |
| `$2000-$2027` | Tabla de colores (40 bytes). |
| `$3800-$3FFF` | Patrones de sprites (prueba de sprites). |

La fuente es `font8x8_basic` (dominio público), con el orden de bits invertido para que el bit 7 sea el píxel izquierdo. Se copia a `$0100` en cada redibujado completo.

### 4.2 Rutinas auxiliares

| Rutina | Entrada | Función |
|---|---|---|
| `VDP_SET_WRITE` | `HL` = dirección VRAM | Prepara escritura. |
| `VDP_SET_READ` | `HL` = dirección VRAM | Prepara lectura. |
| `FILL_VRAM` | `HL`, `BC`, `A` | Rellena VRAM con un valor. |
| `COPY_VRAM` | `HL` origen, `DE` destino, `BC` bytes | Copia ROM → VRAM. |
| `PRINT_AT` | `HL` VRAM, `DE` cadena ASCIIZ | Escribe una cadena en una posición. |
| `PUTSTR` | `HL` cadena | Escribe en la posición actual. |
| `ROWADDR` | `A` = fila 0–23 | Devuelve `HL=$1800+fila*40`. |
| `PRINT_DEC2` | `A` = 0–99 | Escribe dos dígitos decimales. |
| `PRINT_HEX2/4` | `A` / `HL` | Escribe 2 o 4 dígitos hexadecimales. |
| `PRINT_BIN` | `HL` = valor, `B` = bits (1–16) | Escribe el valor en binario, de MSB a LSB, en grupos de 4 bits. |

### 4.3 Pantallas

**Listado** (`DRAW_SCREEN`):

- título en la fila 0, columna 8;
- cabecera `PRUEBA` / `RESULTADO` en la fila 1;
- 14 líneas de prueba en las filas 3–16;
- estado en la columna 30 de cada línea;
- progreso en la fila 18: `PROGRESO: nn/14  FALLOS: nn`;
- pie en la fila 20 y versión en la 22.

**Detalle de fallo** (`SHOW_DETAIL`):

- título `FALLO DETECTADO`;
- prueba, código, dirección, esperado y leído;
- en fallos de RAM (prueba 03) y VRAM (prueba 05), la dirección incluye el bus en binario (`B16` para los 16 bits de RAM y `B14` para los 14 bits de VRAM) y los valores esperado/leído incluyen su byte en binario (`B8`), agrupados en nibbles; los fallos de la mitad baja de 64 KB también usan `B16`;
- causa probable (tabla `HINT_TABLE`);
- RAM detectada y slot;
- aviso de anotar código y dirección;
- `CONTINUANDO EN 3 SEGUNDOS...` si es no fatal, o `FALLO FATAL - SISTEMA DETENIDO` y `HALT` si es fatal.

**Informe final** (`SHOW_REPORT`):

- total, pasadas, falladas y omitidas;
- resultado global (`TODO OK - EQUIPO CORRECTO` o `HAY FALLOS - REVISAR`);
- lista de pruebas falladas (hasta 4; después `Y MAS PRUEBAS...`);
- RAM detectada y slot;
- `FIN DEL TEST - SISTEMA DETENIDO` y `HALT`.

---

## 5. Motor de pruebas

### 5.1 Estados

| Valor | Estado | Significado |
|---:|---|---|
| 0 | `ESPERA` | Pendiente. |
| 1 | `CURSO` | En ejecución. |
| 2 | `PASO` | Correcta. |
| 3 | `FALLO` | Falló. |
| 4 | `OMITIDO` | No ejecutada por dependencia. |

### 5.2 Bucle principal

```text
DRAW_SCREEN
esperar 60 tramas
para i = 0..13:
    marcar i como CURSO
    si alguna dependencia de i no está PASO:
        marcar i como OMITIDO
        redibujar lista
        continuar
    ejecutar TEST_TABLE[i]
    si A = 0:
        marcar i como PASO
        redibujar lista
    si A = 1:
        marcar i como FALLO
        redibujar lista
        SHOW_DETAIL(i, FATAL_TABLE[i])
        si es fatal: HALT
        si no: esperar 3 s, redibujar lista
mostrar informe final
```

La prueba 14 (`T13_FINAL`) espera 120 tramas y salta directamente a `SHOW_REPORT`; por eso el estado 13 queda en `CURSO` mientras se muestra el informe. Los contadores del informe suman las 13 pruebas reales (la 14 es el propio informe).

### 5.3 Dependencias y fatalidad

La tabla `PREREQ_TABLE` usa una máscara de 16 bits: el bit `n` exige que la prueba `n` esté en `PASO`. La tabla `FATAL_TABLE` marca los fallos que detienen el equipo.

| # | Prueba | Máscara | Depende de | Fatal |
|---:|---|---:|---|---|
| 0 | ROM / arranque | `$0000` | — | Sí |
| 1 | CPU Z80 | `$0001` | 0 | Sí |
| 2 | RAM principal | `$0003` | 0, 1 | Sí |
| 3 | VDP presencia | `$0003` | 0, 1 | Sí |
| 4 | VRAM 16K | `$000B` | 0, 1, 3 | Sí |
| 5 | VDP modo 0 | `$001B` | 0, 1, 3, 4 | No |
| 6 | VDP modo 2 | `$001B` | 0, 1, 3, 4 | No |
| 7 | VDP sprites | `$001B` | 0, 1, 3, 4 | No |
| 8 | VDP interrupción | `$000B` | 0, 1, 3 | No |
| 9 | PSG sonido | `$0003` | 0, 1 | No |
| 10 | Teclado | `$0003` | 0, 1 | No |
| 11 | Joystick | `$0203` | 0, 1, 9 | No |
| 12 | Slots / RAM | `$0007` | 0, 1, 2 | No |
| 13 | Informe final | `$0000` | — | No |

La comprobación recorre los 14 bits y exige `estado == 2` para cada dependencia. Si alguna no pasó, la prueba se marca `OMITIDO` sin ejecutarse.

### 5.4 Tiempos

| Acción | Duración |
|---|---|
| Listado inicial antes de la primera prueba | 60 tramas (~1 s a 60 Hz). |
| Detalle de fallo no fatal | ~3 s (`DELAY_LONG`, bucle software). |
| Espera antes del informe | 120 tramas (~2 s). |
| Secuencia completa en emulador, 16/32 KB | 600 tramas (~10 s). |
| Secuencia completa en emulador, 64 KB | 1800 tramas (~30 s). |

---

## 6. Pruebas

| # | Prueba | Método | Códigos de fallo | Fatal |
|---:|---|---|---|---|
| 0 | ROM / arranque | Suma de `$0000-$7FFD` y comparación con `$7FFE-$7FFF`. | 1 | Sí |
| 1 | CPU Z80 | 18 subpruebas de instrucciones, flags, pila y registros alternativos. | 1–18 | Sí |
| 2 | RAM principal | Fase alta con patrones `$55`, `$AA`, `$00`, `$FF` y líneas de dirección; si pasa, comprobación y fase baja de 64 KB. | 1–5 | Sí |
| 3 | VDP presencia | Espera del cambio 0→1 del flag de VBlank. | 1 | Sí |
| 4 | VRAM 16K | Escritura/lectura de 16 KB con patrón `L XOR H`. | 1 | Sí |
| 5 | VDP modo 0 | Nombre, color, patrón y última celda de la tabla de nombres. | 1–2 | No |
| 6 | VDP modo 2 | Bancos `$0000`, `$0800`, `$1000`, `$1800`, `$2000`. | 1 | No |
| 7 | VDP sprites | Atributos de dos sprites y colisión. | 1–2 | No |
| 8 | VDP interrupción | Cuenta IRQ con `IM 1` y `EI`. | 1 | No |
| 9 | PSG sonido | Lectura/escritura de registros y tono de 440 Hz. | 1–5 | No |
| 10 | Teclado | Dos lecturas de las 9 filas; detecta filas a `$00` o inestables. | 1 | No |
| 11 | Joystick | Dos lecturas de cada puerto; exige estabilidad y valor distinto de cero. | 1 | No |
| 12 | Slots / RAM | Firma de ROM, registro `$A8` y RAM en los 4 slots. | 1–3 | No |
| 13 | Informe final | Espera y muestra el resumen. | — | — |

### 6.1 ROM / arranque

Suma todos los bytes de `$0000-$7FFD` (variante de 32 KB) o `$0000-$3FFD` (variante de 16 KB) en un acumulador de 16 bits y compara con el valor guardado en `$7FFE-$7FFF` o `$3FFE-$3FFF`, respectivamente. En caso de fallo, la dirección mostrada es `$7FFE`/`$3FFE`, el esperado es el byte bajo guardado y el leído es el byte bajo calculado.

### 6.2 CPU Z80

Cada subprueba incrementa el código de error. Un fallo aquí suele indicar CPU defectuosa o un problema grave de bus.

| Código | Subprueba |
|---:|---|
| 1 | `LD` / `CP` inmediato |
| 2 | `ADD A,n` |
| 3 | `ADC A,0` con carry |
| 4 | `SBC A,n` |
| 5 | `ADD HL,DE` (16 bits) |
| 6 | `DJNZ` |
| 7 | `SET` / `BIT` / `RES` |
| 8 | `RLCA` |
| 9 | `RRCA` |
| 10 | `PUSH` / `POP HL` |
| 11 | `PUSH` / `POP IY` |
| 12 | `NEG` |
| 13 | `DAA` |
| 14 | `EXX` |
| 15 | `EX AF,AF'` |
| 16 | `INC HL` con desbordamiento de 16 bits |
| 17 | `CPL` |
| 18 | `SRL` / `SLA` |

### 6.3 RAM principal

Recorre la RAM detectada (`WS_RAMBOT`–`WS_RAMTOP`) con cuatro patrones y una prueba de líneas de dirección (`valor = L XOR H`). Guarda la dirección del fallo y los valores esperado/leído. Códigos: 1 = `$55`, 2 = `$AA`, 3 = `$00`, 4 = `$FF`, 5 = líneas de dirección.

En un equipo de 32 KB, tras la fase alta se llama a `RAM64_CHECK`. La rutina se copia a `$F000`, mapea las cuatro páginas al slot de RAM y comprueba las firmas de `$0000`/`$0001` y `$7FFE`/`$7FFF`. Si existen, actualiza el tamaño a 64 KB y prueba `$0200-$81FF` con los mismos cuatro patrones y la prueba de direcciones. Si no existen, devuelve `A=2` y el tamaño se queda en 32 KB. En 16 KB no se ejecuta. La fase baja cubre 32 KB y la alta 31 KB, lo que da **63 KB de cobertura** en total; quedan fuera los 512 bytes iniciales y los 512 finales.

### 6.4 VDP presencia

Espera a que el bit 7 del registro de estado (`$99`) pase de 0 a 1. Si no ocurre dentro del timeout, falla con dirección `$0099`, esperado `$80` y leído `$00`.

### 6.5 VRAM 16K

Escribe los 16 KB de VRAM con el patrón `L XOR H` y los relee. En caso de fallo, la dirección es una dirección de VRAM y se muestran esperado/leído.

### 6.6 VDP modo 0

Inicializa el modo texto, escribe la letra `A` en `$1B25`, copia su patrón a `$0208`, fija el color `$F4` en `$2041` y comprueba nombre, color y los 8 bytes del patrón. También comprueba la última celda de la tabla de nombres (`$1BBF`). Código 1 = nombre/color/última celda; código 2 = patrón.

### 6.7 VDP modo 2

Inicializa el modo gráfico 2 y escribe valores distintos en los cinco bancos de VRAM (`$0000`, `$0800`, `$1000`, `$1800`, `$2000`). Los relee y compara. La dirección mostrada identifica el banco que falla.

### 6.8 VDP sprites

Activa el modo gráfico 2 con sprites, escribe dos sprites en `$1B00` (posición 100,100 y patrón 0), rellena el patrón `$3800` con `$FF` y espera el flag de colisión (bit 5 del registro de estado). Código 1 = atributo incorrecto; código 2 = no hubo colisión.

### 6.9 VDP interrupción

Activa la interrupción de VBlank (`R1=$F0`), ejecuta `EI` y espera a que el manejador incremente `WS_IRQCNT`. Si no llega ninguna, falla con dirección `$0038`, esperado 1 y leído 0. Después restaura `R1=$D0`.

### 6.10 PSG sonido

Comprueba lectura/escritura de los registros 0, 1, 7 y 8 del AY-3-8910:

| Código | Comprobación |
|---:|---|
| 1 | Registro 0 con `$55`. |
| 2 | Registro 0 con `$AA`. |
| 3 | Registro 1 con `$0C` (4 bits). |
| 4 | Registro 7 (mezclador). |
| 5 | Registro 8 con `$0C` (volumen). |

Después genera un tono de 440 Hz durante 60 tramas y silencia. Si el PSG de una máquina es solo de escritura, la prueba puede fallar aunque el sonido funcione; el fallo es no fatal.

### 6.11 Teclado

Lee dos veces las 9 filas de la matriz (`$AA` = fila, `$A9` = columnas) y compara. Falla si una fila devuelve `$00` o cambia entre lecturas. La dirección mostrada es el número de fila (0–8), el esperado es `$FF` y el leído es el valor real. No requiere pulsar ninguna tecla.

### 6.12 Joystick

Selecciona cada puerto con el registro 15 del PSG (`$0F` para el puerto 1, `$4F` para el 2) y lee el registro 14. Cada puerto se lee dos veces; debe ser estable y distinto de `$00`. Si falla, la dirección es `$00A2`, el esperado `$FF` y el leído el valor real.

### 6.13 Slots / RAM

1. Comprueba que `$0000` contiene `$C3` (firma `JP`). Código 1 si no.
2. Recorre los cuatro slots primarios, mapea la página correspondiente, escribe el registro `$A8` y lo relee. Código 2 si no coincide.
3. Prueba la firma `$55`/`$AA` en `$C000` (16 KB altos/32 KB) o `$8000` (16 KB bajos) para cada slot y construye la máscara `WS_SLOTS`.
4. Si la RAM detectada es de 32 KB o 64 KB (`CP 16`), exige que su bit esté presente en la máscara. Código 3 si falta.
5. Restaura el registro de slots antes de volver; tanto 32 KB como 64 KB usan el camino de “ambas páginas”.

### 6.14 Informe final

Espera 120 tramas y muestra el informe. No genera fallo propio.

---

## 7. PSG y audio

- Puertos: `$A0` selecciona registro, `$A1` escribe dato, `$A2` lee dato.
- `PSG_WRITE` y `PSG_READ` implementan el protocolo.
- El tono usa el canal A: R0 = `$FE` (periodo 254), R1 = `$00`.
- Frecuencia teórica: `1 789 772 / 16 / 254 = 440,4 Hz`.
- R7 conserva los bits 6–7 (dirección de puertos) y fija el mezclador para tono A sin ruido.
- R8 = `$0C` (volumen).
- El tono dura 60 tramas (~1 s) y después se silencia.
- La lectura de registros del PSG no está garantizada en todos los clones; por eso la prueba es no fatal.

La captura de audio del emulador se analiza con autocorrelación, no con FFT directa, porque la captura del emulador aplica un gating que reparte la energía en bandas laterales. La medición obtenida es **440,37 Hz** (error 0,08 %).

---

## 8. Compilación

### 8.1 Ensamblador

Se usa **asMSX 1.2.0**. Hay cuatro fuentes de entrada, una por combinación de idioma y tamaño. El idioma se selecciona con `ROM_EN` (0 = español, 1 = inglés) y el tamaño con `ROM16K`:

```asm
; src/msx1test.asm (32K, español)
ROM_EN      .EQU 0
        .ORG $0000
        .SIZE 32
        JP INIT
```

```asm
; src/msx1test16.asm (16K, español)
ROM_EN      .EQU 0
ROM16K      .EQU 1
ROM_SUM_END .EQU $3FFE

        .ORG $0000
        .SIZE 16
        JP INIT
```

```asm
; src/msx1test_en.asm (32K, inglés)
ROM_EN      .EQU 1
        .ORG $0000
        .SIZE 32
        JP INIT
```

```asm
; src/msx1test16_en.asm (16K, inglés)
ROM_EN      .EQU 1
ROM16K      .EQU 1
ROM_SUM_END .EQU $3FFE

        .ORG $0000
        .SIZE 16
        JP INIT
```

Con `.SIZE 32` asMSX genera una imagen de 32 KB; con `.SIZE 16`, una de 16 KB. Los vectores se colocan en `$0038` (IRQ) y `$0066` (NMI), y el código empieza en `$0100`. El resto del código es común: `tests.asm` usa `ROM_SUM_END`/`ROM_SUM_LO`/`ROM_SUM_HI`, `data.asm` elige los textos con `IF (ROM_EN)` y el título/versión con `IF (ROM16K)`, y `list.asm` contiene las dos tablas de nombres.

> asMSX procesa los `.INCLUDE` aunque estén dentro de un `IF` falso. Por eso los textos y las tablas bilingües se mantienen en un único archivo incluido (`data.asm` y `list.asm`) y la selección se hace con `IF (ROM_EN)` dentro de ellos, no duplicando archivos completos.

Particularidades de sintaxis usadas:

- operandos indexados con corchetes: `LD [IX+0],A`;
- caracteres como hexadecimal: `$30`, `$4B`;
- salto indirecto: `JP [HL]`;
- saltos largos con `JP`, no `JR`, cuando el destino está lejos.

### 8.2 Script de build

`tools/build.py`:

1. ejecuta `tools/asmsx.exe` sobre las cuatro fuentes de entrada (`msx1test.asm`, `msx1test16.asm`, `msx1test_en.asm`, `msx1test16_en.asm`) desde la raíz;
2. lee los cuatro `.z80` generados;
3. rellena cada imagen hasta 32 768 o 16 384 bytes, respectivamente;
4. calcula la suma de `$0000-$7FFD` (32K) o `$0000-$3FFD` (16K);
5. escribe el resultado little-endian en `$7FFE-$7FFF` o `$3FFE-$3FFF`;
6. verifica las sumas y escribe `build/MSX1TEST32K_es.ROM`, `build/MSX1TEST16K_es.ROM`, `build/MSX1TEST32K_en.ROM` y `build/MSX1TEST16K_en.ROM`;
7. genera `build/MSX1TEST16_32K_es.ROM` y `build/MSX1TEST16_32K_en.ROM` con la variante de 16 KB y la mitad superior a `$FF`, para emuladores que exigen 32 KB y para 27C256.

Salida actual:

```text
ROM32K-ES: build\MSX1TEST32K_es.ROM (32768 bytes)
SUMA32K-ES: $DE7B
GUARD32K-ES: $DE7B  OK
ROM16K-ES: build\MSX1TEST16K_es.ROM (16384 bytes)
SUMA16K-ES: $DD7F
GUARD16K-ES: $DD7F  OK
ROM32K-EN: build\MSX1TEST32K_en.ROM (32768 bytes)
SUMA32K-EN: $BDF0
GUARD32K-EN: $BDF0  OK
ROM16K-EN: build\MSX1TEST16K_en.ROM (16384 bytes)
SUMA16K-EN: $BCF4
GUARD16K-EN: $BCF4  OK
ROM16P-16K-ES: build\MSX1TEST16_32K_es.ROM (32768 bytes, mitad superior $FF)
ROM16P-16K-EN: build\MSX1TEST16_32K_en.ROM (32768 bytes, mitad superior $FF)
```

SHA-256 de las imágenes actuales:

```text
32K-ES: DC338C762F1D561EC7032A326FADE7020331DB4F6EF303A9690D1B049BE73611
16K-ES: 9EF9EE4D5D853033F492B32831F183B1EA87EAA12F6E9A3F737E7E5E1BD50E5C
32K-EN: EAA00FFD92448A0542AD04DFD453B6902E97CB5EB89BBA38F0ABA23A358059FF
16K-EN: 17FDF0E70441E24D5DC62EACE7ABF07DEBF72C1310BABFD1B8391BDD70AC52BC
```

### 8.3 Generadores

- `tools/make_font.py`: convierte `font8x8_basic.h` en `src/font.asm`, invirtiendo el orden de bits.
- `tools/make_list.py`: genera `src/list.asm` con las líneas y nombres del listado en español e inglés. Cada tabla queda bajo `IF (ROM_EN)`; las líneas tienen 30 caracteres para que la palabra de estado empiece en la columna 30.

---

## 9. Validación

### 9.1 Emuladores

La base de pruebas de desarrollo es **emu198x-msx 0.48.5**. Se usan tres modelos:

- **Sony HB-10P**: 16 KB de RAM en el slot 0 (`$C000-$FFFF`), VDP TMS9918 y PSG AY-3-8910.
- **Yamaha CX5M**: 32 KB de RAM; sirve para comprobar que la fase de 64 KB se descarta correctamente.
- **Mitsubishi ML-F80**: 64 KB de RAM; sirve para comprobar la detección y la fase baja.

Las variantes de 16 KB se ejecutan con `build/MSX1TEST16_32K_es.ROM` o `build/MSX1TEST16_32K_en.ROM`, porque emu198x-msx exige una BIOS de 32 KB; las imágenes conservan el checksum en `$3FFE-$3FFF` y rellenan la mitad superior con `$FF`. El emulador se ejecuta en modo headless y acepta guiones JSON. Las variantes españolas se comprobaron también en **openMSX 22.0** y **blueMSX 2.8.2**, y las inglesas en **openMSX 22.0** (ver [9.7](#97-comprobación-cruzada-y-metodología-reproducible)): todas arrancan y ejecutan la secuencia completa con 16, 32 y 64 KB. La validación automática del repositorio cubre las cuatro variantes sobre emu198x-msx por su soporte de guiones y capturas.

Comandos habituales:

```bash
# Secuencia completa en 16 KB con capturas (español)
tools/emu198x-msx/emu198x-msx.exe --bios build/MSX1TEST32K_es.ROM \
    --script validation/all_pass.json

# Secuencia completa en 16 KB con capturas (inglés)
tools/emu198x-msx/emu198x-msx.exe --bios build/MSX1TEST32K_en.ROM \
    --script validation/all_pass.json

# Secuencia completa en 64 KB
tools/emu198x-msx/emu198x-msx.exe --model mitsubishi-ml-f80 \
    --bios build/MSX1TEST32K_es.ROM --script validation/all_pass_64k.json

# Variante de 16 KB en una maquina de 16 KB
tools/emu198x-msx/emu198x-msx.exe --bios build/MSX1TEST16_32K_es.ROM \
    --script validation/16k_all_pass.json

# Ejecución simple
tools/emu198x-msx/emu198x-msx.exe --bios build/MSX1TEST32K_es.ROM \
    --headless --frames 600 --screenshot build/final.png

# Captura de audio
tools/emu198x-msx/emu198x-msx.exe --bios build/MSX1TEST32K_es.ROM \
    --headless --frames 600 --audio-capture docs/audio/tono_440.wav
```

`validation/run_all.py` reutiliza los mismos guiones para inglés y redirige sus capturas a `build/en_*`; publica el listado y el informe en `docs/img/29_en_lista.png` y `docs/img/30_en_informe.png`.

### 9.2 Guiones de validación

| Guion | Objetivo |
|---|---|
| `validation/all_pass.json` | Secuencia completa en 16 KB, capturas y estado final todo OK. |
| `validation/all_pass_32k.json` | Secuencia completa en 32 KB (Yamaha CX5M) e informe `RAM: 32K SLOT 0`. |
| `validation/all_pass_64k.json` | Secuencia completa en 64 KB (Mitsubishi ML-F80) e informe `RAM: 64K SLOT 1`. |
| `validation/fault_ram.json` | Fallo fatal de RAM inyectado. |
| `validation/fault_ram64.json` | Fallo fatal en la mitad baja de 64 KB, en `$0300`. |
| `validation/fault_joy.json` | Fallo no fatal de joystick y informe con fallo. |
| `validation/fault_skip.json` | PSG fallido → joystick `OMITIDO`. |
| `validation/fault_vram.json` | Fallo fatal de VRAM sintético con bus `B14`. |
| `validation/16k_all_pass.json` | Variante de 16 KB: secuencia completa en 16 KB, capturas y estado final. |
| `validation/16k_all_pass_32k.json` | Variante de 16 KB: secuencia completa en 32 KB (Yamaha CX5M). |
| `validation/16k_all_pass_64k.json` | Variante de 16 KB: secuencia completa en 64 KB (Mitsubishi ML-F80). |
| `validation/16k_fault_ram.json` | Variante de 16 KB: fallo fatal de RAM. |
| `validation/16k_fault_ram64.json` | Variante de 16 KB: fallo fatal en la mitad baja de 64 KB. |
| `validation/16k_fault_joy.json` | Variante de 16 KB: fallo no fatal de joystick. |
| `validation/16k_fault_skip.json` | Variante de 16 KB: PSG fallido → joystick `OMITIDO`. |
| `validation/16k_fault_vram.json` | Variante de 16 KB: fallo fatal de VRAM sintético. |

Los guiones son comunes a los dos idiomas: `validation/run_all.py` los ejecuta con la ROM `_es` o `_en` y, para inglés, cambia las rutas de captura a `build/en_*` sin modificar los JSON originales.

### 9.3 Inyección de fallos

El emulador no soporta `port_write` en el objetivo MSX, así que los fallos se inyectan escribiendo en la RAM de trabajo con `poke_byte` después de llegar a un punto conocido con `run_until_pc`.

| Punto | Dirección | Uso |
|---|---:|---|
| `T2_RAM` | `$0563` | Entrada de la prueba de RAM. |
| `RAM64_VERIFY` | `$F0DF` | Comparación de la fase baja de 64 KB. |
| `T4_R` | `$07C9` | Primera lectura del bucle de VRAM. |
| `T10_KEY` | `$0ADF` | Entrada de la prueba de teclado. |
| Lectura de joystick | `$0B63` | `LD A,(IX+$16)`, antes de comparar las dos lecturas del puerto 0. |
| `T13_FINAL` | `$0CB8` | Entrada de la prueba de informe. |
| `SHOW_DETAIL` | `$0DE6` | Pantalla de detalle. |
| `SHOW_REPORT` | `$0F55` | Pantalla de informe. |
| Retorno de `RUN_TEST` | `$10F9` | Primera instrucción tras `CALL RUN_TEST` en `MAIN_LOOP`. |

Las variantes de 16 KB comparten el mismo mapa de código, por lo que las direcciones de inyección son idénticas. Los textos visibles están después del código, así que las cuatro variantes usan los mismos puntos de inyección. Sus guiones `validation/16k_fault_*.json` omiten las capturas para no sobrescribir las evidencias de la variante de 32 KB; las capturas propias de la variante 16K en emu198x-msx son `19`–`21`, las de openMSX/blueMSX, `22`–`28`, y las inglesas, `29`–`32`.

**Fallo fatal de RAM:** en `T2_RAM` se escribe `$00`/`$80` en `WS_RAMBOT` (`$FF0F`/`$FF10`). La prueba empieza en `$8000`, escribe `$55` y lee `$FF`; el fallo es fatal y se detiene en `SHOW_DETAIL`.

**Fallo fatal de RAM de 64 KB:** en `RAM64_VERIFY` (`$F0DF`) se escribe `$00` en `$0300`. La comprobación del patrón `$55` falla, guarda dirección `$0300`, esperado `$55`, leído `$00`, y muestra el detalle fatal con `RAM: 64K SLOT 1`.

**Fallo no fatal de joystick:** en `$0B63`, justo antes de `LD A,(IX+$16)`, se pone el valor leído (`$FF15`, reutilizado como temporal) a 0. La comparación con la segunda lectura falla, se muestra el detalle 3 s y la secuencia continúa hasta el informe.

**Omisión por dependencia:** en `T10_KEY` se marca el estado de PSG (`$FF08`) como `FALLO` (3). Al llegar al joystick, su dependencia (PSG) no está en `PASO`, así que se marca `OMITIDO` (4).

**Fallo fatal de VRAM (sintético):** el emulador no permite escribir en VRAM ni en la ROM, así que no se puede corromper un byte de VRAM desde el guion. En `T4_R` se desvía el `RET` de la prueba mediante la pila: se escribe una rutina de 24 bytes en `$FD00` que rellena `WS_ERR=1`, `WS_ADDR=$0208`, `WS_EXP=$AA`, `WS_ACT=$55`, pone `A=1` y salta a `$10F9` (retorno de `CALL RUN_TEST`). El resultado es un fallo fatal idéntico al real, con el detalle `B14`/`B8` y la parada del sistema.

### 9.4 Resultados esperados

La validación lee 40 bytes desde `$FEFF`:

| Escenario | Estados | PASS | FAIL | SKIP | FATAL | RAM |
|---|---|---|---:|---:|---:|---:|---|
| Todo OK, 16 KB | `[2]×13 + [1]` | 13 | 0 | 0 | 0 | 16K |
| Todo OK, 32 KB | `[2]×13 + [1]` | 13 | 0 | 0 | 0 | 32K |
| Todo OK, 64 KB | `[2]×13 + [1]` | 13 | 0 | 0 | 0 | 64K |
| Fallo fatal de RAM | `status[2]=3` | 2 | 1 | 0 | 1 | 16K |
| Fallo fatal de RAM 64 KB | `status[2]=3` | 2 | 1 | 0 | 1 | 64K |
| Fallo de joystick | `status[11]=3` | 12 | 1 | 0 | 0 | 16K |
| PSG fallido + joystick omitido | `status[9]=3`, `status[11]=4` | 11 | 1 | 1 | 0 | 16K |
| Fallo fatal de VRAM (sintético) | `status[4]=3` | 4 | 1 | 0 | 1 | 16K |

El estado `[1]` final del caso todo OK corresponde a la prueba 14 (`INFORME FINAL`) en `CURSO`, porque el informe se está mostrando.

Las cuatro variantes producen exactamente los mismos estados y contadores; solo cambian los textos visibles. En inglés, el informe equivalente es `FINAL REPORT`, `TESTS: 14`, `PASSED: 13`, `FAILED: 00`, `SKIPPED: 00`, `ALL OK - SYSTEM CORRECT`. La validación ejecuta la variante de 16 KB con los guiones `validation/16k_*.json` y comprueba además que la RAM detectada es 16 KB en Sony HB-10P, 32 KB en Yamaha CX5M y 64 KB en Mitsubishi ML-F80, en ambos idiomas.

### 9.5 Comprobación del tono

`tools/check_tone.py`:

1. lee el WAV (16 bits, 48 kHz);
2. busca la ventana de 1 segundo con mayor RMS;
3. calcula la autocorrelación;
4. busca el pico entre 200 y 1000 Hz;
5. acepta si el error respecto a 440 Hz es menor del 2 %.

Resultado actual: **440,37 Hz**, error **0,08 %**, `TONO CORRECTO`.

### 9.6 Validación completa

```bash
python validation/run_all.py
```

El script compila las cuatro variantes y, para cada idioma, ejecuta los ocho guiones de la variante de 32 KB (16 KB, 32 KB, 64 KB, fallos de RAM/64K/joystick/VRAM y omisión) y los ocho de la variante de 16 KB. Comprueba estados/contadores y la RAM detectada, verifica las capturas, valida el detalle binario de VRAM y mide el tono en todas las variantes. Devuelve 0 solo si todo pasa y termina con `RESULTADO: TODO OK (espanol e ingles)`. La comprobación cruzada de openMSX 22.0 se ejecuta aparte con `python validation/openmsx22_check.py`; el procedimiento de blueMSX y la metodología completa están en [`validation/README.md`](validation/README.md).

### 9.7 Comprobación cruzada y metodología reproducible

Para descartar dependencias del emulador de desarrollo, las **dos variantes españolas** se ejecutaron en **openMSX 22.0** y **blueMSX 2.8.2** con tres tamaños de RAM. Las **variantes inglesas** se comprobaron en **openMSX 22.0** con 32 KB y 16 KB. En todos los casos se sustituyó únicamente la BIOS de la máquina por la ROM del tester; no se alteró el tamaño de RAM declarado por el modelo. La variante de 16 KB se cargó como `build/MSX1TEST16_32K_es.ROM` o `build/MSX1TEST16_32K_en.ROM`, porque estos emuladores esperan una BIOS de 32 KB.

La metodología completa, con comandos, rutas, SHA-1, tiempos de captura y resultados esperados, está en [`validation/README.md`](validation/README.md). Esta sección resume lo necesario para reproducirla sin repetir la experimentación.

#### 9.7.1 emu198x-msx 0.48.5

La validación automática principal se ejecuta con:

```bash
python validation/run_all.py
```

El script compila las cuatro variantes, ejecuta los guiones de 16, 32 y 64 KB, las inyecciones de fallo y la captura de audio en español e inglés, y termina con `RESULTADO: TODO OK (espanol e ingles)`. Los comandos manuales y la tabla de puntos de inyección están en [`validation/README.md`](validation/README.md#3-emu198x-msx-0485).

#### 9.7.2 openMSX 22.0

openMSX 22.0 cambió la **Sony HB-10P** a 64 KB con espejo de memoria; ya no sirve como modelo de 16 KB. La configuración usada es:

| RAM | Máquina openMSX | XML | Informe esperado |
|---:|---|---|---|
| 16 KB | Philips VG 8000/00 | `Philips_VG_8000.xml` | `RAM: 16K SLOT 0` |
| 32 KB | Yamaha CX5M | `Yamaha_CX5M.xml` | `RAM: 32K SLOT 0` |
| 64 KB | Mitsubishi ML-F80 | `Mitsubishi_ML-F80.xml` | `RAM: 64K SLOT 1` |

openMSX localiza las ROM del sistema por **SHA-1**, no por nombre de archivo. El script `validation/openmsx22_check.py`:

1. copia las ROM `_es` y `_en` a `build/openmsx22_share/systemroms/`;
2. copia los XML de las máquinas y sustituye el `<sha1>` de la BIOS por el SHA-1 de la imagen usada;
3. genera un relleno de 16 KB a `$FF` para el slot SFG-01 del Yamaha CX5M;
4. ejecuta las seis combinaciones españolas, el listado de la variante de 16 KB y dos combinaciones inglesas (32 KB en Yamaha CX5M y 16 KB en Philips VG 8000/00) con `OPENMSX_HOME`, `OPENMSX_USER_DATA` y `OPENMSX_SYSTEM_DATA` apuntando a `build/openmsx22_home` y `build/openmsx22_share`, sin modificar `tools/openmsx/`.

```bash
python validation/openmsx22_check.py
```

La última línea debe ser `RESULTADO: TODO OK (openMSX 22.0, 6 combinaciones ES + 2 EN + listado)`.

La comprobación no usa OCR: lee la tabla de nombres del VDP con `debug read_block VRAM 0x1800 960` y busca `INFORME FINAL`, `PRUEBAS: 14`, `PASADAS: 13`, `FALLADAS: 00`, `OMITIDAS: 00`, `TODO OK - EQUIPO CORRECTO` y `RAM: xxK SLOT n`. Para inglés busca `FINAL REPORT`, `TESTS: 14`, `PASSED: 13`, `FAILED: 00`, `SKIPPED: 00` y `ALL OK - SYSTEM CORRECT`.

Para el informe final se sondea la VRAM con `set throttle off`; al aparecer el informe se pausa, se espera **1 segundo real**, se toma la captura `-raw -size 640` y se lee la VRAM. Para el listado se lee la VRAM a los **5 s** y se captura a los **15 s**: la captura raw de openMSX 22.0 usa un framebuffer con retraso y, si se pausa a los 5 s, la imagen sale negra aunque la VRAM contenga el listado.

#### 9.7.3 blueMSX 2.8.2

blueMSX no tiene un modo headless equivalente, así que la comprobación es manual:

| RAM | Máquina blueMSX | BIOS sustituida | Informe esperado |
|---:|---|---|---|
| 16 KB | `MSX - Philips VG-8000` | `8000biosp.rom` | `RAM: 16K SLOT 0` |
| 32 KB | `MSX - Yamaha CX5M-1` | `Cx5mbios.rom` | `RAM: 32K SLOT 3` |
| 64 KB | `MSX - Mitsubishi ML-F80` | `mlf80bios.rom` | `RAM: 64K SLOT 1` |

Procedimiento:

1. Guardar una copia de la BIOS original de cada máquina (`.orig.bak`) antes de sustituirla.
2. Copiar `build/MSX1TEST32K_es.ROM` o `build/MSX1TEST16_32K_es.ROM` sobre el archivo de BIOS que indica el `config.ini` de la máquina.
3. Arrancar con `tools/blueMSX/blueMSX.exe /machine "MSX - Philips VG-8000"` (o el modelo correspondiente).
4. Esperar a `TODO OK - EQUIPO CORRECTO` y capturar con **RAlt+F12** o `PrtScrn`; la captura se guarda en `tools/blueMSX/Screenshots/`.
5. Restaurar las BIOS originales al terminar.

> Las BIOS de `tools/blueMSX/Machines/` contienen actualmente la ROM del tester y los `.bak` existentes son copias del tester, no de la BIOS original. `tools/blueMSX/` no se versiona; para recuperar las BIOS originales hay que restaurarlas desde el medio de instalación o una copia externa. No confundir `.tester32k.bak` con una BIOS original.

#### 9.7.4 Resultados y evidencias

Variante de 32 KB:

| Emulador | Versión | Modelo | RAM | Informe | Captura |
|---|---|---:|---:|---|---|
| openMSX | 22.0 | Philips VG 8000/00 | 16 KB | `RAM: 16K SLOT 0` | `docs/img/14_openmsx_16k.png` |
| openMSX | 22.0 | Yamaha CX5M | 32 KB | `RAM: 32K SLOT 0` | `docs/img/15_openmsx_32k.png` |
| openMSX | 22.0 | Mitsubishi ML-F80 | 64 KB | `RAM: 64K SLOT 1` | `docs/img/13_openmsx_64k.png` |
| blueMSX | 2.8.2 | Philips VG-8000 | 16 KB | `RAM: 16K SLOT 0` | `docs/img/16_bluemsx_16k.png` |
| blueMSX | 2.8.2 | Yamaha CX5M-1 | 32 KB | `RAM: 32K SLOT 3` | `docs/img/17_bluemsx_32k.png` |
| blueMSX | 2.8.2 | Mitsubishi ML-F80 | 64 KB | `RAM: 64K SLOT 1` | `docs/img/18_bluemsx_64k.png` |

Variante de 16 KB:

| Emulador | Versión | Modelo | RAM | Informe | Captura |
|---|---|---:|---:|---|---|
| openMSX | 22.0 | Philips VG 8000/00 | 16 KB | `RAM: 16K SLOT 0` | `docs/img/22_openmsx_16k_variant.png` |
| openMSX | 22.0 | Yamaha CX5M | 32 KB | `RAM: 32K SLOT 0` | `docs/img/23_openmsx_32k_variant.png` |
| openMSX | 22.0 | Mitsubishi ML-F80 | 64 KB | `RAM: 64K SLOT 1` | `docs/img/24_openmsx_64k_variant.png` |
| blueMSX | 2.8.2 | Philips VG-8000 | 16 KB | `RAM: 16K SLOT 0` | `docs/img/25_bluemsx_16k_variant.png` |
| blueMSX | 2.8.2 | Yamaha CX5M-1 | 32 KB | `RAM: 32K SLOT 3` | `docs/img/26_bluemsx_32k_variant.png` |
| blueMSX | 2.8.2 | Mitsubishi ML-F80 | 64 KB | `RAM: 64K SLOT 1` | `docs/img/27_bluemsx_64k_variant.png` |

En las 12 ejecuciones españolas el informe fue `TODO OK - EQUIPO CORRECTO`, con 13 pruebas reales en `PASO`, 0 falladas y 0 omitidas. La comprobación de 64 KB se descarta correctamente en las configuraciones de 16 y 32 KB. Sumando las seis ejecuciones de emu198x-msx (tres tamaños × dos variantes), el total español es de **18 combinaciones**. La captura `28` muestra además el listado inicial de la variante de 16 KB en openMSX 22.0, con el título `MSX1 HARDWARE TESTER 16K` y `PROGRESO: 02/14`.

Versión en inglés:

| Emulador | Versión | Modelo | RAM | Informe | Captura |
|---|---|---|---:|---|---|
| emu198x-msx | 0.48.5 | Sony HB-10P | 16 KB | `RAM: 16K SLOT 0` | `docs/img/30_en_informe.png` |
| emu198x-msx | 0.48.5 | Yamaha CX5M | 32 KB | `RAM: 32K SLOT 0` | `docs/img/29_en_lista.png` |
| emu198x-msx | 0.48.5 | Mitsubishi ML-F80 | 64 KB | `RAM: 64K SLOT 1` | validación automática |
| openMSX | 22.0 | Philips VG 8000/00 | 16 KB | `RAM: 16K SLOT 0` | `docs/img/32_openmsx_16k_en.png` |
| openMSX | 22.0 | Yamaha CX5M | 32 KB | `RAM: 32K SLOT 0` | `docs/img/31_openmsx_32k_en.png` |

En las seis combinaciones inglesas de emu198x-msx y las dos de openMSX el informe fue `ALL OK - SYSTEM CORRECT`, con 13 pruebas reales en `PASS`, 0 falladas y 0 omitidas. La versión inglesa no se volvió a ejecutar en blueMSX por la falta de las BIOS originales descrita en el apartado anterior.

### 9.8 Evidencias

| Archivo | Contenido |
|---|---|
| `docs/img/01_lista_inicial.png` | Listado inicial con todas las pruebas en `ESPERA`. |
| `docs/img/02_lista_en_curso.png` | Listado con pruebas en curso y pasadas. |
| `docs/img/03_lista_todo_ok.png` | Listado con las 13 pruebas reales en `PASO`. |
| `docs/img/04_informe_todo_ok.png` | Informe `TODO OK - EQUIPO CORRECTO`. |
| `docs/img/05_fallo_fatal_ram.png` | Detalle de fallo fatal de RAM con bus `B16` y datos `B8`. |
| `docs/img/06_fallo_no_fatal_joystick.png` | Detalle de fallo no fatal de joystick. |
| `docs/img/07_informe_con_fallo.png` | Informe con una prueba fallada. |
| `docs/img/08_lista_con_omitido.png` | Listado con joystick `OMITIDO`. |
| `docs/img/09_informe_con_omitido.png` | Informe con una fallada y una omitida. |
| `docs/img/10_fallo_vram_binario.png` | Detalle de fallo fatal de VRAM con bus `B14` y datos `B8`. |
| `docs/img/11_informe_64k.png` | Informe final en Mitsubishi ML-F80 con `RAM: 64K SLOT 1`. |
| `docs/img/12_fallo_ram_64k.png` | Fallo fatal en `$0300`, en la mitad baja de 64 KB, con bus `B16` y datos `B8`. |
| `docs/img/13_openmsx_64k.png` | openMSX 22.0, Mitsubishi ML-F80 64 KB: `RAM: 64K SLOT 1`. |
| `docs/img/14_openmsx_16k.png` | openMSX 22.0, Philips VG 8000/00 16 KB: `RAM: 16K SLOT 0`. |
| `docs/img/15_openmsx_32k.png` | openMSX 22.0, Yamaha CX5M 32 KB: `RAM: 32K SLOT 0`. |
| `docs/img/16_bluemsx_16k.png` | blueMSX 2.8.2, Philips VG-8000 16 KB: `RAM: 16K SLOT 0`. |
| `docs/img/17_bluemsx_32k.png` | blueMSX 2.8.2, Yamaha CX5M-1 32 KB: `RAM: 32K SLOT 3`. |
| `docs/img/18_bluemsx_64k.png` | blueMSX 2.8.2, Mitsubishi ML-F80 64 KB: `RAM: 64K SLOT 1`. |
| `docs/img/19_16k_lista.png` | Variante de 16 KB: listado completo con título `MSX1 HARDWARE TESTER 16K`. |
| `docs/img/20_16k_informe.png` | Variante de 16 KB: informe final en Sony HB-10P con `RAM: 16K SLOT 0`. |
| `docs/img/21_16k_informe_64k.png` | Variante de 16 KB: informe final en Mitsubishi ML-F80 con `RAM: 64K SLOT 1`. |
| `docs/img/22_openmsx_16k_variant.png` | openMSX 22.0, variante de 16 KB, Philips VG 8000/00 16 KB: `RAM: 16K SLOT 0`. |
| `docs/img/23_openmsx_32k_variant.png` | openMSX 22.0, variante de 16 KB, Yamaha CX5M 32 KB: `RAM: 32K SLOT 0`. |
| `docs/img/24_openmsx_64k_variant.png` | openMSX 22.0, variante de 16 KB, Mitsubishi ML-F80 64 KB: `RAM: 64K SLOT 1`. |
| `docs/img/25_bluemsx_16k_variant.png` | blueMSX 2.8.2, variante de 16 KB, Philips VG-8000 16 KB: `RAM: 16K SLOT 0`. |
| `docs/img/26_bluemsx_32k_variant.png` | blueMSX 2.8.2, variante de 16 KB, Yamaha CX5M-1 32 KB: `RAM: 32K SLOT 3`. |
| `docs/img/27_bluemsx_64k_variant.png` | blueMSX 2.8.2, variante de 16 KB, Mitsubishi ML-F80 64 KB: `RAM: 64K SLOT 1`. |
| `docs/img/28_openmsx_16k_variant_lista.png` | openMSX 22.0, variante de 16 KB: listado inicial con título `MSX1 HARDWARE TESTER 16K` y `PROGRESO: 02/14`. |
| `docs/img/29_en_lista.png` | Versión inglesa: listado con las 13 pruebas reales en `PASS` e informe en curso. |
| `docs/img/30_en_informe.png` | Versión inglesa: informe `ALL OK - SYSTEM CORRECT` en Sony HB-10P, `RAM: 16K SLOT 0`. |
| `docs/img/31_openmsx_32k_en.png` | openMSX 22.0, versión inglesa de 32 KB, Yamaha CX5M: `RAM: 32K SLOT 0`. |
| `docs/img/32_openmsx_16k_en.png` | openMSX 22.0, versión inglesa de 16 KB, Philips VG 8000/00: `RAM: 16K SLOT 0`. |
| `docs/audio/tono_440.wav` | Captura del tono de 440 Hz en español. |
| `docs/audio/tono_440_en.wav` | Captura del tono de 440 Hz en inglés; la validación comprueba las dos. |

### 9.9 Variante de 16 KB

La variante de 16 KB nace del mismo código que la de 32 KB. `src/msx1test16.asm` y `src/msx1test16_en.asm` declaran `ROM16K=1`, `.SIZE 16` y el checksum en `$3FFE-$3FFF`; `src/tests.asm` usa los símbolos `ROM_SUM_END`, `ROM_SUM_LO` y `ROM_SUM_HI`; `src/data.asm` elige los textos `MSX1 HARDWARE TESTER 16K` y `MSX1 TESTER 16K - 2026` mediante `IF (ROM16K)`, y el idioma mediante `IF (ROM_EN)`.

| Imagen | Tamaño | Checksum | Uso |
|---|---:|---|---|
| `build/MSX1TEST16K_es.ROM` | 16 384 B | `$DD7F` en `$3FFE-$3FFF` | 27C128 en zócalo nativo de 16 KB, español. |
| `build/MSX1TEST16K_en.ROM` | 16 384 B | `$BCF4` en `$3FFE-$3FFF` | 27C128 en zócalo nativo de 16 KB, inglés. |
| `build/MSX1TEST16_32K_es.ROM` | 32 768 B | `$DD7F` en `$3FFE-$3FFF` | Emuladores que exigen 32 KB y 27C256, español. |
| `build/MSX1TEST16_32K_en.ROM` | 32 768 B | `$BCF4` en `$3FFE-$3FFF` | Emuladores que exigen 32 KB y 27C256, inglés. |

La validación ejecuta la secuencia completa en 16, 32 y 64 KB, las cinco inyecciones de fallo y la captura de audio, en español e inglés. Resultados: 13/13 en `PASO`, `RAM: 16K SLOT 0` en Sony HB-10P, `RAM: 32K SLOT 0` en Yamaha CX5M y `RAM: 64K SLOT 1` en Mitsubishi ML-F80. Las variantes también se comprobaron en openMSX 22.0 (las dos españolas con los tres tamaños y la inglesa con 32 y 16 KB) y las españolas en blueMSX 2.8.2; las capturas `22`–`32` documentan esas ejecuciones.

**Consideración de hardware:** en el 27C128 el pin 27 es `/PGM`; en el 27C256 es `A14`. Para un zócalo de 32 KB hace falta un adaptador que lleve `/PGM` y `VPP` a VCC, o usar un 27C256 con la imagen rellenada. En un zócalo nativo de 16 KB no hay problema. Esta comprobación queda pendiente de hardware real.

---

## 10. Limitaciones y consideraciones para hardware real

- **No probado en hardware real.** La validación es en emuladores: emu198x-msx 0.48.5 con las cuatro variantes y configuraciones de 16, 32 y 64 KB; openMSX 22.0 con las variantes españolas e inglesas; y blueMSX 2.8.2 con las españolas. El diseño es compatible con MSX1 estándar, pero pueden aparecer diferencias de temporización, tolerancias del VDP/PSG o particularidades de cada modelo.
- **27C128 en zócalo de 32 KB.** El pin 27 es `/PGM` en el 27C128 y `A14` en el 27C256. Sin un adaptador que lleve `/PGM` y `VPP` a VCC, no se puede insertar directamente; para zócalos de 32 KB se recomienda la imagen rellenada en un 27C256. En un zócalo nativo de 16 KB no hay problema.
- **Configuraciones de los emuladores.** openMSX 22.0 cambió la Sony HB-10P a 64 KB, así que la prueba de 16 KB se hizo con Philips VG 8000/00 (16 KB en el slot 0). blueMSX 2.8.2 también declara 64 KB en `MSX - Sony HB-10P`; para 16 KB se usó Philips VG-8000. emu198x-msx usa Sony HB-10P para 16 KB. Las diferencias de slot en el informe (`SLOT 0`, `SLOT 1`, `SLOT 3`) reflejan el mapa de cada modelo, no un fallo del tester.
- **PSG de solo escritura.** Algunos clones o revisiones no permiten leer los registros del AY-3-8910. La prueba marcará `FALLO` aunque el sonido funcione; es no fatal.
- **Teclado ausente.** Si no hay teclado y las líneas quedan flotantes a `$00`, la prueba puede fallar; es no fatal. La prueba es pasiva: no requiere pulsar teclas.
- **Slots.** Solo se comprueban los cuatro slots primarios y la RAM detectada. No se analizan subslots, mappers ni MegaRAM.
- **RAM de 8 KB.** El arranque contempla 16 KB altos, 16 KB bajos, 32 KB y la ampliación a 64 KB; no contempla configuraciones de 8 KB.
- **Detección de 64 KB en la prueba 03.** El arranque solo distingue 16/32 KB; la comprobación de 64 KB se hace después de verificar la mitad alta. Si se detuviera el tester antes de la prueba 03, el informe no habría detectado los 64 KB.
- **Cobertura de 64 KB.** Se prueban 63 KB (`$0200-$FDFF`). No se prueban los 512 bytes iniciales (`$0000-$01FF`, margen de seguridad) ni los 512 finales (`$FE00-$FFFF`, pila y área de trabajo).
- **64 KB en varios slots.** Si las páginas 0–1 y 2–3 están en slots distintos, la firma de `$0000` falla y el tester se queda en 32 KB; es una decisión conservadora para no probar RAM no confirmada.
- **Checksum.** Es una suma de 16 bits, no un CRC criptográfico. Detecta corrupción accidental, no ataques deliberados.
- **Sin entrada de usuario.** No hay menú ni repetición del test: al terminar, el sistema queda detenido. Para repetir hay que apagar y encender.
- **VDP.** El tester asume un TMS9918A/9928/9929 compatible y 16 KB de VRAM. No prueba modos específicos de VDP2 (MSX2).
- **IRQ.** La prueba de interrupción usa `IM 1` y depende de la línea de IRQ del VDP; si el equipo tiene esa línea anulada, la prueba fallará aunque el VDP funcione.
- **Sin pruebas de disco, casete, audio de entrada ni puertos serie.**
- **Fuente.** La fuente incluida cubre ASCII `$20-$7F`; los textos de la ROM no usan acentos para evitar caracteres fuera de ese rango.

---

## 11. Posibles mejoras

1. Validar en varios modelos reales de MSX1 (Philips, Sony, Sanyo, Canon, etc.).
2. Añadir prueba de subslots y mappers de memoria.
3. Añadir prueba de casete y de puertos de entrada/salida.
4. Soportar RAM de 8 KB y configuraciones no estándar.
5. Ampliar la cobertura de 64 KB a los 512 bytes iniciales y finales con una rutina que no dependa de la pila ni del área de trabajo.
6. Sustituir la suma de 16 bits por un CRC32 si se desea mayor robustez.
7. Añadir un modo de repetición automática para taller.
8. Añadir más idiomas manteniendo las mismas pruebas y el mismo formato de informe.
9. Añadir prueba de la frecuencia real de IRQ (50/60 Hz) y del reloj del VDP.
10. Añadir prueba de los registros de paleta en MSX2, como proyecto separado.

---

## 12. Referencias

- MSX Wiki — *Main-ROM BIOS*, mapa de memoria y puertos.
- Datasheet TMS9918A/9928/9929 — registros, modos y VRAM.
- Datasheet AY-3-8910 — registros y mezclador.
- [asMSX](https://github.com/antoniovillena/asMSX) — ensamblador Z80 usado.
- [emu198x](https://github.com/emu198x/emu198x) — emulador usado para la validación automática.
- [openMSX 22.0](https://openmsx.org/) y [blueMSX 2.8.2](https://bluemsx.com/) - comprobación cruzada en emuladores independientes.
- `font8x8_basic` de Daniel Hepper — fuente 8×8 de dominio público.
- Proyectos de referencia analizados: `base/testRAM` (A&L Software, 1998) y `base/msx_diagnostics-master` (NightFox).

---

*Documento de desarrollo de la versión 1.2.0 (variantes de 32 KB y 16 KB en español e inglés). El manual de usuario está en [`MANUAL.md`](MANUAL.md); el resumen del proyecto, en [`README.md`](README.md).*
