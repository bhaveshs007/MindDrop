# MindDrop — Voice-first personal diary

MindDrop is a lightweight, browser-based diary prototype built around one simple flow: **speak a thought, review the transcript, and post it to the right date**.

## The problem this prototype explores

Typing a diary entry can be inconvenient when someone is busy, on the move, or simply prefers speaking. MindDrop explores whether a voice-first interaction can make capturing everyday thoughts feel easier.

This is a problem hypothesis for the hackathon, not a claim backed by completed user research. Before presenting it as a validated need, talk to intended users and record what you learn.

## Suggested Build for Bharat theme

**Everyday access for all** is the closest fit among the themes shown in the Round 2 brief. The project should explain which people find typing inconvenient, in what situations, and how speaking helps them. Avoid claiming that MindDrop solves a specific accessibility or literacy barrier unless you have evidence from users.

## Core flow

1. Open MindDrop and choose a date in the diary calendar.
2. Choose a speaking language in Settings.
3. Tap **Tap to speak**, grant microphone permission, and speak naturally.
4. Tap the microphone again to stop. The recognised words appear in the editor.
5. Review or correct the transcript, then press the arrow button or Enter to post it.
6. The entry appears under the selected date and can be revisited, edited, or deleted.

This review-before-post step is intentional: it lets the user correct recognition mistakes before saving a personal diary entry.

## Features

- Voice capture through the browser Web Speech API where supported.
- Language choices including English (India), Hindi, Marathi, Bengali, Tamil, Telugu, Gujarati, Kannada, Malayalam, Punjabi, and Urdu. Actual recognition support varies by browser and service; test each language before claiming it in a demo.
- Date-based journal calendar with a seven-column week layout.
- Personal Idea Dump board with draggable notes.
- Text editing as a fallback, plus photo/video attachments.
- Light and dark themes.
- Local persistence in the browser.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser for basic text-entry testing.
3. For microphone testing, use the deployed HTTPS GitHub Pages site or a local HTTPS development server. Speech recognition may not work from a `file://` URL.
4. Chrome or Edge is recommended. Speech recognition availability depends on browser, operating system, permissions, network, and recognition-service support.

## Publish with GitHub Pages

1. Create a **public** GitHub repository.
2. Upload `index.html` and `README.md` to the repository root (not inside another folder).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for the deployment to finish and open the Pages URL shown by GitHub.
7. Test the microphone from that HTTPS URL and record the actual working flow for the demo.

## Data storage and privacy

- Journal text and entry metadata are saved in the browser's `localStorage` under the key `md_entries`.
- Photo/video attachments are saved in browser `IndexedDB` under the database `minddrop-media`.
- Data is local to the browser profile and device. It does **not** sync between devices and is not backed up to GitHub or a cloud database.
- Clearing browser site data can erase saved entries and media. Do not use this prototype as the only copy of important personal information.
- Browser speech recognition may send audio to a browser/provider recognition service for transcription. Do not describe speech processing as fully on-device or end-to-end encrypted.
- The app does not include accounts, authentication, server-side storage, or cloud sync.

## Current limitations

- Speech recognition is not available in every browser. Chrome/Edge over HTTPS are the recommended demo environment, but support can still vary.
- Recognition may require an internet connection and may make mistakes, especially with names, mixed-language speech, and regional accents.
- Language options in the interface do not guarantee that the browser's speech service supports every language equally.
- Data is stored locally only. A shared cloud account, cross-device sync, and automatic cloud backup are not implemented.
- Attachments require browser IndexedDB. If IndexedDB is unavailable or blocked, media persistence may not work.

## Demo checklist

- [ ] Test the selected language on the actual demo device and browser.
- [ ] Grant microphone permission before recording the demo.
- [ ] Show a real spoken entry, transcript review, and posting to a selected date.
- [ ] Refresh the page and show that the entry remains on the same browser.
- [ ] Show an entry from a previous date and edit or delete it.
- [ ] Do not claim cloud sync, full offline speech recognition, or universal language support.

## Technology

- HTML, CSS, and vanilla JavaScript
- Browser Web Speech API for speech recognition
- `localStorage` for entry metadata
- IndexedDB for media attachments
- GitHub Pages for static hosting

---

**Prototype status:** Round 2 working prototype. The central interaction is voice capture → transcript review → save by date.
