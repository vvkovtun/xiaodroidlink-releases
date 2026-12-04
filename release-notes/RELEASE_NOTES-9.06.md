# XiaoDroidLink 9.06 (versionCode 252) — internal

## What changed

- **Freezes from Google Play (ANR, 26–30.11, Redmi on HyperOS, 9.02 and older)**:
  - YouTube «full screen» button: the search through YouTube's windows ran on the main thread and waited for YouTube — now on the `carlink-a11y` thread.
  - Speed cameras at start: the saved camera list (thousands of points) was parsed on the main thread — now on the road-safety worker thread, before its first tick.
  - Same kind of work moved off the main thread before it showed up in Play: ChatGPT voice button, ChatGPT quick tile, keyboard/system bars check (`getWindows`).
- **Main thread watchdog** (`MainStallWatch`): when the main thread does not answer for more than 1.5 s, its stack goes to the app log (at most once a minute) — such places are now visible in tests and user reports, not only in Play.

## Verified

- Core tests 65/65, build OK. Not verified on a phone or in the car: YouTube full screen and ChatGPT voice were the paths moved.
