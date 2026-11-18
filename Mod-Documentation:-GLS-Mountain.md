# gls_mountain - Mountaineering

Ropes that work like ropes: rappel, climb and fast rope on a dedicated server, from training towers, from any building
edge, from eyebolts you place, and from any slow, low helicopter. A rope stays where it was rigged for the next man,
and comes back as a coil when someone recovers it.

- 228 registered classes (179 rope lengths, 39 cargo net lengths), 37 functions, 23 CBA settings, 0 modules
- Needs CBA and ACE (`ace_common`, `ace_interact_menu`, `ace_interaction`, `ace_arsenal`). No other GLS addon.
- Optional link: `gls_support` fast rope (transport insertions) calls `GLS_fnc_mountainRideHeli` when gls_mountain is loaded.

## What players get

| Item | Arsenal | What it does |
|---|---|---|
| Swiss Seat (`gls_swissseat`) | Tools | The harness. Needed to rappel when the mission requires it (setting). Never used up. Not needed to climb. |
| Rappelling Rope (`gls_rope`) | Tools | Rig at an anchor, eyebolt, roof edge or over a parapet. Stays for anyone to rappel, climb or grab from a window. Recovering gives the coil back. |
| Cargo Net (`gls_cargonet`) | Tools | Hang at an anchor or rail. Two men climb it at once, up to 20 m. Recovering gives the roll back. |

Every item has a Description and Effect line in the ACE Arsenal stats panel.

## On the rope

- **Move Back** goes down (brake hand open), **Move Forward** climbs. **Step Left / Step Right** (CBA keybinds, default
  A / D) walk along a wall (Side Reach).
- **Push Off** (CBA keybind, default Space): one bound out from the wall.
- **Weapon Ready** (ACE Equipment > Rope, or the Tactical Mode keybind, default Ctrl+Space): body sideways, feet on the wall, weapon up, free aim
  and fire, slower on the rope. Animations from Advanced Urban Rappelling (MIT, credited below).
- **Step In** (amber, top of the scroll menu, Action key): shows at a window (glass in or shot out), door or other floor
  in front of you, beside you or where you are looking; puts you on the floor inside, facing in.
- **Get Off Rope** at the top, or just reach the bottom.

ACE self-interaction: **Equipment > Rope** - Fast Rope, Rig Rope, Hang Cargo Net, Rig Rope Here, Hang Cargo Net Here,
Rappel, Grab Rope, Reach for Rope (from a window or balcony part way down: onto the rope at your own height), Recover Rope, Recover Cargo Net, Weapon Ready, Weapon Stowed, Get Off Rope. The same rope actions
also sit on each eyebolt (object interaction).

## For mission makers

Eden: **Glass Assets > Mountaineering**.

| Object | What it is |
|---|---|
| Rope Anchor (Eyebolt Plate) `gls_mountain_anchor` | Put it on any roof edge; Rigged at Start: Nothing / Rope / Cargo Net. |
| Cargo Net Spar `gls_mountain_netbar` | Spar for a hung cargo net (Rigged at Start, Metal Construction). |
| Rappel Wall, Long (20 ft) `gls_mountain_wall20` | 12 m timber wall, six lanes, stairs and roof. |
| Rappel Tower (40 ft) `gls_mountain_tower40` | 4 wall lanes, 2 free lanes, two-lane cargo net bay, vertical ladders, stairs with rails, roof. |
| Ground items `item_gls_swissseat`, `item_gls_rope`, `item_gls_cargonet` | The carried items, placeable. |

Structure attributes: **Metal Construction** (steel frame, the rappel face stays wood), **Slogan** (three lines,
VICTORY / STARTS / HERE by default, font, color, background, not editable in game) and **Image** (a unit logo path,
center / upper-left / lower-right). Ropes on structures are rigged at start. `gls_mountain_tieoff` (Rope Tie-Off) is a hidden scope-1 anchor the edge rigging creates; it is not placed by hand.

Settings: Addon Options > **GLS Mountaineering** > Rappelling, Tactical Mode, Helicopters, Ropes (see SETTINGS.md).

Helicopters: anyone but the pilot and copilot can fast rope from any helicopter moving slower than the speed limit
and lower than the rope length. Ropes come off when nobody has used them for a while or the helicopter leaves.

## Credits

Tactical rappel animations by Mcruppert (Ruppertle), from Advanced Urban Rappelling by Seth Duda, MIT license. The
license ships in `gls_mountain\anims\LICENSE_AUR.txt`.

## Steam Workshop description (paste-ready)

```
GLS Mountaineering

Rappel, climb and fast rope on a dedicated server, the way the tower cadre taught it.

- Rappel towers: a 40 ft tower (4 wall lanes, 2 free lanes, a two-lane cargo net bay, ladders) and a 20 ft rappel wall, timber or metal frame, with an optional painted slogan and unit logo.
- Rope anchors: place eyebolt plates on any roof, or let players rig a rope at any building edge, parapets and railings included.
- Ropes stay where they are rigged for the next man, and come back as a coil when recovered.
- Fast rope from any slow, low helicopter. Pilots and copilots stay put.
- Tactical mode: weapon up, feet on the wall, fire on the way down, step in through a window.
- Swiss seat, rappelling rope and cargo net in the ACE Arsenal, each with a real description.
- Everything a mission maker might want different is a CBA setting.

Requires CBA_A3 and ACE3.

Tactical rappel animations by Mcruppert, from Advanced Urban Rappelling by Seth Duda (MIT license).
```
