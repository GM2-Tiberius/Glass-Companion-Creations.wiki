# CBA settings reference

Every setting the GLS addons register, as it appears in **Addon Options** (in game: Esc > Options >
Addon Options; in Eden: Settings > Addon Options). All of them are registered through CBA XEH preInit,
so they show up in the editor too.

`Scope` is CBA's `isGlobal` flag: **global** means the server/admin value is pushed to every client and
a client cannot override it; **client** means each player sets it for himself.

**402 settings across 10 addons.**

| Addon | Settings | Categories |
|---|---:|---|
| `gls_props` | 27 | Ambient Air Traffic, Blackjack POW Trap, Nightingale |
| `gls_signals` | 19 | AI Signalers, Audible Signals, Audible: Alarm Gong, Illumination |
| `gls_medical` | 32 | Drugs, Hallucinations, Medical Era, Vices, Vices: AI |
| `gls_recondo` | 83 | Hearing Loss, Stop and Listen, Stop and Listen: Friendly Echoes, Stop and Listen: Scent, Stop and Listen: Signatures, Wildlife: Jungle Goes Quiet, Wildlife: Snakes, Wildlife: Startled Birds |
| `gls_cbrn` | 71 | CS Gas, Radiation, Radiation Medical, SADM, SADM Effects |
| `gls_landnav` | 7 | Course, Pace Count |
| `gls_armory` | 2 | Display, Persistence |
| `gls_briefing` | 9 | Editing, Field TOC |
| `gls_support` | 109 | General, Helicopter, Rigs, Signals, Artillery, CAS, General, Logistics, Paradrop, Transport |
| `gls_travel` | 43 | Air Shuttle, Air Shuttle: Presentation, Fast Travel (On Foot), Fast Travel (On Foot): Encounters, Fast Travel (On Foot): Presentation, Fast Travel (On Foot): Time, Light Insertion |


---

## gls_props


### GLS Props > Ambient Air Traffic

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_air_enabled` | Ambient Air Traffic | CHECKBOX | `true` | global | Flights cross the map on Air Traffic routes (Entry module synced to Exit module). No routes placed: nothing flies. |
| `GLS_air_heliAlt` | Helicopter Altitude (m) | SLIDER | `[30, 1000, 100, 0]` | global | Height above ground helicopters cruise at. |
| `GLS_air_heliTime` | Helicopter Crossing Time (s) | SLIDER | `[30, 1800, 540, 0]` | global | Time to fly the route; sets their speed. |
| `GLS_air_helis` | Helicopter Classes | EDITBOX | `"B_Heli_Transport_01_F, B_Heli_Light_01_F"` | global | Comma-separated classes, one picked per flight. Missing classes are skipped. |
| `GLS_air_jetAlt` | Jet Altitude (m) | SLIDER | `[100, 2000, 300, 0]` | global | Height above ground jets cruise at (they enter twice as high). |
| `GLS_air_jetTime` | Jet Crossing Time (s) | SLIDER | `[30, 900, 120, 0]` | global | Time to fly the route; sets their speed. |
| `GLS_air_jets` | Jet Classes | EDITBOX | `"B_Plane_CAS_01_dynamicLoadout_F"` | global | Comma-separated classes, one picked per flight. Missing classes are skipped. |
| `GLS_air_maxSize` | Flight Size, Maximum | SLIDER | `[1, 6, 4, 0]` | global | See minimum. |
| `GLS_air_maxWait` | Time Between Flights, Maximum (s) | SLIDER | `[30, 3600, 600, 0]` | global | See minimum. |
| `GLS_air_minSize` | Flight Size, Minimum | SLIDER | `[1, 6, 2, 0]` | global | Aircraft per flight (minimum to maximum), flying abreast 100 m apart. |
| `GLS_air_minWait` | Time Between Flights, Minimum (s) | SLIDER | `[30, 3600, 120, 0]` | global | Random wait between flights (minimum to maximum). |

### GLS Props > Blackjack POW Trap

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_bj_alert` | Survivor Reaction Radius (m) | SLIDER | `[0, 2000, 500, 0]` | global | Surviving groups of the sides that were hit, this close, search the trap site at full speed. 0 = off. |
| `GLS_bj_capture` | Capture Radius (m) | SLIDER | `[3, 30, 15, 0]` | global | The nearest soldier within this distance of the charge is knocked out alive. Never a player, the firer's group or a player-led group; any side. |
| `GLS_bj_claymoreDist` | Claymore Distance (m) | SLIDER | `[3, 30, 15, 0]` | global | How far left and right of the charge the two claymores go, facing away along the trail. |
| `GLS_bj_kill` | Kill Radius (m) | SLIDER | `[5, 60, 25, 0]` | global | Every other soldier on foot within this distance is killed. Never a player, the firer's group or a player-led group; any side. |
| `GLS_bj_out` | Knocked Out (s) | SLIDER | `[15, 600, 90, 0]` | global | How long the POW stays down. Not secured by then, he gets up and fights. |

### GLS Props > Nightingale

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_ng_allHelis` | All Helicopters Equipped | CHECKBOX | `false` | global | Every helicopter can drop Nightingales, not only those ticked Nightingale Equipped in Eden. |
| `GLS_ng_confused` | Confused (%) | SLIDER | `[0, 100, 20, 0]` | global | Share of lured soldiers who fire bursts at their own side while it burns. |
| `GLS_ng_dropCooldown` | Drop Cooldown (s) | SLIDER | `[0, 600, 60, 0]` | global | Time between drops from one helicopter. |
| `GLS_ng_dropCount` | Drops per Helicopter | SLIDER | `[0, 20, 0, 0]` | global | Devices one helicopter carries. 0 = unlimited. |
| `GLS_ng_dropMinAlt` | Minimum Drop Height (m) | SLIDER | `[0, 100, 5, 0]` | global | The helicopter must be at least this high above the ground. |
| `GLS_ng_duration` | Firefight Length (s) | SLIDER | `[30, 900, 300, 0]` | global | How long a Nightingale burns. |
| `GLS_ng_grenades` | Grenade Bangs | CHECKBOX | `true` | global | Real hand grenades go off 8-53 m around the device now and then (they hurt anyone there). |
| `GLS_ng_radius` | Lure Radius (m) | SLIDER | `[50, 1500, 500, 0]` | global | Infantry of the lured side this close are sent to search the area at full speed. |
| `GLS_ng_shooters` | Hidden Shooters | SLIDER | `[0, 30, 15, 0]` | global | Invisible, invulnerable firers around the device that make the gunfire (real rounds aimed at the device). |
| `GLS_ng_side` | Lured Side | LIST | `[[0, 1, 2], ["OPFOR", "Independent", "BLUFOR"], 0]` | global | Whose soldiers believe it is a real firefight. |
| `GLS_ng_weapons` | Shooter Weapons | EDITBOX | `"arifle_MX_F, LMG_Mk200_F, arifle_Katiba_F, LMG_Zafir_F, ...` | global | Comma-separated weapon classnames the hidden shooters use (a mix sounds like two sides). Missing classes are skipped. |


---

## gls_signals


### GLS Signals > AI Signalers

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_aisig_allClear` | Signal: All Clear | CHECKBOX | `true` | global | Sounded when the group has been out of combat for 30 seconds after a fight (bugle Assembly). |
| `GLS_aisig_charge` | Signal: Charge | CHECKBOX | `true` | global | Sounded once per fight when known enemies are inside the charge distance and the group has at least as many men (bugle Charge). |
| `GLS_aisig_chargeDist` | Charge Distance (m) | SLIDER | `[30, 300, 120, 0]` | global | Known enemies must be this close for the charge call. |
| `GLS_aisig_contact` | Signal: First Contact | CHECKBOX | `true` | global | Sounded when the group goes into combat (bugle Alarm, whistle short blast, clapper rattle...). |
| `GLS_aisig_enabled` | AI Signalers | CHECKBOX | `true` | global | AI group leaders carry signal devices (chances per side below) and use them in combat. |
| `GLS_aisig_gongDist` | Alarm Gong Distance (m) | SLIDER | `[5, 100, 30, 0]` | global | How close the group leader must be to a gong. |
| `GLS_aisig_gongs` | AI Strike Alarm Gongs | CHECKBOX | `true` | global | On first contact, an AI group near an alarm gong sounds the alarm on it. |
| `GLS_aisig_rally` | Signal: Rally | CHECKBOX | `true` | global | Sounded once per fight when the group has lost the rally percentage of its men (bugle Assembly). |
| `GLS_aisig_rallyLoss` | Rally Loss (%) | SLIDER | `[10, 80, 30, 0]` | global | Share of the group lost (since the fight began) that triggers the rally call. |
| `GLS_aisig_retreat` | Signal: Withdraw | CHECKBOX | `true` | global | Sounded once per fight when the group leader starts fleeing (bugle Move Out). |

### GLS Signals > Audible Signals

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_audible_aiMode` | AI Reaction | LIST | `[[0, 1], ["Aware", "Investigate"], 1]` | global | What enemy AI do when they hear a signal. Aware: they learn the rough source and SAFE groups go AWARE. Investigate: also send men to check the area, then rejoin their group. |
| `GLS_audible_aiSearchers` | AI Investigators | SLIDER | `[1, 4, 2, 0]` | global | How many men an enemy group sends to check a signal (a lone soldier goes himself). |
| `GLS_audible_enabled` | Audible Signals | CHECKBOX | `true` | global | Master switch for every audible signal device, player and AI. |

