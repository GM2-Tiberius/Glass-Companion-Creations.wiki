# ACE interaction menus

Where GLS content shows up in the ACE interaction menus. Self-interaction is the menu on yourself
(default `Ctrl+Win`); interaction is the menu on another object or unit (default `Win`).


---

## gls_props

| Entry | Menu | Shown when | Runs |
|---|---|---|---|
| Secure POW (`ACE_MainActions`) | object/unit | `(_target getVariable ['gls_bj_out', false]) && {alive _target}` | `[_target, _player] call GLS_fnc_bjSecureAction` |
| Secure POW (`gls_bj_secure`) | object/unit | `(_target getVariable ['gls_bj_out', false]) && {alive _target}` | `[_target, _player] call GLS_fnc_bjSecureAction` |
| Sensors (`gls_sensors`) | self | `((({_x in (items _player)} count ['gls_sensor_turd','gls_sensor_minisid','gls_sensor_relay']) > 0) \|\| ([_player] call gls_fnc_sensorHasReceiver))` | `` |
| Plant MINISID (`gls_place_minisid`) | self | `('gls_sensor_minisid' in (items _player))` | `['gls_sensor_minisid'] call gls_fnc_sensorPlace` |
| Plant relay sensor (`gls_place_relay`) | self | `('gls_sensor_relay' in (items _player))` | `['gls_sensor_relay'] call gls_fnc_sensorPlace` |
| Plant dung sensor (`gls_place_turd`) | self | `('gls_sensor_turd' in (items _player))` | `['gls_sensor_turd'] call gls_fnc_sensorPlace` |
| Receiver on/off (`gls_receiver`) | self | `([_player] call gls_fnc_sensorHasReceiver)` | `[] call gls_fnc_sensorReceiverToggle` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `[_target] call gls_fnc_sensorRecover` |
| Recover sensor (`gls_recover`) | object/unit | `true` | `[_target] call gls_fnc_sensorRecover` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `_player action ['Gear', _target]` |
| Search (`gls_contra_search`) | object/unit | `isNull attachedTo _target` | `_player action ['Gear', _target]` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `_player action ['Gear', _target]` |
| Search (`gls_contra_search`) | object/unit | `isNull attachedTo _target` | `_player action ['Gear', _target]` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `[[_target] call GLS_fnc_bookProp] call GLS_fnc_bookOpen` |
| Read (`gls_book_read`) | object/unit | `(([_target] call GLS_fnc_bookProp) != '')` | `[[_target] call GLS_fnc_bookProp] call GLS_fnc_bookOpen` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `[_target] call GLS_fnc_contraToggle` |
| Search (`gls_contra_search`) | object/unit | `isNull attachedTo _target` | `_player action ['Gear', _target]` |
| Open briefcase (`gls_contra_toggle`) | object/unit | `isNull attachedTo _target` | `[_target] call GLS_fnc_contraToggle` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `[_target] call GLS_fnc_contraToggle` |
| Search (`gls_contra_search`) | object/unit | `isNull attachedTo _target` | `_player action ['Gear', _target]` |
| Close briefcase (`gls_contra_toggle`) | object/unit | `isNull attachedTo _target` | `[_target] call GLS_fnc_contraToggle` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `_player action ['Gear', _target]` |
| Search (`gls_contra_search`) | object/unit | `isNull attachedTo _target` | `_player action ['Gear', _target]` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `_player action ['Gear', _target]` |
| Search (`gls_contra_search`) | object/unit | `isNull attachedTo _target` | `_player action ['Gear', _target]` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `[_target] call GLS_fnc_contraToggle` |
| Search (`gls_contra_search`) | object/unit | `isNull attachedTo _target` | `_player action ['Gear', _target]` |
| Open suitcase (`gls_contra_toggle`) | object/unit | `isNull attachedTo _target` | `[_target] call GLS_fnc_contraToggle` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `[_target] call GLS_fnc_contraToggle` |
| Search (`gls_contra_search`) | object/unit | `isNull attachedTo _target` | `_player action ['Gear', _target]` |
| Close suitcase (`gls_contra_toggle`) | object/unit | `isNull attachedTo _target` | `[_target] call GLS_fnc_contraToggle` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Arm Nightingale (`gls_ng_arm`) | object/unit | `!(_target getVariable ['gls_ng_armed', false]) && {!(_target getVariable ['gls_ng_spent', false])}` | `` |
| 10 Minutes (`gls_ng_10m`) | object/unit | `true` | `['gls_ng_arm', [_target, 600, _player]] call CBA_fnc_serverEvent` |
| 2 Minutes (`gls_ng_2m`) | object/unit | `true` | `['gls_ng_arm', [_target, 120, _player]] call CBA_fnc_serverEvent` |
| 30 Minutes (`gls_ng_30m`) | object/unit | `true` | `['gls_ng_arm', [_target, 1800, _player]] call CBA_fnc_serverEvent` |
| 30 Seconds (`gls_ng_30s`) | object/unit | `true` | `['gls_ng_arm', [_target, 30, _player]] call CBA_fnc_serverEvent` |
| 5 Minutes (`gls_ng_5m`) | object/unit | `true` | `['gls_ng_arm', [_target, 300, _player]] call CBA_fnc_serverEvent` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `_player action ['Gear', _target]` |
| Search (`gls_contra_search`) | object/unit | `isNull attachedTo _target` | `_player action ['Gear', _target]` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `[[_target] call GLS_fnc_bookProp] call GLS_fnc_bookOpen` |
| Read (`gls_book_read`) | object/unit | `(([_target] call GLS_fnc_bookProp) != '')` | `[[_target] call GLS_fnc_bookProp] call GLS_fnc_bookOpen` |


