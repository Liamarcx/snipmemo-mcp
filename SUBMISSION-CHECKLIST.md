# Remote MCP Directory Submission Checklist

Publish the contents of `mcp-starter/` to a dedicated public GitHub repository (`https://github.com/Liamarcx/snipmemo-mcp`) before submitting to MCP directories.

---

## Standard Listing Metadata

- **Name**: `Snipmemo Video Transcript MCP`
- **Server Slug / Namespace**: `com.snipmemo/transcript-mcp`
- **One-Line Summary (114 chars, ≤120 limit)**:
  `Extract TXT, SRT/VTT subtitles, and hook analyses from public TikTok, Instagram, Facebook, and YouTube video URLs.`
- **Short PR Bullet (`awesome-mcp-servers` format)**:
  `- [Snipmemo](https://github.com/Liamarcx/snipmemo-mcp) ☁️ - Extract timestamped transcripts, SRT/VTT subtitles, and hook teardowns from public TikTok, Instagram, Facebook, and YouTube links over Remote MCP.`
- **Remote Endpoint**: `https://snipmemo.com/api/mcp`
- **Transport**: Streamable HTTP (`POST`, `Authorization: Bearer sk_...`)
- **Documentation URL**: `https://snipmemo.com/api-docs`
- **Pricing URL**: `https://snipmemo.com/pricing`
- **Homepage URL**: `https://snipmemo.com/`
- **License**: `MIT`
- **Categories / Tags**:
  `video-transcription`, `tiktok`, `instagram-reels`, `youtube-transcript`, `subtitles`, `srt`, `vtt`, `content-creation`, `social-media`, `remote-mcp`

---

## Pre-Publish Repository Verification

- [ ] Initialize a clean public GitHub repo from `mcp-starter/` (`README.md`, `server.json`, `LICENSE`, `SUBMISSION-CHECKLIST.md`).
- [x] Update `"repository.url"` in `server.json` and the PR link above to `https://github.com/Liamarcx/snipmemo-mcp`.
- [ ] Confirm zero real `sk_` API keys or credentials exist anywhere in commit history.
- [ ] Test one live handshake against `https://snipmemo.com/api/mcp` using Claude Code or Cursor and verify `get_account_quota` returns `apiEligible: true` on a `$4.99` Pass or `$19` Pack key.

---

## Directory-by-Directory Submission Steps

### 1. Official MCP Registry (`registry.modelcontextprotocol.io`)
- [ ] Install `mcp-publisher` CLI.
- [ ] Verify domain ownership for `snipmemo.com` (DNS TXT or HTTP `.well-known` challenge) so the `com.snipmemo/transcript-mcp` namespace validates.
- [ ] Run `mcp-publisher validate` against `server.json` and publish with `mcp-publisher publish`.

### 2. `punkpeye/awesome-mcp-servers` (GitHub PR)
- [ ] Fork `https://github.com/punkpeye/awesome-mcp-servers`.
- [ ] Add the bullet under **Media / Content & Social** (alphabetical order), keeping the `☁️` cloud/remote badge.
- [ ] Open PR titled `Add Snipmemo Video Transcript Remote MCP Server` referencing your public GitHub repo and `https://snipmemo.com/api-docs`.

### 3. Glama (`glama.ai/mcp/servers`)
- [ ] Submit the public GitHub repository URL at `https://glama.ai/mcp/servers`.
- [ ] Confirm Glama detects `server.json`, `LICENSE` (MIT), and the 4 documented tools (`extract_video_transcript`, `get_transcript_job`, `analyze_video_hook`, `get_account_quota`).

### 4. Smithery (`smithery.ai`)
- [ ] Register the remote Streamable HTTP server pointing to `https://snipmemo.com/api/mcp` with required secret header `Authorization` (`Bearer sk_...`).
- [ ] Link `https://snipmemo.com/api-docs` as the documentation URL and `https://snipmemo.com/pricing` for key eligibility details.

### 5. PulseMCP (`pulsemcp.com/servers`)
- [ ] Submit the public GitHub repository URL and `https://snipmemo.com/api-docs` via PulseMCP's server submission form.
- [ ] Tag with `Remote`, `Streamable HTTP`, `TikTok`, `Subtitles`, and `Video Transcription`.
