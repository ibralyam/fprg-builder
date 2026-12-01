# FPRG Builder

A browser-based chat app to create and edit Flowgorithm (`.fprg`) flowcharts with live previews. No backend needed.

## Preview

| Preview 1 | Preview 2 |
|---|---|
| ![Preview 1](screenshots/preview-1.png) | ![Preview 2](screenshots/preview-2.png) |

## Features
- Generate and revise `.fprg` flowcharts from text prompts, images, files, or audio
- Live flowchart diagram preview, XML view, and validation report
- Export flowcharts as `.fprg`, `.svg`, or `.png`
- Local chat history and settings stored in the browser
- Dark and light theme toggle

## How to Use
1. Open the web on [FPRG Builder](https://fprg-builder.my.id/) or [GitHub Pages](https://ibralyam.github.io/fprg-builder/).
2. Open **Settings**, paste your Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey), and save.
3. Type what flowchart you want or attach a reference/file, then send.

## Notes
- Everything runs on the user's device and calls Gemini directly using the user's own API key.
- Chat data and settings stay in your browser (`IndexedDB` / `localStorage`) unless exported.
