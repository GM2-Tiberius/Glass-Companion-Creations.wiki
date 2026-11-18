# Install and server setup

## What you need

| Requirement | Notes |
|---|---|
| Arma 3 2.14 or later | `requiredVersion = 2.14` in every addon |
| CBA_A3 | Required by every addon except `gls_markers`. `cba_main`, `cba_xeh`, `cba_settings`, and `cba_keybinding` for the addons with keybinds |
| ACE3 | Required by most addons. `gls_briefing` and `gls_markers` do not need it. See the dependency table in the [root README](Readme) |
| SOG Prairie Fire | Only for `gls_signals_vn`. Every other addon works without it |

## Load order

Mod load order does not matter for most of these, with two exceptions that the engine handles on its own:

- `gls_landnav` declares `gls_signals` in `requiredAddons`, so the engine loads signals first.
- `gls_signals_vn` declares `loadorder_f_vietnam` with `skipWhenMissingDependencies`, so it is simply skipped when SOG Prairie Fire is not present. It is safe to ship in a modpack that some players load without SOG.

One thing is worth checking: ACE root interaction menu order follows addon load order. `gls_cbrn` requires `ace_medical_gui` specifically so the ACE medical entries sort above the GLS ones.

## Do not load these together

`gls_extract` is retired - `gls_support` contains the whole extraction system with classnames and functions unchanged. Loading both gives you duplicate class errors.

The same applies to `GLS_csgas` (now in `gls_cbrn`), `gls_vs17_panels` and `GLS_VS17_Boonie` / `GLS_VS17_Bandana` / `GLS_VS17_PocketProbe` (now in `gls_signals`). Each of those lives on only as an empty `CfgPatches` stub inside the addon that absorbed it, so missions saved against the old addon still load.

## Dedicated server

Everything here is built for a dedicated server, but two settings decide how it behaves:

1. **Global settings.** Any CBA setting with `isGlobal = 1` is decided by the server and pushed to clients; a client cannot override it. Persistent storage, radio requirements, and anything that has to be the same for everyone are global. Set them server-side in `userconfig` or through the in-game Addon Options as admin. The [settings reference](Settings) marks the scope of every setting.
2. **Persistent storage.** `gls_armory` writes rack and locker contents to the **server profile**. On a dedicated server that is the profile named by `-name=` in the server's command line. If racks come up empty between missions, that profile is where to look.

### Time acceleration

Anything in these addons that runs over a session - decay, countdowns, cooldowns, extraction timers, drug onset and crash - uses `serverTime` rather than game time, so heavy time acceleration and day/night skips do not distort it. Drug and vice timings in `gls_medical` are documented in real seconds for that reason, and so are the food, hydration, beverage and sickness timers in `gls_sustain`.

## Packing

Pack each addon folder as it is, unbinarized, with the `prefix` header taken from its `$PBOPREFIX$` file (`gls_model_kit/src/pack_pbo.py <addon> <out.pbo>` does exactly that). A PBO without the prefix header loads its config but cannot find any of its own files: missing textures, models and scripts everywhere.

## Verifying an install

Fastest check that an addon actually loaded and registered:

```sqf
isClass (configFile >> "CfgPatches" >> "gls_support")
```

To confirm the CBA settings registered (they are registered from XEH preInit, so they appear in Eden too):

```sqf
!isNil "GLS_support_enabled"
```

In the editor, **Settings > Addon Options** (`Ctrl+Alt+S`) should list a **GLS \<Addon\>** category for each loaded addon that has settings.
