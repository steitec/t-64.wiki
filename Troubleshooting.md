# Troubleshooting

**The game list is empty / "keine Spiele"**
The folder must be `/c64/` (lower case) on a FAT32 card, the files must end in `.d64`. Without a card reader:
[[USB tools|USB-Tools]].

**A game loads, but the joystick does nothing**
Many games read the joystick in **port 1**, others in port 2 (default). Open the menu (hold click 1 s) and switch
*Joystick-Port*; t-64 remembers it for this game. Example: Boulder Dash UX1 needs port 1.

**A game hangs while loading or shows a black screen**
The game probably uses its own fast loader or copy protection, which the file-level floppy does not emulate. Try
another version of the game (cracked / 1-file `.d64`). `.g64`, `.tap` and `.crt` are not supported.

**"Diskette nicht ladbar"**
The `.d64` is damaged or is not a 1541 image. The previous disk stays in the drive.

**The game asks to save and fails**
Disk images are read-only.

**A key is not recognized / is too short for the game**
The T-Deck keyboard reports presses only, so keys are held for about 50 ms. Use the joystick where possible;
F-keys, RUN/STOP and RESTORE are in *Sondertasten*.

**The trackball is too sluggish or too twitchy**
Change *Trackball-Halten* in the menu: shorter is more precise, longer moves further per roll.

**No sound**
Check *Lautstaerke* in the menu (0 is silent).

**The screen stays black after power off**
That is the sleep mode of *Ausschalten*: click the trackball to wake the T-Deck.

**The upload script says "no answer from t-64"**
t-64 must be running (not T-Boot or another slot). Close other programs that use the serial port (serial monitor).
