# DictaLine

**DictaLine** is a browser-based, line-by-line voice dictation web application built with vanilla HTML, CSS, and JavaScript. Designed specifically for writing notes by hand into a physical notebook, it converts pasted text into paced audio dictation with live visual word tracking, smart word-length pauses, and a responsive interface for both desktop and mobile screens.

> **Built with Gemini:** This project was designed, iterated, and developed with assistance from Google's Gemini AI.

---

## Features

### Dictation & Pacing
* **Line-by-Line Splitting:** Automatically splits pasted text by line breaks while ignoring empty lines, with a one-click **Break** helper to split long paragraphs into 10-word lines.
* **Adjustable Speech Speed (`0.25x` – `1.50x`):** Fine-tune playback rate with a slider or quick presets (`0.35x`, `0.50x`, `0.75x`, `1.00x`).
* **Smart Word-Length Pauses:** Speaks word by word and automatically inserts a pause after each word scaled by its character length, plus a **Word Pause Scale (`0.5x` – `2.5x`)** slider to adjust breathing room.
* **Configurable Line-End Pauses:** Choose between `0s`, `3s`, `6s`, **Auto** (scaled to line length), or **Manual** step mode between lines.
* **Spoken Punctuation Toggle:** Optionally vocalizes punctuation marks (*comma*, *full stop*, *question mark*, *exclamation mark*, *colon*, *semicolon*).
* **System Voice Selector:** Pick from any voice supported by your browser and operating system.

### Visual Tracking & Navigation
* **Spotlight Active Card:** Displays the current line in large, high-contrast typography with `Prev` and `Next` line context previews.
* **Live Word Highlighting & Auto-Scroll:** Highlights the active word as it is spoken and smoothly scrolls long lines to keep the current word centered.
* **Dynamic Remaining-Time Counter:** Calculates and updates the estimated time left to finish writing based on remaining words, speech speed, word pauses, and line-end pauses.
* **Clickable Line Jump List:** Jump directly to any line from the sidebar (or mobile drawer).
* **Session Persistence & Wake Lock:** Automatically saves your text, current line, and preferences in `localStorage`, and uses the Screen Wake Lock API on supported mobile browsers so the display stays awake beside your notebook.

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
