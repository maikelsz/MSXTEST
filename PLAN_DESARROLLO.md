# MSX1 HARDWARE TESTER — Informe de análisis y plan de desarrollo

**Versión del documento:** 1.5 (análisis + estado final, con RAM de 64 KB, variantes de 32/16 KB y versiones en español e inglés)
**Fecha:** 2026-12-01
**Estado:** implementado, compilado y validado en emu198x-msx 0.48.5 (las cuatro variantes ES/EN en 16, 32 y 64 KB), en openMSX 22.0 (variantes españolas e inglesas) y en blueMSX 2.8.2 (variantes españolas) (v1.2.0); pendiente de prueba en hardware real.
**Objetivo:** ROM de diagnóstico de hardware MSX1, grabable en EPROM, que sustituye a la ROM principal (BIOS) del equipo. Ejecución 100 % automática, sin teclado ni interacción, con listado de pruebas en pantalla, estado PASO/FALLO por prueba y parada con detalle en los fallos que lo requieren.

---

## 0. Estado final (v1.2.0)

Este documento conserva el análisis y las decisiones iniciales. El resultado implementado se resume aquí; cuando haya contradicción con las secciones 1–9, prevalece esta sección y la documentación final.

### 0.1 Decisiones finales

- **Dos tamaños generados desde el mismo código**: **32 KB** para EPROM 27C256/27256, mapeada en `$0000-$7FFF`, y **16 KB** para EPROM 27C128, mapeada en `$0000-$3FFF`. La variante de 16 KB se descartó en el análisis inicial y se recuperó en la versión 1.1.0.
- **Dos idiomas generados desde el mismo código**: español (`ROM_EN=0`, sufijo `_es`) e inglés (`ROM_EN=1`, sufijo `_en`). Solo cambian los textos visibles; las pruebas, los códigos, el tratamiento de fallos y la detección de RAM son idénticos.
- **14 entradas en pantalla**: 13 pruebas reales y la pantalla de informe final.
- **Checksum de 16 bits**: en `$7FFE-$7FFF` para las variantes de 32 KB (español `$DE7B`, inglés `$BDF0`) y en `$3FFE-$3FFF` para las de 16 KB (español `$DD7F`, inglés `$BCF4`), calculado por `tools/build.py`.
- **Imágenes de 16 KB rellenadas**: `MSX1TEST16_32K_es.ROM` y `MSX1TEST16_32K_en.ROM` (32 KB, mitad superior a `$FF`) para emuladores que exigen BIOS de 32 KB y para 27C256.
- **RAM de 64 KB**: la prueba 03 verifica primero la mitad alta; solo si pasa, copia una rutina a `$F000` (zona ya verificada), comprueba las firmas de `$0000`/`$7FFF` y prueba la mitad baja. En 16 KB se omite; en 32 KB se descarta; en 64 KB se actualiza el informe.
- **Sin teclado ni interacción**: el teclado se prueba de forma pasiva y no se requiere pulsar nada.
- **Fallos fatales 01–05** (ROM, CPU, RAM, VDP, VRAM): detalle y parada.
- **Fallos no fatales 06–13**: detalle 3 segundos y continuación.
- **Dependencias**: las pruebas dependientes se marcan `OMITIDO` si falla un prerrequisito.
- **Idioma**: español e inglés, con fuente ASCII de 96 caracteres sin acentos y tablas de textos seleccionadas por `ROM_EN`.

### 0.2 Matriz final de pruebas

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
| 13 | Slots / RAM extra | ROM, CPU, RAM | No |
| 14 | Informe final | — | — |

### 0.3 Herramientas y entregables finales

