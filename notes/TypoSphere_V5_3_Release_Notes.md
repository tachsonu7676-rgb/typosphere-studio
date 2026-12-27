# TypoSphere Studio V5.3 — Practical Intelligence Upgrade

## Main design decision
The previous build merged 8,048 comma-separated Treasury entries into the default English word list. That made ordinary practice less predictable and could surface rare or awkward terms. V5.3 keeps the full Treasury in the file for advanced/custom use, but ordinary `Words` practice now uses a curated list of 409 practical, familiar English words. `Surprise` practice also uses the curated everyday list plus familiar category words, rather than the entire Treasury.

The curated list is a useful starting bank, not a frequency-certified linguistic corpus. It is intentionally conservative and should be reviewed further with learner testing.

## Added: My Practice Lab
- A dedicated fourth tab that sits alongside Classic, Arcade and Document Learning.
- Users can paste or write their own words, characters, sentences, or paragraphs.
- Quick starters for everyday words, school/study terms, computer/coding terms, useful sentences, and home-row drills.
- Live elapsed time, characters typed, current text mismatches, accuracy, WPM, and CPM.
- Finish-and-save session history stored locally, with JSON export.
- A local coaching heuristic suggests the next useful step from the latest result. It is an offline rule-based coach, not a hosted AI model.
- Exact target matching works on the typed text. Error count reflects mismatches in the current text compared with the target; it is not a full keystroke-by-keystroke error log.

## Added: daily goal and reminder
- Select a daily typing target from 5 to 60 minutes.
- Choose a daily reminder time.
- Local daily progress is saved in browser storage and shown with a progress bar.
- Optional browser notifications request permission explicitly.
- Reminder checks run while the page is open. A standalone offline HTML page cannot guarantee delivery when fully closed or suspended; background notifications generally require a supported installed app/service worker and browser permissions.

## Added: original built-in audio
- Uses the browser's Web Audio API to synthesize short start/finish cues and a soft ambient tone bed.
- No external audio file, CDN, online API, or internet connection is required for the generated sounds.
- Audio starts only after user interaction to comply with browser autoplay restrictions.
- The existing uploaded-audio feature is retained.
- This is generated synthesizer audio, not recorded narration or a professional soundtrack. Speech voices still depend on the device's installed browser voices.

## Other changes
- Tab switching includes the new Personal Practice panel.
- Ordinary English word practice uses practical words by default; advanced vocabulary remains available in the wider bank.
- Session history and goal data are stored in localStorage. Clearing browser/site data can erase this data.
- All features remain in one self-contained HTML file.

## Representative competitor benchmark (not an exhaustive survey)
This is a feature-oriented comparison based on publicly described capabilities, not a claim that every typing app on the internet was tested.

| Product | Publicly described strengths | What TypoSphere should learn |
|---|---|---|
| Monkeytype | Minimal typing tests, common-word default set, custom modes, live speed/accuracy/error feedback, themes, sounds and history/account options | Keep common words as the default; make custom tests and stats immediate and uncluttered |
| TypingClub | Structured lessons, hand-position guidance, stars/badges, games, accessibility, voice-over and replay/progress features | Keep a visible learning path, motivation, accessibility and explainable progress |
| keybr | Weak-key statistics, automatically generated lessons targeting weak keys, gradual letter introduction, speed goals and progress graphs | Add per-key error tracking and adaptive drills as a future priority |

### Sources reviewed
- Monkeytype About / feature description: https://monkeytype.com/about
- TypingClub official site: https://www.typingclub.com/
- keybr project feature description: https://github.com/gadeberg/keybr

## Validation performed
- All three inline JavaScript blocks pass `node --check`.
- Duplicate HTML ID audit passes (246 IDs, no duplicates).
- File remains a single HTML document with no added external dependencies.
- An attempted headless browser interaction test was blocked by the environment's browser navigation policy, so runtime interaction, Web Audio playback, IndexedDB/localStorage behavior on the target Android browser, and notification delivery have **not** been verified in a real browser.
- Before relying on daily reminders, test on the target device: open the file, grant notification permission if supported, keep the page open across the selected reminder time, and verify the notification and in-app fallback.
- The app should be tested with both English and Hindi input, including Devanagari combining characters, before calling the new practice lab production-ready.

## Recommended next development stage
1. Track errors per key and generate weak-key drills (keybr-style, fully offline).
2. Add a true session dashboard with daily/weekly graphs and streaks.
3. Expand the common-word bank through frequency-reviewed, learner-appropriate lists rather than adding every dictionary entry to beginner mode.
4. Build an installable PWA version if reliable background reminders are required; a plain offline HTML file cannot promise them.
5. Browser-test keyboard shortcuts and Hindi text input alongside audio and accessibility.
