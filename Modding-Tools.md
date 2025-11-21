# Overview

TAF Provides a couple tools to ease the burden of UAD modding.

# Hot-Reloading

To perform a hot-reload, press F9. The game should freeze for a moment while it reloads assets. If nothing happened, then check the entire log for errors (especially `post-process all` related errors).

## Full Support:

- `mounts.csv`: Can add/remove/modify entries. Does not work well in the campaign/custom battle constructors.
- `accuraciesEx.csv`:  Can add/remove/modify entries.

## Partial Support:

- `parts.csv`, `components`, `technologies`, `randParts`, `randPartsRefit` all support modifying entries, but not adding or removing.
- `partModels` reloading is only supported for the In-Game Testing Environment.

# [In-Game Testing Environment](https://github.com/DukeDagor/UADRealismDIP/wiki/In%E2%80%90Game-Testing-Environment)

This is an empty grid map used for testing `partModels.csv` scaling. In the future, other assets will also be supported. Still a heavy WIP.