# Games

## The SD card folder

Games are **`.d64` disk images** and **`.crt` cartridges** in the folder **`/c64/`** on the SD card (FAT32). The
game list shows every `.d64` and `.crt` file there, sorted by name; cartridges end in `[crt]`, underscores are shown
as spaces and long names are cut with `>`.

<img src="images/gamelist.png" alt="Game list" width="320">

Without a card, without the folder or with an empty folder, t-64 shows a hint and starts into BASIC.

## Which images work

| Format | Supported |
|---|---|
| `.d64` (1541 disk) | yes |
| `.g64`, `.nib` (raw GCR disks) | no |
| `.tap` (tape) | no |
| `.crt` (cartridge) | normal 8K/16K/Ultimax, Ocean, Magic Desk, EasyFlash; no freezers, up to 1 MB |
| `.d71`, `.d81` | no |

The floppy is emulated **at file level** through KERNAL hooks, not as a real 1541. Games that load with the
normal KERNAL routines work; games with their **own fast loader or copy protection may hang**. When several
versions of a game are available, pick a cracked or "1-file" `.d64` version (often marked as *cracked*, *fixed* or
*trained*, or released by groups such as Hokuto Force or ONSLAUGHT).

## Cartridges

Cartridges start right away, without loading. EasyFlash games that save to the cartridge flash (e.g. Maniac Mansion,
Zak McKracken) write the changed flash to `<name>.sav` next to the `.crt` a few seconds after saving; the `.crt`
itself is never changed and the save survives power off. To start such a cartridge fresh, delete the `.sav` (e.g.
with `t64_upload.py rm name.sav`, see [[USB tools|USB-Tools]]). Cartridges larger than 1 MB are refused with a
message.

Tested games:

| Game | Notes |
|---|---|
| Boulder Dash (UX1 Trilogy 2023) | plays well; needs **joystick port 1** (set it once in the menu) |
| B.C. II – Grog's Revenge | loads its parts from the disk |
| Defender of the Crown | two-disk versions: change disk in the menu when asked |
| Maniac Mansion, Zak McKracken (EasyFlash `.crt`) | play and save (one save slot per game); save key F2 = *SHIFT+F1* in *Special keys*; trackball hold 20–60 ms for fine cursor steps; joystick port 2; *Fire key* `A` (space is pause) |

Disk images are opened **read-only**: games and programs cannot save to the `.d64` (high scores, save games).
EasyFlash cartridges can save, see above.

## Copying games without a card reader

While t-64 is running, games can be copied over USB:

```bash
~/.platformio/penv/bin/python scripts/t64_upload.py put "Boulder Dash.d64" game2.d64
```

See [[USB tools|USB-Tools]]. A file that is too long to load (more than 240 characters) is not listed; a
damaged image shows *Cannot load disk* and the list again.

## Multi-disk games

Choose *Change disk* in the menu, pick the next disk, and continue. The game keeps running; only the disk is
swapped. If the new disk cannot be loaded, the previous one stays in the drive.
