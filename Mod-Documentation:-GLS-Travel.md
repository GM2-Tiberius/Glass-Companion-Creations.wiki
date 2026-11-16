# gls_travel - Travel

Moving teams across the map without walking every meter of it, and without breaking the fiction that they walked.

- 15 classes, 38 functions, 43 CBA settings, 1 module
- Needs CBA and ACE (`ace_common`, `ace_interact_menu`, `ace_interaction`)

## Fast Travel (On Foot)

The group leader picks a destination on the map. The whole group moves there on foot, the **world clock advances by the time the walk would actually have taken**, a short local cinematic shows the team moving, and the trip may be interrupted along the way.

Reached from the ACE root action, or called from a mission's own menu:

```sqf
[] call GLS_fnc_footSelect;
```

### Controlling where and when

| Setting | Default | What it does |
|---|---|---|
| `GLS_foot_night` | off | allow travel at night |
| `GLS_foot_minDist` | 50 m | minimum travel distance |
| `GLS_foot_enemyRange` | 150 m | refuse if enemies are this close |
| `GLS_foot_spread` | 0 (off) | maximum team spread allowed |
| `GLS_foot_include` | - | only inside these area markers |
| `GLS_foot_exclude` | - | never inside these area markers |
| `GLS_foot_cond` | - | mission condition, as text |

### Encounters

A 35% interruption chance by default, with each encounter type weighted separately: jungle noise (20), hostile sentry pair (15), lone civilian (12), civilians (12), civilian with dog (10), hostile fire team (10), herders (8), livestock (8), hostile squad (5).

Hostile side and the unit classes for every encounter type are settings, so this works on any terrain and faction set without touching config. Spawned civilians and animals are cleaned up after 600 s.

## Air Shuttle

**Glass Modules > Travel - Air Shuttle Station** (`gls_module_shuttle`). Sync stations to each other to form routes.

Each station gets a parked helicopter - shown in Eden as a preview of the class, so you can orient it properly. Players use **Fly to \<station\>** on the helicopter (ACE menu, scroll menu, or both, per `GLS_shuttle_action`), see a short local flight cinematic, and arrive beside the destination helicopter. Pad engines spin up under server control.

Vanilla helicopters by default. Flight time is 30 s of cinematic regardless of real distance, with a 7 s departure card, and the service name on the card is `GLS_shuttle_service` ("AIR SHUTTLE").

## Light Insertion

Tick **Light Insertion Board** on any Eden object and it offers **Set First Light Insertion** and **Set Last Light Insertion** - setting the clock to sunrise plus an offset, or sunset minus an offset, read from the terrain's own sun data rather than a hardcoded time.

`GLS_light_who` decides who can use it: anyone, group leaders, or admin.

This is the one to reach for when a group skips day/night for insertions - it sets the clock from the terrain rather than from a guess.

## Dedicated server notes

Clock advances and helicopter movement happen on the server; the cinematic, the range ring and the arrival are local to each client. The travel condition is checked on the server as well as in the UI. Shuttle leases are server-side, so two groups cannot take the same helicopter.

## Reference

[Classnames](../CLASSNAMES.md#gls_travel) - [Functions](../FUNCTIONS.md#gls_travel) - [Settings](../SETTINGS.md#gls_travel) - [Modules](../MODULES.md#gls_travel) - [Eden attributes](../EDEN_ATTRIBUTES.md#gls_travel) - [ACE menus](../ACE_MENUS.md#gls_travel)
