# Bump.fm Artist Audio Tools MCP (`tools.bump.fm`)

[![Official MCP Registry](https://img.shields.io/badge/Official_MCP_Registry-Live-7243ef)](https://registry.modelcontextprotocol.io/v0.1/servers?search=tools-bump-fm) [![Listed on MCPMails Open Directory](https://mcpmails.com/directory/badge/bump-fm-artist-audio-tools-mcp.svg)](https://mcpmails.com/directory/bump-fm-artist-audio-tools-mcp) [![License: MIT](https://img.shields.io/badge/License-MIT-7243ef.svg)](LICENSE)

![Bump Tools](assets/og-image.png)

**30 real non-AI music mastering, royalty auditing, DSP analysis, DJ/stage rig, hardware engineering, songwriting, and release-promo tools exposed as a Remote Streamable HTTP MCP Server** for **Claude, Cursor, ChatGPT, VS Code Copilot, Windsurf, OpenAI Codex, Cline, Roo Code, OpenCode, Zed, and Antigravity**.

> **Free Bump.fm Artist Account Required:** Tool discovery (`tools/list`) is open; invoking any of the 30 MCP tools (`tools/call`) requires verifying a free **Bump.fm Artist Account** via OAuth 2.1 or a signed Bearer key.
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

## All 30 Artist Audio & Rig Tools

### Release & Mastering
1. **`bump_lufs_loudness_meter`** — EBU R128 integrated/short-term LUFS, 4× oversampled true peak, Spotify/Apple/YouTube loudness penalties, and 16/24-bit WAV loudness normalization.
2. **`bump_release_readiness_checker`** — 7-point distributor master audit, streaming royalty payout modeler across major DSPs, and 100%-validated collaborator Split Sheet generator.
3. **`bump_music_metadata_tagger`** — Lossless MP3 ID3v2.3/v2.4 and WAV RIFF INFO metadata inspector & writer (zero re-encoding).
4. **`bump_audio_converter`** — Lossless 16/24-bit WAV resampler & channel converter (44.1 / 48 / 88.2 / 96 kHz, mono/stereo/source).

### Business & Distribution
5. **`bump_royalty_ledger`** — RFC-4180 CSV/TSV parser for DistroKid, CD Baby, TuneCore, LANDR & RouteNote catching $0 payout rows, YouTube Red gaps, ISRC migration diffs, collaborator splits & SoundExchange LOD packets.
6. **`bump_playlist_forensics`** — Spotify for Artists CSV Z-score bot-spike & SPL/save-rate auditor, dispute letter drafter, and playlist Shannon artist-entropy risk scorecard.
7. **`bump_click_bridge`** — Paid Meta ad click-leakage funnel math, deduplicated `fbq` + Graph CAPI `event_id` JSON payloads, and `<15KB` standalone smart-link HTML generator.
8. **`bump_direct_beat`** — Stem-resistant TagLock audio watermarking (`Low-Drum`/`Mid-Side`/`High-Air`) and 0%-commission Non-Exclusive / Exclusive beat license contract builder.

### Analysis & Mixing
9. **`bump_bpm_key_finder`** — Onset-flux tempo (BPM), chroma musical key, DJ Camelot wheel code, and 2-track harmonic mashup compatibility scoring.
10. **`bump_audio_spectrogram_inspector`** — Multi-band FFT spectral inspector, 16 kHz lossy transcode shelf detector, stereo phase correlation, and mono-compatibility audit.
11. **`bump_bpm_delay_calculator`** — Straight, dotted, and triplet delay times (ms) & LFO rates (Hz) from 1/1 to 1/64, reverb pre-delay/RT60 presets, and polyrhythm beat grids.
12. **`bump_vocal_range_finder`** — Vocal pitch scanner & voice-type classifier (Bass through Soprano, octave & semitone span).
13. **`bump_mix_translate`** — `<80Hz` sub-bass phase correlation, 3-band RGB waveform density, speaker translation biquad simulation (iPhone/Car/Club PA/Auratone), and REW `.txt` room-mode & SBIR acoustic solver.
14. **`bump_zerowup_dsp`** — 2048-pt Hann COLA STFT dynamic spectral resonance suppressor, adaptive Berouti noise-floor gating, 50/60Hz harmonic de-hum, and impulse de-click.

### Production & Writing
15. **`bump_beat_chopper_sampler`** — 9-pad MPC sample chopper (auto-transients, equal grid, or seeded Rhythm Roulette).
16. **`bump_audio_to_midi`** — Melodic pitch & chord transcriber outputting quantized MIDI notes and DAW-ready Base64 `.mid`.
17. **`bump_chord_progression_generator`** — Smooth voice-led genre chord progressions in any key with Standard MIDI (`.mid`) export.
18. **`bump_lyric_rhyme_studio`** — Deterministic per-line syllable counter, cadence analysis, rhyme-scheme tracker, exact/slant/multi-syllable rhyme finder, and vocal diction checks (100% human songwriting, zero AI ghostwriting).
19. **`bump_crate_vault`** — Sample spectral fingerprinting, one-shot/loop classification, orphaned DAW missing-sample fuzzy relinker, and safe dry-run bash/PowerShell deduplication scripts.
20. **`bump_raw_take`** — Uncompressed vocal YIN pitch stability, vibrato rate/extent (Hz/cents), dynamic crest factor (AGC warning), singer's formant tilt (`2–4 kHz`), and loopback ping latency check.
21. **`bump_slow_tab`** — Pitch-locked practice speed/tuning calculator, Auto Speed-Ramp stepper, and `.slowtab.json` / ASCII tab practice sheet exporter.

### DJ & Live Stage
22. **`bump_stick_bridge`** — Rekordbox XML, Traktor NML, VirtualDJ XML & M3U8 library converter, CDJ-2000NXS2/FAT32 pre-flight auditor, and 16 kHz Fake-FLAC FFT spectral detector.
23. **`bump_stage_cue`** — ChordPro ±12 semitone / Capo / Nashville Number transposer and sample-locked stereo L-FOH Backing / R-Click+Section-Cue WAV stem generator.

### Hardware & Rig Lab
24. **`bump_rig_physics`** — 74-pedal / 15-PSU isolated power rail & 4-Cable-Method validator (`+20%` digital inrush margin), `T = μ(2Lf)²` multi-scale & Bass VI string tension solver, DIY KiCad/PedalPCB BOM arbitrage, and true-scale mm 125B/1590B SVG drill templates.
25. **`bump_serial_bench`** — Deterministic 15-brand guitar, bass, Boss/Roland pedal & Selmer/Conn/Bach wind serial decoder, scored counterfeit checklists, and all-in used repair margin calculator.
26. **`bump_plugin_capsule`** — Ableton `.als` XML / Reaper `.rpp` plugin dependency auditor (94+ plugin DRM/WUP/ARM64/CLAP ledger), local inventory scan scripts, and Dijkstra shortest-path legal crossgrade solver.

### Promo, Clips & Editing
27. **`bump_viral_hook_clipper`** — RMS energy-lift chorus scanner ranking top 15s/30s/60s hooks for Reels, TikTok, Shorts, and Bumpstart + faded WAV render.
28. **`bump_music_visualizer`** — Synced `.LRC`, `.SRT`, and `.VTT` lyric caption builder + 9:16/16:9 Bump Electric visualizer plan.
29. **`bump_pitch_speed_changer`** — Semitone/tempo transposition calculator (Slowed+Reverb, Nightcore, Chopped & Screwed) + WSOLA time-stretch WAV export.
30. **`bump_audio_trimmer_looper`** — Zero-crossing trim, cosine fade-in/out curves, and click-free equal-power crossfade seamless loops.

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
