# gls_cbrn - CBRN

Chemical, radiological and nuclear threats with real protective gear and real consequences: CS gas, SONG HONG chemical shells, the SADM backpack nuke, and radiation sickness that runs through ACE medical.

- 80 classes, 64 functions, 71 CBA settings, 1 module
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

Every value is a CBA setting: [all 71 are listed here](../SETTINGS.md#gls_cbrn).

## Dedicated server notes

Blast damage to units is applied where the unit is local; damage to structures, trees and vehicles is done on the server, rate-limited to `GLS_sadm_perFrame` objects per frame (120 by default) so a burst does not stall the server. Cloud and burst effects are drawn locally on each client, with per-client cloud detail (`GLS_sadm_fxQuality`). Fallout decay uses `serverTime`.

Dialog `idd` block is 735xx-736xx.

## Reference

[Classnames](../CLASSNAMES.md#gls_cbrn) - [Functions](../FUNCTIONS.md#gls_cbrn) - [Settings](../SETTINGS.md#gls_cbrn) - [Modules](../MODULES.md#gls_cbrn) - [ACE menus](../ACE_MENUS.md#gls_cbrn)