---

## gls_signals

| Entry | Menu | Shown when | Runs |
|---|---|---|---|
| Audible Signals (`gls_audible`) | self | `missionNamespace getVariable ['GLS_audible_enabled', true]` | `` |
| Illumination (`gls_illumination`) | self | `true` | `` |
| Bugle (`gls_bugle`) | self | `[_player, 'bugle'] call GLS_fnc_audibleCan` | `` |
| Bamboo Clappers (`gls_clappers`) | self | `[_player, 'clappers'] call GLS_fnc_audibleCan` | `` |
| Cricket (Click-R) (`gls_cricket`) | self | `[_player, 'cricket'] call GLS_fnc_audibleCan` | `` |
| Lip Whistle (`gls_lipwhistle`) | self | `[_player, 'lipWhistle'] call GLS_fnc_audibleCan` | `` |
| Pea Whistle (`gls_whistle`) | self | `[_player, 'whistle'] call GLS_fnc_audibleCan` | `` |
| Advance (Double Time) (`gls_bugle_advance`) | self | `true` | `[_player, 'bugle', 'advance'] call GLS_fnc_audibleSignal` |
| Alarm (`gls_bugle_alarm`) | self | `true` | `[_player, 'bugle', 'alarm'] call GLS_fnc_audibleSignal` |
| Assembly (Rally) (`gls_bugle_assembly`) | self | `true` | `[_player, 'bugle', 'assembly'] call GLS_fnc_audibleSignal` |
| Charge (`gls_bugle_charge`) | self | `true` | `[_player, 'bugle', 'charge'] call GLS_fnc_audibleSignal` |
| Move Out (Withdraw) (`gls_bugle_withdraw`) | self | `true` | `[_player, 'bugle', 'withdraw'] call GLS_fnc_audibleSignal` |
| One Knock (`gls_clappers_one`) | self | `true` | `[_player, 'clappers', 'one'] call GLS_fnc_audibleSignal` |
| Rattle (Alarm) (`gls_clappers_rattle`) | self | `true` | `[_player, 'clappers', 'rattle'] call GLS_fnc_audibleSignal` |
| Three Knocks (`gls_clappers_three`) | self | `true` | `[_player, 'clappers', 'three'] call GLS_fnc_audibleSignal` |
| Two Knocks (`gls_clappers_two`) | self | `true` | `[_player, 'clappers', 'two'] call GLS_fnc_audibleSignal` |
| One Click (Challenge) (`gls_cricket_one`) | self | `true` | `[_player, 'cricket', 'one'] call GLS_fnc_audibleSignal` |
| Three Clicks (Assemble on Me) (`gls_cricket_three`) | self | `true` | `[_player, 'cricket', 'three'] call GLS_fnc_audibleSignal` |
| Two Clicks (Reply) (`gls_cricket_two`) | self | `true` | `[_player, 'cricket', 'two'] call GLS_fnc_audibleSignal` |
| Hey, Over Here (Two-Tone) (`gls_lipwhistle_hey`) | self | `true` | `[_player, 'lipWhistle', 'hey'] call GLS_fnc_audibleSignal` |
| Long (Halt / Cease) (`gls_lipwhistle_long`) | self | `true` | `[_player, 'lipWhistle', 'long'] call GLS_fnc_audibleSignal` |
| Short (Attention) (`gls_lipwhistle_short`) | self | `true` | `[_player, 'lipWhistle', 'short'] call GLS_fnc_audibleSignal` |
| Three Short (Assistance) (`gls_lipwhistle_threeshort`) | self | `true` | `[_player, 'lipWhistle', 'threeShort'] call GLS_fnc_audibleSignal` |
| Two Short (Rally) (`gls_lipwhistle_twoshort`) | self | `true` | `[_player, 'lipWhistle', 'twoShort'] call GLS_fnc_audibleSignal` |
| Long Blast (Halt / Cease) (`gls_whistle_long`) | self | `true` | `[_player, 'whistle', 'long'] call GLS_fnc_audibleSignal` |
| Short Blast (Attention) (`gls_whistle_short`) | self | `true` | `[_player, 'whistle', 'short'] call GLS_fnc_audibleSignal` |
| Three Short (Assistance) (`gls_whistle_threeshort`) | self | `true` | `[_player, 'whistle', 'threeShort'] call GLS_fnc_audibleSignal` |
| Two Short (Rally) (`gls_whistle_twoshort`) | self | `true` | `[_player, 'whistle', 'twoShort'] call GLS_fnc_audibleSignal` |
| Chemlight Buzzsaw (`gls_buzzsaw`) | self | `(((_player getVariable ['GLS_buzzsaw_color', '']) != '') \|\| {(['buzzsaw'] call GLS_fnc_illumAllowed) && {([_player] call GLS_fnc_buzzsawColors) isNotEqualTo []}` | `` |
| Drop Chemlight (`gls_dropchemlight`) | self | `['dropChem'] call GLS_fnc_illumAllowed` | `` |
| Pen Flare (`gls_penflare`) | self | `isNull objectParent _player && {['penFlare'] call GLS_fnc_illumAllowed}` | `` |
| Swing Blue Chemlight (`gls_buzzsaw_blue`) | self | `((!((_player getVariable ['GLS_buzzsaw_color', '']) != '') && {'blue' in ([_player] call GLS_fnc_buzzsawColors)})) && {['buzzsaw', 'blue'] call GLS_fnc_illumAll` | `[_player, 'blue'] call GLS_fnc_buzzsawStart` |
| Swing Green Chemlight (`gls_buzzsaw_green`) | self | `((!((_player getVariable ['GLS_buzzsaw_color', '']) != '') && {'green' in ([_player] call GLS_fnc_buzzsawColors)})) && {['buzzsaw', 'green'] call GLS_fnc_illumA` | `[_player, 'green'] call GLS_fnc_buzzsawStart` |
| Swing IR Chemlight (`gls_buzzsaw_ir`) | self | `((!((_player getVariable ['GLS_buzzsaw_color', '']) != '') && {'ir' in ([_player] call GLS_fnc_buzzsawColors)})) && {['buzzsaw', 'ir'] call GLS_fnc_illumAllowed` | `[_player, 'ir'] call GLS_fnc_buzzsawStart` |
| Swing Orange Chemlight (`gls_buzzsaw_orange`) | self | `((!((_player getVariable ['GLS_buzzsaw_color', '']) != '') && {'orange' in ([_player] call GLS_fnc_buzzsawColors)})) && {['buzzsaw', 'orange'] call GLS_fnc_illu` | `[_player, 'orange'] call GLS_fnc_buzzsawStart` |
| Swing Red Chemlight (`gls_buzzsaw_red`) | self | `((!((_player getVariable ['GLS_buzzsaw_color', '']) != '') && {'red' in ([_player] call GLS_fnc_buzzsawColors)})) && {['buzzsaw', 'red'] call GLS_fnc_illumAllow` | `[_player, 'red'] call GLS_fnc_buzzsawStart` |
| Swing White Chemlight (`gls_buzzsaw_white`) | self | `((!((_player getVariable ['GLS_buzzsaw_color', '']) != '') && {'white' in ([_player] call GLS_fnc_buzzsawColors)})) && {['buzzsaw', 'white'] call GLS_fnc_illumA` | `[_player, 'white'] call GLS_fnc_buzzsawStart` |
| Swing Yellow Chemlight (`gls_buzzsaw_yellow`) | self | `((!((_player getVariable ['GLS_buzzsaw_color', '']) != '') && {'yellow' in ([_player] call GLS_fnc_buzzsawColors)})) && {['buzzsaw', 'yellow'] call GLS_fnc_illu` | `[_player, 'yellow'] call GLS_fnc_buzzsawStart` |
| Stop Buzzsaw (`gls_buzzsawstop`) | self | `(_player getVariable ['GLS_buzzsaw_color', '']) != ''` | `[_player] call GLS_fnc_buzzsawStop` |
| Drop Blue Chemlight (`gls_dropchemlight_blue`) | self | `['dropChem', 'blue'] call GLS_fnc_illumAllowed` | `[_player, 'blue'] call GLS_fnc_chemlightDrop` |
| Drop Green Chemlight (`gls_dropchemlight_green`) | self | `['dropChem', 'green'] call GLS_fnc_illumAllowed` | `[_player, 'green'] call GLS_fnc_chemlightDrop` |
| Drop Red Chemlight (`gls_dropchemlight_red`) | self | `['dropChem', 'red'] call GLS_fnc_illumAllowed` | `[_player, 'red'] call GLS_fnc_chemlightDrop` |
| Green Pen Flare (`gls_penflare_green`) | self | `['penFlare', 'green'] call GLS_fnc_illumAllowed` | `[_player, 'green'] call GLS_fnc_penFlareFire` |
| Red Pen Flare (`gls_penflare_red`) | self | `['penFlare', 'red'] call GLS_fnc_illumAllowed` | `[_player, 'red'] call GLS_fnc_penFlareFire` |
| White Pen Flare (`gls_penflare_white`) | self | `['penFlare', 'white'] call GLS_fnc_illumAllowed` | `[_player, 'white'] call GLS_fnc_penFlareFire` |
| Alarm Gong (`ACE_MainActions`) | object/unit | `true` | `[_player, getText (configOf _target >> 'gls_audibleDevice'), 'single', _target] call GLS_fnc_audibleSignal` |
| Sound the Alarm (`gls_gong_alarm`) | object/unit | `[_player, getText (configOf _target >> 'gls_audibleDevice')] call GLS_fnc_audibleCan` | `[_player, getText (configOf _target >> 'gls_audibleDevice'), 'alarm', _target] call GLS_fnc_audibleSignal` |
| Strike Once (`gls_gong_single`) | object/unit | `[_player, getText (configOf _target >> 'gls_audibleDevice')] call GLS_fnc_audibleCan` | `[_player, getText (configOf _target >> 'gls_audibleDevice'), 'single', _target] call GLS_fnc_audibleSignal` |
| Strike Three Times (`gls_gong_three`) | object/unit | `[_player, getText (configOf _target >> 'gls_audibleDevice')] call GLS_fnc_audibleCan` | `[_player, getText (configOf _target >> 'gls_audibleDevice'), 'three', _target] call GLS_fnc_audibleSignal` |
| VS-17 Panel (`ACE_MainActions`) | object/unit | `[_target, _player] call GLS_fnc_vs17CanInteract` | `['gls_vs17_flip', [_target, _player]] call CBA_fnc_serverEvent` |
| Flip Panel (`gls_vs17_flip`) | object/unit | `[_target, _player] call GLS_fnc_vs17CanInteract` | `['gls_vs17_flip', [_target, _player]] call CBA_fnc_serverEvent` |
| Fold and Stow (`gls_vs17_stow`) | object/unit | `[_target, _player] call GLS_fnc_vs17CanInteract` | `[_target, _player] call GLS_fnc_vs17RequestPickup` |
| VS-17 Panel (`ACE_MainActions`) | object/unit | `[_target, _player] call GLS_fnc_vs17CanInteract` | `[_target, _player] call GLS_fnc_vs17RequestPickup` |
| Take Panel (`gls_vs17_take`) | object/unit | `[_target, _player] call GLS_fnc_vs17CanInteract` | `[_target, _player] call GLS_fnc_vs17RequestPickup` |


