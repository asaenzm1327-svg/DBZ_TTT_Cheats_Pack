# Dragon Ball Z: Tenkaichi Tag Team — CWCheat Pack (60 FPS + Gameplay, EUR)

CWCheat pack for **Dragon Ball Z: Tenkaichi Tag Team** (PSP), for use with PPSSPP.

It contains:

- **60 FPS** — raises the frame rate from the native **30 FPS** while keeping normal game speed (1x) for combat, physics and animations.
- **30 FPS [Default]** — writes the original instructions back, so you can return to the native frame rate without restarting.
- **D Points 9999999** — a community RAM code for the in-game currency.

The pack covers the European build:

- **EUR** — `ULES-01456` v1.00

It ships as an **English** and a **Spanish** label version (same codes, translated cheat names only). The 60 FPS block was produced by reverse-engineering the decrypted EBOOT (`ULES01456_EBOOT.BIN`) and writing CWCheat 32-bit code-injection patches.

---

## English Version

### What is included

| Region | Game ID | Version | English file | Spanish file |
|---|---|---|---|---|
| EUR | `ULES-01456` | v1.00 | `DBZ_English/ULES01456.ini` | `DBZ_Spanish/ULES01456.ini` |

Both INIs contain the same blocks: `60 FPS`, `30 FPS [Default]` and `D Points 9999999`. Only the cheat names change between languages.

### Language versions

The game stores all of its text in the same executable and the codes patch fixed instructions, so the addresses do **not** depend on the in-game language. `DBZ_English` and `DBZ_Spanish` are provided only so the PPSSPP cheat menu can be read in your preferred language, following the same organization as the other packs in this account: **one language, one INI**.

### Why 30 FPS is the native rate

The game is a fixed-step engine. On every iteration of the main loop it waits for **2 vblanks** of a 60 Hz display and advances the simulation once:

```
30 iterations/s x 2 vblanks = 60 vblanks/s  ->  30 FPS
```

The wait argument comes from a global (`0x08A88FCC`, initialised to `2`), and the loop timestep is `1/30 s` (`0x3D088889`). There is no global delta-time; the `1/30` constant is rebuilt inline at each place where the engine needs it.

The engine also exposes a **frame-count getter** (`0x08837AD8`) that returns the same global. It has **391 callers**, and nearly all of them add the returned value to their own counters (animation frames, logic ticks, timers). This is the reason the well-known one-line 60 FPS code does not work correctly: it only changes the wait, so the loop runs at 60 Hz while every counter keeps advancing by 2 per iteration (120 units/s instead of 30), doubling the game speed.

### The 60 FPS patch

The patch changes **both** sides of the loop:

1. The wait loads `1` instead of the global, so the loop runs at 60 Hz.
2. The frame-count getter returns `1`, so all 391 counter consumers advance once per rendered frame (60 units/s), matching the new rate.
3. All 27 real `1/30` timestep constants become `1/60` (`0x3C888889`), so the simulation advances by the correct amount per iteration.
4. The 3 `30.0f` constants that are paired with a `1/30` in the same function become `60.0f`, keeping their amount/frames conversions in real time.

Because `timestep x FPS` stays equal to 1, combat, physics and animations keep their original speed. The global `0x08A88FCC` is deliberately **left at 2**: the boot loader (`0x08837B40`) and the loading loops keep waiting 2 vblanks, so loading screens and boot stay untouched.

The complete block is **32 fixed 32-bit writes**, all verified against the EBOOT before being emitted:

