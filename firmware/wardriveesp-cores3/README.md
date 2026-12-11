# WardriveESP for the M5Stack CoreS3

RocketGod's WardriveESP 1.7.12, with support for the CoreS3's own screen. It links to Wardrive Go
and scans like any WardriveESP board.

- **Display:** the 2.0" 320x240 ILI9342C (early units) or ILI9342E (later units) screen, driven
  landscape and flipped 180° (MADCTL 0xC8), shows the dashboard: the link state, the big
  network count, mode and channel, captures, and the activity strip. The layout is drawn
  for this panel — the big-screen layout is 320x480 and its bottom half is cut off on a
  240-row screen, so this port adds its own 320x240 layout. The panel variant is picked
  automatically by the DD/CB/D3 key test before the init list is sent.
- **Pages:** three pages, like the bigger screens — dashboard, channels (a 2.4 GHz bar chart
  with the current channel highlighted, plus the 5 GHz bars), and board info (board,
  firmware, link, uptime, captures). The page dots at the bottom show which page you're on.
- **Touch:** the FT6336U touchscreen pages the dashboard — **tap to go to the next page**,
  swipe works too, **hold to go dark** (stealth). The touch coordinates are flipped to
  match the 180° display, so taps land where you touch.
- **Buttons:** two, and neither can page. **POWER** (near the USB-C port) reaches only the
  AXP2101 PMIC's PWRON pin — click to turn on, hold 6 s to turn off; the firmware cannot
  see it at all. **RESET** (on the side with the SD card) is hard-wired to the ESP32's EN
  line — a click reboots the board, hold 3 s for download mode (green LED). Paging is by
  touchscreen only.
- **Power:** the backlight needs the AXP2101 PMIC's DLDO1 at 3.3 V **and** the AW9523B
  expander's P1_7 boost enable high — the probe runs the full M5GFX power-on sequence,
  then both backlight steps, then pulses the LCD reset through the expander. Without both,
  the screen stays dark.
- **Detection:** the board is fingerprinted by the AXP2101 chip ID 0x4A **and** the AW9523B
  ID 0x23 on I2C SDA G12 / SCL G11 @ 400 kHz. The AXP2101 alone also matches the T-Watch
  Ultra, so the expander is what makes it a CoreS3. If detection ever fails, pick the
  board by hand over USB serial (115200 baud) with `board cores3`, then reboot. The pick is
  stored, so it only needs doing once.

The microSD slot is not used (no GPS on this board: the phone stamps locations), so no
runs are saved to the card. The version is still 1.7.12, so the app won't offer an update
to stock WardriveESP — but a future update to a newer stock version would remove the
screen support.

Tested on hardware: flashed, screen working with correct orientation and nothing cut off
at the bottom, tap-to-page working, paired to Wardrive Go and submitting scans.

Source, pins and build steps:
https://github.com/Lunarhop/wardriveesp-cores3
