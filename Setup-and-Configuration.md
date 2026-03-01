# Setup and Configuration

## Prerequisites
- Node.js 18+ recommended
- A Google Cloud project with YouTube Data API v3 enabled
- A Groq API key

## Install
```bash
npm install
```

## Environment file
Create `.env` from `.env.example` and set:
- `GROQ_API_KEY`
- `GROQ_MODEL` (optional; default in code is `llama-3.1-8b-instant`)
- `GOOGLE_CLIENT_ID`
- `GOOGLE_CLIENT_SECRET`
- `GOOGLE_REDIRECT_URI` (`http://localhost` for manual code flow)

## Run
```bash
npm start
```

On first run, the app prints an auth URL. Approve access, paste the returned code in terminal, and continue.

## Local state files
- `data/tokens.json`: OAuth token cache
- `data/replied.json`: dedupe state (already replied top-level comment IDs)
