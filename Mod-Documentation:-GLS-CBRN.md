# gls_cbrn - CBRN

Chemical, radiological and nuclear threats with real protective gear and real consequences: CS gas, SONG HONG chemical shells, the SADM backpack nuke, the M29 Davy Crockett, and radiation sickness that runs through ACE medical.

- 106 classes, 79 functions, 85 CBA settings, 2 modules
- Needs CBA and a lot of ACE: `ace_common`, `ace_medical`, `ace_medical_treatment`, `ace_medical_gui`, `ace_interaction`, `ace_interact_menu`, `ace_dragging`, `ace_cargo`, `ace_arsenal`
- With **ACE No Medical** (no `ace_medical`) Arma skips this addon quietly (`skipWhenMissingDependencies`): no error, and none of it loads. Missions that place its classes will report them missing.
- Absorbed the retired `GLS_csgas` addon; classnames, function names and setting variables are unchanged, and the settings now live under **GLS CBRN**

## CS gas

`gls_grenade_cs` is a custom M7A2. It throws a tear gas cloud that affects players **and AI**.

On a player: eye irritation builds and decays, vision blurs, coughing, burns over time, and at a threshold unconsciousness. Masked players are protected, but a mask costs stamina (`GLS_csgas_maskStamina`, 8% by default).

On AI: a reaction threshold, then a chance to drop the weapon, go prone in an agony animation, and retreat - each one a separate setting, with a skill multiplier so better AI shrug it off longer. AI will recover a dropped weapon if `GLS_csgas_aiRearm` is on.

**Mask whitelist.** `GLS_csgas_maskList` is a comma-separated list of facewear and headgear that protects. It ships with the SOG Prairie Fire M17 masks already listed, so it works out of the box with SOG without naming classes in config. `GLS_csgas_overlayList` controls which masks additionally get the screen overlay.

The **XM28 Grasshopper** mask (`gls_mask_xm28`, plus a light version and NVG-slot variants) is included - and it is **CS only**. It deliberately does not protect against radiation; `GLS_rad_maskBlock` lists it so it can never be counted as a radiological mask.

ACE medical gains **Flush eyes with water** on the head, using a canteen or water bottle.

## SONG HONG chemical shells

Project Samurai content: a shell item, crates, and a loaded porter litter. Destroying a crate or a litter releases a slow-burn cloud. Only M17 and KM-32 masks protect against it - the XM28 does not.

| Class | What |
|---|---|
| `gls_shell_songhong` | the shell (magazine) |
| `item_gls_shell_songhong` | ground item |
| `gls_crate_songhong`, `gls_crate_songhong_open` | crates |
| `gls_litter_songhong` | porter litter, loaded |

## SADM

The M159 in its H-912 pack - a backpack nuke. Full handling sequence: emplace, dig in, arm with a combination and a mechanical timer, disarm, or tamper with someone else's.

Burying takes an entrenching tool by default and a minute. Arming needs the combination (`GLS_sadm_code`, default `1147`); wrong codes lock the panel out after three tries. Tampering is a separate skill check with its own chance of simply setting the thing off.

Yield is fixed per device - CBA default or set per device or module, from 10 t to 1 kt.

The burst, in order: flash and flash blindness, thermal burns, prompt radiation, a blast wave scaled by distance (applied to units where they are local, and to structures, trees and vehicles on the server), a fireball and mushroom cloud, a terrain crater, scorched ground, and a fallout plume downwind that decays by t^-1.2.

**Glass Modules > SADM Burst** (`gls_modulesadm`) can detonate, arm a synced device, or produce the aftermath only - useful for starting a mission in the hours after a burst.

## M29 Davy Crockett

A crew-served recoilless rifle that throws an atomic bomb about as far as you can see, and not quite as far as you would like. Tripod-mounted 155 mm launcher, a 37 mm spotting rifle on its side, and the M388 round sitting on the muzzle where everybody can admire it.

**Getting it there.** Two backpacks, `gls_crockett_tube_pack` and `gls_crockett_tripod_pack`, assemble into the launcher the vanilla way (tube on your back, tripod on the ground). The M388 rides on a third man's packboard (`gls_m388_pack`). The launcher can be ACE dragged and loaded as cargo. It only comes apart when it is unloaded. A launcher placed in Eden or Zeus starts with the M388 on the muzzle and five spotting rounds; one put together from packs starts empty.

**Shooting it.**

1. ACE Interact on the launcher > **Load 37 mm Spotting Rounds** (five to a pack, `gls_spot37_mag`).
2. Get in and open the **vanilla artillery computer**, or lay it by hand with the elevation keys. Fire a spotting round: red tracer out, white smoke where it lands.
3. Correct until the smoke is where you want the problem solved.
4. ACE Interact > **Load M388**, from the loader's packboard or from a round lying within 5 m. It shows up on the muzzle.
5. Same zone, same lay, fire. Both rounds fly the same path. Then get small.

| Zone | Artillery computer range |
|---|---|
| Zone 1 | 850 - 1,440 m |
| Zone 2 | 1,400 - 2,400 m |
| Zone 3 | 2,350 - 4,000 m |

