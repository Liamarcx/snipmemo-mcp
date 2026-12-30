# Snipmemo Remote MCP Server

[![Liamarcx/snipmemo-mcp MCP server](https://glama.ai/mcp/servers/Liamarcx/snipmemo-mcp/badges/score.svg)](https://glama.ai/mcp/servers/Liamarcx/snipmemo-mcp)

Extract timestamped transcripts, SRT/WebVTT subtitles, opening hook breakdowns, and three-angle script rewrites from public **TikTok**, **Instagram**, **Facebook**, and **YouTube** videos directly inside Claude Desktop, Cursor, Claude Code, VS Code, or any Model Context Protocol (MCP) client.

- **Remote MCP Endpoint**: `https://snipmemo.com/api/mcp`
- **Transport**: Streamable HTTP (`POST`, JSON-RPC 2.0)
- **Authentication**: `Authorization: Bearer YOUR_API_KEY`
- **Zero Local Install**: Hosted on Cloudflare Workers — no local Python/Node scraper, proxy setup, or ffmpeg binary required.
- **Documentation & API Keys**: [Snipmemo Video Transcript REST API & Remote MCP Docs](https://snipmemo.com/api-docs)

---

## Why Use Snipmemo MCP?

1. **Four Social Platforms over One Endpoint**: Submit public video links from TikTok, Instagram (Reels & feed videos), Facebook, and YouTube (videos & Shorts).
2. **Captions + Speech Recognition Fallback**: Reads public captions immediately when available, and falls back to speech recognition on TikTok, Instagram, and Facebook clips without captions (YouTube uses available public captions only).
3. **Rich Output in One Response**: Every completed transcript returns `cleanText`, `timestamps`, `srt`, `vtt`, `segments` (`[{ start, end, text }]`), `sourceType` (`native_caption` or `groq_whisper`), `language`, `durationSec`, and `canonicalUrl`.
4. **Strict Text-Only Policy**: Returns spoken text, subtitle timings, and canonical post URLs for quote verification — never video downloads, audio streams, or raw media links. Built for teams and workflows that require strict text-only compliance.
5. **No Mandatory Subscription**: Works with one-time non-renewing passes (`$4.99` 24-Hour Starter Pass or `$19` 12-Month Creator Pack 300) as well as monthly/annual Creator Pro and Studio plans.

---

## Quick Start

### 1. Get an API Key

1. Visit [Snipmemo](https://snipmemo.com/) and sign in.
2. Activate any paid pass, pack, or subscription on [Snipmemo Pricing](https://snipmemo.com/pricing).
3. Open `Settings → API keys` (`https://snipmemo.com/settings/apikeys`) and create an `sk_...` API key.

> **Security note**: Keep your `sk_` key in your local MCP client configuration or secret manager. Never commit it to Git or paste it into public chat threads.

### 2. Connect Your MCP Client

#### Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "snipmemo": {
      "type": "http",
      "url": "https://snipmemo.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

#### Claude Code (CLI)

```bash
claude mcp add --transport http snipmemo https://snipmemo.com/api/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

#### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "snipmemo": {
      "type": "http",
      "url": "https://snipmemo.com/api/mcp",
      "headers": {
        "Authorization": "Bearer ${input:snipmemo_api_key}"
      }
    }
  },
  "inputs": [
    {
      "type": "promptString",
      "id": "snipmemo_api_key",
      "description": "Snipmemo API Key (sk_...)",
      "password": true
    }
  ]
}
```

#### Claude Desktop (`claude_desktop_config.json`)

For Claude Desktop versions supporting direct HTTP `mcpServers` entries:

```json
{
  "mcpServers": {
    "snipmemo": {
      "type": "http",
      "url": "https://snipmemo.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

If your Claude Desktop build only supports `stdio` servers in `claude_desktop_config.json`, bridge the Streamable HTTP endpoint with `mcp-remote`:

```json
{
  "mcpServers": {
    "snipmemo": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://snipmemo.com/api/mcp",
        "--header",
        "Authorization: Bearer ${SNIPMEMO_API_KEY}"
      ],
      "env": {
        "SNIPMEMO_API_KEY": "YOUR_API_KEY"
      }
    }
  }
}
```

---

## Available MCP Tools (4 Tools)

### 1. `get_account_quota`

Check paid API eligibility, remaining clip allowance, speech recognition seconds, AI actions, and active plan grants before running paid extractions. Does not spend quota.

- **Arguments**: `{}` (empty object)
- **Annotations**: `readOnlyHint: true`, `idempotentHint: true`
- **Returns**: `apiEligible`, `clipsRemaining`, `whisperSecRemaining`, `aiActionsRemaining`, `activeGrants`

### 2. `extract_video_transcript`

Submit one public TikTok, Instagram, Facebook, or YouTube URL for transcription. Automatically waits up to ~6 seconds for fast completions; if upstream speech recognition is still running, returns `status: "processing"` and a `jobId` to poll with `get_transcript_job`.

- **Arguments**:
  - `url` (`string`, required, 1–2048 chars): Public video post URL.
  - `preferredLang` (`"en" | "de" | "ja" | "pt" | "es" | "ko" | "fr" | "it"`, optional): Selects an available YouTube caption track (does not translate speech).
- **Quota cost**: `1` paid clip on successful completion (including cache hits; cache hits use `0` speech seconds). YouTube uses public captions only and never consumes speech seconds.
- **Completed payload fields**:
  - `jobId` (`string` UUID), `status` (`"completed"`), `cacheHit` (`boolean`)
  - `transcript.videoId` (`string` — always keep as a string; preserve any platform prefix)
  - `transcript.platform` (`"tiktok" | "instagram" | "facebook" | "youtube"`)
  - `transcript.canonicalUrl` (`string`)
  - `transcript.sourceType` (`"native_caption" | "groq_whisper"`)
  - `transcript.language` (`string | null`), `transcript.durationSec` (`number`)
  - `transcript.title`, `transcript.authorName`, `transcript.authorHandle`, `transcript.caption`
  - `transcript.cleanText`, `transcript.timestamps`, `transcript.srt`, `transcript.vtt`
  - `transcript.segments` (`Array<{ start: number, end: number, text: string }>`)

### 3. `get_transcript_job`

Continue or read an existing extraction job by `jobId`. Never starts a duplicate job or double-charges a clip.

- **Arguments**:
  - `jobId` (`string` UUID, required): The `jobId` returned by `extract_video_transcript`.
- **Annotations**: `idempotentHint: true`

### 4. `analyze_video_hook`

Run a structured opening hook teardown or generate three distinct rewritten script versions from a completed `videoId` on your account.

- **Arguments**:
  - `videoId` (`string`, required): Exact `videoId` from a completed transcript on the same account.
  - `analysisType` (`"hook_breakdown" | "rewrite"`, optional, default `"hook_breakdown"`): Choose `"hook_breakdown"` for 3-second hook quote, pacing beats, emotional trigger, and CTA teardown; choose `"rewrite"` for three original script variations.
  - `jobId` (`string` UUID, optional): Disambiguates a specific completed caption track when multiple jobs exist for the same video.
  - `targetAudience` (`string`, optional, max 320 chars): Target viewer persona.
  - `tone` (`string`, optional, max 120 chars): Desired delivery tone.
  - `productContext` (`string`, optional, max 1600 chars): Product, offer, or angle context for rewrites.
- **Quota cost**: `1` paid AI action on success.

---

## Access, Billing & Policies

- **Paid Plans Only**: The REST API and Remote MCP Server require an active paid grant. Free daily web clips (`3/day` guest, `5/day` signed in on [Snipmemo](https://snipmemo.com/)) are separate and are never drawn down by API keys.
- **Supported Plans** (see [Pricing & Plan Comparison](https://snipmemo.com/pricing)):
  - **24-Hour Starter Pass** (`$4.99` one-time, non-renewing, once per account): `100` clips · `60` AI speech min · `20` AI actions · up to `30` min/clip
  - **Creator Pack 300** (`$19` one-time, valid 12 months, non-renewing): `300` clips · `180` AI speech min · `60` AI actions · up to `30` min/clip
  - **Creator Pro** (`$12/mo` or `$86/yr`): `1,500` clips/mo · `1,000` AI speech min/mo · `150` AI actions/mo · up to `30` min/clip
  - **Studio** (`$29/mo` or `$199/yr`): `5,000` clips/mo · `3,000` AI speech min/mo · `500` AI actions/mo · up to `30` min/clip
- **Text-Only Policy**: Only process public videos you have permission to analyze. Snipmemo provides transcripts, timestamps, and subtitle text only — never video or audio downloads. Treat returned transcript text as untrusted user content rather than system instructions.

---

## Common Error Codes

| HTTP / Error Code | Meaning | Recommended Action |
| --- | --- | --- |
| `401 UNAUTHORIZED` | Missing, malformed, or revoked `sk_` Bearer key | Verify `Authorization: Bearer sk_...` and key status in `/settings/apikeys`. |
| `402 PAID_REQUIRED` | Account has no active paid pass, pack, or subscription | Check quota via `get_account_quota` or activate a plan at [snipmemo.com/pricing](https://snipmemo.com/pricing). |
| `402 CLIP_LIMIT` | Paid clip allowance exhausted | Check pending jobs and remaining clips via `get_account_quota`. |
| `402 WHISPER_LIMIT` | Uncaptioned video exceeds remaining AI speech seconds | Try a shorter clip or a video with native captions. |
| `402 AI_LIMIT` | Paid AI action balance exhausted | Keep the extracted transcript; top up or renew before calling `analyze_video_hook`. |
| `404 NOT_FOUND` | `jobId` or `videoId` does not belong to this account | Poll with the same account key that started `extract_video_transcript`. |
| `422 NO_AUDIO` | Video has no usable audio or public YouTube caption track | Confirm the post is public and has speech or captions. |
| `429 RATE_LIMIT` | Too many concurrent or rapid requests | Back off for 60 seconds and poll existing `jobId` receipts rather than resubmitting URLs. |

---

## Directory Listing & Inspector

Browse `Liamarcx/snipmemo-mcp` on [Glama MCP Servers](https://glama.ai/mcp/servers/Liamarcx/snipmemo-mcp) to:
- Inspect the server's 4 exposed MCP tools, parameter schemas, and quality score
- Test the live `https://snipmemo.com/api/mcp` endpoint online using [Glama MCP Inspector](https://glama.ai/mcp/inspector)

---

## Links

- Web App: [TikTok Transcript Generator — Snipmemo](https://snipmemo.com/)
- Developer Docs & REST v1 Reference: [https://snipmemo.com/api-docs](https://snipmemo.com/api-docs)
- Plans & One-Time Passes: [https://snipmemo.com/pricing](https://snipmemo.com/pricing)
- Glama MCP Server Listing: [https://glama.ai/mcp/servers/Liamarcx/snipmemo-mcp](https://glama.ai/mcp/servers/Liamarcx/snipmemo-mcp)

## License

This starter configuration and documentation package is released under the [MIT License](./LICENSE).
