# Conventions

How these addons are built, so a change fits the rest and does not break on a dedicated server. If you are only using the mods, you do not need this file - read the [guide for the addon](mods/) instead.

## Naming

| Thing | Rule | Example |
|---|---|---|
| Classnames | all lowercase, `gls_` prefix, short | `gls_grenade_cs` |
| Carried item vs placed object | the item is the bare name, the Eden object is prefixed | `gls_beads_od_black` / `item_gls_beads_od_black` |
| Functions | `GLS` tag, so `GLS_fnc_<name>` | `GLS_fnc_courseStart` |
| Display names | literal, never themed | "Plywood Wall, Door, Right (2m)", not "shoot-house wall" |
| Module display names | `System - Function`, so one system sorts together | "Support - CAS", "Support - Transport" |
| Setting categories | `["GLS <Addon>", "<Section>"]` | `["GLS Land Nav", "Pace Count"]` |

Arma is case sensitive. A classname that differs only in case is a different class, and the usual symptom is an item that silently fails to spawn.

## Folder layout

```
gls_<addon>/
  $PBOPREFIX$
  config.cpp              CfgPatches first; Eden/Zeus classes in units[], items in weapons[]
  cfg<Section>_<area>.hpp  included inside its parent class
  dialog_<area>.hpp
  data/                   p3d, model.cfg, paa, rvmat
  data/ui/                icons, preview/
  functions/<area>/fn_<name>.sqf
  sounds/
```

Build scripts stay **outside** the addon folder, in a separate `gls_<addon>_src`, so they never get packed into the PBO.

Dialog `idd`/`idc` blocks are allocated per addon to avoid collisions: land nav 731xx-732xx, briefing 733xx-734xx, CBRN 735xx-736xx, armory 737xx, support console 738xx, support crate builder 739xx, fishing 740xx, sustain 741xx-742xx, trade 743xx. Next free block is 744xx.

## Locality - the part that matters on a dedicated server

Most "works in the editor, broken on the server" bugs are locality. The rules these addons follow:

**Eden attribute expressions run on the server only**, before postInit, never on clients and never for JIP players. So:

- A value only the server uses can stay server-local.
- A value a client reads after the object changes hands is set public: `_this setVariable ['x', _value, true]`.
- Anything a client has to *draw* from attributes is sent one frame after postInit, one JIP CBA event per object. Singleplayer and a local host hide this bug, because there the server is also a client.

**Runtime changes go through CBA events, never `remoteExec`.** Client sends `CBA_fnc_serverEvent`, the server merges and validates, then one `CBA_fnc_globalEventJIP` per object with a fixed id, cleaned up with `CBA_fnc_removeGlobalEventJIP`. No `CfgRemoteExec` whitelist to maintain, and the server stays the authority.

**Every event a client sends is re-checked on the server** - radio, side, condition, the unit's group and vehicle. The console only shows; the server decides.

**Commands with local arguments** (`setVectorDirAndUp`, `animateSource`) run where the object is local: send a global event and act where `local _obj`.

**No networked work inside an init handler.** An object's init event handler fires inside `createVehicle`, before the object is on the network - public `setVariable`, JIP events and Global commands sent from there never reach clients. Wait one frame with `CBA_fnc_execNextFrame`. The same goes for events that carry a newly created object.

**CBA event listeners are registered in a CfgFunctions `preInit = 1` function**, never in postInit. CBA replays stored JIP events one frame after its own postInit, and CfgFunctions postInit functions run scheduled and queued behind every other mod's, so on a dedicated server a postInit listener can be late and the replayed event is dropped. Loops, scans and ACE actions stay in postInit.

**CBA settings are the other way round**: registered from CBA XEH preInit, never from a CfgFunctions `preInit` function, otherwise they do not appear in Eden's Addon Options. Settings live in their own `fn_<area>Settings.sqf` containing only `CBA_fnc_addSetting` calls, and config.cpp loads it by path:

```cpp
class Extended_PreInit_EventHandlers {
    class gls_<addon>_settings {
        init = "call compileScript ['\gls_<addon>\functions\<area>\fn_<area>Settings.sqf']";
    };
};
```

**Every addon has a Master Switch** (Nov 2026): `GLS_<addon>_master`, CHECKBOX, global, default on, needs restart,
registered with no sub-category so CBA lists it first. Off, it stops the addon's postInit functions, module functions,
object init / XEH handlers and every ACE action condition in config. preInit listeners, settings, arsenal folders and
3DEN handlers stay. `gls_model_kit/tools/add_master_switch.py <Mods>` adds and gates all of it and is safe to re-run:
run it after adding new postInit functions, modules or ACE actions. Scripted ACE actions made in a gated postInit are
covered by the gate; ones made anywhere else need the check by hand.

**Textures** that change often or differ per player are drawn locally by each client (`setObjectTexture`, never the Global variant) from public variables or a JIP event; the dedicated server skips drawing entirely. A texture set rarely, like sign text, may instead be set by the server with the Global commands one frame after the object exists.

**Time that runs over a session** uses `serverTime`, not game time.

**Lights everyone must see** (illumination flares) are created locally on each client from a global event. A `#lightpoint` created on the server is not shown on clients.

## SQF traps

These each cost a debugging round:

- `[a, b] select cond` evaluates **both** elements first. Never put an expression there that can error - use `if then else`.
- Nested `forEach`: `_x` is the inner element inside the inner loop. Capture the outer one first.
- A `private` declared inside an `if` block is gone after it. Declare first, assign inside.
- `exitWith` leaves only the innermost block - inside a `switch` case it leaves the case.
- State shared between spawned scripts goes in local variables, not a shared hashmap another script may overwrite between statements.
- **Config macros drop commas inside quoted arguments.** Arma's preprocessor turns `MACRO(x, "['a', 'b']")` into `['a' 'b']` (GNU cpp does not, so a local preprocess looks fine). Write such classes out in full. `check_addons.py` flags it.
- Dialog controls inherit `tooltip` from their base class. Give every button its own, and set it in script for every state of a control that changes meaning.