### GLS Signals > Audible: Alarm Gong

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_gong_shotRing` | Gongs Ring When Shot | CHECKBOX | `true` | global | A bullet hitting the metal of an alarm gong rings it (sound only, no AI alert beyond the gunshot). |

### GLS Signals > Illumination

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_buzzsaw_speed` | Buzzsaw Spin Rate (rev/s) | SLIDER | `[1, 6, 4, 1]` | global | Revolutions per second of a swung chemlight. |
| `GLS_illum_buzzsaw` | Chemlight Buzzsaw | CHECKBOX | `true` | global | Allow swinging chemlights. A disabled color stops any buzzsaw already spinning. |
| `GLS_illum_dropChem` | Drop Chemlight | CHECKBOX | `true` | global | Allow dropping chemlights without carrying one. |
| `GLS_illum_enabled` | Illumination Systems | CHECKBOX | `true` | global | Master switch for the Illumination actions (pen flares, drop chemlight, chemlight buzzsaw). |
| `GLS_illum_penFlare` | Pen Flares | CHECKBOX | `true` | global | Allow pen flares. |


---

## gls_medical


### GLS Medical > Drugs

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_med_crash` | Crash | CHECKBOX | `true` | global | After the peak, stamina drains faster, recovers slower and aim sways more until the drug wears off. |
| `GLS_med_debug` | Debug: Fast Effects | CHECKBOX | `false` | global | Testing only. 10 seconds after a dose: stimulants go straight to full hallucinations plus the crash (no stamina boost), Reds take effect. A readout shows the phase, hallucination level, figures and false contacts; every figure and false contact gets a label in the world, and figures stay when looked at. |
| `GLS_med_duration` | Duration (%) | SLIDER | `[10, 300, 100, 0]` | global | Scales the peak, hallucination and crash time of every drug. 100 = Green Hornets peak 45 min (real time). |
| `GLS_med_odArrest` | Overdose Cardiac Arrest | CHECKBOX | `false` | global | An overdose puts the patient into cardiac arrest (ACE medical). |
| `GLS_med_odDoses` | Overdose at Doses | SLIDER | `[2, 8, 3, 0]` | global | Stimulant doses active at once that count as an overdose: heart rate spikes and hallucinations get much worse. |

### GLS Medical > Hallucinations

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_med_figureStyle` | Figure Style | LIST | `[[0, 1, 2], ["Automatic", "Soft Cap", "Pith Helmet"], 0]` | global | Automatic: pith helmets with Prairie Fire loaded, soft caps otherwise. |
| `GLS_med_hallu` | Hallucinations | CHECKBOX | `true` | global | Late in a stimulant's peak the user sees and hears things that are not there. Only the user sees them. Extra doses bring them on earlier and stronger. Reds end them. |
| `GLS_med_halluFigures` | Figures | CHECKBOX | `true` | global | Dark figures at the edge of vision. They are gone when looked at directly. |
| `GLS_med_halluSounds` | Sounds and Flashes | CHECKBOX | `true` | global | Footsteps, rustling, snapping twigs and a rifle bolt nearby; muzzle flashes and shots in the distance at night. |
| `GLS_med_halluStrength` | Strength | SLIDER | `[0.25, 3, 1, 2]` | global | How often hallucinations happen. |
| `GLS_med_listen` | False Contacts | CHECKBOX | `true` | global | With GLS Recondo, Stop and Listen picks up contacts that are not there. |
| `GLS_med_screen` | Screen Effects | CHECKBOX | `true` | global | Color, blur and grain during the peak, crash, hallucinations and Reds. Muzzle flashes and color pulses are skipped with ACE's epilepsy friendly mode. |

