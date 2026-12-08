# t-64

t-64 is a **Commodore 64 emulator for the LilyGO T-Deck** and **T-Deck Plus**, a port of
[T-HMI-C64](https://github.com/retroelec/T-HMI-C64) by retroelec. It is made for playing C64 games on the go:
the built-in keyboard is the C64 keyboard, the trackball is the joystick, games are `.d64`, `.crt` or `.t64` files on the SD card,
and the SID sound comes out of the built-in speaker.

<img src="images/game.png" alt="Boulder Dash running on the T-Deck" width="320">

## Features

- **Full C64 picture** on the 320×240 display (320×200 plus border).
- **Built-in keyboard** as C64 keyboard; special keys (F1–F8, RUN/STOP, RESTORE …) from the menu.
- **Trackball joystick:** roll = direction, click = fire (Space or A can fire too), port 1 or 2, remembered per game.
- **Games from the SD card:** `.d64` disks, `.crt` cartridges and `.t64` tapes in `/c64/`, game list with autostart.
- **Sound** through the built-in speaker, volume in the menu.
- **USB tools:** copy games to the SD card and take screenshots without a card reader.
- **Runs under [T-Boot](https://github.com/steitec/t-boot)** (install from the T-Boot catalog) or standalone.

## Pages

- [[Installation]] – step by step with T-Boot (recommended), flashing the `.bin`, building from source
- [[Games]] – the SD card folder, which disk images work, copying games over USB
- [[Usage]] – game list, controls, menu, special keys
- [[USB tools|USB-Tools]] – upload, list, delete, screenshots
- [[Troubleshooting]] – games that hang, keys, joystick port
- [[Development]] – project layout, tests, changes to T-HMI-C64
- [[Changelog]] – all versions and their changes

## License

GPL-3.0, like T-HMI-C64. Source: [github.com/steitec/t-64](https://github.com/steitec/t-64).
