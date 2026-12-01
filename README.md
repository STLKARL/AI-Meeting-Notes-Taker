# AI Meeting Notes Taker

A static, browser-based meeting recorder and transcription workspace. The website captures microphone audio and optional shared-tab/window audio, stores recordings locally in IndexedDB, transcribes locally with Whisper through Transformers.js, and prepares a transcript prompt for manual summarization with ChatGPT Free.

## Features
- Microphone recording and optional shared-screen/tab audio capture
- Upload local audio/video recordings
- Local multilingual Whisper transcription in a browser worker
- Transcript review and editing
- Manual ChatGPT Free summary handoff and response import
- TXT and PDF export
- Browser-local data storage; no app backend or paid API

## Run locally
Serve the `site/` directory with any static HTTP server. For example:

```bash
python -m http.server 8000 --directory site
```

Then open `http://localhost:8000` in Chrome or Edge.

## Deployment
GitHub Pages is configured through `.github/workflows/pages.yml`. Set repository Settings → Pages → Build and deployment → Source to **GitHub Actions**. Pushes to `main` deploy the `site/` directory.

## Important limitations
- This is a browser companion, not a meeting bot. It does not join meetings as a participant.
- System audio capture depends on browser, OS and selected share source. Grant screen/tab audio permission and verify audio is being captured before relying on it.
- Transcription runs locally after the model and runtime are downloaded. Initial downloads require internet access.
- ChatGPT summarization is manual: copy the prepared transcript prompt into ChatGPT Free and paste the result back. No API is used.
- Recordings and transcripts stay in the current browser profile's IndexedDB. Export important records and obtain participant consent before recording.

See `docs/TEST-REPORT.md` for checks and remaining browser/device validation.