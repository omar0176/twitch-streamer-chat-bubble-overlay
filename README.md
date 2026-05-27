# 💬 Twitch Chat Bubble Overlay

A lightweight, zero-dependency OBS browser-source overlay that displays frosted-glass chat bubbles on stream whenever a specific Twitch user sends a message. No API key, no server, no install — just a single HTML file.

![OBS Browser Source](https://img.shields.io/badge/OBS-Browser%20Source-6441a5?style=flat-square&logo=obs-studio&logoColor=white)
![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen?style=flat-square)
![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

---

## Features

- Connects anonymously to Twitch IRC — no OAuth token or API key needed
- Displays the Streamer's messages in their own chat
- Fully transparent background, designed for OBS Browser Source
- Frosted-glass bubble design with smooth spring-in / fade-out animations
- Configurable position: bottom-left, bottom-right, top-left, top-right
- Auto-reconnects if the connection drops
- Settings persist in `localStorage` — configure once, done
- Optional URL parameters for zero-click auto-launch

---

## Setup

### 1. Download

Grab `index.html` from the [releases page](../../releases) or clone the repo:

```bash
git clone https://github.com/omark0176/twitch-streamer-chat-bubble-overlay.git
```

### 2. Configure

Open the HTML file in any browser. You'll see a setup screen:

| Field | Description |
|---|---|
| **Channel name** | The Twitch channel to listen to (e.g. `pokimane`) |
| **Trigger username** | Whose messages trigger a bubble — usually the same as the channel |
| **Position** | Where bubbles appear on screen |

Hit **Connect & launch** to verify bubbles are working before adding to OBS.

### 3. Add to OBS

1. In OBS, click **+** → **Browser Source**
2. Check **Local File** and select the downloaded `.html` file
3. Set **Width** and **Height** to your stream resolution (e.g. `1920` × `1080`)
4. Paste the following into the **Custom CSS** field:
   ```css
   body { background-color: rgba(0,0,0,0) !important; }
   ```
5. Click **OK** — the overlay is live and transparent

> **Tip:** Place the Browser Source at the top of your scene stack so bubbles appear above your other sources.

---

## Auto-launch via URL parameters

To skip the setup screen when OBS loads the source (useful if you use multiple scene profiles), switch the Browser Source from **Local File** to a `file://` URL and append query parameters:

```
file:///absolute/path/to/twitch-chat-bubble-overlay.html?channel=pokimane&user=pokimane&pos=bottom-left
```

| Parameter | Values | Default |
|---|---|---|
| `channel` | Twitch channel name | *(required)* |
| `user` | Username to watch | *(required)* |
| `pos` | `bottom-left`, `bottom-right`, `top-left`, `top-right` | `bottom-left` |

---

## Customization

All visual settings live in the `<style>` block near the top of the HTML file. The most useful ones:

```css
/* How long a bubble stays on screen before fading (milliseconds) */
bubbleDuration: 8000

/* Maximum number of bubbles visible at once */
maxBubbles: 5

/* Bubble background opacity and blur */
background: rgba(20, 18, 30, 0.52);
backdrop-filter: blur(18px);

/* Accent color (default: Twitch purple) */
border: 1px solid rgba(145, 71, 255, 0.28);

/* Font size of the message text */
font-size: 17px;  /* .bubble-text */
```

---

## How it works

The overlay connects to [Twitch's IRC gateway](https://dev.twitch.tv/docs/irc/) over WebSocket as an anonymous read-only user (`justinfan*`). No authentication is required to read messages from public channels. When a `PRIVMSG` arrives from the configured username, a bubble element is injected into the overlay DOM, animated in, and removed after the configured duration.

```
Browser Source (OBS)
      │
      ▼
wss://irc-ws.chat.twitch.tv
      │
      │  PRIVMSG from target user?
      │         │
      │        YES → spawn bubble → auto-remove after N seconds
      │         │
      │         NO → ignore
```

---

## Requirements

- OBS Studio (any recent version with Browser Source support)
- A public Twitch channel
- A modern browser for the setup preview step (Chrome, Firefox, Edge)

No Node.js, no Python, no server. The file runs entirely client-side.

---

## License

MIT — see [LICENSE](LICENSE) for details. Free to use, modify, and redistribute.