- **Ensamblador:** asMSX 1.2.0 (`tools/asmsx.exe`).
- **Emulador de desarrollo:** emu198x-msx 0.48.5, modelos Sony HB-10P (16 KB), Yamaha CX5M (32 KB) y Mitsubishi ML-F80 (64 KB).
- **Comprobación cruzada:** openMSX 22.0 (Philips VG 8000/00 para 16 KB, Yamaha CX5M para 32 KB y Mitsubishi ML-F80 para 64 KB) con las dos variantes españolas y 16, 32 y 64 KB, más las variantes inglesas con 32 KB y 16 KB; blueMSX 2.8.2 (Philips VG-8000, Yamaha CX5M-1 y Mitsubishi ML-F80) con las dos variantes españolas y 16, 32 y 64 KB.
- **Build:** `tools/build.py` (ensambla las cuatro variantes ES/EN, rellena a 32/16 KB, parchea y verifica los cuatro checksums, y genera las dos imágenes de 16 KB rellenadas).
- **Validación:** `validation/run_all.py` + guiones JSON compartidos por idioma + `tools/check_tone.py`; `validation/openmsx22_check.py` para openMSX 22.0 (6 combinaciones ES + 2 EN + listado); `validation/README.md` con la metodología reproducible de los tres emuladores.
- **Entregables:** `build/MSX1TEST32K_es.ROM`, `build/MSX1TEST16K_es.ROM`, `build/MSX1TEST16_32K_es.ROM`, `build/MSX1TEST32K_en.ROM`, `build/MSX1TEST16K_en.ROM`, `build/MSX1TEST16_32K_en.ROM`, `README.md`, `MANUAL.md`, `DESARROLLO.md`, `CHANGELOG.md`, `docs/img/`, `docs/audio/`.
- **Validación obtenida:** 13 pruebas reales en `PASO` con las cuatro variantes en 16, 32 y 64 KB (24 combinaciones: 18 españolas entre emu198x-msx, openMSX y blueMSX, más 6 inglesas entre emu198x-msx y openMSX); informe `RAM: 64K SLOT 1` en Mitsubishi ML-F80; fallo fatal de RAM con bus `B16` y datos `B8`; fallo fatal en la mitad baja de 64 KB (`$0300`); fallo no fatal de joystick; omisión de joystick por fallo de PSG; fallo fatal de VRAM con bus `B14` y datos `B8`; tono medido en 440,37 Hz (error 0,08 %) en ambos idiomas.

---

## 1. Análisis de los proyectos de referencia

### 1.1 `base/testRAM` (A&L Software, 1998)

- ROM de 16 KB con cabecera de cartucho (`AB 10 40...`), pensada para grabar en EPROM y arrancar como cartucho.
- Prueba RAM base, VRAM, memory mapper y MegaRAM con menú interactivo (cursor + espacio).
- Aporta: algoritmos de test de RAM (patrones), detección de mapper/MegaRAM, presentación de resultados.
- Limitación para nuestro caso: **requiere interacción** y no sustituye al BIOS; se carga como cartucho, por lo que depende del BIOS original para arrancar.

### 1.2 `base/msx_diagnostics-master` (NightFox, v1.2.0)

