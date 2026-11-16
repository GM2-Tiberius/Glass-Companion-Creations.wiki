# gls_signals_vn - SOG Prairie Fire compatibility

VS-17 lined versions of the SOG Prairie Fire boonies and bandanas, with their ACE wardrobe entries.

- 63 classes (all `CfgWeapons` headgear), no functions, no settings
- Needs `gls_signals` and SOG Prairie Fire (`loadorder_f_vietnam`)

## Why it is a separate addon

It uses `skipWhenMissingDependencies`, so the game **skips this addon entirely** when SOG Prairie Fire is not loaded. That means it can ship in every modpack without producing errors for players who do not own or load SOG.

If you want VS-17 headgear on vanilla bases instead, that is in [`gls_signals`](gls_signals.md) and needs no SOG.

## What it adds

VS-17 lined variants of the SOG boonie hats and bandanas, each one registered with ACE wardrobe so the lining can be turned out or in like the vanilla-based versions.

Nothing to configure and nothing to place - the headgear appears in the arsenal alongside the SOG originals.

## Reference

[Classnames](../CLASSNAMES.md#gls_signals_vn)
