<p align="center">
  <img src="logo.png" width="104" alt="Lite AI logo">
</p>

<h1 align="center">Lite AI</h1>

<p align="center">
  Single-file ES5 AI chat and image assistant for low-RAM phones, older Android WebViews, and desktop browsers.
</p>

<p align="center">
  <a href="[https://github.com](https://github.com/Shaher499/LiteAI/releases/"><strong>Download Latest Release</strong></a>
  ·
  <a href="index.html">View Source (index.html)</a>
  ·
  <a href="LICENSE">MIT License</a>
</p>

---

## Features

- **Old-WebView & low-RAM friendly:** Pure ES5 JavaScript (`var`, plain functions, `XMLHttpRequest`), float-based chat bubbles, and `try/catch`-wrapped `localStorage` with zero external libraries.
- **Clean light interface:** Collapsible top Settings bar (auto-hides once your key is saved), bottom-docked auto-growing composer, and desktop `Enter` to send / `Shift+Enter` for a new line.
- **Untouched image uploads:** Attaches photos directly via `FileReader.readAsDataURL` with a thumbnail preview and one-tap **Remove** button.
- **Automatic free vision fallbacks:** Skips `nvidia` on image turns and routes across free OpenRouter vision models with detailed upstream error reporting if every host fails.
- **Local 10-turn memory:** Keeps up to 10 exchanges in `localStorage` and swaps prior images for a short text placeholder to save storage and tokens.
- **Safe Markdown & Copy:** Escapes raw HTML first to render bold, italic, inline code, fenced code blocks, and blockquotes, paired with a one-tap raw-text **Copy** button.

## Quick Start

1. Download `lite_ai.v1.0.0.apk` from the [latest release]([https://github.com](https://github.com/Shaher499/LiteAI/releases) on Android, or open `index.html` directly in any browser.
2. Open **Settings**, paste your OpenRouter API key (`sk-or-...`), and tap **Save Key**.
3. Pick `openrouter/free` or one of the built-in free vision presets and start chatting.

## License

Released under the [MIT License](LICENSE).
