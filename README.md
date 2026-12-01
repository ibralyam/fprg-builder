# FPRG Builder

A browser-based chat app to create and edit Flowgorithm (`.fprg`) flowcharts with live previews. No backend needed.

<details open>
  <summary><h2>Preview</h2></summary>

<table>
  <tr>
    <td colspan="2" align="center">
      <img src="screenshots/Screenshot%202026-12-01%20211817.png" alt="Preview 1" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="screenshots/Screenshot%202026-12-01%20212527.png" alt="Preview 2" width="100%">
    </td>
    <td width="50%" align="center">
      <img src="screenshots/Screenshot%202026-12-01%20211929.png" alt="Preview 3" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="screenshots/Screenshot%202026-12-01%20212207.png" alt="Preview 4" width="100%">
    </td>
    <td width="50%" align="center">
      <img src="screenshots/sistem_pembayaran.png" alt="Preview 5" width="100%">
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="screenshots/Screenshot%202026-12-01%20212238.png" alt="Preview 6" width="100%">
    </td>
  </tr>
</table>

</details>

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
