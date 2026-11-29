# MSX1 Hardware Tester 32K — Documentación de desarrollo

**Versión:** 1.0.0  
**Fecha:** 2026-11-28  
**Estado:** implementado, compilado y validado en emu198x-msx, openMSX y blueMSX; pendiente de prueba en hardware real.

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
  - [9.7 Evidencias](#97-evidencias)
- [10. Limitaciones y consideraciones para hardware real](#10-limitaciones-y-consideraciones-para-hardware-real)
- [11. Posibles mejoras](#11-posibles-mejoras)
- [12. Referencias](#12-referencias)

---

## 1. Objetivo y alcance

El proyecto implementa una ROM de diagnóstico para **MSX1** que sustituye por completo a la ROM principal (BIOS + BASIC). La ROM:

- ocupa **32 KB** y se mapea en `$0000-$7FFF`;
- arranca sin BIOS, sin BASIC y sin teclado;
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
| `src/msx1test.asm` | Punto de entrada, vectores de reset/IRQ/NMI, tamaño de 32K y reserva del checksum. |
| `src/hw.asm` | Arranque, detección de RAM, configuración del PPI, rutinas VDP, PSG, joystick, impresión y retardos. |
| `src/tests.asm` | Las 14 rutinas de prueba y el manejador de interrupción del VDP. |
| `src/ui.asm` | Listado, celdas de estado, pantalla de detalle, informe final y bucle principal. |
| `src/data.asm` | Tablas de dependencias/fatalidad, textos, mensajes, pistas y datos del VDP. |
| `src/list.asm` | Nombres y líneas del listado. Generado por `tools/make_list.py`. |
| `src/font.asm` | Fuente 8×8 para ASCII `$20-$7F`. Generada por `tools/make_font.py`. |
| `tools/build.py` | Ensambla, rellena a 32 KB, calcula el checksum y verifica la imagen. |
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

`NO_RAM` es una ruta de emergencia que **no usa pila ni `CALL`**: inicializa el VDP, copia la fuente, escribe `NO SE DETECTA RAM - SISTEMA BLOQUEADO` y queda en `HALT`.

---

## 3. Mapa de memoria

### 3.1 ROM

| Rango | Uso |
|---|---|
| `$0000-$0002` | `JP INIT` (firma `$C3` que comprueba la prueba de slots). |
| `$0003-$0037` | Relleno. |
| `$0038-$003A` | `JP IRQ_HANDLER`. |
| `$003B-$0065` | Relleno. |
| `$0066` | `RETN` (NMI). |
| `$0067-$00FF` | Relleno. |
| `$0100-$19E4` | Código, tablas, textos y fuente (aprox.; depende del build). |
| `$19E5-$7FFD` | Relleno a `$00`. |
| `$7FFE-$7FFF` | Checksum de 16 bits little-endian. |

La fuente `FONT` empieza en `$16E4` y ocupa 768 bytes (96 caracteres × 8), por lo que el código termina alrededor de `$19E4`. Quedan unos 25,5 KB libres antes del checksum.

### 3.2 Detección de RAM

| Caso | Rango | Pila | IX | `WS_RAMSIZE` |
|---|---|---|---|---|
| 32 KB | `$8000-$FFFF` | `$FFFF` | `$FEFF` | 32 |
| 16 KB altos | `$C000-$FFFF` | `$FFFF` | `$FEFF` | 16 |
| 16 KB bajos | `$8000-$BFFF` | `$BFFF` | `$BEFF` | 16 |
| Sin RAM | — | — | — | — |

La detección usa los patrones `$55`/`$AA` y una comprobación de pila (`PUSH`/`POP`). El modelo validado (Sony HB-10P) entra por el caso de 16 KB altos, con `IX=$FEFF`.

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

Con `IX=$FEFF` (caso de 16 KB altos), la tabla de estados ocupa `$FEFF-$FF0C` y los contadores quedan en `$FF1D-$FF20`. La validación lee 40 bytes desde `$FEFF` para comprobar estados y contadores.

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
- en fallos de RAM (prueba 03) y VRAM (prueba 05), la dirección incluye el bus en binario (`B16` para los 16 bits de RAM y `B14` para los 14 bits de VRAM) y los valores esperado/leído incluyen su byte en binario (`B8`), agrupados en nibbles;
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
| Secuencia completa en emulador | 600 tramas (~10 s). |

---

## 6. Pruebas

| # | Prueba | Método | Códigos de fallo | Fatal |
|---:|---|---|---|---|
| 0 | ROM / arranque | Suma de `$0000-$7FFD` y comparación con `$7FFE-$7FFF`. | 1 | Sí |
| 1 | CPU Z80 | 18 subpruebas de instrucciones, flags, pila y registros alternativos. | 1–18 | Sí |
| 2 | RAM principal | Patrones `$55`, `$AA`, `$00`, `$FF` y líneas de dirección. | 1–5 | Sí |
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

Suma todos los bytes de `$0000-$7FFD` en un acumulador de 16 bits y compara con el valor guardado en `$7FFE-$7FFF`. En caso de fallo, la dirección mostrada es `$7FFE`, el esperado es el byte bajo guardado y el leído es el byte bajo calculado.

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
4. Si la RAM detectada es de 32 KB, exige que su bit esté presente en la máscara. Código 3 si falta.
5. Restaura el registro de slots antes de volver.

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

Se usa **asMSX 1.2.0**. El fuente principal declara:

```asm
        .ORG $0000
        .SIZE 32
        JP INIT
```

Con `.SIZE 32` asMSX genera una imagen de 32 KB. Los vectores se colocan en `$0038` (IRQ) y `$0066` (NMI), y el código empieza en `$0100`.

Particularidades de sintaxis usadas:

- operandos indexados con corchetes: `LD [IX+0],A`;
- caracteres como hexadecimal: `$30`, `$4B`;
- salto indirecto: `JP [HL]`;
- saltos largos con `JP`, no `JR`, cuando el destino está lejos.

### 8.2 Script de build

`tools/build.py`:

1. ejecuta `tools/asmsx.exe src/msx1test.asm` desde la raíz;
2. lee `src/msx1test.z80`;
3. rellena con `$00` hasta 32 768 bytes;
4. calcula la suma de `$0000-$7FFD`;
5. escribe el resultado little-endian en `$7FFE-$7FFF`;
6. verifica la suma y escribe `build/MSX1TEST.ROM`.

Salida actual:

```text
ROM   : .../build/MSX1TEST.ROM (32768 bytes)
SUMA  : $6925
GUARD.: $6925  OK
```

SHA-256 de la imagen actual:

```text
3114DBC08643F0A0D47F0EE482A05A5789F20040A9FF73E835AB83C8D9731C62
```

### 8.3 Generadores

- `tools/make_font.py`: convierte `font8x8_basic.h` en `src/font.asm`, invirtiendo el orden de bits.
- `tools/make_list.py`: genera `src/list.asm` con las líneas y nombres del listado.

---

## 9. Validación

### 9.1 Emuladores

La base de pruebas de desarrollo es **emu198x-msx v0.48.5** con modelo Sony HB-10P: 16 KB de RAM en el slot 0 (`$C000-$FFFF`), VDP TMS9918 y PSG AY-3-8910. El emulador se ejecuta en modo headless y acepta guiones JSON.

La ROM también se ha ejecutado en **openMSX** y **blueMSX** como comprobación cruzada: arranca y ejecuta la secuencia en ambos. La validación automática del repositorio se mantiene sobre emu198x-msx por su soporte de guiones y capturas.

Comandos habituales:

```bash
# Secuencia completa con capturas
tools/emu198x-msx/emu198x-msx.exe --bios build/MSX1TEST.ROM \
    --script validation/all_pass.json

# Ejecución simple
tools/emu198x-msx/emu198x-msx.exe --bios build/MSX1TEST.ROM \
    --headless --frames 600 --screenshot build/final.png

# Captura de audio
tools/emu198x-msx/emu198x-msx.exe --bios build/MSX1TEST.ROM \
    --headless --frames 600 --audio-capture docs/audio/tono_440.wav
```

### 9.2 Guiones de validación

| Guion | Objetivo |
|---|---|
| `validation/all_pass.json` | Secuencia completa, capturas y estado final todo OK. |
| `validation/fault_ram.json` | Fallo fatal de RAM inyectado. |
| `validation/fault_joy.json` | Fallo no fatal de joystick y informe con fallo. |
| `validation/fault_skip.json` | PSG fallido → joystick `OMITIDO`. |
| `validation/fault_vram.json` | Fallo fatal de VRAM sintético con bus `B14`. |

### 9.3 Inyección de fallos

El emulador no soporta `port_write` en el objetivo MSX, así que los fallos se inyectan escribiendo en la RAM de trabajo con `poke_byte` después de llegar a un punto conocido con `run_until_pc`.

| Punto | Dirección | Uso |
|---|---:|---|
| `T2_RAM` | `$0563` | Entrada de la prueba de RAM. |
| `T4_R` | `$06AF` | Primera lectura del bucle de VRAM. |
| `T10_KEY` | `$09C5` | Entrada de la prueba de teclado. |
| Lectura de joystick | `$0A49` | `LD A,(IX+$16)`, antes de comparar las dos lecturas del puerto 0. |
| `T13_FINAL` | `$0B9E` | Entrada de la prueba de informe. |
| `SHOW_DETAIL` | `$0CCC` | Pantalla de detalle. |
| `SHOW_REPORT` | `$0E3B` | Pantalla de informe. |

**Fallo fatal de RAM:** en `T2_RAM` se escribe `$00`/`$80` en `WS_RAMBOT` (`$FF0F`/`$FF10`). La prueba empieza en `$8000`, escribe `$55` y lee `$FF`; el fallo es fatal y se detiene en `SHOW_DETAIL`.

**Fallo no fatal de joystick:** en `$0A49`, justo antes de `LD A,(IX+$16)`, se pone `WS_TMP` (`$FF15`) a 0. La comparación con la segunda lectura falla, se muestra el detalle 3 s y la secuencia continúa hasta el informe.

**Omisión por dependencia:** en `T10_KEY` se marca el estado de PSG (`$FF08`) como `FALLO` (3). Al llegar al joystick, su dependencia (PSG) no está en `PASO`, así que se marca `OMITIDO` (4).

**Fallo fatal de VRAM (sintético):** el emulador no permite escribir en VRAM ni en la ROM, así que no se puede corromper un byte de VRAM desde el guion. En `T4_R` se desvía el `RET` de la prueba mediante la pila: se escribe una rutina de 24 bytes en `$FD00` que rellena `WS_ERR=1`, `WS_ADDR=$0208`, `WS_EXP=$AA`, `WS_ACT=$55`, pone `A=1` y salta a `$0FDF` (retorno de `CALL RUN_TEST`). El resultado es un fallo fatal idéntico al real, con el detalle `B14`/`B8` y la parada del sistema.

### 9.4 Resultados esperados

La validación lee 40 bytes desde `$FEFF`:

| Escenario | Estados | PASS | FAIL | SKIP | FATAL |
|---|---|---:|---:|---:|---:|
| Todo OK | `[2]×13 + [1]` | 13 | 0 | 0 | 0 |
| Fallo fatal de RAM | `status[2]=3` | 2 | 1 | 0 | 1 |
| Fallo de joystick | `status[11]=3` | 12 | 1 | 0 | 0 |
| PSG fallido + joystick omitido | `status[9]=3`, `status[11]=4` | 11 | 1 | 1 | 0 |
| Fallo fatal de VRAM (sintético) | `status[4]=3` | 4 | 1 | 0 | 1 |

El estado `[1]` final del caso todo OK corresponde a la prueba 14 (`INFORME FINAL`) en `CURSO`, porque el informe se está mostrando.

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

El script compila, ejecuta los cinco guiones, comprueba estados/contadores, verifica las capturas, valida el detalle binario de VRAM y mide el tono. Devuelve 0 solo si todo pasa.

### 9.7 Evidencias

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
| `docs/audio/tono_440.wav` | Captura del tono de 440 Hz. |

---

## 10. Limitaciones y consideraciones para hardware real

- **No probado en hardware real.** La validación es en emuladores (emu198x-msx, openMSX y blueMSX). El diseño es compatible con MSX1 estándar, pero pueden aparecer diferencias de temporización, tolerancias del VDP/PSG o particularidades de cada modelo.
- **PSG de solo escritura.** Algunos clones o revisiones no permiten leer los registros del AY-3-8910. La prueba marcará `FALLO` aunque el sonido funcione; es no fatal.
- **Teclado ausente.** Si no hay teclado y las líneas quedan flotantes a `$00`, la prueba puede fallar; es no fatal. La prueba es pasiva: no requiere pulsar teclas.
- **Slots.** Solo se comprueban los cuatro slots primarios y la RAM detectada. No se analizan subslots, mappers ni MegaRAM.
- **RAM de 8 KB.** El arranque contempla 16 KB altos, 16 KB bajos y 32 KB; no contempla configuraciones de 8 KB.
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
5. Sustituir la suma de 16 bits por un CRC32 si se desea mayor robustez.
6. Añadir un modo de repetición automática para taller.
7. Añadir versión en inglés o textos bilingües.
8. Añadir prueba de la frecuencia real de IRQ (50/60 Hz) y del reloj del VDP.
9. Añadir prueba de los registros de paleta en MSX2, como proyecto separado.

---

## 12. Referencias

- MSX Wiki — *Main-ROM BIOS*, mapa de memoria y puertos.
- Datasheet TMS9918A/9928/9929 — registros, modos y VRAM.
- Datasheet AY-3-8910 — registros y mezclador.
- [asMSX](https://github.com/antoniovillena/asMSX) — ensamblador Z80 usado.
- [emu198x](https://github.com/emu198x/emu198x) — emulador usado para la validación automática.
- [openMSX](https://openmsx.org/) y [blueMSX](https://bluemsx.com/) — comprobación cruzada en emuladores independientes.
- `font8x8_basic` de Daniel Hepper — fuente 8×8 de dominio público.
- Proyectos de referencia analizados: `base/testRAM` (A&L Software, 1998) y `base/msx_diagnostics-master` (NightFox).

---

*Documento de desarrollo de la versión 1.0.0. El manual de usuario está en [`MANUAL.md`](MANUAL.md); el resumen del proyecto, en [`README.md`](README.md).*
