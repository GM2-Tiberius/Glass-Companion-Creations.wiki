# gls_signals - Signals and illumination

Everything a team uses to signal: light, noise, and panels. Plus AI that signal back.

- 122 classes, 49 functions, 19 CBA settings, 2 modules
- Needs CBA and ACE (`ace_common`, `ace_interaction`, `ace_interact_menu`, `ace_dragging`, `ace_wardrobe`)
- Absorbed `gls_vs17_panels`, `GLS_VS17_Boonie`, `GLS_VS17_Bandana` and `GLS_VS17_PocketProbe`, plus the whistle, buzzsaw and Illumination menu that used to live in `gls_landnav`. Classnames, function names and settings are unchanged.

## Illumination

**ACE self-interaction > Illumination**: pen flares, drop chemlight, and the chemlight buzzsaw (a chemlight on a cord, spun - `GLS_buzzsaw_speed` sets the spin rate).

Each one has its own on/off setting, under `GLS_illum_*`.

> Flares create their `#lightpoint` locally on every client from a CBA global event. A light created on the server is not shown on clients, which is why it is done this way.

## Audible signals

**ACE self-interaction root, below Illumination**: pea whistle, lip whistle (needs no item), cricket (the Click-R), bugle, and bamboo clappers.

Alarm gongs - shell casing and bronze - are placed objects with their own ACE interaction, and they **ring when the metal is shot**.

Range, AI hearing range and AI reaction are set per device. `GLS_audible_aiMode` chooses whether AI go **Aware** or actively **Investigate**, and `GLS_audible_aiSearchers` caps how many come looking.

The bugle calls are real recordings of German army signal calls, named in English in game.

## AI Signalers

AI group leaders carry signal devices and use them: first contact, charge, rally, withdraw, all clear. They will also strike nearby alarm gongs.

Two ways to set it up:

1. **CBA settings** - a chance per side, on by default (`GLS_aisig_enabled`).
2. **Glass Modules > AI Signalers** (`gls_moduleaisignaler`) - place it in Eden for explicit control.

Zeus also gets "Signal: ..." modules to sound a call on demand.

`GLS_aisig_rallyLoss` (30%) is the group losses that trigger a rally call; `GLS_aisig_chargeDist` (120 m) is how close they have to be to charge.

## VS-17 marker panels

Full panel and cut section, placeable on the ground and on roofs, with flip, fold and carry. Carried as items, placed as objects.

VS-17 **lined boonies and bandanas** on vanilla bases, where ACE wardrobe turns the lining out or in. The SOG Prairie Fire versions of the same thing are in [`gls_signals_vn`](Mod-Documentation:-GLS-Signals,-Prairie-Fire-Compatibility), which loads only when SOG is present.

The PocketProbe is included here too.

## Dedicated server notes

Panel placement and flipping go through CBA events - client requests, server validates and acts, one global event back - and commands with local arguments like `setVectorDirAndUp` are executed where the object is local. Signal sounds are played locally on each client; AI reaction is decided on the server.

## Key classnames

| Class | What |
|---|---|
| `gls_moduleaisignaler` | AI Signalers module |
| `gls_whistle` family, `gls_cricket`, `gls_bugle`, `gls_clappers` | audible signal items |
| VS-17 panel items and objects | see the [inventory](Classnames#gls_signals) |

## Credits

Recordings from Freesound, cut, gated and faded for the game:

- Lip whistle: "whistle.wav" by THE_bizniss, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), [freesound.org/s/39548](https://freesound.org/s/39548/)
- "Hey, Over Here" lure: "Wolf Whistle" by Ashe Kirk / Owlish Media (OwlStorm), CC0, [freesound.org/s/320150](https://freesound.org/s/320150/)
- Pea whistle: "coach_whistle_35_long" by kirkpatrick.live, [freesound.org/s/495367](https://freesound.org/s/495367/)
- Bronze gong: "gong2_96khz24bit" by psuess, [freesound.org/s/194433](https://freesound.org/s/194433/)
- Shell-casing gong: "pot gong" by komitwav, [freesound.org/s/679051](https://freesound.org/s/679051/), compressed and driven louder

Licenses and the other sources: [CREDITS.md](Credits).

## Reference

[Classnames](Classnames#gls_signals) - [Functions](Functions#gls_signals) - [Settings](Settings#gls_signals) - [Modules](Modules#gls_signals) - [ACE menus](Ace-Menus#gls_signals)
