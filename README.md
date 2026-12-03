# Flying Carpet

This repository contains the source code for the
[Flying Carpet plugin](https://www.spigotmc.org/resources/flying-carpet.3801/)
from Spigot. This project is no longer maintained. However, it is MIT licensed.
Therefore, feel free to update, modify, and hack on this plugin in any way
that you wish!

---

## Revival port — Paper 1.21.1

This repository is an unofficial revival fork of [Sothatsit/FlyingCarpet](https://github.com/Sothatsit/FlyingCarpet). The original project is no longer maintained for current servers, so it has been ported to **Paper 1.21.1** (Java 21). All credit for the original plugin goes to its original author(s). The original license and copyright notices are preserved unchanged — see `LICENSE` in this repository (license: MIT).

Current port version: **1.4.1-lakuna.1** — see [CHANGELOG.md](CHANGELOG.md) for the port's change history.

What changed in the port:
- Spigot API pinned to Paper API 1.21.1; Java 21; WorldGuard 7.0.9 / WorldEdit 7.3.6 as provided dependencies (soft-depend kept). The original code is unchanged.
- Default config: the pass-through block name 'grass' was renamed to 'short_grass' (the old name no longer resolves and broke enable).
