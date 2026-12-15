# Margin Notes

**A pen-first AI notebook for Android.** Write, sketch, and type anywhere on the canvas. Ask a question, place the answer next to your work, and follow up in place.

## Public preview

- S Pen or finger ink, typed notes, zoom, light/dark themes, and paper styles.
- Handwriting review, stacked fractions, roots, and powers. Check ambiguous readings before solving.
- Circle a sketch for a vision-capable model; only the selected crop is sent after you approve. Request diagrams and explanations, then continue beside the answer.
- Search an offline note graph with the bundled [Graphify Canvas viewer](https://github.com/Graphify-Labs/graphify), switch to Tree, or copy Graph JSON. The desktop Python CLI is not bundled.
- Generate and score quizzes; try the wet-enamel, wet-streets, clay and architectural-linework style previews.
- Local model servers and HTTPS API keys, model selection, response preferences, reported token usage, and notebook backup/restore. ChatGPT-plan sign-in is not included in the closed-source public build.

The signed ARM64 APK will be listed under [Releases](https://github.com/Itzshrvsh/margin-notes/releases). It installs separately from the private development build.

## Preview license

Copyright © 2026 Sharvesh S. All rights reserved in the original Margin Notes materials.

You may download, install, and run the official unmodified preview APK for personal use, and share a link to the official release. Except as applicable law permits, this permission does not include redistribution, modification, repackaging, rebranding, sale, sublicensing, or copying original code, artwork, or documentation into another product. Statutory exceptions, independent creation, and permissions under third-party licenses are unaffected. GitHub's terms apply to materials hosted here. The preview is supplied as is to the extent permitted by law. Source code and signing keys are not published.

## Privacy and credits

Notes and graph processing are local. Exported backup files are not encrypted, and do not contain provider credentials. When you use AI, your chosen provider receives the question and any selected context you approve. Its policies and fees may apply. [Google ML Kit](https://developers.google.com/ml-kit/terms) runs the handwriting recognizer on-device and may collect SDK operational metrics. The APK includes notices for [Graphify](https://github.com/Graphify-Labs/graphify) and [cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles); their components retain their original licenses.


## Development update: 0.22.0

- JSON backup now preserves study packs, answer versions, layouts, and ink references, and reads earlier backup versions. **Verify a backup file** checks a copy without replacing open notes.
- Interrupted study builds can resume from validated stages already saved on the device. Force Stop still ends the running job; resume is offered after reopening the app.
- Study packs have a large-text reader alongside the canvas.

Current and legacy backup round trips, stage recovery, and background notifications passed Android emulator tests. Physical Galaxy checks are pending. This is a development milestone; the separate public APK under Releases is unchanged.
