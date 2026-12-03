# XiaoDroidLink 9.02 (versionCode 248) — internal

## What changed

- **Car keyboard in Telegram** (Chura, bZ3X, 8.99, 26.11): Telegram exposes the empty-field hint («Повідомлення») as text, so typing prepended it. `CarAccessibilityService.textOf` now treats text equal to the hint, or Telegram text with the cursor at 0, as empty.
- **Phone speaker during music** (Ilya Fedotov, OnePlus CPH2747, Android 17, 8.98): the phone ignored `setStreamVolume(MUSIC, 0)` (volume stayed 50 through ~50 re-mutes). If volume stays above 0, the music stream is muted with `ADJUST_MUTE` and unmuted on restore.
- **Audio playback log**: `audio playing: usages=[…]` on every change of active players — to see how 2GIS tags voice prompts (12 = navigation guidance cannot be captured).
- **Car names** from GA: MG4 (0044/0014), Tank 400 (001c/0013), BYD Qin L (0036/001c), Xiangwang S7 (0050/0013), Denza N9 (0033/0011), GAC Aion RT (0019/0011); Nissan N7 with the factory code 0001/0001 is recognised by its own name (`OWN_NAMES`).

## Verified

- Core tests 65/65, build OK. Telegram and OnePlus fixes not verified on a device.
