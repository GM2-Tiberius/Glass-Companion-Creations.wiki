# gls_fishing - Fishing

Cast, wait, strike. A simple fishing game for downtime between missions, or a way for a team cut off from resupply to eat: three rods, 92 fish from minnows to sharks (and a few things that should not exist), junk worth keeping as proof the river won, blast fishing with grenades or dynamite, and a field guide that tells you what you just pulled out of the water.

- 220 classes, 33 functions, 42 CBA settings, 1 module
- Needs CBA and ACE: `ace_common`, `ace_interaction`, `ace_interact_menu`, `ace_arsenal`, `ace_dragging`, `ace_cargo`
- Pairs with `gls_sustain` (clean the fish, cook them) and `gls_props` (read the field guide). Neither is required.

## How it plays

1. Carry a rod and face water. Press the **Fish** key (Configure Addons > GLS Fishing, default **Shift+F**) or **ACE Self > Equipment > Fish**.
2. The angler puts his weapon away, holds the rod out and casts. The float lands and a bar counts down (30 s by default).
3. Somewhere in that time (most bites come about 20 s in) the float jerks and splashes. **Press the Fish key again** (or left click) inside the hook window, 1.5 s by default.
4. What comes up is rolled by weight: a fish, junk, now and then a lost grenade, or nothing because it got away. Too early and you reel in an empty hook; too late and it is gone with your bait.

Optional: **Land the Fish** makes a hooked fish a CBA quick-time event (an arrow sequence against a timer). Off by default.

A catch too heavy for the angler's kit lands at his feet as a physics object. Every fish exists twice: as an inventory item and as an object you can carry, drag or load as ACE cargo, with **ACE > Take Fish** to pick it up.

Everything runs on the angler's machine. Other players see the rod, the line and the float through one CBA event per cast, bite and reel-in, drawn locally on each client.

## The rods

| Rod | Class | Cast range | Trade-off |
|---|---|---|---|
| Fishing Pole (Branch) | `gls_fish_rod_branch` | 6 m | no reel, no drag: 15 % extra escapes |
| Fishing Rod (Spincast Reel) | `gls_fish_rod_spin` | 18 m | none, the all-rounder |
| Fishing Rod (Fly Reel) | `gls_fish_rod_fly` | 24 m | light line: 12 % extra escapes, but fly fish (trout, salmon, char, bass, bonefish, tarpon and others) bite 4 times as often |

Every number on that table is a CBA setting (**GLS Fishing > Rods**), including the fly rod's list of favored fish. A player carrying more than one rod fishes with the best one: fly, then spincast, then branch.

**Holding pose.** While fishing the rod is held out in front in the right hand (a custom right-arm gesture; legs, body and head keep doing whatever the stance does). **GLS Fishing > Fishing > Holding Pose** switches back to the old pose with the rod at the hip.

**Make a Fishing Pole.** With **GLS Fishing > Make a Fishing Pole** on (off by default), or a Fish Population module set to On, a player with no rod gets **ACE Self > Equipment > Make a Fishing Pole**: 30 s kneeling work and a branch pole.

## The fish

92 species from 12 body shapes in up to four sizes, each with its own skin. They come from 11 regions (Southeast Asia, East Asia, South Asia, Middle East & North Africa, Sub-Saharan Africa, Europe, North America, Central America & Caribbean, South America, Australia & Oceania, Arctic & Subarctic), live in fresh water, salt water or both, and are common, uncommon or rare. A handful of oddballs (anglerfish, coelacanth, oarfish, blobfish, axolotl, a golden piranha) only bite when the mission allows them.

Size and rarity are weighted by CBA settings. Only the Perch (small) and the Channel Catfish (big) show in the arsenal, as a reminder the mod is there; every fish can be caught.

Fish are food (cleaned into fish meat with `gls_sustain`) and carry a trade value for later barter systems. They file under the **Provisions and Barter** arsenal folder.

## Fish Population module

**Glass Modules > Fishing - Fish Population** (`gls_module_fishpop`) decides which fish bite.

| Attribute | What |
|---|---|
| Region | where the fish come from; Anywhere mixes every region |
| Water | Both, Freshwater or Saltwater |
| Oddballs | adds the oddballs |
| Whole Mission | on: everywhere not covered by an area module; off: only inside the module's area |
| Make a Fishing Pole | Use CBA Setting / On / Off, for the whole mission |

Untick Whole Mission and size the area to set a river, a lake or a stretch of coast apart. The smallest area containing the float wins, then the last Whole Mission module, then the CBA defaults (**GLS Fishing > Fish Population**).

## Junk and grenades

Six junk items come up instead of fish: an old boot, a rusted tin can, a sandal, a tangle of somebody else's line, a waterlogged branch and a fistful of weeds. They are real items with arsenal descriptions; only the boot shows in the arsenal.

Now and then a hooked bite is a lost grenade: live, usable, picked from **Grenade Items** (vanilla grenades by default, SOG Prairie Fire grenades when it is loaded; classes that are not loaded are skipped).

## Blast fishing

Any grenade or explosive with real blast (indirect damage 4 or more: grenades, rounds, satchels, ACE charges) going off in water can throw 1 to 3 stunned fish up toward the nearest shore. They are the same physics objects as a big catch. At most 15 lie around at once; the oldest disappears when a new one lands. **GLS Fishing > Blast Fishing** sets the chance, the most per blast and the cap.

## Dynamite

`gls_dynamite` is a stick of 40 % straight dynamite, thrown like a grenade with the **same blast and fragments as an M67** (the ammo inherits the M67's, ACE fragmentation included). The fuse is lit on the throw: a small flickering light, sparks, a wisp of smoke and a fuse hiss, drawn on every client. It keeps burning under water, so blast fishing works with it. It lives in the ACE Arsenal **Grenades** tab, next to the CS grenade.

| Class | What |
|---|---|
| `gls_dynamite` | the magazine (thrown with the vanilla Throw weapon, muzzle `gls_muzzle_dynamite`) |
| `gls_ammo_dynamite` | the thrown ammo |
| `item_gls_dynamite` | ground item |

## The field guide

**Fish: A Field Guide for the Hungry and the Bored** (`gls_book_fish`) has a plate for every fish and every piece of junk, how to fish, what to do with a fish once you have one, and a logbook page to write your lies in. Read it with the GLS Props book reader (ACE > Read on the book, or from the inventory). It sits in Eden under **Glass Assets > Documents & Books**.

## Classes at a glance

| Class | What |
|---|---|
| `gls_fish_rod_branch`, `gls_fish_rod_spin`, `gls_fish_rod_fly` | rods (Fieldcraft arsenal folder) |
| `gls_fish_<key>` | a fish as an item, e.g. `gls_fish_perch`, `gls_fish_bullshark` |
| `gls_fishobj_<key>` | the same fish as a physics object |
| `gls_fish_junk_boot` ... `gls_fish_junk_weeds` | junk |
| `gls_dynamite` | dynamite |
| `gls_book_fish` | the field guide |
| `gls_module_fishpop` | Fish Population module |

The full list is in [CLASSNAMES_QUICKREF.md](Home), the settings in [SETTINGS.md](Settings).

## Engine notes

- The rod is a local simple object attached to the angler's right hand and aimed by script every frame. The line is drawn, not modeled, so it does not exist for physics or for other mods.
- The holding gesture is a custom RTM built on an estimated bind pose. The hand lands where it should; the fingers are left open, because the finger joints could not be measured reliably.
