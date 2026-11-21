# gls_props - Props and campaign devices

Campaign items for Project Samurai, furniture, contraband, and three scripted devices that do more than sit there.

- 470 classes, 82 functions, 27 CBA settings, 2 modules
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

### Books in gls_props

Carried items (Personal Effects folder), each also a ground item (`item_gls_book_*`, **Glass Assets > Documents & Books**) and a choice in the **Document** dropdown of the placeable document props (`gls_doc_prop_sheet`, `_notebook`, `_folder`). Every one remembers your page and takes pencil notes; **T** opens the contents.

| Classname | Book | Weight |
|---|---|---|
| `gls_book_rtlh` | Recon Team Leader's Handbook (One-Zero course, Long Thanh, 1969) | 4 |
| `gls_book_bible` | Religious Book, Bible: King James Version, all 66 books, words of Christ in red | 20 |
| `gls_book_testament` | Religious Book, New Testament: the pocket New Testament and Psalms (KJV) issued in basic training, complete in one book, words of Christ in red | 3 |
| `gls_book_quran` | Religious Book, Quran: *The Clear Quran* (Talal Itani), all 114 surahs | 15 |
| `gls_book_tanakh` | Religious Book, Tanakh: the 1917 Jewish Publication Society translation | 18 |
| `gls_book_constitution` | The United States Constitution and Selected Writings of the Framers and Founders: the Constitution and every amendment, the Declaration, Common Sense, 25 Federalist papers and the first Presidents in their own words | 16 |

The book texts live in `books/` inside the addon (`gls_book_<name>.txt`).

## Religious symbols

Weightless silver necklaces in the Personal Effects folder, named "Religious Symbol, ..." (the rosary "Religious Item, Rosary") so they sort together in the arsenal. No game effect: carried for what they mean. Each has a ground item (`item_gls_relsym_*`, **Glass Assets > Special Equipment**).

| Classname | Symbol |
|---|---|
| `gls_relsym_cross` | Cross |
| `gls_relsym_crescent` | Crescent and Star |
| `gls_relsym_om` | Om |
| `gls_relsym_dharma` | Dharma Wheel |
| `gls_relsym_yinyang` | Yin and Yang |
| `gls_relsym_khanda` | Khanda |
| `gls_relsym_david` | Star of David |
| `gls_relsym_hammer` | Hammer and Sickle |
| `gls_relsym_dollar` | Dollar Sign |
| `gls_relsym_glass` | Glass (the skull in the pith helmet) |
| `gls_relsym_rosary` | Rosary (wooden beads, silver crucifix) |

## Contraband

Single cash notes (`gls_cash_note_*`: US $1, MPC $1, EUR 5, CHF 10, RUB 100, CNY 10, COP 5,000; weightless, each about a pack of cigarettes in trade; models and textures from `gls_props_src/build_notes.py`), each also placeable on the ground (`item_gls_cash_note_*`).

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

## Arsenal folders

GLS folders on the ACE Arsenal right panel (`gls_arsenalTab`; magazines carry `ACE_asItem = 1` so ACE lists them as items). Never also `ACE_isFieldRationItem`: one sort per item.

| Folder | Items |
|---|---|
| Intel and Contraband (`gls_intel`) | every intel item (`gls_intel_*`), documents (`gls_doc_*`), drugs (`gls_drug_*`), cash stacks and bricks (`gls_cash_stack_*`, `gls_cash_brick_*`), valuables (`gls_val_*`), forged documents (`gls_bm_documents`) |
| Personal Effects (`gls_personal`) | every lighter (`gls_lighter_*`), Glass cigarettes (`gls_cigs_glass_20`, `gls_cigs_glass_5`), the "Love, Dad" photo (`gls_photo_dad`), every book (`gls_book_*`, including the fish guide from `gls_fishing` and the wild edibles guide from `gls_sustain`), every religious symbol and the rosary (`gls_relsym_*`), the Sedang bracelet (`gls_bracelet`) |
| Provisions and Barter (`gls_barter`) | cigarette brands (`gls_cigs_<brand>_20`, `_5`), the carton (`gls_bm_cigs`), black-market liquor (`gls_bm_gin`, `gls_bm_whisky`, `gls_bm_rum`, `gls_bm_vodka`), single cash notes (`gls_cash_note_<usd|mpc|eur|chf|rub|cny|cop>`) |
| Fieldcraft (`gls_fieldcraft`) | sensors and the receiver (`gls_sensor_turd`, `gls_sensor_minisid`, `gls_sensor_relay`, `gls_sensor_receiver`) |

`gls_props_src/build_items.py` writes these tags for the lighters and packs; the bracelet, books, religious symbols, sensors, intel, documents and contraband are tagged in the hand-written configs.
