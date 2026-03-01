# YouTube Auto-Reply Bot Wiki

This wiki covers setup, operation, and troubleshooting for this project.

## Quick links
- [Setup and Configuration](Setup-and-Configuration)
- [OAuth and API Keys](OAuth-and-API-Keys)
- [How It Works](How-It-Works)
- [Operations and Safety](Operations-and-Safety)
- [Troubleshooting](Troubleshooting)

## What this bot does
- Reads recent top-level comments related to your channel.
- Filters out spam/link/emoji-only comments.
- Generates short replies using Groq (OpenAI-compatible API).
- Posts replies through YouTube Data API v3.
- Tracks replied comment IDs in `data/replied.json` to avoid duplicate replies.

## Repo layout
- `src/index.js` main process
- `data/replied.json` replied top-level comment IDs
- `data/tokens.json` OAuth token cache (generated locally)
