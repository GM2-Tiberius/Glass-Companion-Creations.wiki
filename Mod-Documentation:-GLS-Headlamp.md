# gls_headlamp - Headlamp and Chest Flashlights

Three lights that actually light: a modern headlamp and two period chest flashlights. Each one is red by default (white for the Soviet light), switches to the other color on a key, lights the ACE map, and gets you spotted by enemy AI who can see it. AI wear and use them too, and Zeus can issue them to a unit or a whole group.

- 9 item classes (each light off / red / white) in the face slot, the same 9 in the NVG slot, 1 Zeus module, 15 functions, 33 CBA settings
- Needs CBA and ACE (`ace_common`, `ace_interact_menu`, `ace_arsenal`)
- Trade values in `gls_trade` (headlamp 25, MX-991/U 18, Soviet 12 cigarettes)

## The lights

| Light | Classes | Worn | Default color | Beam follows |
|---|---|---|---|---|
| Headlamp, Glass Werks | `gls_headlamp` | forehead, on a 20 mm ranger green elastic | red | where you look |
| Flashlight, MX-991/U Angle Head | `gls_flashlight_mx991` | clipped high on the left chest | red | where your body faces |
| Flashlight, Soviet Army | `gls_flashlight_soviet` | hooked high on the left chest | white | where your body faces |

Each light comes in three classes, off (`<class>`), red (`<class>_red`) and white (`<class>_white`), plus the same three for the NVG slot with `_nv` on the end (`gls_headlamp_nv`, `gls_headlamp_red_nv`...). Only the off classes show in the arsenal. Opening the ACE Arsenal switches your light off, so saved loadouts keep the off class.

- **Headlamp, Glass Werks**: a Byte-style 2xAAA lamp in OD green with a white spot and a red LED, GLASS on the end and the Glass Werks skull on the front. The band is fitted tight to the stock Arma head so it hides under a boonie. The lamp sits just above the brows.
- **MX-991/U**: the GI angle-head flashlight. Fluted OD tube, round lens housing with knurled rings, "U.S. MX-991/U" stamped on the elbow, black switch plate and spring clip. Warm incandescent bulb; red is the red filter.
- **Soviet army flashlight**: bakelite box on a button hook, chrome bezel, red and green filter tabs on top. Plain white bulb by default; red is the filter.

The chest lights sit where BI's sample vest puts the left shoulder strap. Thin web gear leaves them standing a little proud; bulky plate carriers may cover the back edge. Facewear is not drawn in first person, so you only see your own headlamp in third person; the NVG slot is drawn in first person.

## Using a light

| How | On / Off | Red / White |
|---|---|---|
| Keybind (Configure Addons > GLS Headlamp) | **N** | **Shift+N** |
| ACE Self > Equipment | Light: Turn On / Light: Turn Off | Light: Switch to White / Switch to Red |

N is shared with night vision. With the light in the NVG slot, N only works the light. With the light in the face slot and goggles in the NVG slot, N switches both, so the light can never lock you out of your night vision. The switch clicks, audible a few meters away.

If you wear a light in each slot, the face slot one is the one the keys control.

## What the light does

