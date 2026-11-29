# ⚡ LLM Playground

A single-file, zero-dependency educational web app and working clone of the Groq console playground. It makes real-time streaming calls directly to the Groq API from the browser using a key provided at runtime.

Built specifically as teaching material for engineering students to understand how LLMs, prompt engineering, streaming tokens, and API capabilities work under the hood.

![LLM Playground](https://raw.githubusercontent.com/groq/groq-api-cookbook/main/media/groq-logo.png)

---

## ✨ Features

- **Zero Dependencies**: 100% vanilla JavaScript, HTML5, and CSS in a single `index.html` file. No npm, frameworks, build steps, or backend proxies.
- **Real-Time Token Streaming**: Consumes Server-Sent Events (SSE) via the Fetch API and `ReadableStream`.
- **AbortController Support**: Instant `Stop` button and `Escape` key handling to cancel generation mid-stream while preserving partial output.
- **Rule-Based Prompt Analyzer**:
  - Automatically counts answered few-shot examples (Input/Output pairs, Q/A, repeated labels, arrow mappings, quoted pairs, block dividers).
  - Categorizes prompts as `ZERO-SHOT`, `ONE-SHOT`, or `FEW-SHOT (n)`.
  - Detects prompt techniques: **Chain-of-Thought**, **Role prompting**, **Negative constraints**, and **Format constraints**.
  - Provides a granular "Why" breakdown of rule activations.
- **Hardware Telemetry & Speeds**:
  - Measures Time to First Token (TTFT) in milliseconds.
  - Calculates real-time generation speed (`tokens/second`).
  - Tracks token breakdown: Input, Reasoning, Output, and Total tokens.
  - Monitors `x-ratelimit-remaining-tokens` and warns when capacity drops below 1,000.
- **Capability Gating**:
  - Dynamically fetches the active model list from Groq.
  - Guards parameters: automatically disables reasoning and web-search toggles on unsupported models with clear explanations.
- **Reasoning & Web Search**:
  - Dedicated thinking panel for reasoning models (`deepseek-r1`, `qwen-qwq`).
  - Search citations (`[1]`, `[2]`) and live source cards for compound models.
- **Export Code**:
  - 1-click export of current parameters and prompt as `cURL` or `Python` (OpenAI SDK).
  - Masks API keys strictly as environment variables (`$GROQ_API_KEY`).
- **Educational Codebase**:
  - Every CSS block, layout section, and JavaScript function is documented with an uppercase `/* WHAT THIS DOES: ... */` comment.

---

## 🚀 Quick Start

### Option 1: Run Locally
Simply open `index.html` in any modern web browser (Chrome, Edge, Safari, Firefox):
```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html
```

Or run a local static server:
```bash
python3 -m http.server 8080
```
Then visit `http://localhost:8080`.

### Option 2: Deploy to GitHub Pages (Free)
1. Fork or push this repository to your GitHub account.
2. In your repository on GitHub, navigate to **Settings** → **Pages**.
3. Under **Branch**, select `main` and root `/`, then click **Save**.
4. Your playground will be live at `https://<your-username>.github.io/<repo-name>/` in seconds!

### Option 3: Deploy to Vercel / Netlify
Because this is a static site with no build requirements:
- **Vercel**: Import the GitHub repo and click **Deploy** (Framework preset: `Other`).
- **Netlify**: Drag and drop the folder directly into the Netlify dashboard.

---

## 🔑 Getting an API Key

1. Go to [console.groq.com/keys](https://console.groq.com/keys).
2. Sign in with Google or GitHub.
3. Click **Create API Key**, name it, and copy your `gsk_...` key.
4. Paste it into the **Groq API Key** input in the left column.

*Note: Your key is stored strictly in your browser tab (`sessionStorage` if opted-in) and is never sent to any third-party server.*

---

## 📜 License

MIT License. Free to use, adapt, and share for educational and commercial purposes.
