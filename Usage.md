# Usage

## Starting a game

After start t-64 shows the **game list**.

| Input | Effect |
|---|---|
| Trackball up/down | select |
| Trackball left/right | page |
| Click or Enter | load and start the game |
| `q` or Backspace | no game, start into BASIC |

The game is loaded with `LOAD"*",8,1` and started with `RUN` automatically. Games that start by themselves just
run.

## Controls in the game

| Input | Effect |
|---|---|
| Roll trackball | joystick direction |
| Short click | fire |
| Space or A | fire too, if chosen as *Fire key* in the menu |
| **Hold click 1 s** | **menu** |
| Keyboard | C64 keyboard; Alt + key gives the digits and symbols printed on the keys |

A short roll of the trackball holds the direction for 120 ms (adjustable in the menu: *Trackball hold*). Fast
rolling holds it for at least 150 ms, so a short hold time gives fine steps when rolling slowly and still moves
quickly when rolling fast. Keep rolling to keep moving.

The stock keyboard firmware of the T-Deck reports key presses only, no releases: every key is held for about
50 ms. Games that need a key to be held down are best played with the joystick. The same goes for the *Fire key*:
each press is a short shot; to hold fire, hold the trackball click.

<img src="images/game.png" alt="Boulder Dash" width="320">

## The menu

Hold the trackball click for one second. The game pauses (sound too) while the menu is open.

<img src="images/menu.png" alt="Menu" width="320">

| Item | Effect |
|---|---|
| Continue | back to the game (also `q`) |
| Special keys | send a C64 key the keyboard does not have, see below |
| Change disk/module | game list; the chosen disk is put into the drive, a chosen cartridge is inserted and started |
| Joystick port | `< 1 >` / `< 2 >` with trackball left/right; **remembered per game** |
| Volume | volume, 0–255 in steps of 16 |
| Trackball hold | how long a single trackball pulse holds the direction, 20–250 ms |
| Fire key | `off` / `Space` / `A`: this key is joystick fire instead of a C64 key (since 0.2.1). Take `A` in games that use the space bar, e.g. pause in Maniac Mansion |
| Reset | restart the C64 (the disk stays in the drive) |
| Power off | power off; a trackball click wakes the T-Deck again |
| Back to T-Boot | back to the launcher (only shown under T-Boot) |

The header shows the battery voltage. Settings are saved in flash (NVS); under T-Boot in the slot's own area.

## Special keys

<img src="images/keys.png" alt="Special keys" width="320">

F1–F8, RUN/STOP, RESTORE, C= (Commodore), CTRL, the four cursor keys, CLR/HOME and SHIFT+RUN/STOP. Choose a key
with a click; the menu closes and the key goes to the C64.

## BASIC

Without a game (or `q` in the game list) the C64 starts into BASIC. The keyboard types as on a C64;
`LOAD"$",8` and `LIST` show the directory of the current disk.

<img src="images/basic.png" alt="BASIC" width="320">