- **Light**: white is two lights, a narrow spot that throws far and a wide soft flood that lights your hands and the ground around you. Red is a soft flood plus a weaker short spot (Red Spot Brightness 0 turns the spot off). The chest lights are dimmer bulbs (MX-991/U x0.55, Soviet x0.4 of the headlamp, settings).
- **Aim**: a headlamp's beam goes where you look, centered on your screen in first person whether the rifle is lowered, at the ready or aimed. A chest light's beam goes where your body faces, a little down, and nothing on your body blocks it (Arma lights cast no shadows from people or weapons).
- **The map**: with ACE map illumination on, a lit light lights the map in its color, as ACE's own flashlights do. The headlamp sets itself as your map light; a flashlight you picked yourself in ACE's map menu is left alone.
- **Other players** see the beam and the glow of the lamp when they are in front of it (Glow Seen From).
- **Enemy AI** notice it. Every 2 seconds the server checks every lit light: enemy AI within range (white 300 m, red 40 m), in front of the light (within 80 degrees of where the wearer looks, or faces for a chest light) and with a clear line of sight learn where the wearer is, faster the closer they are. Only after dark by default. The engine's own AI spotting only knows weapon and vehicle lights, so this is scripted.
- **AI wearers**: AI with a light in either slot switch it on after dark and off at daylight, in their color: what Zeus gave them, else AI Default Color (each light's own by default).

## Zeus: Lights - Issue to Squad

Glass Modules > **Lights - Issue to Squad** (`gls_module_headlamp_color`). Drop it on any AI soldier and pick:

| Field | Choices |
|---|---|
| Light | Headlamp, MX-991/U, Soviet, Remove Light |
| Color | Its Default (Soviet white, others red), Red, White |
| Rest of Squad | 0-100 %: how many of the other AI in his squad get one too, picked at random (100 everyone, 0 only him) |
| Only This Soldier | just him, not his squad |
| Remove Night Vision | on by default: takes the goggles of everyone who gets a light |

The light goes in the face slot if it is free, else the NVG slot, else it replaces the facewear. They switch it on after dark in that color (at once if it is already dark). Players are never re-equipped.

## Settings

Addon Options > GLS Headlamp. Light and AI settings are global (the mission's values win); Performance and Switching are each player's own.

| Section | Setting | Default |
|---|---|---|
| | Master Switch | on |
| Light | White Spot Brightness / Width / Reach / Falloff | 20000 / 40 deg / 80 m / 0.15 |
| Light | White Flood Brightness / Width / Reach | 2500 / 170 deg / 12 m |
| Light | Red Brightness / Width / Reach (flood) | 400 / 120 deg / 8 m |
| Light | Red Spot Brightness / Width / Reach / Falloff | 1500 / 35 deg / 25 m / 0.35 |
| Light | MX-991/U Brightness, Soviet Flashlight Brightness (x headlamp) | 0.55, 0.4 |
| Light | Beam Aim (deg, + raises every beam) | 0 |
| Light | Glow Seen From | 400 m |
| Light | Light in Daylight | off |
| Performance | Most Headlamps Drawn (a lit light is two lights) | 12 |
| Performance | Draw Distance | 600 m |
| Switching | Turns On In | Its Default Color (or Last Color Used) |
| Switching | Click Sound | on |
| AI Spotting | AI Notice Headlamps, Only After Dark | on, on |
| AI Spotting | White Seen From / Red Seen From | 300 m / 40 m |
| AI Spotting | Seen Within / How Fast They Notice / Check Every | 80 deg / 1.5 / 2 s |
| AI Wearers | AI Use Headlamps | on |
| AI Wearers | AI Default Color | Each Light's Own (or Red, White) |

## How it works

- **States are classes.** Off, red and white are separate items, like CBA's switchable weapon lights. The key swaps the worn class (`addGoggles` / `linkItem` are global), so every machine and every player joining later sees the right state without a network message of its own. The lit classes glow (emissive lens or LED).
- **Lights are local.** Each player's computer makes its own `#lightreflector`s for the lit lights near its camera (a light made on the server is never shown on clients). They hang from the light's memory point (`pilot`, the eyes, for the headlamp; `Spine3` for the chest lights) with the item's offset, and every frame they are pointed where the wearer looks or faces.
- **Per-item config**: `gls_headlamp_mode`, `gls_headlamp_off/red/white`, `gls_headlamp_lightMem`, `gls_headlamp_lightPos[]`, `gls_headlamp_lightTilt`, `gls_headlamp_aim` (view / body), `gls_headlamp_mulVar` / `gls_headlamp_mul`, `gls_headlamp_whiteColor[]`, `gls_headlamp_defColor`. A new light only needs these.
- **AI** runs on the server (spotting every 2 s, switching every 5 s). Switches go to the machine where the AI is local (server or headless client) as CBA events.
- **Fit**: the headlamp band and the chest lights were measured on BI's sample character and vest (Arma 3 Samples, `Test_Character_01`). Every light is skinned to one bone (Head or Spine3), with LODs 1 / 2 / 4 / 8, a per-part shadow volume and a small geometry box.

## Functions

| Function | Where | What |
|---|---|---|
| `GLS_fnc_headlampSettings` | every machine (XEH preInit) | CBA settings |
| `GLS_fnc_headlampEvents` | every machine (preInit) | CBA listeners: arsenal opened, reveal, switch, Zeus apply / equip / message |
| `GLS_fnc_headlampInit` | every machine (postInit) | server: AI loops; players: keybinds, light loop, aim, Zeus dialog hook |
| `GLS_fnc_headlampInfo` | any | `[unit]` -> `[slot, class, mode, config]` |
| `GLS_fnc_headlampSwitch` | unit's machine | `[unit, "toggle" / "color" / "on" / "off" / "red" / "white"]` |
| `GLS_fnc_headlampLights` | client, 4x a second | which lights get a light; ACE map light |
| `GLS_fnc_headlampMakeLight` | client | the `#lightreflector`s for one light |
| `GLS_fnc_headlampAim` | client, every frame | points every light |
| `GLS_fnc_headlampReset` | client | drops every light (settings changed) |
| `GLS_fnc_headlampAI` | server | enemy AI notice lit lights |
| `GLS_fnc_headlampAIUse` | server | AI wearers switch on after dark |
| `GLS_fnc_headlampDefColor` | any | `[unit]` -> the color an AI uses by default |
| `GLS_fnc_headlampModule` | Zeus player | Zeus module: runs where the module is local (the Zeus player), opens the dialog |
| `GLS_fnc_headlampZeusDialog` | Zeus player | the Lights - Issue to Squad dialog |
| `GLS_fnc_headlampEquip` | AI's machine | issue / strip / color |

Build: `gls_model_kit/src/gls_headlamp_src/build.py` (models, textures, sound, generated config).
