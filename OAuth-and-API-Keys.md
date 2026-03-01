# OAuth and API Keys

## Google OAuth setup
1. Open Google Cloud Console.
2. Create/select a project.
3. Enable **YouTube Data API v3**.
4. Configure OAuth consent screen.
5. Create OAuth Client ID (Desktop app).
6. Add redirect URI used by this app (for this project: `http://localhost`).

Required scope:
- `https://www.googleapis.com/auth/youtube.force-ssl`

## Groq setup
- Generate a Groq API key.
- Put it in `.env` as `GROQ_API_KEY`.
- Optional: set `GROQ_MODEL`.

## Security notes
- Never commit `.env` or `data/tokens.json`.
- Rotate keys if they are exposed.
- Remove secrets from issues and logs before sharing.
