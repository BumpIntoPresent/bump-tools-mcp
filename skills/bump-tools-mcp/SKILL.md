---
name: bump-tools-mcp
description: >-
  Run 30 real non-AI music mastering, royalty CSV auditing, Spotify bot forensics,
  smart-link CAPI modeling, TagLock beat watermarking, mix translation & REW room analysis,
  STFT resonance suppression, sample fingerprinting, raw vocal pitch/formant analysis,
  tab slowdown, DJ XML/NML & Fake-FLAC detection, live split FOH/click stems, pedalboard PSU
  & string tension physics, 15-brand serial decoding, DAW plugin DRM auditing, LUFS, BPM/Key,
  MIDI, and promo clip tools via Bump.fm's Remote Streamable HTTP MCP server.
license: MIT
compatibility: Works with any Streamable HTTP MCP client (Claude Code, Claude Desktop, ChatGPT, Cursor, Windsurf, VS Code Copilot, Codex, Antigravity). Free Bump.fm Artist Account required.
metadata:
  author: Bump.fm
  version: "2.0.0"
  homepage: https://tools-bump-fm.vercel.app/mcp
  repository: https://github.com/BumpIntoPresent/bump-tools-mcp
---

# Bump.fm Artist Audio & Rig Tools MCP (`bump-tools-mcp`)

Remote Streamable HTTP MCP server exposing **30 real human-artist tools**, gated by a free **Bump.fm Artist Account**.

- **Remote MCP Endpoint:** `https://tools-bump-fm.vercel.app/api/mcp` (Canonical: `https://tools.bump.fm/api/mcp`)
- **Free Bump.fm Artist Account Signup:** `https://bumpstart.bump.fm/submit` (or `https://bump.fm/artists`)
- **MCP Portal & Key Generator:** `https://tools-bump-fm.vercel.app/mcp`
- **OAuth 2.1 Discovery:** `https://tools-bump-fm.vercel.app/.well-known/oauth-protected-resource`

## Authentication Workflow

1. Create a free Bump.fm Artist Account at https://bumpstart.bump.fm/submit.
2. Connect via OAuth 2.1 (automatic in Claude, ChatGPT, Cursor, VS Code) OR verify your live Bump.fm artist profile at https://tools-bump-fm.vercel.app/mcp to obtain a signed `bump_mcp_v1...` Bearer token.
3. Pass `Authorization: Bearer <token>` on every `tools/call` request. `tools/list` is open for discovery.

## All 30 Tools

| Tool Name | Purpose |
| :--- | :--- |
| `bump_lufs_loudness_meter` | EBU R128 integrated/short-term LUFS, 4x true peak, Spotify/Apple penalties, WAV normalization |
| `bump_release_readiness_checker` | 7-point master audit, streaming royalty payout estimator, 100% collaborator Split Sheet |
| `bump_music_metadata_tagger` | Read & write lossless MP3 ID3v2.3/v2.4 and WAV RIFF INFO tags |
| `bump_audio_converter` | Resample & convert 16/24-bit WAV up to 96 kHz (mono/stereo/source) |
| `bump_royalty_ledger` | DistroKid/CD Baby/TuneCore/LANDR/RouteNote CSV audit, YT Red gaps, splits, LOD & ISRC diff |
| `bump_playlist_forensics` | Spotify for Artists CSV Z-score bot spike detection, dispute draft & playlist Shannon entropy |
| `bump_click_bridge` | Paid Meta ad click leakage math, CAPI `event_id` deduplication & `<15KB` smart-link HTML |
| `bump_direct_beat` | Stem-resistant broadband TagLock watermarking + 0%-commission beat lease/exclusive contracts |
| `bump_bpm_key_finder` | Onset-flux BPM, chroma key, Camelot wheel code & 2-track DJ mashup compatibility |
| `bump_audio_spectrogram_inspector` | FFT spectrum, 16 kHz lossy cutoff detection, stereo phase correlation & mono collapse audit |
| `bump_bpm_delay_calculator` | Straight/dotted/triplet ms & Hz delay matrix, reverb pre-delay/RT60, polyrhythm beat grids |
| `bump_vocal_range_finder` | Detect sustained vocal notes or classify lowest/highest notes into octave span & voice type |
| `bump_mix_translate` | `<80Hz` sub phase, 3-band RGB bins, speaker translation profiles & REW `.txt` room acoustics |
| `bump_zerowup_dsp` | 2048-pt Hann STFT dynamic resonance suppression, spectral denoise, 50/60Hz de-hum & de-click |
| `bump_beat_chopper_sampler` | 9-pad MPC slicing (auto-transients, equal grid, or Rhythm Roulette) |
| `bump_audio_to_midi` | Transcribe monophonic melodies & chords to quantized MIDI notes + Base64 `.mid` |
| `bump_chord_progression_generator` | Voice-led genre chord progressions in any key + Base64 Standard MIDI `.mid` |
| `bump_lyric_rhyme_studio` | Per-line syllable counts, cadence consistency, rhyme scheme, slant & multi-syllable rhymes |
| `bump_crate_vault` | Sample spectral fingerprint, one-shot/loop classification, orphan DAW relink & cleanup script |
| `bump_raw_take` | Vocal YIN pitch stability, vibrato rate/extent, crest factor (AGC flag) & singer's formant tilt |
| `bump_slow_tab` | Pitch-locked tempo/semitone/cent practice math, Speed-Ramp step & `.slowtab.json`/TXT sheets |
| `bump_stick_bridge` | Rekordbox/Traktor/VDJ/M3U8 library migration, CDJ USB pre-flight & Fake-FLAC FFT detector |
| `bump_stage_cue` | ChordPro ±12 / Capo / Nashville transpose & sample-locked L-FOH / R-Click+Cue WAV stems |
| `bump_rig_physics` | 74-pedal / 15-PSU rail & 4CM validator, multi-scale string tension, BOM arbitrage & drill SVG |
| `bump_serial_bench` | 15-brand guitar/pedal/wind serial decoder, scored counterfeit checklists & repair valuation |
| `bump_plugin_capsule` | Ableton `.als` / Reaper `.rpp` DRM & Rosetta audit, scan scripts & Dijkstra crossgrade solver |
| `bump_viral_hook_clipper` | Rank highest-energy 15s/30s/60s TikTok/Reels/Bumpstart hooks + faded WAV clip |
| `bump_music_visualizer` | Generate synced `.LRC`, `.SRT`, and `.VTT` lyric captions + 9:16/16:9 visualizer plan |
| `bump_pitch_speed_changer` | Semitone/tempo transposition math (Slowed+Reverb, Nightcore) & WSOLA time-stretch WAV |
| `bump_audio_trimmer_looper` | Zero-crossing trim, cosine fade curves & equal-power crossfaded seamless loops |
