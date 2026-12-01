# AI Meeting Notes Taker

A free, browser-based meeting recorder, transcription workspace, and local AI summarizer.

## Features
- Microphone recording and optional shared-tab/window audio capture
- Upload local audio and video recordings
- Local multilingual Whisper transcription
- Local Qwen3 0.6B meeting summaries through Transformers.js
- WebGPU acceleration where supported, with a WASM fallback
- Transcript review and editing
- Manual ChatGPT Free handoff as an optional alternative
- TXT and PDF export
- Browser-local IndexedDB storage; no paid API or app backend

## Run locally
Extract the application ZIP and serve the contents using a local HTTP server. For example:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in Chrome or Edge.

## Deployment
The repository stores the release ZIP as base64 segments under `.deploy/v1.1.0/`. The workflow at `.github/workflows/pages.yml` reconstructs and SHA-256 validates the release ZIP, extracts the `site/` directory, and deploys it to GitHub Pages. Pushes to `main` trigger deployment.

## Important notes
- The application is a browser companion, not a meeting bot. It does not join meetings as a participant.
- Microphone and shared-tab/system audio access depend on browser and operating-system permissions. Verify capture before relying on it.
- Whisper and Qwen3 models must be downloaded on first use. Model downloads require internet access; later use may benefit from browser caching.
- Qwen3 summarization runs locally in the browser. It is not the ChatGPT model and does not use a ChatGPT API.
- The optional ChatGPT Free handoff is manual and requires copying the transcript prompt into ChatGPT and pasting the result back.
- Recordings and transcripts stay in the current browser profile's IndexedDB. Export important records and obtain participant consent before recording.

See `AI_Meeting_Notes_Taker_Web/docs/TEST-REPORT.md` and `AI_Meeting_Notes_Taker_Web/docs-architecture.md` in the source package for checks and architecture details.
