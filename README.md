# WS Copy & Export

**A Chrome (Manifest V3) extension that copies and exports WhatsApp Web chats as Markdown, HTML, PDF, TXT, CSV, JSON or a ZIP with media, with ready-made prompts for ChatGPT, Claude and other AI tools.**

[![Manifest V3](https://img.shields.io/badge/Chrome-Manifest%20V3-4285f4?logo=googlechrome&logoColor=white)](manifest.json)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla%2C%20zero%20dependencies-f7df1e?logo=javascript&logoColor=black)](#tech-stack)
[![Version](https://img.shields.io/badge/version-1.2.0-blue)](manifest.json)
[![Last commit](https://img.shields.io/github/last-commit/Syf-Almjd/wscopy-premium-extension)](https://github.com/Syf-Almjd/wscopy-premium-extension/commits/main)
[![Stars](https://img.shields.io/github/stars/Syf-Almjd/wscopy-premium-extension?style=flat)](https://github.com/Syf-Almjd/wscopy-premium-extension/stargazers)

<p align="center">
  <img src="store_assets/screenshot_1280x800.png" alt="WS Copy and Export store listing image: export options ZIP Media, Markdown for AI, HTML Viewer and PDF Document" width="720">
</p>

> Independent project. Not affiliated with, endorsed by or connected to WhatsApp or Meta. It reads the chat you have open in your own WhatsApp Web session; use it only on conversations you are entitled to export.

## What it does

WhatsApp has no convenient way to hand a chat to an AI assistant or archive it with its media. WS Copy & Export runs inside WhatsApp Web, reads the open conversation (scrolling back as far as you choose), and produces either a clipboard-ready Markdown transcript or a downloadable export. Everything is driven from the extension's toolbar popup.

## Features

- **One-click AI copy**: Markdown to the clipboard, optionally prefixed with a prompt template (summarize, action items, meeting notes, Q&A insights, or your own text).
- **Export formats**: ZIP bundle (`chat.md`, `chat.html`, `chat.txt` plus a `media/` folder), Markdown, HTML offline viewer, PDF (through the browser's print dialog), plain text, CSV and raw JSON.
- **Media capture**: images, voice notes and documents are captured in the page and can be embedded or bundled into the ZIP.
- **Voice-note transcripts (optional)**: if you provide a Groq API key, voice notes are transcribed with Groq's Whisper endpoint and labelled as AI-generated.
- **Range and metadata controls**: Visible / 100 / 500 / 2,000 / All messages, custom date range, and toggles for timestamps, sender names, quoted replies and reactions.
- **Keyboard shortcut**: `Alt+Shift+C` opens the export panel on WhatsApp Web.

## Privacy

- Chats are processed locally in your browser; the extension has no server of its own.
- **Exception:** when you enter a Groq API key, voice-note audio is sent to `api.groq.com` for transcription. Leave the key empty to keep everything local.
- The key is stored in `chrome.storage.local` (unencrypted, on your machine). Use a key you can revoke.
- Declared permissions: `storage`, `activeTab`, `clipboardWrite`, `downloads`, `tabs`, `scripting`; host access to `web.whatsapp.com` and `api.groq.com` only.

## Architecture

```mermaid
flowchart LR
    U["User clicks toolbar popup"] --> P["popup.html / popup.js: options and actions"]
    P -->|"chrome.tabs messages"| C["content.js on web.whatsapp.com: scrape chat, orchestrate"]
    I["interceptor.js (page main world): captures media blobs"] -->|"window.postMessage"| C
    C --> X["exporter.js: Markdown, HTML, TXT, CSV, JSON, PDF, ZIP"]
    C -.->|"optional, with API key"| G["Groq Whisper API: voice transcripts"]
    X --> O1["Clipboard"]
    X --> O2["Downloaded file / ZIP"]
    X -->|"PDF"| B["background.js service worker"]
    B --> PR["print.html: print dialog"]
```

## Tech stack

| Area | Technology |
|---|---|
| Platform | Chrome extension, Manifest V3 (works in Chromium browsers) |
| Language | Vanilla JavaScript, HTML, CSS (no build step, no npm dependencies) |
| Contexts | Service worker, popup, isolated content script, main-world content script |
| Packaging | Zero-dependency ZIP writer implemented in `exporter.js` |

## Project structure

```text
.
├── manifest.json     # MV3 manifest, permissions, shortcut
├── background.js     # service worker: print tab, keyboard shortcut
├── content.js        # chat scraping and action orchestration on WhatsApp Web
├── interceptor.js    # main-world hook that captures media/document blobs
├── exporter.js       # formatters (md/html/txt/csv/json/pdf) and ZIP builder
├── popup.html/.css/.js  # toolbar popup UI
├── print.html/.js    # print-to-PDF page
├── content.css       # styles for in-page progress and toasts
├── icons/            # extension icons
└── store_assets/     # Chrome Web Store graphics
```

## Getting started

1. Clone or download this repository.
2. Open `chrome://extensions` in Chrome, Brave, Edge or another Chromium browser.
3. Turn on **Developer mode**.
4. Click **Load unpacked** and choose the repository folder (the one containing `manifest.json`).
5. Open [WhatsApp Web](https://web.whatsapp.com), open a conversation, and click the **WS Copy & Export** toolbar icon.

After editing the code, press the reload icon on the extension's card in `chrome://extensions`.

### Packaging for the Chrome Web Store

```bash
zip -r wscopy-chrome-store.zip manifest.json background.js content.css content.js exporter.js interceptor.js popup.css popup.html popup.js print.html print.js icons/ -x "*.DS_Store"
```

## Status and limitations

Version 1.2.0, working personal project. It depends on WhatsApp Web's page structure, so a WhatsApp update can break scraping until the selectors are adjusted. There are no automated tests. I have not published or verified a Chrome Web Store listing for it.

## Author

Built by **Saif Almajd**, full-stack and AI engineer. GitHub: [@Syf-Almjd](https://github.com/Syf-Almjd).