---

## gls_medical

| Entry | Menu | Shown when | Runs |
|---|---|---|---|
| Light Their Smoke (`ACE_MainActions`) | object/unit | `([_target, _player] call GLS_fnc_viceCanLight)` | `[_player, _target] call GLS_fnc_viceLightOther` |
| Light Their Smoke (`gls_vice_lightother`) | object/unit | `([_target, _player] call GLS_fnc_viceCanLight)` | `[_player, _target] call GLS_fnc_viceLightOther` |
| Vices (`ACE_Equipment`) | self | `([_player] call GLS_fnc_viceCan)` | `` |
| Vices (`gls_vice`) | self | `([_player] call GLS_fnc_viceCan)` | `` |


---

## gls_recondo

| Entry | Menu | Shown when | Runs |
|---|---|---|---|
| Stop and Listen (`gls_listen_start`) | self | `(GLS_listen_action in [0, 2]) && {[_player] call GLS_fnc_listenCan}` | `[true] call GLS_fnc_listenToggle` |
| Stop Listening (`gls_listen_stop`) | self | `(GLS_listen_action in [0, 2]) && {missionNamespace getVariable ['GLS_SL_active', false]}` | `[false] call GLS_fnc_listenToggle` |


---

## gls_cbrn

| Entry | Menu | Shown when | Runs |
|---|---|---|---|
| Emplace SADM (`ACE_Equipment`) | self | `(backpack _player == 'gls_sadm_pack') && {isNull objectParent _player}` | `[objNull, 'deploy'] call GLS_fnc_sadmAction` |
| Emplace ATOM Marker (`gls_atom_place`) | self | `('gls_atom_marker' in (magazines _player)) && {isNull objectParent _player}` | `call GLS_fnc_atomPlace` |
| Decontaminate (`gls_decon`) | self | `((_player getVariable ['GLS_rad_contam', 0]) > 0) && {isNull objectParent _player}` | `` |
| Radiac (`gls_rad`) | self | `(((items _player) arrayIntersect ['gls_im93', 'gls_pdr27', 'gls_im174']) isNotEqualTo [])` | `` |
| Emplace SADM (`gls_sadm_deploy`) | self | `(backpack _player == 'gls_sadm_pack') && {isNull objectParent _player}` | `[objNull, 'deploy'] call GLS_fnc_sadmAction` |
| Brush Off Fallout (`gls_decon_brush`) | self | `true` | `['brush'] call GLS_fnc_radDecon` |
| Wash Down (water) (`gls_decon_wash`) | self | `((items _player) findIf {_x in ['ACE_Canteen', 'ACE_Canteen_Half', 'ACE_WaterBottle', 'ACE_WaterBottle_Half']}) >= 0` | `['wash'] call GLS_fnc_radDecon` |
| IM-174: Switch Off (`gls_im174_off`) | self | `GLS_rad_meter == 'im174'` | `['toggle', 'im174'] call GLS_fnc_radMeter` |
| IM-174: Switch On (`gls_im174_on`) | self | `('gls_im174' in (items _player)) && {GLS_rad_meter != 'im174'}` | `['toggle', 'im174'] call GLS_fnc_radMeter` |
| IM-93: Read Dosimeter (`gls_im93_read`) | self | `'gls_im93' in (items _player)` | `['read'] call GLS_fnc_radDosimeter` |
| IM-93: Charge to Zero (`gls_im93_zero`) | self | `always` | `['zero'] call GLS_fnc_radDosimeter` |
| AN/PDR-27: Switch Off (`gls_pdr27_off`) | self | `GLS_rad_meter == 'pdr27'` | `` |
| AN/PDR-27: Switch On (`gls_pdr27_on`) | self | `('gls_pdr27' in (items _player)) && {GLS_rad_meter != 'pdr27'}` | `['toggle', 'pdr27'] call GLS_fnc_radMeter` |
| AN/PDR-27: Range X0.1 (`gls_pdr27_r0`) | self | `(GLS_rad_meter == 'pdr27') && {GLS_rad_range != 0}` | `['range', 0] call GLS_fnc_radMeter` |
| AN/PDR-27: Range X1 (`gls_pdr27_r1`) | self | `(GLS_rad_meter == 'pdr27') && {GLS_rad_range != 1}` | `['range', 1] call GLS_fnc_radMeter` |
| AN/PDR-27: Range X10 (`gls_pdr27_r2`) | self | `(GLS_rad_meter == 'pdr27') && {GLS_rad_range != 2}` | `['range', 2] call GLS_fnc_radMeter` |
| AN/PDR-27: Range X100 (`gls_pdr27_r3`) | self | `(GLS_rad_meter == 'pdr27') && {GLS_rad_range != 3}` | `['range', 3] call GLS_fnc_radMeter` |
| SADM (`ACE_MainActions`) | object/unit | `true` | `['open', _target] call GLS_fnc_sadmPanel` |
| Dig In (`gls_sadm_bury`) | object/unit | `[_target, _player, 'bury'] call GLS_fnc_sadmCan` | `[_target, 'bury'] call GLS_fnc_sadmAction` |
| Read Timer (`gls_sadm_check`) | object/unit | `[_target, _player, 'check'] call GLS_fnc_sadmCan` | `['check', _target] call GLS_fnc_sadmPanel` |
| Dig Out (`gls_sadm_dig`) | object/unit | `[_target, _player, 'dig'] call GLS_fnc_sadmCan` | `[_target, 'dig'] call GLS_fnc_sadmAction` |
| Pack into H-912 (`gls_sadm_pack`) | object/unit | `[_target, _player, 'pack'] call GLS_fnc_sadmCan` | `[_target, 'pack'] call GLS_fnc_sadmAction` |
| Open Control Panel (`gls_sadm_panel`) | object/unit | `[_target, _player, 'panel'] call GLS_fnc_sadmCan` | `['open', _target] call GLS_fnc_sadmPanel` |
| Cut Firing Circuit (no code) (`gls_sadm_tamper`) | object/unit | `[_target, _player, 'tamper'] call GLS_fnc_sadmCan` | `[_target, 'tamper'] call GLS_fnc_sadmAction` |
| ATOM Marker (`ACE_MainActions`) | object/unit | `true` | `['GLS_atomReq', ['remove', _player, [_target]]] call CBA_fnc_serverEvent` |
| Pull Up Marker (`gls_atom_remove`) | object/unit | `isNull attachedTo _target` | `['GLS_atomReq', ['remove', _player, [_target]]] call CBA_fnc_serverEvent` |


