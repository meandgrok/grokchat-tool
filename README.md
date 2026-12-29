<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/banner/grokchat-banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/banner/grokchat-banner-light.png">
  <img alt="grokCHAT: Keep Grok open beside every ROM on your desk." src="docs/banner/grokchat-banner-light.png" width="100%">
</picture>

# grokCHAT · cc.grk

**Early-stage production. Runs.**

grokCHAT puts Grok on the Rosewood desk. It opens grok.com with quiet Back, Forward, Reload, and page zoom controls, leaving almost the whole window to the conversation.

Part of [Rosewood OS](https://github.com/meandgrok/rom-deck-surface), shared as part of [me & grok](https://github.com/meandgrok). Design rules: [rosewood-hig](https://github.com/meandgrok/rosewood-hig).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/grokchat-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/grokchat-light.png">
  <img alt="grokCHAT showing the signed-out Grok start page, asking What’s on the agenda today?" src="docs/screenshots/grokchat-light.png" width="100%">
</picture>

## How it shows pages

- **Inside Rosewood Desktop (the Electron shell):** grokCHAT hosts a Chromium `<webview partition="persist:rosewood">`, so sites that refuse iframes render normally and sign-ins survive restarts.
- **In a plain browser:** grokCHAT does not embed a broken frame. It shows its cartridge, the current address, a short note, and an **Open in a new tab** button.
- **Known limitation:** Electron does not allow `<webview>` inside an iframe. When grokCHAT is seated as an iframe on the Rosewood desk, it currently shows the plain-browser fallback instead of the live page. Live pages work when grokCHAT runs as a top-level page in the Electron shell.

## Controls

- **Back** and **Forward** step through the pages you visited. Each one appears only when there is somewhere to go.
- **Reload** loads Grok again.
- **Zoom** `−`, `100%`, `+` changes the size of the page inside the window. Click the percentage to return to 100%.
- **Open in your browser** opens the current page in your normal browser.
- `Alt+Home` returns to [grok.com](https://grok.com/).

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Alt+Left` / `Alt+Right` | Back / Forward |
| `Ctrl+R` or `F5` | Reload |
| `Alt+Home` | Back to grok.com |
| `Ctrl++` / `Ctrl+-` | Zoom in / out |
| `Ctrl+0` | Reset zoom |
| `?` | Show or hide this list |

## Remembering the page and zoom

grokCHAT remembers its last address and interior zoom on its own, and reports them to the Rosewood desk so the host can persist them:

| Direction | Message |
|---|---|
| grokCHAT → desk | `{ desk: "cc.srf", t: "rom-ready", rom: "cc.grk", state: { url, zoom } }` when it opens |
| grokCHAT → desk | `{ desk: "cc.srf", t: "rom-state", rom: "cc.grk", state: { url, zoom } }` whenever the address or zoom changes |
| desk → grokCHAT | `{ desk: "cc.srf", t: "rom-state", state: { url, zoom } }` to restore |
| desk → grokCHAT | `{ desk: "cc.srf", t: "rom-state-get" }` to ask for a report |

A launch URL may also carry `?url=` and `?zoom=`.

## Quick start

Python 3.9 or newer. The server uses only the Python standard library and binds `127.0.0.1` only.

```
python run-standalone.py            # http://127.0.0.1:43192/
python run-standalone.py --no-open  # start the server without opening a browser
```

Set `GROKCHAT_PORT` to use another port.

Port: **43192** (loopback only).