| CW address | Original | 60 FPS | Purpose |
|---|---|---|---|
| `0x20037AE0` | `0x8C828FCC` | `0x24020001` | getter returns 1 (`li v0,1`) |
| `0x20037DAC` | `0x8E248FCC` | `0x24040001` | wait 1 vblank (`li a0,1`) |
| `0x2008A76C` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x2008AB90` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x200961C0` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x2009E584` | `0x3C053D08` | `0x3C053C88` | `1/30` → `1/60` |
| `0x200AD1F4` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x200BECB4` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x200BEECC` | `0x3C053D08` | `0x3C053C88` | `1/30` → `1/60` |
| `0x200D1920` | `0x3C053D08` | `0x3C053C88` | `1/30` → `1/60` (delay-slot case) |
| `0x200DF06C` | `0x3C053D08` | `0x3C053C88` | `1/30` → `1/60` |
| `0x201150F0` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x20115130` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x20115170` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x201151B0` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x20115E14` | `0x3C053D08` | `0x3C053C88` | `1/30` → `1/60` |
| `0x20117178` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x2011727C` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x2013D2E4` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x201A0150` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x201A12C0` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x201A1D6C` | `0x3C063D08` | `0x3C063C88` | `1/30` → `1/60` |
| `0x201A1DD8` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x201A21D8` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x201A4094` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x201AD500` | `0x3C063D08` | `0x3C063C88` | `1/30` → `1/60` |
| `0x201B0440` | `0x3C053D08` | `0x3C053C88` | `1/30` → `1/60` |
| `0x201B2F0C` | `0x3C053D08` | `0x3C053C88` | `1/30` → `1/60` |
| `0x201C5E5C` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x20115E40` | `0x3C0541F0` | `0x3C054270` | `30.0f` → `60.0f` |
| `0x201A016C` | `0x3C0441F0` | `0x3C044270` | `30.0f` → `60.0f` |
| `0x201B0468` | `0x3C0441F0` | `0x3C044270` | `30.0f` → `60.0f` |

For reference, the injected words are MIPS instructions:

- `0x24020001` = `li v0, 1`
- `0x24040001` = `li a0, 1`
- `0x3C043C88` = `lui $a0, 0x3C88` (the following `ori ..., 0x8889` builds `0x3C888889` = `1/60`)
- `0x3C044270` = `lui $a0, 0x4270` (`0x42700000` = `60.0f`)

`0x3D088889` vs `0x3C888889`: both constants share the same low half, so one write per site is enough.

**Sites deliberately left alone:** 4 of the 31 `1/30` instructions are not part of the simulation (a distance alpha fade at `0x08860F10`, an unidentified impact/effect at `0x08886990`, a boot/UI ramp at `0x089B78AC`, and a dead instruction at `0x0896FBD0`). The divisions by 30 are also untouched: they are stat/display divisors, not the simulation step.

### Known behavior and limitations

- **Real-time speed is preserved** for movement, combat, physics and animation: the simulation step and the frame rate change together.
- **Integer-tick timers may run faster.** Timers that compare the frame counter against a fixed integer threshold (some hitstun, invulnerability and effect durations) are not doubled and can run up to **2x faster** in real time. This is a limitation of the engine, not of the patch.
- A few visual effects (fades, particles) can look different at 60 FPS even when the logic runs at 1x.
- Loading screens and the boot path keep their original pacing (2 vblanks), because their wait code is intentionally left untouched.
- 60 FPS doubles the rendering workload. On a weak device, use the native 30 FPS instead.

### The `30 FPS [Default]` block

In PPSSPP, **disabling a cheat does not undo the memory it already wrote**. To go back to the native 30 FPS after using the 60 FPS block, enable `30 FPS [Default]`: it rewrites the exact original instructions at all 32 patched addresses (the original words are listed in the table above). Do not enable it together with `60 FPS`.

### Gameplay code

| Code | What it does | Notes |
|---|---|---|
| **D Points 9999999** | Keeps the D Points currency at 9,999,999. | Fixed 32-bit RAM write (`_L 0x20DB60C4 0x0098967F`). It targets a runtime heap/save value, so it cannot be verified from the EBOOT. |

The gameplay code is independent from the frame-rate block: you can enable it alone or together with `60 FPS`.

### Codes that were discarded

The EUR section of **CWCheat Database Plus** contains 6 entries, mostly built with dynamic pointer codes (`_L 0x6027F708 ...`). Under PPSSPP's type-6 pointer semantics those lines would write raw values such as `0xC4FDF000` or `0x01010101` into arbitrary heap addresses. They are corrupt or belong to another revision, cannot be verified against the EBOOT, and can damage a save. All of them were discarded, together with a suspicious `D Point 9999999 v2` (`0xF8B34C04`). Only the clean fixed write above was kept, documented as a community RAM code.

