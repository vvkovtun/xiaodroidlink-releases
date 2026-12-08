# XiaoDroidLink 9.12 (versionCode 258) — internal

## What changed

- **Phone dimming at 1 % instead of 0.** Brightness 0 in a window is `BRIGHTNESS_OVERRIDE_OFF`; on Honor (90 SS, Changan Qiyuan Q07, Honor NIC-LX1) it turns the backlight off and the car gets a black picture while sound plays. Dimming now goes to 1 %.
- **«Dim phone» choice on the car screen** (settings): Off / 1 % / 0 %, default 1 %. On the phone the switch «Dim to 0 %» does the same (darker, but black car picture on some phones).
- **Car names:** BYD Tang L (0036/0014), Haval Xiaolong Max (001b/0021).

## Verified

- Emulator: the three dim choices can be selected on the car settings screen and are kept.
- Real 1 % vs 0 % brightness not checked on a phone; not checked on Honor. Tests not run.
