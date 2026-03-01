# Troubleshooting

## `Missing GROQ_API_KEY`
- Ensure `.env` exists at repo root.
- Confirm `GROQ_API_KEY` is set and non-empty.
- Restart process after editing `.env`.

## OAuth errors / cannot get channel ID
- Verify `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`.
- Ensure YouTube Data API v3 is enabled in the same project.
- Delete `data/tokens.json` and retry auth flow.

## Bot fetches threads but replies to none
- Check skip reason logs (`emoji-only`, `link`, `spam`, `has my reply`, etc.).
- Verify comments are top-level and from other users.
- Confirm IDs in `data/replied.json` are not already covering those comments.

## Reply generation errors
- Validate Groq API key and model name.
- Confirm network access from runtime environment.
- Watch for upstream API quota/rate limits.

## Reply post failures
- Confirm OAuth scope includes `youtube.force-ssl`.
- Check token freshness; retry by deleting `data/tokens.json`.
- Inspect error details in terminal output.
