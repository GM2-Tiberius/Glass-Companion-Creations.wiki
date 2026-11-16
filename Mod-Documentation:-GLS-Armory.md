# gls_armory - Arms room and structures

Arms room props with persistent storage, modular walls and floors on a 1 m lattice, targets, a breaching charge, and a shoothouse generator that builds a random interior at the press of a button.

- 478 classes (the largest addon here - most of it is the modular wall and floor set), 90 functions, 2 CBA settings, 2 modules
- Needs CBA and ACE (`ace_common`, `ace_interact_menu`, `ace_interaction`, `ace_explosives`)

## Arms room

**Glass Assets > Arms Room**: Weapon Rack (Floor), Weapon Rack (Wall, 5), Cage Locker, Gear Locker, Team Locker (Persistent), Clearing Barrel.

- The wall rack **shows the long guns actually in its inventory**. Each client draws them as local simple objects from one JIP event per rack.
- Lockers with doors open while someone is in the inventory.
- The clearing barrel accepts ACE "Clear Weapon" and unloads the weapon in hand.

### Persistent storage

Any rack or locker given a **Persistent Storage ID** in Eden saves its contents to the server profile and loads them in later missions. The Team Locker ships with the ID `team` already set.

Admins can export and import the whole storage string from the ACE menu, which is the way to move a loadout set between servers or back it up.

`gls_arm_persist` (global) turns persistence off server-wide; `gls_arm_drawDist` (per-client) controls how far away rack contents are drawn, default 75 m.

> On a dedicated server the profile written to is the one named by `-name=` on the server command line. Empty racks between missions almost always means that profile moved.

## Walls, floors and catwalks

**Glass Assets > Walls & Floors: Plywood / Plywood, Cinder Block / Cage.**

Modular pieces on a 1 m lattice: walls 1/2/4/8 m, corners, doorways, hinged doors left and right, double doors, pocket doors, windows, corner posts, floors from 1x1 to 4x4 plus 1x4 and 2x4, stairs, guardrails, and 2 m wooden or metal catwalks (railed, bare, corner, one-side, separate railings, support posts). Cinder block versions of every wall **stop bullets**; plywood does not.

The cage set adds arms room cage walls, cage doors and an issue window with a sliding mesh shutter.

With the **Eden translation grid on**, dragging a piece snaps it to the nearest piece - heading, lattice and height together. That is the fast way to build: place one piece, then drag copies into place.

Doors can be set **Locked** or **Open at Start** in Eden.

## Targets

**Glass Assets > Targets.** IPSC/USPSA cardboard and E-type silhouettes, no-shoots (hands, civilian, hostage), on a standard stand or wall mounted, showing the engine's own bullet impact marks.

Steel plates (IPSC, square, head, 8 in and 12 in gongs) stop rounds, spark, ring once per hit, and give a ricochet whine on glancing hits.

## Breaching charge

`gls_breach_charge` - **Glass Assets > Breaching**, and Arsenal > Explosives. A real ACE explosive: place it on any door and fire it with a clacker, transmitter or timer. The server unlocks that door - in any building, vanilla or mod - and throws it open.

## Shoothouse generator

**Glass Modules > Shoothouse - Generator.** At mission start it builds the shell; the interior is generated on demand from the **Shoothouse Controls** dialog at the sign by the entrance.

Shell options: plywood, cinder block core or cinder block outer walls; optional plywood, concrete or metal foundation; corner doors; signs; wooden or metal catwalks with stairs outside both doors. Or 2 to 5 stories with plywood, concrete or metal floors and roof, a top floor exit and a stair tower.

Interior generation gives a random, **fully connected** layout: plywood, cinder block core, cinder block and cage rooms, windows, plywood or metal stairs, doors, locks, stand and wall targets, enemies and clutter. An arsenal locker and clearing barrel are placed by the entrance.

The **Building - Generator** module (`gls_module_building`) uses the same machinery for ordinary buildings rather than a shoothouse.

Regenerating is the normal workflow: run a group through, clear it, generate a new layout, run it again.

## Dedicated server notes

Generation happens on the server and the result is sent out; rack contents are drawn locally by each client from JIP events, so the dedicated server never draws them. Door unlocking from the breaching charge is a server action. Dialog `idd` block is 737xx.

## Key classnames

| Class | What |
|---|---|
| `gls_locker_team` | Team Locker (Persistent), storage ID `team` |
| `gls_locker_gear`, `gls_locker_cage` | Gear and Cage lockers |
| `gls_clearing_barrel` | Clearing Barrel |
| `gls_breach_charge` | Breaching Charge (Stick), magazine |
| `item_gls_breach_charge` | the placeable ground item |
| `gls_module_shoothouse` | Shoothouse - Generator |
| `gls_module_building` | Building - Generator |
| `gls_cmu_wall_*` | cinder block walls (bullet stopping) |
| `gls_cage_wall_*`, `gls_cage_window_2m` | arms room cage |
| `gls_conc_floor_*`, `gls_metal_floor_*` | floors |
| `gls_metal_catwalk_*` | catwalks |

The full set, including all 218 editor-visible objects, is in [CLASSNAMES.md](../CLASSNAMES.md#gls_armory).

## Reference

[Classnames](../CLASSNAMES.md#gls_armory) - [Functions](../FUNCTIONS.md#gls_armory) - [Settings](../SETTINGS.md#gls_armory) - [Modules](../MODULES.md#gls_armory) - [Eden attributes](../EDEN_ATTRIBUTES.md#gls_armory) - [ACE menus](../ACE_MENUS.md#gls_armory)
