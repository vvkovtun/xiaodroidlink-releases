# XiaoDroidLink 9.20 (versionCode 265) — internal

Виправлено рідкісні зависання (ANR) під час оновлення бази камер — найчастіший ANR за останні 3 тижні (`RoadSafetyServices.travelDirection`, «Input dispatching timed out»).

## What changed

- **Фонові потоки бази камер/тривоги/зарядок** (`carlink-radars`, `carlink-air-alert`, `carlink-chargers`, `carlink-road-safety`) тепер із `THREAD_PRIORITY_BACKGROUND` — довгий парсинг (за кордоном запит на цілу країну, ~4000 камер) більше не відбирає процесор в UI-потоку.
- **`travelDirection` проіндексовано**: замість перебору всіх доріг × вузлів для кожної камери — індекс лише для вузлів-камер (`nodeId → дорога+позиція`), а вузли доріг розбираються раз у `long[]` (менше боксингу `optLong` → менше навантаження на GC). Складність O(камери × дороги × вузли) → ~лінійна. Порядок обходу й вибір напрямку не змінились.

## Verified

- Builds (APK + AAB). Логіка парсингу збережена (поведінка та сама).
