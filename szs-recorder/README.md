# SZS Recorder Deploy

Render deployment bundle for the SZS recorder.

Production is configured for bring-your-own keys. The hosted app should not include Dan's OpenAI or Deepgram API keys; users enter their own keys in the recorder UI.

Render settings:

- Root directory: `szs-recorder`
- Runtime: Docker
- Environment: `SZS_REQUIRE_BYOK=true`, `GRANOLA_SUMMARY_MODEL=gpt-5.4-mini`
- Health check: `/healthz`
