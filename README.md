# LinkedIn Slop Filter

A Chrome extension that fades posts in your LinkedIn feed that are likely AI filler, thought-leader platitudes, or ads, so the feed is easier to read.

[![LinkedIn Slop Filter live demo](assets/demo-inline.gif)](assets/demo.mp4)

_The demo plays inline on GitHub. Click it to open the full-quality MP4._

This is a working prototype. You install it manually with Load Unpacked. It is not on the Chrome Web Store.

## The problem

The LinkedIn feed is full of generic AI-written posts, engagement bait, and ads. They crowd out the posts worth reading, and LinkedIn gives you few ways to turn them down.

## How it works

Posts are batched as they load, sent to a classifier, and scored 0 to 1 for slop and for ad. Posts above your threshold fade to 10% opacity. Hover a faded post to reveal it.

Two classifier backends are supported:

| Backend | What it needs | Privacy |
|---|---|---|
| Local Ollama (default) | Ollama running locally with any model | Fully local, nothing leaves your machine |
| Jev (TypeSafe AI) | A TypeSafe API key | Cloud API call per post |

On top of scoring, it detects hiring posts, never fades them, tags them with a badge, and gives you Next and Previous buttons to jump between them.

## Key product decisions

- **Fade, do not hide.** Low-value posts drop to 10% opacity instead of being removed, so you can still hover to read anything and nothing disappears silently.
- **Local by default.** The default backend is local Ollama, so your feed content stays on your machine. The cloud backend is opt-in.
- **Protect hiring posts.** Recruitment and job posts are never treated as slop or ads, since those are often the reason people read the feed.

## Install locally

1. Open `chrome://extensions` in Chrome.
2. Enable Developer mode (top-right toggle).
3. Click Load unpacked and select this folder.
4. The extension icon appears in your toolbar.

## Use with Ollama (local, private)

1. [Install Ollama](https://ollama.com) if you haven't already.
2. Pull a model: `ollama pull llama3.2` (or `mistral`, `gemma2:2b`, etc.)
3. Allow Chrome extensions to call Ollama:
   ```bash
   launchctl setenv OLLAMA_ORIGINS "chrome-extension://*"
   ```
4. Quit and reopen the Ollama macOS app so it picks up the setting.
5. Open the extension popup, set Backend to Local Ollama, enter the model name, save.
6. Visit LinkedIn and scroll the feed. Posts start getting scored immediately.

> Ollama must be running on `localhost:11434`. The extension calls it directly from the service worker. Ollama blocks browser-extension origins by default, so `OLLAMA_ORIGINS` is required for local Chrome-extension access.

## Use with Jev (TypeSafe AI)

1. Get an API key at [console.typesafe.ai/keys](https://console.typesafe.ai/keys).
2. Open the extension popup, set Backend to Jev (TypeSafe AI), paste your key, save.

## Run the local demo

With Ollama running and `llama3.2` installed:

```bash
python3 -m http.server 8765 --directory demo
```

Then open http://127.0.0.1:8765/. The extension classifies four sample posts locally, so you can see generic filler and promotional content fade while specific posts stay visible.

## Settings

- Backend: Ollama (local) or Jev (cloud).
- Ollama model: any model you have installed (`ollama list` to check).
- Slop threshold: 40% to 95%. Posts above this fade. Higher is stricter.
- On/Off toggle: disable filtering without uninstalling.

## Status and limits

- Version 1.1.0. Post scoring, draggable UI, hiring detection, and feed navigation are active.
- This is a prototype installed with Load Unpacked. It is not published to the Chrome Web Store.
- Classification quality depends on the model you run. It will sometimes fade a good post or miss a bad one.
- Built and tested on Chrome on macOS. Other browsers and platforms are not verified.
- Research and architecture notes: [APPROACH.md](APPROACH.md)
