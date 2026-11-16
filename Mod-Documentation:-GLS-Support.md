# gls_support - Radio Support

A map-bag radio console that calls CAS, transport, paradrops, artillery, illumination, logistics and helicopter string extraction. It replaces SOG Prairie Fire's radio support and **does not require SOG** to work.

- 110 classes, 77 functions, 109 CBA settings, 7 modules
- Needs CBA and ACE (`ace_common`, `ace_interaction`, `ace_interact_menu`)
- Includes the retired `gls_extract` addon, classnames and functions unchanged. **Do not load `gls_extract` alongside it.**

## How it plays

A player with a radio backpack opens **Radio Support** from the ACE self-interaction root, or with the CBA keybind. The console shows a rotary selector for the category, the providers his side can call, their options, and a full map that pans and zooms freely.

| Category | What the caller does |
|---|---|
| **Transport** | Marks a pickup zone, a landing zone and an optional route. The helicopter touches down at the pickup on time, lifts when the team is aboard or on call, flies the route, lands precisely at the LZ - or the caller flies the final approach himself - and leaves once the cabin is empty. |
| **Hover extraction** | Strings, rope ladder or jungle penetrator under an AI helicopter. Called from TRANSPORT > Task > Hover extraction. The ACE menu for it only appears while a helicopter is inbound. |
| **Paradrop** | Marks the drop zone, the run-in and, for HAHO, a release point. The team near the caller is put aboard a ride time before the green light and exits in a stick: static line, HALO or HAHO. |
| **Artillery** | The battery is wherever its module stands. Adjust fire with spotting rounds, each one closer, then fire for effect as a point or line sheaf - or fire for effect straight away and live with the unadjusted error. |
| **Illumination** | The same batteries keep illumination rounds over a point for a set time. |
| **Logistics** | A supply bundle on a steered cargo chute that lands on the mark, with smoke and a chemlight. Preset crates filled in Eden and synced to the module, or custom crates from the crate builder. |
| **CAS** | Pick a flight, its ordnance (read from the mission maker's Eden pylon loadout), release quantity and passes. Click the target, then where the run comes **from** (ingress) and where it breaks off **to** (egress). |

Timing follows SOG's support: aircraft appear out on the run heading exactly so they are over the target at the time on target - 180 s from the ground by default, 30 s for a flight already checked in to the stack with STACK UP. They make the run, break to the egress heading and leave. In the release window they fire their real weapons; every round is re-aimed into a dispersion pattern (bomb sticks, rocket CEP, gun cone), and gun bursts are filled up to the configured rounds per burst. A weapon that will not fire for a script is replaced by the same ammo spawned at the aircraft.

## Setting it up

1. Place the provider module for each category you want in Eden: **Glass Modules > Support - CAS / Transport / Artillery / Paradrop / Logistics**.
2. For CAS, give the aircraft its pylon loadout in Eden. The console reads the actual loadout, so what the mission maker hangs on the aircraft is what the caller can drop.
3. For artillery, the module's position **is** the battery position.
4. For extraction, place **Support - Extraction Airbase** (where helicopters come from) and optionally **Support - Extraction Drop Zone**.
5. Decide who can call: `GLS_support_access` - radio backpack, a trait, or anyone. Radio backpack matching uses the keyword list in `GLS_support_radioKeys` (`prc77,prc25,prc-77,prc-25...`), so it works across mods without naming classes.

See [MODULES.md](../MODULES.md) for every module attribute.

## Gating support behind a mission condition

Each category takes a condition, checked in this order - the first one that exists wins:

1. the provider module's **Call Condition** text in Eden
2. `missionNamespace` variable `GLS_support_condition_<category>` holding code, set by a mission script
3. the CBA setting for the category

Blank or unset means allowed. The caller's unit is passed in as `_this`. An error or a non-boolean result counts as **refused**, and the matching refused message is shown to the caller. Compiled condition text is cached, so the condition can be checked every frame without cost.

Categories are `cas`, `tr`, `arty`, `para`, `logi`, `taxi`. Extraction has its own `GLS_extract_callCond`.

So a Prairie Fire emergency flag that unlocks air support looks like this, in a mission init:

```sqf
GLS_support_condition_cas = {missionNamespace getVariable ["GLC_pf_declared", false]};
GLS_support_condition_tr  = {missionNamespace getVariable ["GLC_pf_declared", false]};
GLS_extract_callCond      = "missionNamespace getVariable ['GLC_pf_declared', false]";
```

The script variable form takes code; the CBA setting form takes the condition as **text**. Both are evaluated with the caller as `_this`.

Refused messages are set per category: `GLS_support_casCondMsg` defaults to "Air support is not authorized...", and the others follow the same pattern.

The server's check is the one that decides. The console runs the same condition only to tell the player why a call is greyed out.

| Setting | Purpose |
|---|---|
| `GLS_support_casCond` / `trCond` / `artyCond` / `paraCond` / `logiCond` / `taxiCond` | condition text per category |
| `GLS_support_*CondMsg` | what the caller is told when refused |
| `GLS_extract_callCond` / `callCondMsg` | the same for hover extraction |
| `GLS_support_enabled`, `GLS_extract_enabled` | master switches |
| `GLS_support_access` | radio backpack / trait / anyone |
| `GLS_support_sideRadio` | radio lines heard by the whole side |
| `GLS_support_trRemote` | let the caller fly the final approach |
| `GLS_support_taxi` | crewed helicopter taxi through ACE Talk To The Pilot |

All 109 settings are in [SETTINGS.md](../SETTINGS.md#gls_support).

## Dedicated server notes

Every call is validated again on the server - radio, side, condition, the caller's group and vehicle - so the console cannot be used to call something the mission disallows. Aircraft are spawned and flown server-side; the caller's map clicks arrive as CBA server events. Flight timing uses `serverTime`, so time acceleration does not shift a time on target.

The console dialog uses `idd` 73800.

## Key classnames

| Class | What |
|---|---|
| `gls_support_module_cas` | Support - CAS |
| `gls_support_module_transport` | Support - Transport |
| `gls_support_module_arty` | Support - Artillery |
| `gls_support_module_para` | Support - Paradrop |
| `gls_support_module_logi` | Support - Logistics |
| `gls_extract_module_base` | Support - Extraction Airbase |
| `gls_extract_module_dz` | Support - Extraction Drop Zone |

## Reference

[Classnames](../CLASSNAMES.md#gls_support) - [Functions](../FUNCTIONS.md#gls_support) - [Settings](../SETTINGS.md#gls_support) - [Modules](../MODULES.md#gls_support) - [Eden attributes](../EDEN_ATTRIBUTES.md#gls_support) - [ACE menus](../ACE_MENUS.md#gls_support)
