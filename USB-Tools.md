# USB tools

While t-64 is running, its USB port accepts a few commands. The scripts in `scripts/` use them; they need Python
with **pyserial**, for example PlatformIO's Python (`~/.platformio/penv/bin/python`). The default port is
`/dev/ttyACM0`; use `-p` for another one.

## Copying games

```bash
python scripts/t64_upload.py put game.d64 other.d64   # copy into /c64/ on the SD card
python scripts/t64_upload.py ls                       # list /c64/
python scripts/t64_upload.py rm game.d64              # delete
```

A file is first written as `.upload.tmp`, checked with CRC32 and only then renamed, so a broken transfer never
leaves a half game in the list. A `.d64` (170 KB) takes about 2.5 s. Restart t-64 (or open *Diskette wechseln*)
to see new games in the list.

Do not overwrite the disk that is currently in the drive while a game is running.

## Screenshots

```bash
python scripts/t64_screenshot.py --scale 2 shot.png
```

Saves what the display shows right now (game, menu or game list) as PNG: 320×240, or 640×480 with `--scale 2`.
The pictures in this wiki were taken this way.

## Protocol

Plain text lines at 115200 baud; answers start with `T64:`, everything else is log output.

| Command | Answer |
|---|---|
| `T64LS` | `T64:F <size> <name>` per file, `T64:END` |
| `T64PUT <name> <size> <crc32>` | `T64:READY`, then the bytes; `T64:ACK` every 4096 bytes, `T64:OK` or `T64:ERR <msg>` |
| `T64RM <name>` | `T64:OK` or `T64:ERR <msg>` |
| `T64SHOT` | `T64:SHOT <w> <h> <border> <16 RGB565 colours>`, 200 × `T64:D <hex>` (two pixels per byte), `T64:END` |

Opening the port must not change DTR/RTS: that resets the ESP32-S3 (and under T-Boot returns to the launcher).