- Proyecto completo en ensamblador Z80 para **asMSX** (formato ROM de 32 KB, librería N'gine).
- Pruebas: SCREEN 0/1/2/3, sprites, color de monitor, teclado, joystick, PSG, mixed mode, system info, RAM layout.
- Aporta: rutinas VDP (modos, tablas, paleta), PSG, teclado, sprites, detección de slots/RAM, estructura de menús y textos.
- Limitación para nuestro caso: **menú interactivo**, pensado como cartucho (no como BIOS), y las pruebas que dependen del usuario (teclado, joystick, PSG audible) no se pueden validar solas.

### 1.3 Conclusión del análisis

Ninguno de los dos sirve tal cual como ROM principal automática. Se reutilizan **ideas, algoritmos y tablas** (patrones de RAM/VRAM, secuencias de inicialización VDP, mapa de teclado, detección de slots), pero el tester se escribe nuevo con estas restricciones:

1. Es la **ROM principal**: no puede llamar al BIOS (ella *es* el BIOS).
2. Debe funcionar **sin teclado** y sin intervención.
3. Debe **caber en la EPROM** y presentar un informe claro.

---

## 2. Restricciones de hardware y de la ROM

### 2.1 La ROM principal del MSX1

- La ROM principal del MSX1 ocupa las páginas de memoria **$0000–$3FFF (BIOS, 16 KB)** y **$4000–$7FFF (BASIC, 16 KB)** al arrancar (fuente: MSX Wiki, *Main-ROM BIOS*).
- En la práctica la mayoría de MSX1 usan **una EPROM de 32 KB (27C256)** con BIOS+BASIC; algunos usan dos de 16 KB (27C128).
- Tras el arranque, el BIOS mapea RAM en $4000–$7FFF y arranca BASIC. **Nuestro tester nunca llega a BASIC**: toma el control en el reset y no cede.
- **Decisión final:** generar **dos tamaños desde el mismo código**: **32 KB** para 27C256/27256 (formato habitual de los MSX1) y **16 KB** para 27C128 (equipos con zócalo nativo de 16 KB), y **dos idiomas** (español e inglés) desde ese mismo código. La variante de 16 KB se descartó inicialmente por simplificar el build y se recuperó en la versión 1.1.0; la versión en inglés se añadió en la 1.2.0. El código ocupa unos 6,9 KB y cabe de sobra en todas las variantes.

### 2.2 Memoria disponible en tiempo de ejecución

- ROM del tester: $0000–$7FFF (32 KB) al arrancar. Código y datos caben sin banqueo.
- RAM garantizada: **$8000–$FFFF (32 KB)**. Los MSX1 de gama baja pueden tener solo 8/16 KB; el tester **detecta el tamaño real** antes de usar la RAM y coloca la pila en la parte alta de lo detectado.
- La RAM extra (los otros 32 KB del total de 64 KB) se detecta y prueba en la prueba 03. La rutina se ejecuta desde `$F000`, dentro de la mitad alta ya verificada, y mapea las cuatro páginas al slot de RAM; no se copia código a RAM sin probar.
- Cobertura en 64 KB: 63 KB (`$0200-$FDFF`). Quedan fuera `$0000-$01FF` (margen de seguridad) y `$FE00-$FFFF` (pila y área de trabajo).

### 2.3 Periféricos a probar (acceso directo, sin BIOS)

| Dispositivo | Acceso | Notas |
|---|---|---|
| VDP TMS9918A/9928/9929 | puertos $98/$99 | VRAM 16 KB, 8 registros, paleta |
| PSG AY-3-8910/YM2149 | puertos $A0–$A2 | sin lectura de registros (solo escritura) |
| PPI 8255 | $A8–$AB | $A8 = registro de slots; $A9 = columnas teclado/joystick 1; $AA = filas teclado (bits 0-3) + cassette; $AB = control |
| Teclado | $AA (fila) → $A9 (columnas) | matriz 9 filas × 8 columnas (72 teclas) |
| Joystick | $A9 (joy 1) / $A8 (joy 2) | direcciones y botones |
| Slots | $A8 (registro primario), $FFFF (subslots) | escaneo de RAM/ROM |

### 2.4 Fuente de caracteres (fuente del BIOS)

El MSX1 guarda la fuente de 8×8 en la ROM del BIOS (puntero `CGTABL` en $0004). Al sustituir la ROM **se pierde la fuente**: hay que incluirla en la imagen y copiarla a VRAM al inicializar.

- Opción recomendada: incluir un subconjunto ASCII (32–126 → 95 caracteres × 8 bytes = 760 B) con acentos y símbolos de estado (✔/✘ o `OK`/`FALLO`).
- Alternativa: fuente completa de 256 caracteres (2 KB) si el espacio lo permite (en 32 KB sobra).

---

## 3. Reutilización de rutinas del BIOS/BASIC (petición del usuario)

### 3.1 ¿Qué se puede reutilizar?

| Rutina BIOS | Dirección | Uso en el tester | ¿Merece la pena? |
|---|---|---|---|
| `CHPUT` | $00A2 | imprimir caracteres | No: depende de variables y tablas del BIOS; reescribir es ~80 bytes |
| `INITXT`/`INIGRP` | $006C/$0072 | inicializar VDP | No: son ~200 bytes y arrastran variables del BIOS |
| `LDIRVM`/`FILVRM` | $005C/$0056 | copiar/rellenar VRAM | Sí, la lógica es trivial (~30 bytes propios) |
| `SNSMAT` | $0141 | leer fila del teclado | Sí, pero son ~20 bytes propios |
| `ENASLT`/`WSLREG` | $0024/$013B | cambiar slots | Sí, pero son ~20 bytes propios |
| `GTSTCK`/`GTTRIG` | $00D5/$00D8 | joystick | No: se lee el PPI directamente |

**Conclusión:** las rutinas del BIOS son pequeñas pero están acopladas a sus variables ($F3xx–$FFFF) y a su inicialización. Importarlas obliga a importar también la inicialización y el área de trabajo, y aun así la ROM quedaría a medias. Para un tester de 32 KB **es más limpio y más pequeño reescribir las 4–5 rutinas necesarias** (salida de texto, copia/relleno VRAM, lectura de teclado, cambio de slot): menos de 1 KB en total.

### 3.2 Opciones si se quiere reutilizar código existente

1. **C-BIOS** (BIOS libre y open source, usado por openMSX): se pueden tomar sus rutinas VDP/teclado/slots y su fuente. Ventaja: legal y probado. Inconveniente: está pensado como BIOS completo; adaptar solo trozos requiere trabajo y su ROM no es de 16/32 KB estándar.
2. **Extraer de la BIOS original** (existe desensamblado comentado: proyecto `msxsyssrc`): técnicamente posible para uso personal, pero **el código es propietario de Microsoft/ASCII** y no se puede distribuir en la ROM del tester. Además arrastra las dependencias comentadas arriba. Solo válido como referencia de estudio.
3. **Fuente de caracteres**: se puede extraer la fuente de la BIOS original (2 KB) para uso personal; para una versión distribuible, usar una fuente libre o generar una propia.

**Decisión propuesta:** escribir las rutinas mínimas propias (opción limpia y legal) y usar una fuente ASCII libre incluida en el proyecto. Se documenta cómo extraer la fuente original para uso personal si se desea.

---

## 4. Flujo de pantalla no interactivo (requisito)

```
┌─────────────────────────────────────────────┐
│  LISTADO DE PRUEBAS                         │
│  0 ARRANQUE ROM ............ ---            │
│  1 CPU Z80 ................. ---            │
│  2 RAM PRINCIPAL ........... ---            │
│  ...                                        │
│ 13 INFORME FINAL ........... ---            │
└─────────────────────────────────────────────┘
        │ (automático, sin teclas)
        ▼
┌─────────────────────────────────────────────┐
│  PRUEBA N: pantalla propia de la prueba     │
│  (patrón de RAM, barras de color, tono...)  │
└─────────────────────────────────────────────┘
        │
        ├── PASO ───────────► vuelve al listado: "N NOMBRE ... PASO"
        ├── FALLO (no fatal) ► detalle 3 s y vuelve al listado: "N NOMBRE ... FALLO"
        └── FALLO (fatal) ──► PANTALLA DE DETALLE y se DETIENE
                               (dirección, chip, esperado/obtenido)
```

- El listado se redibuja tras cada prueba (el estado queda visible).
- Las pruebas **fatales** (sin cuya base no se puede seguir) muestran el detalle y **no vuelven** al listado.
- Las pruebas **no fatales** muestran el detalle 3 s, vuelven al listado marcadas y se continúa.
- Las pruebas cuya dependencia no pasó se marcan **`OMITIDO`** y se continúa.
- Al final: **INFORME FINAL** con el resumen completo y el contador PASO/FALLO/OMITIDO.
- Tiempos: listado inicial 60 tramas (~1 s); detalle no fatal ~3 s; informe tras 120 tramas (~2 s).

---

## 5. Orden de pruebas y dependencias

Cada prueba declara `deps` (máscara de pruebas que deben haber pasado) y `fatal` (si su fallo detiene el equipo). El motor comprueba las dependencias antes de lanzar cada prueba.

| # | Prueba | Depende de | Fatal | Qué verifica | Salida en fallo |
|---|---|---|---|---|---|
| 0 | ROM / ARRANQUE | — | Sí | Checksum de `$0000-$7FFD` contra `$7FFE-$7FFF` | Se detiene |
| 1 | CPU Z80 | 0 | Sí | 18 subpruebas de instrucciones y flags | Código 1–18 |
| 2 | RAM PRINCIPAL | 0,1 | Sí | Patrones `$55`/`$AA`/`$00`/`$FF` y líneas de dirección; fase alta y, si hay 64 KB, fase baja | Dirección, esperado/leído |
| 3 | VDP PRESENCIA | 0,1 | Sí | Flag de VBlank 0→1 | Dirección `$0099` |
| 4 | VRAM 16K | 0,1,3 | Sí | 16 KB con patrón `L XOR H` | Dirección VRAM |
| 5 | VDP MODO 0 | 0,1,3,4 | No | Nombre, color, patrón y última celda | Código 1–2 |
| 6 | VDP MODO 2 | 0,1,3,4 | No | Cinco bancos de VRAM | Código 1 |
| 7 | VDP SPRITES | 0,1,3,4 | No | Atributos y colisión | Código 1–2 |
| 8 | VDP IRQ | 0,1,3 | No | Contador de IRQ con `IM 1` | Código 1 |
| 9 | PSG | 0,1 | No | Registros 0/1/7/8 y tono 440 Hz | Código 1–5 |
| 10 | TECLADO | 0,1 | No | 9 filas estables, sin pulsaciones | Código 1 |
| 11 | JOYSTICK | 0,1,9 | No | Dos puertos estables y distintos de `$00` | Código 1 |
| 12 | SLOTS/RAM | 0,1,2 | No | Firma de ROM, registro `$A8`, RAM en 4 slots | Código 1–3 |
| 13 | INFORME FINAL | — | — | Resumen y contadores | — |

**Justificación del orden:** CPU antes que nada; la RAM se prueba antes de usarla para las pruebas VDP; VDP antes de VRAM; VRAM antes de modos/sprites/IRQ; PSG/teclado/joystick al final porque no bloquean; slots al final porque manipular el registro de slots es lo más arriesgado. La sección 0 y `DESARROLLO.md` son la referencia final.

---

## 6. Presupuesto de ROM (32 KB y 16 KB)

| Bloque | Tamaño real |
|---|---|
| Vectores, arranque y detección de RAM | ~0,6 KB |
| Rutinas VDP/PSG/impresión | ~1,4 KB |
| Pruebas (CPU, RAM, VRAM, VDP, PSG, teclado, joystick, slots) | ~3,5 KB |
| Motor de pantallas y textos | ~1,1 KB |
| Fuente ASCII (96 chars) | 768 B |
| **Total usado (ES)** | **~6,9 KB (`$0000-$1AFD`)** |
| **Total usado (EN)** | **~6,8 KB (`$0000-$1A9C`)** |
| **Libre hasta el checksum (32 KB)** | **~25,2 KB** |
| **Libre hasta el checksum (16 KB)** | **~9,2 KB** |

Las variantes de 32 KB se rellenan con `$00` hasta `$7FFD` y reservan `$7FFE-$7FFF` para el checksum. Las de 16 KB se rellenan hasta `$3FFD` y reservan `$3FFE-$3FFF`. El margen permite añadir pruebas, más idiomas o una fuente más completa sin cambiar el formato de 16 KB.

---

## 7. Herramientas (pequeñas y efectivas)

| Función | Herramienta | Uso real |
|---|---|---|
| Ensamblador | **asMSX 1.2.0** | `tools/asmsx.exe`; sintaxis MSX y salida raw de 32 KB |
| Emulador MSX | **emu198x-msx 0.48.5** | Base de desarrollo: modo headless, `--bios`, `--script`, capturas y audio |
| Comprobación cruzada | **openMSX 22.0 y blueMSX 2.8.2** | Ejecución de la ROM en emuladores independientes |
| Build y checksum | **Python 3** (`tools/build.py`) | Ensambla, rellena, parchea y verifica la imagen |
| Validación | **Python 3** (`validation/run_all.py`) | Ejecuta los guiones y comprueba estados/contadores |
| Análisis de audio | **Python 3 + NumPy** (`tools/check_tone.py`) | Autocorrelación sobre el WAV capturado |
| Generadores | **Python 3** (`make_font.py`, `make_list.py`) | Fuente y listado |

**Por qué emu198x-msx para automatizar:** es un binario único, con modo headless, guiones JSON, capturas y audio, ideal para la validación repetible. openMSX 22.0 y blueMSX 2.8.2 son proyectos mayores y se reservaron para la comprobación cruzada; openMSX se automatiza con `validation/openmsx22_check.py` y blueMSX se comprueba manualmente.

**Flujo de validación automática:**

```
asmsx msx1test.asm                     -> MSX1TEST32K_es.ROM (32 KB, ES)
asmsx msx1test_en.asm                  -> MSX1TEST32K_en.ROM (32 KB, EN)
emu198x-msx --bios MSX1TEST32K_es.ROM \
    --headless --frames N \
    --screenshot salida.png \
    --audio psg.wav                    -> captura del listado/informe
```

Se validó: arranque, listado inicial, cada pantalla de prueba, informe final y **casos de fallo inyectados** (parchear RAM/registros desde el script del emulador, y VRAM de forma sintética) para comprobar la parada con detalle y el bus de direcciones en binario.

---

## 8. Plan de desarrollo por fases

| Fase | Entregable | Criterio de aceptación |
|---|---|---|
| 0. Entorno | asMSX + emu198x-msx instalados; ROM de prueba "hola mundo" que arranca | Captura de pantalla del emulador con texto |
| 1. Núcleo | Reset, init VDP, fuente, motor de listado, motor de pruebas con deps/fatal | Listado visible con todas las pruebas en `---` |
| 2. Pruebas base | CPU, RAM, VDP regs, VRAM | Pasan en emulador; fallo inyectado muestra dirección y se detiene |
| 3. Pruebas VDP | Modos 0/2, sprites, IRQ | Capturas de patrones; IRQ ~50/60 Hz |
| 4. Pruebas I/O | PSG, teclado, joystick, slots | Tono audible en emulador; teclas atascadas detectadas |
| 5. Informe | Pantalla final, contadores, tiempos | Informe completo tras la secuencia |
| 6. Empaquetado | Imagen 32 KB, relleno, checksum, MANUAL | ROM grabable; instrucciones de grabación |
| 7. Validación | Ejecución completa + fallos inyectados | Evidencias (capturas) adjuntas |

---

## 9. Decisiones finales

1. **Tamaño de ROM:** dos variantes desde el mismo código, 32 KB para 27C256/27256 y 16 KB para 27C128. La de 16 KB se recuperó en la versión 1.1.0.
2. **Fuente:** subconjunto ASCII libre de 96 caracteres (`$20-$7F`).
3. **Reutilización BIOS:** rutinas propias mínimas; no se usa C-BIOS ni código propietario.
4. **Fallos no fatales:** marcar `FALLO`, mostrar detalle 3 s y continuar.
5. **Final:** congelar el informe final y detener el sistema.
6. **Idioma:** español e inglés desde el mismo código, sin acentos en la ROM. Se seleccionan con `ROM_EN` y se publican como `_es` y `_en`.
7. **Tiempos:** 60 tramas de listado inicial, 3 s de detalle no fatal y 120 tramas antes del informe.
8. **Teclado:** prueba pasiva de estabilidad, sin pulsaciones.
9. **Variante 16 KB:** activa desde la versión 1.1.0; mismo código, `.SIZE 16`, checksum en `$3FFE-$3FFF` y título `16K`. Para zócalos de 32 KB se ofrece la imagen rellenada y se documenta el adaptador del 27C128.
10. **Dirección y datos en binario:** en fallos de RAM y VRAM, mostrar la dirección seguida de los bits del bus (`B16`/`B14`) y los valores esperado/leído seguidos de su byte en binario (`B8`), para localizar el chip y el bit afectado.
11. **RAM de 64 KB:** detectar y probar 64 KB sin ejecutar código desde RAM no verificada. La fase alta se prueba primero; la rutina de la fase baja se copia a `$F000`, ya verificado. En 16 KB se omite y en 32 KB se descarta.

---

## 10. Entregables finales

- `src/msx1test.asm`, `msx1test16.asm`, `msx1test_en.asm`, `msx1test16_en.asm`, `hw.asm`, `tests.asm`, `ui.asm`, `data.asm` — fuente asMSX del tester en español e inglés.
- `src/list.asm`, `src/font.asm` — listado bilingüe y fuente generados.
- `build/MSX1TEST32K_es.ROM` — imagen española de 32 KB lista para 27C256/27256.
- `build/MSX1TEST16K_es.ROM` — imagen española de 16 KB lista para 27C128.
- `build/MSX1TEST16_32K_es.ROM` — imagen española de 16 KB rellenada a 32 KB para emuladores y 27C256.
- `build/MSX1TEST32K_en.ROM` — imagen inglesa de 32 KB lista para 27C256/27256.
- `build/MSX1TEST16K_en.ROM` — imagen inglesa de 16 KB lista para 27C128.
- `build/MSX1TEST16_32K_en.ROM` — imagen inglesa de 16 KB rellenada a 32 KB para emuladores y 27C256.
- `tools/build.py` — ensamblado, relleno, checksums y verificación de las cuatro variantes.
- `tools/make_font.py`, `tools/make_list.py` — generadores; `make_list.py` produce las tablas ES/EN.
- `tools/check_tone.py` — análisis del tono.
- `validation/run_all.py` y `validation/*.json` — validación reproducible de las cuatro variantes, incluidas `all_pass_64k.json`, `fault_ram64.json` y los guiones `16k_*`.
- `validation/openmsx22_check.py` — comprobación automática de las seis combinaciones españolas, el listado y las dos combinaciones inglesas en openMSX 22.0.
- `validation/README.md` — metodología reproducible de emu198x-msx 0.48.5, openMSX 22.0 y blueMSX 2.8.2.
- `docs/img/`, `docs/audio/` — evidencias, incluidos el informe de 64 KB, el fallo en `$0300`, las capturas `19`–`21` de la variante de 16 KB, las capturas `22`–`28` de su comprobación cruzada y las capturas inglesas `29`–`32`.
- `README.md` — presentación y guía rápida.
- `MANUAL.md` — manual mínimo de usuario.
- `DESARROLLO.md` — documentación de desarrollo.
- `CHANGELOG.md` — cambios consolidados hasta la versión 1.2.0.
- `PLAN_DESARROLLO.md` — este documento.
