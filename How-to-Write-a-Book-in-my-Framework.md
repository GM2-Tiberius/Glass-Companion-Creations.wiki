
# GLS - Arma 3 addons

Addons for MACV-SOG era Arma 3, built under the GLS tag (Glass). Everything here is written for a
**dedicated server** first: locality is handled explicitly, runtime changes go through CBA events rather
than `remoteExec`, and anything that runs over a session uses `serverTime` so heavy time acceleration
does not break it.

**12 addons - 1860 classes, 576 functions, 402 CBA settings, 17 Eden/Zeus modules.**

## The addons

| Addon | What it is | Classes | Functions | Settings | Docs |
|---|---|---:|---:|---:|---|
| **`gls_props`** | Campaign props and devices for Project Samurai: intel loot, the sensor set, porter litters, furniture, contraband, the Nightingale firefight simulator and the Blackjack POW trap. | 424 | 82 | 27 | [guide](docs/mods/gls_props.md) |
| **`gls_signals`** | Signaling and illumination: pen flares, chemlight buzzsaw, whistles, cricket, bugle, clappers, alarm gongs, AI signalers and VS-17 marker panels and headgear. | 122 | 49 | 19 | [guide](docs/mods/gls_signals.md) |
| **`gls_signals_vn`** | SOG Prairie Fire compatibility for gls_signals - VS-17 lined versions of the SOG boonies and bandanas. Skipped automatically when SOG is not loaded. | 63 | 0 | 0 | [guide](docs/mods/gls_signals_vn.md) |
| **`gls_medical`** | Period medical gear and field pharmacology for ACE medical: pre-GWOT remodels of the ACE items, stimulants and barbiturates with real onset and crash, and vices (cigarettes, cigars, dip, toothpicks). | 116 | 38 | 32 | [guide](docs/mods/gls_medical.md) |
| **`gls_recondo`** | Fieldcraft for recon teams: Stop and Listen, hearing loss, startled birds, jungle goes quiet, snakes. | 7 | 28 | 83 | [guide](docs/mods/gls_recondo.md) |
| **`gls_cbrn`** | Chemical, radiological and nuclear threats: CS gas, SONG HONG chemical shells, the SADM backpack nuke, fallout and radiation sickness in ACE medical. | 80 | 64 | 71 | [guide](docs/mods/gls_cbrn.md) |
| **`gls_landnav`** | Land navigation training: ranger pace beads with a live strand, a generated land nav course with lanes and grading, and custom-text signs. | 148 | 50 | 7 | [guide](docs/mods/gls_landnav.md) |
| **`gls_armory`** | Arms room and training structures: racks and lockers with persistent storage, a clearing barrel, breaching charges, modular walls and floors, targets, and the shoothouse generator. | 478 | 90 | 2 | [guide](docs/mods/gls_armory.md) |
| **`gls_briefing`** | Briefing boards, projection screens, display panels, prints, base signs and a field TOC with a terrain-relief sand table. | 262 | 60 | 9 | [guide](docs/mods/gls_briefing.md) |
| **`gls_support`** | Radio support console: CAS, transport, paradrop, artillery, illumination, logistics and helicopter string extraction, timed the way SOG support is timed. | 110 | 77 | 109 | [guide](docs/mods/gls_support.md) |
| **`gls_travel`** | Moving teams without walking every meter: Fast Travel (On Foot) with a clock advance and encounters, an Air Shuttle route network, and Light Insertion time setting. | 15 | 38 | 43 | [guide](docs/mods/gls_travel.md) |
| **`gls_markers`** | APP-6 map marker set under "Advanced Markers". Pure config addon - no scripts, no locality cost. | 35 | 0 | 0 | [guide](docs/mods/gls_markers.md) |

## Start here

