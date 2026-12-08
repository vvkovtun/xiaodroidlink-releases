# XiaoDroidLink 9.15 (versionCode 260) — internal

## What changed

- **Clear note for DRM video apps (Netflix etc.).** When a known copy-protected video app (Netflix, Disney+, Prime Video, Max, Кинопоиск, ivi, Okko) is fullscreen and the car gets a black picture, we now show a plain one-liner over the black: «<App> не показує відео на екрані машини — так захищає його сам застосунок. Звук працює.» Before, the car just showed black with no explanation — the most common support question («videos don't open»). List `AppLauncher.DRM_BLACK`; the front package comes from `CarAccessibilityService.foregroundPackage()`; the note is drawn in the fullscreen-video block.

## Planned next (9.16)

- Spotify/SoundCloud caption (audio plays from phone, not the car).
- In-app card about locking the phone (no push), plus clearer adb onboarding.

## Verified

- Builds. Not tested on the car with a real DRM app yet; tests not run.
