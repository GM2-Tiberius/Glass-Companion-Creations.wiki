# gls_sustain - Food, Water, Cooking, Foraging and Hunting

A survival layer that never punishes anybody for skipping lunch. Eating and drinking are **buffs only**: good food makes your stamina recover faster for a while, water adds a little on top, and the only penalty in the whole addon is poison (never lethal) and the morning after. Everything runs in real minutes, so heavy time acceleration and day skips don't eat a boost.

- 215 classes, 67 functions, 65 CBA settings, 1 module
- Needs CBA and ACE: `ace_common`, `ace_interact_menu`, `ace_interaction`, `ace_arsenal`
- Works with ACE Field Rations on or off. ACE MREs and other ACE rations count as ready-to-eat food.
- Pairs with `gls_fishing` (fish to clean and cook), `gls_props` (reads the Wild Food book) and `gls_medical` (its stimulants show on the meter). None is required.

## The food boost

| Food | Boost (defaults) |
|---|---|
| Raw ingredient | half the Hot Chow boost |
| Ready to eat (candy bar, chips, cookies, canned peaches, ACE rations) | Hot Chow |
| **Hot Chow**: one kind of food cooked | +20 % stamina recovery |
| **Square Meal**: two or more kinds cooked together | +40 % stamina recovery |
| Hydrated | +10 % on top of whatever you ate |

A boost lasts 45 real minutes. A better meal replaces a weaker one; the same meal refreshes the timer. With ACE Advanced Fatigue the boost is an ACE duty factor; without it, vanilla stamina recovery is sped up. **ACE Self > Equipment > Eat** lists what you carry.

Food kinds are meat, produce, grain, junk and ration. Fish meat and game meat are both meat: one kind. Meat with rice is a Square Meal.

## Cooking

**ACE > Cook** on any cooker or any vanilla campfire opens the cooking window, lit or not. Drag food onto the LEFT and RIGHT of the grill (or double-click it), light the fire with the button in the window if it isn't burning, and press **COOK**. One kind makes Hot Chow, two kinds a Square Meal. The food shows on the grill in 3D for everyone, and a meal waits on the grill until somebody takes it. If the fire goes out before the timer runs out, the food stays raw.

| Cooker | Class | Notes |
|---|---|---|
| Barrel Grill (55 gal) | `gls_sustain_grill` | drag, cargo |
| Charcoal Grill (Square, Lid) | `gls_sustain_grill_box` | lid opens and closes; drag, carry, cargo |
| Campfire (Spit and Grill) | `gls_sustain_campfire` | stone ring, spit and camp grill |
| Tabletop Propane Grill | `gls_sustain_burner` | sits on a table, cooks indoors: small blue flames, no smoke; lid; packs into the inventory |
| Park Grill (Pedestal) | `gls_sustain_parkgrill` | steel box on a post set in the ground; fixed in place |

Any cooker can start lit (Eden attribute **Lit at Start**). Flames, smoke and light are drawn locally on every client; **GLS Sustain > Cooking > Flame Size** scales them (0.5 by default). **Extra Fire Classes** lets other mods' fires be cooked on.

## Making camp

**Flint and Steel** (`gls_sustain_firesteel`, Fieldcraft folder): **ACE Self > Equipment > Build a Campfire**. A see-through campfire follows where you look, up to 3.5 m: left click places it, right click cancels, the mouse wheel turns it. It has to sit on bare ground, out of water, not under a roof and not too steep (the ACE mouse hint says which). Then 20 s of work and the server builds a real campfire, burning by default. Fires players build get **ACE > Scatter the Fire**, and only the newest 10 are kept.

**Build Without Flint** (off by default) lets anyone do it: a rock and the back of a knife.

**Tabletop Propane Grill (Packed)** (`gls_sustain_burner_kit`, Fieldcraft folder, about 10 lb): **ACE Self > Equipment > Set Up Portable Grill**, the same placement on any flat surface - a table, a floor, the ground. **ACE > Pack Up the Grill** puts it back in your kit when it is off and empty.

## Fish and game

**Clean Fish**: ACE Self on carried fish, or ACE on a fish lying on the ground. No knife needed. Small fish give 1 fish meat, medium 2, large 3, huge 5.

**Hunting**: walk up to a dead animal and open the ACE menu: **Skin and Butcher** (or **Pluck and Butcher** for birds). Kneel and work, then the carcass is gone and the meat and skin are in your kit.

| Animal | Game meat | Skin | Time |
|---|---|---|---|
| Rabbit | 1 | Pelt (Small) | 12 s |
| Chicken, other fowl | 1 | - | 10 s |
| Snake | 1 | Snakeskin | 10 s |
| Goat, sheep | 2 | Hide (Rolled) | 25 s |
| Deer, pig | 3 | Hide | 30 s |
| Tiger | 3 | Hide | 40 s |
| Water buffalo (SOG Prairie Fire) | 5 | 2 Hides | 45 s |

