# gls_briefing - Briefing and TOC

Briefing boards, projection screens, display panels, prints, base signs, and a field TOC with a terrain-relief sand table.

- 262 classes, 60 functions, 9 CBA settings
- Needs **CBA only** - no ACE requirement, so it works in a modpack without ACE

## Boards, screens, panels, prints

| Class | What |
|---|---|
| `gls_brief_board_stand` / `_wall` | Briefing Board (4x8), on a stand or wall mounted |
| `gls_brief_board_stand_map` | the same, Live Map |
| `gls_brief_board_stand_light` | the same, Light Data |
| `gls_brief_screen_tripod` / `_map` | Projection Screen (tripod), plain or Live Map |
| `gls_brief_panel_1x1`, `gls_brief_panel_2x1` | Display Panel |
| `gls_brief_print` | Recon Print (10x8 in) |
| `gls_pointer_stick` | Briefing Pointer Stick (carried item) |

Content goes on through the **Eden attributes panel** - pick an image, type text, choose a layout - or in game through the **Edit** action on the object. `GLS_brief_editAnyone` decides whether anyone can edit or only an admin.

Board, screen and panel faces inherit from `UserTexture1m_F` with the face as texture index 0, so **third-party live-map scripts that support `UserTexture1m_F` also work on these**. That is deliberate - it means you are not locked into this addon's own map rendering.

## Base signs

Pole and wall signs in small, medium and large, with clock variants that show the mission time:

`gls_brief_sign_s_pole`, `_s_wall`, `_m_pole`, `_m_wall`, `_l_pole`, `_l_wall`, plus `_s_pole_clock` and `_m_pole_clock`.

## Field TOC

| Class | What |
|---|---|
| `gls_toc_sandtable` | Sand Table (Terrain Relief) |
| `gls_toc_sandtable_c` | coarse relief |
| `gls_toc_sandtable_l` | large, 4x4 |
| `gls_toc_crate` | Field TOC Crate - deploys and packs the TOC |
| `gls_toc_net_green`, `_green_open`, `_tan`, `_tan_open` | stable camo nets |

The sand table renders **actual terrain relief** for the area it is showing, with miniatures, chemlight markers, lighting and a clock. The TOC crate deploys the whole setup and packs it back up - 15 s by default, and `GLS_toc_deployAnyone` is on, so any player can do it.

Clock, temperature and wind readouts are configurable: `GLS_toc_timeFormat`, `GLS_toc_tempUnit` (Celsius/Fahrenheit), `GLS_toc_windUnit` (knots/km-h/m-s) and `GLS_toc_zone` (time zone letter, default `H`).

## Writing content players will actually read

The boards carry whatever you put on them, which means the limiting factor is the writing, not the tooling. Keep intel documents and briefing text worth the time it takes to read them - the sand table and a one-page print beat four screens of wall text.

## Dedicated server notes

This addon is a good worked example of the locality rules in [CONVENTIONS.md](../CONVENTIONS.md):

- Every Eden attribute calls `GLS_fnc_briefAttr`, which stores the value on the object and queues **one** redraw, debouncing many attribute calls into a single render.
- Attribute expressions run on the **server only**. One frame after postInit the server sends every object's Eden values to all clients, one JIP event per object - the same event runtime edits use.
- All texture changes are **local** (`setObjectTexture`, never the Global variant). The dedicated server skips drawing entirely.
- In-game edits go client -> server -> one JIP event per object to every machine. No `remoteExec`, so there is no `CfgRemoteExec` whitelist to maintain.

Dialog `idd` block is 733xx-734xx.

## Reference

[Classnames](../CLASSNAMES.md#gls_briefing) - [Functions](../FUNCTIONS.md#gls_briefing) - [Settings](../SETTINGS.md#gls_briefing) - [Eden attributes](../EDEN_ATTRIBUTES.md#gls_briefing)
