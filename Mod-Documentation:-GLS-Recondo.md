# gls_recondo - Recon fieldcraft

Fieldcraft for recon teams: what a man notices when he stops moving, and what he stops noticing after a firefight.

- 7 classes, 28 functions, **83 CBA settings** - almost all of this addon is behavior, not objects
- Needs CBA (including `cba_keybinding`) and ACE (`ace_common`, `ace_interaction`, `ace_interact_menu`)

Three of the four features are **off by default**. The mission maker turns on what the mission wants.

## Stop and Listen

A stationary player hears nearby men, occupied vehicles and animals as animated signatures, and smells burning and cold fires and lit cigarettes.

- **Red** signatures: unknown.
- **Blue** signatures: own group, or friendlies you have tagged.

Reachable three ways: **ACE self-interaction root**, the scroll menu, and a CBA keybind - **Shift+H** by default, in Toggle or Hold mode. (The keybind avoids W, A, S and D.)

Scent picks up burning fires, cold fires, and lit tobacco from `gls_medical` vices, so a team that stops to listen can smell a camp before it sees one.

Settings are split into four sections: the core behavior, **Signatures** (how they look), **Friendly Echoes** (what counts as friendly), and **Scent**.

## Hearing Loss

Unsuppressed gunfire, explosions, and stepping out of a helicopter dull the game sound and **block Stop and Listen** until hearing recovers.

Off by default (`GLS_hearing_enabled`). This is the setting that makes Stop and Listen a resource rather than a free radar - a team that just shot its way out of something cannot listen for a while.

## Startled Birds

Birds burst up ahead of groups moving on foot, when a player is close enough to see it happen. Runs on the server.

Off by default (`GLS_seagull_enabled`). 17 settings, the most tunable feature in the addon.

## Jungle Goes Quiet

Fast movement by the player or by nearby enemies silences the environmental audio until the wildlife settles. Runs on each client.

Off by default (`GLS_silence_enabled`).

## Snakes

A snake underfoot may bite: an ACE wound, a sound, and pain blur. There is an optional spawner for terrains that have no snakes of their own.

## Setting it up

There is nothing to place. Turn on what you want in **Addon Options > GLS Recondo**:

| Setting | Default | What it does |
|---|---|---|
| `GLS_hearing_enabled` | off | hearing loss from gunfire and explosions |
| `GLS_seagull_enabled` | off | startled birds ahead of moving groups |
| `GLS_silence_enabled` | off | jungle goes quiet on fast movement |

Stop and Listen itself is on, since it is the point of the addon. All 83 settings are [listed here](../SETTINGS.md#gls_recondo).

## Hooks for mission scripts

- `gls_vice_lit` on a unit (set by `gls_medical`) is what the scent system reads for lit tobacco.
- `gls_medical`'s stimulant hallucinations inject **false Stop and Listen contacts** when both addons are loaded, which is the intended interaction rather than a bug to report.

## Dedicated server notes

Startled birds run server-side; Stop and Listen, scent, hearing loss and the audio silencing are all per-client and read local or public state only, so none of it costs server traffic. The signature drawing is local.

## Reference

[Classnames](../CLASSNAMES.md#gls_recondo) - [Functions](../FUNCTIONS.md#gls_recondo) - [Settings](../SETTINGS.md#gls_recondo) - [ACE menus](../ACE_MENUS.md#gls_recondo)
