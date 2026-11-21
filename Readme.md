# GLS - Arma 3 addons

Addons for MACV-SOG era Arma 3, built under the GLS tag (Glass). Everything here is written for a
**dedicated server** first: locality is handled explicitly, runtime changes go through CBA events rather
than `remoteExec`, and anything that runs over a session uses `serverTime` so heavy time acceleration
does not break it.

**19 addons - 2618 classes, 790 functions, 619 CBA settings, 22 Eden/Zeus modules.**

## The addons

| Addon | What it is | Classes | Functions | Settings | Docs |
|---|---|---:|---:|---:|---|
| **`gls_props`** | Campaign props and devices for Project Samurai: intel loot, the sensor set, porter litters, furniture, contraband, the Nightingale firefight simulator and the Blackjack POW trap. | 424 | 82 | 27 | [guide](Mod-Documentation:-GLS-Props) |
| **`gls_signals`** | Signaling and illumination: pen flares, chemlight buzzsaw, whistles, cricket, bugle, clappers, alarm gongs, AI signalers and VS-17 marker panels and headgear. | 122 | 49 | 19 | [guide](Mod-Documentation:-GLS-Signals) |
| **`gls_signals_vn`** | SOG Prairie Fire compatibility for gls_signals - VS-17 lined versions of the SOG boonies and bandanas. Skipped automatically when SOG is not loaded. | 63 | 0 | 0 | [guide](Mod-Documentation:-GLS-Signals,-Prairie-Fire-Compatibility) |
| **`gls_medical`** | Period medical gear and field pharmacology for ACE medical: pre-GWOT remodels of the ACE items, stimulants and barbiturates with real onset and crash, and vices (cigarettes, cigars, dip, toothpicks). | 116 | 38 | 32 | [guide](Mod-Documentation:-GLS-Medical) |
| **`gls_recondo`** | Fieldcraft for recon teams: Stop and Listen, hearing loss, startled birds, jungle goes quiet, snakes. | 7 | 28 | 83 | [guide](Mod-Documentation:-GLS-Recondo) |
| **`gls_cbrn`** | Chemical, radiological and nuclear threats: CS gas, SONG HONG chemical shells, the SADM backpack nuke, fallout and radiation sickness in ACE medical. | 80 | 64 | 71 | [guide](Mod-Documentation:-GLS-CBRN) |
| **`gls_landnav`** | Land navigation training: ranger pace beads with a live strand, a generated land nav course with lanes and grading, and custom-text signs. | 148 | 50 | 7 | [guide](Mod-Documentation:-GLS-Landnav) |
| **`gls_armory`** | Arms room and training structures: racks and lockers with persistent storage, a clearing barrel, breaching charges, modular walls and floors, targets, and the shoothouse generator. | 478 | 90 | 2 | [guide](Mod-Documentation:-GLS-Armory) |
| **`gls_briefing`** | Briefing boards, projection screens, display panels, prints, base signs and a field TOC with a terrain-relief sand table. | 262 | 60 | 9 | [guide](Mod-Documentation:-GLS-Briefing) |
| **`gls_support`** | Radio support console: CAS, transport, paradrop, artillery, illumination, logistics and helicopter string extraction, timed the way SOG support is timed. | 110 | 77 | 109 | [guide](Mod-Documentation:-GLS-Support) |
| **`gls_travel`** | Moving teams without walking every meter: Fast Travel (On Foot) with a clock advance and encounters, an Air Shuttle route network, and Light Insertion time setting. | 15 | 38 | 43 | [guide](Mod-Documentation:-GLS-Travel) |
| **`gls_mountain`** | Mountaineering: rappel, climb and fast rope on ropes that stay rigged; 20 ft rappel wall and 40 ft tower, eyebolt anchors, edge rigging, cargo nets, fast rope from any slow helicopter, tactical mode with Step In. | 228 | 37 | 23 | [guide](Mod-Documentation:-GLS-Mountain) |
| **`gls_fishing`** | Fishing: branch pole, spincast and fly rods, 92 fish, junk and lost grenades, a Fish Population module, blast fishing, dynamite and an illustrated field guide. | 220 | 33 | 42 | [guide](Mod-Documentation:-GLS-Fishing) |
| **`gls_sustain`** | Food, water, cooking, foraging and hunting as stamina buffs (never penalties): five cookers, Flint and Steel campfires, a packable propane grill, water containers, beverages with buzz and crash, poison, skinning game, a food meter and the Wild Food guide. | 215 | 67 | 65 | [guide](Mod-Documentation:-GLS-Sustain) |
| **`gls_fauna`** | Wildlife and the Montagnard crossbow: deer, gazelle, boar and ibex that graze, bed down and bolt; tigers, cougars and black panthers that stalk and charge; wounded and bloodied dogs; an Animal Population module; a silent crossbow with bolts that stick and can be recovered. | 76 | 34 | 41 | [guide](Mod-Documentation:-GLS-Fauna), [crossbow](Mod-Documentation:-GLS-Fauna,-Montagnard-Crossbow) |
| **`gls_fauna_ace`** | ACE compatibility for gls_fauna: no ACE medical points on animals. Skipped automatically without ACE. | 0 | 0 | 0 | [guide](Mod-Documentation:-GLS-Fauna) |
| **`gls_tracker`** | Sign and trackers: footprints that age and wash out, Read Sign and Brush Out, a Tracker Area module whose hunters follow sign, signal with bamboo clackers and bring dogs. | 14 | 21 | 33 | [guide](Mod-Documentation:-GLS-Tracker) |
| **`gls_trade`** | Trade and barter: a Trader module for any AI or object, a market stall, trade cart and vending machine for Eden and Zeus, player to player offers, prices in cigarettes with trader mood, and intel for sale. | 5 | 22 | 13 | [guide](Mod-Documentation:-GLS-Trade) |
| **`gls_headlamp`** | Lights that actually light: a Glass Werks headlamp and MX-991/U and Soviet chest flashlights, red or white on N / Shift+N, the ACE map light, enemy AI that spot them, AI that use them at night, and a Zeus module to issue them. | 19 | 15 | 33 | [guide](Mod-Documentation:-GLS-Headlamp) |
| **`gls_markers`** | APP-6 map marker set under "Advanced Markers". Pure config addon - no scripts, no locality cost. | 35 | 0 | 0 | [guide](Mod-Documentation:-GLS-Markers) |

