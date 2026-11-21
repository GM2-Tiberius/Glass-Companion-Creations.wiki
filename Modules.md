# Eden and Zeus modules

Modules live under **Glass Modules** in the Eden module list (F5) and in the Zeus module tree.
Every GLS addon declares the same `CfgFactionClasses` entry, so they all merge into one folder.

**23 modules.**

| Module class | Display name | Addon |
|---|---|---|
| `gls_module_airentry` | Ambience - Air Traffic (Entry) | `gls_props` |
| `gls_module_airexit` | Ambience - Air Traffic (Exit) | `gls_props` |
| `gls_moduleaisignaler` | AI Signalers | `gls_signals` |
| `gls_modulesig_base` | (base class) | `gls_signals` |
| `gls_moduleviceai` | Vices - AI Smokers | `gls_medical` |
| `gls_modulesadm` | SADM Burst | `gls_cbrn` |
| `gls_modulelnstation` | Land Nav Station | `gls_landnav` |
| `gls_module_shoothouse` | Shoothouse - Generator | `gls_armory` |
| `gls_module_building` | Building - Generator | `gls_armory` |
| `gls_support_module_cas` | Support - CAS | `gls_support` |
| `gls_support_module_transport` | Support - Transport | `gls_support` |
| `gls_support_module_arty` | Support - Artillery | `gls_support` |
| `gls_support_module_para` | Support - Paradrop | `gls_support` |
| `gls_support_module_logi` | Support - Logistics | `gls_support` |
| `gls_extract_module_base` | Support - Extraction Airbase | `gls_support` |
| `gls_extract_module_dz` | Support - Extraction Drop Zone | `gls_support` |
| `gls_module_shuttle` | Travel - Air Shuttle Station | `gls_travel` |
| `gls_module_fishpop` | Fishing - Fish Population | `gls_fishing` |
| `gls_module_forage` | Foraging Area | `gls_sustain` |
| `gls_module_wildlife` | Wildlife - Animal Population | `gls_fauna` |
| `gls_module_tracker` | Tracker Area | `gls_tracker` |
| `gls_module_trade` | Trade - Trader | `gls_trade` |
| `gls_module_headlamp_color` | Lights - AI Setup | `gls_headlamp` |


---

## gls_props


### `gls_module_airentry` - Ambience - Air Traffic (Entry)

No module-specific Eden attributes; it runs on its defaults or on the addon's CBA settings.

### `gls_module_airexit` - Ambience - Air Traffic (Exit)

No module-specific Eden attributes; it runs on its defaults or on the addon's CBA settings.


---

## gls_signals


### `gls_moduleaisignaler` - AI Signalers

No module-specific Eden attributes; it runs on its defaults or on the addon's CBA settings.

### `gls_modulesig_base` - (base class)

No module-specific Eden attributes; it runs on its defaults or on the addon's CBA settings.


---

## gls_medical


### `gls_moduleviceai` - Vices - AI Smokers

No module-specific Eden attributes; it runs on its defaults or on the addon's CBA settings.


---

## gls_cbrn


### `gls_modulesadm` - SADM Burst

No module-specific Eden attributes; it runs on its defaults or on the addon's CBA settings.


---

## gls_landnav


### `gls_modulelnstation` - Land Nav Station

No module-specific Eden attributes; it runs on its defaults or on the addon's CBA settings.


---

## gls_armory


### `gls_module_shoothouse` - Shoothouse - Generator

No module-specific Eden attributes; it runs on its defaults or on the addon's CBA settings.

### `gls_module_building` - Building - Generator

No module-specific Eden attributes; it runs on its defaults or on the addon's CBA settings.


---

## gls_support


### `gls_support_module_cas` - Support - CAS

No module-specific Eden attributes; it runs on its defaults or on the addon's CBA settings.

### `gls_support_module_transport` - Support - Transport

No module-specific Eden attributes; it runs on its defaults or on the addon's CBA settings.