---

## gls_landnav

| Entry | Menu | Shown when | Runs |
|---|---|---|---|
| Pace Count (`gls_pacecount`) | self | `true` | `` |
| Check Beads (`gls_beadscheck`) | self | `[_player] call GLS_fnc_hasBeads` | `[_player] call GLS_fnc_beadsCheck` |
| Continue Counting (`gls_beadscontinue`) | self | `(missionNamespace getVariable ['GLS_beads_state', 'off']) == 'stopped'` | `[_player, 'continue'] call GLS_fnc_beadsSetState` |
| Check Distance (`gls_beadsdistance`) | self | `(missionNamespace getVariable ['GLS_beads_state', 'off']) != 'off'` | `[_player] call GLS_fnc_beadsDistance` |
| Reset Count (`gls_beadsreset`) | self | `(missionNamespace getVariable ['GLS_beads_state', 'off']) != 'off'` | `[_player] call GLS_fnc_beadsReset` |
| Start Counting (`gls_beadsstart`) | self | `(missionNamespace getVariable ['GLS_beads_state', 'off']) == 'off'` | `[_player, 'start'] call GLS_fnc_beadsSetState` |
| Stop Counting (`gls_beadsstop`) | self | `(missionNamespace getVariable ['GLS_beads_state', 'off']) == 'running'` | `[_player, 'stop'] call GLS_fnc_beadsSetState` |
| Tally Counter (`gls_tally`) | self, under Pace Count | `['can'] call GLS_fnc_tallyUse` | `['look'] call GLS_fnc_tallyUse` |
| Click (`gls_tally_click`) | self, under Tally Counter | `true` | `['click'] call GLS_fnc_tallyUse` |
| Look (`gls_tally_look`) | self, under Tally Counter | `true` | `['look'] call GLS_fnc_tallyUse` |
| Reset (Knob) (`gls_tally_reset`) | self, under Tally Counter | `(missionNamespace getVariable ['GLS_ln_tallyN', 0]) > 0` | `['reset'] call GLS_fnc_tallyUse` |


