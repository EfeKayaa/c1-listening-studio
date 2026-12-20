# C1 Listening Studio

An interactive, single-file classroom Smart Board web app containing **3 complete C1 English Listening (ELT) micro-teaching lessons** with zero external dependencies, zero CDNs, and no build step.

## Included Lessons

1. **The CS Decoder — Corporate & Admin Speak** (`~20 min · 11 slides · 2 listening tracks`)
   - Pragmatics & doublespeak: *Euphemism*, *Hedging & Passive Voice*, *Jargon Stacking*, and multi-trick overlap decoding.
   - Features a Dean's Faculty Meeting call, a Campus LMS outage call, an 8-card flip deck, a Spot Check drill, a Scenario Spinner with 30-second pitch timer, and a 5-item Role-Play Rewrite Challenge.
2. **Spot the Spin — Media Bias & Loaded Language** (`~18 min · 5 slides · 1 listening track`)
   - Media literacy: *Loaded Words*, *False Balance*, and *Emotional Framing*.
   - Features a loaded-headline flip deck, a nightly news bike-lane report, and a Headline Rewrite Lab.
3. **Unreliable Narrators — AI Deepfakes & Hedged Claims** (`~18 min · 5 slides · 1 listening track`)
   - Bias & rhetoric: *Weasel Words*, *Authority Appeals*, and *Unfalsifiable Claims*.
   - Features viral-claim red-flag predictions, an AI exam-leak podcast track, and a Fact-Check Debate Spinner with 30-second rebuttal timer.

## Key Features

- **Single self-contained `index.html`**: Embedded HTML, CSS, JS, and inline SVG artwork—works completely offline in any modern browser.
- **Smart Board optimized**: Single-tap UX (zero drag-and-drop or hover-only controls), oversized high-contrast typography, Fullscreen toggle, floating Presenter Bar, wireless clicker/keyboard shortcuts (`Left`/`Right`, `PageUp`/`PageDown`, `Space`/`P` on listening slides), **Slide Overview** modal with **Skip** toggles, and collapsible **Teacher Notes**.
- **Warm Editorial Light & Warm Espresso Dark Mode**: High-contrast, eye-friendly themes persisted in `localStorage`.
- **Interactive audio player**: Built-in Web Speech API playback out of the box, **1st Listen (Gist)** / **2nd Listen (Flag & Decode)** toggle, **Plain / Neutral / Fact-Checked** side-by-side audio variants, and `↺ -5s` / `+5s ↻` scrub controls.
- **Custom MP3 + Timestamp Calibrator**: Load your own recorded audio file and tap **Calibrate** to capture, save (`localStorage`), or export JSON timestamps for markers `#1–#5`.

## Usage

- **Run locally**: Open `index.html` directly in Chrome, Edge, Firefox, or Safari.
- **Host on Vercel**: Push this repository to GitHub and import it into Vercel as a static site (no build command or output directory required).
