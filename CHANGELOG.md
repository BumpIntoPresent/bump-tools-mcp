# Changelog

## v3.1.0 (2026-12-25)
- **Full 36/36 Tool Parity:** Added `bump_cover_art_studio`, `bump_stem_prep`, and `bump_tuner` alongside `bump_track_report`, `bump_quick_master`, and `bump_release_planner` — 100% of all 36 web tools on `https://tools.bump.fm` are now live over Streamable HTTP MCP.
- **Canonical Production Domain:** Migrated all endpoints, manifests, OAuth 2.1 metadata, and documentation to `https://tools.bump.fm/api/mcp`.
- **8 Modular Agent Skills Pack:** Split the monolithic skill into 8 focused, `skills.sh`-compatible `SKILL.md` skills (`bump-tools-mcp` all-in-one + 7 workflow-specific skills) plus hosted `https://tools.bump.fm/SKILL.md` and `https://tools.bump.fm/.well-known/agent-skills/index.json`.
- **Registry & Client Manifest Compliance:** Fixed `server.json` description length (<= 100 chars), added `smithery.yaml`, and added GitHub Actions manifest/skill CI validation.

## v2.0.0 (2026-12-20)
- Expanded from 16 to 30 real non-AI artist tools across 7 categories (RoyaltyLedger, Playlist Forensics, ClickBridge, DirectBeat, MixTranslate, ZeroWUP DSP, CrateVault, RawTake, SlowTab, StickBridge, StageCue, RigPhysics, SerialBench, PluginCapsule).

## v1.0.0 (2026-12-19)
- Initial release with 16 real DSP audio tools over Streamable HTTP MCP with OAuth 2.1 + PKCE and Bump.fm Artist Account verification.
