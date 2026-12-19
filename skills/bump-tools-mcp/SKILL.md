---
name: bump-tools-mcp
description: >-
  Run 16 real non-AI music mastering, LUFS loudness metering, BPM & Camelot key detection,
  7-point release readiness & collaborator split sheet generation, lossless WAV conversion,
  MP3/WAV metadata tagging, FFT spectrogram & stereo phase auditing, delay/polyrhythm math,
  vocal range classification, 9-pad beat chopping, audio-to-MIDI transcription, chord
  progression MIDI generation, lyric cadence & slant rhyme analysis, 15s viral hook finding,
  synced LRC/SRT captions, pitch/speed transposition, and zero-cross looping via Bump.fm's
  Remote Streamable HTTP MCP server. Requires a free Bump.fm Artist Account.
license: MIT
compatibility: Works with any Streamable HTTP MCP client (Claude Code, Claude Desktop, ChatGPT, Cursor, Windsurf, VS Code Copilot, Codex, Antigravity). Free Bump.fm Artist Account required.
metadata:
  author: Bump.fm
  version: "1.0.0"
  homepage: https://tools-bump-fm.vercel.app/mcp
  repository: https://github.com/BumpIntoPresent/bump-tools-mcp
---

# Bump.fm Artist Audio Tools MCP (`bump-tools-mcp`)

Remote Streamable HTTP MCP server exposing **16 real audio DSP tools for independent artists**, gated by a free **Bump.fm Artist Account**.

- **Remote MCP Endpoint:** `https://tools-bump-fm.vercel.app/api/mcp` (Canonical: `https://tools.bump.fm/api/mcp`)
- **Free Bump.fm Artist Account Signup:** `https://bumpstart.bump.fm/submit` (or `https://bump.fm/artists`)
- **MCP Portal & Key Generator:** `https://tools-bump-fm.vercel.app/mcp`
- **OAuth 2.1 Discovery:** `https://tools-bump-fm.vercel.app/.well-known/oauth-protected-resource`

## Authentication Workflow

1. Create a free Bump.fm Artist Account at https://bumpstart.bump.fm/submit.
2. Connect via OAuth 2.1 (automatic in Claude, ChatGPT, Cursor, VS Code) OR verify your live Bump.fm artist profile at https://tools-bump-fm.vercel.app/mcp to obtain a signed `bump_mcp_v1...` Bearer token.
3. Pass `Authorization: Bearer <token>` on every `tools/call` request. `tools/list` is open for discovery.

## All 16 Tools

| Tool Name | Purpose |
| :--- | :--- |
| `bump_lufs_loudness_meter` | EBU R128 integrated/short-term LUFS, 4x true peak, Spotify/Apple penalties, WAV normalization |
| `bump_release_readiness_checker` | 7-point master audit, streaming royalty payout estimator, 100% collaborator Split Sheet |
| `bump_music_metadata_tagger` | Read & write lossless MP3 ID3v2.3/v2.4 and WAV RIFF INFO tags |
| `bump_audio_converter` | Resample & convert 16/24-bit WAV up to 96 kHz (mono/stereo/source) |
| `bump_bpm_key_finder` | Onset-flux BPM, chroma key, Camelot wheel code & 2-track DJ mashup compatibility |
| `bump_audio_spectrogram_inspector` | FFT spectrum, 16 kHz lossy cutoff detection, stereo phase correlation & mono collapse audit |
| `bump_bpm_delay_calculator` | Straight/dotted/triplet ms & Hz delay matrix, reverb pre-delay/RT60, polyrhythm beat grids |
| `bump_vocal_range_finder` | Detect sustained vocal notes or classify lowest/highest notes into octave span & voice type |
| `bump_beat_chopper_sampler` | 9-pad MPC slicing (auto-transients, equal grid, or Rhythm Roulette) |
| `bump_audio_to_midi` | Transcribe monophonic melodies & chords to quantized MIDI notes + Base64 `.mid` |
| `bump_chord_progression_generator` | Voice-led genre chord progressions in any key + Base64 Standard MIDI `.mid` |
| `bump_lyric_rhyme_studio` | Per-line syllable counts, cadence consistency, rhyme scheme, slant & multi-syllable rhymes |
| `bump_viral_hook_clipper` | Rank highest-energy 15s/30s/60s TikTok/Reels/Bumpstart hooks + faded WAV clip |
| `bump_music_visualizer` | Generate synced `.LRC`, `.SRT`, and `.VTT` lyric captions + 9:16/16:9 visualizer plan |
| `bump_pitch_speed_changer` | Semitone/tempo transposition math (Slowed+Reverb, Nightcore) & WSOLA time-stretch WAV |
| `bump_audio_trimmer_looper` | Zero-crossing trim, cosine fade curves & equal-power crossfaded seamless loops |
