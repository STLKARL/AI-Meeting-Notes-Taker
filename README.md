# AI Meeting Notes Taker

A free, browser-based meeting recorder, transcription workspace, and local AI summarizer.

## Current release
- **Version:** 1.2.1
- **Live application:** https://stlkarl.github.io/AI-Meeting-Notes-Taker/

## Features
- Microphone recording and optional shared-tab/window audio capture
- Separate live input meters for microphone and meeting audio
- Safer start/stop lifecycle, synchronized recording segments, and source-loss recovery
- Incremental browser-local recording persistence
- Minimalist charcoal interface with restrained teal accents and native tooltips on selected controls
- Local multilingual Whisper transcription
- Local Qwen3 0.6B meeting summaries through Transformers.js
- WebGPU acceleration where supported, with a WASM fallback
- Transcript review and editing
- Manual ChatGPT Free handoff as an optional alternative
- TXT and PDF export
- Browser-local IndexedDB storage; no paid API or app backend

## Run locally
Extract the application ZIP and serve the website contents using a local HTTP server. For example:

```bash
python -m http.server 8000 --directory site
```

Then open `http://localhost:8000` in Chrome or Edge.

## Deployment
The current Pages website package is stored as base64 segments under `.deploy/v1.2.1/`. The workflow at `.github/workflows/pages.yml` reconstructs and SHA-256 validates the website ZIP, checks required recorder files, version marker and service-worker cache version, and deploys the contents to GitHub Pages. Pushes to `main` trigger deployment.

## Important notes
- The application is a browser companion, not a meeting bot. It does not join meetings as a participant.
- Microphone and shared-tab/system audio access depend on browser and operating-system permissions. Verify capture before relying on it.
- Physical microphone, Teams/Meet/Zoom and device-disconnect behavior should be validated on the target Windows device before production use.
- Whisper and Qwen3 models must be downloaded on first use. Model downloads require internet access; later use may benefit from browser caching.
- Qwen3 summarization runs locally in the browser. It is not the ChatGPT model and does not use a ChatGPT API.
- The optional ChatGPT Free handoff is manual and requires copying the transcript prompt into ChatGPT and pasting the result back.
- Recordings and transcripts stay in the current browser profile's IndexedDB. Export important records and obtain participant consent before recording.

See the source package's `docs/TEST-REPORT.md` and `docs-architecture.md` for checks and the manual hardware-validation checklist.