### `gls_support_module_arty` - Support - Artillery

No module-specific Eden attributes; it runs on its defaults or on the addon's CBA settings.

### `gls_support_module_para` - Support - Paradrop

No module-specific Eden attributes; it runs on its defaults or on the addon's CBA settings.

### `gls_support_module_logi` - Support - Logistics

No module-specific Eden attributes; it runs on its defaults or on the addon's CBA settings.

### `gls_extract_module_base` - Support - Extraction Airbase

No module-specific Eden attributes; it runs on its defaults or on the addon's CBA settings.

### `gls_extract_module_dz` - Support - Extraction Drop Zone

No module-specific Eden attributes; it runs on its defaults or on the addon's CBA settings.


---

## gls_travel


### `gls_module_shuttle` - Travel - Air Shuttle Station

No module-specific Eden attributes; it runs on its defaults or on the addon's CBA settings.

---

## gls_fishing


### `gls_module_fishpop` - Fishing - Fish Population

Which fish bite: pick a region and fresh or salt water, and optionally the oddballs. Whole Mission covers the map; untick it and size the area to set a river, lake or stretch of coast apart (smallest area wins). Without any module, the CBA defaults apply (Addon Options > GLS Fishing > Fish Population). Make a Fishing Pole lets players with no rod cut one (whole mission).

| Attribute | Title | Type | Default | Notes |
|---|---|---|---|---|
| `gls_fish_region` | Region | STRING | `'any'` | Which part of the world the fish come from. Anywhere: every region at once. |
| `gls_fish_water` | Water | STRING | `'b'` | Freshwater: rivers, lakes, paddies. Saltwater: the sea. Both: everything (fish that live in both always count). |
| `gls_fish_odd` | Oddballs | BOOL | `false` | Adds the oddballs (anglerfish, coelacanth, oarfish, blobfish, axolotl ...). With Anywhere, anything goes. |
| `gls_fish_whole` | Whole Mission | BOOL | `true` | On: applies everywhere not covered by an area module. Off: applies only inside this module's area. |
| `gls_fish_pole` | Make a Fishing Pole | NUMBER | `-1` | ACE Self > Equipment > Make a Fishing Pole: players with no rod can cut and rig a branch pole (30 s by default). Use CBA Setting: Addon Options > GLS Fishing > Make a Fishing Pole decides (off by default). Applies to the whole mission. |


---

## gls_sustain


### `gls_module_forage` - Foraging Area

What players find when they forage (ACE Self > Equipment > Forage): pick a region, how plentiful it is and how many poisonous plants there are. Whole Mission covers the map; untick it and size the area to set a valley, an island or a no-forage zone apart (smallest area wins). Without any module, the CBA defaults apply (Addon Options > GLS Sustain > Foraging).

| Attribute | Title | Type | Default | Notes |
|---|---|---|---|---|
| `gls_forage_region` | Region | STRING | `'any'` | What grows here. Anywhere: everything from every region. Nothing: no foraging at all inside the area. |
| `gls_forage_yield` | Abundance | NUMBER | `1` | How often a search turns something up, on top of the CBA setting. |
| `gls_forage_poison` | Poisonous Plants | NUMBER | `1` | How common the always-poisonous finds are, against the CBA setting Poisonous Share. |
| `gls_forage_whole` | Whole Mission | BOOL | `true` | On: applies everywhere not covered by an area module. Off: applies only inside this module's area. |

---

## gls_headlamp


### `gls_module_headlamp_color` - Lights - AI Setup

Zeus only. Place it on an AI, or within 15 m of one, and a dialog opens: Apply To (This Unit / Whole Group), Light (Keep Current, Headlamp, MX-991/U, Soviet, Remove Light), Color (Keep, Flip Red / White, Red, White) and Strip Night Vision. Players are never re-equipped. If the dialog does not open, it flips the color of the AI it was placed on. See [GLS Headlamp](Mod-Documentation:-GLS-Headlamp).
