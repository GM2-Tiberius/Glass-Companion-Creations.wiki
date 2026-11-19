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

Two tools for measuring a route along a road, trail or stream. With the map open: **ACE Self > Map Measuring**. You measure on the map itself; each tool also shows as a fixed-size gadget on the screen, the way ACE shows its map compass. One tool is in hand at a time (the other stays on screen). Readings are never exact: that is the point of the exercise.

- **Paper Strip** (field expedient, anyone with a map): **Paper Strip: Measure**, then click the start of the route and each bend after it. A faint line runs from your last tick to the mouse and the gadget already shows what the next leg adds, so you see the click before you make it. The strip along the bottom of the screen gets a pencil tick per bend and shows the length. Backspace takes a tick back, Enter (or **Done**) stops, Delete wipes. Each leg can be off by up to 3% by default; the errors partly cancel over many legs. Reads to 25 m.
- **Curvimeter** (`gls_curvimeter`, the Glass Werks Map Measure: chrome bezel, black dial; Signals and Navigation folder, five in the Land Navigation Kit): **Curvimeter: Use**, then hold the left mouse button and trace the route; let go and press again to carry on. The dial at the right edge of the screen turns as you trace (one turn = 5 km) with the reading under it. One error per measurement, about 1% by default. Reads to 10 m. **Reset to Zero** (or Delete) starts over. Drag the dial to move it out of the way (the spot is kept in your profile); **Curvimeter Dial Position** in the settings picks a corner and puts it back.
- **Digital Curvimeter** (`gls_curvimeter_digital`, the Glass Werks Digital Map Measure): **Digital Curvimeter: Use**. Measures the same way; the gadget is a black body with red LED digits. Click **MODE** on it to switch between meters and kilometers (remembered in your profile) and **RESET** to zero it. Not in the Land Navigation Kit (it is the period kit); get it from the arsenal.

Shift and Ctrl clicks stay the map's own (waypoints, vanilla line drawing). Everything is local: nobody else sees your tools or lines. Settings: **GLS Land Nav > Map Measuring**.

## Sighting clinometer

The Glass Werks sighting clinometer (`gls_clinometer`, Signals and Navigation folder, two in the Land Navigation Kit) measures how steep something is: a slope you are about to climb, the angle to a ridge line, the top of a tree or a cliff for its height, or a mortar's elevation.

**ACE Self > Equipment > Clinometer: Sight** (or its keybind, unbound by default under GLS Land Nav). An eyepiece comes up left of the screen center with the scale card behind its window; a red hairline runs from the window to a small mark in the middle of the screen. Put the mark on the target and read the card where the hairline crosses it, both eyes open as with the real thing.

- Left scale: **degrees**, for everyone.
- Right scale: **percent grade** (civilian, the default) or **mils**, 6400 to the circle (military). **Percent / Mils** in the menu, the MODE keybind or the **Clinometer Right Scale** setting switches it.
- **Show Numbers** (a mission setting) adds an exact readout under the eyepiece.
- Height of a thing at a known distance: distance x tan(angle). At 100 m, 20 percent is 20 m.

It goes away when the map opens or the clinometer leaves your inventory. Settings: **GLS Land Nav > Clinometer**.

## Tally counter

The Glass Werks tally counter (`gls_tally_counter`, Signals and Navigation folder, five in the Land Navigation Kit) is a 4-digit mechanical clicker: black body, chrome finger ring and thumb lever, four number wheels and a knurled reset knob. It goes with the pace count.

- **Clicks with the pace count**: while the Pace Count runs (ACE Self > Pace Count > Start Counting), a carried counter clicks once for every 100 m counted, pace error included, alongside the beads. You hear the click; the counter comes up on screen if **Show on Auto-Click** is on.
- **ACE Self > Pace Count > Tally Counter**: **Click** (+1, for counting anything else: legs, bounds, men through a gap), **Look** (bring it up or put it away), **Reset (Knob)** (all wheels spin home to 0000).
- Keybinds (unbound by default, GLS Land Nav): **Tally Counter: Click**, **Tally Counter: Look**.
- It counts to 9999 and rolls over to 0000. The count is your own and stays when the pace count is reset, the same as the real thing: turn the knob yourself.

Settings: **GLS Land Nav > Tally Counter** (on/off and auto-click for the mission; pop-up, time on screen and position for each player).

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
| `gls_curvimeter_digital`, `item_gls_curvimeter_digital` | Digital curvimeter and its ground item |
| `gls_clinometer`, `item_gls_clinometer` | Sighting clinometer and its ground item |
| `gls_tally_counter`, `item_gls_tally_counter` | Tally counter and its ground item |

## Reference

[Classnames](../CLASSNAMES.md#gls_landnav) - [Functions](../FUNCTIONS.md#gls_landnav) - [Settings](../SETTINGS.md#gls_landnav) - [Modules](../MODULES.md#gls_landnav) - [Eden attributes](../EDEN_ATTRIBUTES.md#gls_landnav) - [ACE menus](../ACE_MENUS.md#gls_landnav)
