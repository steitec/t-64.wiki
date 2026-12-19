# Installation

There are two ways to get t-64 onto a T-Deck:

| Method | Needs | Notes |
|---|---|---|
| **[With T-Boot from the catalog](#recommended-install-with-t-boot)** (recommended) | [T-Boot](https://github.com/steitec/t-boot) on the T-Deck, WiFi | no computer, sha256 checked, updates from the dashboard |
| [Flash the `.bin` directly](#alternative-flash-the-bin-file-directly) | the release image, SD card or USB + esptool | for devices without WiFi or for testing a build |

Both put t-64 into a **T-Boot slot**. Without T-Boot see [Standalone](#standalone-without-t-boot).

## Recommended: install with T-Boot

The screenshots show a T-Deck with Meshtastic in slot 1 and the SSH terminal t-SSH in slot 2; t-64 replaces t-SSH.

### 0. T-Boot

If T-Boot is not on the T-Deck yet, install it first: open
**[steitec.github.io/t-boot](https://steitec.github.io/t-boot/)** in Chrome, Edge or Firefox (151 or newer), connect the T-Deck by USB and
click **Install T-Boot** (details in the [T-Boot wiki](https://github.com/steitec/t-boot/wiki/Installation)).
Installed firmwares in the slots stay where they are.

T-Boot starts on every power-on. If *Auto-boot last slot* is on, a countdown starts the last firmware; touch the
screen or move the trackball to stay in T-Boot.

**Before:** the dashboard with Meshtastic in slot 1 and t-SSH in slot 2.

<img src="images/install-before.png" alt="T-Boot dashboard before: Meshtastic and t-SSH" width="400">

### 1. Connect to WiFi

Open the **gear** (Settings) → **WiFi** → **Scan & connect**, pick the network and enter the password. The WiFi icon
in the status bar shows the connection. t-64 itself does not need WiFi; it is only needed for the download.

### 2. Open the catalog and find t-64

Tap **Catalog** on the dashboard. T-Boot loads the list of firmwares from the online catalog. t-64 is in the
category **Tools** as **t-64 (C64 Emulator)**; scroll down, type `64` into **Search** or choose **Tools** in the
category filter.

<img src="images/install-catalog.png" alt="Catalog with t-64" width="400">

Tap the entry (or roll the trackball onto it and click).

### 3. Choose a slot

The detail page shows version, size, description and changelog. At the bottom there is one button per slot. Choose
the slot t-64 should go into – here **Slot 2**.

<img src="images/install-details.png" alt="Details of t-64 with the slot buttons" width="400">

A slot that already holds t-64 shows a refresh symbol instead of the download arrow: that is an update.

### 4. Confirm overwriting

If the slot is occupied, T-Boot asks first. Here slot 2 holds t-SSH:

<img src="images/install-confirm.png" alt="Overwrite slot 2 with t-64?" width="400">

**Overwrite** replaces the firmware. The **data folder of the slot is kept**: settings of an earlier t-64 in that slot
(volume, trackball hold, fire key, joystick port per game) stay, and so do the old firmware's data. To start clean,
open **Slots** on the dashboard and tap **✕ Data** next to the slot (clears its folder and settings). The games on the
SD card are not touched either way.

### 5. Download and install

T-Boot downloads the image (about 0.9 MB) straight into the slot and checks it against the sha256 from the catalog.
If the checksum does not match, T-Boot shows *SHA256 mismatch – image rejected*. The download takes about
half a minute.

<img src="images/install-done.png" alt="Installed successfully" width="400">

**Start now** starts t-64 right away; **Dashboard** goes back.

### 6. Start t-64

Tap **Start now**, or on the dashboard tap the t-64 tile (or roll the trackball onto it and click).

<img src="images/gamelist.png" alt="t-64 game list" width="400">

t-64 starts with the game list of the `.d64`, `.crt` and `.t64` files in `/c64/` on the SD card; without games, `q` starts
into BASIC. Put games on the card: [[Games]].

**After:** back in T-Boot, slot 2 shows **t-64 (C64 Emulator)** with its version.

<img src="images/install-after.png" alt="T-Boot dashboard after: Meshtastic and t-64" width="400">

**Back to T-Boot:** hold the trackball click for one second (menu) → **Back to T-Boot**, or switch the T-Deck off
and on.

### Updates

When the catalog has a newer t-64, long-press t-64 on the dashboard and choose **Update**. It opens the catalog
page; install into the **same slot** again (step 3–5). Settings and games are kept.

## Alternative: flash the `.bin` file directly

Each [release](https://github.com/steitec/t-64/releases) has the app image `t-64-vX.Y.Z-app.bin` and `SHA256SUMS`.
The image is a plain app image for a T-Boot slot – **not** a full image with bootloader, so T-Boot must already be
installed.

Download both files and check the image:

```bash
sha256sum -c SHA256SUMS
```

### Via SD card

1. Copy `t-64-vX.Y.Z-app.bin` to the SD card (any folder) and put the card into the T-Deck.
2. In T-Boot tap **SD**, then the file.
3. Choose **Install** and the slot. If the slot is occupied, confirm as in step 4 above.

### Via USB with esptool

Connect the T-Deck by USB (T-Boot or any firmware may be running; if the port is not found, hold the trackball
pressed while plugging in USB for download mode) and write the image to the slot's address:

| Slot | Address |
|---|---|
| Slot 1 | `0x1A0000` |
| Slot 2 | `0x6A0000` |

```bash
pip install esptool
esptool.py --chip esp32s3 write_flash 0x6A0000 t-64-v0.2.1-app.bin   # slot 2
esptool.py --chip esp32s3 write_flash 0x1A0000 t-64-v0.2.1-app.bin   # slot 1
```

On Linux the port is usually `/dev/ttyACM0` (`-p` chooses another one); on Windows a `COM` port. Then switch the
T-Deck off and on: T-Boot starts and shows t-64 in the slot.

Notes:

- esptool **does not ask** before overwriting the slot.
- Write only to `0x1A0000` or `0x6A0000`. Other addresses overwrite T-Boot, the partition table or the data.
- T-Boot recognises the image by its sha256 in the catalog and shows name and version as with a catalog install. A
  self-built image that is not in the catalog appears under its project name.
- Do not use the image for `0x0` or `0x10000`; for a device without T-Boot see below.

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

Installing with T-Boot is recommended. Without it, the **[t-64 web flasher](https://steitec.github.io/t-64/)**
(Chrome, Edge or Firefox 151+, T-Deck connected over USB) installs t-64 on its own. **This replaces T-Boot and the firmwares in its slots.**
To go back, use the [T-Boot web flasher](https://steitec.github.io/t-boot/).

From the source:

```bash
pio run -e tdeck -t upload
```

This writes bootloader, partition table (`partitions_standalone.csv`, one 6 MB app) and t-64. **It replaces
T-Boot and every firmware in its slots.**

## Next

Put some games on the SD card: [[Games]].
