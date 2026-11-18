# gls_props - Props and campaign devices

Campaign items for Project Samurai, furniture, contraband, and three scripted devices that do more than sit there.

- 424 classes, 82 functions, 27 CBA settings, 2 modules
- Needs CBA and ACE (`ace_common`, `ace_interact_menu`, `ace_interaction`, `ace_explosives`, `ace_captives`)

This is the catch-all addon for campaign content, so it is organized by subsystem rather than as one coherent feature.

## Campaign items

The Sedang bracelet, the bamboo porter litter (`gls_litter`), engraved lighters, cigarette packs, the "Love, Dad" photo, and **44 generic NVA / Soviet / Chinese intel loot items**.

Intel items live under **Glass Assets > Intel - Vietnam** (Common and Story). They can be placed by hand or scattered as loot:

```sqf
[_container] call GLS_fnc_intelAddLoot;
_item = call GLS_fnc_intelRandom;
```

## Sensor set

The dung sensor (MINISID-style), MINISID, relay sensor and receivers - plant them, and they report movement to whoever carries a receiver.

| Class | What |
|---|---|
| `gls_sensor_turd_obj` | Sensor (Dung, Planted) |
| `gls_sensor_minisid_obj` | Sensor (MINISID, Planted) |
| `gls_sensor_relay_obj` | Sensor (Relay, Planted) |

Carried items place the planted object; planted sensors can be recovered. There is a HUD readout for receiver holders, and a report function a mission can call directly (`GLS_fnc_sensorReport`).

## Furniture

Static tables, shelves, racks, bookshelves, a gunsmith bench and gun mats with flat snappable decks. Plastic and wood tables in several sizes, steel and wood shelving, pallet racks, bookshelf doors that fill a 2 m doorway.

Objects with decks let you place items on them that stay put, which is what makes them useful for dressing an arms room or a TOC rather than just filling space.

## Books

A readable book system: bound books with real pages, contents, pagination and page turning, placeable as props or carried as items. **ACE self-interaction** to read, plus a keybind.

If you are writing in-game reading material, this is the delivery mechanism - and the one place where the writing matters more than the config. Players who do not like reading will read something short and good.

Other addons ship books that open in this reader: the fish field guide in `gls_fishing` and the wild edibles guide in `gls_sustain`. Since November 2026 the reader also:

- draws `[[img:]]` pictures properly (centered, in their own colors, sized from the height in the markup; they used to come out as small black squares);
- puts the writing line under a `[[field:]]` label longer than 26 characters instead of over the end of it;
- has `[[box:Label|N]]`, a large multi-line box to write in.

How to write a book: [making-a-book.md](How-to-Write-a-Book-in-my-Framework).

## Contraband

Cigarette and liquor cases, cash briefcases, gold bar stacks, drug pallets, kilo suitcases, bale stacks and a cutting table, under **Glass Assets** contraband subcategories. Containers can show their real contents and swap between open and closed states.

## Nightingale firefight simulator

`gls_nightingale_place` - an ACE explosive that fakes a firefight: hidden shooters, grenade bangs, and a lure that pulls a chosen side toward the noise.

Tunable: 15 hidden shooters by default, a 500 m lure radius, a 300 s firefight, 20% chance that lured AI end up confused, and the weapon classes used for the shooting.

Helicopters can carry them: tick **Nightingale Equipped** on a helicopter in Eden, or set `GLS_ng_allHelis`. `GLS_ng_dropCount` is 0 by default, so drops are off until a mission maker asks for them.

## Blackjack POW trap

`item_gls_blackjack` - an ACE explosive that takes a prisoner instead of killing one. Claymores are set out along the trail; when it fires, anyone inside the kill radius (25 m) dies, anyone inside the capture radius (15 m) is knocked out for 90 s, and survivors within 500 m react. The knocked-out man can then be secured with **Secure POW**.

## Ambient air traffic

**Glass Modules > Ambience - Air Traffic (Entry)** and **(Exit)**: flights of helicopters or jets crossing the map on a schedule. Flight size 2-4, 120-600 s between flights, with configurable classes, altitudes and crossing times. On by default.

## Dedicated server notes

Sensors, the Nightingale, the Blackjack trap and air traffic all run server-side with clients told what to draw. Visible container contents follow the documented pattern: slot hidden selections with one shared UV layout, server sends one JIP CBA event per object, each client applies `setObjectTexture` locally. Open/close swaps carry the cargo over on the server and mark the twin `nofill`.

Props that players can rearrange have ACE drag, carry and cargo set, and anything that spawns local helpers around a prop hides them while the prop is attached (dragged or loaded as cargo) and rebuilds them when it is set down.

## Reference

[Classnames](Classnames#gls_props) - [Functions](Functions#gls_props) - [Settings](Settings#gls_props) - [Modules](Modules#gls_props) - [Eden attributes](3Den-Attributes#gls_props) - [ACE menus](Ace-Menus#gls_props)
