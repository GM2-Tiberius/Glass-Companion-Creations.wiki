# gls_landnav - Land navigation

Ranger pace beads that actually count, and a land navigation course that generates itself, grades the student and hands back a score.

- 148 classes (the 36 bead variants in both carried and placeable form account for most of them), 50 functions, 7 CBA settings, 1 module
- Needs CBA, ACE (`ace_common`, `ace_interact_menu`) and **`gls_signals`** - the land nav kit and the course issue whistles, which live in signals

## Pace beads

36 cord and bead color combinations. Manual pace count with an on-screen strand: **ACE self-interaction > Pace Count**, with Check Beads, Check Distance, Start, Stop, Continue and Reset.

Without beads in your inventory you get the pace rock cue instead (`gls_pacerock`).

**Pace count error** is the part worth knowing about. With `GLS_beads_driftEnabled` on - the default - each player's count drifts from true map distance by a personal pace bias of up to `GLS_beads_driftMax` (5% by default), plus stance and slope, measured in 3D. Turn it off and the count is the exact 2D map distance, which is the arcade version.

Classnames follow the pattern `gls_beads_<cord>_<bead>`: cords are od, grey, brown, black, green, coyote; beads are black, steel, glow, red, white, yellow. The `item_gls_beads_*` twins are the placeable ground objects.

## Land navigation course

A generated course with up to 3 lanes, self-correcting point markers, notebooks and grading.

### Running one

1. Place the **Land Navigation Kit** (`gls_lnkit`) where the course should be run from, or place **Glass Modules > Land Nav Station** (`gls_modulelnstation`) - or drop the module from Zeus.
2. Open the station: set the number of lanes, points per lane, pass mark, time limit and difficulty.
3. Start the course. Each student gets a lane, a notebook listing his points, a map and compass, and his GPS aids stripped.
4. Students find the point markers (`gls_lnpoint`) and record what they find.
5. Turn in at the station. The course grades the lane and reports the result.

A student's record is keyed by **player UID**, so a reconnect keeps his lane and his found points - which matters on a dedicated server over a long session.

By default only an instructor can run the course; `GLS_ln_anyoneSetup` opens it to anyone.

### Pace count course

A separate mode using stakes (`gls_pacestake`): a measured course for calibrating a pace count rather than navigating between points.

## Measuring on the map

Two tools for measuring a route along a road, trail or stream, used like ACE's Map Tools: with the map open, **ACE Self > Map Measuring**. They lie on the map at their real size for the mission's map scale (1:50,000 by default, where the curvimeter is about 4 km long), and you push them around with the mouse. Readings are never exact: that is the point of the exercise.

- **Paper Strip** (field expedient, anyone with a map): **Lay It Out**, then click the start of the route. Every click is a tick: the strip swings on its last tick toward the mouse, the way you pivot a strip of paper at each bend, and the earlier ticks ride along on it. Backspace takes a tick back, Enter (or **Done Ticking**) stops. Drag the strip to move it, Alt + drag to turn it: lay it along a scale bar or the grid squares and count, or read the length written at the last tick if the mission shows it. Each leg can be off by up to 3% by default; the errors partly cancel over many legs. **New Measurement** wipes the ticks.
- **Curvimeter** (`gls_curvimeter`, Signals and Navigation folder, five in the Land Navigation Kit): **Take Out**, grab the wheel and roll it along the route: the needle runs (one turn = 50 km) and the reading shows beside the dial. Grab the dial or nose to move it without rolling, Alt + drag to turn it. Lift and set it down again to carry on. One error per measurement, about 1% by default. **Reset to Zero** starts over.

Delete wipes both. Shift and Ctrl clicks stay the map's own (waypoints, vanilla line drawing). Everything is local: nobody else sees your tools or lines. Settings: **GLS Land Nav > Map Measuring**.

## Signs

Custom-text sign board and plaque under **Glass Assets > Base Signs**: `gls_sign_board` and `gls_sign_plaque`. Type the text in the Eden attributes or edit it in game.

> These two models read from +Z rather than the -Z convention the rest of the GLS models use. That is deliberate and left alone - they are the oldest models in the set.

## Dedicated server notes

The station and grading run on the server; student records live there, keyed by UID. Course start and turn-in go through CBA target events, so the client is told what to strip and issue rather than deciding for itself. Point marker and stake text is set by the server with the Global commands one frame after the object exists.

Dialog `idd` block is 731xx-732xx.

## Key classnames

| Class | What |
|---|---|
| `gls_lnkit` | Land Navigation Kit - the station object |
| `gls_modulelnstation` | Land Nav Station module |
| `gls_lnpoint` | Land Nav Point Marker |
| `gls_pacestake` | Pace Course Stake |
| `gls_pacerock` | Pace Rock |
| `gls_sign_board`, `gls_sign_plaque` | custom-text signs |
| `gls_beads_<cord>_<bead>` | 36 pace bead variants |
| `gls_curvimeter`, `item_gls_curvimeter` | Curvimeter (map measurer) and its ground item |

## Reference

[Classnames](../CLASSNAMES.md#gls_landnav) - [Functions](../FUNCTIONS.md#gls_landnav) - [Settings](../SETTINGS.md#gls_landnav) - [Modules](../MODULES.md#gls_landnav) - [Eden attributes](../EDEN_ATTRIBUTES.md#gls_landnav) - [ACE menus](../ACE_MENUS.md#gls_landnav)
