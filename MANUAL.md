# MSX1 Hardware Tester 64K — Manual mínimo de usuario

**Versión:** 1.2.0 (2026-12-01)

## Contenido

- [1. Qué es](#1-qué-es)
  - [1.1 Idiomas](#11-idiomas)
- [2. Qué necesitas](#2-qué-necesitas)
- [3. Grabar la EPROM](#3-grabar-la-eprom)
  - [3.1 Variante de 32 KB](#31-variante-de-32-kb)
  - [3.2 Variante de 16 KB](#32-variante-de-16-kb)
- [4. Instalar la EPROM](#4-instalar-la-eprom)
- [5. Encender y esperar](#5-encender-y-esperar)
- [6. Leer la pantalla](#6-leer-la-pantalla)
  - [6.1 Listado de pruebas](#61-listado-de-pruebas)
  - [6.2 Pantalla de detalle de un fallo](#62-pantalla-de-detalle-de-un-fallo)
    - [Dirección y datos en binario (RAM y VRAM)](#dirección-y-datos-en-binario-ram-y-vram)
  - [6.3 Informe final](#63-informe-final)
- [7. Qué prueba cada test](#7-qué-prueba-cada-test)
- [8. Códigos de fallo](#8-códigos-de-fallo)
- [9. Fallos fatales y no fatales](#9-fallos-fatales-y-no-fatales)
- [10. Solución de problemas](#10-solución-de-problemas)
- [11. Datos técnicos](#11-datos-técnicos)
- [12. Evidencias y validación](#12-evidencias-y-validación)
  - [Metodología reproducible en emuladores](validation/README.md)
- [13. Seguridad](#13-seguridad)

## 1. Qué es

Una ROM de diagnóstico para **MSX1** que sustituye por completo a la BIOS y al BASIC. Al encender, el equipo ejecuta solo el tester: no arranca BASIC, no pide teclado y no necesita ninguna pulsación. Muestra una lista de 14 pruebas, las ejecuta en orden y termina con un informe. Se distribuye en **dos idiomas** (español e inglés) y **dos tamaños** equivalentes, **32 KB** (EPROM 27C256/27256) y **16 KB** (EPROM 27C128), y detecta y prueba la RAM principal de equipos de **16, 32 y 64 KB**.

> **Importante:** esta ROM no es un BIOS utilizable para el día a día. Para volver a usar el MSX con BASIC hay que reinstalar la ROM original.

### 1.1 Idiomas

Hay dos versiones completas, una en español y otra en inglés. Las dos ejecutan exactamente las mismas pruebas, con los mismos códigos de fallo, el mismo tratamiento de fallos fatales y no fatales y la misma detección de RAM. Solo cambian los textos visibles y los sufijos de los archivos:

- español: `*_es.ROM`;
- inglés: `*_en.ROM`.

| Español | English |
|---|---|
| `ESPERA` | `WAIT` |
| `CURSO` | `RUN` |
| `PASO` | `PASS` |
| `FALLO` | `FAIL` |
| `OMITIDO` | `SKIP` |
| `PROGRESO` | `PROGRESS` |
| `FALLOS` | `FAILURES` |
| `INFORME FINAL` | `FINAL REPORT` |
| `PRUEBAS` | `TESTS` |
| `PASADAS` | `PASSED` |
| `FALLADAS` | `FAILED` |
| `OMITIDAS` | `SKIPPED` |
| `RESULTADO GLOBAL` | `OVERALL RESULT` |
| `TODO OK - EQUIPO CORRECTO` | `ALL OK - SYSTEM CORRECT` |
| `HAY FALLOS - REVISAR` | `FAILURES FOUND - CHECK` |

## 2. Qué necesitas

- Un MSX1 con la ROM principal (BIOS + BASIC, 32 KB) en zócalo y **16, 32 o 64 KB de RAM**.
- Una EPROM **27C256** o **27256** de 32 KB, o una **27C128** de 16 KB.
- Una grabadora de EPROM y un borrador UV si la EPROM es reutilizable.
- Destornilladores y precauciones antiestáticas habituales.
- **No hace falta teclado, joystick ni monitor especial.** Basta con la salida de vídeo normal del MSX.

> La variante de 16 KB está pensada para equipos con zócalo nativo de 16 KB. Si el zócalo es de 32 KB, usa la variante de 32 KB o la imagen de 16 KB rellenada en un 27C256 (ver [3.2](#32-variante-de-16-kb)).

## 3. Grabar la EPROM

### 3.1 Variante de 32 KB

- Español: `build/MSX1TEST32K_es.ROM`.
- English: `build/MSX1TEST32K_en.ROM`.
- Tamaño exacto: **32 768 bytes** en ambos casos.
- Checksum de la imagen:
  - español: **`$DE7B`** (el build lo recalcula y lo verifica);
  - inglés: **`$BDF0`** (el build lo recalcula y lo verifica).
- En la grabadora:
  - tipo de EPROM: **27C256** (o 27256);
  - offset de carga: **0**;
  - sin byteswap;
  - sin relleno adicional;
  - verificar después de grabar.

Si la grabadora muestra el buffer en hexadecimal, los dos últimos bytes deben ser `7B DE` en español y `F0 BD` en inglés (checksum little-endian en `$7FFE-$7FFF`).

### 3.2 Variante de 16 KB

- Español: `build/MSX1TEST16K_es.ROM`.
- English: `build/MSX1TEST16K_en.ROM`.
- Tamaño exacto: **16 384 bytes** en ambos casos.
- Checksum de la imagen:
  - español: **`$DD7F`**;
  - inglés: **`$BCF4`**.
- En la grabadora:
  - tipo de EPROM: **27C128**;
  - offset de carga: **0**;
  - sin byteswap;
  - sin relleno adicional;
  - verificar después de grabar.

Si la grabadora muestra el buffer en hexadecimal, los dos últimos bytes deben ser `7F DD` en español y `F4 BC` en inglés (checksum little-endian en `$3FFE-$3FFF`).

**Zócalos de 32 KB.** El 27C128 no es directamente compatible con un zócalo de 27C256: en el 27C128 el pin 27 es `/PGM`, mientras que en el 27C256 es `A14`. Para un zócalo de 32 KB:

1. Usa un **adaptador 27C128 → 27C256** que lleve `/PGM` y `VPP` a VCC, o
2. graba `build/MSX1TEST16_32K_es.ROM` o `build/MSX1TEST16_32K_en.ROM` (32 768 bytes, mitad superior a `$FF`) en un **27C256**.

No insertes un 27C128 directamente en un zócalo de 32 KB sin adaptación.

## 4. Instalar la EPROM

1. **Apaga** el equipo y **desconéctalo** de la corriente.
2. Abre la carcasa y localiza la ROM principal (BIOS + BASIC). Suele ser un chip de 28 pines en zócalo.
3. Anota la orientación: muesca del chip y pin 1.
4. Extrae la ROM original con cuidado.
5. Inserta la EPROM grabada respetando la orientación. No fuerces los pines.
6. Cierra el equipo y conecta la alimentación y el vídeo.

> Guarda la ROM original en un sitio seguro y protegido de la electricidad estática.

> **Zócalo de 32 KB:** si usas la variante de 16 KB, comprueba que el zócalo es nativo de 16 KB o utiliza el adaptador/27C256 descrito en [3.2](#32-variante-de-16-kb). La variante de 32 KB no necesita adaptador.

## 5. Encender y esperar

- Enciende el MSX. **No pulses ninguna tecla.**
- En unos segundos aparece el listado completo con todas las pruebas en `ESPERA` (en inglés, `WAIT`).
- El tester va ejecutando las pruebas y actualizando el estado.
- Al final se queda en la pantalla de **INFORME FINAL** (en inglés, **FINAL REPORT**). El equipo no vuelve a BASIC.

Duración aproximada: **10–15 segundos** en equipos de 16/32 KB y **hasta unos 30 segundos** en equipos de 64 KB (la fase baja de RAM añade tiempo). En el emulador, la secuencia completa son 600 frames (~10 s) en 16 KB y 1800 frames (~30 s) en 64 KB.

## 6. Leer la pantalla

### 6.1 Listado de pruebas

![Listado inicial](docs/img/01_lista_inicial.png)

Cada línea tiene el número, el nombre de la prueba y su estado:

| Estado | Significado |
|---|---|
| `ESPERA` | Todavía no se ha ejecutado. |
| `CURSO` | Se está ejecutando ahora. |
| `PASO` | La prueba ha terminado correctamente. |
| `FALLO` | La prueba ha detectado un problema. |
| `OMITIDO` | No se ha ejecutado porque una prueba previa necesaria falló. |

La línea inferior muestra el progreso:

```text
PROGRESO: 09/14  FALLOS: 00
```

- `09/14`: pruebas completadas / total.
- `FALLOS`: número de pruebas en `FALLO` hasta ese momento.

### 6.2 Pantalla de detalle de un fallo

![Fallo fatal de RAM](docs/img/05_fallo_fatal_ram.png)

Cuando una prueba falla, el tester muestra una pantalla con:

| Campo | Significado |
|---|---|
| `PRUEBA` | Nombre de la prueba que falló. |
| `CODIGO` | Código de fallo (dos dígitos). Ver la tabla de la sección 8. |
| `DIRECCION` | Dirección relacionada con el fallo (CPU o VRAM, según la prueba). En RAM y VRAM incluye además el bus de direcciones en binario: `B16` o `B14`. |
| `ESPERADO` | Valor que se esperaba leer (hexadecimal). En RAM y VRAM incluye también su binario `B8`. |
| `LEIDO` | Valor que se leyó realmente (hexadecimal). En RAM y VRAM incluye también su binario `B8`. |
| `CAUSA PROBABLE` | Pista de reparación. |
| `RAM` | RAM detectada y slot. Ejemplo: `16K SLOT 0`, `32K SLOT 1` o `64K SLOT 1`. |
| `ANOTE CODIGO Y DIRECCION` | Recordatorio para la reparación. |

Al final de la pantalla:

- **Fallo no fatal:** `CONTINUANDO EN 3 SEGUNDOS...` — se muestra 3 segundos y el test continúa.
- **Fallo fatal:** `FALLO FATAL - SISTEMA DETENIDO` — el equipo se queda parado en esa pantalla. Anota el código y la dirección.

#### Dirección y datos en binario (RAM y VRAM)

En los fallos de **RAM principal** (prueba 03) y **VRAM** (prueba 05), la dirección y los valores esperado/leído van seguidos de su representación binaria, agrupada en nibbles:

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

En una máquina de 64 KB, un fallo en la mitad baja se muestra así:

```text
DIRECCION: 0300 B16:0000 0011 0000 0000   <- RAM baja, 16 bits (A15..A0)
ESPERADO: 55 B8:0101 0101
LEIDO:    00 B8:0000 0000
```

- **`B16`**: 16 bits del bus de direcciones de la RAM. Sirve para localizar el chip o la línea que falla.
- **`B14`**: 14 bits de dirección de la VRAM del TMS9918. Sirve para localizar el chip de VRAM.
- **`B8`**: 8 bits del dato esperado o leído. Permite ver qué bit concreto difiere.

![Fallo fatal de VRAM con bus B14](docs/img/10_fallo_vram_binario.png)

![Fallo fatal de RAM en la mitad baja de 64 KB](docs/img/12_fallo_ram_64k.png)

Ejemplo: si el bit `A10` aparece invertido o fijo, se puede seguir esa línea en el esquema y comprobar el chip correspondiente.

### 6.3 Informe final

![Informe final todo OK](docs/img/04_informe_todo_ok.png)

En una máquina de 64 KB, el informe muestra `RAM: 64K SLOT n`:

![Informe final en máquina de 64 KB](docs/img/11_informe_64k.png)

El informe muestra:

| Campo | Significado |
|---|---|
| `PRUEBAS` | Total de pruebas (14). |
| `PASADAS` | Pruebas en `PASO`. |
| `FALLADAS` | Pruebas en `FALLO`. |
| `OMITIDAS` | Pruebas en `OMITIDO` por dependencia. |
| `RESULTADO GLOBAL` | `TODO OK - EQUIPO CORRECTO` o `HAY FALLOS - REVISAR`. |
| `PRUEBAS CON FALLO` | Lista de pruebas falladas (hasta 4; si hay más, `Y MAS PRUEBAS...`). |
| `RAM` | RAM detectada y slot. |
| `FIN DEL TEST - SISTEMA DETENIDO` | El test ha terminado. |

## 7. Qué prueba cada test

| # | Prueba | Qué comprueba | Fatal |
|---|---|---|---|
| 01 | ROM / arranque | Suma de comprobación de la ROM (`$0000-$7FFD` en 32K, `$0000-$3FFD` en 16K). | Sí |
| 02 | CPU Z80 | 18 subpruebas de instrucciones, flags, pila, registros alternativos, DAA, EXX, etc. | Sí |
| 03 | RAM principal | Patrones `$55`, `$AA`, `$00`, `$FF` y líneas de dirección. Primero la mitad alta; si pasa, comprueba y prueba la mitad baja para confirmar 16, 32 o 64 KB. | Sí |
| 04 | VDP presencia | El flag de VBlank del VDP cambia de 0 a 1. | Sí |
| 05 | VRAM 16K | Escritura y lectura de los 16 KB de VRAM con patrón `L XOR H`. | Sí |
| 06 | VDP modo 0 | Modo texto: nombre, patrón y color de un carácter. | No |
| 07 | VDP modo 2 | Modo gráfico 2: bancos de patrones, nombre y color. | No |
| 08 | VDP sprites | Atributo de sprite y colisión entre dos sprites. | No |
| 09 | VDP interrupción | El VDP genera una interrupción y el manejador la cuenta. | No |
| 10 | PSG sonido | Lectura/escritura de registros del AY-3-8910 y tono de 440 Hz. | No |
| 11 | Teclado | Matriz de teclado estable, sin filas atascadas; no requiere pulsar teclas. | No |
| 12 | Joystick | Dos puertos estables y con valor distinto de cero en reposo. | No |
| 13 | Slots / RAM | Firma de ROM, lectura del registro de slots y detección de RAM en los 4 slots. | No |
| 14 | Informe final | Resume los resultados y detiene el sistema. | — |

## 8. Códigos de fallo

La pantalla de detalle muestra el código en decimal. Esta tabla permite interpretarlo.

### 01 ROM / arranque

| Código | Significado |
|---|---|
| 1 | La suma de comprobación de la ROM no coincide con la guardada en `$7FFE-$7FFF` (32K) o `$3FFE-$3FFF` (16K). Revisar la EPROM, el zócalo o volver a grabar. |

### 02 CPU Z80

Cada código corresponde a una subprueba. Un fallo aquí suele indicar CPU defectuosa o un problema grave de bus.

| Código | Subprueba |
|---|---|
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

### 03 RAM principal

| Código | Significado |
|---|---|
| 1 | Fallo con el patrón `$55`. |
| 2 | Fallo con el patrón `$AA`. |
| 3 | Fallo con el patrón `$00`. |
| 4 | Fallo con el patrón `$FF`. |
| 5 | Fallo en la prueba de líneas de dirección (`valor = L XOR H`). |

La dirección del fallo y los valores esperado/leído aparecen en pantalla. En equipos de 64 KB, los fallos de la mitad baja se muestran en el rango `$0200-$81FF`. Revisar los chips de RAM y sus conexiones.

### 04 VDP presencia

| Código | Significado |
|---|---|
| 1 | El flag de VBlank (bit 7 del registro de estado, puerto `$99`) no cambió de 0 a 1. Revisar el VDP, su reloj y sus conexiones. |

### 05 VRAM 16K

| Código | Significado |
|---|---|
| 1 | Un byte de VRAM no coincide con el patrón escrito. La dirección es una dirección de VRAM. Revisar los chips de VRAM del VDP. |

### 06 VDP modo 0

| Código | Significado |
|---|---|
| 1 | Fallo al leer el nombre, el color o el patrón del carácter de prueba. |
| 2 | Fallo en la tabla de patrones (dirección `$0208`). |

### 07 VDP modo 2

| Código | Significado |
|---|---|
| 1 | Uno de los bancos del modo gráfico 2 no devuelve el valor escrito. La dirección indica el banco. |

### 08 VDP sprites

| Código | Significado |
|---|---|
| 1 | El atributo del sprite leído en `$1B00` no es el esperado. |
| 2 | No se activó el flag de colisión de sprites (bit 5 del registro de estado). |

### 09 VDP interrupción

| Código | Significado |
|---|---|
| 1 | No llegó ninguna interrupción del VDP dentro del tiempo de espera. Revisar la línea de IRQ y el VDP. |

### 10 PSG sonido

| Código | Significado |
|---|---|
| 1 | No se pudo escribir/leer el registro 0 con `$55`. |
| 2 | No se pudo escribir/leer el registro 0 con `$AA`. |
| 3 | No se pudo escribir/leer el registro 1 con `$0C` (registro de 4 bits). |
| 4 | No se pudo conservar/leer el registro 7 (mezclador). |
| 5 | No se pudo escribir/leer el registro 8 con `$0C` (volumen). |

Si el equipo suena pero esta prueba falla, puede que el PSG de esa máquina esté configurado solo para escritura; el fallo es no fatal.

### 11 Teclado

| Código | Significado |
|---|---|
| 1 | Una fila de la matriz devolvió `$00` o cambió entre dos lecturas. La dirección es el número de fila (0–8). Revisar el teclado, el PPI y las resistencias de pull-up. |

### 12 Joystick

| Código | Significado |
|---|---|
| 1 | Un puerto de joystick devolvió un valor inestable o `$00`. La dirección mostrada es `$00A2`. Revisar los puertos y el PSG (R14/R15). |

### 13 Slots / RAM

| Código | Significado |
|---|---|
| 1 | La firma de ROM en `$0000` no es `$C3` (JP). |
| 2 | El registro de slots (`$A8`) no devuelve el valor escrito. |
| 3 | No se encontró el bit de slot de la RAM de 32 KB o 64 KB. |

### 14 Informe final

No genera fallo propio; solo resume.

## 9. Fallos fatales y no fatales

- **Fatales (01–05):** sin ROM, CPU, RAM, VDP o VRAM no se puede seguir. El tester muestra el detalle y se detiene.
- **No fatales (06–13):** el tester muestra el detalle 3 segundos, marca `FALLO` y continúa con las demás pruebas.
- **Omitidos:** si una prueba depende de otra que falló, se marca `OMITIDO` y no se ejecuta. Ejemplo: si el PSG falla, el joystick se omite porque usa el PSG para leer los puertos.

## 10. Solución de problemas

| Síntoma | Qué revisar |
|---|---|
| No aparece nada en pantalla | EPROM mal orientada, patillas dobladas, mal contacto, fuente de alimentación, VDP o RAM. |
| Pantalla con caracteres basura | EPROM mal grabada, velocidad de acceso incorrecta, zócalo, VDP/VRAM. |
| `FALLO` en ROM con código 1 | Volver a grabar la EPROM y verificar; comprobar el zócalo. |
| `FALLO` fatal en RAM | Revisar chips de RAM, soldaduras y líneas de dirección/datos. Anotar dirección y valores. En 64 KB, las direcciones `$0200-$81FF` corresponden a la mitad baja. |
| `FALLO` fatal en VDP/VRAM | Revisar VDP, VRAM, reloj y conexiones. |
| `FALLO` en teclado sin teclado conectado | Es no fatal. Puede deberse a líneas flotantes; revisar pull-ups o el conector. |
| `FALLO` en PSG pero se oye el tono | Posible PSG solo de escritura; el fallo es no fatal. |
| `OMITIDO` en joystick | El PSG falló antes; revisar primero el PSG. |
| El informe dice `HAY FALLOS` | Mirar la lista: las pruebas en `FALLO` tienen su código y dirección en la pantalla de detalle. |
| Se queda en `FALLO FATAL` | Es el comportamiento esperado ante un fallo crítico. Anotar código/dirección y apagar. |

## 11. Datos técnicos

- **ROM de 32 KB:** 32 768 bytes, mapeada en `$0000-$7FFF` (sustituye BIOS + BASIC).
- **ROM de 16 KB:** 16 384 bytes, mapeada en `$0000-$3FFF` (sustituye la BIOS; el área BASIC no se usa).
- **Checksum 32K:** suma de 16 bits de `$0000-$7FFD`, guardada little-endian en `$7FFE-$7FFF`. Español: **`$DE7B`**; inglés: **`$BDF0`**.
- **Checksum 16K:** suma de 16 bits de `$0000-$3FFD`, guardada little-endian en `$3FFE-$3FFF`. Español: **`$DD7F`**; inglés: **`$BCF4`**.
- **VDP:** modo texto 40×24, tabla de nombres `$1800`, patrones `$0000`, color `$2000`, fuente en `$0100`.
- **RAM:** detección automática al arrancar de 16 KB altos (`$C000-$FFFF`), 16 KB bajos (`$8000-$BFFF`) o 32 KB (`$8000-$FFFF`). Durante la prueba 03 se comprueba si hay 64 KB (`$0000-$FFFF`) y se actualiza el informe.
- **Cobertura RAM 64 KB:** 63 KB, desde `$0200` hasta `$FDFF`. Se excluyen 512 bytes al inicio (`$0000-$01FF`, margen de seguridad) y 512 al final (`$FE00-$FFFF`, pila y área de trabajo).
- **Rutina de 64 KB:** se copia a `$F000`, dentro de la mitad alta ya verificada, y se ejecuta con las cuatro páginas mapeadas a RAM. No se copia código a RAM sin probar.
- **Pila:** en la parte alta de la RAM detectada.
- **Área de trabajo:** en `RAMTOP-$100`.
- **Tono PSG:** 440,4 Hz (periodo `$00FE`), aproximadamente 1 segundo.
- **Tiempo de detalle no fatal:** 3 segundos.
- **Informe final:** se queda en pantalla; el sistema no vuelve a BASIC.

## 12. Evidencias y validación

Las **variantes de 32 KB en español e inglés** se han ejecutado en **emu198x-msx 0.48.5** (base de pruebas de desarrollo), **openMSX 22.0** y **blueMSX 2.8.2**. La validación automática se ejecuta sobre emu198x-msx con tres modelos:

- **Sony HB-10P**, 16 KB de RAM: 13 pruebas reales en `PASO` e informe `TODO OK - EQUIPO CORRECTO` con `RAM: 16K SLOT 0`.
- **Yamaha CX5M**, 32 KB de RAM: 13 pruebas en `PASO`; la comprobación de 64 KB se descarta correctamente y el informe muestra `RAM: 32K SLOT 0`.
- **Mitsubishi ML-F80**, 64 KB de RAM: 13 pruebas en `PASO`; el informe muestra `RAM: 64K SLOT 1`.

La comprobación cruzada en openMSX y blueMSX repite la secuencia completa de la variante de 32 KB con 16, 32 y 64 KB:

| Emulador | Versión | Modelo | RAM | Informe | Captura |
|---|---|---:|---:|---|---|
| openMSX | 22.0 | Philips VG 8000/00 | 16 KB | `RAM: 16K SLOT 0` | `docs/img/14_openmsx_16k.png` |
| openMSX | 22.0 | Yamaha CX5M | 32 KB | `RAM: 32K SLOT 0` | `docs/img/15_openmsx_32k.png` |
| openMSX | 22.0 | Mitsubishi ML-F80 | 64 KB | `RAM: 64K SLOT 1` | `docs/img/13_openmsx_64k.png` |
| blueMSX | 2.8.2 | Philips VG-8000 | 16 KB | `RAM: 16K SLOT 0` | `docs/img/16_bluemsx_16k.png` |
| blueMSX | 2.8.2 | Yamaha CX5M-1 | 32 KB | `RAM: 32K SLOT 3` | `docs/img/17_bluemsx_32k.png` |
| blueMSX | 2.8.2 | Mitsubishi ML-F80 | 64 KB | `RAM: 64K SLOT 1` | `docs/img/18_bluemsx_64k.png` |

En todas las combinaciones de la variante de 32 KB el informe fue `TODO OK - EQUIPO CORRECTO`, con 13 pruebas en `PASO`, 0 falladas y 0 omitidas. Solo se sustituyó la BIOS de cada máquina por la ROM del tester; no se alteró el tamaño de RAM del modelo. En **openMSX 22.0** la **Sony HB-10P** pasó a declarar 64 KB, por lo que la configuración de 16 KB se probó con **Philips VG 8000/00** (16 KB en el slot 0). En blueMSX 2.8.2 la máquina `MSX - Sony HB-10P` también declara 64 KB, por lo que la configuración de 16 KB se probó con **Philips VG-8000**.

La **variante de 16 KB** se validó en emu198x-msx 0.48.5 y se comprobó en openMSX 22.0 y blueMSX 2.8.2 con configuraciones de 16, 32 y 64 KB. Como estos emuladores exigen una BIOS de 32 KB, se usó `MSX1TEST16_32K_es.ROM` o `MSX1TEST16_32K_en.ROM`, que conservan el checksum en `$3FFE-$3FFF` y rellenan la mitad superior con `$FF`.

| Emulador | Versión | Modelo | RAM | Informe | Captura |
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

Las capturas `19`–`28` documentan el listado y los informes de esta variante, incluido el título `MSX1 HARDWARE TESTER 16K`.

Además se comprueba:

- fallo fatal de RAM inyectado: detalle y parada, con bus `B16` y datos `B8`;
- fallo fatal en la mitad baja de 64 KB (dirección `$0300`): detalle y parada;
- fallo no fatal de joystick inyectado: detalle, continuación e informe con fallo;
- omisión por dependencia: PSG falla → joystick `OMITIDO`;
- fallo fatal de VRAM inyectado de forma sintética: detalle con bus `B14` y datos `B8`;
- audio capturado y medido en **440,37 Hz**.

openMSX 22.0 y blueMSX 2.8.2 se usaron como comprobación cruzada de las dos variantes en español: ambas arrancan y ejecutan la secuencia completa en esos emuladores, con 16, 32 y 64 KB. En total son 18 combinaciones (dos variantes × tres emuladores × tres tamaños), todas con 13 pruebas en `PASO` e informe `TODO OK - EQUIPO CORRECTO`. La versión en inglés se validó en emu198x-msx con las dos variantes y 16, 32 y 64 KB, y en openMSX 22.0 con 32 KB y 16 KB; en todas ellas el informe fue `ALL OK - SYSTEM CORRECT` con 13 pruebas en `PASS`. Las capturas `13`–`18` de [`docs/img/`](docs/img/) documentan los informes de 16, 32 y 64 KB de la variante de 32 KB; las capturas `19`–`28`, la variante de 16 KB, incluido su título, y las capturas `29`–`32`, la versión inglesa. El audio está en [`docs/audio/tono_440.wav`](docs/audio/tono_440.wav). La validación automática está en [`validation/run_all.py`](validation/run_all.py) y [`validation/openmsx22_check.py`](validation/openmsx22_check.py); el procedimiento manual de blueMSX y la metodología completa de los tres emuladores están en [`validation/README.md`](validation/README.md).

## 13. Seguridad

- Trabaja siempre con el equipo **desconectado** de la red eléctrica.
- Descarga tu electricidad estática antes de tocar chips o la EPROM.
- Respeta la orientación y no fuerces los pines.
- No toques los contactos de la EPROM con los dedos.
- Si no tienes experiencia abriendo el equipo, pide ayuda a alguien con práctica.
