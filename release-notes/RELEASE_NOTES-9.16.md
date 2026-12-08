# XiaoDroidLink 9.16 (versionCode 261) — internal

Решта плану підказок [[support-hints-feature]] одним релізом (за словом Вадима — без дрібних версій).

## What changed

- **Spotify/SoundCloud caption in the car player.** When the current media app is in `AppLauncher.NO_CAR_SOUND`, the music widget subtitle (artist line) is replaced with «Звук грає з телефона, не в машині. Для машини — YouTube Music та інші плеєри.» Reuses the existing `drawStandardMusic` subtitle; standard + day designs (retro not covered).
- **One-time locked-screen card in the app (no push).** If the cast was streaming (`CarLinkService.streaming()`) and the user locks the phone with the power button (`phoneLocked` false→true), `PhoneStatusMonitor` sets `Prefs.lockDropPending`. Next time the app is open **outside the car** (not `isRunning()`) and the helper isn't set up yet (`!Health.projectMediaAllowed`), a blue card appears above the status: title + explanation + «Як налаштувати» (opens the adb page) + «Зрозуміло» (dismiss, `lockCardDone`, never shown again). Shown once ever. Does not overlay or block the connect button (it's a card in the scroll column), never a notification.

## Guardrails (Vadym's concern)

- Card only on the phone app, never on the car screen, never while connected/streaming, never during the connect flow.
- Shown at most once (`lock_card_done`), and only if `project_media` isn't already allowed.

## Verified

- Builds. Not device-tested (locked-screen trigger, Spotify caption) — needs a car session.
