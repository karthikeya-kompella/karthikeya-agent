# Karthikeya Agent — Chat with Any Webpage

A Chrome extension that answers questions about the page you're reading, using
a **local LLM through Ollama**. No API keys, no cloud — the page text and your
questions never leave your computer.

---

## Features

- **Side-panel chat** next to any webpage
- **One-click indexing** — extracts the page's readable text, skipping scripts,
  navigation and other noise
- **Local retrieval** — splits the text into overlapping chunks and finds the
  most relevant ones with TF-IDF cosine similarity
- **Streaming answers** from Ollama, token by token
- **Private by design** — the only network call is to `localhost:11434`
- Works on regular websites and local `file://` pages

## How It Works

```
Webpage ──► content.js          extract clean text
               │
               ▼
          sidepanel/panel.js
            ├── chunk: 400 words, 80-word overlap
            ├── retrieve: TF-IDF cosine similarity → top 5 chunks
            └── generate: prompt + chunks → Ollama /api/generate (stream: true)
               │
               ▼
          answer streamed into the side panel
```

| File | Role |
|---|---|
| `manifest.json` | Manifest V3 config: side panel, content script, permissions, strict CSP |
| `background.js` | Service worker; opens the side panel from the toolbar icon |
| `content.js` | Reads the current page's text |
| `sidepanel/panel.html`, `panel.css` | Chat UI |
| `sidepanel/panel.js` | Chunking, TF-IDF retrieval, Ollama streaming |

## Tech Stack

| | |
|---|---|
| Platform | Chrome Extension, Manifest V3 (side panel API) |
| Language | Vanilla JavaScript, HTML, CSS |
| Retrieval | TF-IDF + cosine similarity (implemented from scratch) |
| LLM | Ollama (`llama3.2` by default) |

## Getting Started

**1. Install Ollama and a model**

```bash
# install from https://ollama.com, then:
ollama pull llama3.2
```

**2. Allow the extension to call Ollama**

Ollama rejects browser-extension origins by default. Start it with:

```bash
OLLAMA_ORIGINS="chrome-extension://*" ollama serve
```

(On Windows, set `OLLAMA_ORIGINS` as a user environment variable and restart Ollama.)

**3. Load the extension**

1. Clone this repository
2. Open `chrome://extensions` and turn on **Developer mode**
3. Click **Load unpacked** and select the repository folder

## Usage

1. Open any webpage
2. Click the extension icon to open the side panel
3. Click **↺** to index the page
4. Ask a question and press **Enter**

## Configuration

In `sidepanel/panel.js`:

```javascript
const OLLAMA_URL = "http://localhost:11434/api/generate";
const MODEL      = "llama3.2";          // or phi3, mistral, ...

function chunkText(text, size = 400, overlap = 80) { ... }   // words per chunk / overlap
function retrieve(query, chunks, k = 5) { ... }               // chunks sent to the model
```

## Troubleshooting

| Problem | Fix |
|---|---|
| "Ollama is not running" | Start `ollama serve` and check http://localhost:11434 |
| 403 errors from Ollama | Set `OLLAMA_ORIGINS="chrome-extension://*"` (step 2) |
| "Could not read page" | Some sites block content scripts (strict CSP); reload and re-index, or try another page |
| Slow answers | Use a smaller model such as `phi3` |

## Privacy

- No API keys, accounts or telemetry
- Page text and questions are sent only to Ollama on your own machine

## License

[MIT](LICENSE)

## Author

**Karthikeya Kompella** — [GitHub](https://github.com/karthikeya-kompella) ·
[LinkedIn](https://www.linkedin.com/in/karthikeyakompella/)