---

## gls_armory

| Entry | Menu | Shown when | Runs |
|---|---|---|---|
| Interactions (`ACE_MainActions`) | object/unit | `true` | `[_target, _player] call GLS_fnc_armClearWeapon` |
| Clear Weapon (`gls_arm_clear`) | object/unit | `currentWeapon _player != '' && {isNull objectParent _player}` | `[_target, _player] call GLS_fnc_armClearWeapon` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `_player action ['Gear', _target]` |
| Storage (Admin) (`gls_arm_admin`) | object/unit | `[_player] call GLS_fnc_armIsAdmin` | `` |
| Close Doors (`gls_arm_doorClose`) | object/unit | `(_target animationSourcePhase getText (configOf _target >> 'gls_arm_doorSrc')) >= 0.5` | `[_target, 0] call GLS_fnc_armDoor` |
| Open Doors (`gls_arm_doorOpen`) | object/unit | `(_target animationSourcePhase getText (configOf _target >> 'gls_arm_doorSrc')) < 0.5` | `[_target, 1] call GLS_fnc_armDoor` |
| Open (`gls_arm_open`) | object/unit | `isNull attachedTo _target` | `_player action ['Gear', _target]` |
| Export to Clipboard (`gls_arm_export`) | object/unit | `true` | `['gls_arm_export', [_target, _player]] call CBA_fnc_serverEvent` |
| Import from Text (`gls_arm_import`) | object/unit | `true` | `['open', _target] call GLS_fnc_armImportDialog` |
| Save Now (`gls_arm_saveNow`) | object/unit | `(_target getVariable ['gls_arm_pid', '']) != ''` | `['gls_arm_saveNow', [_target, _player]] call CBA_fnc_serverEvent` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `_player action ['Gear', _target]` |
| Storage (Admin) (`gls_arm_admin`) | object/unit | `[_player] call GLS_fnc_armIsAdmin` | `` |
| Edit Name Plate (`gls_arm_editLabel`) | object/unit | `true` | `[_target] call GLS_fnc_armLabelDialog` |
| Open (`gls_arm_open`) | object/unit | `isNull attachedTo _target` | `_player action ['Gear', _target]` |
| Export to Clipboard (`gls_arm_export`) | object/unit | `true` | `['gls_arm_export', [_target, _player]] call CBA_fnc_serverEvent` |
| Import from Text (`gls_arm_import`) | object/unit | `true` | `['open', _target] call GLS_fnc_armImportDialog` |
| Save Now (`gls_arm_saveNow`) | object/unit | `(_target getVariable ['gls_arm_pid', '']) != ''` | `['gls_arm_saveNow', [_target, _player]] call CBA_fnc_serverEvent` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `_player action ['Gear', _target]` |
| Storage (Admin) (`gls_arm_admin`) | object/unit | `[_player] call GLS_fnc_armIsAdmin` | `` |
| Close Doors (`gls_arm_doorClose`) | object/unit | `(_target animationSourcePhase getText (configOf _target >> 'gls_arm_doorSrc')) >= 0.5` | `[_target, 0] call GLS_fnc_armDoor` |
| Open Doors (`gls_arm_doorOpen`) | object/unit | `(_target animationSourcePhase getText (configOf _target >> 'gls_arm_doorSrc')) < 0.5` | `[_target, 1] call GLS_fnc_armDoor` |
| Edit Name Plate (`gls_arm_editLabel`) | object/unit | `true` | `[_target] call GLS_fnc_armLabelDialog` |
| Open (`gls_arm_open`) | object/unit | `isNull attachedTo _target` | `_player action ['Gear', _target]` |
| Export to Clipboard (`gls_arm_export`) | object/unit | `true` | `['gls_arm_export', [_target, _player]] call CBA_fnc_serverEvent` |
| Import from Text (`gls_arm_import`) | object/unit | `true` | `['open', _target] call GLS_fnc_armImportDialog` |
| Save Now (`gls_arm_saveNow`) | object/unit | `(_target getVariable ['gls_arm_pid', '']) != ''` | `['gls_arm_saveNow', [_target, _player]] call CBA_fnc_serverEvent` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `_player action ['Gear', _target]` |
| Storage (Admin) (`gls_arm_admin`) | object/unit | `[_player] call GLS_fnc_armIsAdmin` | `` |
| Open (`gls_arm_open`) | object/unit | `isNull attachedTo _target` | `_player action ['Gear', _target]` |
| Export to Clipboard (`gls_arm_export`) | object/unit | `true` | `['gls_arm_export', [_target, _player]] call CBA_fnc_serverEvent` |
| Import from Text (`gls_arm_import`) | object/unit | `true` | `['open', _target] call GLS_fnc_armImportDialog` |
| Save Now (`gls_arm_saveNow`) | object/unit | `(_target getVariable ['gls_arm_pid', '']) != ''` | `['gls_arm_saveNow', [_target, _player]] call CBA_fnc_serverEvent` |
| Interactions (`ACE_MainActions`) | object/unit | `true` | `_player action ['Gear', _target]` |
| Storage (Admin) (`gls_arm_admin`) | object/unit | `[_player] call GLS_fnc_armIsAdmin` | `` |
| Open (`gls_arm_open`) | object/unit | `isNull attachedTo _target` | `_player action ['Gear', _target]` |
| Export to Clipboard (`gls_arm_export`) | object/unit | `true` | `['gls_arm_export', [_target, _player]] call CBA_fnc_serverEvent` |
| Import from Text (`gls_arm_import`) | object/unit | `true` | `['open', _target] call GLS_fnc_armImportDialog` |
| Save Now (`gls_arm_saveNow`) | object/unit | `(_target getVariable ['gls_arm_pid', '']) != ''` | `['gls_arm_saveNow', [_target, _player]] call CBA_fnc_serverEvent` |


