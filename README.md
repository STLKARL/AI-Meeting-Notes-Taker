# AI Meeting Notes Taker

A free, browser-based meeting recorder, transcription workspace, and local AI summarizer.

## Current release
- **Version:** 1.2.3
- **Live application:** https://stlkarl.github.io/AI-Meeting-Notes-Taker/

## Features
- Microphone and meeting-audio recording
- Separate live input meters and source-loss recovery
- Synchronized recording segments and browser-local persistence
- Minimalist interface with reduced on-screen copy
- Local Whisper transcription and Qwen3 summaries
- WebGPU acceleration with fresh-worker WASM recovery when the GPU device is lost
- Transcript editing and TXT/PDF export
- Optional manual ChatGPT handoff

## Run locally
Extract the source package and serve the `site` folder:

```bash
python -m http.server 8000 --directory site
```

Open `http://localhost:8000` in Chrome or Edge.

## Deployment
The Pages website bundle is stored in `.deploy/v1.2.3/`. GitHub Actions rebuilds the ZIP, verifies its SHA-256 checksum and the GPU-recovery markers, then deploys it to GitHub Pages. Pushes to `main` trigger deployment.

## Notes
- Microphone and shared-audio capture depend on browser and OS permissions. Test before important meetings.
- Whisper and Qwen3 models are downloaded on first use. Qwen3 runs locally and is not the ChatGPT model.
- Recordings and transcripts stay in the browser profile's IndexedDB. Export important records and obtain participant consent before recording.