Animals are matched by name (their class or a parent class containing `rabbit`, `goat`, `buffalo` ...), so the tiger and deer in progress already work. Another mod can give its animal an exact entry with `gls_sustain_game[] = {meat, "skin class", skins, seconds, "name", "action"}` on the animal's class; a mission maker can add classes with **Extra Game Animals**. Skins (`gls_hunt_pelt`, `gls_hunt_hide`, `gls_hunt_snakeskin`) are trade goods.

Ambient animals (the rabbits and snakes the engine spawns around each player) exist only on that player's machine, so skinning one is done there. Animals placed in Eden or Zeus are decided by the server: one butcher only.

## Foraging

**ACE Self > Equipment > Forage**: a 12 s search through the brush. What turns up depends on the region, how thick the cover is (jungle beats a trail, a village is almost bare) and luck. Each search picks a 40 m patch clean for 30 real minutes.

14 wild edibles across tropical, temperate and dry country, plus wild banana and mango. Some are safe raw, some need cooking (bamboo shoots, cassava, acorns), and some are always poisonous (physic nut, pokeweed, jack-o'-lantern mushrooms, desert gourd). The inventory text never tells you which; the arsenal Effect line does, and so does the book.

**Glass Modules > Foraging Area** (`gls_module_forage`) sets the region, the abundance and the share of poisonous plants for the mission or for an area (smallest area wins). Region "Nothing" makes a no-forage zone.

## Poison

Eating something poisonous, something that needed cooking raw, or a meal with one bad thing in the pot makes you sick for 8 minutes: 60 % stamina recovery, no food boost, and a retch on one knee every minute or two that everyone can see. Never lethal.

## Water

| Container | Sips |
|---|---|
| Canteen (1 qt, Plastic) | 8 |
| Canteen (2 qt, Collapsible) | 15 |
| Flask (Soviet, 0.75 L) | 6 |
| Water Bottle (20 oz) | 5 |
| Water Bottle (1 L) | 8 |
| Hydration Bladder (3 L) | 24 |

A sip keeps you hydrated for 15 real minutes. Players sip on their own every 6 minutes or so, biggest container first, with a short line on screen (switchable). **ACE Self > Equipment > Drink** sips on demand.

Fill up at any ACE water source, the **Lister Bag (36 gal)**, the **Water Can (5 gal)** or a map well or pump: ACE > **Water > Fill Canteens / Drink / Check Water**. **Pour Water** is a little game for topping up a big container from a small one: tilt, watch the line, stop in time. Sources can run dry if the mission wants (**Sources Run Dry**).

## Beverages

| Drink | What it does |
|---|---|
| Dr. Glass PhD | caffeine buzz (stamina doesn't run down) 5 min, then a 2 min crash |
| POWER THIRST | buzz 10 min, crash 3 min |
| Glassweiser | booze: each drink makes every move a little faster and the eyes a little blurrier, then a hangover |
| Flask (Hard Liquor), 8 swigs | booze, stronger blur |
| Nordic Nice Aquavit, 6 swigs | booze |
| Bloody Mary | cures the booze, the blur and the hangover |

Five drinks in ten minutes cuts you off, with a word from the safety briefing. Every number is a CBA setting.

## The meter

A small meter (bottom left by default) with three bars: the food boost, hydration, and a third bar for the beverage state - blue while buzzed (minutes left) or drinking (drinks out of five), red while crashing or hung over. **GLS Medical stimulants** (Green Hornets, Benzedrine, Pervitin, Modafinil, Captagon) show on that same bar: "..." while it kicks in, blue through the high, red through the crash. GLS Medical still runs their effects; the meter only shows them. Position, size and when it shows are each player's own settings. Each bar follows its own system: the food bar needs **Food Boosts** or **Poison** on, the water bar **Water**, the third bar **Beverages** (or GLS Medical loaded, and then it only shows while a stimulant is working). A bar whose system is off is not drawn and the others close up; with all of them off there is no meter at all, whatever **Show Food Meter** says. The **Master Switch** at the top of GLS Sustain turns the whole addon, meter included, off.

## Sounds

Opening a can (pull tab and fizz), prying a crown cap, unscrewing a jar or a flask, twisting a cork, swallowing, chewing and crunching. Quiet, heard within 10 m. **GLS Sustain > Sounds** turns them off or sets the volume. The files are `sounds\gls_snd_*.ogg` if you want to replace them.

## Odds and ends

- **Cooler (Provisions)** and **Cooler (Empty)**: a small Glass Werks picnic cooler that holds the provisions by default, for quick Eden placement.
- **Wild Food: Eat This, Not That** (`gls_book_edibles`): an illustrated field guide with a plate for every wild edible, what is safe raw, what needs cooking and what will turn your stomach inside out, and a Field Notes page to write in. Read it with the GLS Props book reader.
- Arsenal folders: food, drinks, fish meat and skins under **Provisions and Barter**; Flint and Steel and the packed grill under **Fieldcraft**.

The full class list is in [CLASSNAMES_QUICKREF.md](Home), every setting in [SETTINGS.md](Settings), the module in [MODULES.md](Modules).