| If you want to | Read |
|---|---|
| Install the mods and get the load order right | [docs/INSTALL.md](docs/INSTALL.md) |
| Find a classname to paste into a script or an arsenal whitelist | [docs/CLASSNAMES_QUICKREF.md](docs/CLASSNAMES_QUICKREF.md) |
| See every class an addon defines | [docs/CLASSNAMES.md](docs/CLASSNAMES.md) |
| Call a GLS function from a mission | [docs/FUNCTIONS.md](docs/FUNCTIONS.md) |
| Set something up in Addon Options | [docs/SETTINGS.md](docs/SETTINGS.md) |
| Place a module in Eden or Zeus | [docs/MODULES.md](docs/MODULES.md) |
| Configure an object in the Eden attributes panel | [docs/EDEN_ATTRIBUTES.md](docs/EDEN_ATTRIBUTES.md) |
| Find where something sits in the ACE menus | [docs/ACE_MENUS.md](docs/ACE_MENUS.md) |
| Work on the addons themselves | [docs/CONVENTIONS.md](docs/CONVENTIONS.md) |

## Dependencies

CBA is required by everything except `gls_markers`. ACE requirements differ per addon - `gls_briefing`
and `gls_markers` do not need ACE at all.

| Addon | CBA | ACE components | GLS | SOG Prairie Fire |
|---|:-:|---|---|:-:|
| `gls_props` | yes | captives, common, explosives, interact_menu, interaction | - | no |
| `gls_signals` | yes | common, dragging, interact_menu, interaction, wardrobe | - | no |
| `gls_signals_vn` | no | - | `gls_signals` | required |
| `gls_medical` | yes | arsenal, captives, common, interact_menu, interaction, medical, medical_status, medical_treatment | - | no |
| `gls_recondo` | yes | common, interact_menu, interaction | - | no |
| `gls_cbrn` | yes | arsenal, cargo, common, dragging, interact_menu, interaction, medical, medical_gui, medical_treatment | - | no |
| `gls_landnav` | yes | common, interact_menu | `gls_signals` | no |
| `gls_armory` | yes | common, explosives, interact_menu, interaction | - | no |
| `gls_briefing` | yes | - | - | no |
| `gls_support` | yes | common, interact_menu, interaction | - | no |
| `gls_travel` | yes | common, interact_menu, interaction | - | no |
| `gls_markers` | no | - | - | no |

Notes

- `gls_landnav` requires `gls_signals`: the land nav kit and the course issue whistles, which live there.
- `gls_signals_vn` uses `skipWhenMissingDependencies`, so it can ship in every modpack and simply does
  nothing when SOG Prairie Fire is absent.
- `gls_support` replaces SOG Prairie Fire's radio support and does **not** require SOG to work.
- `gls_extract` is retired. `gls_support` contains it, classnames and functions unchanged. Do not load both.
- `GLS_csgas`, `gls_vs17_panels` and `GLS_VS17_*` are retired the same way, merged into `gls_cbrn` and
  `gls_signals`. Empty `CfgPatches` stubs remain so missions saved against the old addons still load.

## Where things show up in game

| Place | What |
|---|---|
| Eden / Zeus asset tree | **Glass Assets** > Logistics, Base Signs, Briefing Boards & Screens, CBRN, Walls & Floors, Targets, Breaching, Intel - Vietnam, Special Equipment |
| Eden / Zeus module tree | **Glass Modules** - every GLS module, named `System - Function` so one system sorts together |
| Addon Options | **GLS \<Addon\>** > section |
| ACE self-interaction | Pace Count and Illumination in the root; Stop and Listen in the root; gear under Equipment |
| Map markers | **Advanced Markers** |
| Arsenal | intel and large carried items under magazines; signal and sensor gear under Tools; Misc. Items for small personal items |

## Conventions worth knowing before you script against these

- Classnames are **all lowercase** with a `gls_` prefix. Arma is case sensitive; copy them verbatim.
- Every function uses the `GLS` tag, so it is `GLS_fnc_<name>` from anywhere.
- Carried-item classnames and their placed-object twins are different classes. The carried item is
  the bare name, the object you place in Eden is prefixed `item_` or suffixed `_place` - for example
  `gls_breach_charge` (the magazine) and `item_gls_breach_charge` (the ground object). The inventory
  tables list both.
- Settings marked **global** are decided by the server and pushed to clients. A client cannot override them.