### GLS Medical > Medical Era

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_med_era` | Medical Era | LIST | `[[0, 1], ["Post-GWOT (ACE items)", "Pre-GWOT (period item...` | global | Post-GWOT: units keep the ACE items they spawn with. Pre-GWOT: ACE items are swapped for the period versions (first aid dressing, Ringer's, morphine syrette...) on units placed in Eden, created by Zeus or spawned by scripts. Both sets work the same and stay in the arsenal. |
| `GLS_med_eraPlayers` | Swap Player Loadouts | CHECKBOX | `false` | global | Pre-GWOT also swaps items on playable units. Off: only AI is changed, so crafted player loadouts are left alone. |

### GLS Medical > Vices

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_vice_burn` | Lasts (%) | SLIDER | `[25, 400, 100, 0]` | global | Scales how long everything lasts. 100 = cigarette 5 min, cigarillo 12 min, cigar 30 min, sucker 10 min, dip 20 min (real time). |
| `GLS_vice_firesExtra` | Extra Lighter Classes | EDITBOX | `""` | global | Item or magazine classnames from other mods that work as a lighter, separated by commas. |
| `GLS_vice_flash` | Light-Up Flare | CHECKBOX | `true` | global | Striking a lighter or a match throws a bright flare at night, seen far beyond the range the sound carries. |
| `GLS_vice_flashRange` | Light-Up Flare Range (m) | SLIDER | `[100, 5000, 1800, 0]` | global | How far away the flare of a light being struck is seen. |
| `GLS_vice_fxMax` | Smoke Drawn At Once | SLIDER | `[1, 24, 8, 0]` | global | How many lit smokers near you are drawn with smoke and ember at the same time. Lower it if frames suffer in a crowded base. |
| `GLS_vice_gestures` | Hand Animations | CHECKBOX | `false` | global | The left hand comes up to the mouth to light up and for every draw. Off (default): it just sits in the mouth. The arm pose is solved against an estimated skeleton until the bind pose is measured in game, so the elbow can come out wrong. |
| `GLS_vice_glow` | Ember Glow at Night | CHECKBOX | `true` | global | A lit cigarette or cigar shows as a small orange point at night and brightens on every draw. |
| `GLS_vice_glowRange` | Ember Range (m) | SLIDER | `[50, 1500, 400, 0]` | global | How far away the ember is still drawn at night. The light itself only reaches a couple of meters; past that it is the point of light that gives a man away. |
| `GLS_vice_packsExtra` | Extra Cigarette Pack Classes | EDITBOX | `""` | global | Item or magazine classnames from other mods that work as a pack of 20 cigarettes, separated by commas. |
| `GLS_vice_smoke` | Smoke | CHECKBOX | `true` | global | Lit cigarettes and cigars give off smoke, and a cloud on every draw. |

### GLS Medical > Vices: AI

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_vice_aiAll` | AI Smokers Without Module | CHECKBOX | `false` | global | Every AI on the map may carry cigarettes and light up, with no Vices - AI Smokers module placed. |
| `GLS_vice_aiCarry` | Carries Cigarettes (%) | SLIDER | `[0, 100, 60, 0]` | global | Chance that an AI unit carries a pack and a light. Rolled once per unit. |
| `GLS_vice_aiChance` | Lights Up (%) | SLIDER | `[0, 100, 30, 0]` | global | Chance per check that an idle smoker lights up. |
| `GLS_vice_aiInterval` | Check Interval (s) | SLIDER | `[20, 600, 90, 0]` | global | Real seconds between checks of one unit. A unit must have stood still for one interval before it may light up. |
| `GLS_vice_aiNight` | Smoke at Night | CHECKBOX | `true` | global | AI also light up in the dark, where the flame and the ember give them away. |
| `GLS_vice_aiPacks` | AI Pack Classes | EDITBOX | `""` | global | Cigarette pack classnames the AI are given at random, separated by commas. Empty = any loaded cigarette pack. |
| `GLS_vice_aiRest` | Rest Between Smokes (s) | SLIDER | `[0, 3600, 600, 0]` | global | Real seconds after one cigarette is finished before the same unit may light the next. |
| `GLS_vice_aiStay` | Smokers Stay Put | CHECKBOX | `true` | global | A smoking AI does not walk off until it is finished or shooting starts. |


---

## gls_recondo


### GLS Recondo > Hearing Loss

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_hearing_dull` | Dull Game Sound | CHECKBOX | `true` | global | Game sound drops sharply at a loud noise and returns gradually over the recovery time. Off: only Stop and Listen is blocked. |
| `GLS_hearing_enabled` | Hearing Loss | CHECKBOX | `false` | global | Off by default: the mission maker turns it on. Loud noise blocks Stop and Listen until hearing recovers, and ends listening at once. |
| `GLS_hearing_explosion` | Explosions | CHECKBOX | `true` | global | An explosion close enough to affect the player. |
| `GLS_hearing_heli` | Leaving a Helicopter | CHECKBOX | `true` | global | Getting out of a helicopter (rotor noise). |
| `GLS_hearing_ignoreSuppressed` | Suppressed Weapons Are Quiet | CHECKBOX | `true` | global | Fitted suppressors and integrally suppressed weapons do not cause hearing loss. Melee weapons, flashlights and throwing never do. |
| `GLS_hearing_nearFire` | Nearby Gunfire | CHECKBOX | `true` | global | Anyone firing an unsuppressed weapon within the range below. |
| `GLS_hearing_nearRange` | Nearby Gunfire Range (m) | SLIDER | `[10, 500, 100, 0]` | global | Distance at which another weapon's report causes hearing loss. |
| `GLS_hearing_ownFire` | Own Gunfire | CHECKBOX | `true` | global | The player firing an unsuppressed weapon. |
| `GLS_hearing_quietWeapons` | Extra Integrally Suppressed Weapons | EDITBOX | `""` | global | Comma-separated weapon classnames added to the built-in SOG Prairie Fire list. |
| `GLS_hearing_time` | Recovery Time (s) | SLIDER | `[10, 600, 120, 0]` | global | Counted from the most recent loud noise; another one restarts it. |
| `GLS_hearing_volume` | Volume After Loud Noise (%) | SLIDER | `[0, 100, 15, 0]` | global | Game sound level right after the noise. |

### GLS Recondo > Stop and Listen

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_listen_action` | Interaction | LIST | `[[0, 1, 2], ["ACE Self-Interaction", "Scroll Menu", "ACE ...` | global | Where Stop and Listen appears. The keybind (Configure Addons > GLS Recondo, default Shift+H) works with every choice. |
| `GLS_listen_animals` | Hear Animals | CHECKBOX | `true` | global | Wildlife (except snakes) shows as contacts. |
| `GLS_listen_cues` | Edge Cues | CHECKBOX | `true` | global | Chevrons at the screen edge for contacts behind or beside the listener. |
| `GLS_listen_enabled` | Stop and Listen | CHECKBOX | `true` | global | Players standing still can stop and listen for nearby men, occupied vehicles, animals and fires. |
| `GLS_listen_focus` | Game Sounds While Listening (%) | SLIDER | `[20, 100, 80, 0]` | global | Ordinary game sounds are lowered so environmental audio stands out. 100 = unchanged. |
| `GLS_listen_gray` | Grayscale | CHECKBOX | `true` | global | The screen fades to grayscale while listening. |
| `GLS_listen_grayTime` | Grayscale Fade (s) | SLIDER | `[0, 10, 5, 1]` | global | Time to fade into grayscale. |
| `GLS_listen_keyMode` | Keybind Mode | LIST | `[[0, 1], ["Toggle", "Hold"], 0]` | client | Your own choice (client setting). Toggle: press to start, press again to stop. Hold: listen only while the key is held. Key: Configure Addons > GLS Recondo > Stop and Listen (default Shift+H). |
| `GLS_listen_maxContacts` | Maximum Contacts | SLIDER | `[10, 150, 80, 0]` | global | Closest contacts shown at once. |
| `GLS_listen_moveLimit` | Movement Tolerance (m) | SLIDER | `[0.25, 5, 1, 2]` | global | Horizontal distance the listener may drift before listening ends. Changing stance never ends it. |
| `GLS_listen_radius` | Hearing Range (m) | SLIDER | `[50, 1000, 350, 0]` | global | How far away men, vehicles and animals are heard. |
| `GLS_listen_vehicles` | Hear Occupied Vehicles | CHECKBOX | `true` | global | Vehicles with anyone not known to the listener aboard show as one contact. |

### GLS Recondo > Stop and Listen: Friendly Echoes

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_listen_friendly` | Friendly Echoes | CHECKBOX | `true` | global | The listener's own group, and units or groups tagged with GLS_SL_friendlyEcho, show as small echoes instead of contacts. Tag in Eden init: this setVariable ['GLS_SL_friendlyEcho', true, true] (unit) or group this setVariable ['GLS_SL_friendlyEcho', true, true] (group). |
| `GLS_listen_friendlyAlpha` | Friendly Echo Opacity | SLIDER | `[0.05, 1, 0.18, 2]` | global | Opacity of friendly echoes. |
| `GLS_listen_friendlyColor` | Friendly Echo Color | COLOR | `[0.18, 0.52, 1]` | global | Tint of friendly echoes. |
| `GLS_listen_friendlyRange` | Friendly Echo Range (m) | SLIDER | `[0, 350, 100, 0]` | global | Friendlies on foot within this range are shown. |
| `GLS_listen_friendlySize` | Friendly Echo Size | SLIDER | `[0.5, 6, 1.8, 1]` | global | Size of friendly echoes. |
| `GLS_listen_friendlyStyle` | Friendly Echo Style | LIST | `[[0, 1], ["Dot", "Haze"], 0]` | global | Dot: a softly pulsing dot. Haze: the same animated haze as contacts (raise the opacity). |

### GLS Recondo > Stop and Listen: Scent

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_listen_burningClasses` | Extra Burning Fire Classes | EDITBOX | `""` | global | Comma-separated classnames added to the built-in list (vanilla and SOG campfires, fireplaces, cooking pot on fire). |
| `GLS_listen_coldClasses` | Extra Cold Fire Classes | EDITBOX | `""` | global | Comma-separated classnames added to the built-in list (vanilla and SOG unlit campfires, fireplaces, cooking pot). |
| `GLS_listen_scent` | Smell Fires | CHECKBOX | `true` | global | Burning and cold fires show as rising waves: three small within 500 m, two medium to 1000 m, one large beyond. |
| `GLS_listen_scentBurning` | Burning Fire Range (m) | SLIDER | `[100, 4000, 2000, 0]` | global | How far away a burning fire is smelled. |
| `GLS_listen_scentCold` | Cold Fire Range (m) | SLIDER | `[0, 4000, 1000, 0]` | global | How far away an extinguished fire is smelled. 0 = never. |
| `GLS_listen_scentColor` | Scent Color | COLOR | `[0.2, 0.85, 1]` | global | Color of the scent waves. |
| `GLS_listen_scentSmoke` | Tobacco Smoke Range (m) | SLIDER | `[0, 1000, 150, 0]` | global | How far away a lit cigarette or cigar is smelled (GLS Medical vices). 0 = never. |

### GLS Recondo > Stop and Listen: Signatures

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_listen_alpha` | Contact Opacity | SLIDER | `[0.05, 1, 0.25, 2]` | global | The haze texture is already faint; 0.25 is the original look. |
| `GLS_listen_color` | Contact Color | COLOR | `[0.99, 0.17, 0.19]` | global | Tint of unknown contacts (anyone outside the listener's group, any side). |
| `GLS_listen_frameTime` | Animation Frame Time (s) | SLIDER | `[0.05, 1, 0.2, 2]` | global | Five frames loop; 0.2 s = one cycle per second. |
| `GLS_listen_size` | Contact Size | SLIDER | `[0.5, 10, 2, 1]` | global | Signature size at normal view. |
| `GLS_listen_zoomBlur` | Zoom Blur | CHECKBOX | `true` | global | Signatures grow with optical zoom, so zooming in never sharpens a heard position. |
| `GLS_listen_zoomMax` | Zoom Blur Limit | SLIDER | `[1, 8, 4, 1]` | global | Largest growth factor under magnified optics. |

### GLS Recondo > Wildlife: Jungle Goes Quiet

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_silence_distance` | Fast Movement Before Wildlife Reacts (m) | SLIDER | `[1, 100, 10, 0]` | global | Continuous fast movement needed; a short burst does nothing. |
| `GLS_silence_enabled` | Jungle Goes Quiet | CHECKBOX | `false` | global | Off by default: the mission maker turns it on. Fast movement silences the environmental audio around the player until wildlife settles. Engine limit: this channel also carries wind and rain. |
| `GLS_silence_enemy` | Enemy Movement Disturbs | CHECKBOX | `true` | global | Fast movement by enemy AI near the player. |
| `GLS_silence_enemyRange` | Enemy Range (m) | SLIDER | `[10, 500, 150, 0]` | global | How close enemy movement must be. |
| `GLS_silence_exclude` | Never Inside Markers | EDITBOX | `""` | global | Comma-separated area marker names or name prefixes (bases, airfields). |
| `GLS_silence_fadeIn` | Fade In (s) | SLIDER | `[0, 30, 4, 1]` | global | How fast ambience returns. |
| `GLS_silence_fadeOut` | Fade Out (s) | SLIDER | `[0, 10, 0.75, 2]` | global | How fast the jungle falls silent. |
| `GLS_silence_include` | Only Inside Markers | EDITBOX | `""` | global | Comma-separated area marker names or name prefixes. Blank = whole map. |
| `GLS_silence_player` | Player Movement Disturbs | CHECKBOX | `true` | global | The player's own fast movement. |
| `GLS_silence_recovery` | Wildlife Return Delay (s) | SLIDER | `[0, 300, 30, 0]` | global | Quiet time after the last disturbance before ambience fades back in. |
| `GLS_silence_speed` | Disturbing Speed (m/s) | SLIDER | `[0.5, 6, 1.8, 1]` | global | Faster than a deliberate walk. 1.8 m/s is about 6.5 km/h. |
| `GLS_silence_volume` | Quiet Volume (%) | SLIDER | `[0, 100, 5, 0]` | global | Environmental audio level while disturbed. |

### GLS Recondo > Wildlife: Snakes

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_snake_bites` | Snake Bites | CHECKBOX | `false` | global | Off by default. A living snake within bite range may bite a player once: ACE puncture wound to a leg, bite sound, short pain blur, then it slithers off. |
| `GLS_snake_chance` | Bite Chance (%) | SLIDER | `[0, 100, 50, 0]` | global | Chance a snake within range bites (checked every 2 s while it stays close). |
| `GLS_snake_classes` | Extra Snake Classes | EDITBOX | `"vn_viper, vn_krait"` | global | Comma-separated classes that bite besides vanilla snakes (SOG Prairie Fire viper and krait by default; ignored when not loaded). |
| `GLS_snake_damage` | Bite Damage | SLIDER | `[0.1, 2, 0.8, 1]` | global | ACE wound size (0.8 = a solid puncture). |
| `GLS_snake_exclude` | No Snakes Inside Markers | EDITBOX | `""` | global | Comma-separated area marker names or name prefixes (bases). |
| `GLS_snake_hint` | Bite Message | CHECKBOX | `true` | global | Shows 'Snake bite!' to the bitten player. |
| `GLS_snake_interval` | Spawn Interval (s) | SLIDER | `[2, 120, 10, 0]` | global | One snake per interval while under the maximum. |
| `GLS_snake_life` | Snake Lifetime (s) | SLIDER | `[30, 1800, 120, 0]` | global | A spawned snake is removed after this. |
| `GLS_snake_max` | Maximum Snakes | SLIDER | `[1, 40, 10, 0]` | global | Spawned snakes alive at once. |
| `GLS_snake_range` | Bite Range (m) | SLIDER | `[0.5, 5, 1.5, 1]` | global | How close a snake must be. |
| `GLS_snake_spawn` | Spawn Snakes | CHECKBOX | `false` | global | For terrains without ambient snakes: the server keeps a few snakes around players. |
| `GLS_snake_spawnClasses` | Spawn Classes | EDITBOX | `"Snake_random_F"` | global | Comma-separated snake classes to spawn. Missing classes are skipped. |

### GLS Recondo > Wildlife: Startled Birds

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_seagull_aheadMax` | Distance Ahead, Maximum (m) | SLIDER | `[2, 100, 20, 0]` | global | See minimum. |
| `GLS_seagull_aheadMin` | Distance Ahead, Minimum (m) | SLIDER | `[2, 100, 12, 0]` | global | How far ahead of the leader the birds rise. |
| `GLS_seagull_cone` | Direction Spread (deg) | SLIDER | `[0, 360, 120, 0]` | global | Cone around the direction of travel. |
| `GLS_seagull_cooldownMax` | Group Cooldown, Maximum (s) | SLIDER | `[5, 600, 45, 0]` | global | See minimum. |
| `GLS_seagull_cooldownMin` | Group Cooldown, Minimum (s) | SLIDER | `[5, 600, 25, 0]` | global | Quiet time per group after a flock (random between minimum and maximum). |
| `GLS_seagull_countMax` | Birds per Flock, Maximum | SLIDER | `[1, 20, 8, 0]` | global | See minimum. |
| `GLS_seagull_countMin` | Birds per Flock, Minimum | SLIDER | `[1, 20, 5, 0]` | global | Birds in one flock. |
| `GLS_seagull_enabled` | Startled Birds | CHECKBOX | `false` | global | Off by default: the mission maker turns it on. Birds burst up ahead of groups moving on foot, only when a player is close enough to see it. |
| `GLS_seagull_exclude` | Never Inside Markers | EDITBOX | `""` | global | Comma-separated area marker names or name prefixes (bases, airfields). Movement there is not counted. |
| `GLS_seagull_include` | Only Inside Markers | EDITBOX | `""` | global | Comma-separated area marker names or name prefixes. Blank = whole map. |
| `GLS_seagull_life` | Flock Lifetime (s) | SLIDER | `[2, 60, 6, 0]` | global | The flock is removed after this. |
| `GLS_seagull_maxFlocks` | Maximum Flocks | SLIDER | `[1, 10, 3, 0]` | global | Flocks alive at once on the whole map. |
| `GLS_seagull_players` | Player Groups Startle Birds | CHECKBOX | `true` | global | Off: only AI-led groups startle birds. |
| `GLS_seagull_speed` | Minimum Speed (m/s) | SLIDER | `[0.1, 5, 1.8, 1]` | global | Slower movement does not count (sneaking past does not startle birds). 1.8 m/s is about 6.5 km/h. |
| `GLS_seagull_travelMax` | Travel Before Birds, Maximum (m) | SLIDER | `[10, 500, 90, 0]` | global | See minimum. |
| `GLS_seagull_travelMin` | Travel Before Birds, Minimum (m) | SLIDER | `[10, 500, 45, 0]` | global | On-foot distance a group leader covers before the next flock (random between minimum and maximum). |
| `GLS_seagull_witness` | Player Witness Range (m) | SLIDER | `[25, 500, 100, 0]` | global | A player must be this close to the leader for a flock to appear. |


---

## gls_cbrn


### GLS CBRN > CS Gas

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_csgas_aiAnim` | AI collapse animation | EDITBOX | `"AcinPercMrunSrasWrflDf_agony"` | global | Move classname played when an AI coughs, followed by prone and standing up again. Empty = none |
| `GLS_csgas_aiAnimChance` | AI collapse chance (%) | SLIDER | `[0, 100, 100, 0]` | global | Chance per cough that the collapse sequence plays (it never overlaps itself) |
| `GLS_csgas_aiDropChance` | AI weapon drop chance (%) | SLIDER | `[0, 100, 25, 0]` | global | Chance per cough that an affected AI drops its primary weapon. 0 = never |
| `GLS_csgas_aiEnabled` | AI affected | CHECKBOX | `true` | global | Skill loss, coughing and optional retreat |
| `GLS_csgas_aiFleeChance` | AI retreat chance (%) | SLIDER | `[0, 100, 50, 0]` | global | Share of affected AI that retreat to just outside the cloud. The rest stand and fight in it. Rolled once per exposure |
| `GLS_csgas_aiProneTime` | AI prone time (s) | SLIDER | `[1, 30, 5, 0]` | global | How long the AI stays prone after the animation before getting up |
| `GLS_csgas_aiRearm` | AI recover dropped weapon | CHECKBOX | `true` | global | After the effect ends, AI get the weapon back if it is still on the ground and they are not captured |
| `GLS_csgas_aiSkillFactor` | AI skill multiplier | SLIDER | `[0, 1, 0, 2]` | global | Applied to aiming and spotting skills while affected. 0 = worst possible |
| `GLS_csgas_aiThreshold` | AI reaction threshold | SLIDER | `[0, 100, 1, 0]` | global | Exposure at which AI are affected |
| `GLS_csgas_burnDamage` | Burn damage per application | SLIDER | `[0.01, 0.5, 0.1, 2]` | global | Applied to the chest only, keep low for minor burns |
| `GLS_csgas_burnInterval` | Burn interval (s) | SLIDER | `[1, 30, 30, 0]` | global | Seconds between burn applications |
| `GLS_csgas_coughInterval` | Average cough interval (s) | SLIDER | `[2, 30, 6, 0]` | global | Randomised 50-150% |
| `GLS_csgas_coughSounds` | Cough sounds | EDITBOX | `"A3\Sounds_F\characters\human-sfx\Person0\P0_choke_02.wss...` | global | Comma-separated sound file paths or CfgSounds classnames, one is picked at random |
| `GLS_csgas_decayRate` | Exposure decay per second | SLIDER | `[0.5, 20, 2, 1]` | global | Outside cloud or masked |
| `GLS_csgas_duration` | Cloud duration (s) | SLIDER | `[10, 300, 60, 0]` | global | How long a cloud stays active |
| `GLS_csgas_enabled` | Enable CS gas | CHECKBOX | `true` | global | Master switch |
| `GLS_csgas_eyeDecay` | Eye irritation decay per second | SLIDER | `[0.1, 20, 1, 1]` | global | How fast the debuff fades on its own. 1 = 100 s from full |
| `GLS_csgas_eyeGain` | Eye irritation gain per second | SLIDER | `[0.5, 50, 10, 1]` | global | Stacking head debuff while unmasked in the cloud (0-100). Drives vision blur and AI effects |
| `GLS_csgas_flushAmount` | Eye flush strength | SLIDER | `[1, 100, 100, 0]` | global | Irritation removed by one successful flush. 100 clears everything |
| `GLS_csgas_flushChance` | Eye flush success chance (%) | SLIDER | `[0, 100, 100, 0]` | global | Chance that a flush removes irritation. 100 = always, lower lets medics repeat the treatment |
| `GLS_csgas_gainRate` | Exposure gain per second | SLIDER | `[0.5, 20, 5, 1]` | global | Unmasked, inside cloud |
| `GLS_csgas_maskList` | Protective facewear/headgear | EDITBOX | `"vn_b_acc_m17_01,vn_b_acc_m17_02,G_AirPurifyingRespirator...` | global | Comma-separated classnames that make the wearer immune |
| `GLS_csgas_maskStamina` | Mask stamina penalty (%) | SLIDER | `[0, 50, 8, 0]` | global | Extra stamina drain while wearing a protective mask. 0 = off |
| `GLS_csgas_overlayList` | Extra masks with overlay | EDITBOX | `"vn_b_acc_m17_01,vn_b_acc_m17_02"` | global | Comma-separated facewear/headgear that get the respirator overlay when they have no ACE overlay of their own |
| `GLS_csgas_radiusMult` | Cloud radius multiplier | SLIDER | `[0.25, 3, 0.5, 2]` | global | Scales per-ammo base radius |
| `GLS_csgas_smokeDensity` | Cloud smoke density | SLIDER | `[0.25, 3, 2, 2]` | client | Particle emission rate multiplier |
| `GLS_csgas_smokeEnabled` | Cloud smoke effect | CHECKBOX | `true` | client | Wide pale gas that fills the cloud radius |
| `GLS_csgas_smokeSize` | Cloud smoke particle size | SLIDER | `[0.5, 2, 1.15, 2]` | client | Particle size multiplier |
| `GLS_csgas_smokeSpread` | Cloud smoke spread | SLIDER | `[0.1, 1.5, 0.1, 2]` | client | Visible footprint as a fraction of the cloud radius |
| `GLS_csgas_uncEnabled` | Unconsciousness enabled | CHECKBOX | `true` | global | Knock out via ACE at threshold |
| `GLS_csgas_uncThreshold` | Unconsciousness threshold | SLIDER | `[50, 100, 50, 0]` | global | Exposure level |
| `GLS_csgas_visionBlur` | Vision blur strength | SLIDER | `[0, 10, 5, 1]` | global | Peak blur while fully affected |

### GLS CBRN > Radiation

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_rad_ai` | AI affected | CHECKBOX | `true` | global | Radiation sickness lowers AI skill and can knock them out |
| `GLS_rad_armorFactor` | Dose multiplier: armored vehicle | SLIDER | `[0, 1, 0.15, 2]` | global | Tanks and APCs |
| `GLS_rad_buildingFactor` | Dose multiplier: under a roof | SLIDER | `[0, 1, 0.4, 2]` | global | Fallout dose inside buildings |
| `GLS_rad_contamination` | Clothing contamination | CHECKBOX | `true` | global | Fallout settles on people on foot and keeps dosing them after they leave, until decontaminated |
| `GLS_rad_deathTime` | Time to death at lethal dose (min) | SLIDER | `[1, 180, 20, 0]` | global | Shorter for higher doses |
| `GLS_rad_duration` | Fallout lifetime (min) | SLIDER | `[10, 600, 180, 0]` | global | Real minutes before a fallout field is removed. Dose rates decay by t^-1.2 (real time, not game time) until then |
| `GLS_rad_falloutMult` | Fallout intensity | SLIDER | `[0, 5, 1, 2]` | global | Multiplier on fallout dose rates. 0 = no fallout |
| `GLS_rad_inhale` | Inhaled fallout | CHECKBOX | `true` | global | Unmasked people in fallout breathe in particles that keep dosing them from inside (not removed by decon). A radiological mask stops it |
| `GLS_rad_lethal` | Lethal doses kill | CHECKBOX | `true` | global | Units above the lethal dose die after a delay |
| `GLS_rad_lethalDose` | Lethal dose (rad) | SLIDER | `[200, 3000, 600, 0]` | global | LD50/60 is about 450 rad untreated |
| `GLS_rad_maskAuto` | Detect radiological masks | CHECKBOX | `true` | global | Masks found by name in every loaded mod count (respirators, APR, regulator, M17, KM-32, gas masks). XM28 and no-filter variants never count |
| `GLS_rad_maskBlock` | Never count as radiological masks | EDITBOX | `"gls_mask_xm28,gls_mask_xm28_lt,gls_mask_xm28_nvg,gls_mas...` | global | Comma-separated classnames excluded from detection |
| `GLS_rad_maskList` | Extra radiological masks | EDITBOX | `"vn_o_acc_goggles_03"` | global | Comma-separated facewear / headgear / NVG-slot classnames that also count |
| `GLS_rad_onset` | Symptom onset (min) | SLIDER | `[0, 60, 3, 1]` | global | Delay before radiation sickness shows at 200 rad; higher doses come on sooner |
| `GLS_rad_suitList` | Extra protective suits | EDITBOX | `""` | global | Comma-separated uniform classnames that keep fallout off the skin (uniforms with CBRN in the name are found automatically) |
| `GLS_rad_vehicleFactor` | Dose multiplier: other vehicles | SLIDER | `[0, 1, 0.7, 2]` | global | Cars, trucks, aircraft, boats |

### GLS CBRN > Radiation Medical

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_rad_arsCare` | ARS supportive care | SLIDER | `[1, 3, 1.5, 2]` | global | Lethal dose multiplier for a treated patient (antibiotics and fluids raise survivable dose; nothing undoes it) |
| `GLS_rad_arsTime` | ARS pack lasts (min) | SLIDER | `[5, 240, 60, 0]` | global | How long the antiemetic keeps nausea and vomiting away |
| `GLS_rad_deconEffect` | Decon kit removes (%) | SLIDER | `[10, 100, 95, 0]` | global | Share of skin and clothing contamination removed per use |
| `GLS_rad_deconTime` | Decon kit time (s) | SLIDER | `[3, 60, 10, 0]` | global | ACE treatment time with the radiological decon kit |

### GLS CBRN > SADM

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_sadm_armTime` | Arm time (s) | SLIDER | `[2, 60, 10, 0]` | global | Dialing the combination, setting the timer, SAFE to ARM |
| `GLS_sadm_buryTime` | Bury time (s) | SLIDER | `[5, 600, 60, 0]` | global | Digging the device in (digging it out takes half) |
| `GLS_sadm_buryTool` | Burying needs an entrenching tool | CHECKBOX | `true` | global | ACE entrenching tool in the inventory |
| `GLS_sadm_code` | Default combination | EDITBOX | `"1147"` | global | Code for devices without an Eden code (packs deployed in the mission). Empty = no code needed. Visible in this menu: brief it, don't hide it here |
| `GLS_sadm_deployTime` | Emplace / pack time (s) | SLIDER | `[3, 120, 20, 0]` | global | Taking the device out of the H-912 pack, or packing it |
| `GLS_sadm_disarmTime` | Disarm time (s) | SLIDER | `[2, 60, 10, 0]` | global | With the combination |
| `GLS_sadm_lockout` | Wrong codes before lockout | SLIDER | `[0, 10, 3, 0]` | global | After this many wrong combinations the lock jams: the code no longer arms or disarms. 0 = unlimited tries |
| `GLS_sadm_tamperChance` | Tamper success (%) | SLIDER | `[0, 100, 50, 0]` | global | Chance that cutting the firing circuit disables the device for good |
| `GLS_sadm_tamperDet` | Tamper detonation (%) | SLIDER | `[0, 100, 10, 0]` | global | Chance that a FAILED tamper attempt fires the device |
| `GLS_sadm_tamperTime` | Tamper time (s) | SLIDER | `[5, 300, 45, 0]` | global | Cutting into the firing circuit without the combination |
| `GLS_sadm_yield` | Default yield | LIST | `[[10, 20, 100, 250, 1000], ["10 t", "20 t", "100 t", "250...` | global | Fixed yield for every device without its own (Eden attribute or module). W54 SADM range |
| `GLS_sadm_zeusDelay` | Zeus module delay (s) | SLIDER | `[0, 600, 15, 0]` | global | Countdown when the SADM module is placed in Zeus (delete the module to cancel) |

### GLS CBRN > SADM Effects

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_sadm_buildings` | Destroy buildings and walls | CHECKBOX | `true` | global | Within the 5 psi ring, more certain closer in |
| `GLS_sadm_burns` | Thermal burns | CHECKBOX | `true` | global | ACE burns for everyone in line of sight of the fireball, by distance |
| `GLS_sadm_crater` | Crater (terrain) | CHECKBOX | `true` | global | Deforms the terrain at ground zero (setTerrainHeight). Small yields on coarse terrain grids may be too small to show |
| `GLS_sadm_flash` | Flash blindness | CHECKBOX | `true` | global | Players and AI looking toward the burst are blinded for a while |
| `GLS_sadm_fxQuality` | Cloud detail (this PC) | LIST | `[[0.5, 1, 1.6], ["Low", "Medium", "High"], 1]` | client | Particle density of the fireball, mushroom cloud and base surge |
| `GLS_sadm_perFrame` | Objects damaged per frame | SLIDER | `[20, 500, 120, 0]` | global | Server load cap while the blast wave travels out |
| `GLS_sadm_trees` | Flatten trees | CHECKBOX | `true` | global | Trees and bushes within the 5 psi ring fall; the fireball removes them |


---

## gls_landnav


### GLS Land Nav > Course

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_ln_anyoneSetup` | Anyone Can Run Course | CHECKBOX | `false` | global | Off: only admins / Zeus can set up, view results and tear down. |
| `GLS_ln_legMax` | Leg Distance Max (m) | SLIDER | `[150, 3000, 800, 0]` | global | Longest distance between consecutive points in a lane. |
| `GLS_ln_legMin` | Leg Distance Min (m) | SLIDER | `[100, 2000, 300, 0]` | global | Shortest distance between consecutive points in a lane (start = station). |
| `GLS_ln_radius` | Default Course Radius (m) | SLIDER | `[300, 5000, 1500, 0]` | global | Field radius around the station when no area marker is given. |
| `GLS_ln_spacing` | Min Post Spacing (m) | SLIDER | `[20, 300, 75, 0]` | global | No two posts (lane or decoy) closer than this. |

### GLS Land Nav > Pace Count

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_beads_driftEnabled` | Pace Count Error | CHECKBOX | `true` | global | Beads drift from true map distance (personal pace bias, stance, slope). |
| `GLS_beads_driftMax` | Max Personal Pace Bias (%) | SLIDER | `[0, 15, 5, 0]` | global | Each player's pace count is off by up to this percentage. |


---

## gls_armory


### GLS Armory > Display

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `gls_arm_drawDist` | Display Distance | SLIDER | `[10, 300, 75, 0]` | client | Weapons and gear in racks and lockers are shown within this distance (meters). |

### GLS Armory > Persistence

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `gls_arm_persist` | Persistent Storage | CHECKBOX | `true` | global | Racks and lockers with a storage ID save their contents on the server between missions. |


---

## gls_briefing


### GLS Briefing > Editing

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_brief_editAnyone` | Anyone can edit boards and signs | CHECKBOX | `false` | global | Off: only Zeus, logged-in admins and singleplayer / the host get the Edit action. Objects with 'Editable in game' unticked in Eden never get it. |

### GLS Briefing > Field TOC

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_toc_chem` | Chemlight markers | CHECKBOX | `true` | global | Blue chemlight (stick and dim light) at the foot of each deployed TOC board, sign and sand table. Local to each player, never burns out. |
| `GLS_toc_deployAnyone` | Anyone can deploy / pack the TOC | CHECKBOX | `true` | global | Off: only Zeus, logged-in admins and singleplayer / the host. |
| `GLS_toc_deployTime` | TOC deploy time (s) | SLIDER | `[0, 120, 15, 0]` | global | ACE progress bar length. Packing takes half. 0 = instant. |
| `GLS_toc_net` | TOC crate camo net | LIST | `[["match", "match_open", "gls_toc_net_green", "gls_toc_ne...` | global | Net put up when a TOC crate is deployed. Vanilla nets with damage and physics turned off. Match ground picks green or tan from the ground under the net (green when it cannot tell). |
| `GLS_toc_tempUnit` | Temperature | LIST | `[[0, 1, 2], ["Celsius", "Fahrenheit", "Both"], 2]` | global | Light data board. |
| `GLS_toc_timeFormat` | Clock format | LIST | `[[0, 1, 2, 3, 4], [ "1430H / 25 OCT 1968 (military)", "25...` | global | Used by clock signs and the light data board. |
| `GLS_toc_windUnit` | Wind speed | LIST | `[[0, 1, 2], ["Knots", "km/h", "m/s"], 0]` | global | Light data board. |
| `GLS_toc_zone` | Time zone letter | EDITBOX | `"H"` | global | Suffix on military times and date-time groups. H = UTC+8 (South Vietnam 1960-75), G = UTC+7, Z = UTC. Empty = none. |


---

## gls_support


### GLS Extraction > General

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_extract_callCond` | Call Condition | EDITBOX | `""` | global | SQF code that must return true before anyone can call an extraction. _this is the calling unit. Blank = always allowed. Example: missionNamespace getVariable ['GLS_prairieFireDeclared', false]. A mission script can instead set missionNamespace variable GLS_extract_condition to code, which takes priority. The server's check decides; clients check too, to tell the player. Make the flag public (publicVariable, or setVariable with true) and set GLS_extract_condition on every machine, or clients and the server disagree. |
| `GLS_extract_callCondMsg` | Call Condition Message | EDITBOX | `"Air support is not authorized."` | global | Shown to a player whose call is refused by the call condition. |
| `GLS_extract_cooldown` | Cooldown (s) | SLIDER | `[0, 1800, 0, 0]` | global | After a sortie ends, how long before the same side can call another one. |
| `GLS_extract_enabled` | Extraction Enabled | CHECKBOX | `true` | global | Master switch: radio calls, AI extraction helicopters and the crew actions in player-flown helicopters. |
| `GLS_extract_leaderOnly` | Only Group Leaders Call | CHECKBOX | `true` | global | Only a group leader can request an extraction. |
| `GLS_extract_radioKeys` | Radio Keywords | EDITBOX | `"prc,urc,radio_pack,radiopack"` | global | Comma-separated parts of classnames that count as a radio (items, backpack). Not case sensitive. |
| `GLS_extract_radioReq` | Radio Required | CHECKBOX | `false` | global | The caller must carry a radio item or radio backpack matching the keywords below. |

### GLS Extraction > Helicopter

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_extract_callsign` | Callsign | EDITBOX | `"Kingbee"` | global | Radio callsign of extraction helicopters (an airbase module can override it). |
| `GLS_extract_cruiseAlt` | Cruise Height (m) | SLIDER | `[80, 400, 150, 0]` | global | Height above ground while flying in and out without a rig. |
| `GLS_extract_damageAbort` | Pull Out At Damage | SLIDER | `[0.2, 1, 0.6, 2]` | global | The pilot pulls out when the helicopter's damage passes this (0-1). |
| `GLS_extract_dzMinDist` | Drop Zone Minimum Distance (m) | SLIDER | `[200, 5000, 800, 0]` | global | Drop zones closer than this to the pickup are skipped. |
| `GLS_extract_dzWait` | Wait At Drop Zone (s) | SLIDER | `[0, 900, 60, 0]` | global | After landing, the helicopter waits at least this long (and while players are aboard) before flying home. |
| `GLS_extract_heliEast` | Helicopter OPFOR | EDITBOX | `"auto"` | global | Classname, or auto. |
| `GLS_extract_heliGuer` | Helicopter Independent | EDITBOX | `"auto"` | global | Classname, or auto. |
| `GLS_extract_heliWest` | Helicopter BLUFOR | EDITBOX | `"auto"` | global | Classname, or auto (SOG VNAF H-34 Kingbee when loaded, else vanilla). An Extraction Airbase module can override it. |
| `GLS_extract_hoverTimeout` | Hover Time Limit (s) | SLIDER | `[60, 1800, 900, 0]` | global | How long the pilot holds the hover before pulling out with whoever is on. |
| `GLS_extract_invulnerable` | Helicopter Invulnerable | CHECKBOX | `false` | global | AI extraction helicopters take no damage at all (gunfire included). |
| `GLS_extract_noCollision` | Ignore Collision Damage | CHECKBOX | `true` | global | AI extraction helicopters take no damage from trees, rotor strikes, the rig or the ground. Gunfire and explosives still hurt them. |
| `GLS_extract_riderSpeed` | Speed With Rig (km/h) | SLIDER | `[50, 200, 110, 0]` | global | Speed limit while men hang under the helicopter. |
| `GLS_extract_spawnDist` | Ingress Distance (m) | SLIDER | `[1000, 10000, 4000, 0]` | global | Without an airbase module, the helicopter starts this far from the pickup. |

### GLS Extraction > Rigs

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_extract_aiHook` | AI Boarding | LIST | `[[0, 1, 2], ["None (a buddy loads them)", "AI of the call...` | global | Which AI walk to the rig and get on by themselves. |
| `GLS_extract_anyHeli` | Rigs On Player Helicopters | CHECKBOX | `true` | global | Player pilots can lower strings / ladder / penetrator from any helicopter (ACE self-interaction in the helicopter). |
| `GLS_extract_canopyClear` | Canopy Clearance (m) | SLIDER | `[2, 30, 6, 0]` | global | Skids above the treetops in the hover. |
| `GLS_extract_climbDelay` | Ladder Climb-Up Delay (s) | SLIDER | `[0, 300, 30, 0]` | global | Seconds after the pull-out before men on the ladder can climb into the cabin. |
| `GLS_extract_climbRate` | Pull-Out Climb (m/s) | SLIDER | `[1, 8, 3, 1]` | global | Vertical speed pulling a rig up through the canopy. |
| `GLS_extract_lowerSpeed` | Hoist Lowering Speed (m/s) | SLIDER | `[1, 10, 4, 1]` | global | How fast the penetrator goes back down. |
| `GLS_extract_maxRope` | Rope Length (m) | SLIDER | `[15, 90, 60, 0]` | global | Longest rope the helicopter carries. Over taller canopy it has to come down into the trees. |
| `GLS_extract_winchUp` | Hoist Speed (m/s) | SLIDER | `[0.3, 3, 1, 1]` | global | How fast men on the penetrator are hoisted up. |

### GLS Extraction > Signals

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_extract_confirmTimeout` | Confirm Wait (s) | SLIDER | `[10, 120, 30, 0]` | global | After the pilot calls a signal, how long he waits for confirm / disregard before going to it. |
| `GLS_extract_extraSignals` | Extra Signal Classes | EDITBOX | `""` | global | Comma-separated object / ammo classnames that also count as a signal (found on the ground near the team). |
| `GLS_extract_nightSmoke` | Smoke Invisible At Night | CHECKBOX | `true` | global | At night smoke and panels are not seen: use flares, chemlights or a buzzsaw. |
| `GLS_extract_noSignalError` | Error Without Signal (m) | SLIDER | `[0, 150, 40, 0]` | global | How far off the hover can be when the pilot only has the grid. |
| `GLS_extract_signalRadius` | Signal Search Radius (m) | SLIDER | `[50, 600, 250, 0]` | global | Signals farther than this from the called position are not the team's. |
| `GLS_extract_signalTimeout` | Signal Wait (s) | SLIDER | `[30, 600, 150, 0]` | global | Without a signal by then the pilot comes to the called grid. |

### GLS Support > Artillery

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_support_artyAdjError` | First Spotting Round Error (m) | SLIDER | `[0, 400, 80, 0]` | global | How far off the first spotting round can land. Each further adjustment halves it, never below the round dispersion. |
| `GLS_support_artyCEP` | Round Dispersion (m) | SLIDER | `[0, 150, 30, 0]` | global | Radius around each gun's aim point a round lands in. |
| `GLS_support_artyCond` | Artillery Call Condition | EDITBOX | `""` | global | SQF returning true before fire can be called (_this = caller). Blank = always. Provider modules and missionNamespace GLS_support_condition_arty (code) take priority. |
| `GLS_support_artyCondMsg` | Artillery Refused Message | EDITBOX | `"Fire mission denied."` | global | Shown to a caller refused by the call condition. |
| `GLS_support_artyCooldown` | Artillery Cooldown (s) | SLIDER | `[0, 1800, 60, 0]` | global | After a mission ends, seconds before the battery takes the next one (modules can override). |
| `GLS_support_artyError` | Unadjusted Error (m) | SLIDER | `[0, 400, 100, 0]` | global | Fire for effect without adjusting: the whole sheaf lands up to this far off (a random shift). |
| `GLS_support_artyOpen` | Mission Stays Open (s) | SLIDER | `[30, 900, 300, 0]` | global | An adjust mission with no further call for this long ends (end of mission). |
| `GLS_support_artyShellSpeed` | Shell Speed For Time Of Flight (m/s) | SLIDER | `[100, 900, 300, 0]` | global | Time of flight = distance from the battery module / this (at least 8 s). |
| `GLS_support_artyTtfr` | Time To First Round (s) | SLIDER | `[5, 300, 40, 0]` | global | Seconds from the call to 'shot' (modules can override). Later adjusting rounds take half. |
| `GLS_support_artyVolley` | Time Between Volleys (s) | SLIDER | `[2, 30, 6, 0]` | global | Seconds between the volleys of a fire for effect. |
| `GLS_support_illumBright` | Illumination Brightness | SLIDER | `[1, 50, 14, 0]` | global | Light of one flare (higher lights a wider area). |
| `GLS_support_illumBurn` | Illumination Burn Time (s) | SLIDER | `[10, 120, 45, 0]` | global | How long each flare burns while it drifts down under its parachute. |
| `GLS_support_illumHeight` | Illumination Burst Height (m) | SLIDER | `[100, 1000, 300, 0]` | global | Height above the ground an illumination round bursts. |
| `GLS_support_illumOffset` | Illumination Offset (m) | SLIDER | `[0, 400, 120, 0]` | global | Rounds burst up to this far from the illumination point, so the light swings like the real thing. |

### GLS Support > CAS

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_support_bombCEP` | Bomb Dispersion (m) | SLIDER | `[0, 100, 20, 0]` | global | Radius around each bomb's aim point it can land in. |
| `GLS_support_bombSpacing` | Bomb Stick Spacing (m) | SLIDER | `[0, 100, 30, 0]` | global | Distance between bombs of one release along the run heading. |
| `GLS_support_casBreakOff` | Break Off At Damage | SLIDER | `[0.1, 1, 0.5, 2]` | global | An aircraft past this damage (0-1) breaks off its run. |
| `GLS_support_casCond` | CAS Call Condition | EDITBOX | `""` | global | SQF returning true before CAS can be called (_this = caller). Blank = always. A provider module's own condition takes priority. A mission script can set missionNamespace GLS_support_condition_cas to code instead (priority over this). Make flags public so clients and the server agree. Example: missionNamespace getVariable ['GLS_prairieFireDeclared', false] |
| `GLS_support_casCondMsg` | CAS Refused Message | EDITBOX | `"Air support is not authorized."` | global | Shown to a caller refused by the call condition. |
| `GLS_support_casCooldown` | CAS Cooldown (s) | SLIDER | `[0, 3600, 300, 0]` | global | Default time after a flight goes home before it can launch again (modules can override). |
| `GLS_support_casInvulnerable` | CAS Aircraft Invulnerable | CHECKBOX | `false` | global | Off: enemy fire can damage and shoot down support aircraft. A lost aircraft is gone from the flight (and its ordnance). |
| `GLS_support_casRunHeli` | Run Height, Helicopters (m) | SLIDER | `[30, 400, 90, 0]` | global | Height over the target on a gunship run. |
| `GLS_support_casRunPlane` | Run Height, Planes (m) | SLIDER | `[60, 1000, 250, 0]` | global | Height over the target on an attack run (bombs a little lower). |
| `GLS_support_flareAmmo` | Flare Ammo Class | EDITBOX | `"CMflareAmmo"` | global | CfgAmmo class spawned as the flares. Default vanilla CMflareAmmo. |
| `GLS_support_flareCount` | Flares Per Burst | SLIDER | `[2, 40, 12, 0]` | global | Flares in each burst, popped in left / right pairs. |
| `GLS_support_flares` | Countermeasures Over The Target | CHECKBOX | `true` | global | Every support aircraft pops a scripted flare burst as it pulls off the target, dispenser or not. |
| `GLS_support_gunBurst` | Gun Burst (s) | SLIDER | `[0.5, 8, 3, 1]` | global | Trigger time per burst. |
| `GLS_support_gunCone` | Gun Spread (m) | SLIDER | `[0, 60, 15, 0]` | global | Width of the beaten zone on a gun run (radius around the walking aim point). |
| `GLS_support_gunRounds` | Gun Rounds Per Burst | SLIDER | `[20, 400, 120, 0]` | global | Rounds each aircraft puts on the target per burst. The real gun fires what it fires; the rest are the same rounds added into the burst (multi-gun aircraft, gun pods). Higher = more dakka and more server load. |
| `GLS_support_gunWalk` | Gun Walk Length (m) | SLIDER | `[0, 300, 100, 0]` | global | Length of ground the burst walks across, centered on the target, along the run heading. |
| `GLS_support_reattack` | Re-attack Time (s) | SLIDER | `[5, 120, 20, 0]` | global | Seconds between passes: the flight comes around and is over the target again this long after the previous release. |
| `GLS_support_rocketCEP` | Rocket Dispersion (m) | SLIDER | `[0, 150, 35, 0]` | global | Radius around the target the rockets land in. |
| `GLS_support_runIn` | Run-In Distance (m) | SLIDER | `[1500, 10000, 4000, 0]` | global | Aircraft appear this far out on the run heading and fly straight in (helicopters half of it). Pick the ingress heading clear of high ground. |
| `GLS_support_seekRadius` | Missile Seeker Radius (m) | SLIDER | `[0, 300, 75, 0]` | global | Guided missiles (Mavericks and the like) lock the nearest non-friendly vehicle this close to their aim point and track it, enemy-crewed first. Nothing there: they fly to the aim point. 0 = never lock vehicles. |
| `GLS_support_stationTime` | Time On Station (min) | SLIDER | `[5, 120, 30, 0]` | global | How long a flight can hold in the stack before bingo fuel sends it home. Counts from its arrival (one ground time on target after STACK UP). |
| `GLS_support_totGround` | Time On Target From The Ground (s) | SLIDER | `[10, 900, 180, 0]` | global | Seconds from the call to the first aircraft over the target when the flight launches for the strike. Modules can override. |
| `GLS_support_totStack` | Time On Target From The Stack (s) | SLIDER | `[5, 300, 30, 0]` | global | Seconds from the call to the first aircraft over the target for a flight checked in to the stack. Modules can override. |

### GLS Support > General

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_support_access` | Who Can Use The Radio | LIST | `[[0, 1, 2], ["Radio backpack", "RTO trait", "Anyone"], 0]` | global | Radio backpack: a backpack matching the keywords below. Trait: units given the gls_rto trait in their init (this setUnitTrait ['gls_rto', true, true]) or this setVariable ['gls_support_rto', true, true]. Anyone: every player. |
| `GLS_support_debug` | Debug Log | CHECKBOX | `false` | global | Writes every release, missile lock and miss to the server .rpt ([GLS support] lines). |
| `GLS_support_enabled` | Radio Support Enabled | CHECKBOX | `true` | global | Master switch for the console and every support call. |
| `GLS_support_radioKeys` | Radio Backpack Keywords | EDITBOX | `"prc77,prc25,prc-77,prc-25,radio"` | global | Comma-separated parts of backpack classnames or names that count as a radio. Not case sensitive. TFAR / ACRE long-range backpacks always count. |
| `GLS_support_sideRadio` | Radio Lines To Whole Side | CHECKBOX | `false` | global | Off: only the caller's group hears the support net. |

### GLS Support > Logistics

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_support_logiChute` | Cargo Parachute Class | EDITBOX | `"B_Parachute_02_F"` | global | Parachute the crate hangs under. |
| `GLS_support_logiCond` | Logistics Call Condition | EDITBOX | `""` | global | SQF returning true before a drop can be called (_this = caller). Blank = always. Provider modules and missionNamespace GLS_support_condition_logi (code) take priority. |
| `GLS_support_logiCondMsg` | Logistics Refused Message | EDITBOX | `"Resupply is not authorized."` | global | Shown to a caller refused by the call condition. |
| `GLS_support_logiCooldown` | Logistics Cooldown (s) | SLIDER | `[0, 3600, 300, 0]` | global | After a drop, seconds before the next. Modules can override. |
| `GLS_support_logiLines` | Custom Crate Lines | SLIDER | `[1, 30, 15, 0]` | global | Most line items in a custom crate. |
| `GLS_support_logiQty` | Most Of One Item | SLIDER | `[1, 200, 50, 0]` | global | Largest quantity on one line. |
| `GLS_support_logiSteer` | Chute Steering (m/s) | SLIDER | `[1, 20, 8, 0]` | global | Top sideways speed the chute is steered toward the drop point with (wind never takes it off). |
| `GLS_support_logiTot` | Time To Drop (s) | SLIDER | `[20, 900, 120, 0]` | global | Seconds from the call to the bundle leaving the aircraft. Modules can override. |

### GLS Support > Paradrop

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_support_paraCond` | Paradrop Call Condition | EDITBOX | `""` | global | SQF returning true before a drop can be called (_this = caller). Blank = always. Provider modules and missionNamespace GLS_support_condition_para (code) take priority. |
| `GLS_support_paraCondMsg` | Paradrop Refused Message | EDITBOX | `"The drop is not authorized."` | global | Shown to a caller refused by the call condition. |
| `GLS_support_paraCooldown` | Paradrop Cooldown (s) | SLIDER | `[0, 3600, 300, 0]` | global | After a drop, seconds before the jump ship can be called again. Modules can override. |
| `GLS_support_paraExit` | Exit Interval (s) | SLIDER | `[0.3, 3, 0.8, 1]` | global | Seconds between jumpers in the stick. |
| `GLS_support_paraHaloOpen` | HALO Auto-Opener Height (m) | SLIDER | `[100, 1500, 300, 0]` | global | A HALO jumper who has not pulled by this height above the ground opens automatically (AI open here too). |
| `GLS_support_paraInvulnerable` | Jump Ship Invulnerable | CHECKBOX | `false` | global | Off: enemy fire can damage and bring down the jump ship. |
| `GLS_support_paraRide` | Ride Time (s) | SLIDER | `[10, 300, 45, 0]` | global | The jumpers are put aboard this long before the green light. |
| `GLS_support_paraStaticChute` | Static Line Canopy Class | EDITBOX | `"NonSteerable_Parachute_F"` | global | Parachute vehicle for static line jumps (round, not steerable). |
| `GLS_support_paraStaticDelay` | Static Line Opening (s) | SLIDER | `[0.5, 5, 1.5, 1]` | global | Seconds from the door to an open static line canopy. |
| `GLS_support_paraSteerChute` | HALO / HAHO Canopy Class | EDITBOX | `"Steerable_Parachute_F"` | global | Parachute vehicle for HALO and HAHO (steerable). |
| `GLS_support_paraTot` | Time To Drop (s) | SLIDER | `[30, 900, 120, 0]` | global | Seconds from the call to the green light. Modules can override. |

### GLS Support > Transport

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_support_taxi` | Crewed Helicopter Taxi | CHECKBOX | `true` | global | ACE self-interaction > Talk To The Pilot in a real helicopter with an AI pilot: the console sends that helicopter to an LZ (no pickup leg), and again at any time to divert. No radio needed. Field pickups by called transport use the Extraction signal settings (radius, waits). |
| `GLS_support_taxiCond` | Taxi Condition | EDITBOX | `""` | global | SQF returning true before a crewed helicopter takes orders (_this = passenger). Blank = always. missionNamespace GLS_support_condition_taxi (code) takes priority. |
| `GLS_support_taxiCondMsg` | Taxi Refused Message | EDITBOX | `"The pilot has other orders."` | global | Shown to a passenger refused by the taxi condition. |
| `GLS_support_trCond` | Transport Call Condition | EDITBOX | `""` | global | SQF returning true before transport can be called (_this = caller). Blank = always. Provider modules and missionNamespace GLS_support_condition_tr (code) take priority. |
| `GLS_support_trCondMsg` | Transport Refused Message | EDITBOX | `"Transport is not authorized."` | global | Shown to a caller refused by the call condition. |
| `GLS_support_trCooldown` | Transport Cooldown (s) | SLIDER | `[0, 3600, 300, 0]` | global | After the flight leaves, seconds before it can be called again. Modules can override. |
| `GLS_support_trCruise` | Cruise Height (m) | SLIDER | `[30, 600, 120, 0]` | global | Height above the highest ground along each leg of the route. |
| `GLS_support_trHover` | Hover Height Before Touchdown (m) | SLIDER | `[5, 60, 25, 0]` | global | The helicopter stops this high over the landing spot, then settles straight down (clears trees around a small LZ). |
| `GLS_support_trInvulnerable` | Transport Invulnerable | CHECKBOX | `false` | global | Off: enemy fire can damage and bring down transport helicopters. |
| `GLS_support_trRemote` | Allow Caller To Fly The Landing | CHECKBOX | `true` | global | The caller can take the controls in the hover over the LZ and land it himself; control returns when it is on the ground. |
| `GLS_support_trRopeMax` | Fast Rope Hover, Highest (m) | SLIDER | `[20, 90, 50, 0]` | global | Longest rope: never hovers higher than this for a fast rope insertion. |
| `GLS_support_trRopeMin` | Fast Rope Hover, Lowest (m) | SLIDER | `[5, 40, 12, 0]` | global | Fast rope insertion: the helicopter hovers at least this high (higher over trees: 8 m above the tallest one around the LZ). |
| `GLS_support_trSpeed` | Transport Cruise Speed (km/h) | SLIDER | `[0, 400, 0, 0]` | global | Speed on the way in and out (called transport and crewed taxis). 0 = Auto: 85 % of the helicopter's top speed. Never over 95 % of it. The short final is always at half speed. |
| `GLS_support_trTot` | Time To Pickup (s) | SLIDER | `[20, 900, 180, 0]` | global | Seconds from the call to touchdown at the pickup zone. Modules can override. |


---

## gls_travel


### GLS Travel > Air Shuttle

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_shuttle_action` | Interaction | LIST | `[[0, 1, 2], ["ACE Interaction", "Scroll Menu", "ACE and S...` | global | Where the Fly to ... actions appear on a station helicopter. |
| `GLS_shuttle_actionDist` | Scroll Action Distance (m) | SLIDER | `[3, 30, 9, 0]` | global | How close to the helicopter's center the scroll actions show. |
| `GLS_shuttle_cond` | Shuttle Condition | EDITBOX | `""` | global | SQF that must return true before a player may fly (_this = player). Blank = always. Make mission flags public. |
| `GLS_shuttle_enabled` | Air Shuttle | CHECKBOX | `true` | global | Players can fly between linked Air Shuttle stations. |

### GLS Travel > Air Shuttle: Presentation

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_shuttle_cinematic` | Cinematic | CHECKBOX | `true` | global | Each traveler sees the departure helicopter in flight (three camera shots). Off: the travel card stays up for the flight time. |
| `GLS_shuttle_engines` | Pad Engines | CHECKBOX | `true` | global | The parked helicopter's engine starts at departure and at arrival, then spools down (server controlled; never a crewed helicopter). |
| `GLS_shuttle_flight` | Flight Time (s) | SLIDER | `[6, 90, 30, 0]` | global | Length of the flight (three equal camera shots). |
| `GLS_shuttle_service` | Service Name | EDITBOX | `"AIR SHUTTLE"` | global | Title on the travel card, e.g. PLEIKU EXPRESS. |
| `GLS_shuttle_warmup` | Departure Card (s) | SLIDER | `[1, 20, 7, 0]` | global | Time the travel card stays up while the pad engine spools. |

### GLS Travel > Fast Travel (On Foot)

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_foot_ace` | ACE Action | CHECKBOX | `true` | global | Fast Travel in the ACE self-interaction root. Off: a mission menu calls [] call GLS_fnc_footSelect instead. |
| `GLS_foot_cond` | Travel Condition | EDITBOX | `""` | global | SQF that must return true before the leader may travel (_this = leader). Blank = always. Checked on the server as well. Make mission flags public. |
| `GLS_foot_enabled` | Fast Travel | CHECKBOX | `true` | global | Group leaders can move their whole group to a point on the map on foot; the clock advances by the walking time. |
| `GLS_foot_enemyRange` | Enemy Nearby Range (m) | SLIDER | `[0, 1000, 150, 0]` | global | No travel with a hostile unit this close to the leader. 0 = off. |
| `GLS_foot_exclude` | Never Inside Markers | EDITBOX | `""` | global | Comma-separated area marker names or name prefixes (an AO, a base). No travel from or to them. |
| `GLS_foot_include` | Only Inside Markers | EDITBOX | `""` | global | Comma-separated area marker names or name prefixes. Start and destination must be inside one. Blank = whole map. |
| `GLS_foot_minDist` | Minimum Distance (m) | SLIDER | `[10, 1000, 50, 0]` | global | Shorter trips are refused. |
| `GLS_foot_spread` | Team Spread Limit (m) | SLIDER | `[0, 2000, 0, 0]` | global | Every living member must be this close to the leader. 0 = off (members anywhere on the map come along). |

### GLS Travel > Fast Travel (On Foot): Encounters

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_foot_civClasses` | Civilian Classes | EDITBOX | `"C_man_polo_1_F, C_man_polo_2_F, C_man_polo_3_F, C_man_po...` | global | Comma-separated unit classnames. |
| `GLS_foot_cleanup` | Remove Civilians and Animals After (s) | SLIDER | `[0, 3600, 600, 0]` | global | Harmless encounters are deleted after this once no player is within 500 m. 0 = never. |
| `GLS_foot_dogClasses` | Dog Classes | EDITBOX | `"Fin_sand_F, Fin_blackwhite_F, Fin_ocherwhite_F, Fin_tric...` | global | Comma-separated animal classnames. |
| `GLS_foot_encChance` | Interruption Chance (%) | SLIDER | `[0, 100, 35, 0]` | global | Chance a trip is cut short (20-80 % of the way) by an encounter. The weights below pick which one. |
| `GLS_foot_hostileClasses` | Hostile Classes | EDITBOX | `"O_G_Soldier_F, O_G_Soldier_LAT_F, O_G_medic_F, O_G_Soldi...` | global | Comma-separated unit classnames. Missing classes are skipped; with none left, hostile encounters become jungle noise. |
| `GLS_foot_hostileSide` | Hostile Side | LIST | `[[0, 1, 2], ["OPFOR", "Independent", "BLUFOR"], 0]` | global | Side of hostile encounter groups. |
| `GLS_foot_livestockClasses` | Livestock Classes | EDITBOX | `"Goat_random_F, Sheep_random_F"` | global | Comma-separated animal classnames. |
| `GLS_foot_wCiv` | Weight: Lone Civilian | SLIDER | `[0, 100, 12, 0]` | global | One civilian passing by. |
| `GLS_foot_wCivDog` | Weight: Civilian With Dog | SLIDER | `[0, 100, 10, 0]` | global | A civilian and a dog. |
| `GLS_foot_wCivGroup` | Weight: Civilians | SLIDER | `[0, 100, 12, 0]` | global | 2-3 civilians passing by. |
| `GLS_foot_wHerder` | Weight: Herders | SLIDER | `[0, 100, 8, 0]` | global | Civilians with livestock. |
| `GLS_foot_wLivestock` | Weight: Livestock | SLIDER | `[0, 100, 8, 0]` | global | Loose livestock. |
| `GLS_foot_wNoise` | Weight: Jungle Noise | SLIDER | `[0, 100, 20, 0]` | global | Nothing there, only a sound that made the team stop. |
| `GLS_foot_wSentry` | Weight: Hostile Sentry Pair | SLIDER | `[0, 100, 15, 0]` | global | Two men walking toward the team. |
| `GLS_foot_wSquad` | Weight: Hostile Squad | SLIDER | `[0, 100, 5, 0]` | global | 10-12 men searching for the team (whistle signal). |
| `GLS_foot_wTeam` | Weight: Hostile Fire Team | SLIDER | `[0, 100, 10, 0]` | global | 3-6 men moving toward the team. |
| `GLS_foot_whistle` | Squad Whistle | CHECKBOX | `true` | global | A hostile squad's leader signals with three whistle blasts shortly after arrival. Needs SOG Prairie Fire (its sound); skipped without it. |

### GLS Travel > Fast Travel (On Foot): Presentation

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_foot_cinematic` | Cinematic | CHECKBOX | `true` | global | Each traveler sees a short local shot of the team walking in file (5-13 s). Off: black screen with the travel card only. |
| `GLS_foot_rangeMarker` | Range Ring | CHECKBOX | `true` | global | Shows the maximum range on the leader's map while choosing a destination. |

### GLS Travel > Fast Travel (On Foot): Time

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_foot_end` | Movement Window Closes (hour) | SLIDER | `[0.5, 24, 18, 1]` | global | The team must arrive by this hour (18 = 1800). The remaining time sets the maximum range. |
| `GLS_foot_hoursPerKm` | Hours per km | SLIDER | `[0.25, 10, 3, 2]` | global | Game hours a recon team needs per kilometer of straight-line distance through jungle. |
| `GLS_foot_night` | Allow Night Travel | CHECKBOX | `false` | global | Off: the team only moves inside the window below and must arrive before it closes. |
| `GLS_foot_start` | Movement Window Opens (hour) | SLIDER | `[0, 23.5, 5, 1]` | global | Earliest departure (24 h clock, 5 = 0500). Fixed hours, not terrain sunrise: some terrains report wrong sun data. |

### GLS Travel > Light Insertion

| Variable | Title | Type | Default | Scope | Notes |
|---|---|---|---|---|---|
| `GLS_light_first` | First Light Offset (min) | SLIDER | `[-60, 120, 10, 0]` | global | Minutes after the terrain's sunrise for a first light insertion. |
| `GLS_light_last` | Last Light Offset (min) | SLIDER | `[-60, 120, 10, 0]` | global | Minutes before the terrain's sunset for a last light insertion. |
| `GLS_light_who` | Who Can Set It | LIST | `[[0, 1, 2], ["Anyone", "Group Leaders", "Admins and Zeus"...` | global | Players allowed to use a Light Insertion Board. |
