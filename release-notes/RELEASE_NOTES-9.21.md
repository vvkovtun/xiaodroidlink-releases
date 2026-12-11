# XiaoDroidLink 9.21 (versionCode 266) — internal

Перша збірка через **R8**: обфускація нашого коду + ужимання (shrink).

## What changed

- Збірка через R8 замість d8 (`probe/build.sh`, `scripts/build_play_aab.sh`, `scripts/build_dev_apk.sh`; правила `probe/proguard-rules.pro`).
- Внутрішні класи/методи/поля `com.vadym.carprobe.**` обфусковано; компоненти з маніфесту, enum'и, Parcelable й бібліотеки Google Play збережено. Невикористаний код бібліотек вирізано (менший dex).
- Код ідентичний 9.20 (жодних функційних змін) — лише білд.

## Verified

- Builds (APK + AAB), один dex, компоненти збережені, внутрішні імена обфусковано. Рантайм на телефоні — через internal.
