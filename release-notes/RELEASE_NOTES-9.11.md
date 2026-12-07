# XiaoDroidLink 9.11 (versionCode 257) — internal

## What changed

- **Car speed in tenths of km/h.** Nissan (Qashqai 003E/0010, X‑Trail 003E/0016) sends speed in tenths of km/h (up to 1023 = 102 km/h), so the Speed widget showed 300–400 km/h in town. If the car ever sends more than 400, the app divides by 10 for this car model from then on (remembered per vendor/product). The switch «Divide car speed by 10» in the Speed widget settings turns it on or off by hand; once the driver turns it off, it no longer switches on by itself. The divided speed is used everywhere the car speed is used (widget, cameras, map arrow, no editing while driving).

## Verified

- On the test Xiaomi (XDL test, test hook `carspeed`): 120 stays 120; after 900 → 90 and 300 → 30; kept after restart; switch off → 900/950 shown as is, no auto switch; switch on → 90.
- Tests not run. Not checked in a Nissan.