---

## gls_support

| Entry | Menu | Shown when | Runs |
|---|---|---|---|
| Lift Off (`gls_support_lift`) | self | `((vehicle _player) getVariable ['gls_support_trWait', false])` | `['GLS_support_srv', ['trgo', [_player, vehicle _player]]] call CBA_fnc_serverEvent` |
| Radio Support (`gls_support_open`) | self | `([_player] call GLS_fnc_supportCanUse)` | `[] call GLS_fnc_supportOpen` |
| Release Controls (`gls_support_rcRelease`) | self | `((missionNamespace getVariable ['GLS_support_rc', []]) isNotEqualTo [])` | `['release'] call GLS_fnc_supportRC` |
| Pull Ripcord (`gls_support_ripcord`) | self | `(_player getVariable ['gls_support_freefall', false])` | `[_player, 'open'] call GLS_fnc_supportJump` |
| Talk To The Pilot (`gls_support_taxi`) | self | `[_player] call GLS_fnc_supportTaxiCan` | `[true] call GLS_fnc_supportOpen` |
| Wrong Signal, Disregard (`gls_support_trNo`) | self | `((group _player) getVariable ['gls_support_trConfirm', []]) isNotEqualTo []` | `['GLS_support_srv', ['trans', [_player, ((group _player) getVariable ['gls_support_trConfirm', ['']]) select 0, 'no']]] call CBA_fnc_serverEvent` |
| Confirm Signal (`gls_support_trYes`) | self | `((group _player) getVariable ['gls_support_trConfirm', []]) isNotEqualTo []` | `['GLS_support_srv', ['trans', [_player, ((group _player) getVariable ['gls_support_trConfirm', ['']]) select 0, 'yes']]] call CBA_fnc_serverEvent` |