## Start here

| If you want to | Read |
|---|---|
| Install the mods and get the load order right | [docs/INSTALL.md](Installation) |
| Find a classname to paste into a script or an arsenal whitelist | [docs/CLASSNAMES_QUICKREF.md](Home) |
| See every class an addon defines | [docs/CLASSNAMES.md](Classnames) |
| Call a GLS function from a mission | [docs/FUNCTIONS.md](Functions) |
| Set something up in Addon Options | [docs/SETTINGS.md](Settings) |
| Place a module in Eden or Zeus | [docs/MODULES.md](Modules) |
| Configure an object in the Eden attributes panel | [docs/EDEN_ATTRIBUTES.md](3Den-Attributes) |
| Find where something sits in the ACE menus | [docs/ACE_MENUS.md](Ace-Menus) |
| Work on the addons themselves | [docs/CONVENTIONS.md](Conventions) |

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
| `gls_mountain` | yes | arsenal, common, interact_menu, interaction | - | no |
| `gls_markers` | no | - | - | no |
| `gls_fauna` | yes | arsenal, interact_menu, interaction (medical optional) | - | no |
| `gls_fauna_ace` | yes | interaction, medical_gui | `gls_fauna` | no |
| `gls_tracker` | yes | optional: interact_menu, interaction, medical | - | no |
| `gls_trade` | yes | interact_menu, interaction | - | no |
| `gls_headlamp` | yes | arsenal, common, interact_menu | - | no |
| `gls_fishing` | yes | arsenal, cargo, common, dragging, interact_menu, interaction | - | no |
| `gls_sustain` | yes | arsenal, common, interact_menu, interaction | - | no |

