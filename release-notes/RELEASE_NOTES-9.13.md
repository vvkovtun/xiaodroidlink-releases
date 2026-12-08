# XiaoDroidLink 9.13 (versionCode 259) — internal

## What changed

- **Phone dimming default is now 0 % (darker), except Honor.** In 9.12 the default was 1 %. Users (Barmalei, Camry + Huawei) asked for a fully dark phone, so the default is now 0 %. On Honor (Build.BRAND/MANUFACTURER = HONOR) 0 % is `BRIGHTNESS_OVERRIDE_OFF` and turns the car picture black, so there the default stays 1 %. The «Dim phone» setting (Off / 1 % / 0 %) still lets anyone change it by hand.

## Verified

- Builds. Not checked on a real Honor or Huawei; tests not run.