---

## gls_travel

| Entry | Menu | Shown when | Runs |
|---|---|---|---|
| Fast Travel (`gls_foot_travel`) | self | `[_player] call GLS_fnc_footCan` | `[] call GLS_fnc_footSelect` |

---

## gls_mountain

| Entry | Menu | Shown when | Runs |
|---|---|---|---|
| Rope (`ACE_Equipment` > `gls_mountain`) | self | `[_player, 'menu'] call GLS_fnc_mountainCan` | `` |
| Fast Rope (`gls_mountain_heli`) | self | in a helicopter, not pilot / copilot | `[_player, 'heli'] call GLS_fnc_mountainDo` |
| Rig Rope / Hang Cargo Net | self | near an empty anchor, rope / net in kit (setting) | `[_player, 'rig' / 'net'] call GLS_fnc_mountainDo` |
| Rig Rope Here / Hang Cargo Net Here | self | facing a building (or terrain) edge or a parapet up to 1.6 m, setting Rig at Any Edge | `[_player, 'edge' / 'edgeNet'] call GLS_fnc_mountainDo` |
| Rappel / Grab Rope | self | at the top / bottom of a free rigged rope | `[_player, 'rappel' / 'climb'] call GLS_fnc_mountainDo` |
| Reach for Rope | self | a free rope passing within 2.5 m, part way down, a way to it (window, balcony) | `[_player, 'reach'] call GLS_fnc_mountainDo` |
| Recover Rope / Recover Cargo Net | self | at a rigged anchor nobody is on | `[_player, 'recover' / 'recoverNet'] call GLS_fnc_mountainDo` |
| Weapon Ready / Weapon Stowed | self | on a rope, Allow Tactical Mode | `[_player, 'tacOn' / 'tacOff'] call GLS_fnc_mountainDo` |
| Get Off Rope | self | on a rope, near its top | `[_player, 'off'] call GLS_fnc_mountainDo` |
| Rope actions on each eyebolt | object | same conditions, per anchor point | `GLS_fnc_mountainCanAt` / `GLS_fnc_mountainDoAt` |