Notes

- `gls_landnav` requires `gls_signals`: the land nav kit and the course issue whistles, which live there.
- `gls_signals_vn` uses `skipWhenMissingDependencies`, so it can ship in every modpack and simply does
  nothing when SOG Prairie Fire is absent.
- `gls_support` uses `gls_mountain` for fast rope insertions when it is loaded, and falls back to its own rope otherwise.
- `gls_fishing` and `gls_sustain` work alone and together: fish are cleaned and cooked with `gls_sustain`, the two field guides are read with `gls_props`, and `gls_medical` stimulants show on the `gls_sustain` meter. None of these is a hard dependency.
- `gls_fauna`, `gls_tracker`, `gls_trade` and `gls_sustain` work alone and together: game is skinned and butchered with `gls_sustain` (and gives back crossbow bolts), meat, skins and fish sell through `gls_trade`, tracker dogs use the `gls_fauna` dog looks. None is a hard dependency.
- `gls_crossbow` is retired: the crossbow is inside `gls_fauna`, classnames unchanged. Delete the old `gls_crossbow.pbo`.
- `gls_support` replaces SOG Prairie Fire's radio support and does **not** require SOG to work.
- `gls_extract` is retired. `gls_support` contains it, classnames and functions unchanged. Do not load both.
- `GLS_csgas`, `gls_vs17_panels` and `GLS_VS17_*` are retired the same way, merged into `gls_cbrn` and
  `gls_signals`. Empty `CfgPatches` stubs remain so missions saved against the old addons still load.

## Where things show up in game

| Place | What |
|---|---|
| Eden / Zeus asset tree | **Glass Assets** > Logistics, Base Signs, Briefing Boards & Screens, CBRN, Walls & Floors, Targets, Breaching, Intel - Vietnam, Special Equipment, Mountaineering, Fishing, Food and Cooking, Documents & Books |
| Eden / Zeus module tree | **Glass Modules** - every GLS module, named `System - Function` so one system sorts together |
| Addon Options | **GLS \<Addon\>** > section |
| ACE self-interaction | Pace Count and Illumination in the root; Stop and Listen in the root; gear under Equipment |
| Map markers | **Advanced Markers** |
| Arsenal | intel and large carried items under magazines; signal and sensor gear under Tools; Misc. Items for small personal items; GLS folders on the right panel: Personal Effects, Provisions and Barter (food, drinks, fish, skins), Fieldcraft (rods, Flint and Steel, the packed grill); dynamite and the CS grenade in Grenades |

## Third-party content

- `gls_fauna` dog textures are by **johhnnyjboy**.
- Sounds from Freesound (crossbow, whistles, gongs, dog barks and growls) are credited with title, author, link and license in [docs/CREDITS.md](Credits).
- `gls_mountain` ships the Advanced Urban Rappelling animations (Mcruppert / Seth Duda, MIT license), renamed `gls_rope_*`; the license is in `gls_mountain\anims\LICENSE_AUR.txt` and the Workshop page credits them.

## Conventions worth knowing before you script against these

- Classnames are **all lowercase** with a `gls_` prefix. Arma is case sensitive; copy them verbatim.
- Every function uses the `GLS` tag, so it is `GLS_fnc_<name>` from anywhere.
- Carried-item classnames and their placed-object twins are different classes. The carried item is
  the bare name, the object you place in Eden is prefixed `item_` or suffixed `_place` - for example
  `gls_breach_charge` (the magazine) and `item_gls_breach_charge` (the ground object). The inventory
  tables list both.
- Settings marked **global** are decided by the server and pushed to clients. A client cannot override them.
