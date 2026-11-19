# gls_medical - Medical and pharmacology

Period medical gear for ACE medical, field pharmacology with real onset and crash, and vices - the things a man keeps in his mouth.

- 116 classes, 38 functions, 32 CBA settings, 1 module
- Needs CBA (including `cba_keybinding`) and ACE (`ace_medical`, `ace_medical_treatment`, `ace_medical_status`, `ace_interaction`, `ace_interact_menu`, `ace_captives`, `ace_arsenal`)
- With **ACE No Medical** (no `ace_medical`) Arma skips this addon quietly (`skipWhenMissingDependencies`): no error, and none of it loads. Missions that place its classes will report them missing.

## Period medical items

Pre-GWOT remodels of the ACE items: first aid dressing, roller gauze, elastic bandage, large pressure dressing, tourniquet, wire ladder splint, morphine syrette, epinephrine ampule, APC with codeine, Ringer's solution, plasma and whole blood in 1000/500/250 ml bottles, and restraint cord.

Each one is added to the matching ACE treatment action's `items[]`, so it behaves **exactly** like the ACE item it replaces, on both basic and advanced medical. Nothing to configure and no parallel treatment system to learn.

## Medical Era

`GLS_med_era` switches between **Post-GWOT (ACE items)** and **Pre-GWOT**. On Pre-GWOT, units get the period items instead of the ACE ones at spawn - in Eden, from Zeus, and at mission start. AI always; players only if `GLS_med_eraPlayers` is on, which is off by default so player loadouts are not rewritten behind the mission maker's back.

Both sets stay in the arsenal either way.

Pre-GWOT medical supply crates with ACE crate counts and period contents: `gls_medicalsupplycrate` (basic) and `gls_medicalsupplycrate_advanced`.

## Drugs

In the ACE medical menu, on the head: **Green Hornets** (dextroamphetamine), Benzedrine, Pervitin, Modafinil, Captagon, and **Reds** (secobarbital).

Stimulants run a real curve: onset, then stamina held full through the peak, hallucinations late in the peak, then a crash. The hallucinations are the interesting part - figures at the edge of vision, sounds, muzzle flashes at night, and false Stop and Listen contacts when `gls_recondo` is loaded.

Extra doses stack: hallucinations come earlier and harder. Overdose - three doses by default - spikes the heart rate and can put the patient into cardiac arrest, though that is off by default (`GLS_med_odArrest`).

Reds work the other way: they steady the hands, slow stamina recovery, and end a stimulant's hallucinations.

All timings are in **real seconds**, scaled by `GLS_med_duration`, so heavy time acceleration does not distort them. `GLS_med_debug` runs the effects fast for testing.

| Class | What |
|---|---|
| `gls_med_greenhornet` | Green Hornets |
| `gls_med_benzedrine`, `gls_med_pervitin`, `gls_med_modafinil`, `gls_med_captagon` | other stimulants |
| `gls_med_reds` | Reds (secobarbital) |

The `item_gls_med_*` twins are the placeable ground objects.

## Vices

Cigarettes from any listed pack, cigarillos, a Cuban cigar, suckers, toothpicks and dip - worn in the face slot or the NVG slot. Lighters and matches, light and draw gestures, smoke, an ember that shows at night, and burning down in steps.

**ACE self-interaction > Equipment > Vices**, and **Light Their Smoke** on another unit.

Packs from `gls_props`, Immersion Cigs, and anything else added through `GLS_vice_packsExtra` all work. Lighters likewise through `GLS_vice_firesExtra`.

**Glass Modules > Vices - AI Smokers** (`gls_moduleviceai`): idle AI light up and stay put while they smoke. `GLS_vice_aiAll` turns it on globally without needing the module.

Lit tobacco is smellable by `gls_recondo`'s Stop and Listen - it sets the public unit variable `gls_vice_lit`, which is also the hook for any mission script that wants to know who is smoking.

| Class | What |
|---|---|
| `gls_cig_0` / `gls_cig_0_nv` | cigarette, face slot / NVG slot |
| `gls_cigar_cuban`, `gls_cigarillos` | cigar and cigarillos (magazines) |
| `gls_dip`, `gls_sucker`, `gls_toothpicks` | the rest |
| `gls_matches` | matches |

## Dedicated server notes

Drug effects are applied on the patient's machine: the ACE treatment callback runs on the medic's machine, sends a CBA target event to the patient, whose machine applies the effect, writes the ACE log and reports back. Vitals go through `ace_medical_status_fnc_addMedicationAdjustment`. Hallucination figures and smoke are drawn locally, capped at `GLS_vice_fxMax` smoke effects at once.

## Reference

[Classnames](../CLASSNAMES.md#gls_medical) - [Functions](../FUNCTIONS.md#gls_medical) - [Settings](../SETTINGS.md#gls_medical) - [Modules](../MODULES.md#gls_medical) - [ACE menus](../ACE_MENUS.md#gls_medical)
