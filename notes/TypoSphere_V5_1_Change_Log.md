# TypoSphere Studio V5.1 — Settings & Personal Audio

## Purpose
A small sub-version based on V5. It adds a dedicated settings surface while preserving the existing V5 application as its base. It does not replace the app with a demo or overwrite V4/V5.

## Added in this build
- A Settings button opens a separate, keyboard-dismissible panel with General, Advanced, Sound & Audio, and About sections.
- General: theme selector including a device-following theme option, text-size control, language selector, and a simple offline typing practice box reporting elapsed time, characters/minute, words/minute, and conservative heuristic flags.
- Advanced: per-browser visibility switches for Document Learning Lab, Arcade, Kids categories, quick atmosphere controls, and on-screen keyboard helper.
- Advanced: local TXT/CSV import for word/phrase lists into selected practice categories. Built-in entries are retained; custom lists are stored locally and merged on reload.
- Sound & Audio: 14 separate upload slots covering background, welcome, entering a game/section, game music, error, success, completion, exit, button, guide, danger, victory, defeat, and pause/resume sounds. Each slot has a Play test and Remove action.
- Custom audio is stored as a Blob in IndexedDB rather than relying on a fragile file path. File size is limited to 25 MB per clip. Browser/site-data clearing can still erase locally stored data.
- About: creator credit for Mr. Sonu Kumar, a project-vision statement for VisionR, privacy notes, and browser limitations.
- Settings visibility preferences are applied at startup and can be reversed inside Advanced settings.

## Important implementation boundaries
- The new custom-audio slots currently support selecting, storing, previewing, checking, and removing audio. They are **not yet wired into every existing game event or automatic background-music loop**. This must be a separate integration step, with event-by-event testing, before claiming custom audio controls the whole game.
- The typing analysis is offline and heuristic-based. It does not provide a complete dictionary-backed spelling checker or a full grammar engine. Exact target comparison flags differences but cannot reliably classify every difference as spelling versus grammar.
- The device-following theme option uses the browser's `prefers-color-scheme` signal; it cannot detect every device theme customization.
- Imported word lists are stored per language and section. Clearing imported storage may require reloading the page to remove those entries from the current in-memory bank. Built-in words are not intentionally deleted.
- Hiding a section affects its main tab/category visibility; it does not erase data or remove the feature from the HTML source.

## Verification
- JavaScript syntax check with Node.js: passed.
- Duplicate HTML ID audit: passed; no duplicate IDs found.
- File remains self-contained; no external CDN or online API added.
- Real browser interaction testing: not performed here.
- NVDA, Narrator, and TalkBack testing: not performed here.
- Audio format playback and IndexedDB persistence need real-browser testing.

## Suggested test order
1. Open the new HTML file and confirm the original Creator Gate, profile wizard, Classic Learning Studio, Arcade, Learning Lab, history/report/certificate features remain available.
2. Open Settings; switch between all four tabs with mouse and keyboard; close with Escape and confirm focus returns to the Settings button.
3. Test theme, device theme, text size, and language.
4. Hide and re-enable each feature; reload and confirm saved visibility is applied.
5. Import a small TXT list to General words and a separate sentence list; reload and check that built-in entries remain.
6. Upload a small MP3/OGG/WAV file in several audio roles, use Play test, remove it, reload, and verify stored audio state.
7. Test quick typing metrics with correct and intentionally altered text; treat heuristic flags as suggestions, not authoritative grammar results.
8. Repeat with a screen reader and test offline.
