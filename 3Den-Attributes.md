# Eden object attributes

Attributes GLS objects add to the Eden editor's object panel (double-click the object). Each one writes a
variable on the object, so a mission script can set the same value with `setVariable` before the object
initialises.


---

## gls_props


### `AttributeCategories`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Nightingale Equipped | `gls_nightingale` | Checkbox | `false` | Helicopters only: the crew can drop Nightingale devices (ACE Self > Drop Nightingale). Count and cooldown: Addon Options > GLS Props > Nightingale. |

### `Attributes`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Traffic | `gls_air_traffic` |  | `2` | Which aircraft use this route. |
| Document | `gls_book_pick` | Combo | `''` | Which document this holds. Books the mission itself defines are not in this list - type the id in Document (custom) instead. |
| Document (custom) | `gls_book_custom` | Edit | `''` | Book id from the mission's description.ext. Wins over the dropdown whenever it is filled in. |
| Fill: Cocaine (kilos) | `gls_contra_f_kilo` | Checkbox | `true` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Heroin (bricks) | `gls_contra_f_heroin` | Checkbox | `false` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Opium (blocks) | `gls_contra_f_opium` | Checkbox | `false` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Count | `gls_contra_f_count` | Edit | `0` | How many items in total. 0 = full (18). |
| Fill: Cocaine (kilos) | `gls_contra_f_kilo` | Checkbox | `true` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Heroin (bricks) | `gls_contra_f_heroin` | Checkbox | `false` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Opium (blocks) | `gls_contra_f_opium` | Checkbox | `false` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Count | `gls_contra_f_count` | Edit | `0` | How many items in total. 0 = full (18). |
| Fill: US Dollars | `gls_contra_f_usd` | Checkbox | `true` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Euros | `gls_contra_f_eur` | Checkbox | `false` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Colombian Pesos | `gls_contra_f_cop` | Checkbox | `false` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Russian Rubles | `gls_contra_f_rub` | Checkbox | `false` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Chinese Yuan | `gls_contra_f_cny` | Checkbox | `false` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Swiss Francs | `gls_contra_f_chf` | Checkbox | `false` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Military Payment Certificates | `gls_contra_f_mpc` | Checkbox | `false` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Gold Bars (1 kg) | `gls_contra_f_gold` | Checkbox | `false` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Bricks instead of stacks | `gls_contra_f_bricks` | Checkbox | `false` | Cash goes in as shrink-wrapped bricks (ten stacks each) instead of single stacks. |
| Fill: Count | `gls_contra_f_count` | Edit | `0` | How many items in total. 0 = full (16). |
| Fill: US Dollars | `gls_contra_f_usd` | Checkbox | `true` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Euros | `gls_contra_f_eur` | Checkbox | `false` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Colombian Pesos | `gls_contra_f_cop` | Checkbox | `false` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Russian Rubles | `gls_contra_f_rub` | Checkbox | `false` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Chinese Yuan | `gls_contra_f_cny` | Checkbox | `false` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Swiss Francs | `gls_contra_f_chf` | Checkbox | `false` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Military Payment Certificates | `gls_contra_f_mpc` | Checkbox | `false` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Gold Bars (1 kg) | `gls_contra_f_gold` | Checkbox | `false` | Fills the case at mission start. Ticked types share the case evenly. Leave every box at its default to keep the Eden inventory instead. |
| Fill: Bricks instead of stacks | `gls_contra_f_bricks` | Checkbox | `false` | Cash goes in as shrink-wrapped bricks (ten stacks each) instead of single stacks. |
| Fill: Count | `gls_contra_f_count` | Edit | `0` | How many items in total. 0 = full (16). |
| Keep Level | `gls_furn_level` | Checkbox | `true` | Stands upright on slopes (heading kept), so the decks stay flat. |
| Finish | `gls_furn_finish` | Combo | `0` | Wood stain / paint / color of this piece. |
| Finish | `gls_furn_finish` | Combo | `0` | Wood stain / paint / color of this piece. |
| Finish | `gls_furn_finish` | Combo | `0` | Wood stain / paint / color of this piece. |
| Finish | `gls_furn_finish` | Combo | `0` | Wood stain / paint / color of this piece. |
| Finish | `gls_furn_finish` | Combo | `0` | Wood stain / paint / color of this piece. |
| Finish | `gls_furn_finish` | Combo | `0` | Wood stain / paint / color of this piece. |
| Finish | `gls_furn_finish` | Combo | `0` | Wood stain / paint / color of this piece. |
| Finish | `gls_furn_finish` | Combo | `0` | Wood stain / paint / color of this piece. |
| Book Set | `gls_furn_books` | Combo | `0` | Which books fill the shelves. |
| Fill | `gls_furn_fill` | Combo | `4` | How full the shelves are. |
| Finish | `gls_furn_finish` | Combo | `0` | Wood stain / paint / color of this piece. |
| Book Set | `gls_furn_books` | Combo | `0` | Which books fill the shelves. |
| Fill | `gls_furn_fill` | Combo | `4` | How full the shelves are. |
| Finish | `gls_furn_finish` | Combo | `0` | Wood stain / paint / color of this piece. |
| Book Set | `gls_furn_books` | Combo | `0` | Which books fill the shelves. |
| Fill | `gls_furn_fill` | Combo | `4` | How full the shelves are. |
| Finish | `gls_furn_finish` | Combo | `0` | Wood stain / paint / color of this piece. |
| Book Set | `gls_furn_books` | Combo | `0` | Which books fill the shelves. |
| Fill | `gls_furn_fill` | Combo | `4` | How full the shelves are. |
| Open at Start | `gls_furn_door_open` | Checkbox | `false` | The bookshelf door starts the mission open. |
| Locked | `gls_furn_door_locked` | Checkbox | `false` | Nobody can pull the book: the door stays shut until unlocked by script (gls_furn_door_locked). |
| Finish | `gls_furn_finish` | Combo | `0` | Wood stain / paint / color of this piece. |
| Book Set | `gls_furn_books` | Combo | `0` | Which books fill the shelves. |
| Fill | `gls_furn_fill` | Combo | `4` | How full the shelves are. |
| Open at Start | `gls_furn_door_open` | Checkbox | `false` | The bookshelf door starts the mission open. |
| Locked | `gls_furn_door_locked` | Checkbox | `false` | Nobody can pull the book: the door stays shut until unlocked by script (gls_furn_door_locked). |
| Finish | `gls_furn_finish` | Combo | `0` | Wood stain / paint / color of this piece. |
| Finish | `gls_furn_finish` | Combo | `0` | Wood stain / paint / color of this piece. |
| Finish | `gls_furn_finish` | Combo | `0` | Wood stain / paint / color of this piece. |


---

## gls_signals


### `Attributes`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Side: BLUFOR | `gls_aisig_west` |  | `false` | Every AI-led BLUFOR group (Eden, Zeus or script spawned, for the whole mission) gets the devices below. |
| Side: OPFOR | `gls_aisig_east` |  | `true` | Every AI-led OPFOR group (Eden, Zeus or script spawned, for the whole mission) gets the devices below. |
| Side: Independent | `gls_aisig_guer` |  | `false` | Every AI-led Independent group (Eden, Zeus or script spawned, for the whole mission) gets the devices below. |
| Side: Civilian | `gls_aisig_civ` |  | `false` | Every AI-led Civilian group (Eden, Zeus or script spawned, for the whole mission) gets the devices below. |
| Device: Bugle | `gls_aisig_bugle` |  | `true` | Group leaders carry a bugle (rolled against the chance below). |
| Device: Pea Whistle | `gls_aisig_whistle` |  | `true` | Group leaders carry a pea whistle (rolled against the chance below). |
| Device: Bamboo Clappers | `gls_aisig_clappers` |  | `false` | Group leaders carry a bamboo clappers (rolled against the chance below). |
| Device: Lip Whistle | `gls_aisig_lipwhistle` |  | `false` | Group leaders carry a lip whistle (rolled against the chance below). |
| Device: Cricket | `gls_aisig_cricket` |  | `false` | Group leaders carry a cricket (rolled against the chance below). |
| Chance (%) | `gls_aisig_chance` |  | `100` | Chance per group leader for each checked device (0-100). 100 = every leader. |
| Keep Level | `gls_gong_level` | Checkbox | `true` | Stand upright whatever the slope (posts and feet reach 0.3 m into the ground). |


---

## gls_medical


### `Attributes`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Side: BLUFOR | `gls_vice_west` |  | `true` | BLUFOR AI may carry cigarettes and light up when idle. |
| Side: OPFOR | `gls_vice_east` |  | `true` | OPFOR AI may carry cigarettes and light up when idle. |
| Side: Independent | `gls_vice_guer` |  | `true` | Independent AI may carry cigarettes and light up when idle. |
| Side: Civilian | `gls_vice_civ` |  | `true` | Civilian AI may carry cigarettes and light up when idle. |
| Radius (m) | `gls_vice_radius` |  | `0` | Only AI within this distance of the module carry cigarettes and light up. 0 = the whole map. |
| Carries Cigarettes (%) | `gls_vice_carry` |  | `-1` | Chance that a unit carries a pack and a light (0-100). -1 = the CBA setting (GLS Medical > Vices: AI). |
| Pack Classes | `gls_vice_packs` |  | `''` | Cigarette pack classnames the AI are given at random, separated by commas (e.g. gls_cigs_marlbury_20, gls_cigs_kold_5, gls_cigar_cuban). Empty = the CBA setting, and when that is empty too, any loaded |


