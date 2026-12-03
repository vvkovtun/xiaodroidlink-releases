# XiaoDroidLink 9.04 (versionCode 250) — internal

## What changed

- **Xiaomi CarWith hint** (Xiaomi SU7 owner, Xiaomi 2512BPNDAC, Chinese ROM, 9.02, 30.11): the built-in CarWith (`com.miui.carlink`) connects to the car's CarLink by itself, so the car is not advertised to us ("Looking for the car…"). When the car is not found and CarWith is installed, the status card says so and «Open CarWith» opens its app settings page (Stop, Permissions → Nearby devices). Second button: «Search again». `com.miui.carlink` added to `<queries>`. Text in all 15 languages.
- **Car names from GA** (30.11): Toyota Frontlander (0041/0014), Geely Starship 7 (0011/0024), Geely Galaxy A7 (0014/0015).

## Verified

- Core tests 65/65, build OK. The hint was not seen on a phone with CarWith; whether revoking Nearby devices stops CarWith auto-connect is not verified.
