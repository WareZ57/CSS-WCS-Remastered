# Changelog

## 1.1.0 (2026-12-15)

Runs on the 64-bit server too, with the 64-bit build of
[CSS EventScripts Remastered](https://github.com/WareZ57/CSS-EventScripts-Remastered) (1.1.0) and Metamod:Source and
SourceMod in their x86-64 builds. Tested with bots on all 12 races (passive skills, ultimates, abilities, XP, map
changes).

### Fixed

- `wcs.cancel()` (used by `wcs_cancelulti`): set the cooldown to 0 instead of `None` when the skill had no previous
  cooldown for this player; `checkEvent1` then failed on `int('None')`. `checkEvent1` also reads an invalid stored
  cooldown as 0.
- `wcs_color` with the weapon flag: no exception when the player has weapons but none in hand (just spawned,
  switching).

## 1.0.0 — 2026-10-28

First release: Warcraft Source 0.78.5g.4g.3 for [CSS EventScripts Remastered](https://github.com/WareZ57/CSS-EventScripts-Remastered)
on Counter-Strike: Source as of 2025. Details: [docs/TECHNICAL.md](docs/TECHNICAL.md).

### Added

- `addons/eventscripts/_autoload/wcs.cfg`: WCS loads at server start, no `autoexec.cfg` change needed.
- `est_compat.smx`: es_tools commands used by WCS (`est_setgravity`, `est_getwallbetween`…).
- [docs/RACES.md](docs/RACES.md): the 12 races and their skills.

### Fixed

- `wcs_restriction` did not start (event hooked before WCS declares it).
- Hundreds of `DataTable warning` lines per minute from effects above the engine limits (`wcs_effects` clamps them).
- WCS admins erased at every restart (keygroup file name case).
- Admin example in the old `STEAM_0:x:y` SteamID format, which never matches on the current game.
- SourceMod plugins updated (deprecated `FindSendPropOffs` and `FCVAR_PLUGIN`, compile without warnings).

The crash when loading WCS was an EventScripts bug, fixed in CSS EventScripts Remastered 1.0.0.

## 0.78.5g.4g.3 Beta

The original release by Tha Pwned and kRypT0n!Te, kept unchanged in [original/](original).
