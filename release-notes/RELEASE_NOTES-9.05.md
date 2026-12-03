# XiaoDroidLink 9.05 (versionCode 251) — internal

## What changed

- **Unread messages window** (Play review, 03.12: the messenger on the car screen is unreadable — small, landscape). Tapping a messenger message (banner, «Last message», «Notifications») on the home screen now opens our own window: the unread messages of that app from all its chats (up to 12, newest at the bottom, sender and time, large text), «Read aloud» (all of them) and «Open in …» (the messenger itself, as before). Taken from the app's notifications (MessagingStyle; one message without it). Closes by «Close», a tap outside or after 60 s. Private mode hides names and text. Test hook `messages`.
- **Car names from GA** (01–02.12): Changan Qiyuan Q07, Changan CS75 Plus, Deepal S07, GAC Aion i60, Dongfeng eπ 007, Toyota Highlander, Toyota Corolla, GAC Aion V, Nissan Qashqai, Toyota Corolla Cross.

## Verified

- Core tests 65/65, build OK. Window layout on the emulator (Ukrainian, Russian) with the `messages` hook. Not verified with real Telegram/WhatsApp notifications or in the car.
