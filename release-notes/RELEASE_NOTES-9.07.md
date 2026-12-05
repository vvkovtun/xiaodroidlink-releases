# XiaoDroidLink 9.07 (versionCode 253) — internal

## What changed

- **News channel on Telegram** — https://t.me/xiaodroidlink (English; new cars, features, tips).
  - Settings → «Recommend XiaoDroidLink»: new button **News on Telegram**.
  - One-time invitation on the phone (never on the car screen, never while the car is connected): shown only after the car has connected at least once, and not on the same app opening — at least an hour later. Buttons: Open / Later / No, thanks. «Later» (or closing the window) shows it once more after 7 days, then never. Open, No, or the settings button — never again. It does not appear together with the Google Play review window.
  - Anonymous analytics event `channel_prompt`: `result` = shown | open | later | never | settings, `stage` = 1 | 2 (first or second showing). Not sent when anonymous statistics are off.
  - Texts in all 15 app languages.
- Test hook `channelprompt` (`--es value arm|arm2|state`) for checking the window without a car.

## Verified

- Emulator (Android 16): window appears after a simulated connection; «Later» → not shown on the next opening; second showing after 7 days; second «Later», «No, thanks» and «Open» → never again; «Open» opens t.me/xiaodroidlink.
- Core tests 65/65, translations 968/968 in every language, build OK.
