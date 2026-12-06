# XiaoDroidLink 9.08 (versionCode 254) — internal

## What changed

- **Navigator voice with «Audio through CarLink».** Android does not let any app capture the voice of Waze, Google Maps or Yandex (usage «navigation guidance»), and the phone speaker is muted while music goes to the car — so without the car's Bluetooth the navigator was silent. Now, while the navigator speaks, the phone speaker opens and the music in the car is ducked (−10 dB, smooth ~0.3 s); after the phrase the music comes back and the phone speaker is muted again.
  - New switch **Navigator voice** in «Notifications and calls» (car screen and phone), on by default. Off — as before (navigator silent). Texts in all 15 languages.
  - Our own voice prompts during CarLink are media audio and are not affected.
- **Huawei: no extra dim.** With the computer helper, «Extra dim» on Huawei darkened the picture in the car as well (black screen, music playing). The app no longer turns it on for Huawei; normal dimming stays. Helper guides got a row for Huawei (choose 3).
- **Azerbaijani guides.** «More: why and other ways» and «Extra features via a computer» open the Azerbaijani pages when the app language is Azerbaijani.
- **Car names** (from analytics): Changan Qiyuan Q05, A05, second code of A06 and Q07, UNI-Z (two codes), UNI-V, Eado; Geely Galaxy E5.

## Verified

- Core tests 65/65, translations 970/970 in every language, build OK.
- Navigator voice: not yet checked with a real car or the car emulator. Huawei: hypothesis from the user's log (black screen right after «extra dim on»), to be confirmed by the user.
