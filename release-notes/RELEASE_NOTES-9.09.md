# XiaoDroidLink 9.09 (versionCode 255) — internal

## What changed

- **Navigator voice: car music goes silent while the navigator speaks** (was ducked to 30 %). Vadym tested 9.08 in the car: the voice works, but quiet music under it sounded out of sync — car audio over Wi‑Fi lags behind the phone speaker. Now the music fades out in ~0.15 s (faster than before, so it is gone by the time the phrase starts in the car) and fades back in ~0.3 s, 0.7 s after the phrase ends. The player is not paused.

## Verified

- Build OK. Tests not run (Vadym: quick release). Not yet checked in the car.
