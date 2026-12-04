# Development

t-64 is a fork of [T-HMI-C64](https://github.com/retroelec/T-HMI-C64) with an added board `BOARD_T_DECK`; the
emulator core is unchanged. Upstream is kept as remote `upstream`.

## Building and testing

```bash
pio run -e tdeck        # firmware
pio test -e native      # host tests (Unity) of src/tdeck/logic
```

The hardware-free logic (key mapping, game list, trackball, menu model, text helpers, floppy command checks) lives
in `src/tdeck/logic/` and is tested on the PC; the drivers around it are tested on the device.

## Hardware

| Part | Connection |
|---|---|
| Display ST7789 320×240 | SPI (SCK 40, MOSI 41, MISO 38), CS 12, DC 11, backlight 42 |
| SD card | same SPI bus, CS 39 (bus access serialized with a lock) |
| Keyboard | I2C 0x55 (SDA 18, SCL 8), one ASCII byte per key press |
| Trackball | up 3, down 15, left 1, right 2, click 0 |
| Speaker | I2S MAX98357A (BCLK 7, LRC 5, DOUT 6) |
| Battery | ADC GPIO4, divider 1:2 |
| Power | GPIO10 |

## Files

| File | Contents |
|---|---|
| `src/board/T_Deck.h` | power, chip selects, battery, power off |
| `src/Config.h` (`BOARD_T_DECK`) | pins and drivers |
| `src/fs/SDCardSPI.*` | SD card on the shared SPI bus |
| `src/keyboard/TDeckKB.*` | keyboard (own polling task) |
| `src/joystick/TrackballJoystick.*` | trackball joystick |
| `src/tdeck/TDeckMenu.*`, `TextRenderer.*` | game list and menu, drawn with the C64 font |
| `src/tdeck/SerialUpload.*` | USB commands (upload, screenshot) |
| `src/tdeck/Settings.*`, `TBootMode.h` | NVS settings, T-Boot detection |
| `lib/TBootApi/` | T-Boot's API header (MIT) |
| `scripts/app_desc.py` | sets name `t-64` and the git version in the image |

## T-Boot

t-64 detects T-Boot by the running partition (`ota_0`/`ota_1`). Under T-Boot it stores its settings in the slot's
NVS namespace and offers *Zurueck zu T-Boot*. The image is a plain app image; T-Boot installs it into a 5 MB slot.

## Changes for all boards

`Floppy.cpp` rejects `M-R`/`M-W`/`M-E` commands with missing argument bytes (`30, SYNTAX ERROR`) instead of
reading past the end of the argument buffer (crashed with Boulder Dash UX1).

## Releasing

Tag `vX.Y.Z`, build, attach `.pio/build/tdeck/firmware.bin` as `t-64-vX.Y.Z-app.bin` to the GitHub release, and
add it to the [T-Boot catalog](https://github.com/steitec/t-boot-catalog) with T-Boot's `scripts/catalog_add.py`
(`--url` pointing to the release asset).
