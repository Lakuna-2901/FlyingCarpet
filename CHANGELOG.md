# Changelog

Changes introduced by this revival port. The original project's own history lives in the original repository ([Sothatsit/FlyingCarpet](https://github.com/Sothatsit/FlyingCarpet)) and in this fork's git history.

## [1.4.1-lakuna.1] — 2026-12-03

Unofficial port of [Sothatsit/FlyingCarpet](https://github.com/Sothatsit/FlyingCarpet) to Paper 1.21.1 / Java 21. License: MIT (unchanged from the original).

### Port changes
- Spigot API pinned to Paper API 1.21.1; Java 21; WorldGuard 7.0.9 / WorldEdit 7.3.6 as provided dependencies (soft-depend kept). The original code is unchanged.
- Default config: the pass-through block name 'grass' was renamed to 'short_grass' (the old name no longer resolves and broke enable).

### Verification
- Built successfully and verified running on a Paper 1.21.1 test server (survival2).