### How it was done

1. Extracted the decrypted `EBOOT.BIN` (ELF, MIPS32 little-endian) from the EUR copy of the game.
2. Parsed the ELF headers and the two `PT_LOAD` segments to map file offsets to runtime addresses:
   - `.text` starts at `0x08804040`; the module base is `0x08804000`.
   - CWCheat address = ELF virtual address − `0x08800000` + `0x20000000`.
3. Resolved the import table (`0x08A663E4`, 20-byte entries, 4-byte NIDs, 8-byte stubs) and identified `sceDisplayWaitVblankStartMulti` (NID `0x77ED8B3A`) at stub `0x08A66B94`.
4. Disassembled the main loop and the present path with **Capstone** (MIPS32 LE), found the wait at `0x08837DBC`, the global `0x08A88FCC` initialised to `2` at `0x08837878`, and the frame-count getter at `0x08837AD8` with **391 callers**.
5. Counted every inline `1/30` constant: 31 `lui 0x3D08` sites, of which 27 belong to the simulation. Confirmed that `1/30` → `1/60` needs only the `lui` half because both share `0x8889`. Handled the delay-slot case `0x088D1920` separately.
6. Found the animation path (`0x0889640C`: frame counter × `1/30`) and verified that the new 60 Hz counter plus `1/60` keeps animation in real time.
7. Checked the ~70 `lui 0x41F0` (30.0f) sites and converted only the 3 that are paired with a `1/30` in the same function, preserving their real-time amount/frame conversions.
8. Generated the CWCheat lines with `build_60fps.py`, which asserts every original instruction word against the EBOOT and aborts if any check fails.
9. Produced the `30 FPS [Default]` restore block from the same verified original words, and split the labels into English and Spanish.

### Files

```
DBZ_TTT_Cheats_Pack/
├── README.md
├── analisis_ules01456.txt          (technical analysis, Spanish)
└── DBZ_Tenkaichi_Tag_Team/
    ├── DBZ_English/
    │   └── ULES01456.ini           (EUR, English labels)
    └── DBZ_Spanish/
        └── ULES01456.ini           (EUR, Spanish labels)
```

### How to use in PPSSPP

1. Open PPSSPP and go to **Settings → System**, then enable **"Enable cheats"**.
2. Locate your emulator directory and open the `PSP` folder.
3. Inside `PSP`, open (or create) the `Cheats` folder.
4. Copy **one** `ULES01456.ini` into that `Cheats` folder, choosing the language you want:
   - English labels: `DBZ_English/ULES01456.ini`
   - Spanish labels: `DBZ_Spanish/ULES01456.ini`
5. Start the game, pause it, open the **Cheats** menu and enable **either** `60 FPS` **or** `30 FPS [Default]` (only one at a time), then enable `D Points 9999999` if you want it.

### Critical notes

- **Enable only one frame-rate block at a time.** `60 FPS` and `30 FPS [Default]` write the same 32 addresses.
- **Disabling a cheat does not undo it.** To return to 30 FPS after using 60 FPS, enable `30 FPS [Default]`, not just turn `60 FPS` off.
- Because the English and Spanish INIs share the same file name, keep only **one** of them in the `Cheats` folder at a time.
- The codes target **EUR `ULES-01456` v1.00**. Other regions or revisions may have different addresses.
- The D Points code writes to a runtime address and is not verifiable from the EBOOT; use it on a save you can restore.
- No game files are included in this repository.

### Tools used

- **PPSSPP** — decrypted EBOOT extraction and cheat testing environment
- **Python 3** — ELF parsing, NID/stub scanning, cross-reference analysis and CWCheat line generation
- **Capstone Engine** — MIPS32 little-endian disassembly
- **Git / GitHub** — version control and distribution

### Credits

