# TypoSphere Studio V7.0 — Universal Studio

## What changed
- Built as a separate standalone file from the V6.0 Universal Studio build; earlier versions remain untouched.
- Moved theme, ambience, ambient-motion and speech-ducking controls into **Settings → Sound & Audio** instead of the main page.
- Added four quick-action cards for Practice, Story Campaign, Document Learning Lab and My Practice Lab.
- Added an integrated 45-mission Ghost Protocol typing campaign, a 6-stage Skill Map mode, mixed review, stars, local progress, pause/resume, next-mission flow, Auto-Pilot and an accessible text-duel preference. This is a typing-mission campaign layered alongside the existing arcade; it does not replace the original arcade.
- Grouped optional first-run sound/robot/display checkboxes inside a collapsible disclosure.
- Added Sunrise and Studio themes.
- Expanded text scaling to 100–250%, line/letter/word spacing, cursor-size preference, contrast boost, colour-blind palette, dyslexia-friendly presentation, reading ruler, large targets, reduced motion, slow-mode preference, sticky-key guidance, one-handed preference, auto-pause preference, short-text preference, Pomodoro reminders, screen-reader duel preference, voice dictation, switch-control preference, vibration and guided tour controls.
- Saved new preferences under `tsx.settings.v7` with guarded localStorage access.
- Voice dictation is opt-in and feature-detected. Browser speech recognition may use browser/device services; it is not promised to be offline.
- Kept the existing practice, arcade, document, personal lab, history, goals, custom audio roles, imported word lists, and certificates from the base build.

## Important honest limitations
- This is a single-file offline-first web app, not a connected generative-AI app. Coaching and diagnostics remain local/rule-based.
- A web page cannot intercept OS-level force-close shortcuts such as every Alt+F4 action, guarantee notifications while closed, synthesize trusted physical keypresses for sticky keys, or guarantee SpeechRecognition is offline. The controls explain/handle those browser limits rather than falsely claiming otherwise.
- The new 45-mission campaign and 6-stage Skill Map are an additional typing-mission mode. They do not yet reproduce every cinematic dual-lane NULL battle beat described in the prompt; the original arcade remains available separately.

## Validation
- HTML output generated as a separate file.
- Static JavaScript syntax and duplicate-ID checks should be run against the delivered file before production use.
- Full browser regression testing (audio hardware, IndexedDB persistence, notifications, screen readers, voice recognition, mobile vibration and all game paths) was not available in this build environment.