Not ACE: **Step In** is a plain action (amber, priority 10, center-screen prompt) added while riding and shown only
when an opening with a floor behind it is found (`GLS_fnc_mountainOpening`).

---

## gls_fishing

| Entry | Menu | Shown when | Runs |
|---|---|---|---|
| Fish (`gls_fish_cast`) | self > Equipment | carrying a rod, not fishing, Interaction setting includes ACE | `['action'] call GLS_fnc_fishKey` (also the Fish key, default Shift+F) |
| Reel In (`gls_fish_reel`) | self > Equipment | while the float is out; during a bite it hooks | `['action'] call GLS_fnc_fishKey` |
| Put Down Fish (`gls_fish_put`) | self > Equipment | carrying a fish | one child per carried fish: `GLS_fnc_fishPutMenu` |
| Make a Fishing Pole (`gls_fish_pole`) | self > Equipment | allowed (CBA or the Fish Population module) and no rod carried | `[_player] call GLS_fnc_fishPole` (30 s progress bar) |
| Take Fish | object (fish lying on the ground) | always | `GLS_fnc_fishTake` |
| Read (`gls_book_read`) | object (the field guide on a table) | GLS Props loaded | `GLS_fnc_bookOpen` |

## gls_sustain

| Entry | Menu | Shown when | Runs |
|---|---|---|---|
| Eat (`gls_sustain_eat`) | self > Equipment | carrying food | one child per food |
| Food Boost (`gls_sustain_status`) | self > Equipment | a boost or sickness running, no food carried | status line |
| Drink (`gls_sustain_drink`) | self > Equipment | a water container with water | `[_player, true] call GLS_fnc_waterSip` |
| Pour Water (`gls_sustain_pour`) | self > Equipment | water in one container, room in another | the Pour Water game |
| Beverages (`gls_sustain_bev`) | self > Equipment | carrying a drink | one child per drink |
| Clean Fish (`gls_sustain_clean`) | self > Equipment | carrying a fish | one child per fish |
| Forage (`gls_sustain_forage`) | self > Equipment | foraging allowed here | `GLS_fnc_forage` |
| Build a Campfire (`gls_sustain_campfire_build`) | self > Equipment | Flint and Steel carried, or Build Without Flint on | placement preview, `GLS_fnc_campPlace` |
| Set Up Portable Grill (`gls_sustain_burner_setup`) | self > Equipment | packed grill carried | placement preview, `GLS_fnc_campPlace` |
| Cook (`gls_sustain_cook`) | object (every GLS cooker, vanilla campfires, Extra Fire Classes) | always, lit or not | the cooking window (has its own LIGHT FIRE / PUT OUT button) |
| Light the Fire / Put Out the Fire | object (GLS cookers) | unlit / lit | server event `gls_sustain_grillReq` |
| Light the Burner / Turn Off the Burner | object (tabletop propane grill) | unlit / lit | server event `gls_sustain_grillReq` |
| Open the Lid / Close the Lid | object (square grill, tabletop grill) | lid closed / open | `animateSource` |
| Pack Up the Grill (`gls_sustain_pack`) | object (tabletop grill) | off and nothing on it | `GLS_fnc_campPack` |
| Scatter the Fire (`gls_sustain_scatter`) | object (campfire) | built by a player | server event `gls_sustain_campReq` |
| Clean Fish | object (fish lying on the ground, gls_fishing) | always | `GLS_fnc_fishCleanObj` |
| Skin and Butcher / Pluck and Butcher | object (dead animal, added when the ACE menu opens) | dead game animal not yet butchered, Hunting on | `GLS_fnc_huntSkin` |
| Water > Fill Canteens / Drink / Check Water | object (ACE water sources, Lister bag, water can, map wells; added when the ACE menu opens) | a water source with water | `GLS_fnc_waterFill`, `GLS_fnc_waterDrinkSource` |

---

## gls_headlamp

| Entry | Menu | Shown when | Runs |
|---|---|---|---|
| Light: Turn On (`gls_headlamp_on`) | self > Equipment | a headlamp or chest flashlight worn (face or NVG slot), off | `[_player, 'toggle'] call GLS_fnc_headlampSwitch` |
| Light: Turn Off (`gls_headlamp_off`) | self > Equipment | lit | `[_player, 'off'] call GLS_fnc_headlampSwitch` |
| Light: Switch to White (`gls_headlamp_white`) | self > Equipment | lit red | `[_player, 'color'] call GLS_fnc_headlampSwitch` |
| Light: Switch to Red (`gls_headlamp_red`) | self > Equipment | lit white | `[_player, 'color'] call GLS_fnc_headlampSwitch` |

Keybinds (Configure Addons > GLS Headlamp): **N** on / off (shared with night vision), **Shift+N** red / white.
