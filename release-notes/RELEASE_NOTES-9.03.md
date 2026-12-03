# XiaoDroidLink 9.03 (versionCode 249) — internal

## What changed

- **Leapmotor (0028)** (Robert, A10 0028/001a, Poco X6, 9.02, 29.11; earlier Kichatov B10): the CCCD write before the code was never confirmed, so the code write got 201 (GATT busy) and Android dropped the link after the 30 s ATT timeout. No CCCD write any more (as Samsung CarLink: only `setCharacteristicNotification`); for Leapmotor the client info is written with the car's declared write type (`c.getWriteType()`). New log line `car GATT:` with the properties of client/server info characteristics for every car.
- **MG (0044)** (Vlad Krasnov, MG4, realme RMX5051, 9.01, 28.11): in all 8 sessions the car's CarLink restarted 3–40 s after the song cover (PNG 83–167 KB) — Wi‑Fi and BLE gone for 30–60 s, advertisement counter +1. The cover is not sent to MG (`CarProfile.sendsMusicCover`).
- **Phone rotation** (AEM-Stroy, Lynk & Co 900, Honor ELP-NX9, Android 17, 9.01): after a touch the phone was portrait and Honor applied the forced landscape 40–60 s later — the phone map in the car was black. `RotationController` now checks the real display rotation every 1.5 s and rewrites the setting up to 4 times (90 ↔ 270), with log lines.

## Verified

- Core tests 65/65, build OK. Not verified in a car or on these phones.
