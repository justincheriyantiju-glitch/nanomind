<div align="center">

<img src="assets/banner.png" alt="NanoMind banner" width="100%">

# 🧠 NanoMind

**SMARTER. LOCALLY.**

A browser-based AI assistant powered by local machine learning models and integrated public information sources.

Chat • Search • Explore • Discover

![Frontend](https://img.shields.io/badge/Architecture-100%25_Frontend-8B5CF6?style=for-the-badge)
![API Keys](https://img.shields.io/badge/API_Keys-Not_Required-22C55E?style=for-the-badge)
![Backend](https://img.shields.io/badge/Backend-None-6366F1?style=for-the-badge)

</div>

---

## 🌌 Overview

NanoMind is a browser-based AI assistant that brings local machine learning and external information retrieval together in one experience.

Powered by Transformers.js and ONNX models, NanoMind runs AI inference directly in the browser and pulls in public information sources to extend what it can answer.

The goal is simple:

> Make AI accessible, independent, and locally powered.

No hosted AI backend. No API keys. No cloud inference.

---

## ✨ Features

### 🧠 Local AI

- Browser-based inference with Transformers.js and ONNX models
- Automatic model selection based on your device, with manual override in Settings
- Saved chats, search, and settings, all stored on your device
- Liquid-glass black interface

### 🌐 Information Retrieval

Turn on the globe button and NanoMind fetches live information before answering:

| Service | Purpose |
| --- | --- |
| FreeSerp | Keyless web search |
| DuckDuckGo | Web search |
| Wikipedia | Background knowledge |
| GDELT | Global news |
| Open-Meteo | Weather |
| CoinGecko | Cryptocurrency prices |
| Frankfurter | Currency exchange rates |

### 🔎 Public-Record Lookups (OSINT)

| Service | Purpose |
| --- | --- |
| RDAP | Domain registration |
| Google DNS | DNS records |
| ipwho.is | IP address information |
| Wayback Machine | Internet Archive snapshots |
| NVD | CVE vulnerability records |
| GitHub | Public repository information |

These cover public infrastructure only. NanoMind does not search for people.

---

## 🏗️ Architecture

NanoMind is a single static page with no server of its own.

```text
Your message
   → Router (decides whether live info is needed)
   → Public sources (search, weather, records, ...)
   → Local model (reads the results and writes the answer)
   → Reply with source links
```

The router uses simple rules, not the AI model. The local model does the reading and writing.

---

## 🛠️ Technology Stack

- JavaScript, HTML, CSS (one file, no build step)
- Transformers.js
- ONNX Runtime (WebGPU, with WebAssembly fallback)
- Public information APIs

---

## 🚀 Getting Started

1. Clone this repository.
2. Open the project folder.
3. Serve it with a local web server, for example:

   ```bash
   python3 -m http.server 8000
   ```

4. Open `http://localhost:8000` in your browser.
5. Wait for the first-time model download, then start chatting.

Opening `index.html` directly from your files will not work. Browsers block AI modules on `file://`, so use a local server or host it on GitHub Pages (Settings → Pages → deploy from `main`).

The first visit downloads a model (roughly 100 MB to 800 MB depending on your device) and caches it for later visits. Model availability and speed depend on your browser and hardware. WebGPU in a recent Chrome or Edge works best.

---

## 🔒 Privacy

- AI inference runs locally in your browser.
- Chats and settings are stored only on your device.
- No dedicated AI backend and no API keys.

When the globe button is on, your question is sent to the public services listed above. Some web search requests go through a free public proxy because browsers block direct access. Each service's own privacy policy applies. Turn the globe off to keep everything on your device.

---

## 🎯 Vision

NanoMind explores a different kind of AI assistant: locally executed machine learning combined with accessible public information, with a focus on independence, accessibility, performance, and simplicity.

---

<div align="center">

### 🧠 NanoMind

**SMARTER. LOCALLY.**

Chat • Search • Explore • Discover

</div>
