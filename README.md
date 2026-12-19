# Bump.fm Artist Audio Tools MCP (`tools.bump.fm`)

[![Official MCP Registry](https://img.shields.io/badge/Official_MCP_Registry-Live-7243ef)](https://registry.modelcontextprotocol.io/v0.1/servers?search=tools-bump-fm) [![Listed on MCPMails Open Directory](https://mcpmails.com/directory/badge/bump-fm-artist-audio-tools-mcp.svg)](https://mcpmails.com/directory/bump-fm-artist-audio-tools-mcp) [![License: MIT](https://img.shields.io/badge/License-MIT-7243ef.svg)](LICENSE)

![Bump Tools](assets/og-image.png)

**16 real non-AI music mastering, DSP analysis, songwriting, and release-promo tools exposed as a Remote Streamable HTTP MCP Server** for **Claude, Cursor, ChatGPT, VS Code Copilot, Windsurf, OpenAI Codex, Cline, Roo Code, OpenCode, Zed, and Antigravity**.

> **Free Bump.fm Artist Account Required:** Tool discovery (`tools/list`) is open; invoking any of the 16 DSP tools (`tools/call`) requires verifying a free **Bump.fm Artist Account** via OAuth 2.1 or a signed Bearer key.
>
> - **1. Create Free Artist Account (30s):** https://bumpstart.bump.fm/submit (or https://bump.fm/artists)
> - **2. Connect / Get MCP Key:** https://tools-bump-fm.vercel.app/mcp
> - **Remote Streamable HTTP Endpoint:** `https://tools-bump-fm.vercel.app/api/mcp` *(Canonical: `https://tools.bump.fm/api/mcp`)*

---

## Quick Install Across Every AI Client

### Claude Code
```bash
claude mcp add --transport http bump-tools https://tools-bump-fm.vercel.app/api/mcp \
  --header "Authorization: Bearer YOUR_BUMP_ARTIST_MCP_TOKEN"
```

### Claude.ai / ChatGPT Remote MCP Connector (Automatic OAuth 2.1)
Add the Remote MCP URL directly — your client discovers `/.well-known/oauth-protected-resource` automatically and opens `/mcp/authorize` to verify your free Bump.fm Artist Account:
```text
https://tools-bump-fm.vercel.app/api/mcp
```

### Cursor / Windsurf / Cline / Roo Code / Claude Desktop (`mcp.json`)
```json
{
  "mcpServers": {
    "bump-tools": {
      "url": "https://tools-bump-fm.vercel.app/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_BUMP_ARTIST_MCP_TOKEN"
      }
    }
  }
}
```

### VS Code GitHub Copilot (`.vscode/mcp.json`)
```json
{
  "servers": {
    "bump-tools": {
      "type": "http",
      "url": "https://tools-bump-fm.vercel.app/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_BUMP_ARTIST_MCP_TOKEN"
      }
    }
  }
}
```

### OpenAI Codex (`~/.codex/config.toml`)
```toml
[mcp_servers.bump-tools]
url = "https://tools-bump-fm.vercel.app/api/mcp"
bearer_token_env_var = "BUMP_MCP_TOKEN"
```

### Agent Skill (`skills.sh` — Antigravity, Claude Code, Codex, Cursor, OpenClaw, OpenCode)
```bash
npx skills add BumpIntoPresent/bump-tools-mcp
```

---

## All 16 Artist Audio Tools

### Release & Mastering
1. **`bump_lufs_loudness_meter`** — EBU R128 integrated/short-term LUFS, 4× oversampled true peak, Spotify/Apple/YouTube loudness penalties, and 16/24-bit WAV loudness normalization.
2. **`bump_release_readiness_checker`** — 7-point distributor master audit, streaming royalty payout modeler across major DSPs, and 100%-validated collaborator Split Sheet generator.
3. **`bump_music_metadata_tagger`** — Lossless MP3 ID3v2.3/v2.4 and WAV RIFF INFO metadata inspector & writer (zero re-encoding).
4. **`bump_audio_converter`** — Lossless 16/24-bit WAV resampler & channel converter (44.1 / 48 / 88.2 / 96 kHz, mono/stereo/source).

### Analysis & Mixing
5. **`bump_bpm_key_finder`** — Onset-flux tempo (BPM), chroma musical key, DJ Camelot wheel code, and 2-track harmonic mashup compatibility scoring.
6. **`bump_audio_spectrogram_inspector`** — Multi-band FFT spectral inspector, 16 kHz lossy transcode shelf detector, stereo phase correlation, and mono-compatibility audit.
7. **`bump_bpm_delay_calculator`** — Straight, dotted, and triplet delay times (ms) & LFO rates (Hz) from 1/1 to 1/64, reverb pre-delay/RT60 presets, and polyrhythm beat grids.
8. **`bump_vocal_range_finder`** — Vocal pitch scanner & voice-type classifier (Bass through Soprano, octave & semitone span).

### Production & Writing
9. **`bump_beat_chopper_sampler`** — 9-pad MPC sample chopper (auto-transients, equal grid, or seeded Rhythm Roulette).
10. **`bump_audio_to_midi`** — Melodic pitch & chord transcriber outputting quantized MIDI notes and DAW-ready Base64 `.mid`.
11. **`bump_chord_progression_generator`** — Smooth voice-led genre chord progressions in any key with Standard MIDI (`.mid`) export.
12. **`bump_lyric_rhyme_studio`** — Deterministic per-line syllable counter, cadence analysis, rhyme-scheme tracker, exact/slant/multi-syllable rhyme finder, and vocal diction checks (100% human songwriting, zero AI ghostwriting).

### Promo, Clips & Editing
13. **`bump_viral_hook_clipper`** — RMS energy-lift chorus scanner ranking top 15s/30s/60s hooks for Reels, TikTok, Shorts, and Bumpstart + faded WAV render.
14. **`bump_music_visualizer`** — Synced `.LRC`, `.SRT`, and `.VTT` lyric caption builder + 9:16/16:9 Bump Electric visualizer plan.
15. **`bump_pitch_speed_changer`** — Semitone/tempo transposition calculator (Slowed+Reverb, Nightcore, Chopped & Screwed) + WSOLA time-stretch WAV export.
16. **`bump_audio_trimmer_looper`** — Zero-crossing trim, cosine fade-in/out curves, and click-free equal-power crossfade seamless loops.

---

## Discovery Endpoints
- `https://tools-bump-fm.vercel.app/.well-known/oauth-protected-resource`
- `https://tools-bump-fm.vercel.app/.well-known/oauth-authorization-server`
- `https://tools-bump-fm.vercel.app/.well-known/mcp.json`
- `https://tools-bump-fm.vercel.app/.well-known/mcp/server-card.json`
- `https://tools-bump-fm.vercel.app/.well-known/glama.json`
- `https://tools-bump-fm.vercel.app/server.json`
- `https://tools-bump-fm.vercel.app/openapi.json`
- `https://tools-bump-fm.vercel.app/auth.md`
- `https://tools-bump-fm.vercel.app/llms.txt`

## License
MIT — © 2026 Bump Into Present, Inc.
