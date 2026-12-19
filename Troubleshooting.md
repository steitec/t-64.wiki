# Troubleshooting

**"No games found."**
The folder must be `/c64/` (lower case) on a FAT32 card, the files must end in `.d64`, `.crt` or `.t64`
(`.tap`, `.g64`, `.d81` and `.prg` files are not listed, see [[Games]]). Without a card reader:
[[USB tools|USB-Tools]].

**A game loads, but the joystick does nothing**
Many games read the joystick in **port 1**, others in port 2 (default). Open the menu (hold click 1 s) and switch
*Joystick port*; t-64 remembers it for this game. Example: Boulder Dash UX1 needs port 1, Maniac Mansion/Zak McKracken port 2. Trackball left/right on *Joystick port*
switches it at once, so check it if the joystick suddenly stops working in a game that worked before.

**A game hangs while loading or shows a black screen**
The game probably uses its own fast loader or copy protection, which the file-level floppy does not emulate. Try
another version of the game (cracked / 1-file `.d64`). `.g64` and `.tap` are not supported; for some games a `.crt` cartridge version (e.g. EasyFlash) works better.

**"Cannot load disk"**
The `.d64` is damaged or is not a 1541 image. The previous disk stays in the drive.

**The game asks to save and fails**
Disk images are read-only. EasyFlash cartridges save to `<name>.sav` next to the `.crt`.

**A key is not recognized / is too short for the game**
The T-Deck keyboard reports presses only, so keys are held for about 50 ms. Use the joystick where possible;
F-keys, RUN/STOP and RESTORE are in *Special keys*. With the
[T-Keyboard firmware](https://github.com/steitec/t-keyboard/releases/tag/v0.1.0) on the keyboard controller,
keys are held as long as you hold them (see [[Usage]]).

**The trackball is too sluggish or too twitchy**
Change *Trackball hold* in the menu: shorter is more precise, longer moves further per roll. Fast rolling always
holds the direction for at least 150 ms, so even with a short hold time (e.g. 20–60 ms for the pointer in Zak
McKracken) the cursor still crosses the screen quickly.

**No sound**
Check *Volume* in the menu (0 is silent).

**The screen stays black after power off**
That is the sleep mode of *Power off*: click the trackball to wake the T-Deck.

**The upload script says "no answer from t-64"**
t-64 must be running (not T-Boot or another slot). Close other programs that use the serial port (serial monitor).