---

## gls_cbrn


### `Attributes`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Combination | `gls_sadm_code` | Edit | `''` | Arming / disarming code. Empty = CBA default combination (GLS CBRN > SADM). |
| Yield | `gls_sadm_tons` | Combo | `-1` | Fixed yield of this device. Default = CBA setting. The (custom) write-in below wins when filled. |
| Wrong codes before lockout | `gls_sadm_lockout` | Edit | `''` | Empty = CBA setting. 0 = unlimited tries. |
| Start dug in | `gls_sadm_buried` | Checkbox | `false` | Shallow buried: bigger crater and fallout, far less flash, heat and blast. |
| Armed at start (min) | `gls_sadm_timer` | Edit | `''` | Timer running from mission start, in minutes. Empty or 0 = SAFE. |
| Keep Level | `gls_sadm_level` | Checkbox | `true` | Stand upright whatever the slope (the base reaches 8 cm into the ground). |
| Yield (custom, tons) | `gls_sadm_tonsCustom` | Edit | `''` | Write-in yield in tons. Wins over the dropdown when filled. |
| Back: dose rate | `gls_atom_l1` | Edit | `''` | First back line, e.g. 45 R/HR. Commas, quotes and brackets are removed. |
| Back: date-time group | `gls_atom_l2` |  | `` | Second back line, e.g. 271430 OCT 66. |
| Keep Level | `gls_atom_level` | Checkbox | `true` | Stand upright whatever the slope (the stake reaches 0.3 m into the ground). |
| Mode | `gls_modulesadm_mode` |  | `0` | Detonate: synced device is armed with the delay, else a burst at the module after the delay. Aftermath only: crater, flattened area and fallout as if it happened hours ago. |
| Yield | `gls_modulesadm_tons` |  | `-1` | Default = CBA setting. The (custom) write-in below wins when filled. |
| Delay (s) | `gls_modulesadm_delay` |  | `'10'` | Seconds from activation to the burst (or the armed device's timer). |
| Dug in | `gls_modulesadm_buried` |  | `false` | Shallow buried burst (module burst only; a synced device keeps its own emplacement). |
| Aftermath: hours since burst | `gls_modulesadm_hours` |  | `'1'` | Fallout has decayed by t^-1.2 for this long. |
| Fallout toward (deg) | `gls_modulesadm_winddir` |  | `'-1'` | Direction the fallout drifts to. -1 = live wind. |
| Wind speed (m/s) | `gls_modulesadm_windspeed` |  | `'-1'` | Fallout drift speed and plume length. -1 = live wind. |
| Yield (custom, tons) | `gls_modulesadm_tonscustom` |  | `''` | Write-in yield in tons. Wins over the dropdown when filled. |


---

## gls_landnav


### `Attributes`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Land Nav Station | `gls_ln_station` | Checkbox | `false` | This kit acts as the land navigation course station (setup, lanes, turn-in). |
| Sign Text | `gls_lnpoint_text` | Edit | `'1'` | Text on all three signs, e.g. a point number or letter code. |
| Font | `gls_lnpoint_font` | Combo | `'PuristaBold'` | Font for the sign text. |
| Sign Color 1 | `gls_lnpoint_bg` | Combo | `'#f2f2f2'` | Background color of the lower-right half (or the whole sign if Sign Color 2 is Same). |
| Sign Color 2 | `gls_lnpoint_bg2` | Combo | `''` | Background color of the upper-left half of the diagonal. |
| Text Color 1 | `gls_lnpoint_fg` | Combo | `'#111111'` | Text color on the lower-right half (or the whole sign). |
| Text Color 2 | `gls_lnpoint_fg2` | Combo | `''` | Text color on the upper-left half, for contrast against Sign Color 2. |
| Glow Tape | `gls_lnpoint_glow` | Combo | `0` | Luminous tape band around the post for night navigation. Off, or Dim to Bright. |
| Font (custom) | `gls_lnpoint_fontc` | Edit | `''` | Write-in value. Overrides the dropdown above when not empty. Engine font class name. |
| Sign Color 1 (custom) | `gls_lnpoint_bgc` | Edit | `''` | Write-in value. Overrides the dropdown above when not empty. Hex #RRGGBB. |
| Sign Color 2 (custom) | `gls_lnpoint_bg2c` | Edit | `''` | Write-in value. Overrides the dropdown above when not empty. Hex #RRGGBB. |
| Text Color 1 (custom) | `gls_lnpoint_fgc` | Edit | `''` | Write-in value. Overrides the dropdown above when not empty. Hex #RRGGBB. |
| Text Color 2 (custom) | `gls_lnpoint_fg2c` | Edit | `''` | Write-in value. Overrides the dropdown above when not empty. Hex #RRGGBB. |
| Glow Tape | `gls_sign_glow` | Combo | `0` | Luminous tape band around the post for night navigation. Off, or Dim to Bright. |
| Stake Text | `gls_stake_text` | Edit | `'START'` | Text on both plates, e.g. START or 100 M. Auto-sized. Commas, quotes and brackets are removed. |
| Text Size | `gls_stake_size` | Combo | `0` | Auto = largest that fits. Long text still shrinks to fit the plate. |
| Font | `gls_stake_font` | Combo | `'PuristaBold'` | Font for the stake text. |
| Plate Color | `gls_stake_bg` | Combo | `'#f2f2f2'` | Plate color. |
| Text Color | `gls_stake_fg` |  | `'#111111'` | Text color. |
| Glow Tape | `gls_stake_glow` | Combo | `0` | Luminous tape band around the post for night navigation. Off, or Dim to Bright. |
| Text Size (custom) | `gls_stake_sizec` | Edit | `''` | Write-in value. Overrides the dropdown above when not empty. Percent (75) or fraction (0.75). |
| Font (custom) | `gls_stake_fontc` | Edit | `''` | Write-in value. Overrides the dropdown above when not empty. Engine font class name. |
| Plate Color (custom) | `gls_stake_bgc` | Edit | `''` | Write-in value. Overrides the dropdown above when not empty. Hex #RRGGBB. |
| Text Color (custom) | `gls_stake_fgc` | Edit | `''` | Write-in value. Overrides the dropdown above when not empty. Hex #RRGGBB. |


---

## gls_armory


### `Attributes`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Persistent Storage ID | `gls_arm_pid` | Edit | `''` | Saves this container's contents on the server between missions. A container with the same ID in a later mission loads them. Empty = not saved. One container per ID per mission. |
| Keep Level | `gls_arm_level` | Checkbox | `true` | Stands upright on slopes (heading kept). |
| Persistent Storage ID | `gls_arm_pid` | Edit | `''` | Saves this container's contents on the server between missions. A container with the same ID in a later mission loads them. Empty = not saved. One container per ID per mission. |
| Persistent Storage ID | `gls_arm_pid` | Edit | `''` | Saves this container's contents on the server between missions. A container with the same ID in a later mission loads them. Empty = not saved. One container per ID per mission. |
| Keep Level | `gls_arm_level` | Checkbox | `true` | Stands upright on slopes (heading kept). |
| Persistent Storage ID | `gls_arm_pid` | Edit | `''` | Saves this container's contents on the server between missions. A container with the same ID in a later mission loads them. Empty = not saved. One container per ID per mission. |
| Name Plate | `gls_arm_label` | Edit | `''` | Text on the name plate. Empty hides it. Commas, quotes and brackets are removed. |
| Text Size | `gls_arm_lsize` | Combo | `0` | Text size. Auto = largest that fits. Long text still shrinks to fit the plate. |
| Font | `gls_arm_lfont` | Combo | `'PuristaBold'` | Font of the name plate. |
| Plate Color | `gls_arm_lbg` | Combo | `'#e2dbc4'` | Background color of the name plate. |
| Text Color | `gls_arm_lfg` | Combo | `'#1c1c1c'` | Color of the name plate text. |
| Keep Level | `gls_arm_level` | Checkbox | `true` | Stands upright on slopes (heading kept). |
| Text Size (custom) | `gls_arm_lsizec` | Edit | `''` | Write-in value. Overrides the dropdown above when not empty. Percent of the tallest text (e.g. 75) or a fraction (0.75). |
| Font (custom) | `gls_arm_lfontc` | Edit | `''` | Write-in value. Overrides the dropdown above when not empty. Engine font class name, e.g. EtelkaMonospaceProBold. |
| Plate Color (custom) | `gls_arm_lbgc` | Edit | `''` | Write-in value. Overrides the dropdown above when not empty. Hex #RRGGBB. |
| Text Color (custom) | `gls_arm_lfgc` | Edit | `''` | Write-in value. Overrides the dropdown above when not empty. Hex #RRGGBB. |
| Persistent Storage ID | `gls_arm_pid` | Edit | `'team'` | Saves this container's contents on the server between missions. A container with the same ID in a later mission loads them. Empty = not saved. One container per ID per mission. |
| Name Plate | `gls_arm_label` | Edit | `'TEAM LOCKER'` | Text on the name plate. Empty hides it. Commas, quotes and brackets are removed. |
| Text Size | `gls_arm_lsize` | Combo | `0` | Text size. Auto = largest that fits. Long text still shrinks to fit the plate. |
| Font | `gls_arm_lfont` | Combo | `'PuristaBold'` | Font of the name plate. |
| Plate Color | `gls_arm_lbg` | Combo | `'#343926'` | Background color of the name plate. |
| Text Color | `gls_arm_lfg` | Combo | `'#e6e2d0'` | Color of the name plate text. |
| Keep Level | `gls_arm_level` | Checkbox | `true` | Stands upright on slopes (heading kept). |
| Text Size (custom) | `gls_arm_lsizec` | Edit | `''` | Write-in value. Overrides the dropdown above when not empty. Percent of the tallest text (e.g. 75) or a fraction (0.75). |
| Font (custom) | `gls_arm_lfontc` | Edit | `''` | Write-in value. Overrides the dropdown above when not empty. Engine font class name, e.g. EtelkaMonospaceProBold. |
| Plate Color (custom) | `gls_arm_lbgc` | Edit | `''` | Write-in value. Overrides the dropdown above when not empty. Hex #RRGGBB. |
| Text Color (custom) | `gls_arm_lfgc` | Edit | `''` | Write-in value. Overrides the dropdown above when not empty. Hex #RRGGBB. |
| Keep Level | `gls_arm_level` | Checkbox | `true` | Stands upright on slopes (heading kept). |
| Type | `gls_bg_type` |  | `0` | House: 1 or 2 stories, living room, kitchen, bathroom and bedrooms, stairs in a hall, a gable roof. Apartment Block: up to 5 stories, a stair core at the front center with a 4 m entrance door, apartme |
| Stories | `gls_bg_stories` |  | `0` | Houses 1 or 2, apartment blocks 1 to 5 (2.64 m floor to floor). Random: a new roll each build (the Eden preview holds one fixed choice; the roll happens at mission start). |
| Footprint (House) | `gls_bg_shape` |  | `-1` | L / T: a main block across the back and a wing in front (the area is the overall size); their gable roofs meet in a valley. A rectangle more than 12 m deep both ways becomes an L (a gable spans 12 m a |
| Front Porch (House) | `gls_bg_porch` |  | `true` | A 4 x 2 m porch in front of the front door (the front row of the area), roofed on two posts; with 2 stories the porch roof is a balcony off the upper floor. |
| Outer Walls | `gls_bg_ext` |  | `-1` | Stucco: painted plaster over cinder block (stops rifle fire). Cinder block and plywood with a cinder block core stop rifle fire too; plywood doesn't. Random: a new roll each build (the Eden preview ho |
| Stucco Paint, Outside | `gls_bg_paint` |  | `-1` | Paint of stucco outer walls and gable ends (Random: a new one each build). |
| Stucco Paint, Inside | `gls_bg_paintin` |  | `-1` | Paint inside (the inner face of stucco outer walls, stucco inner walls). Random: a new roll each build (the Eden preview holds one fixed choice; the roll happens at mission start). |
| Inner Walls | `gls_bg_int` |  | `-1` | Match the Outside: the outer wall material. Stucco and cinder block stop rifle fire; plywood lets rounds through. Random: a new roll each build (the Eden preview holds one fixed choice; the roll happe |
| Roof (House) | `gls_bg_roof` |  | `4` | Covering of the 30 deg gable roofs (houses; apartment blocks with a gable roof). Random: a new roll each build (the Eden preview holds one fixed choice; the roll happens at mission start). |
| Roof (Apartment Block) | `gls_bg_aroof` |  | `-1` | Gable needs the block to be 12 m deep or less one way (else flat). Random: a new roll each build (the Eden preview holds one fixed choice; the roll happens at mission start). |
| Roof Hatch (Flat Roof) | `gls_bg_hatch` |  | `true` | A hatch in the flat roof at the back of the stair hall, against the back wall (off center: the middle stays clear for a helicopter), with a steel ladder down to the top floor. The lid swings up agains |
| Roof Props (Flat Roof) | `gls_bg_roofprops` |  | `Land_AirconCondenser_01_F` | Comma separated classes (unknown ones are skipped) set against the parapet on the roof's outline, corners first, never next to the hatch or to each other. |
| Roof Prop Count | `gls_bg_roofpropn` |  | `2` | How many roof props at most (the middle of the roof always stays open). |
| Ground Floor | `gls_bg_gfloor` |  | `-1` | A foundation (reaching 1.5 m into the ground, no gaps on a slope) under the building and the porch; the building stands on it, 0.2 m up. Bare ground: the floor is the terrain. Random: a new roll each |
| Floors and Ceilings | `gls_bg_floormat` |  | `-1` | Floors between stories and the ceiling under the roof. Match the Type: plywood in houses, concrete in apartment blocks (concrete stops rounds between floors). |
| Stairs | `gls_bg_stairmat` |  | `-1` | Match the Floors: plywood stairs with plywood floors, metal with concrete or metal. |
| Porch and Balconies | `gls_bg_catmat` |  | `-1` | Material of the porch roof, balconies and their railings. Random: a new roll each build (the Eden preview holds one fixed choice; the roll happens at mission start). |
| Locked Doors (%) | `gls_bg_lock` |  | `0` | Chance each door (outer and inner) is locked: only a breaching charge opens it. |
| Doors Open at Start (%) | `gls_bg_open` |  | `30` | Chance each unlocked inner door starts open. |
| Furniture | `gls_bg_furn` |  | `true` | Furniture by room type from the lists below: against the walls (out of the walking lanes, doorways and door swings), a table in the middle of big living rooms and kitchens. |
| Furniture: Living Room | `gls_bg_fliving` |  | `Land_Sofa_01_F, Land_ArmChair_01_F, Land_RattanChair_01_F, Land_OfficeCabinet_01` | Comma separated classes (unknown ones are skipped). Each is measured and only used where it fits. |
| Furniture: Kitchen | `gls_bg_fkitchen` |  | `Land_Fridge_01_closed_F, Land_ShelvesMetal_F, Land_Metal_rack_F, Land_Icebox_F,` | Comma separated classes. |
| Furniture: Bedroom | `gls_bg_fbed` |  | `Land_WoodenBed_01_F, Land_WoodenBed_01_F, Land_OfficeCabinet_01_F, Land_WoodenTa` | Comma separated classes (list a class twice to make it more likely). |
| Furniture: Bathroom | `gls_bg_fbath` |  | `Land_Basket_F, Land_PaperBox_closed_F, Land_PlasticBucket_01_closed_F, gls_shelf` | Comma separated classes. |
| Furniture: Hall | `gls_bg_fhall` |  | `Land_ShelvesWooden_F, Land_Bench_F, Land_ChairWood_F, gls_bookshelf_09, gls_book` | Comma separated classes (shallow pieces fit hallways best). |
| Furniture: Tables (Middle of the Room) | `gls_bg_ftables` |  | `Land_TableBig_01_F, Land_WoodenTable_large_F, Land_RattanTable_01_F, gls_table_w` | Comma separated classes. |
| Build at Mission Start | `gls_bg_start` |  | `true` | Off: nothing until someone uses Regenerate Building on a synced object. |
| Roofs, Floors and Stairs as Simple Objects | `gls_bg_simple` |  | `true` | Fewer network objects. Walls and doors stay full objects (bullet marks, paint, door actions). |
| Outer Walls | `gls_sh_outer` |  | `1` | Plywood with a cinder block core and cinder block both stop rifle fire (no rounds leaving the house); plywood lets them through. |
| Ground Floor | `gls_sh_gfloor` |  | `0` | Bare ground: the ground floor is the terrain. A foundation: floor slabs under the whole house that reach 1.5 m into the ground (no gaps on a slope); the house stands on top of them, 0.2 m up (one step |
| Upper Floors and Roof | `gls_sh_floormat` |  | `0` | Floors between stories and the roof of a multi-story house. Concrete stops rounds between floors; plywood and metal deck let some through. |
| Catwalks and Outside Stairs | `gls_sh_catmat` |  | `0` | Material of the catwalks, their stairs and posts, and the balcony and stair tower of a multi-story house. |
| Stories | `gls_sh_stories` |  | `1` | Floors, each the full footprint (2.64 m floor to floor). Two or more: stairs inside in a random stair room per floor (new spot every Generate), a second exit on the top floor out to a balcony and a st |
| Catwalks (Single Story) | `gls_sh_cat` |  | `2` | 2 m wide wooden catwalks on the wall tops, with stairs outside next to the entrance and the exit. Perimeter: a walk all round outside the outer walls, on support posts. Perimeter and Cross: plus one a |
| Generate Interior at Start | `gls_sh_start` |  | `false` | Build an interior when the mission starts with the defaults below. Off: empty until someone presses Generate at the control point. |
| Plain Walls as Simple Objects | `gls_sh_simple` |  | `false` | Walls, doorways and posts as simple objects (fewer network updates) - but simple objects get no bullet impact marks. Doors are always full objects. |
| Control Point Class | `gls_sh_ctrl` |  | `gls_brief_sign_m_pole` | Spawned next to the entrance as the control point (Shoothouse Controls action) when no object is synced. Blank: none (sync one). Without gls_briefing: an info stand. |
| Target Classes | `gls_sh_tgtcls` |  | `gls_target_ipsc` | Comma separated classes placed as shoot targets, one picked at random per target (e.g. gls_target_ipsc, gls_target_etype). Vanilla works too: Target_F. |
| No-Shoot Target Classes | `gls_sh_nscls` |  | `gls_target_ns_hands, gls_target_ns_civ, gls_target_ns_hostage` | Comma separated classes placed as no-shoot targets, one picked at random per target. Vanilla works too: TargetP_Civ_F (a pop-up target: the generator raises it again when it drops). |
| Wall Target Classes | `gls_sh_wtgtcls` |  | `gls_target_ipsc_wall` | Comma separated wall-mounted classes (origin on the wall face, front out) used when a target goes on a wall. None found: no wall targets, rooms without free floor get a stand target near a wall. |
| Wall No-Shoot Target Classes | `gls_sh_wnscls` |  | `gls_target_ns_hands_wall, gls_target_ns_civ_wall, gls_target_ns_hostage_wall` | Comma separated wall-mounted no-shoot classes. |
| Target Heading Offset (deg) | `gls_sh_tgtdir` |  | `0` | Added to every target's heading. Targets face the way into their room (built for models facing model -Y, like the vanilla targets); use 180 for a class whose model faces the other way. |
| Enemy Class, OPFOR | `gls_sh_aicls0` |  | `O_G_Survivor_F` | Unit class spawned as an enemy when the dialog's Enemy Side is OPFOR. Stripped to the Enemy Loadout. |
| Enemy Class, BLUFOR | `gls_sh_aicls1` |  | `B_G_Survivor_F` | Unit class spawned as an enemy when the dialog's Enemy Side is BLUFOR. |
| Enemy Class, Independent | `gls_sh_aicls2` |  | `I_G_Survivor_F` | Unit class spawned as an enemy when the dialog's Enemy Side is Independent. |
| Enemy Loadout | `gls_sh_ailoadout` |  | `'[[[""sgun_HunterShotgun_01_sawedoff_F"","""","""","""",[""ACE_2Rnd_12Gauge_Pell` | Every enemy's loadout: getUnitLoadout format or an ACE Arsenal export ([loadout, extended]). Blank: the class's own gear. |
| Clutter Classes | `gls_sh_clcls` |  | `Land_CratesWooden_F, Land_Sacks_goods_F, Land_CratesShabby_F, Land_Basket_F, Lan` | Comma separated props placed as clutter, one picked at random per spot: against a wall, never on a walking lane or next to a doorway. Each is measured and only used where it fits (a long piece may run |
| Enemy Uniforms | `gls_sh_aiuniforms` |  | `U_B_GEN_Soldier_F, U_BG_Guerilla1_1, U_BG_Guerilla2_1, U_BG_Guerilla2_2, U_BG_Gu` | Comma separated uniform classes; each enemy wears a random one (the loadout's uniform items move over). Blank: the loadout's uniform. |
| Enemy Headgear | `gls_sh_aihats` |  | `H_Cap_blk, H_Cap_red, H_Cap_oli, H_Cap_tan, H_Bandanna_khk, H_Watchcap_blk, -` | Comma separated headgear classes; each enemy gets a random one, - for none. Blank: the loadout's headgear. |
| Arsenal Locker | `gls_sh_arsenal` |  | `true` | Spawns a Cage Locker right of the entrance door, against the outer wall, facing out (shown in the Eden preview). |
| Arsenal: Full ACE Arsenal | `gls_sh_arsfull` |  | `true` | The locker opens the full ACE Arsenal (every item). Turn it off when the Custom Arsenal Init sets up a limited arsenal. |
| Arsenal: Custom Init | `gls_sh_arsinit` | EditCodeMulti5 | `` | Code run on the locker on every machine (JIP too), like an object init field: this / _this = the locker. Example: [this, ['arifle_MX_F', 'ACE_fieldDressing']] call ace_arsenal_fnc_initBox |
| Clearing Barrel | `gls_sh_barrel` |  | `true` | Spawns a Clearing Barrel to the right of the arsenal locker. |
| Default: Room Size | `gls_sh_proomsize` |  | `2` | Control dialog default. Room sides in 2 m cells. Leftover slivers join a neighboring room. |
| Default: Extra Openings (%) | `gls_sh_extra` |  | `35` | Control dialog default (0 .. 100). Chance two neighboring rooms get a second way through (loops). Every room is always reachable from the entrance. |
| Default: Clutter | `gls_sh_pclutter` |  | `3` | Control dialog default. Furniture and junk against the walls: a few per room plus more in big rooms. Deep pieces (beds, shelves, tables) off the walking lanes, shallow ones (up to 0.55 m) along hallwa |
| Default: Interior Walls | `gls_sh_pwallmix` |  | `1` | Control dialog default. Each room gets a material; a wall between two rooms takes the tougher one (cinder block, then cinder block core, plywood, cage). Plywood lets rounds through, cinder block core |
| Default: Interior Windows (%) | `gls_sh_winpct` |  | `10` | Control dialog default (0 .. 100). Chance each plain 2 m section of interior wall is a window (not on cage walls or beside stairs). |
| Default: Inside Stairs | `gls_sh_pstairs` |  | `0` | Control dialog default. Stairs between stories. Match the Floors: plywood stairs with plywood floors, metal stairs with concrete or metal floors (the floor material is set on the module). |
| Default: Openings | `gls_sh_pdoors` |  | `0` | Control dialog default. Mix of 2 m doorways, 2 m doors, 4 m pocket doors, 4 m double doors and 4 m double doorways (4 m types only where two rooms share 4 m of wall). |
| Default: Locked Doors (%) | `gls_sh_lock` |  | `0` | Control dialog default (0 .. 100). Chance each door (Locks On) is locked. Locked doors only open with a breaching charge. |
| Default: Locks On | `gls_sh_plockrule` |  | `0` | Control dialog default. Side doors: every room stays reachable without breaching. Any door: the way through may need a charge. |
| Default: Doors Open at Start (%) | `gls_sh_open` |  | `0` | Control dialog default (0 .. 100). Chance each unlocked door starts open. |
| Default: Targets per Room | `gls_sh_ptgt` |  | `3` | Control dialog default. Cardboard targets, facing the way in. Stand targets stay off the doorways and walking lanes; where the floor runs out (hallways, closets, stair rooms) they go on the walls, so |
| Default: No-Shoot Targets (%) | `gls_sh_nspct` |  | `25` | Control dialog default (0 .. 100). Chance each target is a no-shoot target. |
| Default: Wall-Mounted Targets (%) | `gls_sh_wallpct` |  | `25` | Control dialog default (0 .. 100). Chance each target hangs on a wall instead of standing (the Wall Target classes on the module). Rooms with no free floor use wall targets anyway. |
| Default: Enemy Side | `gls_sh_pside` |  | `0` | Control dialog default. Side of the armed enemies. |
| Default: Enemies per Room | `gls_sh_pai` |  | `0` | Control dialog default. Armed enemies (FIA survivor in the Enemy Loadout) holding their spot; at most 64 per house. |
| Open at Start | `gls_mod_open` | Checkbox | `false` | The door (both leaves of a double door) starts the mission open. |
| Locked | `gls_mod_lock` | Checkbox | `false` | The door starts the mission locked: only a breaching charge opens it. |
| Paint | `gls_mod_paint` | Combo | `0` | Paint color of the stucco. |
| Paint (Front) | `gls_mod_paint` | Combo | `0` | Paint color of the stucco on the front face (model front: the outside of an outer wall). |
| Paint (Back) | `gls_mod_paint2` | Combo | `0` | Paint color of the stucco on the back face (the inside of an outer wall). |
| Paint (Front) | `gls_mod_paint` | Combo | `0` | Paint color of the stucco on the front face (model front: the outside of an outer wall). |
| Paint (Back) | `gls_mod_paint2` | Combo | `0` | Paint color of the stucco on the back face (the inside of an outer wall). |


---

## gls_briefing


### `Attributes`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| AO center | `gls_brief_aoPos` | Edit | `''` | Marker name, map grid (e.g. 045123) or X Y in meters. Empty = centered on the table. |
| AO size | `gls_brief_aoSize` | Combo | `'2000'` | Width and height of the square area modelled on the table. |
| Relief | `gls_brief_exag` | Combo | `'0'` | Auto stretches the lowest to highest point over the full lift, capped at 2x true scale. A number is vertical exaggeration over true scale. |
| Miniatures | `gls_brief_minis` | Combo | `'2'` | Small helper shapes for buildings and forest, made locally by each player within 35 m of the table. They follow the relief's slope. Nothing is created on the server. |
| Roads | `gls_brief_roads` | Checkbox | `true` | Road strips on the relief: dark grey for paved roads, brown for dirt tracks (trails skipped). Made locally like the miniatures. Toggle in game. |
| Hillshade | `gls_brief_shade` | Checkbox | `true` | Shade slopes in the map texture (lit from the north-west). |
| Show friendly groups | `gls_brief_mapUnits` | Checkbox | `false` | Draws player-led friendly groups on the table (toggle in game). |
| Zeus-only control | `gls_brief_mapLocked` | Checkbox | `false` | Only Zeus can change the table in game. |
| Frame finish | `gls_brief_finish` | Combo | `'ply'` | Table frame and legs. |
| Editable in game | `gls_brief_edit` | Checkbox | `true` | Zeus, admins and the host (or anyone, per the CBA setting) get the sand table actions. Untick to lock it. |
| Keep level | `gls_brief_level` | Checkbox | `true` | Always stands upright (aligned to sea level, not the slope). The deep frame hides the ground under it. Untick to let it follow the terrain. |
| AO size (custom) | `gls_brief_aoSizeC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Meters, e.g. 2500 |
| Relief (custom) | `gls_brief_exagC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. 0 = Auto, otherwise exaggeration, e.g. 2.5 |
| Frame finish (custom) | `gls_brief_finishC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Texture path. |

### `gls_brief_board_stand`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Live Map | `gls_brief_liveMap` | Checkbox | `false` | Turns the face into a live map screen. Overrides Content. |
| Content | `gls_brief_mode` | Combo | `'image'` | What the face shows when Live Map is off. |
| Image path | `gls_brief_image` | Edit | `''` | Mission-relative (images\photo.paa) or addon path. Image mode: fills the face. Power-of-2 texture, aspect matching the face. |
| Title | `gls_brief_title` | Edit | `''` | Header line for Text and Photo wall modes. |
| Body text | `gls_brief_text` | EditMulti5 | `''` | Text mode body. New lines are kept. Structured text tags allowed (<t color='#A01818'>, <img image='...'/>). Use &amp; for &. |
| Photos (one per line) | `gls_brief_photos` | EditMulti5 | `''` | Photo wall: one photo per line as path\|caption e.g. images\recon1.paa\|TGT 4 - truck park |
| Photo aspect | `gls_brief_photoAspect` | Combo | `'1.3333'` | Physical shape of each print on the photo wall. |
| Font | `gls_brief_font` | Combo | `'PuristaMedium'` |  |
| Text size | `gls_brief_size` | Combo | `'0.045'` | Body text height as a fraction of the face height. |
| Text alignment | `gls_brief_align` | Combo | `'left'` |  |
| Text color | `gls_brief_textColor` | Combo | `'#111111'` |  |
| Background | `gls_brief_bgColor` | Combo | `'surface'` | Text / Photo wall / Blank background. |
| Frame finish | `gls_brief_finish` | Combo | `'ply'` | Edges, back, legs. |
| Map: show friendly groups | `gls_brief_mapUnits` | Checkbox | `false` | Live Map draws player-led friendly groups (toggle in game). |
| Map: Zeus-only control | `gls_brief_mapLocked` | Checkbox | `false` | Only Zeus can change the live map view. |
| Editable in game | `gls_brief_edit` | Checkbox | `true` | Zeus, admins and the host (or anyone, per the CBA setting) get an Edit action on this object in game. Untick to lock it. |
| Font (custom) | `gls_brief_fontC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Font class name. |
| Text size (custom) | `gls_brief_sizeC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. e.g. 0.05 |
| Text color (custom) | `gls_brief_textColorC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Hex #RRGGBB. |
| Background (custom) | `gls_brief_bgColorC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Hex #RRGGBB or texture path. |
| Frame finish (custom) | `gls_brief_finishC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Texture path. |

### `gls_brief_board_wall`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Live Map | `gls_brief_liveMap` | Checkbox | `false` | Turns the face into a live map screen. Overrides Content. |
| Content | `gls_brief_mode` | Combo | `'image'` | What the face shows when Live Map is off. |
| Image path | `gls_brief_image` | Edit | `''` | Mission-relative (images\photo.paa) or addon path. Image mode: fills the face. Power-of-2 texture, aspect matching the face. |
| Title | `gls_brief_title` | Edit | `''` | Header line for Text and Photo wall modes. |
| Body text | `gls_brief_text` | EditMulti5 | `''` | Text mode body. New lines are kept. Structured text tags allowed (<t color='#A01818'>, <img image='...'/>). Use &amp; for &. |
| Photos (one per line) | `gls_brief_photos` | EditMulti5 | `''` | Photo wall: one photo per line as path\|caption e.g. images\recon1.paa\|TGT 4 - truck park |
| Photo aspect | `gls_brief_photoAspect` | Combo | `'1.3333'` | Physical shape of each print on the photo wall. |
| Font | `gls_brief_font` | Combo | `'PuristaMedium'` |  |
| Text size | `gls_brief_size` | Combo | `'0.045'` | Body text height as a fraction of the face height. |
| Text alignment | `gls_brief_align` | Combo | `'left'` |  |
| Text color | `gls_brief_textColor` | Combo | `'#111111'` |  |
| Background | `gls_brief_bgColor` | Combo | `'surface'` | Text / Photo wall / Blank background. |
| Frame finish | `gls_brief_finish` | Combo | `'ply'` | Edges, back, legs. |
| Map: show friendly groups | `gls_brief_mapUnits` | Checkbox | `false` | Live Map draws player-led friendly groups (toggle in game). |
| Map: Zeus-only control | `gls_brief_mapLocked` | Checkbox | `false` | Only Zeus can change the live map view. |
| Editable in game | `gls_brief_edit` | Checkbox | `true` | Zeus, admins and the host (or anyone, per the CBA setting) get an Edit action on this object in game. Untick to lock it. |
| Font (custom) | `gls_brief_fontC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Font class name. |
| Text size (custom) | `gls_brief_sizeC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. e.g. 0.05 |
| Text color (custom) | `gls_brief_textColorC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Hex #RRGGBB. |
| Background (custom) | `gls_brief_bgColorC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Hex #RRGGBB or texture path. |
| Frame finish (custom) | `gls_brief_finishC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Texture path. |

### `gls_brief_panel_1x1`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Live Map | `gls_brief_liveMap` | Checkbox | `false` | Turns the face into a live map screen. Overrides Content. |
| Content | `gls_brief_mode` | Combo | `'image'` | What the face shows when Live Map is off. |
| Image path | `gls_brief_image` | Edit | `''` | Mission-relative (images\photo.paa) or addon path. Image mode: fills the face. Power-of-2 texture, aspect matching the face. |
| Title | `gls_brief_title` | Edit | `''` | Header line for Text and Photo wall modes. |
| Body text | `gls_brief_text` | EditMulti5 | `''` | Text mode body. New lines are kept. Structured text tags allowed (<t color='#A01818'>, <img image='...'/>). Use &amp; for &. |
| Photos (one per line) | `gls_brief_photos` | EditMulti5 | `''` | Photo wall: one photo per line as path\|caption e.g. images\recon1.paa\|TGT 4 - truck park |
| Photo aspect | `gls_brief_photoAspect` | Combo | `'1.3333'` | Physical shape of each print on the photo wall. |
| Font | `gls_brief_font` | Combo | `'PuristaMedium'` |  |
| Text size | `gls_brief_size` | Combo | `'0.045'` | Body text height as a fraction of the face height. |
| Text alignment | `gls_brief_align` | Combo | `'left'` |  |
| Text color | `gls_brief_textColor` | Combo | `'#111111'` |  |
| Background | `gls_brief_bgColor` | Combo | `'surface'` | Text / Photo wall / Blank background. |
| Frame finish | `gls_brief_finish` | Combo | `'white'` | Edges, back, legs. |
| Map: show friendly groups | `gls_brief_mapUnits` | Checkbox | `false` | Live Map draws player-led friendly groups (toggle in game). |
| Map: Zeus-only control | `gls_brief_mapLocked` | Checkbox | `false` | Only Zeus can change the live map view. |
| Editable in game | `gls_brief_edit` | Checkbox | `true` | Zeus, admins and the host (or anyone, per the CBA setting) get an Edit action on this object in game. Untick to lock it. |
| Font (custom) | `gls_brief_fontC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Font class name. |
| Text size (custom) | `gls_brief_sizeC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. e.g. 0.05 |
| Text color (custom) | `gls_brief_textColorC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Hex #RRGGBB. |
| Background (custom) | `gls_brief_bgColorC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Hex #RRGGBB or texture path. |
| Frame finish (custom) | `gls_brief_finishC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Texture path. |

### `gls_brief_panel_2x1`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Live Map | `gls_brief_liveMap` | Checkbox | `false` | Turns the face into a live map screen. Overrides Content. |
| Content | `gls_brief_mode` | Combo | `'image'` | What the face shows when Live Map is off. |
| Image path | `gls_brief_image` | Edit | `''` | Mission-relative (images\photo.paa) or addon path. Image mode: fills the face. Power-of-2 texture, aspect matching the face. |
| Title | `gls_brief_title` | Edit | `''` | Header line for Text and Photo wall modes. |
| Body text | `gls_brief_text` | EditMulti5 | `''` | Text mode body. New lines are kept. Structured text tags allowed (<t color='#A01818'>, <img image='...'/>). Use &amp; for &. |
| Photos (one per line) | `gls_brief_photos` | EditMulti5 | `''` | Photo wall: one photo per line as path\|caption e.g. images\recon1.paa\|TGT 4 - truck park |
| Photo aspect | `gls_brief_photoAspect` | Combo | `'1.3333'` | Physical shape of each print on the photo wall. |
| Font | `gls_brief_font` | Combo | `'PuristaMedium'` |  |
| Text size | `gls_brief_size` | Combo | `'0.045'` | Body text height as a fraction of the face height. |
| Text alignment | `gls_brief_align` | Combo | `'left'` |  |
| Text color | `gls_brief_textColor` | Combo | `'#111111'` |  |
| Background | `gls_brief_bgColor` | Combo | `'surface'` | Text / Photo wall / Blank background. |
| Frame finish | `gls_brief_finish` | Combo | `'white'` | Edges, back, legs. |
| Map: show friendly groups | `gls_brief_mapUnits` | Checkbox | `false` | Live Map draws player-led friendly groups (toggle in game). |
| Map: Zeus-only control | `gls_brief_mapLocked` | Checkbox | `false` | Only Zeus can change the live map view. |
| Editable in game | `gls_brief_edit` | Checkbox | `true` | Zeus, admins and the host (or anyone, per the CBA setting) get an Edit action on this object in game. Untick to lock it. |
| Font (custom) | `gls_brief_fontC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Font class name. |
| Text size (custom) | `gls_brief_sizeC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. e.g. 0.05 |
| Text color (custom) | `gls_brief_textColorC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Hex #RRGGBB. |
| Background (custom) | `gls_brief_bgColorC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Hex #RRGGBB or texture path. |
| Frame finish (custom) | `gls_brief_finishC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Texture path. |

### `gls_brief_print`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Image path | `gls_brief_image` | Edit | `''` | Mission-relative (images\print.paa) or addon path. Print is 10x8 in landscape: author 1280x1024, save as 1024x1024 (squashed). |
| Back finish | `gls_brief_finish` | Combo | `'white'` |  |
| Editable in game | `gls_brief_edit` | Checkbox | `true` | Zeus, admins and the host (or anyone, per the CBA setting) get an Edit action on this object in game. Untick to lock it. |
| Back finish (custom) | `gls_brief_finishC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Texture path. |

### `gls_brief_screen_tripod`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Live Map | `gls_brief_liveMap` | Checkbox | `false` | Turns the face into a live map screen. Overrides Content. |
| Content | `gls_brief_mode` | Combo | `'image'` | What the face shows when Live Map is off. |
| Image path | `gls_brief_image` | Edit | `''` | Mission-relative (images\photo.paa) or addon path. Image mode: fills the face. Power-of-2 texture, aspect matching the face. |
| Title | `gls_brief_title` | Edit | `''` | Header line for Text and Photo wall modes. |
| Body text | `gls_brief_text` | EditMulti5 | `''` | Text mode body. New lines are kept. Structured text tags allowed (<t color='#A01818'>, <img image='...'/>). Use &amp; for &. |
| Photos (one per line) | `gls_brief_photos` | EditMulti5 | `''` | Photo wall: one photo per line as path\|caption e.g. images\recon1.paa\|TGT 4 - truck park |
| Photo aspect | `gls_brief_photoAspect` | Combo | `'1.3333'` | Physical shape of each print on the photo wall. |
| Font | `gls_brief_font` | Combo | `'PuristaMedium'` |  |
| Text size | `gls_brief_size` | Combo | `'0.045'` | Body text height as a fraction of the face height. |
| Text alignment | `gls_brief_align` | Combo | `'left'` |  |
| Text color | `gls_brief_textColor` | Combo | `'#111111'` |  |
| Background | `gls_brief_bgColor` | Combo | `'surface'` | Text / Photo wall / Blank background. |
| Frame finish | `gls_brief_finish` | Combo | `'black'` | Edges, back, legs. |
| Map: show friendly groups | `gls_brief_mapUnits` | Checkbox | `false` | Live Map draws player-led friendly groups (toggle in game). |
| Map: Zeus-only control | `gls_brief_mapLocked` | Checkbox | `false` | Only Zeus can change the live map view. |
| Editable in game | `gls_brief_edit` | Checkbox | `true` | Zeus, admins and the host (or anyone, per the CBA setting) get an Edit action on this object in game. Untick to lock it. |
| Font (custom) | `gls_brief_fontC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Font class name. |
| Text size (custom) | `gls_brief_sizeC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. e.g. 0.05 |
| Text color (custom) | `gls_brief_textColorC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Hex #RRGGBB. |
| Background (custom) | `gls_brief_bgColorC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Hex #RRGGBB or texture path. |
| Frame finish (custom) | `gls_brief_finishC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Texture path. |

### `gls_brief_sign_base`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Content | `gls_brief_mode` | Combo | `'text'` | Text lines, or an image filling the sign face. |
| Line 1 | `gls_brief_line1` | Edit | `'TOC'` | Top line. Empty lines are skipped; text auto-sizes. Commas, quotes and brackets are removed. |
| Line 2 | `gls_brief_line2` | Edit | `''` | Middle line (optional). |
| Line 3 | `gls_brief_line3` | Edit | `''` | Bottom line (optional). |
| Line 1 Size | `gls_brief_size1` | Combo | `'0'` | Text size for this line. Auto = largest that fits. Any size still shrinks if the line would run off the sign. |
| Line 2 Size | `gls_brief_size2` | Combo | `'0'` | Text size for this line. Auto = largest that fits. Any size still shrinks if the line would run off the sign. |
| Line 3 Size | `gls_brief_size3` | Combo | `'0'` | Text size for this line. Auto = largest that fits. Any size still shrinks if the line would run off the sign. |
| Font | `gls_brief_font` | Combo | `'PuristaBold'` | Font for all lines. |
| Sign Color | `gls_brief_bgColor` | Combo | `'#4b5320'` | Background color of the sign face. |
| Text Color | `gls_brief_textColor` | Combo | `'#f2f2f2'` | Color of all text on the sign. |
| Image path | `gls_brief_image` | Edit | `''` | Image mode: fills the sign face. Use the sign's shape (S/M 2:1, L 4:1). |
| Frame / Pole Finish | `gls_brief_finish` | Combo | `'ply'` |  |
| Editable in game | `gls_brief_edit` | Checkbox | `true` | Zeus, admins and the host (or anyone, per the CBA setting) get an Edit action on this object in game. Untick to lock it. |
| Line 1 Size (custom) | `gls_brief_size1C` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Percent of the tallest text (e.g. 75) or a fraction (0.75). |
| Line 2 Size (custom) | `gls_brief_size2C` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Percent of the tallest text (e.g. 75) or a fraction (0.75). |
| Line 3 Size (custom) | `gls_brief_size3C` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Percent of the tallest text (e.g. 75) or a fraction (0.75). |
| Font (custom) | `gls_brief_fontC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Engine font class name, e.g. EtelkaMonospaceProBold. |
| Sign Color (custom) | `gls_brief_bgColorC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Hex #RRGGBB. |
| Text Color (custom) | `gls_brief_textColorC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Hex #RRGGBB. |
| Frame / Pole Finish (custom) | `gls_brief_finishC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Texture path. |

### `gls_brief_sign_l_pole`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Content | `gls_brief_mode` | Combo | `'text'` | Text lines, or an image filling the sign face. |
| Line 1 | `gls_brief_line1` | Edit | `'TOC'` | Top line. Empty lines are skipped; text auto-sizes. Commas, quotes and brackets are removed. |
| Line 2 | `gls_brief_line2` | Edit | `''` | Middle line (optional). |
| Line 3 | `gls_brief_line3` | Edit | `''` | Bottom line (optional). |
| Line 1 Size | `gls_brief_size1` | Combo | `'0'` | Text size for this line. Auto = largest that fits. Any size still shrinks if the line would run off the sign. |
| Line 2 Size | `gls_brief_size2` | Combo | `'0'` | Text size for this line. Auto = largest that fits. Any size still shrinks if the line would run off the sign. |
| Line 3 Size | `gls_brief_size3` | Combo | `'0'` | Text size for this line. Auto = largest that fits. Any size still shrinks if the line would run off the sign. |
| Font | `gls_brief_font` | Combo | `'PuristaBold'` | Font for all lines. |
| Sign Color | `gls_brief_bgColor` | Combo | `'#4b5320'` | Background color of the sign face. |
| Text Color | `gls_brief_textColor` | Combo | `'#f2f2f2'` | Color of all text on the sign. |
| Image path | `gls_brief_image` | Edit | `''` | Image mode: fills the sign face. Use the sign's shape (S/M 2:1, L 4:1). |
| Frame / Pole Finish | `gls_brief_finish` | Combo | `'ply'` |  |
| Glow Tape | `gls_brief_glow` | Combo | `'0'` | Luminous tape band around the pole for night use. Off, or Dim to Bright. |
| Editable in game | `gls_brief_edit` | Checkbox | `true` | Zeus, admins and the host (or anyone, per the CBA setting) get an Edit action on this object in game. Untick to lock it. |
| Line 1 Size (custom) | `gls_brief_size1C` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Percent of the tallest text (e.g. 75) or a fraction (0.75). |
| Line 2 Size (custom) | `gls_brief_size2C` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Percent of the tallest text (e.g. 75) or a fraction (0.75). |
| Line 3 Size (custom) | `gls_brief_size3C` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Percent of the tallest text (e.g. 75) or a fraction (0.75). |
| Font (custom) | `gls_brief_fontC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Engine font class name, e.g. EtelkaMonospaceProBold. |
| Sign Color (custom) | `gls_brief_bgColorC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Hex #RRGGBB. |
| Text Color (custom) | `gls_brief_textColorC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Hex #RRGGBB. |
| Frame / Pole Finish (custom) | `gls_brief_finishC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Texture path. |

### `gls_brief_sign_m_pole`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Content | `gls_brief_mode` | Combo | `'text'` | Text lines, or an image filling the sign face. |
| Line 1 | `gls_brief_line1` | Edit | `'TOC'` | Top line. Empty lines are skipped; text auto-sizes. Commas, quotes and brackets are removed. |
| Line 2 | `gls_brief_line2` | Edit | `''` | Middle line (optional). |
| Line 3 | `gls_brief_line3` | Edit | `''` | Bottom line (optional). |
| Line 1 Size | `gls_brief_size1` | Combo | `'0'` | Text size for this line. Auto = largest that fits. Any size still shrinks if the line would run off the sign. |
| Line 2 Size | `gls_brief_size2` | Combo | `'0'` | Text size for this line. Auto = largest that fits. Any size still shrinks if the line would run off the sign. |
| Line 3 Size | `gls_brief_size3` | Combo | `'0'` | Text size for this line. Auto = largest that fits. Any size still shrinks if the line would run off the sign. |
| Font | `gls_brief_font` | Combo | `'PuristaBold'` | Font for all lines. |
| Sign Color | `gls_brief_bgColor` | Combo | `'#4b5320'` | Background color of the sign face. |
| Text Color | `gls_brief_textColor` | Combo | `'#f2f2f2'` | Color of all text on the sign. |
| Image path | `gls_brief_image` | Edit | `''` | Image mode: fills the sign face. Use the sign's shape (S/M 2:1, L 4:1). |
| Frame / Pole Finish | `gls_brief_finish` | Combo | `'ply'` |  |
| Glow Tape | `gls_brief_glow` | Combo | `'0'` | Luminous tape band around the pole for night use. Off, or Dim to Bright. |
| Editable in game | `gls_brief_edit` | Checkbox | `true` | Zeus, admins and the host (or anyone, per the CBA setting) get an Edit action on this object in game. Untick to lock it. |
| Line 1 Size (custom) | `gls_brief_size1C` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Percent of the tallest text (e.g. 75) or a fraction (0.75). |
| Line 2 Size (custom) | `gls_brief_size2C` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Percent of the tallest text (e.g. 75) or a fraction (0.75). |
| Line 3 Size (custom) | `gls_brief_size3C` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Percent of the tallest text (e.g. 75) or a fraction (0.75). |
| Font (custom) | `gls_brief_fontC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Engine font class name, e.g. EtelkaMonospaceProBold. |
| Sign Color (custom) | `gls_brief_bgColorC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Hex #RRGGBB. |
| Text Color (custom) | `gls_brief_textColorC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Hex #RRGGBB. |
| Frame / Pole Finish (custom) | `gls_brief_finishC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Texture path. |

### `gls_brief_sign_s_pole`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Content | `gls_brief_mode` | Combo | `'text'` | Text lines, or an image filling the sign face. |
| Line 1 | `gls_brief_line1` | Edit | `'TOC'` | Top line. Empty lines are skipped; text auto-sizes. Commas, quotes and brackets are removed. |
| Line 2 | `gls_brief_line2` | Edit | `''` | Middle line (optional). |
| Line 3 | `gls_brief_line3` | Edit | `''` | Bottom line (optional). |
| Line 1 Size | `gls_brief_size1` | Combo | `'0'` | Text size for this line. Auto = largest that fits. Any size still shrinks if the line would run off the sign. |
| Line 2 Size | `gls_brief_size2` | Combo | `'0'` | Text size for this line. Auto = largest that fits. Any size still shrinks if the line would run off the sign. |
| Line 3 Size | `gls_brief_size3` | Combo | `'0'` | Text size for this line. Auto = largest that fits. Any size still shrinks if the line would run off the sign. |
| Font | `gls_brief_font` | Combo | `'PuristaBold'` | Font for all lines. |
| Sign Color | `gls_brief_bgColor` | Combo | `'#4b5320'` | Background color of the sign face. |
| Text Color | `gls_brief_textColor` | Combo | `'#f2f2f2'` | Color of all text on the sign. |
| Image path | `gls_brief_image` | Edit | `''` | Image mode: fills the sign face. Use the sign's shape (S/M 2:1, L 4:1). |
| Frame / Pole Finish | `gls_brief_finish` | Combo | `'ply'` |  |
| Glow Tape | `gls_brief_glow` | Combo | `'0'` | Luminous tape band around the pole for night use. Off, or Dim to Bright. |
| Editable in game | `gls_brief_edit` | Checkbox | `true` | Zeus, admins and the host (or anyone, per the CBA setting) get an Edit action on this object in game. Untick to lock it. |
| Line 1 Size (custom) | `gls_brief_size1C` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Percent of the tallest text (e.g. 75) or a fraction (0.75). |
| Line 2 Size (custom) | `gls_brief_size2C` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Percent of the tallest text (e.g. 75) or a fraction (0.75). |
| Line 3 Size (custom) | `gls_brief_size3C` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Percent of the tallest text (e.g. 75) or a fraction (0.75). |
| Font (custom) | `gls_brief_fontC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Engine font class name, e.g. EtelkaMonospaceProBold. |
| Sign Color (custom) | `gls_brief_bgColorC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Hex #RRGGBB. |
| Text Color (custom) | `gls_brief_textColorC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Hex #RRGGBB. |
| Frame / Pole Finish (custom) | `gls_brief_finishC` | Edit | `''` | Write-in value. Overrides the dropdown when not empty. Texture path. |


---

## gls_support


### `Attributes`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Side | `gls_extract_side` |  | `0` | Side whose extraction calls this airbase answers. |
| Name | `gls_extract_name` |  | `the pad` | Spoken by the pilot, e.g. CCC Kontum. |
| Callsign | `gls_extract_callsign` |  | `` | Helicopter callsign. Blank: CBA setting. |
| Helicopter Class | `gls_extract_heli` |  | `` | Classname of the helicopter sent from here. Blank: CBA setting for the side. |
| Also a Drop Zone | `gls_extract_isdz` |  | `true` | Extracted teams can be flown back here and set down. |
| Side | `gls_extract_side` |  | `3` | Side that may use this drop zone. |
| Name | `gls_extract_name` |  | `the drop zone` | Spoken by the pilot, e.g. LZ Hotel. |
| Side | `gls_support_side` |  | `0` | Side that can call this flight. A synced template aircraft does not change it. |
| Callsign | `gls_support_callsign` |  | `Spad` | Radio callsign of the flight, e.g. Spad. |
| Console Name | `gls_support_name` |  | `` | Shown in the console list. Blank: callsign and aircraft name. |
| Aircraft Class | `gls_support_class` |  | `` | Used only when no aircraft is synced to the module (Zeus, quick setup). Default loadout of that class. |
| Flight Size | `gls_support_flight` |  | `2` | Aircraft sent per call. Each carries the full template loadout. |
| Max Passes | `gls_support_passes` |  | `3` | Most attack passes a caller can ask for in one sortie. |
| Sorties | `gls_support_sorties` |  | `-1` | How many times this flight can be called. -1 = unlimited. |
| Cooldown (s) | `gls_support_cooldown` |  | `-1` | After a sortie ends, seconds before the flight can be called again. -1 = CBA setting. |
| Time On Target, Ground (s) | `gls_support_tot` |  | `-1` | Seconds from a strike call to the first aircraft over the target when the flight launches for it (also the time to reach the stack). -1 = CBA setting. |
| Time On Target, Stack (s) | `gls_support_totStack` |  | `-1` | Seconds from a strike call to the first aircraft over the target while the flight holds in the stack. -1 = CBA setting. |
| Call Condition | `gls_support_cond` |  | `` | SQF returning true when this flight may be called (_this = caller). Blank: the CBA CAS condition. Example: missionNamespace getVariable ['GLS_prairieFireDeclared', false] |
| Side | `gls_support_side` |  | `0` | Side that can call this flight. |
| Callsign | `gls_support_callsign` |  | `Kingbee` | Radio callsign, e.g. Kingbee. |
| Console Name | `gls_support_name` |  | `` | Shown in the console list. Blank: callsign and helicopter name. |
| Helicopter Class | `gls_support_class` |  | `` | Used only when no helicopter is synced to the module. |
| Flight Size | `gls_support_flight` |  | `1` | Helicopters sent per call. A second ship lands 40 m beside the first. |
| Sorties | `gls_support_sorties` |  | `-1` | How many times this flight can be called. -1 = unlimited. |
| Cooldown (s) | `gls_support_cooldown` |  | `-1` | After the flight leaves, seconds before it can be called again. -1 = CBA setting. |
| Time To Pickup (s) | `gls_support_tot` |  | `-1` | Seconds from the call to touchdown at the pickup zone. -1 = CBA setting. |
| Call Condition | `gls_support_cond` |  | `` | SQF returning true when this flight may be called (_this = caller). Blank: the CBA transport condition. |
| Side | `gls_support_side` |  | `0` | Side that can call this battery. |
| Callsign | `gls_support_callsign` |  | `Redleg` | Radio callsign of the battery, e.g. Redleg. |
| Console Name | `gls_support_name` |  | `` | Shown in the console list. Blank: callsign and gun name. |
| Gun Class | `gls_support_class` |  | `` | Used only when no gun is synced to the module (its default magazines are the battery's ammunition). |
| Guns | `gls_support_flight` |  | `4` | Tubes in the battery: each fires its rounds per volley; a line sheaf spreads them along the line. |
| Fire Missions | `gls_support_sorties` |  | `-1` | How many fire missions (adjust plus fire for effect counts as one, an illumination mission as one). -1 = unlimited. |
| Cooldown (s) | `gls_support_cooldown` |  | `-1` | After a mission ends, seconds before the battery takes the next one. -1 = CBA setting. |
| Time To First Round (s) | `gls_support_tot` |  | `-1` | Seconds from the call to 'shot' (computing the mission, laying the guns). -1 = CBA setting. |
| Call Condition | `gls_support_cond` |  | `` | SQF returning true when this battery may be called (_this = caller). Blank: the CBA artillery condition. |
| Side | `gls_support_side` |  | `0` | Side that can call this flight. |
| Callsign | `gls_support_callsign` |  | `Pony Express` | Radio callsign of the jump ship. |
| Console Name | `gls_support_name` |  | `` | Shown in the console list. Blank: callsign and helicopter name. |
| Aircraft Class | `gls_support_class` |  | `` | Used only when no aircraft is synced to the module. |
| Sorties | `gls_support_sorties` |  | `-1` | How many times this flight can be called. -1 = unlimited. |
| Cooldown (s) | `gls_support_cooldown` |  | `-1` | After a drop, seconds before the jump ship can be called again. -1 = CBA setting. |
| Time To Drop (s) | `gls_support_tot` |  | `-1` | Seconds from the call to the green light over the drop zone. -1 = CBA setting. |
| Call Condition | `gls_support_cond` |  | `` | SQF returning true when this jump ship may be called (_this = caller). Blank: the CBA paradrop condition. |
| Side | `gls_support_side` |  | `0` | Side that can call this flight. |
| Callsign | `gls_support_callsign` |  | `Mailman` | Radio callsign of the supply aircraft. |
| Console Name | `gls_support_name` |  | `` | Shown in the console list. Blank: callsign and helicopter name. |
| Aircraft Class | `gls_support_class` |  | `` | Used only when no aircraft is synced to the module. |
| Sorties | `gls_support_sorties` |  | `-1` | How many times this flight can be called. -1 = unlimited. |
| Cooldown (s) | `gls_support_cooldown` |  | `-1` | After a drop, seconds before the next one. -1 = CBA setting. |
| Time To Drop (s) | `gls_support_tot` |  | `-1` | Seconds from the call to the bundle leaving the aircraft over the drop point. -1 = CBA setting. |
| Crate Class | `gls_support_crate` |  | `B_supplyCrate_F` | Container dropped for custom crates (a preset drops in its own crate's class). |
| Allowed: Ammunition | `gls_support_wlAmmo` |  | `` | Comma-separated classnames a custom crate may hold from ammunition (magazines). Blank: everything in the game. Write NONE to offer nothing from this category. |
| Allowed: Grenades and explosives | `gls_support_wlGren` |  | `` | Comma-separated classnames a custom crate may hold from grenades and explosives. Blank: everything in the game. Write NONE to offer nothing from this category. |
| Allowed: Medical | `gls_support_wlMed` |  | `` | Comma-separated classnames a custom crate may hold from medical. Blank: everything in the game. Write NONE to offer nothing from this category. |
| Allowed: Weapons | `gls_support_wlWeap` |  | `` | Comma-separated classnames a custom crate may hold from weapons. Blank: everything in the game. Write NONE to offer nothing from this category. |
| Allowed: Uniforms | `gls_support_wlUni` |  | `` | Comma-separated classnames a custom crate may hold from uniforms. Blank: everything in the game. Write NONE to offer nothing from this category. |
| Allowed: Vests and webbing | `gls_support_wlVest` |  | `` | Comma-separated classnames a custom crate may hold from vests and webbing. Blank: everything in the game. Write NONE to offer nothing from this category. |
| Allowed: Headgear | `gls_support_wlHead` |  | `` | Comma-separated classnames a custom crate may hold from headgear. Blank: everything in the game. Write NONE to offer nothing from this category. |
| Allowed: Backpacks | `gls_support_wlPack` |  | `` | Comma-separated classnames a custom crate may hold from backpacks. Blank: everything in the game. Write NONE to offer nothing from this category. |
| Allowed: Special equipment | `gls_support_wlGear` |  | `` | Comma-separated classnames a custom crate may hold from special equipment (binoculars, NVGs, radios, tools, glasses...). Blank: everything in the game. Write NONE to offer nothing from this category. |
| Call Condition | `gls_support_cond` |  | `` | SQF returning true when a drop may be called (_this = caller). Blank: the CBA logistics condition. |


---

## gls_travel


### `AttributeCategories`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Light Insertion Board | `gls_light_board` | Checkbox | `false` | Players at this object can set the clock to first light (just after sunrise) or last light (just before sunset) for an insertion. Offsets: Addon Options > GLS Travel > Light Insertion. |

### `Attributes`

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Station Name | `gls_shuttle_name` |  | `Station` | Shown in the Fly to ... actions and the travel card, e.g. FOB, Main Airfield. |
| Helicopter | `gls_shuttle_class` |  | `B_Heli_Transport_01_F` | Parked helicopter spawned at this station, also flown in the travel cinematic. Helicopter (custom) below wins when filled. |
| Action Color | `gls_shuttle_color` |  | `#77DD77` | Color of the Fly to <this station> action text. Action Color (custom) below wins when filled. |
| Arrival Side | `gls_shuttle_side` |  | `90` | Where travelers arriving here are placed beside the helicopter (no arrival object synced). |
| Arrival Distance (m) | `gls_shuttle_dist` |  | `9` | Distance from the helicopter's center to the arrival point. |
| Locked | `gls_shuttle_locked` |  | `true` | Players cannot get in or fly the parked helicopter. |
| Invulnerable | `gls_shuttle_safe` |  | `true` | The parked helicopter cannot be damaged. |
| Helicopter (custom) | `gls_shuttle_classCustom` |  | `` | Any helicopter classname. Wins over the Helicopter list when filled. |
| Action Color (custom) | `gls_shuttle_colorCustom` |  | `` | Hex color, e.g. #C080FF. Wins over the Action Color list when filled. |

---

## gls_mountain

Structures (`gls_mountain_wall20`, `gls_mountain_tower40`, Metal Construction also on `gls_mountain_netbar`) and anchors (`gls_mountain_anchor`).

| Attribute | Property | Control | Default | Tooltip |
|---|---|---|---|---|
| Metal Construction | `gls_mountain_metal` | Checkbox | `false` | Painted steel frame instead of timber. The rappel face stays wood. |
| Slogan | `gls_mountain_slogan` | Checkbox | `false` | Paint the three lines below across the middle of the rappel face. |
| Slogan Line 1 | `gls_mountain_l1` | Edit | `'VICTORY'` | Top line. Commas, quotes and brackets are left out. |
| Slogan Line 2 | `gls_mountain_l2` | Edit | `'STARTS'` | Middle line. Empty: no line. |
| Slogan Line 3 | `gls_mountain_l3` | Edit | `'HERE'` | Bottom line. Empty: no line. |
| Slogan Font | `gls_mountain_font` | Combo | `'PuristaBold'` | Font of the slogan. |
| Slogan Color | `gls_mountain_color` | Combo | `'#000000'` | Paint color of the slogan (no background: it sits on the boards). |
| Slogan Background | `gls_mountain_bg` | Combo | `'#00000000'` | Clear: only the letters, the boards show through. Boards: letters on a flat panel the color of the boards (use it if Clear shows a black box on your setup). |
| Image | `gls_mountain_image` | Edit | `''` | Texture path of a unit logo or crest (.paa / .jpg, square; _ca with alpha for a cut-out). Empty: no image. |
| Image Position | `gls_mountain_imgPos` | Combo | `0` | Center of the face (behind the slogan), or the upper / left or lower / right spot (40 ft: above / below the slogan; 20 ft: left / right of it). |
| Slogan Font (custom) | `gls_mountain_fontCustom` | Edit | `''` | Any Arma font class name (wins over the dropdown when filled). |
| Slogan Color (custom) | `gls_mountain_colorCustom` | Edit | `''` | Any hex color, e.g. #2a3b5c (wins over the dropdown when filled). |
| Net Hung at Start | `gls_mountain_rigStart` | Checkbox | `true` | A cargo net hangs from the spar when the mission starts. Off: players hang their own (needs a Cargo Net unless the CBA setting says otherwise). |
| Metal Construction | `gls_mountain_metal` | Checkbox | `false` | Steel spar instead of timber. |
| Ropes Rigged at Start | `gls_mountain_rigStart` | Checkbox | `true` | Every rope lane has its rope hanging when the mission starts. Off: players rig their own (needs a Rappelling Rope unless the CBA setting says otherwise). |
| Rappel Face | `gls_mountain_type` | Combo | `0` | Wall: the rider stands out from a wall and can push off. Free: the rope hangs clear. Auto: a wall within 1 m behind the rope counts as a wall. |
| Rigged at Start | `gls_mountain_rigStart` | Combo | `1` | What hangs from the plate when the mission starts. Nothing: players rig a rope or hang a cargo net themselves. |
