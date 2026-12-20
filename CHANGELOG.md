# Changelog

## 2.0.0 — 2026-12-20
- Expanded **Bump Tools MCP** from 16 to **30 non-AI human-artist tools** across **7 categories** (matching `tools.bump.fm` v2.0.0):
  - Added **Business & Distribution** (`bump_royalty_ledger`, `bump_playlist_forensics`, `bump_click_bridge`, `bump_direct_beat`)
  - Expanded **Analysis & Mixing** (`bump_mix_translate`, `bump_zerowup_dsp`)
  - Expanded **Production & Writing** (`bump_crate_vault`, `bump_raw_take`, `bump_slow_tab`)
  - Added **DJ & Live Stage** (`bump_stick_bridge`, `bump_stage_cue`)
  - Added **Hardware & Rig Lab** (`bump_rig_physics`, `bump_serial_bench`, `bump_plugin_capsule`)
- Upgraded remote Streamable HTTP MCP endpoint (`/api/mcp`), `server.json`, `mcp.json`, OpenAPI 3.1, and `auth.md` manifests to `2.0.0`.

## 1.0.0 — 2026-12-19
- Initial public release of **Bump.fm Artist Audio Tools MCP** (`io.github.BumpIntoPresent/bump-tools`).
- Exposed all 16 non-AI audio mastering, analysis, production, songwriting, and promo DSP tools over Streamable HTTP MCP (`2025-03-26`).
- Added live Bump.fm Artist Account verification gate + full OAuth 2.1 / PKCE (`S256`) + Dynamic Client Registration (`RFC 7591`).
- Added multi-client discovery manifests for Official MCP Registry, Claude Code, Cursor, Codex, VS Code Copilot, Glama, and `skills.sh`.
