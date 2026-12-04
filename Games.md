# Games

## The SD card folder

Games are **`.d64` disk images** in the folder **`/c64/`** on the SD card (FAT32). The game list shows every
`.d64` file there, sorted by name; underscores are shown as spaces and long names are cut with `>`.

<img src="images/gamelist.png" alt="Game list" width="320">

Without a card, without the folder or with an empty folder, t-64 shows a hint and starts into BASIC.

## Which images work

| Format | Supported |
|---|---|
| `.d64` (1541 disk) | yes |
| `.g64`, `.nib` (raw GCR disks) | no |
| `.tap` (tape) | no |
| `.crt` (cartridge) | no |
| `.d71`, `.d81` | no |

The floppy is emulated **at file level** through KERNAL hooks, not as a real 1541. Games that load with the
normal KERNAL routines work; games with their **own fast loader or copy protection may hang**. When several
versions of a game are available, pick a cracked or "1-file" `.d64` version (often marked as *cracked*, *fixed* or
*trained*, or released by groups such as Hokuto Force or ONSLAUGHT).

Tested games:

| Game | Notes |
|---|---|
| Boulder Dash (UX1 Trilogy 2023) | plays well; needs **joystick port 1** (set it once in the menu) |
| B.C. II – Grog's Revenge | loads its parts from the disk |
| Defender of the Crown | two-disk versions: change disk in the menu when asked |

Disk images are opened **read-only**: games and programs cannot save to the `.d64` (high scores, save games).

## Copying games without a card reader

While t-64 is running, games can be copied over USB:

```bash
~/.platformio/penv/bin/python scripts/t64_upload.py put "Boulder Dash.d64" game2.d64
```

See [[USB tools|USB-Tools]]. A file that is too long to load (more than 240 characters) is not listed; a
damaged image shows *Diskette nicht ladbar* and the list again.

## Multi-disk games

Choose *Diskette wechseln* in the menu, pick the next disk, and continue. The game keeps running; only the disk is
swapped. If the new disk cannot be loaded, the previous one stays in the drive.
