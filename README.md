# Tengu Badge Games

Two games for the TenguCon 3.0 badge (ESP32-S3), made by RetroOctopus ("Will"):

| Game | What it is |
|---|---|
| **Tengu Crawler** | A side-view dungeon crawl: nine floors of coloured doors, a boss at the bottom of each, relics and emblems to find, and secrets for the curious. |
| **Tengu Invaders** | Space-Invaders-style: sixty waves, a bomb, an energy shield, and a giant tengu mothership every tenth wave. |

There are two ways to put them on your badge. Pick one.

## Files

| File | What it is |
|---|---|
| `tengu_badge_games_update.bin` | The firmware update: both games built into the badge's main menu, under **Games**. |
| `tengu_crawler.elf` | Tengu Crawler for the SD card. No flashing. |
| `tengu_invaders.elf` | Tengu Invaders for the SD card. No flashing. |

## Option 1: the SD card (no flashing)

1. Copy `tengu_crawler.elf` and/or `tengu_invaders.elf` to the root of the
   badge's SD card.
2. On the badge, go to **Files**, pick the game, and press A.

The SD versions save to the SD card (Tengu Crawler as `TKNIGHT.SAV`).

## Option 2: the firmware update (games on the main menu)

Flash this once and the badge's main menu gets a **Games** item at the bottom.
Pick a game, play, and B takes you back. No SD card needed, and each game keeps
its own save inside the badge.

Everything else on the badge is the official firmware, unchanged: chat, IR
blaster, nametag, badge swap, LEDs, Phrack, Matrix, Files, Wi-Fi, sponsors and
the scavenger hunt. The update only replaces the firmware itself, so your
nametag, chat settings, saved IR codes and hunt progress stay.

The firmware has been tested on one badge (mine). Flashing is at your own risk;
step 1 is a backup so you can always go back.

You need esptool (`pip install esptool`) and a USB-C cable. Find the badge's
port: `COM3` or similar on Windows (Device Manager, Ports), `/dev/ttyACM0` on
Linux, `/dev/cu.usbmodem...` on macOS. Keep the badge switched on and **don't
press its buttons while esptool is working**. If the badge isn't found: hold
BOOT, tap RESET, release BOOT, and try again.

1. **Back up your badge** (the whole 16 MB flash, a few minutes):

   ```
   esptool --chip esp32s3 -p PORT read-flash 0 ALL my-badge-backup.bin
   ```

   If it stops with "Packet content transfer stopped", add `--no-stub` after
   `-p PORT` (slower, but reliable).

2. **Flash the update:**

   ```
   esptool --chip esp32s3 -p PORT write-flash 0x10000 tengu_badge_games_update.bin
   ```

   esptool checks what it wrote ("Hash of data verified"). Tap RESET, and
   **Games** is at the bottom of the main menu.

3. **To undo,** write your backup back:

   ```
   esptool --chip esp32s3 -p PORT write-flash 0x0 my-badge-backup.bin
   ```

The built-in games keep their own saves inside the badge, separate from the SD
card versions' save files, so they start fresh.

## More about each game

Controls, bosses and the rest are in each game's own README:

- [github.com/RetroOctopus/tengu-crawler](https://github.com/RetroOctopus/tengu-crawler)
- [github.com/RetroOctopus/tengu-invaders](https://github.com/RetroOctopus/tengu-invaders)

## Credits and license

The games are by RetroOctopus ("Will"): [RetroOctopus.com](https://retrooctopus.com),
[github.com/RetroOctopus](https://github.com/RetroOctopus). MIT licensed.

The firmware update is based on the official TenguCon 3.0 badge firmware, build
`69d9791`: [github.com/Maka8295/Badge2026](https://github.com/Maka8295/Badge2026).
Hardware by Jonathan Black; firmware by djnn, Claude and Jonathan. Licensed
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); this modified version
is shared under the same license. What was changed: a Games
menu with the two games built in, and a small save area for each game inside
the badge.
