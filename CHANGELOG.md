# Margin Notes development history

These updates describe the private development build. The [public Android preview](https://github.com/Itzshrvsh/margin-notes/releases/tag/v0.19.0-preview) is a separate download.

## 0.23.6

The private development build now shows a rotating loading animation while fetching the model list or waiting for an AI reply. In **Study and animation settings**, choose **Serious**, **Warm**, **Playful**, **Sarcastic**, or **Match personality**. The wording is generated locally from built-in phrases and uses no AI tokens. **Confetti when ready** is off by default and respects Android's animation setting.

Since the 0.22.0 milestone:

- The notebook library supports search and favorites. Notes can use an infinite canvas or fixed paper sheets, with ruled, dotted, grid, and blank backgrounds.
- Paper row settings align typed notes and AI replies, and keep the full answer available when it exceeds the visible line limit.
- Study packs and supported AI replies can run in the background, with notifications that reopen the original note.
- Generated vector illustrations can play, pause, and scrub through continuous motion. The renderer checks that motion is playable; this is not a guarantee of physical accuracy.

A fresh Android emulator test verified rotating loading text, the success burst, and that empty or cancelled model loads do not celebrate. The Galaxy was not tested for this update. **0.23.6 is a development milestone, not a new public APK.**

## 0.22.0

- JSON backup now preserves study packs, answer versions, layouts, and ink references, and reads earlier backup versions. **Verify a backup file** checks a copy without replacing open notes.
- Interrupted study builds can resume from validated stages already saved on the device. Force Stop still ends the running job; resume is offered after reopening the app.
- Study packs have a large-text reader alongside the canvas.

Current and legacy backup round trips, stage recovery, and background notifications passed Android emulator tests. Physical Galaxy checks are pending. This is a development milestone; the separate public APK under Releases is unchanged.