- **AM SA ([@asaenzm1327-svg](https://github.com/asaenzm1327-svg))** — reverse engineering of the 60 FPS patch, verification of every instruction against the EBOOT, Spanish/English label versions and pack authoring.
- **CWCheat Database Plus** ([Saramagrean/CWCheat-Database-Plus-](https://github.com/Saramagrean/CWCheat-Database-Plus-), also mirrored by [skyksit/ppsspp-cheat](https://github.com/skyksit/ppsspp-cheat)) — original EUR code set that was audited for this pack; only the clean fixed D Points write was kept.
- **Capstone Engine** and **PPSSPP** projects for their open-source tools.
- The PSP/PPSSPP homebrew community for documenting the CWCheat format and the `sceDisplay` NIDs.

### Disclaimer

This pack contains only cheat codes and documentation. It does not include game code, ISOs or copyrighted assets. Use it only with a copy of the game you legally own.

---

## Versión en Español

Pack CWCheat para **Dragon Ball Z: Tenkaichi Tag Team** (PSP), para usar con PPSSPP.

Contiene:

- **60 FPS** — sube la tasa de frames desde los **30 FPS** nativos manteniendo la velocidad normal del juego (1x) en combate, físicas y animaciones.
- **30 FPS [Predeterminado]** — vuelve a escribir las instrucciones originales, para regresar a la tasa nativa sin reiniciar.
- **Puntos D 9999999** — código de RAM de la comunidad para la moneda del juego.

Se cubre la versión europea:

- **EUR** — `ULES-01456` v1.00

Incluye una versión de etiquetas en **inglés** y otra en **español** (los mismos códigos, solo cambian los nombres de los trucos). El bloque de 60 FPS se obtuvo por ingeniería inversa del EBOOT desencriptado (`ULES01456_EBOOT.BIN`) y con parches de inyección de código CWCheat de 32 bits.

### Qué incluye cada archivo

| Región | ID del juego | Versión | Archivo en inglés | Archivo en español |
|---|---|---|---|---|
| EUR | `ULES-01456` | v1.00 | `DBZ_English/ULES01456.ini` | `DBZ_Spanish/ULES01456.ini` |

Ambos INI contienen los mismos bloques: `60 FPS`, `30 FPS [Predeterminado]` y `Puntos D 9999999`. Solo cambian los nombres de los trucos entre idiomas.

### Versiones de idioma

El juego guarda todos sus textos en el mismo ejecutable y los códigos parchean instrucciones fijas, por lo que las direcciones **no** dependen del idioma del juego. `DBZ_English` y `DBZ_Spanish` existen solo para que el menú de trucos de PPSSPP se pueda leer en el idioma que prefieras, siguiendo la misma organización que los demás packs de esta cuenta: **un idioma, un INI**.

### Por qué 30 FPS es la tasa nativa

El juego usa un motor de paso fijo. En cada iteración del bucle principal espera **2 vblanks** de una pantalla de 60 Hz y avanza la simulación una vez:

```
30 iteraciones/s x 2 vblanks = 60 vblanks/s  ->  30 FPS
```

El argumento de espera sale de un global (`0x08A88FCC`, inicializado a `2`), y el paso del bucle es `1/30 s` (`0x3D088889`). No hay un delta-time global: la constante `1/30` se reconstruye en línea en cada lugar donde el motor la necesita.

El motor también expone un **getter del contador de frames** (`0x08837AD8`) que devuelve ese mismo global. Tiene **391 llamadores**, y casi todos suman el valor devuelto a sus propios contadores (frames de animación, ticks de lógica, temporizadores). Por eso el conocido código de 60 FPS de una sola línea no funciona bien: solo cambia la espera, así que el bucle corre a 60 Hz mientras todos los contadores siguen avanzando 2 por iteración (120 unidades/s en vez de 30), duplicando la velocidad del juego.

### El parche de 60 FPS

El parche cambia **las dos caras** del bucle:

1. La espera carga `1` en vez del global, así que el bucle corre a 60 Hz.
2. El getter del contador de frames devuelve `1`, así que los 391 consumidores avanzan una vez por frame renderizado (60 unidades/s), igual que la nueva tasa.
3. Las 27 constantes reales de `1/30` pasan a `1/60` (`0x3C888889`), para que la simulación avance la cantidad correcta por iteración.
4. Las 3 constantes `30.0f` emparejadas con un `1/30` en la misma función pasan a `60.0f`, conservando sus conversiones cantidad/frames en tiempo real.

Como `timestep x FPS` sigue siendo 1, el combate, las físicas y las animaciones conservan su velocidad original. El global `0x08A88FCC` se deja **a 2** a propósito: el cargador de arranque (`0x08837B40`) y los bucles de carga siguen esperando 2 vblanks, así que las pantallas de carga y el arranque no se tocan.

El bloque completo son **32 escrituras fijas de 32 bits**, todas verificadas contra el EBOOT antes de generarse:

| Dirección CW | Original | 60 FPS | Función |
|---|---|---|---|
| `0x20037AE0` | `0x8C828FCC` | `0x24020001` | el getter devuelve 1 (`li v0,1`) |
| `0x20037DAC` | `0x8E248FCC` | `0x24040001` | espera 1 vblank (`li a0,1`) |
| `0x2008A76C` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x2008AB90` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x200961C0` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x2009E584` | `0x3C053D08` | `0x3C053C88` | `1/30` → `1/60` |
| `0x200AD1F4` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x200BECB4` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x200BEECC` | `0x3C053D08` | `0x3C053C88` | `1/30` → `1/60` |
| `0x200D1920` | `0x3C053D08` | `0x3C053C88` | `1/30` → `1/60` (caso delay-slot) |
| `0x200DF06C` | `0x3C053D08` | `0x3C053C88` | `1/30` → `1/60` |
| `0x201150F0` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x20115130` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x20115170` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x201151B0` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x20115E14` | `0x3C053D08` | `0x3C053C88` | `1/30` → `1/60` |
| `0x20117178` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x2011727C` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x2013D2E4` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x201A0150` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x201A12C0` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x201A1D6C` | `0x3C063D08` | `0x3C063C88` | `1/30` → `1/60` |
| `0x201A1DD8` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x201A21D8` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x201A4094` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x201AD500` | `0x3C063D08` | `0x3C063C88` | `1/30` → `1/60` |
| `0x201B0440` | `0x3C053D08` | `0x3C053C88` | `1/30` → `1/60` |
| `0x201B2F0C` | `0x3C053D08` | `0x3C053C88` | `1/30` → `1/60` |
| `0x201C5E5C` | `0x3C043D08` | `0x3C043C88` | `1/30` → `1/60` |
| `0x20115E40` | `0x3C0541F0` | `0x3C054270` | `30.0f` → `60.0f` |
| `0x201A016C` | `0x3C0441F0` | `0x3C044270` | `30.0f` → `60.0f` |
| `0x201B0468` | `0x3C0441F0` | `0x3C044270` | `30.0f` → `60.0f` |

Como referencia, las palabras inyectadas son instrucciones MIPS:

- `0x24020001` = `li v0, 1`
- `0x24040001` = `li a0, 1`
- `0x3C043C88` = `lui $a0, 0x3C88` (el `ori ..., 0x8889` siguiente construye `0x3C888889` = `1/60`)
- `0x3C044270` = `lui $a0, 0x4270` (`0x42700000` = `60.0f`)

`0x3D088889` y `0x3C888889` comparten la mitad baja, por eso basta una escritura por sitio.

**Sitios que se dejan intactos:** 4 de las 31 instrucciones `1/30` no forman parte de la simulación (un fundido alfa por distancia en `0x08860F10`, un impacto/efecto no identificado en `0x08886990`, una rampa de arranque/UI en `0x089B78AC` y una instrucción muerta en `0x0896FBD0`). Las divisiones por 30 tampoco se tocan: son divisores de estadísticas/visualización, no el paso de simulación.

### Comportamiento conocido y limitaciones

- **La velocidad en tiempo real se conserva** en movimiento, combate, físicas y animación: el paso de simulación y la tasa de frames cambian juntos.
- **Los temporizadores de ticks enteros pueden ir más rápido.** Los temporizadores que comparan el contador de frames contra un umbral entero fijo (algunos hitstun, invulnerabilidad y duraciones de efectos) no se duplican y pueden ir hasta **2x más rápido** en tiempo real. Es una limitación del motor, no del parche.
- Algunos efectos visuales (fundidos, partículas) pueden verse distintos a 60 FPS aunque la lógica vaya a 1x.
- Las pantallas de carga y el arranque conservan su ritmo original (2 vblanks), porque su código de espera se deja intacto a propósito.
- 60 FPS duplica la carga de renderizado. En un dispositivo débil, usa los 30 FPS nativos.

### El bloque `30 FPS [Predeterminado]`

En PPSSPP, **desactivar un truco no deshace la memoria que ya escribió**. Para volver a los 30 FPS nativos después de usar el bloque de 60 FPS, activa `30 FPS [Predeterminado]`: vuelve a escribir las instrucciones originales exactas en las 32 direcciones parcheadas (las palabras originales están en la tabla de arriba). No lo actives junto con `60 FPS`.

### Código de jugabilidad

| Código | Qué hace | Notas |
|---|---|---|
| **Puntos D 9999999** | Mantiene la moneda Puntos D en 9.999.999. | Escritura fija de 32 bits en RAM (`_L 0x20DB60C4 0x0098967F`). Apunta a un valor de heap/partida en tiempo de ejecución, por lo que no se puede verificar desde el EBOOT. |

El código de jugabilidad es independiente del bloque de frames: puedes activarlo solo o junto con `60 FPS`.

### Códigos descartados

La sección EUR de **CWCheat Database Plus** contiene 6 entradas, casi todas con códigos de puntero dinámico (`_L 0x6027F708 ...`). Con la semántica de puntero tipo 6 de PPSSPP, esas líneas escribirían valores crudos como `0xC4FDF000` o `0x01010101` en direcciones de heap arbitrarias. Son códigos corruptos o de otra revisión, no se pueden verificar contra el EBOOT y pueden dañar una partida. Se descartaron todos, junto con un sospechoso `D Point 9999999 v2` (`0xF8B34C04`). Solo se conservó la escritura fija limpia de arriba, documentada como código de RAM de la comunidad.

### Cómo se hizo

1. Se extrajo el `EBOOT.BIN` desencriptado (ELF, MIPS32 little-endian) de la copia EUR del juego.
2. Se parsearon las cabeceras ELF y los dos segmentos `PT_LOAD` para mapear offsets de archivo a direcciones de ejecución:
   - `.text` empieza en `0x08804040`; la base del módulo es `0x08804000`.
   - Dirección CWCheat = dirección virtual ELF − `0x08800000` + `0x20000000`.
3. Se resolvió la tabla de imports (`0x08A663E4`, entradas de 20 bytes, NIDs de 4 bytes, stubs de 8 bytes) y se identificó `sceDisplayWaitVblankStartMulti` (NID `0x77ED8B3A`) en el stub `0x08A66B94`.
4. Se desensamblaron el bucle principal y la ruta de presentación con **Capstone** (MIPS32 LE), se encontró la espera en `0x08837DBC`, el global `0x08A88FCC` inicializado a `2` en `0x08837878`, y el getter del contador de frames en `0x08837AD8` con **391 llamadores**.
5. Se contaron todas las constantes `1/30` en línea: 31 sitios `lui 0x3D08`, de los cuales 27 pertenecen a la simulación. Se confirmó que `1/30` → `1/60` solo necesita la mitad del `lui` porque ambas comparten `0x8889`. El caso de delay-slot `0x088D1920` se trató aparte.
6. Se encontró la ruta de animación (`0x0889640C`: contador de frames × `1/30`) y se verificó que el nuevo contador a 60 Hz más `1/60` mantiene la animación en tiempo real.
7. Se revisaron los ~70 sitios `lui 0x41F0` (30.0f) y se convirtieron solo los 3 que están emparejados con un `1/30` en la misma función, conservando sus conversiones cantidad/frames en tiempo real.
8. Se generaron las líneas CWCheat con `build_60fps.py`, que comprueba cada palabra de instrucción original contra el EBOOT y aborta si alguna comprobación falla.
9. Se produjo el bloque de restauración `30 FPS [Predeterminado]` con esas mismas palabras originales verificadas, y se dividieron las etiquetas en inglés y español.

### Archivos

```
DBZ_TTT_Cheats_Pack/
├── README.md
├── analisis_ules01456.txt          (análisis técnico, español)
└── DBZ_Tenkaichi_Tag_Team/
    ├── DBZ_English/
    │   └── ULES01456.ini           (EUR, etiquetas en inglés)
    └── DBZ_Spanish/
        └── ULES01456.ini           (EUR, etiquetas en español)
```

### Cómo usar en PPSSPP

1. Abre PPSSPP, ve a **Ajustes → Sistema** y activa **"Habilitar trucos"**.
2. Localiza el directorio del emulador y abre la carpeta `PSP`.
3. Dentro de `PSP`, abre (o crea) la carpeta `Cheats`.
4. Copia **un** `ULES01456.ini` dentro de esa carpeta `Cheats`, eligiendo el idioma que quieras:
   - Etiquetas en inglés: `DBZ_English/ULES01456.ini`
   - Etiquetas en español: `DBZ_Spanish/ULES01456.ini`
5. Inicia el juego, pausa la partida, abre el menú **Trucos** y activa **o** `60 FPS` **o** `30 FPS [Predeterminado]` (solo uno a la vez), luego activa `Puntos D 9999999` si lo quieres.

### Notas importantes

- **Activa solo un bloque de frames a la vez.** `60 FPS` y `30 FPS [Predeterminado]` escriben las mismas 32 direcciones.
- **Desactivar un truco no lo deshace.** Para volver a 30 FPS después de usar 60 FPS, activa `30 FPS [Predeterminado]`, no basta con desactivar `60 FPS`.
- Como los INI en inglés y español comparten el mismo nombre de archivo, mantén solo **uno** de ellos en la carpeta `Cheats` a la vez.
- Los códigos están hechos para **EUR `ULES-01456` v1.00**. Otras regiones o revisiones pueden tener direcciones distintas.
- El código de Puntos D escribe en una dirección de tiempo de ejecución y no se puede verificar desde el EBOOT; úsalo en una partida que puedas restaurar.
- Este repositorio no incluye archivos del juego.

### Herramientas usadas

- **PPSSPP** — extracción del EBOOT desencriptado y entorno de prueba de trucos
- **Python 3** — parseo ELF, escaneo de NIDs/stubs, análisis de referencias y generación de líneas CWCheat
- **Capstone Engine** — desensamblado MIPS32 little-endian
- **Git / GitHub** — control de versiones y distribución

### Créditos

- **AM SA ([@asaenzm1327-svg](https://github.com/asaenzm1327-svg))** — ingeniería inversa del parche de 60 FPS, verificación de cada instrucción contra el EBOOT, versiones de etiquetas en español/inglés y autoría del pack.
- **CWCheat Database Plus** ([Saramagrean/CWCheat-Database-Plus-](https://github.com/Saramagrean/CWCheat-Database-Plus-), también espejado en [skyksit/ppsspp-cheat](https://github.com/skyksit/ppsspp-cheat)) — conjunto original de códigos EUR que se auditó para este pack; solo se conservó la escritura fija limpia de Puntos D.
- Proyectos **Capstone Engine** y **PPSSPP** por sus herramientas de código abierto.
- Comunidad homebrew de PSP/PPSSPP por documentar el formato CWCheat y los NIDs de `sceDisplay`.

### Aviso legal

Este pack contiene únicamente códigos de trucos y documentación. No incluye código del juego, ISOs ni recursos con derechos de autor. Úsalo solo con una copia del juego que poseas legalmente.

---

## Changelog

**v1.0 — December 2026**
- Initial release for EUR `ULES-01456` v1.00.
- `60 FPS` block: 2 pacing instruction patches (wait + frame-count getter), 27 `1/30` → `1/60` timestep constants and 3 paired `30.0f` → `60.0f` constants (32 writes total).
- `30 FPS [Default]` restore block with the exact original words verified against the EBOOT.
- Audited the EUR CWCheat Database Plus set; kept only the fixed `D Points 9999999` RAM write and documented why the pointer codes were discarded.
- English and Spanish label versions.
