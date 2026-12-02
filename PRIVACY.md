# Privacy

FPRG Builder has no server of its own. It is one static page.

## What is sent

- Your prompts and the files you attach (photos, camera, video, audio, PDF, code) go straight from your browser to the Gemini API at `generativelanguage.googleapis.com`.
- The request uses your own API key.
- Google handles that data under its own terms. Read them before you send private files.

## What is stored on your device

- Chat history is kept in your browser in `IndexedDB` (database `fprg-builder`).
- Settings are kept in `localStorage`, and so is the API key if you choose to remember it.
- Nothing is stored on a server by this project.
- You can export chats as `.json` and delete them from the app.

## What the project owner can see

Nothing. There is no backend, no account and no analytics code in the page.
If the page is hosted at `fprg-builder.my.id` or on GitHub Pages, the host may keep normal web server logs.

## Your API key

- Paste your own key in Settings.
- If "Remember on this device" is on (it is on by default), the key is kept in `localStorage` in your browser. If it is off, the key lives in `sessionStorage` and goes away when you close the tab.
- Use the delete key button in Settings to remove it.
- Do not share screenshots that show the key. If you think it leaked, delete it in Google AI Studio and make a new one.
- Anyone who can open your browser profile can read a remembered key. Do not remember it on a shared computer.