## Editor categories

One tree, shared by every addon, so they merge into a single folder:

- **Glass Assets** (`gls_cat_assets`) with subcategories `gls_subcat_logistics`, `gls_subcat_signs`, `gls_subcat_brief_boards`, `gls_subcat_cbrn`, `gls_subcat_ply`, `gls_subcat_ply_cmu`, `gls_subcat_cage`, `gls_subcat_targets`, `gls_subcat_breach`, `gls_subcat_mountain`, `gls_subcat_trade`, plus the `gls_props` ones (Intel - Vietnam, Special Equipment).
- **Glass Modules** - `category = "GLS_ZeusModules"`, declared in every addon that has a module. Modules are not assets; they never go in Glass Assets.
- Eden has only two levels, so families of one system share a display-name prefix to sort together ("Walls & Floors: Plywood", "Walls & Floors: Cage").

Also set a vanilla `vehicleClass`. Add a new subcategory as `gls_subcat_<short>` and record it here.

## ACE integration

- Real-world gear uses the framework players already know - ACE explosives, ACE arsenal tabs, vanilla door actions - not a parallel set of custom actions.
- **Drag / carry / cargo** for every free-standing prop players might rearrange: `ace_dragging_canDrag`, `dragPosition`, `ignoreWeight`, `ace_cargo_canLoad`, `ace_cargo_size` (small sign 1, medium 2, large board 3, 2 m table 4). Wall-mounted items, whose origin is the panel center, are **not** made movable - ACE sets them down buried or floating.
- A class with its own `class EventHandlers` bypasses CBA class event handlers, which ACE config drag/carry needs. Such a class sets drag and carry by script on every machine, or keeps XEH explicitly.
- **Progress actions get an animation**: kneel-and-work while the bar runs. `GLS_fnc_cbrnWorkAnim` does this; reuse it.
- **Medical items** set `ACE_isMedicalItem = 1`, and treatments in `ACE_Medical_Treatment_Actions` inherit `CheckPulse`. The callback runs on the medic's machine, sends a CBA target event to the patient, whose machine applies it, writes the ACE log and reports back.
- **Every item a player can carry and get from the arsenal has an arsenal description** (design rule, Nov 2026), including items the arsenal does not show by default. Two config lines on the item: `gls_lore` (what it is, one line, period voice) and `gls_effect` (what it actually does in game, concise). Mirror them in `descriptionShort` as `lore<br/>Effect: effect` for the vanilla inventory tooltip. Never weight only.
- The stats panel reads them through two shared classes, defined identically in every GLS addon that has items (so load order changes nothing), with `ace_arsenal` in `requiredAddons`:

```cpp
class ace_arsenal_stats {
    class statBase;
    class gls_stat_lore: statBase {
        scope = 2; priority = 2; stats[] = {"gls_lore"}; displayName = "Description"; showText = 1;
        textStatement = "params ['_stat', '_config']; getText (_config >> (_stat select 0))";
        condition = "params ['_stat', '_config']; (getText (_config >> (_stat select 0))) != ''";
        tabs[] = {{0,1,2,3,4,5,6,7,8,9,10,11,12,13,14}, {0,1,2,3,4,5,6,7}};
    };
    class gls_stat_effect: gls_stat_lore { priority = 1; stats[] = {"gls_effect"}; displayName = "Effect"; };
};
```

  ACE has 15 left tabs (0-14) and 8 right tabs (0-7); any higher index throws "15 elements provided, 18 expected" from `ace_arsenal_fnc_compileStats` at startup. Every GLS addon with items now uses these two classes (`gls_medical` moved off its own `gls_medLore` / `gls_medEffect`, Nov 2026). Exception: `gls_briefing` must load without ACE, so it carries `gls_lore` / `gls_effect` on the pointer stick but no stats block and no `ace_arsenal` requirement; any other GLS addon's stats classes display them.
- **One source for the text**: `gls_model_kit/tools/arsenal_text.py` holds the Description / Effect of every carried item (`lookup(classname)`). The generators (`build_medical.py`, `build_vice.py`, `build_items.py`, `build_breach.py`) read it, and hand-written configs are kept in step with it. New item: add it there first.
- **Lore voice**: brief, period, a little dry humor where it fits (Brokhausen). Intel loot gets a short line and the Effect "Intel. Bring it back for S-2." Content written for the whole community: no team names (the unit's own team stays out of item text).
- Self-describing display names for items that differ in function ("AN/PDR-27 Radiacmeter (Low Range)").

## Third-party assets

Only under a permissive license (MIT, CC-BY, OFL). Vendor the files into the addon renamed to GLS names, ship the license text next to them, and credit the author on the Workshop page. `gls_mountain` does this with the Advanced Urban Rappelling animations.

## Merging an addon into another

Move files under `functions/<old>/`, `data/<old>/`, `sounds/<old>/`, rewrite paths, include the old configs with `#include`, keep every classname and function name, and leave an empty `CfgPatches` class with the old addon's name - no `requiredAddons`, no `units` - so missions saved against it still load. `gls_extract`, `GLS_csgas` and the VS-17 addons were all retired this way.

## Packing

Addons are packed as unbinarized PBOs, not binarized and not signed. Each addon ships as the addon folder only - never an `@mod` folder, `mod.cpp` or `keys`.
