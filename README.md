<div align="center">

# VOXFOLIO

**Your Story. Your Skills. Your First Impression.**

A browser-native Video CV recording studio featuring a floating Liquid Glass teleprompter, real-time WebGL clarity enhancement, voice-following speech recognition, and instant local recording — all in a single HTML file with zero backend.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open%20Voxfolio-3B6BF6?style=for-the-badge&logo=googlechrome&logoColor=white)](https://krishgoyal31.github.io/voxfolio/)
[![License: MIT](https://img.shields.io/badge/License-MIT-149B63?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-3B6BF6?style=for-the-badge&logo=github)](CONTRIBUTING.md)
[![Zero Backend](https://img.shields.io/badge/Backend-None%20%7C%20100%25%20Client--Side-101624?style=for-the-badge)](#privacy--transparency)

[**Live Demo**](https://krishgoyal31.github.io/voxfolio/) · [**Report Bug**](https://github.com/krishgoyal31/voxfolio/issues/new?labels=bug) · [**Request Feature**](https://github.com/krishgoyal31/voxfolio/issues/new?labels=enhancement) · [**Contributing**](#-contributing)

</div>

<!--
Tip: Once you capture a screenshot or demo GIF, save it to `assets/preview.png` (or `.gif`)
and uncomment the block below to showcase Voxfolio right at the top of your repo:

<p align="center">
  <img src="assets/preview.png" alt="Voxfolio Video CV Studio Preview" width="900" />
</p>
-->

---

## Table of Contents

- [Why Voxfolio?](#-why-voxfolio)
- [Features](#-features)
- [Quick Start](#-quick-start)
- [Teleprompter Modes](#-teleprompter-modes)
- [Keyboard Shortcuts](#-keyboard-shortcuts)
- [Browser Compatibility](#-browser-compatibility)
- [Privacy & Transparency](#-privacy--transparency)
- [Tech Stack & Architecture](#-tech-stack--architecture)
- [Contributing](#-contributing)
- [Roadmap & Good First Issues](#-roadmap--good-first-issues)
- [License](#-license)
- [Author & Support](#-author--support)

---

## Why Voxfolio?

Recording a confident Video CV shouldn't require paid subscriptions, heavy desktop editors, watermarks, or uploading raw footage to third-party servers.

**Voxfolio** gives students, fresh graduates, and professionals a calm, distraction-free recording studio directly inside the browser: write your script, dock the frosted teleprompter right beneath your webcam lens, monitor your microphone, and download a polished video in one take.

- **No sign-up. No cloud uploads. No watermarks.**
- **Zero build step** — runs straight from a single HTML file.
- **Easy to fork, customize, and contribute to** using pure HTML, CSS, and vanilla JavaScript.

---

## Features

### Camera Studio
- **Live HD Preview** targeting `1280×720` @ `30 FPS` via WebRTC (`getUserMedia`).
- **Multi-Device Switching** with camera/microphone dropdowns plus a quick next-camera cycle button and live `devicechange` detection.
- **Real-Time WebGL Clarity Enhancement** applying an unsharp-mask sharpen shader alongside subtle brightness (`+6%`), contrast (`+14%`), and saturation (`+8%`) tuning — with an automatic 2D Canvas filter fallback.
- **Horizontal Mirror Toggle** for natural framing before and during recording.

### Intelligent Floating Teleprompter
- **Docked Beneath Your Lens** so your gaze stays naturally aligned with the camera.
- **Draggable & Resizable** with pointer-capture dragging, double-click header re-docking, automatic viewport clamping, adjustable width (`300px–720px`), and font size (`20px–48px`).
- **Click-to-Jump Navigation** — click any word in the prompter to jump straight to that line.
- **Phonetic Fuzzy Speech Matching** combining phonetic normalization, Levenshtein similarity, common-word weighting, alias mapping, and bounded lookahead (`MAX_JUMP = 12`) so skipped words never derail your flow.
- **Three Seamless Modes** (`Voice`, `Pace`, and `Speed`) with automatic fallback to offline pacing if speech recognition is unavailable or blocked.

### Audio Monitoring & Recording
- **Live dB/RMS Microphone Meter** powered by the Web Audio API `AnalyserNode` with adaptive noise-floor voice-activity detection (VAD), mute/dead-mic warnings, and adjustable mic sensitivity (`0.5–2.2`).
- **3-Second Countdown** with synthesized Web Audio cues and a clear lens-focus indicator.
- **Smart Codec Selection** automatically picking the best supported `MediaRecorder` format (`MP4 / H.264` → `WebM / VP9` → `WebM / VP8` → `WebM`) at `5.5 Mbps` video / `192 kbps` audio.
- **Instant Playback & Export** with an inline preview modal, automatic download, download-again button, `URL.revokeObjectURL()` cleanup between takes, and a `beforeunload` warning while recording.

### Script Workspace & UI
- **Distraction-Free Script Editor** with live word count, estimated speaking duration (`~135 WPM`), and automatic `localStorage` persistence (`placement_studio_script_v2`).
- **Liquid Glass Design System** with multi-tier translucent surfaces, double-rim borders, `@supports` backdrop-filter fallbacks, `prefers-reduced-motion` support, and a single-fold desktop layout that adapts cleanly to tablets and mobile devices.
- **Live-Synced Studio Modals** for **Quick Guide**, **Help & Shortcuts**, and **Studio Settings**.

---

## Quick Start

### Option 1: Use it live (recommended)
Open **[https://krishgoyal31.github.io/voxfolio/](https://krishgoyal31.github.io/voxfolio/)**, allow camera and microphone permissions, and start recording.

### Option 2: Run locally
Because browsers restrict camera and microphone access to secure contexts (`https://` or `http://localhost`), serve the file over a local HTTP server instead of opening it with `file://`:

```bash
# 1. Clone the repository
git clone [https://github.com/krishgoyal31/voxfolio.git](https://github.com/krishgoyal31/voxfolio.git)
cd voxfolio

# 2. Start any local static server
python3 -m http.server 8000
# or with Node.js:
npx serve .
```

Then visit **`http://localhost:8000`** in Chrome, Edge, or Safari. *(You can also use the VS Code **Live Server** extension.)*

---

## Teleprompter Modes

| Mode | How It Advances | Works Offline? | Best For |
| :--- | :--- | :---: | :--- |
| **Voice** (`Word`) | Tracks each spoken word using the Web Speech API (`en-IN`, `en-US`, `en-GB`) + fuzzy phonetic matching | No* | Natural delivery with pauses & ad-libbing |
| **Pace** | Scrolls at your chosen WPM (`90–210`) whenever the mic detects your voice | Yes | Offline practice or unsupported browsers |
| **Speed** | Scrolls continuously at a fixed speed (`1–10`) | Yes | Steady timed reads without mic gating |

*\*If speech recognition is blocked or offline in **Voice** mode, Voxfolio automatically falls back to **Pace** mode so your take stays smooth.*

---

## Keyboard Shortcuts

Shortcuts work whenever focus is outside the script editor, inputs, or dropdowns:

| Key | Action |
| :--- | :--- |
| `Space` | Pause / resume the teleprompter (when open) |
| `→` or `↓` | Step forward one word (`Voice` / `Pace` mode) |
| `←` or `↑` | Step backward one word (`Voice` / `Pace` mode) |
| `Esc` | Close active dialog / playback modal |

*Bonus: Double-click the teleprompter header bar at any time to snap it back beneath your webcam lens.*

---

## Browser Compatibility

| Browser | Camera & Recording | Voice-Follow (`Word`) | Offline (`Pace` / `Speed`) |
| :--- | :---: | :---: | :---: |
| **Google Chrome** | Full | Supported | Full |
| **Microsoft Edge** | Full | Supported | Full |
| **Safari** | Full | Supported | Full |
| **Firefox** | Full | Auto-fallback to `Pace` | Full |

> **Tip:** Recorded container format (`MP4` vs `WebM`) depends on your browser's `MediaRecorder` codec support and is displayed live inside the script panel.

---

## Privacy & Transparency

- **Local Recording & Processing:** Your webcam stream, WebGL enhancement, microphone metering, and video encoding happen entirely inside your browser. Voxfolio has no backend server, no database, and no analytics — your video never leaves your device.
- **Local Script Storage:** Your script is saved exclusively in your browser's `localStorage` under the key `placement_studio_script_v2`.
- **Speech Recognition Disclosure:** When **Voice-Follow (`Word`)** mode is enabled, the browser's built-in `SpeechRecognition` API may route audio through your browser vendor's external speech service (for example, Google's speech servers in Chrome). For 100% offline use, switch to **Pace** or **Speed** mode.

---

## Tech Stack & Architecture

Voxfolio intentionally avoids frameworks and bundlers so anyone can inspect, edit, or host the entire studio in seconds.

- **Markup & Logic:** Vanilla HTML5, CSS3, ES6+ JavaScript
- **Styling:** [Tailwind CSS](https://tailwindcss.com/) (CDN) + custom Liquid Glass CSS design system
- **Typography:** `Plus Jakarta Sans`, `Instrument Serif`, `Inter`, and `JetBrains Mono` via Google Fonts
- **Browser APIs:**
  - `navigator.mediaDevices.getUserMedia` / `enumerateDevices`
  - WebGL (`GLSL` unsharp-mask fragment shader) with 2D Canvas fallback
  - `HTMLCanvasElement.captureStream(30)` + `MediaRecorder`
  - Web Audio API (`AudioContext`, `AnalyserNode`, countdown oscillator tones)
  - Web Speech API (`SpeechRecognition` / `webkitSpeechRecognition`)
  - `localStorage`

### Repository Structure

```text
voxfolio/
├── index.html      # Complete single-file application (UI, CSS, WebGL, recording & teleprompter)
├── README.md       # Project documentation
└── LICENSE         # Open-source license (MIT recommended)
```

> **Note:** All DOM IDs and event bindings live together inside the single HTML entry file. If you refactor styles or layout, please double-check that every JS-referenced ID (`#canvas`, `#raw`, `#tp`, `#script`, `#recBtn`, `#stopBtn`, etc.) remains intact.

---

## Contributing

Contributions, bug reports, UX ideas, and pull requests are genuinely welcome — whether it's your first open-source PR or you're a seasoned web engineer!

### How to Contribute

1. **Fork** the repository.
2. **Create a feature branch:**
   
```bash
   git checkout -b feat/your-feature-name
   
```
3. **Make your changes** and test locally via `http://localhost` (verify camera start, mirroring, clarity toggle, countdown, record/playback/download, script autosave, and teleprompter modes).
4. **Commit with a clear message:**
   
```bash
   git commit -m "feat: add rule-of-thirds framing grid overlay"
   
```
5. **Push** to your fork and open a **Pull Request** describing what changed and why (attach a screenshot or short GIF for UI updates).

### Contribution Guidelines
- Keep the project **single-file, zero-backend, and vanilla JS** unless discussed in an issue first.
- Preserve **local-first privacy** — no external tracking, analytics, or video uploads.
- Keep live video rendering fast: avoid applying CSS blur/filters directly onto the `<canvas>` or animating it during recording.
- Respect `prefers-reduced-motion`, keyboard focus rings, and responsive breakpoints (mobile, laptop, ultrawide).
- Check browser console for zero errors before opening a PR.

---

## Roadmap & Good First Issues

Want to jump in? Here are concrete, high-impact improvements ready for contributors:

- [ ] **Preview-only mirroring:** Mirror the live preview via CSS (`scaleX(-1)`) while keeping the recorded `<canvas>` unmirrored so text, certificates, or badges behind the speaker stay readable.
- [ ] **Countdown beep tail guard:** Delay `beginRecording()` by ~200 ms after the final `880 Hz` countdown beep so laptop microphones don't capture it at `00:00`.
- [ ] **Hyphenated word matching:** Align token splitting between `buildPrompter()` and `speechTokens()` so words like `full-stack` or `real-time` track cleanly in Voice mode.
- [ ] **Speed-mode cursor sync:** Keep `st.idx` synced when scrolling in `Speed` mode so switching back to `Voice` or `Pace` resumes at the visible line.
- [ ] **Persist studio preferences:** Save Mirror, Clarity, font size, prompter width, mic sensitivity, and language settings in `localStorage`.
- [ ] **Custom pronunciation aliases:** Expose user-editable phonetic aliases in Settings (for technical jargon, frameworks, and proper nouns) instead of hardcoded values.
- [ ] **Framing grid overlay:** Optional toggleable rule-of-thirds / eye-line guide over the viewport (excluded from the recorded canvas).
- [ ] **Multi-take gallery:** Keep multiple recorded takes in memory during a session for quick side-by-side comparison before downloading.
- [ ] **WebM duration metadata:** Fix seekable duration headers on Chromium WebM recordings inside `<video controls>`.
- [ ] **Self-hosted / offline bundle option:** Optional local font & CSS mode for completely air-gapped environments.

---

## License

This project is intended to be distributed under the **[MIT License](LICENSE)** — free to use, modify, fork, and distribute with attribution.

---

## Author & Support

Created by **Krish Goyal** ([@krishgoyal31](https://github.com/krishgoyal31))

- **Live Studio:** [https://krishgoyal31.github.io/voxfolio/](https://krishgoyal31.github.io/voxfolio/)
- **Source & Issues:** [https://github.com/krishgoyal31/voxfolio](https://github.com/krishgoyal31/voxfolio)

If Voxfolio helped you nail your Video CV or placement introduction, consider giving the repo a **star** — it helps other students and job seekers find it!
