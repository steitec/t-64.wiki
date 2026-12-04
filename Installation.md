# Installation

## From the T-Boot catalog (recommended)

1. Start [T-Boot](https://github.com/steitec/t-boot) and connect to WiFi.
2. Open the **catalog**; t-64 is listed under **Tools** as *t-64 (C64 Emulator)*.
3. Install it into a free slot. The download is checked against its sha256.

T-Boot shows the slot as **t-64** with its version. From the t-64 menu, *Zurueck zu T-Boot* returns to the
launcher; power-on always starts in T-Boot.

## Release image

Each [release](https://github.com/steitec/t-64/releases) has `t-64-vX.Y.Z-app.bin`, an app image for a T-Boot slot,
and `SHA256SUMS`.

- **From the SD card:** copy the `.bin` to the SD card and install it in T-Boot (SD card → file → slot).
- **Over USB** directly into a slot:

```bash
esptool.py --chip esp32s3 write_flash 0x6A0000 t-64-v0.1.0-app.bin   # slot 2 (slot 1: 0x1A0000)
```

## Building from source

```bash
git clone https://github.com/steitec/t-64.git && cd t-64
pio run -e tdeck        # .pio/build/tdeck/firmware.bin
pio test -e native      # host tests of the T-Deck logic
```

Needs [PlatformIO](https://platformio.org/); the `tdeck` environment fetches pioarduino (Arduino core 3.3.x /
ESP-IDF 5). The app built with ESP-IDF 5 runs fine under the T-Boot bootloader (ESP-IDF 4.4.7). The image's name
and version (`t-64 0.1.0`) come from the git tag.

## Standalone (without T-Boot)

```bash
pio run -e tdeck -t upload
```

This writes bootloader, partition table (`partitions_standalone.csv`, one 6 MB app) and t-64. **It replaces
T-Boot and every firmware in its slots.** Standalone use is untested on hardware.

## Next

Put some games on the SD card: [[Games]].
