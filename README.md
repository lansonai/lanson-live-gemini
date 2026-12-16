# Lanson Live — Gemini CLI extension

Remote MCP extension for [Gemini CLI](https://geminicli.com/). Connects to Lanson Live over Streamable HTTP with OAuth.

**MCP URL:** `https://ctx.lansonai.com/live/mcp`  
**Scope:** `live:read` (connected account’s Live sessions and transcription jobs only)

## Install

```bash
gemini extensions install https://github.com/lansonai/lanson-live-gemini
```

Then authenticate:

```text
/mcp auth lanson-live
```

## Example prompts

- Transcribe this audio file with Lanson Live and generate timed SRT subtitles.
- Search my Lanson Live transcripts for the launch discussion.
- List my recent Lanson Live sessions.

## Consumer Gemini App (no CLI)

In **gemini.google.com → Settings → Connected Apps → Custom apps**:

| Field | Value |
|-------|--------|
| MCP Server URL | `https://ctx.lansonai.com/live/mcp` |
| Client ID | `gemini` (not `chatgpt`) |
| Authorization URL | `https://auth.lansonai.com/oauth/authorize` |
| Token URL | `https://auth.lansonai.com/oauth/token` |

Copy the Redirect URI from Gemini (`https://oauth-redirect.googleusercontent.com/r/…`); Lanson Auth already allows that prefix.

## Links

- Website: https://www.lansonai.com
- Privacy: https://www.lansonai.com/privacy
- Terms: https://www.lansonai.com/terms
- Support: https://www.lansonai.com/contact

## License

MIT