There is no arming panel: keeping the round off the launcher is the safety. The fuze goes live `GLS_crockett_armTime` seconds into the flight (2 by default), so a round that hits the tree in front of you is a dud. Duds stay on the ground and can be picked up again, by anybody.

**The burst** is a ground burst through the same pipeline as the SADM: flash, burns, prompt radiation, blast, fallout, dosimeters, masks and ACE medical all behave the same way. At the default 10 t, everything within about 35 m is gone, buildings come down to about 70 m, and prompt radiation is dangerous past 290 m. The SADM Effects and Radiation settings apply here too.

| Class | What |
|---|---|
| `gls_crockett_m29` | the launcher. Eden attributes: M388 loaded, spotting rounds loaded, yield |
| `gls_crockett_tube_pack`, `gls_crockett_tripod_pack` | the launcher as two backpacks |
| `gls_m388` | the round on its cradle: ACE carry, drag, cargo, Put On Packboard |
| `gls_m388_pack` | the round on a packboard. ACE Self > Equipment > Set Down M388 |
| `gls_spot37_mag`, `item_gls_spot37_mag` | 37 mm spotting rounds, five to a pack, and their ground item |

**Settings** (GLS CBRN > Davy Crockett)

| Setting | Default | What |
|---|---|---|
| `GLS_crockett_master` | on | Master switch. Off: nothing loads, rounds in the air land as duds |
| `GLS_crockett_canLoad` | on | Players can load the M388. Off: only rounds loaded at mission start |
| `GLS_crockett_needAuth` | off | Needs authorization: no loading, and no burst, until the release variable is true |
| `GLS_crockett_authVar` | `GLS_crockett_released` | Name of that mission variable. Point it at a flag you already have, such as a Prairie Fire declaration |
| `GLS_crockett_authMsg` | "Nuclear release has not been granted." | Shown to a refused loader |
| `GLS_crockett_yield` | 10 t | 5, 10, 20, 50 or 100 t. Separate from the SADM |
| `GLS_crockett_armTime` | 2 s | Fuze arms after |
| `GLS_crockett_dudRound` | on | Duds stay on the ground |
| `GLS_crockett_scaleBlast`, `_scaleHeat`, `_scaleRad`, `_scaleFallout` | 1 | Effect scales |
| `GLS_crockett_loadTime`, `GLS_crockett_spotTime` | 15 s, 5 s | Loading times |

**Glass Modules > Davy Crockett Release** (`gls_modulecrockett`) grants or withdraws authorization, at mission start or on a trigger. In Zeus each placement flips it.

If the artillery computer does not open, check ACE's setting that disables it.

## Radiation

Dose and radiation sickness run inside **ACE basic medical**: the medical log, heart rate, pain, collapse and death. Skin and clothing contamination is tracked separately from inhaled fallout.

Dose is modified by cover - 0.4 under a roof, 0.7 in a vehicle, 0.15 in an armored vehicle - and by radiological masks and CBRN suits. Lethal dose defaults to 600 rad with 20 minutes to death.

| Class | What |
|---|---|
| `gls_im93` | IM-93/UD dosimeter |
| `gls_pdr27` | AN/PDR-27 radiacmeter (low range) |
| `gls_im174` | IM-174/PD radiacmeter (high range) |
| `gls_deconkit` | radiological decon kit - removes 95% of contamination in 10 s |
| `gls_arspack` | ARS treatment pack - supportive care, lasts an hour |
| `gls_atom_marker` / `gls_sign_atom` | ATOM contamination markers, carried and placed |

Each instrument carries ACE Arsenal stat lines describing its range and use, and the display names say which is which ("AN/PDR-27 Radiacmeter (Low Range)") so a player picking gear in the arsenal can tell them apart without reading documentation.

Medical actions appear in the ACE medical menu: decon kit, ARS pack, and a radiation check.

## Setting it up

Nothing is required - the grenade and gear work as soon as the addon loads. For a mission built around it:

1. Add the masks your units should have to `GLS_csgas_maskList` if they are not SOG M17s or the XM28.
2. For a SADM mission, place the device in Eden (`gls_sadm_pack` as a backpack, or `gls_sadm` deployed) and set the yield and combination.
3. For an aftermath mission, place the **SADM Burst** module in aftermath-only mode.
4. Check `GLS_rad_duration` (fallout lifetime, 180 min default) against your mission length - these are real minutes.

Every value is a CBA setting: [listed here](../SETTINGS.md#gls_cbrn), plus the Davy Crockett table above.

## Dedicated server notes

Blast damage to units is applied where the unit is local; damage to structures, trees and vehicles is done on the server, rate-limited to `GLS_sadm_perFrame` objects per frame (120 by default) so a burst does not stall the server. Cloud and burst effects are drawn locally on each client, with per-client cloud detail (`GLS_sadm_fxQuality`). Fallout decay uses `serverTime`.

Dialog `idd` block is 735xx-736xx.

## Reference

[Classnames](../CLASSNAMES.md#gls_cbrn) - [Functions](../FUNCTIONS.md#gls_cbrn) - [Settings](../SETTINGS.md#gls_cbrn) - [Modules](../MODULES.md#gls_cbrn) - [ACE menus](../ACE_MENUS.md#gls_cbrn)