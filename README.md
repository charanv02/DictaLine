# DictaLine

**DictaLine** is a mobile-compatible, browser-based line-by-line voice dictation web application built with vanilla HTML, CSS, and JavaScript. Designed specifically for writing notes by hand into a physical notebook on either a desktop or mobile device, it converts pasted text into paced audio dictation with live visual word tracking, smart word-length pauses, and a responsive layout tailored for phones lying beside a notebook.

> **Built with Gemini:** This project was designed, iterated, and developed with assistance from Google's Gemini AI.

---

## Features

### Mobile & Desktop Compatibility
* **Responsive Mobile Layout (`<= 900px`):** Automatically switches on phones and tablets to a compact, thumb-friendly dictation dock with a slide-over **Text & Voice** drawer so you can write comfortably beside your phone.
* **Screen Wake Lock Support:** Uses the Screen Wake Lock API (`navigator.wakeLock`) on supported mobile browsers to prevent your phone screen from auto-locking mid-dictation.
* **Cross-Platform Browser Support:** Works in modern mobile and desktop browsers (Chrome, Safari, Edge, and Firefox) with zero installation required.

### Dictation & Pacing
* **Line-by-Line Splitting:** Automatically splits pasted text by line breaks while ignoring empty lines, with a one-click **Break** helper to split long paragraphs into 10-word lines.
* **Adjustable Speech Speed (`0.25x` – `1.50x`):** Fine-tune playback rate with a slider or quick presets (`0.35x`, `0.50x`, `0.75x`, `1.00x`).
* **Smart Word-Length Pauses:** Speaks word by word and automatically inserts a pause after each word scaled by its character length, plus a **Word Pause Scale (`0.5x` – `2.5x`)** slider to adjust breathing room.
* **Configurable Line-End Pauses:** Choose between `0s`, `3s`, `6s`, **Auto** (scaled to line length), or **Manual** step mode between lines.
* **Spoken Punctuation Toggle:** Optionally vocalizes punctuation marks (*comma*, *full stop*, *question mark*, *exclamation mark*, *colon*, *semicolon*).
* **System Voice Selector:** Pick from any voice supported by your device and browser.

### Visual Tracking & Navigation
* **Spotlight Active Card:** Displays the current line in large, high-contrast typography with `Prev` and `Next` line context previews.
* **Live Word Highlighting & Auto-Scroll:** Highlights the active word as it is spoken and smoothly scrolls long lines to keep the current word centered.
* **Dynamic Remaining-Time Counter:** Calculates and updates the estimated time left to finish writing based on remaining words, speech speed, word pauses, and line-end pauses.
* **Clickable Line Jump List:** Jump directly to any line from the desktop sidebar or the mobile **Text & Voice** drawer.
* **Session Persistence:** Automatically saves your text, current line, and preferences in `localStorage`.

---

## Keyboard Shortcuts (Desktop)

| Key | Action |
| :--- | :--- |
| `Space` | Play / Pause dictation |
| `W` | Next word |
| `Q` | Previous word |
| `R` | Repeat current line |
| `←` / `→` | Previous / Next line |

---

## Getting Started

No build tools, package managers, or backend servers are required.

dictaline/
├── index.html   # Complete markup, styling, and dictation engine
└── README.md    # Project documentation

*Acknowledgments

    Developed with Gemini, used for UI/UX design, feature ideation, mobile layout adaptation, and iterative code refinement.
##Link
   https://charanv02.github.io/DictaLine/
