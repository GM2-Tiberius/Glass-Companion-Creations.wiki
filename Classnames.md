# Classname inventory

Every class the GLS addons define, grouped by addon and by config root. Generated from the
shipped `config.cpp` files, so it matches what the game actually loads.

Arma is case sensitive. Classnames are lowercase unless the table says otherwise - copy them verbatim.

**2835 classes across 20 addons.**

| Addon | Classes | Jump |
|---|---:|---|
| `gls_props` | 470 | [inventory](#gls_props) |
| `gls_signals` | 122 | [inventory](#gls_signals) |
| `gls_signals_vn` | 63 | [inventory](#gls_signals_vn) |
| `gls_medical` | 116 | [inventory](#gls_medical) |
| `gls_recondo` | 7 | [inventory](#gls_recondo) |
| `gls_cbrn` | 80 | [inventory](#gls_cbrn) |
| `gls_landnav` | 177 | [inventory](#gls_landnav) |
| `gls_armory` | 478 | [inventory](#gls_armory) |
| `gls_briefing` | 262 | [inventory](#gls_briefing) |
| `gls_support` | 110 | [inventory](#gls_support) |
| `gls_travel` | 15 | [inventory](#gls_travel) |
| `gls_markers` | 35 | [inventory](#gls_markers) |
| `gls_mountain` | 301 | [inventory](#gls_mountain) |
| `gls_fishing` | 231 | [inventory](#gls_fishing) |
| `gls_sustain` | 219 | [inventory](#gls_sustain) |
| `gls_fauna` | 60 | [inventory](#gls_fauna) |
| `gls_fauna_ace` | 2 | [inventory](#gls_fauna_ace) |
| `gls_tracker` | 15 | [inventory](#gls_tracker) |
| `gls_trade` | 53 | [inventory](#gls_trade) |
| `gls_headlamp` | 19 | [inventory](#gls_headlamp) |


---

## gls_props

*GLS Props* - 470 classes.

### Registered in CfgPatches

These are the classes the engine advertises to Zeus and the editor.

<details><summary><code>units[]</code> - 178 entries</summary>

- `gls_litter`
- `item_gls_bracelet`
- `gls_table_wood_18`
- `gls_table_wood_12`
- `gls_table_folding`
- `gls_table_plastic_sq09`
- `gls_table_plastic_sq12`
- `gls_table_plastic_12`
- `gls_table_plastic_18`
- `gls_workbench_wood`
- `gls_workbench_gunsmith`
- `gls_gunmat_car15`
- `gls_gunmat_ak47`
- `gls_shelf_steel`
- `gls_shelf_wood_12`
- `gls_shelf_wood_24`
- `gls_bookshelf_09`
- `gls_bookshelf_12`
- `gls_bookshelf_15`
- `gls_rack_wood_24`
- `gls_rack_pallet_1`
- `gls_rack_pallet_2`
- `item_gls_lighter_sog`
- `item_gls_lighter_plain`
- `item_gls_lighter_glass`
- `item_gls_lighter_skull`
- `item_gls_lighter_army`
- `item_gls_lighter_usaf`
- `item_gls_lighter_usmc`
- `item_gls_lighter_navy`
- `item_gls_cigs_glass_20`
- `item_gls_cigs_glass_5`
- `item_gls_cigs_marlbury_20`
- `item_gls_cigs_marlbury_5`
- `item_gls_cigs_strafe_20`
- `item_gls_cigs_strafe_5`
- `item_gls_cigs_dromedary_20`
- `item_gls_cigs_dromedary_5`
- `item_gls_cigs_pallmile_20`
- `item_gls_cigs_pallmile_5`
- `item_gls_cigs_kold_20`
- `item_gls_cigs_kold_5`
- `item_gls_photo_dad`
- `gls_sensor_turd_obj`
- `gls_sensor_minisid_obj`
- `gls_sensor_relay_obj`
- `gls_module_airentry`
- `gls_module_airexit`
- `gls_doc_prop_sheet`
- `gls_doc_prop_notebook`
- `gls_doc_prop_folder`
- `item_gls_book_rtlh`
- `item_gls_book_bible`
- `item_gls_book_testament`
- `item_gls_book_quran`
- `item_gls_book_tanakh`
- `item_gls_book_constitution`
- `item_gls_relsym_glass`
- `item_gls_relsym_cross`
- `item_gls_relsym_crescent`
- `item_gls_relsym_om`
- `item_gls_relsym_dharma`
- `item_gls_relsym_yinyang`
- `item_gls_relsym_khanda`
- `item_gls_relsym_david`
- `item_gls_relsym_hammer`
- `item_gls_relsym_dollar`
- `item_gls_relsym_rosary`
- `item_gls_nightingale`
- `item_gls_blackjack`
- `gls_nightingale_device`
- `item_gls_sensor_turd`
- `item_gls_sensor_minisid`
- `item_gls_sensor_relay`
- `item_gls_sensor_receiver`
- `item_gls_sensor_receiver_gps`
- `item_gls_drug_baggie`
- `item_gls_drug_kilo`
- `item_gls_drug_weed_bale`
- `item_gls_drug_heroin_brick`
- `item_gls_drug_opium_block`
- `item_gls_drug_pills`
- `item_gls_val_goldbar`
- `item_gls_val_goldbar_400`
- `item_gls_val_goldbar_reich`
- `item_gls_val_gems`
- `item_gls_val_diamonds`
- `item_gls_val_bonds`
- `item_gls_val_ledger`
- `item_gls_bm_cigs`
- `item_gls_bm_gin`
- `item_gls_bm_whisky`
- `item_gls_bm_rum`
- `item_gls_bm_vodka`
- `item_gls_bm_documents`
- `item_gls_cash_stack_usd`
- `item_gls_cash_stack_eur`
- `item_gls_cash_stack_cop`
- `item_gls_cash_stack_rub`
- `item_gls_cash_stack_cny`
- `item_gls_cash_stack_chf`
- `item_gls_cash_stack_mpc`
- `item_gls_cash_brick_usd`
- `item_gls_cash_brick_eur`
- `item_gls_cash_brick_cop`
- `item_gls_cash_brick_rub`
- `item_gls_cash_brick_cny`
- `item_gls_cash_brick_chf`
- `item_gls_cash_brick_mpc`
- `item_gls_cash_note_usd`
- `item_gls_cash_note_mpc`
- `item_gls_cash_note_eur`
- `item_gls_cash_note_chf`
- `item_gls_cash_note_rub`
- `item_gls_cash_note_cny`
- `item_gls_cash_note_cop`
- `gls_drug_suitcase`
- `gls_drug_suitcase_open`
- `gls_cash_briefcase`
- `gls_cash_briefcase_open`
- `gls_bm_cigs_case`
- `gls_bm_liquor_case`
- `gls_drug_cutting_table`
- `gls_drug_pallet`
- `gls_drug_bale_stack`
- `gls_val_goldbar_stack`
- `item_gls_intel_orders`
- `item_gls_intel_roster`
- `item_gls_intel_manifest`
- `item_gls_intel_map`
- `item_gls_intel_letter_home`
- `item_gls_intel_letter_from`
- `item_gls_intel_diary`
- `item_gls_intel_political`
- `item_gls_intel_manual`
- `item_gls_intel_travel_pass`
- `item_gls_intel_coupons`
- `item_gls_intel_leaflet`
- `item_gls_intel_signals`
- `item_gls_intel_certificate`
- `item_gls_intel_id_card`
- `item_gls_intel_photo_family`
- `item_gls_intel_photo_unit`
- `item_gls_intel_party_card`
- `item_gls_intel_tab_infantry`
- `item_gls_intel_tab_artillery`
- `item_gls_intel_tab_sapper`
- `item_gls_intel_tab_signal`
- `item_gls_intel_tab_air_defense`
- `item_gls_intel_tab_medical`
- `item_gls_intel_helmet_star`
- `item_gls_intel_belt_buckle`
- `item_gls_intel_flag_patch`
- `item_gls_intel_badge_merit`
- `item_gls_intel_badge_veteran`
- `item_gls_intel_penicillin`
- `item_gls_intel_sulfa`
- `item_gls_intel_dressing`
- `item_gls_intel_quinine`
- `item_gls_intel_compass`
- `item_gls_intel_watch`
- `item_gls_intel_flashlight`
- `item_gls_intel_manifesto`
- `item_gls_intel_uncle_ho_pin`
- `item_gls_intel_cigarettes`
- `item_gls_intel_mess_tin`
- `item_gls_intel_sandals`
- `item_gls_intel_rice_ball`
- `item_gls_intel_russian_manual`
- `item_gls_intel_crate_label`
- `item_gls_intel_mask_filter`
- `item_gls_intel_decon_kit`
- `item_gls_intel_rubber_gloves`
- `item_gls_intel_indicator_papers`
- `item_gls_intel_handling_sheet`
- `item_gls_intel_consignment`
- `item_gls_intel_ointment`
- `item_gls_intel_face_cloth`

</details>

<details><summary><code>weapons[]</code> - 29 entries</summary>

- `gls_book_rtlh`
- `gls_book_bible`
- `gls_book_testament`
- `gls_book_quran`
- `gls_book_tanakh`
- `gls_book_constitution`
- `gls_relsym_glass`
- `gls_relsym_cross`
- `gls_relsym_crescent`
- `gls_relsym_om`
- `gls_relsym_dharma`
- `gls_relsym_yinyang`
- `gls_relsym_khanda`
- `gls_relsym_david`
- `gls_relsym_hammer`
- `gls_relsym_dollar`
- `gls_relsym_rosary`
- `gls_bracelet`
- `gls_lighter_sog`
- `gls_lighter_plain`
- `gls_lighter_glass`
- `gls_cigs_glass_20`
- `gls_cigs_glass_5`
- `gls_photo_dad`
- `gls_sensor_turd`
- `gls_sensor_minisid`
- `gls_sensor_relay`
- `gls_sensor_receiver`
- `gls_sensor_receiver_gps`

</details>


### CfgMagazines (magazines, carried items)

**Top-level (114)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_blackjack` | Blackjack POW Trap | CA_Magazine | 2 |  |
| `gls_bm_cigs` | Cigarette Carton | CA_Magazine | 2 |  |
| `gls_bm_documents` | Forged Documents | CA_Magazine | 2 |  |
| `gls_bm_gin` | Bottle (Gin) | CA_Magazine | 2 |  |
| `gls_bm_rum` | Bottle (Rum) | CA_Magazine | 2 |  |
| `gls_bm_vodka` | Bottle (Vodka) | CA_Magazine | 2 |  |
| `gls_bm_whisky` | Bottle (Whisky) | CA_Magazine | 2 |  |
| `gls_cash_brick_chf` | Cash Brick (Swiss Francs) | CA_Magazine | 2 |  |
| `gls_cash_brick_cny` | Cash Brick (Chinese Yuan) | CA_Magazine | 2 |  |
| `gls_cash_brick_cop` | Cash Brick (Colombian Pesos) | CA_Magazine | 2 |  |
| `gls_cash_brick_eur` | Cash Brick (Euros) | CA_Magazine | 2 |  |
| `gls_cash_brick_mpc` | Cash Brick (Military Payment Certificates) | CA_Magazine | 2 |  |
| `gls_cash_brick_rub` | Cash Brick (Russian Rubles) | CA_Magazine | 2 |  |
| `gls_cash_brick_usd` | Cash Brick (US Dollars) | CA_Magazine | 2 |  |
| `gls_cash_note_chf` | Cash Note (Swiss Francs, CHF 10) | CA_Magazine | 2 |  |
| `gls_cash_note_cny` | Cash Note (Chinese Yuan, CNY 10) | CA_Magazine | 2 |  |
| `gls_cash_note_cop` | Cash Note (Colombian Pesos, COP 5,000) | CA_Magazine | 2 |  |
| `gls_cash_note_eur` | Cash Note (Euros, EUR 5) | CA_Magazine | 2 |  |
| `gls_cash_note_mpc` | Cash Note (Military Payment Certificates, $1) | CA_Magazine | 2 |  |
| `gls_cash_note_rub` | Cash Note (Russian Rubles, RUB 100) | CA_Magazine | 2 |  |
| `gls_cash_note_usd` | Cash Note (US Dollars, $1) | CA_Magazine | 2 |  |
| `gls_cash_stack_chf` | Cash Stack (Swiss Francs) | CA_Magazine | 2 |  |
| `gls_cash_stack_cny` | Cash Stack (Chinese Yuan) | CA_Magazine | 2 |  |
| `gls_cash_stack_cop` | Cash Stack (Colombian Pesos) | CA_Magazine | 2 |  |
| `gls_cash_stack_eur` | Cash Stack (Euros) | CA_Magazine | 2 |  |
| `gls_cash_stack_mpc` | Cash Stack (Military Payment Certificates) | CA_Magazine | 2 |  |
| `gls_cash_stack_rub` | Cash Stack (Russian Rubles) | CA_Magazine | 2 |  |
| `gls_cash_stack_usd` | Cash Stack (US Dollars) | CA_Magazine | 2 |  |
| `gls_cigs_dromedary_20` | Cigarettes, Dromedary (20) | CA_Magazine | 2 |  |
| `gls_cigs_dromedary_5` | Cigarettes, Dromedary (5) | CA_Magazine | 2 |  |
| `gls_cigs_kold_20` | Cigarettes, Kold (20) | CA_Magazine | 2 |  |
| `gls_cigs_kold_5` | Cigarettes, Kold (5) | CA_Magazine | 2 |  |
| `gls_cigs_marlbury_20` | Cigarettes, Marlbury (20) | CA_Magazine | 2 |  |
| `gls_cigs_marlbury_5` | Cigarettes, Marlbury (5) | CA_Magazine | 2 |  |
| `gls_cigs_pallmile_20` | Cigarettes, Pall Mile (20) | CA_Magazine | 2 |  |
| `gls_cigs_pallmile_5` | Cigarettes, Pall Mile (5) | CA_Magazine | 2 |  |
| `gls_cigs_strafe_20` | Cigarettes, Lucky Strafe (20) | CA_Magazine | 2 |  |
| `gls_cigs_strafe_5` | Cigarettes, Lucky Strafe (5) | CA_Magazine | 2 |  |
| `gls_doc_dossier` | Document (Folder) | gls_doc_sheet |  |  |
| `gls_doc_letter` | Document (Letter) | gls_doc_sheet |  |  |
| `gls_doc_manual` | Document (Field Manual) | gls_doc_sheet |  |  |
| `gls_doc_notebook` | Document (Pocket Notebook) | gls_doc_sheet |  |  |
| `gls_doc_sheet` | Document (Typed Sheet) | CA_Magazine | 2 |  |
| `gls_drug_baggie` | Baggie (White Powder) | CA_Magazine | 2 |  |
| `gls_drug_heroin_brick` | Brick (Heroin) | CA_Magazine | 2 |  |
| `gls_drug_kilo` | Kilo (Cocaine) | CA_Magazine | 2 |  |
| `gls_drug_opium_block` | Block (Opium) | CA_Magazine | 2 |  |
| `gls_drug_pills` | Pill Jar | CA_Magazine | 2 |  |
| `gls_drug_weed_bale` | Bale (Marijuana) | CA_Magazine | 2 |  |
| `gls_intel_badge_merit` | Determined to Win Badge | CA_Magazine | 2 |  |
| `gls_intel_badge_veteran` | Veteran's Pin | CA_Magazine | 2 |  |
| `gls_intel_belt_buckle` | Star Belt Buckle | CA_Magazine | 2 |  |
| `gls_intel_certificate` | Award Certificate | CA_Magazine | 2 |  |
| `gls_intel_cigarettes` | Cigarette Pack | CA_Magazine | 2 |  |
| `gls_intel_compass` | Soviet Compass | CA_Magazine | 2 |  |
| `gls_intel_consignment` | Consignment Slip | CA_Magazine | 2 |  |
| `gls_intel_coupons` | Ration Coupons | CA_Magazine | 2 |  |
| `gls_intel_crate_label` | Crate Label | CA_Magazine | 2 |  |
| `gls_intel_decon_kit` | Decontamination Packet | CA_Magazine | 2 |  |
| `gls_intel_diary` | Soldier's Notebook | CA_Magazine | 2 |  |
| `gls_intel_dressing` | Field Dressing | CA_Magazine | 2 |  |
| `gls_intel_face_cloth` | Porter's Face Cloth | CA_Magazine | 2 |  |
| `gls_intel_flag_patch` | Front Flag Patch | CA_Magazine | 2 |  |
| `gls_intel_flashlight` | Chinese Flashlight | CA_Magazine | 2 |  |
| `gls_intel_handling_sheet` | Handling Instructions | CA_Magazine | 2 |  |
| `gls_intel_helmet_star` | Helmet Badge | CA_Magazine | 2 |  |
| `gls_intel_id_card` | Military ID Card | CA_Magazine | 2 |  |
| `gls_intel_indicator_papers` | Indicator Papers | CA_Magazine | 2 |  |
| `gls_intel_leaflet` | Safe Conduct Leaflet | CA_Magazine | 2 |  |
| `gls_intel_letter_from` | Letter from Home | CA_Magazine | 2 |  |
| `gls_intel_letter_home` | Letter Home | CA_Magazine | 2 |  |
| `gls_intel_manifest` | Supply Manifest | CA_Magazine | 2 |  |
| `gls_intel_manifesto` | Communist Manifesto | CA_Magazine | 2 |  |
| `gls_intel_manual` | Field Manual | CA_Magazine | 2 |  |
| `gls_intel_map` | Marked Map | CA_Magazine | 2 |  |
| `gls_intel_mask_filter` | Gas Mask Filter | CA_Magazine | 2 |  |
| `gls_intel_mess_tin` | Mess Tin | CA_Magazine | 2 |  |
| `gls_intel_ointment` | Burn Ointment | CA_Magazine | 2 |  |
| `gls_intel_orders` | Handwritten Orders | CA_Magazine | 2 |  |
| `gls_intel_party_card` | Party Membership Card | CA_Magazine | 2 |  |
| `gls_intel_penicillin` | Penicillin Vial | CA_Magazine | 2 |  |
| `gls_intel_photo_family` | Family Photograph | CA_Magazine | 2 |  |
| `gls_intel_photo_unit` | Group Photograph | CA_Magazine | 2 |  |
| `gls_intel_political` | Political Study Notes | CA_Magazine | 2 |  |
| `gls_intel_quinine` | Quinine Bottle | CA_Magazine | 2 |  |
| `gls_intel_rice_ball` | Rice Ration | CA_Magazine | 2 |  |
| `gls_intel_roster` | Unit Roster | CA_Magazine | 2 |  |
| `gls_intel_rubber_gloves` | Rubber Gloves | CA_Magazine | 2 |  |
| `gls_intel_russian_manual` | Russian Manual | CA_Magazine | 2 |  |
| `gls_intel_sandals` | Tire Sandals | CA_Magazine | 2 |  |
| `gls_intel_signals` | Signal Sheet | CA_Magazine | 2 |  |
| `gls_intel_sulfa` | Sulfa Tablets | CA_Magazine | 2 |  |
| `gls_intel_tab_air_defense` | Collar Tab (Air Defense) | CA_Magazine | 2 |  |
| `gls_intel_tab_artillery` | Collar Tab (Artillery) | CA_Magazine | 2 |  |
| `gls_intel_tab_infantry` | Collar Tab (Infantry) | CA_Magazine | 2 |  |
| `gls_intel_tab_medical` | Collar Tab (Medical) | CA_Magazine | 2 |  |
| `gls_intel_tab_sapper` | Collar Tab (Sapper) | CA_Magazine | 2 |  |
| `gls_intel_tab_signal` | Collar Tab (Signal) | CA_Magazine | 2 |  |
| `gls_intel_travel_pass` | Travel Pass | CA_Magazine | 2 |  |
| `gls_intel_uncle_ho_pin` | Portrait Pin | CA_Magazine | 2 |  |
| `gls_intel_watch` | Chinese Wristwatch | CA_Magazine | 2 |  |
| `gls_lighter_army` | Lighter (U.S. Army) | CA_Magazine | 2 |  |
| `gls_lighter_navy` | Lighter (U.S. Navy) | CA_Magazine | 2 |  |
| `gls_lighter_skull` | Lighter (Skull) | CA_Magazine | 2 |  |
| `gls_lighter_usaf` | Lighter (U.S. Air Force) | CA_Magazine | 2 |  |
| `gls_lighter_usmc` | Lighter (U.S. Marine Corps) | CA_Magazine | 2 |  |
| `gls_nightingale` | Nightingale Device | CA_Magazine | 2 |  |
| `gls_val_bonds` | Bearer Bonds | CA_Magazine | 2 |  |
| `gls_val_diamonds` | Conflict Diamonds | CA_Magazine | 2 |  |
| `gls_val_gems` | Gemstone Pouch | CA_Magazine | 2 |  |
| `gls_val_goldbar` | Gold Bar (1 kg) | CA_Magazine | 2 |  |
| `gls_val_goldbar_400` | Gold Bar (400 oz) | CA_Magazine | 2 |  |
| `gls_val_goldbar_reich` | Gold Bar (Reichsbank) | CA_Magazine | 2 |  |
| `gls_val_ledger` | Account Ledger | CA_Magazine | 2 |  |


### CfgVehicles (objects, items, modules, ACE actions)

**Top-level (185)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_blackjack_place` | Blackjack POW Trap | ACE_Explosives_Place |  |  |
| `gls_bm_cigs_case` | Cigarette Case | gls_contra_box_base | 2 | gls_subcat_contra_bm |
| `gls_bm_liquor_case` | Liquor Case | gls_contra_box_base | 2 | gls_subcat_contra_bm |
| `gls_book_base` |  | NonStrategic | 0 | gls_subcat_books |
| `gls_bookshelf_09` | Bookshelf (0.9 m) | gls_furn_base | 2 |  |
| `gls_bookshelf_12` | Bookshelf (1.2 m) | gls_furn_base | 2 |  |
| `gls_bookshelf_15` | Bookshelf (1.5 m) | gls_furn_base | 2 |  |
| `gls_bookshelf_door_l` | Bookshelf Door, Left Hinge (2m Doorway) | gls_furn_base | 2 |  |
| `gls_bookshelf_door_r` | Bookshelf Door, Right Hinge (2m Doorway) | gls_furn_base | 2 |  |
| `gls_cash_briefcase` | Briefcase (Cash) | gls_contra_box_base | 2 | gls_subcat_contra_cash |
| `gls_cash_briefcase_open` | Briefcase (Cash, Open) | gls_contra_box_base | 2 | gls_subcat_contra_cash |
| `gls_contra_box_base` |  | ReammoBox_F | 0 |  |
| `gls_doc_prop_folder` | Document, Folder | gls_book_base | 2 |  |
| `gls_doc_prop_notebook` | Document, Pocket Notebook | gls_book_base | 2 |  |
| `gls_doc_prop_sheet` | Document, Typed Sheet | gls_book_base | 2 |  |
| `gls_drug_bale_stack` | Bale Stack (Tarp) | gls_contra_box_base | 2 | gls_subcat_contra_drugs |
| `gls_drug_cutting_table` | Cutting Table | ThingX | 2 | gls_subcat_contra_drugs |
| `gls_drug_pallet` | Kilo Pallet | gls_contra_box_base | 2 | gls_subcat_contra_drugs |
| `gls_drug_suitcase` | Suitcase (Kilos) | gls_contra_box_base | 2 | gls_subcat_contra_drugs |
| `gls_drug_suitcase_open` | Suitcase (Kilos, Open) | gls_contra_box_base | 2 | gls_subcat_contra_drugs |
| `gls_furn_base` |  | NonStrategic | 0 | gls_subcat_furniture |
| `gls_gunmat_ak47` | Gun Mat (AK-47) | gls_furn_base | 2 |  |
| `gls_gunmat_car15` | Gun Mat (CAR-15) | gls_furn_base | 2 |  |
| `gls_litter` | Porter Litter (Bamboo) | ThingX | 2 | gls_subcat_logistics |
| `gls_module_airentry` | Ambience - Air Traffic (Entry) | Module_F | 2 |  |
| `gls_module_airexit` | Ambience - Air Traffic (Exit) | Module_F | 2 |  |
| `gls_nightingale_device` | Nightingale Device (Placed) | ThingX | 2 | gls_subcat_equipment |
| `gls_nightingale_place` | Nightingale Device | ACE_Explosives_Place |  |  |
| `gls_rack_pallet_1` | Pallet Rack (2.7 m, 1 Level) | gls_furn_base | 2 |  |
| `gls_rack_pallet_2` | Pallet Rack (2.7 m, 2 Levels) | gls_furn_base | 2 |  |
| `gls_rack_wood_24` | Storage Rack, Wood (2.4 m, 2 Levels) | gls_furn_base | 2 |  |
| `gls_sensor_minisid_obj` | Sensor (MINISID, Planted) | gls_sensor_turd_obj |  |  |
| `gls_sensor_relay_obj` | Sensor (Relay, Planted) | gls_sensor_minisid_obj |  |  |
| `gls_sensor_turd_obj` | Sensor (Dung, Planted) | ThingX | 2 | gls_subcat_equipment |
| `gls_shelf_steel` | Shelving Unit, Steel (1.2 m, 5 Shelves) | gls_furn_base | 2 |  |
| `gls_shelf_wood_12` | Shelving Unit, Wood (1.2 m, 3 Shelves) | gls_furn_base | 2 |  |
| `gls_shelf_wood_24` | Shelving Unit, Wood (2.4 m, 4 Shelves) | gls_furn_base | 2 |  |
| `gls_table_folding` | Table, Folding, Hardboard (1.8 m) | gls_furn_base | 2 |  |
| `gls_table_plastic_12` | Table, Plastic (1.2 m) | gls_furn_base | 2 |  |
| `gls_table_plastic_18` | Table, Plastic (1.8 m) | gls_furn_base | 2 |  |
| `gls_table_plastic_sq09` | Table, Plastic (0.9 m Square) | gls_furn_base | 2 |  |
| `gls_table_plastic_sq12` | Table, Plastic (1.2 m Square) | gls_furn_base | 2 |  |
| `gls_table_wood_12` | Table, Wood (1.2 m) | gls_furn_base | 2 |  |
| `gls_table_wood_18` | Table, Wood (1.8 m) | gls_furn_base | 2 |  |
| `gls_val_goldbar_stack` | Gold Bars (Stack) | gls_contra_box_base | 2 | gls_subcat_contra_cash |
| `gls_workbench_gunsmith` | Workbench, Gunsmith (1.8 m) | gls_furn_base | 2 |  |
| `gls_workbench_wood` | Workbench, Wood (2.4 m) | gls_furn_base | 2 |  |
| `item_gls_blackjack` | Blackjack POW Trap (Item) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_bm_cigs` | Cigarette Carton | Item_Base_F | 2 | gls_subcat_contra_bm |
| `item_gls_bm_documents` | Forged Documents | Item_Base_F | 2 | gls_subcat_contra_bm |
| `item_gls_bm_gin` | Bottle (Gin) | Item_Base_F | 2 | gls_subcat_contra_bm |
| `item_gls_bm_rum` | Bottle (Rum) | Item_Base_F | 2 | gls_subcat_contra_bm |
| `item_gls_bm_vodka` | Bottle (Vodka) | Item_Base_F | 2 | gls_subcat_contra_bm |
| `item_gls_bm_whisky` | Bottle (Whisky) | Item_Base_F | 2 | gls_subcat_contra_bm |
| `item_gls_book_bible` | Religious Book, Bible | item_gls_book_rtlh |  |  |
| `item_gls_book_constitution` | The United States Constitution and Selected Writings | item_gls_book_rtlh |  |  |
| `item_gls_book_quran` | Religious Book, Quran | item_gls_book_rtlh |  |  |
| `item_gls_book_rtlh` | Handbook, RT Leader's | Item_Base_F | 2 | gls_subcat_books |
| `item_gls_book_tanakh` | Religious Book, Tanakh | item_gls_book_rtlh |  |  |
| `item_gls_book_testament` | Religious Book, New Testament | item_gls_book_rtlh |  |  |
| `item_gls_bracelet` | Sedang Bracelet | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_cash_brick_chf` | Cash Brick (Swiss Francs) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cash_brick_cny` | Cash Brick (Chinese Yuan) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cash_brick_cop` | Cash Brick (Colombian Pesos) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cash_brick_eur` | Cash Brick (Euros) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cash_brick_mpc` | Cash Brick (Military Payment Certificates) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cash_brick_rub` | Cash Brick (Russian Rubles) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cash_brick_usd` | Cash Brick (US Dollars) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cash_note_chf` | Cash Note (Swiss Francs, CHF 10) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cash_note_cny` | Cash Note (Chinese Yuan, CNY 10) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cash_note_cop` | Cash Note (Colombian Pesos, COP 5,000) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cash_note_eur` | Cash Note (Euros, EUR 5) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cash_note_mpc` | Cash Note (Military Payment Certificates, $1) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cash_note_rub` | Cash Note (Russian Rubles, RUB 100) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cash_note_usd` | Cash Note (US Dollars, $1) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cash_stack_chf` | Cash Stack (Swiss Francs) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cash_stack_cny` | Cash Stack (Chinese Yuan) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cash_stack_cop` | Cash Stack (Colombian Pesos) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cash_stack_eur` | Cash Stack (Euros) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cash_stack_mpc` | Cash Stack (Military Payment Certificates) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cash_stack_rub` | Cash Stack (Russian Rubles) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cash_stack_usd` | Cash Stack (US Dollars) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_cigs_dromedary_20` | Cigarettes, Dromedary (20) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_cigs_dromedary_5` | Cigarettes, Dromedary (5) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_cigs_glass_20` | Cigarettes, GLASS (20) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_cigs_glass_5` | Cigarettes, GLASS (5) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_cigs_kold_20` | Cigarettes, Kold (20) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_cigs_kold_5` | Cigarettes, Kold (5) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_cigs_marlbury_20` | Cigarettes, Marlbury (20) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_cigs_marlbury_5` | Cigarettes, Marlbury (5) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_cigs_pallmile_20` | Cigarettes, Pall Mile (20) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_cigs_pallmile_5` | Cigarettes, Pall Mile (5) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_cigs_strafe_20` | Cigarettes, Lucky Strafe (20) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_cigs_strafe_5` | Cigarettes, Lucky Strafe (5) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_drug_baggie` | Baggie (White Powder) | Item_Base_F | 2 | gls_subcat_contra_drugs |
| `item_gls_drug_heroin_brick` | Brick (Heroin) | Item_Base_F | 2 | gls_subcat_contra_drugs |
| `item_gls_drug_kilo` | Kilo (Cocaine) | Item_Base_F | 2 | gls_subcat_contra_drugs |
| `item_gls_drug_opium_block` | Block (Opium) | Item_Base_F | 2 | gls_subcat_contra_drugs |
| `item_gls_drug_pills` | Pill Jar | Item_Base_F | 2 | gls_subcat_contra_drugs |
| `item_gls_drug_weed_bale` | Bale (Marijuana) | Item_Base_F | 2 | gls_subcat_contra_drugs |
| `item_gls_intel_badge_merit` | Determined to Win Badge | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_badge_veteran` | Veteran's Pin | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_belt_buckle` | Star Belt Buckle | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_certificate` | Award Certificate | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_cigarettes` | Cigarette Pack | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_compass` | Soviet Compass | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_consignment` | Consignment Slip | Item_Base_F | 2 | gls_subcat_intel_story |
| `item_gls_intel_coupons` | Ration Coupons | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_crate_label` | Crate Label | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_decon_kit` | Decontamination Packet | Item_Base_F | 2 | gls_subcat_intel_story |
| `item_gls_intel_diary` | Soldier's Notebook | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_dressing` | Field Dressing | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_face_cloth` | Porter's Face Cloth | Item_Base_F | 2 | gls_subcat_intel_story |
| `item_gls_intel_flag_patch` | Front Flag Patch | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_flashlight` | Chinese Flashlight | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_handling_sheet` | Handling Instructions | Item_Base_F | 2 | gls_subcat_intel_story |
| `item_gls_intel_helmet_star` | Helmet Badge | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_id_card` | Military ID Card | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_indicator_papers` | Indicator Papers | Item_Base_F | 2 | gls_subcat_intel_story |
| `item_gls_intel_leaflet` | Safe Conduct Leaflet | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_letter_from` | Letter from Home | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_letter_home` | Letter Home | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_manifest` | Supply Manifest | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_manifesto` | Communist Manifesto | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_manual` | Field Manual | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_map` | Marked Map | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_mask_filter` | Gas Mask Filter | Item_Base_F | 2 | gls_subcat_intel_story |
| `item_gls_intel_mess_tin` | Mess Tin | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_ointment` | Burn Ointment | Item_Base_F | 2 | gls_subcat_intel_story |
| `item_gls_intel_orders` | Handwritten Orders | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_party_card` | Party Membership Card | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_penicillin` | Penicillin Vial | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_photo_family` | Family Photograph | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_photo_unit` | Group Photograph | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_political` | Political Study Notes | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_quinine` | Quinine Bottle | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_rice_ball` | Rice Ration | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_roster` | Unit Roster | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_rubber_gloves` | Rubber Gloves | Item_Base_F | 2 | gls_subcat_intel_story |
| `item_gls_intel_russian_manual` | Russian Manual | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_sandals` | Tire Sandals | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_signals` | Signal Sheet | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_sulfa` | Sulfa Tablets | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_tab_air_defense` | Collar Tab (Air Defense) | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_tab_artillery` | Collar Tab (Artillery) | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_tab_infantry` | Collar Tab (Infantry) | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_tab_medical` | Collar Tab (Medical) | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_tab_sapper` | Collar Tab (Sapper) | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_tab_signal` | Collar Tab (Signal) | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_travel_pass` | Travel Pass | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_uncle_ho_pin` | Portrait Pin | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_intel_watch` | Chinese Wristwatch | Item_Base_F | 2 | gls_subcat_intel_common |
| `item_gls_lighter_army` | Lighter (U.S. Army) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_lighter_glass` | Lighter (Glass) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_lighter_navy` | Lighter (U.S. Navy) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_lighter_plain` | Lighter (Plain) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_lighter_skull` | Lighter (Skull) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_lighter_sog` | Lighter (MACV-SOG) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_lighter_usaf` | Lighter (U.S. Air Force) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_lighter_usmc` | Lighter (U.S. Marine Corps) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_nightingale` | Nightingale Device (Item) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_photo_dad` | Photo (John Wayne, Signed) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_relsym_crescent` | Religious Symbol, Crescent and Star | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_relsym_cross` | Religious Symbol, Cross | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_relsym_david` | Religious Symbol, Star of David | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_relsym_dharma` | Religious Symbol, Dharma Wheel | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_relsym_dollar` | Religious Symbol, Dollar Sign | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_relsym_glass` | Religious Symbol, Glass | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_relsym_hammer` | Religious Symbol, Hammer and Sickle | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_relsym_khanda` | Religious Symbol, Khanda | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_relsym_om` | Religious Symbol, Om | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_relsym_rosary` | Religious Item, Rosary | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_relsym_yinyang` | Religious Symbol, Yin and Yang | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_sensor_minisid` | Sensor (MINISID) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_sensor_receiver` | Sensor Receiver | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_sensor_receiver_gps` | Sensor Receiver (GPS) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_sensor_relay` | Sensor (MINISID, Relay) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_sensor_turd` | Sensor (Dung) | Item_Base_F | 2 | gls_subcat_equipment |
| `item_gls_val_bonds` | Bearer Bonds | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_val_diamonds` | Conflict Diamonds | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_val_gems` | Gemstone Pouch | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_val_goldbar` | Gold Bar (1 kg) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_val_goldbar_400` | Gold Bar (400 oz) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_val_goldbar_reich` | Gold Bar (Reichsbank) | Item_Base_F | 2 | gls_subcat_contra_cash |
| `item_gls_val_ledger` | Account Ledger | Item_Base_F | 2 | gls_subcat_contra_cash |

<details><summary><strong>Nested / sub-classes (117)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_bj_secure` | Secure POW | `CfgVehicles/CAManBase/ACE_Actions/ACE_MainActions` |
| `gls_ng_drop` | Drop Nightingale | `CfgVehicles/CAManBase/ACE_SelfActions` |
| `gls_sensors` | Sensors | `CfgVehicles/CAManBase/ACE_SelfActions` |
| `gls_book_read` | Read | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_ng_10m` | 10 Minutes | `CfgVehicles/CAManBase/ACE_SelfActions/gls_ng_drop` |
| `gls_ng_2m` | 2 Minutes | `CfgVehicles/CAManBase/ACE_SelfActions/gls_ng_drop` |
| `gls_ng_30m` | 30 Minutes | `CfgVehicles/CAManBase/ACE_SelfActions/gls_ng_drop` |
| `gls_ng_30s` | 30 Seconds | `CfgVehicles/CAManBase/ACE_SelfActions/gls_ng_drop` |
| `gls_ng_5m` | 5 Minutes | `CfgVehicles/CAManBase/ACE_SelfActions/gls_ng_drop` |
| `gls_place_minisid` | Plant MINISID | `CfgVehicles/CAManBase/ACE_SelfActions/gls_sensors` |
| `gls_place_relay` | Plant relay sensor | `CfgVehicles/CAManBase/ACE_SelfActions/gls_sensors` |
| `gls_place_turd` | Plant dung sensor | `CfgVehicles/CAManBase/ACE_SelfActions/gls_sensors` |
| `gls_receiver` | Receiver on/off | `CfgVehicles/CAManBase/ACE_SelfActions/gls_sensors` |
| `gls_contra_search` | Search | `CfgVehicles/gls_bm_cigs_case/ACE_Actions/ACE_MainActions` |
| `gls_contra_search` | Search | `CfgVehicles/gls_bm_liquor_case/ACE_Actions/ACE_MainActions` |
| `gls_book_read` | Read | `CfgVehicles/gls_book_base/ACE_Actions/ACE_MainActions` |
| `gls_book_custom` | Document (custom) | `CfgVehicles/gls_book_base/Attributes` |
| `gls_book_pick` | Document | `CfgVehicles/gls_book_base/Attributes` |
| `gls_furn_tex` |  | `CfgVehicles/gls_bookshelf_09` |
| `gls_furn_books` | Book Set | `CfgVehicles/gls_bookshelf_09/Attributes` |
| `gls_furn_fill` | Fill | `CfgVehicles/gls_bookshelf_09/Attributes` |
| `gls_furn_finish` | Finish | `CfgVehicles/gls_bookshelf_09/Attributes` |
| `gls_furn_tex` |  | `CfgVehicles/gls_bookshelf_12` |
| `gls_furn_books` | Book Set | `CfgVehicles/gls_bookshelf_12/Attributes` |
| `gls_furn_fill` | Fill | `CfgVehicles/gls_bookshelf_12/Attributes` |
| `gls_furn_finish` | Finish | `CfgVehicles/gls_bookshelf_12/Attributes` |
| `gls_furn_tex` |  | `CfgVehicles/gls_bookshelf_15` |
| `gls_furn_books` | Book Set | `CfgVehicles/gls_bookshelf_15/Attributes` |
| `gls_furn_fill` | Fill | `CfgVehicles/gls_bookshelf_15/Attributes` |
| `gls_furn_finish` | Finish | `CfgVehicles/gls_bookshelf_15/Attributes` |
| `gls_furn_tex` |  | `CfgVehicles/gls_bookshelf_door_l` |
| `gls_furn_books` | Book Set | `CfgVehicles/gls_bookshelf_door_l/Attributes` |
| `gls_furn_door_locked` | Locked | `CfgVehicles/gls_bookshelf_door_l/Attributes` |
| `gls_furn_door_open` | Open at Start | `CfgVehicles/gls_bookshelf_door_l/Attributes` |
| `gls_furn_fill` | Fill | `CfgVehicles/gls_bookshelf_door_l/Attributes` |
| `gls_furn_finish` | Finish | `CfgVehicles/gls_bookshelf_door_l/Attributes` |
| `gls_furn_door_close` | Close Bookshelf | `CfgVehicles/gls_bookshelf_door_l/UserActions` |
| `gls_furn_door_open` | Pull the Odd Book | `CfgVehicles/gls_bookshelf_door_l/UserActions` |
| `gls_furn_tex` |  | `CfgVehicles/gls_bookshelf_door_r` |
| `gls_furn_books` | Book Set | `CfgVehicles/gls_bookshelf_door_r/Attributes` |
| `gls_furn_door_locked` | Locked | `CfgVehicles/gls_bookshelf_door_r/Attributes` |
| `gls_furn_door_open` | Open at Start | `CfgVehicles/gls_bookshelf_door_r/Attributes` |
| `gls_furn_fill` | Fill | `CfgVehicles/gls_bookshelf_door_r/Attributes` |
| `gls_furn_finish` | Finish | `CfgVehicles/gls_bookshelf_door_r/Attributes` |
| `gls_furn_door_close` | Close Bookshelf | `CfgVehicles/gls_bookshelf_door_r/UserActions` |
| `gls_furn_door_open` | Pull the Odd Book | `CfgVehicles/gls_bookshelf_door_r/UserActions` |
| `gls_contra_search` | Search | `CfgVehicles/gls_cash_briefcase/ACE_Actions/ACE_MainActions` |
| `gls_contra_toggle` | Open briefcase | `CfgVehicles/gls_cash_briefcase/ACE_Actions/ACE_MainActions` |
| `gls_contra_f_bricks` | Fill: Bricks instead of stacks | `CfgVehicles/gls_cash_briefcase/Attributes` |
| `gls_contra_f_chf` | Fill: Swiss Francs | `CfgVehicles/gls_cash_briefcase/Attributes` |
| `gls_contra_f_cny` | Fill: Chinese Yuan | `CfgVehicles/gls_cash_briefcase/Attributes` |
| `gls_contra_f_cop` | Fill: Colombian Pesos | `CfgVehicles/gls_cash_briefcase/Attributes` |
| `gls_contra_f_count` | Fill: Count | `CfgVehicles/gls_cash_briefcase/Attributes` |
| `gls_contra_f_eur` | Fill: Euros | `CfgVehicles/gls_cash_briefcase/Attributes` |
| `gls_contra_f_gold` | Fill: Gold Bars (1 kg) | `CfgVehicles/gls_cash_briefcase/Attributes` |
| `gls_contra_f_mpc` | Fill: Military Payment Certificates | `CfgVehicles/gls_cash_briefcase/Attributes` |
| `gls_contra_f_rub` | Fill: Russian Rubles | `CfgVehicles/gls_cash_briefcase/Attributes` |
| `gls_contra_f_usd` | Fill: US Dollars | `CfgVehicles/gls_cash_briefcase/Attributes` |
| `gls_contra_search` | Search | `CfgVehicles/gls_cash_briefcase_open/ACE_Actions/ACE_MainActions` |
| `gls_contra_toggle` | Close briefcase | `CfgVehicles/gls_cash_briefcase_open/ACE_Actions/ACE_MainActions` |
| `gls_contra_f_bricks` | Fill: Bricks instead of stacks | `CfgVehicles/gls_cash_briefcase_open/Attributes` |
| `gls_contra_f_chf` | Fill: Swiss Francs | `CfgVehicles/gls_cash_briefcase_open/Attributes` |
| `gls_contra_f_cny` | Fill: Chinese Yuan | `CfgVehicles/gls_cash_briefcase_open/Attributes` |
| `gls_contra_f_cop` | Fill: Colombian Pesos | `CfgVehicles/gls_cash_briefcase_open/Attributes` |
| `gls_contra_f_count` | Fill: Count | `CfgVehicles/gls_cash_briefcase_open/Attributes` |
| `gls_contra_f_eur` | Fill: Euros | `CfgVehicles/gls_cash_briefcase_open/Attributes` |
| `gls_contra_f_gold` | Fill: Gold Bars (1 kg) | `CfgVehicles/gls_cash_briefcase_open/Attributes` |
| `gls_contra_f_mpc` | Fill: Military Payment Certificates | `CfgVehicles/gls_cash_briefcase_open/Attributes` |
| `gls_contra_f_rub` | Fill: Russian Rubles | `CfgVehicles/gls_cash_briefcase_open/Attributes` |
| `gls_contra_f_usd` | Fill: US Dollars | `CfgVehicles/gls_cash_briefcase_open/Attributes` |
| `gls_contra_search` | Search | `CfgVehicles/gls_drug_bale_stack/ACE_Actions/ACE_MainActions` |
| `gls_contra_search` | Search | `CfgVehicles/gls_drug_pallet/ACE_Actions/ACE_MainActions` |
| `gls_contra_search` | Search | `CfgVehicles/gls_drug_suitcase/ACE_Actions/ACE_MainActions` |
| `gls_contra_toggle` | Open suitcase | `CfgVehicles/gls_drug_suitcase/ACE_Actions/ACE_MainActions` |
| `gls_contra_f_count` | Fill: Count | `CfgVehicles/gls_drug_suitcase/Attributes` |
| `gls_contra_f_heroin` | Fill: Heroin (bricks) | `CfgVehicles/gls_drug_suitcase/Attributes` |
| `gls_contra_f_kilo` | Fill: Cocaine (kilos) | `CfgVehicles/gls_drug_suitcase/Attributes` |
| `gls_contra_f_opium` | Fill: Opium (blocks) | `CfgVehicles/gls_drug_suitcase/Attributes` |
| `gls_contra_search` | Search | `CfgVehicles/gls_drug_suitcase_open/ACE_Actions/ACE_MainActions` |
| `gls_contra_toggle` | Close suitcase | `CfgVehicles/gls_drug_suitcase_open/ACE_Actions/ACE_MainActions` |
| `gls_contra_f_count` | Fill: Count | `CfgVehicles/gls_drug_suitcase_open/Attributes` |
| `gls_contra_f_heroin` | Fill: Heroin (bricks) | `CfgVehicles/gls_drug_suitcase_open/Attributes` |
| `gls_contra_f_kilo` | Fill: Cocaine (kilos) | `CfgVehicles/gls_drug_suitcase_open/Attributes` |
| `gls_contra_f_opium` | Fill: Opium (blocks) | `CfgVehicles/gls_drug_suitcase_open/Attributes` |
| `gls_furn_level` | Keep Level | `CfgVehicles/gls_furn_base/Attributes` |
| `gls_air_traffic` | Traffic | `CfgVehicles/gls_module_airentry/Attributes` |
| `gls_ng_arm` | Arm Nightingale | `CfgVehicles/gls_nightingale_device/ACE_Actions/ACE_MainActions` |
| `gls_ng_10m` | 10 Minutes | `CfgVehicles/gls_nightingale_device/ACE_Actions/ACE_MainActions/gls_ng_arm` |
| `gls_ng_2m` | 2 Minutes | `CfgVehicles/gls_nightingale_device/ACE_Actions/ACE_MainActions/gls_ng_arm` |
| `gls_ng_30m` | 30 Minutes | `CfgVehicles/gls_nightingale_device/ACE_Actions/ACE_MainActions/gls_ng_arm` |
| `gls_ng_30s` | 30 Seconds | `CfgVehicles/gls_nightingale_device/ACE_Actions/ACE_MainActions/gls_ng_arm` |
| `gls_ng_5m` | 5 Minutes | `CfgVehicles/gls_nightingale_device/ACE_Actions/ACE_MainActions/gls_ng_arm` |
| `gls_furn_tex` |  | `CfgVehicles/gls_rack_pallet_1` |
| `gls_furn_finish` | Finish | `CfgVehicles/gls_rack_pallet_1/Attributes` |
| `gls_furn_tex` |  | `CfgVehicles/gls_rack_pallet_2` |
| `gls_furn_finish` | Finish | `CfgVehicles/gls_rack_pallet_2/Attributes` |
| `gls_furn_tex` |  | `CfgVehicles/gls_rack_wood_24` |
| `gls_furn_finish` | Finish | `CfgVehicles/gls_rack_wood_24/Attributes` |
| `gls_recover` | Recover sensor | `CfgVehicles/gls_sensor_turd_obj/ACE_Actions/ACE_MainActions` |
| `gls_furn_tex` |  | `CfgVehicles/gls_shelf_steel` |
| `gls_furn_finish` | Finish | `CfgVehicles/gls_shelf_steel/Attributes` |
| `gls_furn_tex` |  | `CfgVehicles/gls_shelf_wood_12` |
| `gls_furn_finish` | Finish | `CfgVehicles/gls_shelf_wood_12/Attributes` |
| `gls_furn_tex` |  | `CfgVehicles/gls_shelf_wood_24` |
| `gls_furn_finish` | Finish | `CfgVehicles/gls_shelf_wood_24/Attributes` |
| `gls_furn_tex` |  | `CfgVehicles/gls_table_wood_12` |
| `gls_furn_finish` | Finish | `CfgVehicles/gls_table_wood_12/Attributes` |
| `gls_furn_tex` |  | `CfgVehicles/gls_table_wood_18` |
| `gls_furn_finish` | Finish | `CfgVehicles/gls_table_wood_18/Attributes` |
| `gls_contra_search` | Search | `CfgVehicles/gls_val_goldbar_stack/ACE_Actions/ACE_MainActions` |
| `gls_furn_tex` |  | `CfgVehicles/gls_workbench_gunsmith` |
| `gls_furn_finish` | Finish | `CfgVehicles/gls_workbench_gunsmith/Attributes` |
| `gls_furn_tex` |  | `CfgVehicles/gls_workbench_wood` |
| `gls_furn_finish` | Finish | `CfgVehicles/gls_workbench_wood/Attributes` |
| `gls_blackjack` |  | `CfgVehicles/item_gls_blackjack/TransportMagazines` |
| `gls_book_read` | Read | `CfgVehicles/item_gls_book_rtlh/ACE_Actions/ACE_MainActions` |
| `gls_nightingale` |  | `CfgVehicles/item_gls_nightingale/TransportMagazines` |

</details>


### CfgWeapons (weapons, items, headgear)

**Top-level (29)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_book_bible` | Religious Book, Bible | CBA_MiscItem | 2 |  |
| `gls_book_constitution` | The United States Constitution and Selected Writings of the Framers and Founders | CBA_MiscItem | 2 |  |
| `gls_book_quran` | Religious Book, Quran | CBA_MiscItem | 2 |  |
| `gls_book_rtlh` | Recon Team Leader's Handbook | CBA_MiscItem | 2 |  |
| `gls_book_tanakh` | Religious Book, Tanakh | CBA_MiscItem | 2 |  |
| `gls_book_testament` | Religious Book, New Testament | CBA_MiscItem | 2 |  |
| `gls_bracelet` | Sedang Bracelet | CBA_MiscItem | 2 |  |
| `gls_cigs_glass_20` | Cigarettes, GLASS (20) | CBA_MiscItem | 2 |  |
| `gls_cigs_glass_5` | Cigarettes, GLASS (5) | CBA_MiscItem | 2 |  |
| `gls_lighter_glass` | Lighter (Glass) | CBA_MiscItem | 2 |  |
| `gls_lighter_plain` | Lighter (Plain) | CBA_MiscItem | 2 |  |
| `gls_lighter_sog` | Lighter (MACV-SOG) | CBA_MiscItem | 2 |  |
| `gls_photo_dad` | Photo (John Wayne, Signed) | CBA_MiscItem | 2 |  |
| `gls_relsym_crescent` | Religious Symbol, Crescent and Star | CBA_MiscItem | 2 |  |
| `gls_relsym_cross` | Religious Symbol, Cross | CBA_MiscItem | 2 |  |
| `gls_relsym_david` | Religious Symbol, Star of David | CBA_MiscItem | 2 |  |
| `gls_relsym_dharma` | Religious Symbol, Dharma Wheel | CBA_MiscItem | 2 |  |
| `gls_relsym_dollar` | Religious Symbol, Dollar Sign | CBA_MiscItem | 2 |  |
| `gls_relsym_glass` | Religious Symbol, Glass | CBA_MiscItem | 2 |  |
| `gls_relsym_hammer` | Religious Symbol, Hammer and Sickle | CBA_MiscItem | 2 |  |
| `gls_relsym_khanda` | Religious Symbol, Khanda | CBA_MiscItem | 2 |  |
| `gls_relsym_om` | Religious Symbol, Om | CBA_MiscItem | 2 |  |
| `gls_relsym_rosary` | Religious Item, Rosary | CBA_MiscItem | 2 |  |
| `gls_relsym_yinyang` | Religious Symbol, Yin and Yang | CBA_MiscItem | 2 |  |
| `gls_sensor_minisid` | Sensor (MINISID) | CBA_MiscItem | 2 |  |
| `gls_sensor_receiver` | Sensor Receiver | CBA_MiscItem | 2 |  |
| `gls_sensor_receiver_gps` | Sensor Receiver (GPS) | ItemGPS | 2 |  |
| `gls_sensor_relay` | Sensor (MINISID, Relay) | gls_sensor_minisid |  |  |
| `gls_sensor_turd` | Sensor (Dung) | CBA_MiscItem | 2 |  |

<details><summary><strong>Nested / sub-classes (2)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_blackjack_muzzle` | Blackjack POW Trap | `CfgWeapons/Put` |
| `gls_nightingale_muzzle` | Nightingale Device | `CfgWeapons/Put` |

</details>


### Cfg3DEN (Eden editor)

<details><summary><strong>Nested / sub-classes (5)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_books` |  | `Cfg3DEN/EventHandlers` |
| `gls_contra` |  | `Cfg3DEN/EventHandlers` |
| `gls_furniture` |  | `Cfg3DEN/EventHandlers` |
| `gls_props_ops` | GLS: Special Equipment | `Cfg3DEN/Object/AttributeCategories` |
| `gls_nightingale` | Nightingale Equipped | `Cfg3DEN/Object/AttributeCategories/gls_props_ops/Attributes` |

</details>


### CfgAmmo

**Top-level (4)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_blackjack_ammo` |  | DemoCharge_Remote_Ammo |  |  |
| `gls_blackjack_ammo_scripted` |  | gls_blackjack_ammo |  |  |
| `gls_nightingale_ammo` |  | DemoCharge_Remote_Ammo |  |  |
| `gls_nightingale_ammo_scripted` |  | gls_nightingale_ammo |  |  |


### CfgEditorCategories

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_cat_assets` | Glass Assets |  |  |  |


### CfgEditorSubcategories

**Top-level (9)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_subcat_books` | Documents & Books |  |  |  |
| `gls_subcat_contra_bm` | Contraband - Black Market |  |  |  |
| `gls_subcat_contra_cash` | Contraband - Cash & Valuables |  |  |  |
| `gls_subcat_contra_drugs` | Contraband - Drugs |  |  |  |
| `gls_subcat_equipment` | Special Equipment |  |  |  |
| `gls_subcat_furniture` | Furniture |  |  |  |
| `gls_subcat_intel_common` | Intel - Vietnam (Common) |  |  |  |
| `gls_subcat_intel_story` | Intel - Vietnam (Story) |  |  |  |
| `gls_subcat_logistics` | Logistics |  |  |  |


### CfgFactionClasses

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `GLS_ZeusModules` | Glass Modules |  |  |  |


### CfgPatches

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_props` |  |  |  |  |


### CfgSounds

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_sensor_beep` |  |  |  |  |


### RscTitles (screen layers)

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_sensor_hud` |  |  |  |  |


### Base classes this addon extends

Existing vanilla/ACE/SOG classes reopened to add content. Not new classnames.

| Config root | Class | Parent |
|---|---|---|
| Cfg3DEN | `Cfg3DEN` |  |
| Cfg3DEN | `EventHandlers` |  |
| Cfg3DEN | `Object` |  |
| CfgAmmo | `CfgAmmo` |  |
| CfgEditorCategories | `CfgEditorCategories` |  |
| CfgEditorSubcategories | `CfgEditorSubcategories` |  |
| CfgFactionClasses | `CfgFactionClasses` |  |
| CfgFunctions | `CfgFunctions` |  |
| CfgFunctions | `GLS` |  |
| CfgMagazines | `CfgMagazines` |  |
| CfgPatches | `CfgPatches` |  |
| CfgSounds | `CfgSounds` |  |
| CfgVehicles | `CAManBase` | Man |
| CfgVehicles | `CfgVehicles` |  |
| CfgVehicles | `Module_F` | Logic |
| CfgWeapons | `CfgWeapons` |  |
| CfgWeapons | `Put` | Default |
| RscTitles | `RscTitles` |  |


---

## gls_signals

*GLS Signals* - 122 classes.

### Registered in CfgPatches

These are the classes the engine advertises to Zeus and the editor.

<details><summary><code>units[]</code> - 19 entries</summary>

- `item_gls_whistle`
- `item_gls_cricket`
- `item_gls_bugle`
- `item_gls_clappers`
- `gls_alarm_gong`
- `gls_alarm_gong_bronze`
- `gls_moduleaisignaler`
- `gls_modulesig_contact`
- `gls_modulesig_charge`
- `gls_modulesig_advance`
- `gls_modulesig_rally`
- `gls_modulesig_retreat`
- `gls_modulesig_allclear`
- `gls_vs17_panel_orange`
- `gls_vs17_panel_pink`
- `gls_vs17_cut_orange`
- `gls_vs17_cut_pink`
- `gls_vs17_panel_folded`
- `gls_vs17_cut_folded`

</details>

<details><summary><code>weapons[]</code> - 28 entries</summary>

- `gls_whistle`
- `gls_cricket`
- `gls_bugle`
- `gls_clappers`
- `gls_vs17_panel_item`
- `gls_vs17_cut_item`
- `gls_h_boonie_khk_hs_vs17`
- `gls_h_boonie_mcamo_vs17`
- `gls_h_boonie_dgtl_vs17`
- `gls_h_boonie_tna_vs17`
- `gls_h_boonie_taiga_vs17`
- `gls_h_boonie_wdl_vs17`
- `gls_h_boonie_eaf_vs17`
- `gls_h_boonie_oli_vs17`
- `gls_h_boonie_tan_vs17`
- `gls_h_boonie_mgrn_vs17`
- `gls_h_bandana_black_01_vs17`
- `gls_h_bandana_blu_vs17`
- `gls_h_bandana_cbr_vs17`
- `gls_h_bandana_khk_vs17`
- `gls_h_bandana_khk_hs_vs17`
- `gls_h_bandana_mcamo_vs17`
- `gls_h_bandana_sage_vs17`
- `gls_h_bandana_sand_vs17`
- `gls_h_bandana_surfer_vs17`
- `gls_h_bandana_surfer_blk_vs17`
- `gls_h_bandana_surfer_grn_vs17`
- `gls_h_bandana_camo_vs17`

</details>


### CfgVehicles (objects, items, modules, ACE actions)

**Top-level (22)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_alarm_gong` | Alarm Gong (Shell Casing) | NonStrategic | 2 | gls_subcat_signaling |
| `gls_alarm_gong_bronze` | Alarm Gong (Bronze) | gls_alarm_gong |  |  |
| `gls_moduleaisignaler` | AI Signalers | Module_F | 2 |  |
| `gls_modulesig_advance` | Signal: Advance | gls_modulesig_base | 1 |  |
| `gls_modulesig_allclear` | Signal: All Clear | gls_modulesig_base | 1 |  |
| `gls_modulesig_base` |  | Module_F | 0 |  |
| `gls_modulesig_charge` | Signal: Charge | gls_modulesig_base | 1 |  |
| `gls_modulesig_contact` | Signal: Contact | gls_modulesig_base | 1 |  |
| `gls_modulesig_rally` | Signal: Rally | gls_modulesig_base | 1 |  |
| `gls_modulesig_retreat` | Signal: Withdraw | gls_modulesig_base | 1 |  |
| `gls_vs17_base` | VS-17 Marker Panel | ThingX | 0 | gls_subcat_signaling |
| `gls_vs17_cut_folded` | VS-17 Cut Section (Folded) | gls_vs17_panel_folded |  |  |
| `gls_vs17_cut_held` | VS-17 Cut Section (Held) | ThingX | 1 |  |
| `gls_vs17_cut_orange` | VS-17 Cut Section (Orange) | gls_vs17_base | 2 |  |
| `gls_vs17_cut_pink` | VS-17 Cut Section (Pink) | gls_vs17_cut_orange |  |  |
| `gls_vs17_panel_folded` | VS-17 Marker Panel (Folded) | ThingX | 2 | gls_subcat_signaling |
| `gls_vs17_panel_orange` | VS-17 Marker Panel (Orange) | gls_vs17_base | 2 |  |
| `gls_vs17_panel_pink` | VS-17 Marker Panel (Pink) | gls_vs17_panel_orange |  |  |
| `item_gls_bugle` | Bugle | Item_Base_F | 2 | gls_subcat_signaling |
| `item_gls_clappers` | Bamboo Clappers | Item_Base_F | 2 | gls_subcat_signaling |
| `item_gls_cricket` | Cricket (Click-R) | Item_Base_F | 2 | gls_subcat_signaling |
| `item_gls_whistle` | Whistle | Item_Base_F | 2 | gls_subcat_signaling |

<details><summary><strong>Nested / sub-classes (62)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_audible` | Audible Signals | `CfgVehicles/CAManBase/ACE_SelfActions` |
| `gls_illumination` | Illumination | `CfgVehicles/CAManBase/ACE_SelfActions` |
| `gls_bugle` | Bugle | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible` |
| `gls_clappers` | Bamboo Clappers | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible` |
| `gls_cricket` | Cricket (Click-R) | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible` |
| `gls_lipwhistle` | Lip Whistle | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible` |
| `gls_whistle` | Pea Whistle | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible` |
| `gls_bugle_advance` | Advance (Double Time) | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_bugle` |
| `gls_bugle_alarm` | Alarm | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_bugle` |
| `gls_bugle_assembly` | Assembly (Rally) | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_bugle` |
| `gls_bugle_charge` | Charge | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_bugle` |
| `gls_bugle_withdraw` | Move Out (Withdraw) | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_bugle` |
| `gls_clappers_one` | One Knock | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_clappers` |
| `gls_clappers_rattle` | Rattle (Alarm) | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_clappers` |
| `gls_clappers_three` | Three Knocks | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_clappers` |
| `gls_clappers_two` | Two Knocks | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_clappers` |
| `gls_cricket_one` | One Click (Challenge) | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_cricket` |
| `gls_cricket_three` | Three Clicks (Assemble on Me) | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_cricket` |
| `gls_cricket_two` | Two Clicks (Reply) | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_cricket` |
| `gls_lipwhistle_hey` | Hey, Over Here (Wolf Whistle) | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_lipwhistle` |
| `gls_lipwhistle_long` | Long (Halt / Cease) | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_lipwhistle` |
| `gls_lipwhistle_short` | Short (Attention) | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_lipwhistle` |
| `gls_lipwhistle_threeshort` | Three Short (Assistance) | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_lipwhistle` |
| `gls_lipwhistle_twoshort` | Two Short (Rally) | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_lipwhistle` |
| `gls_whistle_long` | Long Blast (Halt / Cease) | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_whistle` |
| `gls_whistle_short` | Short Blast (Attention) | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_whistle` |
| `gls_whistle_threeshort` | Three Short (Assistance) | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_whistle` |
| `gls_whistle_twoshort` | Two Short (Rally) | `CfgVehicles/CAManBase/ACE_SelfActions/gls_audible/gls_whistle` |
| `gls_buzzsaw` | Chemlight Buzzsaw | `CfgVehicles/CAManBase/ACE_SelfActions/gls_illumination` |
| `gls_dropchemlight` | Drop Chemlight | `CfgVehicles/CAManBase/ACE_SelfActions/gls_illumination` |
| `gls_penflare` | Pen Flare | `CfgVehicles/CAManBase/ACE_SelfActions/gls_illumination` |
| `gls_buzzsaw_blue` | Swing Blue Chemlight | `CfgVehicles/CAManBase/ACE_SelfActions/gls_illumination/gls_buzzsaw` |
| `gls_buzzsaw_green` | Swing Green Chemlight | `CfgVehicles/CAManBase/ACE_SelfActions/gls_illumination/gls_buzzsaw` |
| `gls_buzzsaw_ir` | Swing IR Chemlight | `CfgVehicles/CAManBase/ACE_SelfActions/gls_illumination/gls_buzzsaw` |
| `gls_buzzsaw_orange` | Swing Orange Chemlight | `CfgVehicles/CAManBase/ACE_SelfActions/gls_illumination/gls_buzzsaw` |
| `gls_buzzsaw_red` | Swing Red Chemlight | `CfgVehicles/CAManBase/ACE_SelfActions/gls_illumination/gls_buzzsaw` |
| `gls_buzzsaw_white` | Swing White Chemlight | `CfgVehicles/CAManBase/ACE_SelfActions/gls_illumination/gls_buzzsaw` |
| `gls_buzzsaw_yellow` | Swing Yellow Chemlight | `CfgVehicles/CAManBase/ACE_SelfActions/gls_illumination/gls_buzzsaw` |
| `gls_buzzsawstop` | Stop Buzzsaw | `CfgVehicles/CAManBase/ACE_SelfActions/gls_illumination/gls_buzzsaw` |
| `gls_dropchemlight_blue` | Drop Blue Chemlight | `CfgVehicles/CAManBase/ACE_SelfActions/gls_illumination/gls_dropchemlight` |
| `gls_dropchemlight_green` | Drop Green Chemlight | `CfgVehicles/CAManBase/ACE_SelfActions/gls_illumination/gls_dropchemlight` |
| `gls_dropchemlight_red` | Drop Red Chemlight | `CfgVehicles/CAManBase/ACE_SelfActions/gls_illumination/gls_dropchemlight` |
| `gls_penflare_green` | Green Pen Flare | `CfgVehicles/CAManBase/ACE_SelfActions/gls_illumination/gls_penflare` |
| `gls_penflare_red` | Red Pen Flare | `CfgVehicles/CAManBase/ACE_SelfActions/gls_illumination/gls_penflare` |
| `gls_penflare_white` | White Pen Flare | `CfgVehicles/CAManBase/ACE_SelfActions/gls_illumination/gls_penflare` |
| `gls_gong_alarm` | Sound the Alarm | `CfgVehicles/gls_alarm_gong/ACE_Actions/ACE_MainActions` |
| `gls_gong_single` | Strike Once | `CfgVehicles/gls_alarm_gong/ACE_Actions/ACE_MainActions` |
| `gls_gong_three` | Strike Three Times | `CfgVehicles/gls_alarm_gong/ACE_Actions/ACE_MainActions` |
| `gls_gong_level` | Keep Level | `CfgVehicles/gls_alarm_gong/Attributes` |
| `gls_aisig_bugle` | Device: Bugle | `CfgVehicles/gls_moduleaisignaler/Attributes` |
| `gls_aisig_chance` | Chance (%) | `CfgVehicles/gls_moduleaisignaler/Attributes` |
| `gls_aisig_civ` | Side: Civilian | `CfgVehicles/gls_moduleaisignaler/Attributes` |
| `gls_aisig_clappers` | Device: Bamboo Clappers | `CfgVehicles/gls_moduleaisignaler/Attributes` |
| `gls_aisig_cricket` | Device: Cricket | `CfgVehicles/gls_moduleaisignaler/Attributes` |
| `gls_aisig_east` | Side: OPFOR | `CfgVehicles/gls_moduleaisignaler/Attributes` |
| `gls_aisig_guer` | Side: Independent | `CfgVehicles/gls_moduleaisignaler/Attributes` |
| `gls_aisig_lipwhistle` | Device: Lip Whistle | `CfgVehicles/gls_moduleaisignaler/Attributes` |
| `gls_aisig_west` | Side: BLUFOR | `CfgVehicles/gls_moduleaisignaler/Attributes` |
| `gls_aisig_whistle` | Device: Pea Whistle | `CfgVehicles/gls_moduleaisignaler/Attributes` |
| `gls_vs17_flip` | Flip Panel | `CfgVehicles/gls_vs17_base/ACE_Actions/ACE_MainActions` |
| `gls_vs17_stow` | Fold and Stow | `CfgVehicles/gls_vs17_base/ACE_Actions/ACE_MainActions` |
| `gls_vs17_take` | Take Panel | `CfgVehicles/gls_vs17_panel_folded/ACE_Actions/ACE_MainActions` |

</details>


### CfgWeapons (weapons, items, headgear)

**Top-level (28)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_bugle` | Bugle | ACE_ItemCore | 2 |  |
| `gls_clappers` | Bamboo Clappers | ACE_ItemCore | 2 |  |
| `gls_cricket` | Cricket (Click-R) | ACE_ItemCore | 2 |  |
| `gls_h_bandana_black_01_vs17` | Bandana (Black, VS-17) | H_Bandanna_gry | 1 |  |
| `gls_h_bandana_blu_vs17` | Bandana (Blue, VS-17) | H_Bandanna_blu | 1 |  |
| `gls_h_bandana_camo_vs17` | Bandana (Woodland, VS-17) | H_Bandanna_camo | 1 |  |
| `gls_h_bandana_cbr_vs17` | Bandana (Coyote, VS-17) | H_Bandanna_cbr | 1 |  |
| `gls_h_bandana_khk_hs_vs17` | Bandana (Khaki, Headset, VS-17) | H_Bandanna_khk_hs | 1 |  |
| `gls_h_bandana_khk_vs17` | Bandana (Khaki, VS-17) | H_Bandanna_khk | 1 |  |
| `gls_h_bandana_mcamo_vs17` | Bandana (Multicam, VS-17) | H_Bandanna_mcamo | 1 |  |
| `gls_h_bandana_sage_vs17` | Bandana (Sage, VS-17) | H_Bandanna_sgg | 1 |  |
| `gls_h_bandana_sand_vs17` | Bandana (Sand, VS-17) | H_Bandanna_sand | 1 |  |
| `gls_h_bandana_surfer_blk_vs17` | Bandana (Surfer Black, VS-17) | H_Bandanna_surfer_blk | 1 |  |
| `gls_h_bandana_surfer_grn_vs17` | Bandana (Surfer Green, VS-17) | H_Bandanna_surfer_grn | 1 |  |
| `gls_h_bandana_surfer_vs17` | Bandana (Surfer Blue, VS-17) | H_Bandanna_surfer | 1 |  |
| `gls_h_boonie_dgtl_vs17` | Boonie Hat (Digital Green/VS17) | H_Booniehat_dgtl | 1 |  |
| `gls_h_boonie_eaf_vs17` | Boonie Hat (Digital Woodland/VS17) | H_Booniehat_eaf | 1 |  |
| `gls_h_boonie_khk_hs_vs17` | Boonie Hat (Khaki Headset/VS17) | H_Booniehat_khk_hs | 1 |  |
| `gls_h_boonie_mcamo_vs17` | Boonie Hat (Multicam/VS17) | H_Booniehat_mcamo | 1 |  |
| `gls_h_boonie_mgrn_vs17` | Boonie Hat (Marine Green/VS17) | H_Booniehat_mgrn | 1 |  |
| `gls_h_boonie_oli_vs17` | Boonie Hat (Olive/VS17) | H_Booniehat_oli | 2 |  |
| `gls_h_boonie_taiga_vs17` | Boonie Hat (Digital Taiga/VS17) | H_Booniehat_taiga | 1 |  |
| `gls_h_boonie_tan_vs17` | Boonie Hat (Tan/VS17) | H_Booniehat_tan | 1 |  |
| `gls_h_boonie_tna_vs17` | Boonie Hat (Tropic Multicam/VS17) | H_Booniehat_tna_F | 1 |  |
| `gls_h_boonie_wdl_vs17` | Boonie Hat (Woodland Multicam/VS17) | H_Booniehat_wdl | 1 |  |
| `gls_vs17_cut_item` | VS-17 Panel (Cut Section) | gls_vs17_panel_item |  |  |
| `gls_vs17_panel_item` | VS-17 Marker Panel | CBA_MiscItem | 2 |  |
| `gls_whistle` | Whistle | ACE_ItemCore | 2 |  |


### CfgEditorCategories

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_cat_assets` | Glass Assets |  |  |  |


### CfgEditorSubcategories

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_subcat_signaling` | Signaling |  |  |  |


### CfgFactionClasses

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `GLS_ZeusModules` | Glass Modules |  |  |  |


### CfgPatches

**Top-level (6)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `GLS_VS17_Bandana` |  |  |  |  |
| `GLS_VS17_Boonie` |  |  |  |  |
| `GLS_VS17_Panel` |  |  |  |  |
| `GLS_VS17_PocketProbe` |  |  |  |  |
| `gls_signals` |  |  |  |  |
| `gls_vs17_panels` |  |  |  |  |


### CfgSounds

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_buzzsaw_whoosh` |  |  |  |  |


### Base classes this addon extends

Existing vanilla/ACE/SOG classes reopened to add content. Not new classnames.

| Config root | Class | Parent |
|---|---|---|
| CfgEditorCategories | `CfgEditorCategories` |  |
| CfgEditorSubcategories | `CfgEditorSubcategories` |  |
| CfgFactionClasses | `CfgFactionClasses` |  |
| CfgFunctions | `CfgFunctions` |  |
| CfgFunctions | `GLS` |  |
| CfgPatches | `CfgPatches` |  |
| CfgSounds | `CfgSounds` |  |
| CfgVehicles | `CAManBase` | Man |
| CfgVehicles | `CfgVehicles` |  |
| CfgVehicles | `Module_F` | Logic |
| CfgWeapons | `CfgWeapons` |  |
| CfgWeapons | `H_Bandanna_blu` | H_Bandanna_surfer |
| CfgWeapons | `H_Bandanna_camo` | H_Bandanna_surfer |
| CfgWeapons | `H_Bandanna_cbr` | H_Bandanna_surfer |
| CfgWeapons | `H_Bandanna_gry` | H_Bandanna_surfer |
| CfgWeapons | `H_Bandanna_khk` | H_Bandanna_surfer |
| CfgWeapons | `H_Bandanna_khk_hs` | H_Bandanna_khk |
| CfgWeapons | `H_Bandanna_mcamo` | H_Bandanna_surfer |
| CfgWeapons | `H_Bandanna_sand` | H_Bandanna_surfer |
| CfgWeapons | `H_Bandanna_sgg` | H_Bandanna_surfer |
| CfgWeapons | `H_Bandanna_surfer` | HelmetBase |
| CfgWeapons | `H_Bandanna_surfer_blk` | H_Bandanna_surfer |
| CfgWeapons | `H_Bandanna_surfer_grn` | H_Bandanna_surfer |


---

## gls_signals_vn

*GLS Signals - SOG Prairie Fire* - 63 classes.

### Registered in CfgPatches

These are the classes the engine advertises to Zeus and the editor.

<details><summary><code>weapons[]</code> - 62 entries</summary>

- `gls_h_boonie_green_01_vs17`
- `gls_h_boonie_green_02_vs17`
- `gls_h_boonie_green_03_vs17`
- `gls_h_boonie_green_04_vs17`
- `gls_h_boonie_green_05_vs17`
- `gls_h_boonie_tiger_01_vs17`
- `gls_h_boonie_tiger_02_vs17`
- `gls_h_boonie_tiger_03_vs17`
- `gls_h_boonie_tiger_04_vs17`
- `gls_h_boonie_tiger_05_vs17`
- `gls_h_boonie_black_01_vs17`
- `gls_h_boonie_black_02_vs17`
- `gls_h_boonie_black_03_vs17`
- `gls_h_boonie_black_04_vs17`
- `gls_h_boonie_black_05_vs17`
- `gls_h_boonie_spray_01_vs17`
- `gls_h_boonie_spray_02_vs17`
- `gls_h_boonie_spray_03_vs17`
- `gls_h_boonie_spray_04_vs17`
- `gls_h_boonie_spray_05_vs17`
- `gls_h_boonie_tiger_green_01_vs17`
- `gls_h_boonie_tiger_green_02_vs17`
- `gls_h_boonie_tiger_green_03_vs17`
- `gls_h_boonie_tiger_green_04_vs17`
- `gls_h_boonie_tiger_green_05_vs17`
- `gls_h_boonie_erdl_brown_01_vs17`
- `gls_h_boonie_erdl_brown_02_vs17`
- `gls_h_boonie_erdl_brown_03_vs17`
- `gls_h_boonie_erdl_brown_04_vs17`
- `gls_h_boonie_erdl_brown_05_vs17`
- `gls_h_boonie_leopard_01_vs17`
- `gls_h_boonie_leopard_02_vs17`
- `gls_h_boonie_leopard_03_vs17`
- `gls_h_boonie_leopard_04_vs17`
- `gls_h_boonie_leopard_05_vs17`
- `gls_h_boonie_erdl_01_vs17`
- `gls_h_boonie_erdl_02_vs17`
- `gls_h_boonie_erdl_03_vs17`
- `gls_h_boonie_erdl_04_vs17`
- `gls_h_boonie_erdl_05_vs17`
- `gls_h_boonie_gray_01_vs17`
- `gls_h_boonie_gray_02_vs17`
- `gls_h_boonie_gray_03_vs17`
- `gls_h_boonie_gray_04_vs17`
- `gls_h_boonie_gray_05_vs17`
- `gls_h_boonie_rebel_01_vs17`
- `gls_h_boonie_rebel_02_vs17`
- `gls_h_boonie_rebel_03_vs17`
- `gls_h_boonie_rebel_04_vs17`
- `gls_h_boonie_rebel_05_vs17`
- `gls_h_boonie_rebel_06_vs17`
- `gls_h_boonie_rebel_07_vs17`
- `gls_h_boonie_rebel_08_vs17`
- `gls_h_boonie_rebel_09_vs17`
- `gls_h_bandana_green_vs17`
- `gls_h_bandana_tiger_vs17`
- `gls_h_bandana_black_02_vs17`
- `gls_h_bandana_spray_vs17`
- `gls_h_bandana_tiger_green_vs17`
- `gls_h_bandana_erdl_brown_vs17`
- `gls_h_bandana_leopard_vs17`
- `gls_h_bandana_erdl_vs17`

</details>


### CfgWeapons (weapons, items, headgear)

**Top-level (62)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_h_bandana_black_02_vs17` | Bandana (Black, VS-17) | vn_b_bandana_03 | 1 |  |
| `gls_h_bandana_erdl_brown_vs17` | Bandana (ERDL Brown, VS-17) | vn_b_bandana_06 | 1 |  |
| `gls_h_bandana_erdl_vs17` | Bandana (ERDL, VS-17) | vn_b_bandana_08 | 1 |  |
| `gls_h_bandana_green_vs17` | Bandana (Green, VS-17) | vn_b_bandana_01 | 1 |  |
| `gls_h_bandana_leopard_vs17` | Bandana (Leopard, VS-17) | vn_b_bandana_07 | 1 |  |
| `gls_h_bandana_spray_vs17` | Bandana (Spray, VS-17) | vn_b_bandana_04 | 2 |  |
| `gls_h_bandana_tiger_green_vs17` | Bandana (Tiger Stripe Green, VS-17) | vn_b_bandana_05 | 1 |  |
| `gls_h_bandana_tiger_vs17` | Bandana (Tiger Stripe, VS-17) | vn_b_bandana_02 | 1 |  |
| `gls_h_boonie_black_01_vs17` | Boonie Hat (Black/VS17) | vn_b_boonie_01_03 | 1 |  |
| `gls_h_boonie_black_02_vs17` | Boonie Hat (Black/VS17) | vn_b_boonie_02_03 | 1 |  |
| `gls_h_boonie_black_03_vs17` | Boonie Hat (Black/VS17) | vn_b_boonie_03_03 | 1 |  |
| `gls_h_boonie_black_04_vs17` | Boonie Hat (Black/VS17) | vn_b_boonie_04_03 | 1 |  |
| `gls_h_boonie_black_05_vs17` | Boonie Hat (Black/VS17) | vn_b_boonie_05_03 | 1 |  |
| `gls_h_boonie_erdl_01_vs17` | Boonie Hat (ERDL/VS17) | vn_b_boonie_01_08 | 1 |  |
| `gls_h_boonie_erdl_02_vs17` | Boonie Hat (ERDL/VS17) | vn_b_boonie_02_08 | 1 |  |
| `gls_h_boonie_erdl_03_vs17` | Boonie Hat (ERDL/VS17) | vn_b_boonie_03_08 | 1 |  |
| `gls_h_boonie_erdl_04_vs17` | Boonie Hat (ERDL/VS17) | vn_b_boonie_04_08 | 1 |  |
| `gls_h_boonie_erdl_05_vs17` | Boonie Hat (ERDL/VS17) | vn_b_boonie_05_08 | 1 |  |
| `gls_h_boonie_erdl_brown_01_vs17` | Boonie Hat (ERDL Brown/VS17) | vn_b_boonie_01_06 | 1 |  |
| `gls_h_boonie_erdl_brown_02_vs17` | Boonie Hat (ERDL Brown/VS17) | vn_b_boonie_02_06 | 1 |  |
| `gls_h_boonie_erdl_brown_03_vs17` | Boonie Hat (ERDL Brown/VS17) | vn_b_boonie_03_06 | 1 |  |
| `gls_h_boonie_erdl_brown_04_vs17` | Boonie Hat (ERDL Brown/VS17) | vn_b_boonie_04_06 | 1 |  |
| `gls_h_boonie_erdl_brown_05_vs17` | Boonie Hat (ERDL Brown/VS17) | vn_b_boonie_05_06 | 1 |  |
| `gls_h_boonie_gray_01_vs17` | Boonie Hat (Gray/VS17) | vn_b_boonie_01_09 | 1 |  |
| `gls_h_boonie_gray_02_vs17` | Boonie Hat (Gray/VS17) | vn_b_boonie_02_09 | 1 |  |
| `gls_h_boonie_gray_03_vs17` | Boonie Hat (Gray/VS17) | vn_b_boonie_03_09 | 1 |  |
| `gls_h_boonie_gray_04_vs17` | Boonie Hat (Gray/VS17) | vn_b_boonie_04_09 | 1 |  |
| `gls_h_boonie_gray_05_vs17` | Boonie Hat (Gray/VS17) | vn_b_boonie_05_09 | 1 |  |
| `gls_h_boonie_green_01_vs17` | Boonie Hat (Green/VS17) | vn_b_boonie_01_01 | 1 |  |
| `gls_h_boonie_green_02_vs17` | Boonie Hat (Green/VS17) | vn_b_boonie_02_01 | 1 |  |
| `gls_h_boonie_green_03_vs17` | Boonie Hat (Green/VS17) | vn_b_boonie_03_01 | 1 |  |
| `gls_h_boonie_green_04_vs17` | Boonie Hat (Green/VS17) | vn_b_boonie_04_01 | 1 |  |
| `gls_h_boonie_green_05_vs17` | Boonie Hat (Green/VS17) | vn_b_boonie_05_01 | 1 |  |
| `gls_h_boonie_leopard_01_vs17` | Boonie Hat (Leopard/VS17) | vn_b_boonie_01_07 | 1 |  |
| `gls_h_boonie_leopard_02_vs17` | Boonie Hat (Leopard/VS17) | vn_b_boonie_02_07 | 1 |  |
| `gls_h_boonie_leopard_03_vs17` | Boonie Hat (Leopard/VS17) | vn_b_boonie_03_07 | 1 |  |
| `gls_h_boonie_leopard_04_vs17` | Boonie Hat (Leopard/VS17) | vn_b_boonie_04_07 | 1 |  |
| `gls_h_boonie_leopard_05_vs17` | Boonie Hat (Leopard/VS17) | vn_b_boonie_05_07 | 1 |  |
| `gls_h_boonie_rebel_01_vs17` | Boonie Hat (Rebel Green/VS17) | vn_b_boonie_02_01 | 1 |  |
| `gls_h_boonie_rebel_02_vs17` | Boonie Hat (Rebel Tiger Stripe/VS17) | vn_b_boonie_02_02 | 1 |  |
| `gls_h_boonie_rebel_03_vs17` | Boonie Hat (Rebel Black/VS17) | vn_b_boonie_02_03 | 1 |  |
| `gls_h_boonie_rebel_04_vs17` | Boonie Hat (Rebel Spray/VS17) | vn_b_boonie_02_04 | 1 |  |
| `gls_h_boonie_rebel_05_vs17` | Boonie Hat (Rebel Green Tiger Stripe/VS17) | vn_b_boonie_02_05 | 1 |  |
| `gls_h_boonie_rebel_06_vs17` | Boonie Hat (Rebel Brown ERDL/VS17) | vn_b_boonie_02_06 | 1 |  |
| `gls_h_boonie_rebel_07_vs17` | Boonie Hat (Rebel Leopard/VS17) | vn_b_boonie_02_07 | 1 |  |
| `gls_h_boonie_rebel_08_vs17` | Boonie Hat (Rebel ERDL/VS17) | vn_b_boonie_02_08 | 1 |  |
| `gls_h_boonie_rebel_09_vs17` | Boonie Hat (Rebel Gray/VS17) | vn_b_boonie_02_09 | 1 |  |
| `gls_h_boonie_spray_01_vs17` | Boonie Hat (Spray/VS17) | vn_b_boonie_01_04 | 2 |  |
| `gls_h_boonie_spray_02_vs17` | Boonie Hat (Spray/VS17) | vn_b_boonie_02_04 | 2 |  |
| `gls_h_boonie_spray_03_vs17` | Boonie Hat (Spray/VS17) | vn_b_boonie_03_04 | 2 |  |
| `gls_h_boonie_spray_04_vs17` | Boonie Hat (Spray/VS17) | vn_b_boonie_04_04 | 2 |  |
| `gls_h_boonie_spray_05_vs17` | Boonie Hat (Spray/VS17) | vn_b_boonie_05_04 | 2 |  |
| `gls_h_boonie_tiger_01_vs17` | Boonie Hat (Tiger Stripe/VS17) | vn_b_boonie_01_02 | 1 |  |
| `gls_h_boonie_tiger_02_vs17` | Boonie Hat (Tiger Stripe/VS17) | vn_b_boonie_02_02 | 1 |  |
| `gls_h_boonie_tiger_03_vs17` | Boonie Hat (Tiger Stripe/VS17) | vn_b_boonie_03_02 | 1 |  |
| `gls_h_boonie_tiger_04_vs17` | Boonie Hat (Tiger Stripe/VS17) | vn_b_boonie_04_02 | 1 |  |
| `gls_h_boonie_tiger_05_vs17` | Boonie Hat (Tiger Stripe/VS17) | vn_b_boonie_05_02 | 1 |  |
| `gls_h_boonie_tiger_green_01_vs17` | Boonie Hat (Tiger Green/VS17) | vn_b_boonie_01_05 | 1 |  |
| `gls_h_boonie_tiger_green_02_vs17` | Boonie Hat (Tiger Green/VS17) | vn_b_boonie_02_05 | 1 |  |
| `gls_h_boonie_tiger_green_03_vs17` | Boonie Hat (Tiger Green/VS17) | vn_b_boonie_03_05 | 1 |  |
| `gls_h_boonie_tiger_green_04_vs17` | Boonie Hat (Tiger Green/VS17) | vn_b_boonie_04_05 | 1 |  |
| `gls_h_boonie_tiger_green_05_vs17` | Boonie Hat (Tiger Green/VS17) | vn_b_boonie_05_05 | 1 |  |


### CfgPatches

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_signals_vn` |  |  |  |  |


### Base classes this addon extends

Existing vanilla/ACE/SOG classes reopened to add content. Not new classnames.

| Config root | Class | Parent |
|---|---|---|
| CfgPatches | `CfgPatches` |  |
| CfgWeapons | `CfgWeapons` |  |
| CfgWeapons | `vn_b_bandana_01` | vn_b_headgear_base |
| CfgWeapons | `vn_b_bandana_02` | vn_b_bandana_01 |
| CfgWeapons | `vn_b_bandana_03` | vn_b_bandana_01 |
| CfgWeapons | `vn_b_bandana_04` | vn_b_bandana_01 |
| CfgWeapons | `vn_b_bandana_05` | vn_b_bandana_01 |
| CfgWeapons | `vn_b_bandana_06` | vn_b_bandana_01 |
| CfgWeapons | `vn_b_bandana_07` | vn_b_bandana_01 |
| CfgWeapons | `vn_b_bandana_08` | vn_b_bandana_01 |


---

## gls_medical

*GLS Medical* - 116 classes.

### Registered in CfgPatches

These are the classes the engine advertises to Zeus and the editor.

<details><summary><code>units[]</code> - 33 entries</summary>

- `gls_medicalsupplycrate`
- `gls_medicalsupplycrate_advanced`
- `item_gls_med_dressing`
- `item_gls_med_gauze`
- `item_gls_med_elastic`
- `item_gls_med_pressure`
- `item_gls_med_tourniquet`
- `item_gls_med_splint`
- `item_gls_med_morphine`
- `item_gls_med_epinephrine`
- `item_gls_med_ringers`
- `item_gls_med_ringers_500`
- `item_gls_med_ringers_250`
- `item_gls_med_plasma`
- `item_gls_med_plasma_500`
- `item_gls_med_plasma_250`
- `item_gls_med_blood`
- `item_gls_med_blood_500`
- `item_gls_med_blood_250`
- `item_gls_restraint_cord`
- `item_gls_med_apc`
- `item_gls_med_greenhornet`
- `item_gls_med_benzedrine`
- `item_gls_med_pervitin`
- `item_gls_med_modafinil`
- `item_gls_med_captagon`
- `item_gls_med_reds`
- `item_gls_matches`
- `item_gls_cigarillos`
- `item_gls_cigar_cuban`
- `item_gls_sucker`
- `item_gls_toothpicks`
- `gls_moduleviceai`

</details>

<details><summary><code>weapons[]</code> - 34 entries</summary>

- `gls_med_dressing`
- `gls_med_gauze`
- `gls_med_elastic`
- `gls_med_pressure`
- `gls_med_tourniquet`
- `gls_med_splint`
- `gls_med_morphine`
- `gls_med_epinephrine`
- `gls_med_ringers`
- `gls_med_ringers_500`
- `gls_med_ringers_250`
- `gls_med_plasma`
- `gls_med_plasma_500`
- `gls_med_plasma_250`
- `gls_med_blood`
- `gls_med_blood_500`
- `gls_med_blood_250`
- `gls_restraint_cord`
- `gls_cig_0_nv`
- `gls_cig_1_nv`
- `gls_cig_2_nv`
- `gls_cig_3_nv`
- `gls_cig_4_nv`
- `gls_cigarillo_0_nv`
- `gls_cigarillo_1_nv`
- `gls_cigarillo_2_nv`
- `gls_cigarillo_3_nv`
- `gls_cigar_0_nv`
- `gls_cigar_1_nv`
- `gls_cigar_2_nv`
- `gls_cigar_3_nv`
- `gls_cigar_4_nv`
- `gls_sucker_0_nv`
- `gls_toothpick_0_nv`

</details>

<details><summary><code>magazines[]</code> - 12 entries</summary>

- `gls_med_apc`
- `gls_med_greenhornet`
- `gls_med_benzedrine`
- `gls_med_pervitin`
- `gls_med_modafinil`
- `gls_med_captagon`
- `gls_med_reds`
- `gls_matches`
- `gls_cigarillos`
- `gls_cigar_cuban`
- `gls_sucker`
- `gls_toothpicks`

</details>


### CfgMagazines (magazines, carried items)

**Top-level (13)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_cigar_cuban` | Cigar, Cuban | CA_Magazine | 2 |  |
| `gls_cigarillos` | Cigarillos, Swasher Sweets (5) | CA_Magazine | 2 |  |
| `gls_dip` | Dip, Copenhaven (Can) | CA_Magazine | 2 |  |
| `gls_matches` | Matches | CA_Magazine | 2 |  |
| `gls_med_apc` | APC with Codeine | ACE_painkillers | 2 |  |
| `gls_med_benzedrine` | Benzedrine | ACE_painkillers | 2 |  |
| `gls_med_captagon` | Captagon | ACE_painkillers | 2 |  |
| `gls_med_greenhornet` | Green Hornets | ACE_painkillers | 2 |  |
| `gls_med_modafinil` | Modafinil | ACE_painkillers | 2 |  |
| `gls_med_pervitin` | Pervitin | ACE_painkillers | 2 |  |
| `gls_med_reds` | Reds | ACE_painkillers | 2 |  |
| `gls_sucker` | Sucker | CA_Magazine | 2 |  |
| `gls_toothpicks` | Toothpicks (20) | CA_Magazine | 2 |  |


### CfgVehicles (objects, items, modules, ACE actions)

**Top-level (34)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_medicalsupplycrate` | Medical Supply Crate, Pre-GWOT (Basic) | ACE_medicalSupplyCrate | 2 | gls_subcat_medical |
| `gls_medicalsupplycrate_advanced` | Medical Supply Crate, Pre-GWOT (Advanced) | gls_medicalsupplycrate |  |  |
| `gls_moduleviceai` | Vices - AI Smokers | Module_F | 2 |  |
| `item_gls_cigar_cuban` | Cigar, Cuban | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_cigarillos` | Cigarillos, Swasher Sweets (5) | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_dip` | Dip, Copenhaven (Can) | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_matches` | Matches | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_apc` | APC with Codeine | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_benzedrine` | Benzedrine | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_blood` | Whole Blood (1000 ml) | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_blood_250` | Whole Blood (250 ml) | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_blood_500` | Whole Blood (500 ml) | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_captagon` | Captagon | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_dressing` | First Aid Dressing | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_elastic` | Elastic Bandage | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_epinephrine` | Epinephrine Ampule | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_gauze` | Roller Gauze | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_greenhornet` | Green Hornets | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_modafinil` | Modafinil | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_morphine` | Morphine Syrette | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_pervitin` | Pervitin | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_plasma` | Plasma (1000 ml) | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_plasma_250` | Plasma (250 ml) | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_plasma_500` | Plasma (500 ml) | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_pressure` | Pressure Dressing, Large | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_reds` | Reds | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_ringers` | Ringer's Solution (1000 ml) | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_ringers_250` | Ringer's Solution (250 ml) | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_ringers_500` | Ringer's Solution (500 ml) | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_splint` | Splint | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_med_tourniquet` | Tourniquet | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_restraint_cord` | Restraint Cord | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_sucker` | Sucker | Item_Base_F | 2 | gls_subcat_medical |
| `item_gls_toothpicks` | Toothpicks (20) | Item_Base_F | 2 | gls_subcat_medical |

<details><summary><strong>Nested / sub-classes (9)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_vice_lightother` | Light Their Smoke | `CfgVehicles/CAManBase/ACE_Actions/ACE_MainActions` |
| `gls_vice` | Vices | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_vice_carry` | Carries Cigarettes (%) | `CfgVehicles/gls_moduleviceai/Attributes` |
| `gls_vice_civ` | Side: Civilian | `CfgVehicles/gls_moduleviceai/Attributes` |
| `gls_vice_east` | Side: OPFOR | `CfgVehicles/gls_moduleviceai/Attributes` |
| `gls_vice_guer` | Side: Independent | `CfgVehicles/gls_moduleviceai/Attributes` |
| `gls_vice_packs` | Pack Classes | `CfgVehicles/gls_moduleviceai/Attributes` |
| `gls_vice_radius` | Radius (m) | `CfgVehicles/gls_moduleviceai/Attributes` |
| `gls_vice_west` | Side: BLUFOR | `CfgVehicles/gls_moduleviceai/Attributes` |

</details>


### CfgWeapons (weapons, items, headgear)

**Top-level (35)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_cig_0_nv` | Cigarette (NVG Slot) | NVGoggles | 2 |  |
| `gls_cig_1_nv` | Cigarette (Lit) (NVG Slot) | NVGoggles | 1 |  |
| `gls_cig_2_nv` | Cigarette (Lit) (NVG Slot) | NVGoggles | 1 |  |
| `gls_cig_3_nv` | Cigarette (Lit) (NVG Slot) | NVGoggles | 1 |  |
| `gls_cig_4_nv` | Cigarette (Lit) (NVG Slot) | NVGoggles | 1 |  |
| `gls_cigar_0_nv` | Cigar, Cuban (NVG Slot) | NVGoggles | 2 |  |
| `gls_cigar_1_nv` | Cigar, Cuban (Lit) (NVG Slot) | NVGoggles | 1 |  |
| `gls_cigar_2_nv` | Cigar, Cuban (Lit) (NVG Slot) | NVGoggles | 1 |  |
| `gls_cigar_3_nv` | Cigar, Cuban (Lit) (NVG Slot) | NVGoggles | 1 |  |
| `gls_cigar_4_nv` | Cigar, Cuban (Lit) (NVG Slot) | NVGoggles | 1 |  |
| `gls_cigarillo_0_nv` | Cigarillo (NVG Slot) | NVGoggles | 2 |  |
| `gls_cigarillo_1_nv` | Cigarillo (Lit) (NVG Slot) | NVGoggles | 1 |  |
| `gls_cigarillo_2_nv` | Cigarillo (Lit) (NVG Slot) | NVGoggles | 1 |  |
| `gls_cigarillo_3_nv` | Cigarillo (Lit) (NVG Slot) | NVGoggles | 1 |  |
| `gls_dip_0_nv` | Dip (NVG Slot) | NVGoggles | 2 |  |
| `gls_med_blood` | Whole Blood (1000 ml) | ACE_bloodIV | 2 |  |
| `gls_med_blood_250` | Whole Blood (250 ml) | ACE_bloodIV_250 | 2 |  |
| `gls_med_blood_500` | Whole Blood (500 ml) | ACE_bloodIV_500 | 2 |  |
| `gls_med_dressing` | First Aid Dressing | ACE_fieldDressing | 2 |  |
| `gls_med_elastic` | Elastic Bandage | ACE_elasticBandage | 2 |  |
| `gls_med_epinephrine` | Epinephrine Ampule | ACE_epinephrine | 2 |  |
| `gls_med_gauze` | Roller Gauze | ACE_packingBandage | 2 |  |
| `gls_med_morphine` | Morphine Syrette | ACE_morphine | 2 |  |
| `gls_med_plasma` | Plasma (1000 ml) | ACE_plasmaIV | 2 |  |
| `gls_med_plasma_250` | Plasma (250 ml) | ACE_plasmaIV_250 | 2 |  |
| `gls_med_plasma_500` | Plasma (500 ml) | ACE_plasmaIV_500 | 2 |  |
| `gls_med_pressure` | Pressure Dressing, Large | ACE_quikclot | 2 |  |
| `gls_med_ringers` | Ringer's Solution (1000 ml) | ACE_salineIV | 2 |  |
| `gls_med_ringers_250` | Ringer's Solution (250 ml) | ACE_salineIV_250 | 2 |  |
| `gls_med_ringers_500` | Ringer's Solution (500 ml) | ACE_salineIV_500 | 2 |  |
| `gls_med_splint` | Splint | ACE_splint | 2 |  |
| `gls_med_tourniquet` | Tourniquet | ACE_tourniquet | 2 |  |
| `gls_restraint_cord` | Restraint Cord | ACE_CableTie | 2 |  |
| `gls_sucker_0_nv` | Sucker (NVG Slot) | NVGoggles | 2 |  |
| `gls_toothpick_0_nv` | Toothpick (NVG Slot) | NVGoggles | 2 |  |


### CfgEditorCategories

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_cat_assets` | Glass Assets |  |  |  |


### CfgEditorSubcategories

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_subcat_medical` | Medical |  |  |  |


### CfgFactionClasses

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `GLS_ZeusModules` | Glass Modules |  |  |  |


### CfgGesturesMale

<details><summary><strong>Nested / sub-classes (4)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_vice_calib_a` |  | `CfgGesturesMale/States` |
| `gls_vice_calib_b` |  | `CfgGesturesMale/States` |
| `gls_vice_light` |  | `CfgGesturesMale/States` |
| `gls_vice_puff` |  | `CfgGesturesMale/States` |

</details>


### CfgGlasses (face-slot items)

**Top-level (17)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_cig_0` | Cigarette | None | 2 |  |
| `gls_cig_1` | Cigarette (Lit) | None | 1 |  |
| `gls_cig_2` | Cigarette (Lit) | None | 1 |  |
| `gls_cig_3` | Cigarette (Lit) | None | 1 |  |
| `gls_cig_4` | Cigarette (Lit) | None | 1 |  |
| `gls_cigar_0` | Cigar, Cuban | None | 2 |  |
| `gls_cigar_1` | Cigar, Cuban (Lit) | None | 1 |  |
| `gls_cigar_2` | Cigar, Cuban (Lit) | None | 1 |  |
| `gls_cigar_3` | Cigar, Cuban (Lit) | None | 1 |  |
| `gls_cigar_4` | Cigar, Cuban (Lit) | None | 1 |  |
| `gls_cigarillo_0` | Cigarillo | None | 2 |  |
| `gls_cigarillo_1` | Cigarillo (Lit) | None | 1 |  |
| `gls_cigarillo_2` | Cigarillo (Lit) | None | 1 |  |
| `gls_cigarillo_3` | Cigarillo (Lit) | None | 1 |  |
| `gls_dip_0` | Dip | None | 2 |  |
| `gls_sucker_0` | Sucker | None | 2 |  |
| `gls_toothpick_0` | Toothpick | None | 2 |  |


### CfgPatches

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_medical` |  |  |  |  |


### Base classes this addon extends

Existing vanilla/ACE/SOG classes reopened to add content. Not new classnames.

| Config root | Class | Parent |
|---|---|---|
| CfgEditorCategories | `CfgEditorCategories` |  |
| CfgEditorSubcategories | `CfgEditorSubcategories` |  |
| CfgFactionClasses | `CfgFactionClasses` |  |
| CfgFunctions | `CfgFunctions` |  |
| CfgFunctions | `GLS` |  |
| CfgGesturesMale | `BlendAnims` |  |
| CfgGesturesMale | `CfgGesturesMale` |  |
| CfgGesturesMale | `States` |  |
| CfgGlasses | `CfgGlasses` |  |
| CfgMagazines | `CfgMagazines` |  |
| CfgMovesBasic | `Actions` |  |
| CfgMovesBasic | `CfgMovesBasic` |  |
| CfgMovesBasic | `ManActions` |  |
| CfgPatches | `CfgPatches` |  |
| CfgVehicles | `CAManBase` | Man |
| CfgVehicles | `CfgVehicles` |  |
| CfgVehicles | `Module_F` | Logic |
| CfgWeapons | `CfgWeapons` |  |


---

## gls_recondo

*GLS Recondo* - 7 classes.

### CfgVehicles (objects, items, modules, ACE actions)

<details><summary><strong>Nested / sub-classes (2)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_listen_start` | Stop and Listen | `CfgVehicles/CAManBase/ACE_SelfActions` |
| `gls_listen_stop` | Stop Listening | `CfgVehicles/CAManBase/ACE_SelfActions` |

</details>


### CfgPatches

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_recondo` |  |  |  |  |


### CfgSounds

**Top-level (4)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_snakebite_01` |  |  |  |  |
| `gls_snakebite_02` |  |  |  |  |
| `gls_snakebite_03` |  |  |  |  |
| `gls_snakebite_04` |  |  |  |  |


### Base classes this addon extends

Existing vanilla/ACE/SOG classes reopened to add content. Not new classnames.

| Config root | Class | Parent |
|---|---|---|
| CfgFunctions | `CfgFunctions` |  |
| CfgFunctions | `GLS` |  |
| CfgPatches | `CfgPatches` |  |
| CfgSounds | `CfgSounds` |  |
| CfgVehicles | `CAManBase` | Man |
| CfgVehicles | `CfgVehicles` |  |


---

## gls_cbrn

*GLS CBRN* - 80 classes.

### Registered in CfgPatches

These are the classes the engine advertises to Zeus and the editor.

<details><summary><code>units[]</code> - 14 entries</summary>

- `gls_crate_songhong`
- `gls_crate_songhong_open`
- `gls_litter_songhong`
- `item_gls_shell_songhong`
- `gls_sadm`
- `gls_sadm_pack`
- `gls_sign_atom`
- `item_gls_im93`
- `item_gls_pdr27`
- `item_gls_im174`
- `item_gls_atom_marker`
- `item_gls_deconkit`
- `item_gls_arspack`
- `gls_modulesadm`

</details>

<details><summary><code>weapons[]</code> - 7 entries</summary>

- `gls_mask_xm28_nvg`
- `gls_mask_xm28_lt_nvg`
- `gls_im93`
- `gls_pdr27`
- `gls_im174`
- `gls_deconkit`
- `gls_arspack`

</details>

<details><summary><code>magazines[]</code> - 3 entries</summary>

- `gls_grenade_cs`
- `gls_shell_songhong`
- `gls_atom_marker`

</details>


### CfgMagazines (magazines, carried items)

**Top-level (3)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_atom_marker` | ATOM Marker | CA_Magazine | 2 |  |
| `gls_grenade_cs` | CS Gas Grenade (GLS) | SmokeShell | 2 |  |
| `gls_shell_songhong` | Artillery Shell (SONG HONG) | CA_Magazine | 2 |  |


### CfgVehicles (objects, items, modules, ACE actions)

**Top-level (14)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_crate_songhong` | Crate (SONG HONG) | ReammoBox_F | 2 | gls_subcat_logistics |
| `gls_crate_songhong_open` | Crate (SONG HONG, Open) | gls_crate_songhong |  |  |
| `gls_litter_songhong` | Porter Litter (SONG HONG) | ReammoBox_F | 2 | gls_subcat_logistics |
| `gls_modulesadm` | SADM Burst | Module_F | 2 |  |
| `gls_sadm` | SADM (M159, deployed) | NonStrategic | 2 | gls_subcat_cbrn |
| `gls_sadm_pack` | SADM (H-912 Pack) | Bag_Base | 2 | gls_subcat_cbrn |
| `gls_sign_atom` | ATOM Contamination Marker | NonStrategic | 2 | gls_subcat_cbrn |
| `item_gls_arspack` | ARS Treatment Pack | item_gls_im93 |  |  |
| `item_gls_atom_marker` | ATOM Marker (folded) | Item_Base_F | 2 | gls_subcat_cbrn |
| `item_gls_deconkit` | Decon Kit, Radiological | item_gls_im93 |  |  |
| `item_gls_im174` | IM-174/PD Radiacmeter (High Range) | item_gls_pdr27 |  |  |
| `item_gls_im93` | IM-93/UD Dosimeter | Item_Base_F | 2 | gls_subcat_cbrn |
| `item_gls_pdr27` | AN/PDR-27 Radiacmeter (Low Range) | item_gls_im93 |  |  |
| `item_gls_shell_songhong` | Artillery Shell (SONG HONG) | Item_Base_F | 2 | gls_subcat_logistics |

<details><summary><strong>Nested / sub-classes (41)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_atom_place` | Emplace ATOM Marker | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_decon` | Decontaminate | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_rad` | Radiac | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_sadm_deploy` | Emplace SADM | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_decon_brush` | Brush Off Fallout | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_decon` |
| `gls_decon_wash` | Wash Down (water) | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_decon` |
| `gls_im174_off` | IM-174: Switch Off | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_rad` |
| `gls_im174_on` | IM-174: Switch On | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_rad` |
| `gls_im93_read` | IM-93: Read Dosimeter | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_rad` |
| `gls_im93_zero` | IM-93: Charge to Zero | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_rad` |
| `gls_pdr27_off` | AN/PDR-27: Switch Off | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_rad` |
| `gls_pdr27_on` | AN/PDR-27: Switch On | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_rad` |
| `gls_pdr27_r0` | AN/PDR-27: Range X0.1 | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_rad` |
| `gls_pdr27_r1` | AN/PDR-27: Range X1 | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_rad` |
| `gls_pdr27_r2` | AN/PDR-27: Range X10 | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_rad` |
| `gls_pdr27_r3` | AN/PDR-27: Range X100 | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_rad` |
| `gls_buried` | Dug in | `CfgVehicles/gls_modulesadm/Attributes` |
| `gls_delay` | Delay (s) | `CfgVehicles/gls_modulesadm/Attributes` |
| `gls_hours` | Aftermath: hours since burst | `CfgVehicles/gls_modulesadm/Attributes` |
| `gls_mode` | Mode | `CfgVehicles/gls_modulesadm/Attributes` |
| `gls_tons` | Yield | `CfgVehicles/gls_modulesadm/Attributes` |
| `gls_tonsCustom` | Yield (custom, tons) | `CfgVehicles/gls_modulesadm/Attributes` |
| `gls_windDir` | Fallout toward (deg) | `CfgVehicles/gls_modulesadm/Attributes` |
| `gls_windSpeed` | Wind speed (m/s) | `CfgVehicles/gls_modulesadm/Attributes` |
| `gls_sadm_bury` | Dig In | `CfgVehicles/gls_sadm/ACE_Actions/ACE_MainActions` |
| `gls_sadm_check` | Read Timer | `CfgVehicles/gls_sadm/ACE_Actions/ACE_MainActions` |
| `gls_sadm_dig` | Dig Out | `CfgVehicles/gls_sadm/ACE_Actions/ACE_MainActions` |
| `gls_sadm_pack` | Pack into H-912 | `CfgVehicles/gls_sadm/ACE_Actions/ACE_MainActions` |
| `gls_sadm_panel` | Open Control Panel | `CfgVehicles/gls_sadm/ACE_Actions/ACE_MainActions` |
| `gls_sadm_tamper` | Cut Firing Circuit (no code) | `CfgVehicles/gls_sadm/ACE_Actions/ACE_MainActions` |
| `gls_cbrn_level` | Keep Level | `CfgVehicles/gls_sadm/Attributes` |
| `gls_sadm_buried` | Start dug in | `CfgVehicles/gls_sadm/Attributes` |
| `gls_sadm_code` | Combination | `CfgVehicles/gls_sadm/Attributes` |
| `gls_sadm_lockout` | Wrong codes before lockout | `CfgVehicles/gls_sadm/Attributes` |
| `gls_sadm_timer` | Armed at start (min) | `CfgVehicles/gls_sadm/Attributes` |
| `gls_sadm_tons` | Yield | `CfgVehicles/gls_sadm/Attributes` |
| `gls_sadm_tonsCustom` | Yield (custom, tons) | `CfgVehicles/gls_sadm/Attributes` |
| `gls_atom_remove` | Pull Up Marker | `CfgVehicles/gls_sign_atom/ACE_Actions/ACE_MainActions` |
| `gls_atom_l1` | Back: dose rate | `CfgVehicles/gls_sign_atom/Attributes` |
| `gls_atom_l2` | Back: date-time group | `CfgVehicles/gls_sign_atom/Attributes` |
| `gls_cbrn_level` | Keep Level | `CfgVehicles/gls_sign_atom/Attributes` |

</details>


### CfgWeapons (weapons, items, headgear)

**Top-level (7)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_arspack` | ARS Treatment Pack | gls_deconkit |  |  |
| `gls_deconkit` | Decon Kit, Radiological | ACE_ItemCore | 2 |  |
| `gls_im174` | IM-174/PD Radiacmeter (High Range) | gls_pdr27 |  |  |
| `gls_im93` | IM-93/UD Dosimeter | ACE_ItemCore | 2 |  |
| `gls_mask_xm28_lt_nvg` | XM28 Grasshopper Gas Mask (Light, NVG slot) | gls_mask_xm28_nvg |  |  |
| `gls_mask_xm28_nvg` | XM28 Grasshopper Gas Mask (NVG slot) | NVGoggles | 2 |  |
| `gls_pdr27` | AN/PDR-27 Radiacmeter (Low Range) | ACE_ItemCore | 2 |  |

<details><summary><strong>Nested / sub-classes (1)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_muzzle_cs` |  | `CfgWeapons/Throw` |

</details>


### CfgAmmo

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_ammo_cs` |  | SmokeShell |  |  |


### CfgEditorCategories

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_cat_assets` | Glass Assets |  |  |  |


### CfgEditorSubcategories

**Top-level (2)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_subcat_cbrn` | CBRN |  |  |  |
| `gls_subcat_logistics` | Logistics |  |  |  |


### CfgFactionClasses

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `GLS_ZeusModules` | Glass Modules |  |  |  |


### CfgGlasses (face-slot items)

**Top-level (2)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_mask_xm28` | XM28 Grasshopper Gas Mask | None | 2 |  |
| `gls_mask_xm28_lt` | XM28 Grasshopper Gas Mask (Light) | gls_mask_xm28 |  |  |


### CfgPatches

**Top-level (2)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `GLS_csgas` |  |  |  |  |
| `gls_cbrn` |  |  |  |  |


### CfgSounds

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_sadm_tick` |  |  |  |  |


### RscTitles (screen layers)

**Top-level (3)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_csgas_maskoverlay` |  |  |  |  |
| `gls_rscradim93` |  |  |  |  |
| `gls_rscradmeter` |  |  |  |  |

<details><summary><strong>Nested / sub-classes (1)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_maskimg` |  | `RscTitles/gls_csgas_maskoverlay/controls` |

</details>


### Base classes this addon extends

Existing vanilla/ACE/SOG classes reopened to add content. Not new classnames.

| Config root | Class | Parent |
|---|---|---|
| CfgAmmo | `CfgAmmo` |  |
| CfgEditorCategories | `CfgEditorCategories` |  |
| CfgEditorSubcategories | `CfgEditorSubcategories` |  |
| CfgFactionClasses | `CfgFactionClasses` |  |
| CfgFunctions | `CfgFunctions` |  |
| CfgFunctions | `GLS` |  |
| CfgGlasses | `CfgGlasses` |  |
| CfgMagazines | `CfgMagazines` |  |
| CfgPatches | `CfgPatches` |  |
| CfgSounds | `CfgSounds` |  |
| CfgVehicles | `CAManBase` | Man |
| CfgVehicles | `CfgVehicles` |  |
| CfgVehicles | `Module_F` | Logic |
| CfgWeapons | `CfgWeapons` |  |
| CfgWeapons | `Throw` | GrenadeLauncher |
| RscTitles | `RscTitles` |  |


---

## gls_landnav

*GLS Land Nav* - 177 classes.

### Registered in CfgPatches

These are the classes the engine advertises to Zeus and the editor.

<details><summary><code>units[]</code> - 47 entries</summary>

- `gls_pacerock`
- `gls_lnkit`
- `item_gls_curvimeter`
- `item_gls_curvimeter_digital`
- `item_gls_clinometer`
- `item_gls_tally_counter`
- `gls_lnpoint`
- `gls_sign_board`
- `gls_sign_plaque`
- `gls_pacestake`
- `gls_modulelnstation`
- `item_gls_beads_od_black`
- `item_gls_beads_od_steel`
- `item_gls_beads_od_glow`
- `item_gls_beads_grey_black`
- `item_gls_beads_grey_steel`
- `item_gls_beads_grey_glow`
- `item_gls_beads_brown_black`
- `item_gls_beads_brown_steel`
- `item_gls_beads_brown_glow`
- `item_gls_beads_black_black`
- `item_gls_beads_black_steel`
- `item_gls_beads_black_glow`
- `item_gls_beads_green_black`
- `item_gls_beads_green_steel`
- `item_gls_beads_green_glow`
- `item_gls_beads_coyote_black`
- `item_gls_beads_coyote_steel`
- `item_gls_beads_coyote_glow`
- `item_gls_beads_od_red`
- `item_gls_beads_od_white`
- `item_gls_beads_od_yellow`
- `item_gls_beads_grey_red`
- `item_gls_beads_grey_white`
- `item_gls_beads_grey_yellow`
- `item_gls_beads_brown_red`
- `item_gls_beads_brown_white`
- `item_gls_beads_brown_yellow`
- `item_gls_beads_black_red`
- `item_gls_beads_black_white`
- `item_gls_beads_black_yellow`
- `item_gls_beads_green_red`
- `item_gls_beads_green_white`
- `item_gls_beads_green_yellow`
- `item_gls_beads_coyote_red`
- `item_gls_beads_coyote_white`
- `item_gls_beads_coyote_yellow`

</details>

<details><summary><code>weapons[]</code> - 40 entries</summary>

- `gls_curvimeter`
- `gls_curvimeter_digital`
- `gls_clinometer`
- `gls_tally_counter`
- `gls_beads_od_black`
- `gls_beads_od_steel`
- `gls_beads_od_glow`
- `gls_beads_grey_black`
- `gls_beads_grey_steel`
- `gls_beads_grey_glow`
- `gls_beads_brown_black`
- `gls_beads_brown_steel`
- `gls_beads_brown_glow`
- `gls_beads_black_black`
- `gls_beads_black_steel`
- `gls_beads_black_glow`
- `gls_beads_green_black`
- `gls_beads_green_steel`
- `gls_beads_green_glow`
- `gls_beads_coyote_black`
- `gls_beads_coyote_steel`
- `gls_beads_coyote_glow`
- `gls_beads_od_red`
- `gls_beads_od_white`
- `gls_beads_od_yellow`
- `gls_beads_grey_red`
- `gls_beads_grey_white`
- `gls_beads_grey_yellow`
- `gls_beads_brown_red`
- `gls_beads_brown_white`
- `gls_beads_brown_yellow`
- `gls_beads_black_red`
- `gls_beads_black_white`
- `gls_beads_black_yellow`
- `gls_beads_green_red`
- `gls_beads_green_white`
- `gls_beads_green_yellow`
- `gls_beads_coyote_red`
- `gls_beads_coyote_white`
- `gls_beads_coyote_yellow`

</details>


### CfgVehicles (objects, items, modules, ACE actions)

**Top-level (48)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_lnkit` | Land Navigation Kit | ReammoBox_F | 2 | gls_subcat_logistics |
| `gls_lnpoint` | Land Nav Point Marker | NonStrategic | 2 | gls_subcat_signs |
| `gls_modulelnstation` | Land Nav Station | Module_F | 2 |  |
| `gls_pacerock` | Pace Rock | ThingX | 2 | gls_subcat_logistics |
| `gls_pacestake` | Pace Course Stake | NonStrategic | 2 | gls_subcat_signs |
| `gls_sign_base` |  | NonStrategic | 0 | gls_subcat_signs |
| `gls_sign_board` | Sign Board (Custom Text) | gls_sign_base | 2 |  |
| `gls_sign_plaque` | Sign Plaque (Custom Text) | gls_sign_base | 2 |  |
| `item_gls_beads_black_black` | Ranger Beads (Black / Black) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_black_glow` | Ranger Beads (Black / Glow) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_black_red` | Ranger Beads (Black / Red) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_black_steel` | Ranger Beads (Black / Steel) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_black_white` | Ranger Beads (Black / White) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_black_yellow` | Ranger Beads (Black / Yellow) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_brown_black` | Ranger Beads (Dark Brown / Black) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_brown_glow` | Ranger Beads (Dark Brown / Glow) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_brown_red` | Ranger Beads (Dark Brown / Red) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_brown_steel` | Ranger Beads (Dark Brown / Steel) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_brown_white` | Ranger Beads (Dark Brown / White) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_brown_yellow` | Ranger Beads (Dark Brown / Yellow) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_coyote_black` | Ranger Beads (Coyote / Black) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_coyote_glow` | Ranger Beads (Coyote / Glow) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_coyote_red` | Ranger Beads (Coyote / Red) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_coyote_steel` | Ranger Beads (Coyote / Steel) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_coyote_white` | Ranger Beads (Coyote / White) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_coyote_yellow` | Ranger Beads (Coyote / Yellow) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_green_black` | Ranger Beads (Dark Green / Black) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_green_glow` | Ranger Beads (Dark Green / Glow) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_green_red` | Ranger Beads (Dark Green / Red) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_green_steel` | Ranger Beads (Dark Green / Steel) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_green_white` | Ranger Beads (Dark Green / White) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_green_yellow` | Ranger Beads (Dark Green / Yellow) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_grey_black` | Ranger Beads (Gray / Black) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_grey_glow` | Ranger Beads (Gray / Glow) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_grey_red` | Ranger Beads (Gray / Red) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_grey_steel` | Ranger Beads (Gray / Steel) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_grey_white` | Ranger Beads (Gray / White) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_grey_yellow` | Ranger Beads (Gray / Yellow) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_od_black` | Ranger Beads (OD Green / Black) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_od_glow` | Ranger Beads (OD Green / Glow) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_od_red` | Ranger Beads (OD Green / Red) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_od_steel` | Ranger Beads (OD Green / Steel) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_od_white` | Ranger Beads (OD Green / White) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_beads_od_yellow` | Ranger Beads (OD Green / Yellow) | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_clinometer` | Clinometer | item_gls_curvimeter |  |  |
| `item_gls_curvimeter` | Curvimeter | Item_Base_F | 2 | gls_subcat_logistics |
| `item_gls_curvimeter_digital` | Curvimeter (Digital) | item_gls_curvimeter |  |  |
| `item_gls_tally_counter` | Tally Counter | item_gls_curvimeter |  |  |

<details><summary><strong>Nested / sub-classes (78)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_measure` | Map Measuring | `CfgVehicles/CAManBase/ACE_SelfActions` |
| `gls_pacecount` | Pace Count | `CfgVehicles/CAManBase/ACE_SelfActions` |
| `gls_clino` | Clinometer | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_clino_away` | Put Away | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_clino` |
| `gls_clino_mode` | Percent / Mils | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_clino` |
| `gls_clino_sight` | Sight | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_clino` |
| `gls_curvi_away` | Curvimeter: Put Away | `CfgVehicles/CAManBase/ACE_SelfActions/gls_measure` |
| `gls_curvi_reset` | Curvimeter: Reset to Zero | `CfgVehicles/CAManBase/ACE_SelfActions/gls_measure` |
| `gls_curvi_use` | Curvimeter: Use | `CfgVehicles/CAManBase/ACE_SelfActions/gls_measure` |
| `gls_digi_use` | Digital Curvimeter: Use | `CfgVehicles/CAManBase/ACE_SelfActions/gls_measure` |
| `gls_strip_away` | Paper Strip: Put Away | `CfgVehicles/CAManBase/ACE_SelfActions/gls_measure` |
| `gls_strip_done` | Paper Strip: Done | `CfgVehicles/CAManBase/ACE_SelfActions/gls_measure` |
| `gls_strip_new` | Paper Strip: Wipe Ticks | `CfgVehicles/CAManBase/ACE_SelfActions/gls_measure` |
| `gls_strip_use` | Paper Strip: Measure | `CfgVehicles/CAManBase/ACE_SelfActions/gls_measure` |
| `gls_beadscheck` | Check Beads | `CfgVehicles/CAManBase/ACE_SelfActions/gls_pacecount` |
| `gls_beadscontinue` | Continue Counting | `CfgVehicles/CAManBase/ACE_SelfActions/gls_pacecount` |
| `gls_beadsdistance` | Check Distance | `CfgVehicles/CAManBase/ACE_SelfActions/gls_pacecount` |
| `gls_beadsreset` | Reset Count | `CfgVehicles/CAManBase/ACE_SelfActions/gls_pacecount` |
| `gls_beadsstart` | Start Counting | `CfgVehicles/CAManBase/ACE_SelfActions/gls_pacecount` |
| `gls_beadsstop` | Stop Counting | `CfgVehicles/CAManBase/ACE_SelfActions/gls_pacecount` |
| `gls_tally` | Tally Counter | `CfgVehicles/CAManBase/ACE_SelfActions/gls_pacecount` |
| `gls_tally_click` | Click | `CfgVehicles/CAManBase/ACE_SelfActions/gls_pacecount/gls_tally` |
| `gls_tally_look` | Look | `CfgVehicles/CAManBase/ACE_SelfActions/gls_pacecount/gls_tally` |
| `gls_tally_reset` | Reset (Knob) | `CfgVehicles/CAManBase/ACE_SelfActions/gls_pacecount/gls_tally` |
| `gls_ln_station` | Land Nav Station | `CfgVehicles/gls_lnkit/Attributes` |
| `gls_lnpoint_bg` | Sign Color 1 | `CfgVehicles/gls_lnpoint/Attributes` |
| `gls_lnpoint_bg2` | Sign Color 2 | `CfgVehicles/gls_lnpoint/Attributes` |
| `gls_lnpoint_bg2c` | Sign Color 2 (custom) | `CfgVehicles/gls_lnpoint/Attributes` |
| `gls_lnpoint_bgc` | Sign Color 1 (custom) | `CfgVehicles/gls_lnpoint/Attributes` |
| `gls_lnpoint_fg` | Text Color 1 | `CfgVehicles/gls_lnpoint/Attributes` |
| `gls_lnpoint_fg2` | Text Color 2 | `CfgVehicles/gls_lnpoint/Attributes` |
| `gls_lnpoint_fg2c` | Text Color 2 (custom) | `CfgVehicles/gls_lnpoint/Attributes` |
| `gls_lnpoint_fgc` | Text Color 1 (custom) | `CfgVehicles/gls_lnpoint/Attributes` |
| `gls_lnpoint_font` | Font | `CfgVehicles/gls_lnpoint/Attributes` |
| `gls_lnpoint_fontc` | Font (custom) | `CfgVehicles/gls_lnpoint/Attributes` |
| `gls_lnpoint_glow` | Glow Tape | `CfgVehicles/gls_lnpoint/Attributes` |
| `gls_lnpoint_text` | Sign Text | `CfgVehicles/gls_lnpoint/Attributes` |
| `gls_stake_bg` | Plate Color | `CfgVehicles/gls_pacestake/Attributes` |
| `gls_stake_bgc` | Plate Color (custom) | `CfgVehicles/gls_pacestake/Attributes` |
| `gls_stake_fg` | Text Color | `CfgVehicles/gls_pacestake/Attributes` |
| `gls_stake_fgc` | Text Color (custom) | `CfgVehicles/gls_pacestake/Attributes` |
| `gls_stake_font` | Font | `CfgVehicles/gls_pacestake/Attributes` |
| `gls_stake_fontc` | Font (custom) | `CfgVehicles/gls_pacestake/Attributes` |
| `gls_stake_glow` | Glow Tape | `CfgVehicles/gls_pacestake/Attributes` |
| `gls_stake_size` | Text Size | `CfgVehicles/gls_pacestake/Attributes` |
| `gls_stake_sizec` | Text Size (custom) | `CfgVehicles/gls_pacestake/Attributes` |
| `gls_stake_text` | Stake Text | `CfgVehicles/gls_pacestake/Attributes` |
| `gls_sign_bg` | Sign Color | `CfgVehicles/gls_sign_base/Attributes` |
| `gls_sign_bgc` | Sign Color (custom) | `CfgVehicles/gls_sign_base/Attributes` |
| `gls_sign_fg` | Text Color | `CfgVehicles/gls_sign_base/Attributes` |
| `gls_sign_fgc` | Text Color (custom) | `CfgVehicles/gls_sign_base/Attributes` |
| `gls_sign_font` | Font | `CfgVehicles/gls_sign_base/Attributes` |
| `gls_sign_fontc` | Font (custom) | `CfgVehicles/gls_sign_base/Attributes` |
| `gls_sign_l1` | Line 1 | `CfgVehicles/gls_sign_base/Attributes` |
| `gls_sign_l2` | Line 2 | `CfgVehicles/gls_sign_base/Attributes` |
| `gls_sign_l3` | Line 3 | `CfgVehicles/gls_sign_base/Attributes` |
| `gls_sign_s1` | Line 1 Size | `CfgVehicles/gls_sign_base/Attributes` |
| `gls_sign_s1c` | Line 1 Size (custom) | `CfgVehicles/gls_sign_base/Attributes` |
| `gls_sign_s2` | Line 2 Size | `CfgVehicles/gls_sign_base/Attributes` |
| `gls_sign_s2c` | Line 2 Size (custom) | `CfgVehicles/gls_sign_base/Attributes` |
| `gls_sign_s3` | Line 3 Size | `CfgVehicles/gls_sign_base/Attributes` |
| `gls_sign_s3c` | Line 3 Size (custom) | `CfgVehicles/gls_sign_base/Attributes` |
| `gls_sign_bg` | Sign Color | `CfgVehicles/gls_sign_board/Attributes` |
| `gls_sign_bgc` | Sign Color (custom) | `CfgVehicles/gls_sign_board/Attributes` |
| `gls_sign_fg` | Text Color | `CfgVehicles/gls_sign_board/Attributes` |
| `gls_sign_fgc` | Text Color (custom) | `CfgVehicles/gls_sign_board/Attributes` |
| `gls_sign_font` | Font | `CfgVehicles/gls_sign_board/Attributes` |
| `gls_sign_fontc` | Font (custom) | `CfgVehicles/gls_sign_board/Attributes` |
| `gls_sign_glow` | Glow Tape | `CfgVehicles/gls_sign_board/Attributes` |
| `gls_sign_l1` | Line 1 | `CfgVehicles/gls_sign_board/Attributes` |
| `gls_sign_l2` | Line 2 | `CfgVehicles/gls_sign_board/Attributes` |
| `gls_sign_l3` | Line 3 | `CfgVehicles/gls_sign_board/Attributes` |
| `gls_sign_s1` | Line 1 Size | `CfgVehicles/gls_sign_board/Attributes` |
| `gls_sign_s1c` | Line 1 Size (custom) | `CfgVehicles/gls_sign_board/Attributes` |
| `gls_sign_s2` | Line 2 Size | `CfgVehicles/gls_sign_board/Attributes` |
| `gls_sign_s2c` | Line 2 Size (custom) | `CfgVehicles/gls_sign_board/Attributes` |
| `gls_sign_s3` | Line 3 Size | `CfgVehicles/gls_sign_board/Attributes` |
| `gls_sign_s3c` | Line 3 Size (custom) | `CfgVehicles/gls_sign_board/Attributes` |

</details>


### CfgWeapons (weapons, items, headgear)

**Top-level (41)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_beads_base` | Ranger Beads | ACE_ItemCore | 0 |  |
| `gls_beads_black_black` | Ranger Beads (Black / Black) | gls_beads_base | 2 |  |
| `gls_beads_black_glow` | Ranger Beads (Black / Glow) | gls_beads_base | 2 |  |
| `gls_beads_black_red` | Ranger Beads (Black / Red) | gls_beads_base | 2 |  |
| `gls_beads_black_steel` | Ranger Beads (Black / Steel) | gls_beads_base | 2 |  |
| `gls_beads_black_white` | Ranger Beads (Black / White) | gls_beads_base | 2 |  |
| `gls_beads_black_yellow` | Ranger Beads (Black / Yellow) | gls_beads_base | 2 |  |
| `gls_beads_brown_black` | Ranger Beads (Dark Brown / Black) | gls_beads_base | 2 |  |
| `gls_beads_brown_glow` | Ranger Beads (Dark Brown / Glow) | gls_beads_base | 2 |  |
| `gls_beads_brown_red` | Ranger Beads (Dark Brown / Red) | gls_beads_base | 2 |  |
| `gls_beads_brown_steel` | Ranger Beads (Dark Brown / Steel) | gls_beads_base | 2 |  |
| `gls_beads_brown_white` | Ranger Beads (Dark Brown / White) | gls_beads_base | 2 |  |
| `gls_beads_brown_yellow` | Ranger Beads (Dark Brown / Yellow) | gls_beads_base | 2 |  |
| `gls_beads_coyote_black` | Ranger Beads (Coyote / Black) | gls_beads_base | 2 |  |
| `gls_beads_coyote_glow` | Ranger Beads (Coyote / Glow) | gls_beads_base | 2 |  |
| `gls_beads_coyote_red` | Ranger Beads (Coyote / Red) | gls_beads_base | 2 |  |
| `gls_beads_coyote_steel` | Ranger Beads (Coyote / Steel) | gls_beads_base | 2 |  |
| `gls_beads_coyote_white` | Ranger Beads (Coyote / White) | gls_beads_base | 2 |  |
| `gls_beads_coyote_yellow` | Ranger Beads (Coyote / Yellow) | gls_beads_base | 2 |  |
| `gls_beads_green_black` | Ranger Beads (Dark Green / Black) | gls_beads_base | 2 |  |
| `gls_beads_green_glow` | Ranger Beads (Dark Green / Glow) | gls_beads_base | 2 |  |
| `gls_beads_green_red` | Ranger Beads (Dark Green / Red) | gls_beads_base | 2 |  |
| `gls_beads_green_steel` | Ranger Beads (Dark Green / Steel) | gls_beads_base | 2 |  |
| `gls_beads_green_white` | Ranger Beads (Dark Green / White) | gls_beads_base | 2 |  |
| `gls_beads_green_yellow` | Ranger Beads (Dark Green / Yellow) | gls_beads_base | 2 |  |
| `gls_beads_grey_black` | Ranger Beads (Gray / Black) | gls_beads_base | 2 |  |
| `gls_beads_grey_glow` | Ranger Beads (Gray / Glow) | gls_beads_base | 2 |  |
| `gls_beads_grey_red` | Ranger Beads (Gray / Red) | gls_beads_base | 2 |  |
| `gls_beads_grey_steel` | Ranger Beads (Gray / Steel) | gls_beads_base | 2 |  |
| `gls_beads_grey_white` | Ranger Beads (Gray / White) | gls_beads_base | 2 |  |
| `gls_beads_grey_yellow` | Ranger Beads (Gray / Yellow) | gls_beads_base | 2 |  |
| `gls_beads_od_black` | Ranger Beads (OD Green / Black) | gls_beads_base | 2 |  |
| `gls_beads_od_glow` | Ranger Beads (OD Green / Glow) | gls_beads_base | 2 |  |
| `gls_beads_od_red` | Ranger Beads (OD Green / Red) | gls_beads_base | 2 |  |
| `gls_beads_od_steel` | Ranger Beads (OD Green / Steel) | gls_beads_base | 2 |  |
| `gls_beads_od_white` | Ranger Beads (OD Green / White) | gls_beads_base | 2 |  |
| `gls_beads_od_yellow` | Ranger Beads (OD Green / Yellow) | gls_beads_base | 2 |  |
| `gls_clinometer` | Clinometer | ACE_ItemCore | 2 |  |
| `gls_curvimeter` | Curvimeter | ACE_ItemCore | 2 |  |
| `gls_curvimeter_digital` | Curvimeter (Digital) | gls_curvimeter |  |  |
| `gls_tally_counter` | Tally Counter | ACE_ItemCore | 2 |  |


### CfgEditorCategories

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_cat_assets` | Glass Assets |  |  |  |


### CfgEditorSubcategories

**Top-level (2)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_subcat_logistics` | Logistics |  |  |  |
| `gls_subcat_signs` | Base Signs |  |  |  |


### CfgFactionClasses

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `GLS_ZeusModules` | Glass Modules |  |  |  |


### CfgPatches

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_landnav` |  |  |  |  |


### CfgSounds

**Top-level (2)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_tally_click` |  |  |  |  |
| `gls_tally_reset` |  |  |  |  |


### RscTitles (screen layers)

**Top-level (3)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_rscbeads` |  |  |  |  |
| `gls_rscclino` |  |  |  |  |
| `gls_rsctally` |  |  |  |  |


### Base classes this addon extends

Existing vanilla/ACE/SOG classes reopened to add content. Not new classnames.

| Config root | Class | Parent |
|---|---|---|
| CfgEditorCategories | `CfgEditorCategories` |  |
| CfgEditorSubcategories | `CfgEditorSubcategories` |  |
| CfgFactionClasses | `CfgFactionClasses` |  |
| CfgFunctions | `CfgFunctions` |  |
| CfgFunctions | `GLS` |  |
| CfgPatches | `CfgPatches` |  |
| CfgSounds | `CfgSounds` |  |
| CfgVehicles | `CAManBase` | Man |
| CfgVehicles | `CfgVehicles` |  |
| CfgVehicles | `Module_F` | Logic |
| CfgWeapons | `CfgWeapons` |  |
| RscTitles | `RscTitles` |  |


---

## gls_armory

*GLS Armory* - 478 classes.

### Registered in CfgPatches

These are the classes the engine advertises to Zeus and the editor.

<details><summary><code>units[]</code> - 213 entries</summary>

- `gls_rack_floor`
- `gls_rack_wall`
- `gls_locker_cage`
- `gls_locker_gear`
- `gls_locker_team`
- `gls_clearing_barrel`
- `gls_ply_wall_1m`
- `gls_ply_wall_2m`
- `gls_ply_wall_4m`
- `gls_ply_wall_8m`
- `gls_ply_wall_corner`
- `gls_ply_wall_doorway_2m`
- `gls_ply_wall_doorway_4m`
- `gls_ply_wall_door_l_2m`
- `gls_ply_wall_door_r_2m`
- `gls_ply_wall_door_double_4m`
- `gls_ply_wall_door_pocket_4m`
- `gls_ply_wall_window_2m`
- `gls_ply_wall_1m_cmu`
- `gls_ply_wall_2m_cmu`
- `gls_ply_wall_4m_cmu`
- `gls_ply_wall_8m_cmu`
- `gls_ply_wall_corner_cmu`
- `gls_ply_wall_doorway_2m_cmu`
- `gls_ply_wall_doorway_4m_cmu`
- `gls_ply_wall_door_l_2m_cmu`
- `gls_ply_wall_door_r_2m_cmu`
- `gls_ply_wall_door_double_4m_cmu`
- `gls_ply_wall_door_pocket_4m_cmu`
- `gls_ply_wall_window_2m_cmu`
- `gls_ply_floor_1m`
- `gls_ply_floor_2m`
- `gls_ply_floor_4m`
- `gls_ply_floor_1x4m`
- `gls_ply_floor_2x4m`
- `gls_ply_stairs_4m`
- `gls_ply_stairs_2x4m`
- `gls_ply_floor_stairs_4m`
- `gls_ply_floor_stairs_wide_4m`
- `gls_ply_floor_stairs_l_4m`
- `gls_ply_rail_1m`
- `gls_ply_rail_2m`
- `gls_ply_rail_4m`
- `gls_ply_catwalk_2x1m`
- `gls_ply_catwalk_rail_2x1m`
- `gls_ply_catwalk_2x2m`
- `gls_ply_catwalk_rail_2x2m`
- `gls_ply_catwalk_2x4m`
- `gls_ply_catwalk_rail_2x4m`
- `gls_ply_catwalk_2x8m`
- `gls_ply_catwalk_rail_2x8m`
- `gls_ply_catwalk_side_2x2m`
- `gls_ply_catwalk_corner_2x2m`
- `gls_ply_catwalk_post`
- `gls_ply_catwalk_post_upper`
- `gls_ply_catwalk_railing_1m`
- `gls_ply_catwalk_railing_2m`
- `gls_ply_catwalk_railing_4m`
- `gls_cage_wall_1m`
- `gls_cage_wall_2m`
- `gls_cage_wall_4m`
- `gls_cage_door_l_2m`
- `gls_cage_door_r_2m`
- `gls_cage_window_2m`
- `gls_cage_post`
- `gls_cmu_wall_1m`
- `gls_cmu_wall_2m`
- `gls_cmu_wall_4m`
- `gls_cmu_wall_8m`
- `gls_cmu_wall_corner`
- `gls_cmu_wall_doorway_2m`
- `gls_cmu_wall_doorway_4m`
- `gls_cmu_wall_door_l_2m`
- `gls_cmu_wall_door_r_2m`
- `gls_cmu_wall_door_double_4m`
- `gls_cmu_wall_door_pocket_4m`
- `gls_cmu_wall_window_2m`
- `gls_ply_found_1m`
- `gls_conc_floor_1m`
- `gls_conc_found_1m`
- `gls_metal_floor_1m`
- `gls_metal_found_1m`
- `gls_ply_found_2m`
- `gls_conc_floor_2m`
- `gls_conc_found_2m`
- `gls_metal_floor_2m`
- `gls_metal_found_2m`
- `gls_ply_found_4m`
- `gls_conc_floor_4m`
- `gls_conc_found_4m`
- `gls_metal_floor_4m`
- `gls_metal_found_4m`
- `gls_ply_found_1x4m`
- `gls_conc_floor_1x4m`
- `gls_conc_found_1x4m`
- `gls_metal_floor_1x4m`
- `gls_metal_found_1x4m`
- `gls_ply_found_2x4m`
- `gls_conc_floor_2x4m`
- `gls_conc_found_2x4m`
- `gls_metal_floor_2x4m`
- `gls_metal_found_2x4m`
- `gls_metal_stairs_4m`
- `gls_metal_stairs_2x4m`
- `gls_metal_catwalk_2x1m`
- `gls_metal_catwalk_rail_2x1m`
- `gls_metal_catwalk_2x2m`
- `gls_metal_catwalk_rail_2x2m`
- `gls_metal_catwalk_2x4m`
- `gls_metal_catwalk_rail_2x4m`
- `gls_metal_catwalk_2x8m`
- `gls_metal_catwalk_rail_2x8m`
- `gls_metal_catwalk_side_2x2m`
- `gls_metal_catwalk_corner_2x2m`
- `gls_metal_catwalk_post`
- `gls_metal_catwalk_post_upper`
- `gls_metal_catwalk_railing_1m`
- `gls_metal_catwalk_railing_2m`
- `gls_metal_catwalk_railing_4m`
- `gls_cage_door_pocket_4m`
- `gls_ply_floor_hatch_2m`
- `gls_conc_floor_hatch_2m`
- `gls_metal_floor_hatch_2m`
- `gls_stu_wall_1m`
- `gls_stu_wall_2m`
- `gls_stu_wall_4m`
- `gls_stu_wall_8m`
- `gls_stu_wall_corner`
- `gls_stu_wall_doorway_2m`
- `gls_stu_wall_doorway_4m`
- `gls_stu_wall_door_l_2m`
- `gls_stu_wall_door_r_2m`
- `gls_stu_wall_door_double_4m`
- `gls_stu_wall_door_pocket_4m`
- `gls_stu_wall_window_2m`
- `gls_ply_gable_4m`
- `gls_cmu_gable_4m`
- `gls_stu_gable_4m`
- `gls_ply_gable_6m`
- `gls_cmu_gable_6m`
- `gls_stu_gable_6m`
- `gls_ply_gable_8m`
- `gls_cmu_gable_8m`
- `gls_stu_gable_8m`
- `gls_ply_gable_10m`
- `gls_cmu_gable_10m`
- `gls_stu_gable_10m`
- `gls_ply_gable_12m`
- `gls_cmu_gable_12m`
- `gls_stu_gable_12m`
- `gls_roof_metal_eave_1m`
- `gls_roof_metal_1m`
- `gls_roof_metal_ridge_1m`
- `gls_roof_metal_eave_2m`
- `gls_roof_metal_2m`
- `gls_roof_metal_ridge_2m`
- `gls_roof_metal_eave_4m`
- `gls_roof_metal_4m`
- `gls_roof_metal_ridge_4m`
- `gls_roof_tile_eave_1m`
- `gls_roof_tile_1m`
- `gls_roof_tile_ridge_1m`
- `gls_roof_tile_eave_2m`
- `gls_roof_tile_2m`
- `gls_roof_tile_ridge_2m`
- `gls_roof_tile_eave_4m`
- `gls_roof_tile_4m`
- `gls_roof_tile_ridge_4m`
- `gls_roof_shingle_eave_1m`
- `gls_roof_shingle_1m`
- `gls_roof_shingle_ridge_1m`
- `gls_roof_shingle_eave_2m`
- `gls_roof_shingle_2m`
- `gls_roof_shingle_ridge_2m`
- `gls_roof_shingle_eave_4m`
- `gls_roof_shingle_4m`
- `gls_roof_shingle_ridge_4m`
- `gls_roof_thatch_eave_1m`
- `gls_roof_thatch_1m`
- `gls_roof_thatch_ridge_1m`
- `gls_roof_thatch_eave_2m`
- `gls_roof_thatch_2m`
- `gls_roof_thatch_ridge_2m`
- `gls_roof_thatch_eave_4m`
- `gls_roof_thatch_4m`
- `gls_roof_thatch_ridge_4m`
- `gls_cmu_parapet_2m`
- `gls_cmu_parapet_4m`
- `gls_cmu_parapet_corner`
- `gls_stu_parapet_2m`
- `gls_stu_parapet_4m`
- `gls_stu_parapet_corner`
- `Item_gls_breach_charge`
- `gls_target_ipsc`
- `gls_target_ipsc_wall`
- `gls_target_etype`
- `gls_target_ns_hands`
- `gls_target_ns_hands_wall`
- `gls_target_ns_civ`
- `gls_target_ns_civ_wall`
- `gls_target_ns_hostage`
- `gls_target_ns_hostage_wall`
- `gls_steel_ipsc`
- `gls_steel_ipsc_wall`
- `gls_steel_square`
- `gls_steel_square_wall`
- `gls_steel_head`
- `gls_steel_head_wall`
- `gls_steel_gong_8`
- `gls_steel_gong_12`
- `gls_steel_gong_rack`
- `gls_module_shoothouse`
- `gls_module_building`

</details>


### CfgMagazines (magazines, carried items)

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_breach_charge` | Breaching Charge (Stick) | CA_Magazine | 2 |  |


### CfgVehicles (objects, items, modules, ACE actions)

**Top-level (224)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `Item_gls_breach_charge` | Breaching Charge (Stick) | Item_Base_F | 2 | gls_subcat_breach |
| `gls_arm_base` |  | ReammoBox_F | 0 | gls_subcat_armory |
| `gls_breach_charge_place` | Breaching Charge (Stick) | ACE_Explosives_Place |  |  |
| `gls_cage_door_l_2m` | Cage Wall, Door, Left (2m) | gls_mod_door_base | 2 | gls_subcat_bp_cage |
| `gls_cage_door_pocket_4m` | Cage Wall, Pocket Door (4m) | gls_mod_door_base | 2 | gls_subcat_bp_cage |
| `gls_cage_door_r_2m` | Cage Wall, Door, Right (2m) | gls_mod_door_base | 2 | gls_subcat_bp_cage |
| `gls_cage_post` | Cage Post | gls_mod_base | 2 | gls_subcat_bp_cage |
| `gls_cage_wall_1m` | Cage Wall (1m) | gls_mod_base | 2 | gls_subcat_bp_cage |
| `gls_cage_wall_2m` | Cage Wall (2m) | gls_mod_base | 2 | gls_subcat_bp_cage |
| `gls_cage_wall_4m` | Cage Wall (4m) | gls_mod_base | 2 | gls_subcat_bp_cage |
| `gls_cage_window_2m` | Cage Wall, Issue Window (2m) | gls_mod_door_base | 2 | gls_subcat_bp_cage |
| `gls_clearing_barrel` | Clearing Barrel | NonStrategic | 2 | gls_subcat_armory |
| `gls_cmu_gable_10m` | Cinder Block Gable End, 30 deg (10m) | gls_mod_base | 2 | gls_subcat_bp_roof_gables |
| `gls_cmu_gable_12m` | Cinder Block Gable End, 30 deg (12m) | gls_mod_base | 2 | gls_subcat_bp_roof_gables |
| `gls_cmu_gable_4m` | Cinder Block Gable End, 30 deg (4m) | gls_mod_base | 2 | gls_subcat_bp_roof_gables |
| `gls_cmu_gable_6m` | Cinder Block Gable End, 30 deg (6m) | gls_mod_base | 2 | gls_subcat_bp_roof_gables |
| `gls_cmu_gable_8m` | Cinder Block Gable End, 30 deg (8m) | gls_mod_base | 2 | gls_subcat_bp_roof_gables |
| `gls_cmu_parapet_2m` | Cinder Block Parapet (2m) | gls_mod_base | 2 | gls_subcat_bp_parapets |
| `gls_cmu_parapet_4m` | Cinder Block Parapet (4m) | gls_mod_base | 2 | gls_subcat_bp_parapets |
| `gls_cmu_parapet_corner` | Cinder Block Parapet, Corner | gls_mod_base | 2 | gls_subcat_bp_parapets |
| `gls_cmu_wall_1m` | Cinder Block Wall (1m) | gls_mod_base | 2 | gls_subcat_bp_cmu_walls |
| `gls_cmu_wall_2m` | Cinder Block Wall (2m) | gls_mod_base | 2 | gls_subcat_bp_cmu_walls |
| `gls_cmu_wall_4m` | Cinder Block Wall (4m) | gls_mod_base | 2 | gls_subcat_bp_cmu_walls |
| `gls_cmu_wall_8m` | Cinder Block Wall (8m) | gls_mod_base | 2 | gls_subcat_bp_cmu_walls |
| `gls_cmu_wall_corner` | Cinder Block Wall, Corner | gls_mod_base | 2 | gls_subcat_bp_cmu_walls |
| `gls_cmu_wall_door_double_4m` | Cinder Block Wall, Double Door (4m) | gls_mod_door_base | 2 | gls_subcat_bp_cmu_walls |
| `gls_cmu_wall_door_l_2m` | Cinder Block Wall, Door, Left (2m) | gls_mod_door_base | 2 | gls_subcat_bp_cmu_walls |
| `gls_cmu_wall_door_pocket_4m` | Cinder Block Wall, Pocket Door (4m) | gls_mod_door_base | 2 | gls_subcat_bp_cmu_walls |
| `gls_cmu_wall_door_r_2m` | Cinder Block Wall, Door, Right (2m) | gls_mod_door_base | 2 | gls_subcat_bp_cmu_walls |
| `gls_cmu_wall_doorway_2m` | Cinder Block Wall, Doorway (2m) | gls_mod_base | 2 | gls_subcat_bp_cmu_walls |
| `gls_cmu_wall_doorway_4m` | Cinder Block Wall, Doorway, Double (4m) | gls_mod_base | 2 | gls_subcat_bp_cmu_walls |
| `gls_cmu_wall_window_2m` | Cinder Block Wall, Window (2m) | gls_mod_base | 2 | gls_subcat_bp_cmu_walls |
| `gls_conc_floor_1m` | Concrete Floor (1x1m) | gls_mod_base | 2 | gls_subcat_bp_conc_floors |
| `gls_conc_floor_1x4m` | Concrete Floor (1x4m) | gls_mod_base | 2 | gls_subcat_bp_conc_floors |
| `gls_conc_floor_2m` | Concrete Floor (2x2m) | gls_mod_base | 2 | gls_subcat_bp_conc_floors |
| `gls_conc_floor_2x4m` | Concrete Floor (2x4m) | gls_mod_base | 2 | gls_subcat_bp_conc_floors |
| `gls_conc_floor_4m` | Concrete Floor (4x4m) | gls_mod_base | 2 | gls_subcat_bp_conc_floors |
| `gls_conc_floor_hatch_2m` | Concrete Floor, Roof Hatch (2x2m) | gls_mod_door_base | 2 | gls_subcat_bp_conc_floors |
| `gls_conc_found_1m` | Concrete Foundation (1x1m) | gls_mod_base | 2 | gls_subcat_bp_conc_found |
| `gls_conc_found_1x4m` | Concrete Foundation (1x4m) | gls_mod_base | 2 | gls_subcat_bp_conc_found |
| `gls_conc_found_2m` | Concrete Foundation (2x2m) | gls_mod_base | 2 | gls_subcat_bp_conc_found |
| `gls_conc_found_2x4m` | Concrete Foundation (2x4m) | gls_mod_base | 2 | gls_subcat_bp_conc_found |
| `gls_conc_found_4m` | Concrete Foundation (4x4m) | gls_mod_base | 2 | gls_subcat_bp_conc_found |
| `gls_locker_cage` | Cage Locker | gls_arm_base | 2 |  |
| `gls_locker_gear` | Gear Locker | gls_arm_base | 2 |  |
| `gls_locker_team` | Team Locker (Persistent) | gls_arm_base | 2 |  |
| `gls_metal_catwalk_2x1m` | Metal Catwalk (2x1m) | gls_mod_base | 2 | gls_subcat_bp_metal_catwalks |
| `gls_metal_catwalk_2x2m` | Metal Catwalk (2x2m) | gls_mod_base | 2 | gls_subcat_bp_metal_catwalks |
| `gls_metal_catwalk_2x4m` | Metal Catwalk (2x4m) | gls_mod_base | 2 | gls_subcat_bp_metal_catwalks |
| `gls_metal_catwalk_2x8m` | Metal Catwalk (2x8m) | gls_mod_base | 2 | gls_subcat_bp_metal_catwalks |
| `gls_metal_catwalk_corner_2x2m` | Metal Catwalk, Corner (2x2m) | gls_mod_base | 2 | gls_subcat_bp_metal_catwalks |
| `gls_metal_catwalk_post` | Metal Catwalk Support Post (2.44m) | gls_mod_base | 2 | gls_subcat_bp_metal_catwalks |
| `gls_metal_catwalk_post_upper` | Metal Catwalk Support Post, Upper Floor (2.64m) | gls_mod_base | 2 | gls_subcat_bp_metal_catwalks |
| `gls_metal_catwalk_rail_2x1m` | Metal Catwalk, Railings (2x1m) | gls_mod_base | 2 | gls_subcat_bp_metal_catwalks |
| `gls_metal_catwalk_rail_2x2m` | Metal Catwalk, Railings (2x2m) | gls_mod_base | 2 | gls_subcat_bp_metal_catwalks |
| `gls_metal_catwalk_rail_2x4m` | Metal Catwalk, Railings (2x4m) | gls_mod_base | 2 | gls_subcat_bp_metal_catwalks |
| `gls_metal_catwalk_rail_2x8m` | Metal Catwalk, Railings (2x8m) | gls_mod_base | 2 | gls_subcat_bp_metal_catwalks |
| `gls_metal_catwalk_railing_1m` | Metal Catwalk Railing (1m) | gls_mod_base | 2 | gls_subcat_bp_metal_catwalks |
| `gls_metal_catwalk_railing_2m` | Metal Catwalk Railing (2m) | gls_mod_base | 2 | gls_subcat_bp_metal_catwalks |
| `gls_metal_catwalk_railing_4m` | Metal Catwalk Railing (4m) | gls_mod_base | 2 | gls_subcat_bp_metal_catwalks |
| `gls_metal_catwalk_side_2x2m` | Metal Catwalk, Railing One Side (2x2m) | gls_mod_base | 2 | gls_subcat_bp_metal_catwalks |
| `gls_metal_floor_1m` | Metal Floor (1x1m) | gls_mod_base | 2 | gls_subcat_bp_metal_floors |
| `gls_metal_floor_1x4m` | Metal Floor (1x4m) | gls_mod_base | 2 | gls_subcat_bp_metal_floors |
| `gls_metal_floor_2m` | Metal Floor (2x2m) | gls_mod_base | 2 | gls_subcat_bp_metal_floors |
| `gls_metal_floor_2x4m` | Metal Floor (2x4m) | gls_mod_base | 2 | gls_subcat_bp_metal_floors |
| `gls_metal_floor_4m` | Metal Floor (4x4m) | gls_mod_base | 2 | gls_subcat_bp_metal_floors |
| `gls_metal_floor_hatch_2m` | Metal Floor, Roof Hatch (2x2m) | gls_mod_door_base | 2 | gls_subcat_bp_metal_floors |
| `gls_metal_found_1m` | Metal Foundation (1x1m) | gls_mod_base | 2 | gls_subcat_bp_metal_found |
| `gls_metal_found_1x4m` | Metal Foundation (1x4m) | gls_mod_base | 2 | gls_subcat_bp_metal_found |
| `gls_metal_found_2m` | Metal Foundation (2x2m) | gls_mod_base | 2 | gls_subcat_bp_metal_found |
| `gls_metal_found_2x4m` | Metal Foundation (2x4m) | gls_mod_base | 2 | gls_subcat_bp_metal_found |
| `gls_metal_found_4m` | Metal Foundation (4x4m) | gls_mod_base | 2 | gls_subcat_bp_metal_found |
| `gls_metal_stairs_2x4m` | Metal Stairs (2x4m) | gls_mod_base | 2 | gls_subcat_bp_metal_stairs |
| `gls_metal_stairs_4m` | Metal Stairs (1x4m) | gls_mod_base | 2 | gls_subcat_bp_metal_stairs |
| `gls_mod_base` |  | Wall_F | 0 | gls_subcat_bp_ply_walls |
| `gls_mod_door_base` |  | gls_mod_base |  |  |
| `gls_mod_stu2_base` |  | gls_mod_base |  |  |
| `gls_mod_stu_base` |  | gls_mod_base |  |  |
| `gls_mod_stu_door_base` |  | gls_mod_door_base |  |  |
| `gls_module_building` | Building - Generator | Module_F | 2 |  |
| `gls_module_shoothouse` | Shoothouse - Generator | Module_F | 2 |  |
| `gls_ply_catwalk_2x1m` | Wooden Catwalk (2x1m) | gls_mod_base | 2 | gls_subcat_bp_ply_catwalks |
| `gls_ply_catwalk_2x2m` | Wooden Catwalk (2x2m) | gls_mod_base | 2 | gls_subcat_bp_ply_catwalks |
| `gls_ply_catwalk_2x4m` | Wooden Catwalk (2x4m) | gls_mod_base | 2 | gls_subcat_bp_ply_catwalks |
| `gls_ply_catwalk_2x8m` | Wooden Catwalk (2x8m) | gls_mod_base | 2 | gls_subcat_bp_ply_catwalks |
| `gls_ply_catwalk_corner_2x2m` | Wooden Catwalk, Corner (2x2m) | gls_mod_base | 2 | gls_subcat_bp_ply_catwalks |
| `gls_ply_catwalk_post` | Wooden Catwalk Support Post (2.44m) | gls_mod_base | 2 | gls_subcat_bp_ply_catwalks |
| `gls_ply_catwalk_post_upper` | Wooden Catwalk Support Post, Upper Floor (2.64m) | gls_mod_base | 2 | gls_subcat_bp_ply_catwalks |
| `gls_ply_catwalk_rail_2x1m` | Wooden Catwalk, Railings (2x1m) | gls_mod_base | 2 | gls_subcat_bp_ply_catwalks |
| `gls_ply_catwalk_rail_2x2m` | Wooden Catwalk, Railings (2x2m) | gls_mod_base | 2 | gls_subcat_bp_ply_catwalks |
| `gls_ply_catwalk_rail_2x4m` | Wooden Catwalk, Railings (2x4m) | gls_mod_base | 2 | gls_subcat_bp_ply_catwalks |
| `gls_ply_catwalk_rail_2x8m` | Wooden Catwalk, Railings (2x8m) | gls_mod_base | 2 | gls_subcat_bp_ply_catwalks |
| `gls_ply_catwalk_railing_1m` | Wooden Catwalk Railing (1m) | gls_mod_base | 2 | gls_subcat_bp_ply_catwalks |
| `gls_ply_catwalk_railing_2m` | Wooden Catwalk Railing (2m) | gls_mod_base | 2 | gls_subcat_bp_ply_catwalks |
| `gls_ply_catwalk_railing_4m` | Wooden Catwalk Railing (4m) | gls_mod_base | 2 | gls_subcat_bp_ply_catwalks |
| `gls_ply_catwalk_side_2x2m` | Wooden Catwalk, Railing One Side (2x2m) | gls_mod_base | 2 | gls_subcat_bp_ply_catwalks |
| `gls_ply_floor_1m` | Plywood Floor (1x1m) | gls_mod_base | 2 | gls_subcat_bp_ply_floors |
| `gls_ply_floor_1x4m` | Plywood Floor (1x4m) | gls_mod_base | 2 | gls_subcat_bp_ply_floors |
| `gls_ply_floor_2m` | Plywood Floor (2x2m) | gls_mod_base | 2 | gls_subcat_bp_ply_floors |
| `gls_ply_floor_2x4m` | Plywood Floor (2x4m) | gls_mod_base | 2 | gls_subcat_bp_ply_floors |
| `gls_ply_floor_4m` | Plywood Floor (4x4m) | gls_mod_base | 2 | gls_subcat_bp_ply_floors |
| `gls_ply_floor_hatch_2m` | Plywood Floor, Roof Hatch (2x2m) | gls_mod_door_base | 2 | gls_subcat_bp_ply_floors |
| `gls_ply_floor_stairs_4m` | Plywood Floor, Stairs, Straight (4x4m) | gls_mod_base | 2 | gls_subcat_bp_ply_floors |
| `gls_ply_floor_stairs_l_4m` | Plywood Floor, Stairs, L-Shaped (4x4m) | gls_mod_base | 2 | gls_subcat_bp_ply_floors |
| `gls_ply_floor_stairs_wide_4m` | Plywood Floor, Stairs, Straight, Wide (4x4m) | gls_mod_base | 2 | gls_subcat_bp_ply_floors |
| `gls_ply_found_1m` | Plywood Foundation (1x1m) | gls_mod_base | 2 | gls_subcat_bp_ply_found |
| `gls_ply_found_1x4m` | Plywood Foundation (1x4m) | gls_mod_base | 2 | gls_subcat_bp_ply_found |
| `gls_ply_found_2m` | Plywood Foundation (2x2m) | gls_mod_base | 2 | gls_subcat_bp_ply_found |
| `gls_ply_found_2x4m` | Plywood Foundation (2x4m) | gls_mod_base | 2 | gls_subcat_bp_ply_found |
| `gls_ply_found_4m` | Plywood Foundation (4x4m) | gls_mod_base | 2 | gls_subcat_bp_ply_found |
| `gls_ply_gable_10m` | Plywood Gable End, 30 deg (10m) | gls_mod_base | 2 | gls_subcat_bp_roof_gables |
| `gls_ply_gable_12m` | Plywood Gable End, 30 deg (12m) | gls_mod_base | 2 | gls_subcat_bp_roof_gables |
| `gls_ply_gable_4m` | Plywood Gable End, 30 deg (4m) | gls_mod_base | 2 | gls_subcat_bp_roof_gables |
| `gls_ply_gable_6m` | Plywood Gable End, 30 deg (6m) | gls_mod_base | 2 | gls_subcat_bp_roof_gables |
| `gls_ply_gable_8m` | Plywood Gable End, 30 deg (8m) | gls_mod_base | 2 | gls_subcat_bp_roof_gables |
| `gls_ply_rail_1m` | Plywood Guardrail (1m) | gls_mod_base | 2 | gls_subcat_bp_ply_rails |
| `gls_ply_rail_2m` | Plywood Guardrail (2m) | gls_mod_base | 2 | gls_subcat_bp_ply_rails |
| `gls_ply_rail_4m` | Plywood Guardrail (4m) | gls_mod_base | 2 | gls_subcat_bp_ply_rails |
| `gls_ply_stairs_2x4m` | Plywood Stairs (2x4m) | gls_mod_base | 2 | gls_subcat_bp_ply_stairs |
| `gls_ply_stairs_4m` | Plywood Stairs (1x4m) | gls_mod_base | 2 | gls_subcat_bp_ply_stairs |
| `gls_ply_wall_1m` | Plywood Wall (1m) | gls_mod_base | 2 | gls_subcat_bp_ply_walls |
| `gls_ply_wall_1m_cmu` | Plywood Wall, Cinder Block (1m) | gls_mod_base | 2 | gls_subcat_bp_ply_cmu_walls |
| `gls_ply_wall_2m` | Plywood Wall (2m) | gls_mod_base | 2 | gls_subcat_bp_ply_walls |
| `gls_ply_wall_2m_cmu` | Plywood Wall, Cinder Block (2m) | gls_mod_base | 2 | gls_subcat_bp_ply_cmu_walls |
| `gls_ply_wall_4m` | Plywood Wall (4m) | gls_mod_base | 2 | gls_subcat_bp_ply_walls |
| `gls_ply_wall_4m_cmu` | Plywood Wall, Cinder Block (4m) | gls_mod_base | 2 | gls_subcat_bp_ply_cmu_walls |
| `gls_ply_wall_8m` | Plywood Wall (8m) | gls_mod_base | 2 | gls_subcat_bp_ply_walls |
| `gls_ply_wall_8m_cmu` | Plywood Wall, Cinder Block (8m) | gls_mod_base | 2 | gls_subcat_bp_ply_cmu_walls |
| `gls_ply_wall_corner` | Plywood Wall, Corner | gls_mod_base | 2 | gls_subcat_bp_ply_walls |
| `gls_ply_wall_corner_cmu` | Plywood Wall, Cinder Block, Corner | gls_mod_base | 2 | gls_subcat_bp_ply_cmu_walls |
| `gls_ply_wall_door_double_4m` | Plywood Wall, Double Door (4m) | gls_mod_door_base | 2 | gls_subcat_bp_ply_walls |
| `gls_ply_wall_door_double_4m_cmu` | Plywood Wall, Cinder Block, Double Door (4m) | gls_mod_door_base | 2 | gls_subcat_bp_ply_cmu_walls |
| `gls_ply_wall_door_l_2m` | Plywood Wall, Door, Left (2m) | gls_mod_door_base | 2 | gls_subcat_bp_ply_walls |
| `gls_ply_wall_door_l_2m_cmu` | Plywood Wall, Cinder Block, Door, Left (2m) | gls_mod_door_base | 2 | gls_subcat_bp_ply_cmu_walls |
| `gls_ply_wall_door_pocket_4m` | Plywood Wall, Pocket Door (4m) | gls_mod_door_base | 2 | gls_subcat_bp_ply_walls |
| `gls_ply_wall_door_pocket_4m_cmu` | Plywood Wall, Cinder Block, Pocket Door (4m) | gls_mod_door_base | 2 | gls_subcat_bp_ply_cmu_walls |
| `gls_ply_wall_door_r_2m` | Plywood Wall, Door, Right (2m) | gls_mod_door_base | 2 | gls_subcat_bp_ply_walls |
| `gls_ply_wall_door_r_2m_cmu` | Plywood Wall, Cinder Block, Door, Right (2m) | gls_mod_door_base | 2 | gls_subcat_bp_ply_cmu_walls |
| `gls_ply_wall_doorway_2m` | Plywood Wall, Doorway (2m) | gls_mod_base | 2 | gls_subcat_bp_ply_walls |
| `gls_ply_wall_doorway_2m_cmu` | Plywood Wall, Cinder Block, Doorway (2m) | gls_mod_base | 2 | gls_subcat_bp_ply_cmu_walls |
| `gls_ply_wall_doorway_4m` | Plywood Wall, Doorway, Double (4m) | gls_mod_base | 2 | gls_subcat_bp_ply_walls |
| `gls_ply_wall_doorway_4m_cmu` | Plywood Wall, Cinder Block, Doorway, Double (4m) | gls_mod_base | 2 | gls_subcat_bp_ply_cmu_walls |
| `gls_ply_wall_window_2m` | Plywood Wall, Window (2m) | gls_mod_base | 2 | gls_subcat_bp_ply_walls |
| `gls_ply_wall_window_2m_cmu` | Plywood Wall, Cinder Block, Window (2m) | gls_mod_base | 2 | gls_subcat_bp_ply_cmu_walls |
| `gls_rack_floor` | Weapon Rack (Floor) | gls_arm_base | 2 |  |
| `gls_rack_wall` | Weapon Rack (Wall, 5) | gls_arm_base | 2 |  |
| `gls_roof_metal_1m` | Roof, Corrugated Metal, 30 deg (1x1m) | gls_mod_base | 2 | gls_subcat_bp_roof_metal |
| `gls_roof_metal_2m` | Roof, Corrugated Metal, 30 deg (2x1m) | gls_mod_base | 2 | gls_subcat_bp_roof_metal |
| `gls_roof_metal_4m` | Roof, Corrugated Metal, 30 deg (4x1m) | gls_mod_base | 2 | gls_subcat_bp_roof_metal |
| `gls_roof_metal_eave_1m` | Roof, Corrugated Metal, Eave, 30 deg (1m) | gls_mod_base | 2 | gls_subcat_bp_roof_metal |
| `gls_roof_metal_eave_2m` | Roof, Corrugated Metal, Eave, 30 deg (2m) | gls_mod_base | 2 | gls_subcat_bp_roof_metal |
| `gls_roof_metal_eave_4m` | Roof, Corrugated Metal, Eave, 30 deg (4m) | gls_mod_base | 2 | gls_subcat_bp_roof_metal |
| `gls_roof_metal_ridge_1m` | Roof, Corrugated Metal, Ridge Cap (1m) | gls_mod_base | 2 | gls_subcat_bp_roof_metal |
| `gls_roof_metal_ridge_2m` | Roof, Corrugated Metal, Ridge Cap (2m) | gls_mod_base | 2 | gls_subcat_bp_roof_metal |
| `gls_roof_metal_ridge_4m` | Roof, Corrugated Metal, Ridge Cap (4m) | gls_mod_base | 2 | gls_subcat_bp_roof_metal |
| `gls_roof_shingle_1m` | Roof, Asphalt Shingle, 30 deg (1x1m) | gls_mod_base | 2 | gls_subcat_bp_roof_shingle |
| `gls_roof_shingle_2m` | Roof, Asphalt Shingle, 30 deg (2x1m) | gls_mod_base | 2 | gls_subcat_bp_roof_shingle |
| `gls_roof_shingle_4m` | Roof, Asphalt Shingle, 30 deg (4x1m) | gls_mod_base | 2 | gls_subcat_bp_roof_shingle |
| `gls_roof_shingle_eave_1m` | Roof, Asphalt Shingle, Eave, 30 deg (1m) | gls_mod_base | 2 | gls_subcat_bp_roof_shingle |
| `gls_roof_shingle_eave_2m` | Roof, Asphalt Shingle, Eave, 30 deg (2m) | gls_mod_base | 2 | gls_subcat_bp_roof_shingle |
| `gls_roof_shingle_eave_4m` | Roof, Asphalt Shingle, Eave, 30 deg (4m) | gls_mod_base | 2 | gls_subcat_bp_roof_shingle |
| `gls_roof_shingle_ridge_1m` | Roof, Asphalt Shingle, Ridge Cap (1m) | gls_mod_base | 2 | gls_subcat_bp_roof_shingle |
| `gls_roof_shingle_ridge_2m` | Roof, Asphalt Shingle, Ridge Cap (2m) | gls_mod_base | 2 | gls_subcat_bp_roof_shingle |
| `gls_roof_shingle_ridge_4m` | Roof, Asphalt Shingle, Ridge Cap (4m) | gls_mod_base | 2 | gls_subcat_bp_roof_shingle |
| `gls_roof_thatch_1m` | Roof, Thatch, 30 deg (1x1m) | gls_mod_base | 2 | gls_subcat_bp_roof_thatch |
| `gls_roof_thatch_2m` | Roof, Thatch, 30 deg (2x1m) | gls_mod_base | 2 | gls_subcat_bp_roof_thatch |
| `gls_roof_thatch_4m` | Roof, Thatch, 30 deg (4x1m) | gls_mod_base | 2 | gls_subcat_bp_roof_thatch |
| `gls_roof_thatch_eave_1m` | Roof, Thatch, Eave, 30 deg (1m) | gls_mod_base | 2 | gls_subcat_bp_roof_thatch |
| `gls_roof_thatch_eave_2m` | Roof, Thatch, Eave, 30 deg (2m) | gls_mod_base | 2 | gls_subcat_bp_roof_thatch |
| `gls_roof_thatch_eave_4m` | Roof, Thatch, Eave, 30 deg (4m) | gls_mod_base | 2 | gls_subcat_bp_roof_thatch |
| `gls_roof_thatch_ridge_1m` | Roof, Thatch, Ridge Cap (1m) | gls_mod_base | 2 | gls_subcat_bp_roof_thatch |
| `gls_roof_thatch_ridge_2m` | Roof, Thatch, Ridge Cap (2m) | gls_mod_base | 2 | gls_subcat_bp_roof_thatch |
| `gls_roof_thatch_ridge_4m` | Roof, Thatch, Ridge Cap (4m) | gls_mod_base | 2 | gls_subcat_bp_roof_thatch |
| `gls_roof_tile_1m` | Roof, Clay Tile, 30 deg (1x1m) | gls_mod_base | 2 | gls_subcat_bp_roof_tile |
| `gls_roof_tile_2m` | Roof, Clay Tile, 30 deg (2x1m) | gls_mod_base | 2 | gls_subcat_bp_roof_tile |
| `gls_roof_tile_4m` | Roof, Clay Tile, 30 deg (4x1m) | gls_mod_base | 2 | gls_subcat_bp_roof_tile |
| `gls_roof_tile_eave_1m` | Roof, Clay Tile, Eave, 30 deg (1m) | gls_mod_base | 2 | gls_subcat_bp_roof_tile |
| `gls_roof_tile_eave_2m` | Roof, Clay Tile, Eave, 30 deg (2m) | gls_mod_base | 2 | gls_subcat_bp_roof_tile |
| `gls_roof_tile_eave_4m` | Roof, Clay Tile, Eave, 30 deg (4m) | gls_mod_base | 2 | gls_subcat_bp_roof_tile |
| `gls_roof_tile_ridge_1m` | Roof, Clay Tile, Ridge Cap (1m) | gls_mod_base | 2 | gls_subcat_bp_roof_tile |
| `gls_roof_tile_ridge_2m` | Roof, Clay Tile, Ridge Cap (2m) | gls_mod_base | 2 | gls_subcat_bp_roof_tile |
| `gls_roof_tile_ridge_4m` | Roof, Clay Tile, Ridge Cap (4m) | gls_mod_base | 2 | gls_subcat_bp_roof_tile |
| `gls_steel_base` |  | Wall_F | 0 | gls_subcat_targets |
| `gls_steel_gong_12` | Target, Steel, Gong 12 in (Frame) | gls_steel_base | 2 |  |
| `gls_steel_gong_8` | Target, Steel, Gong 8 in (Frame) | gls_steel_base | 2 |  |
| `gls_steel_gong_rack` | Target, Steel, Gongs 8 in + 12 in (Frame) | gls_steel_base | 2 |  |
| `gls_steel_head` | Target, Steel, Head (Stand) | gls_steel_base | 2 |  |
| `gls_steel_head_wall` | Target, Steel, Head (Wall) | gls_steel_base | 2 |  |
| `gls_steel_ipsc` | Target, Steel, IPSC (Stand) | gls_steel_base | 2 |  |
| `gls_steel_ipsc_wall` | Target, Steel, IPSC (Wall) | gls_steel_base | 2 |  |
| `gls_steel_square` | Target, Steel, Square 8 in (Stand) | gls_steel_base | 2 |  |
| `gls_steel_square_wall` | Target, Steel, Square 8 in (Wall) | gls_steel_base | 2 |  |
| `gls_stu_gable_10m` | Stucco Gable End, 30 deg (10m) | gls_mod_stu2_base | 2 | gls_subcat_bp_roof_gables |
| `gls_stu_gable_12m` | Stucco Gable End, 30 deg (12m) | gls_mod_stu2_base | 2 | gls_subcat_bp_roof_gables |
| `gls_stu_gable_4m` | Stucco Gable End, 30 deg (4m) | gls_mod_stu2_base | 2 | gls_subcat_bp_roof_gables |
| `gls_stu_gable_6m` | Stucco Gable End, 30 deg (6m) | gls_mod_stu2_base | 2 | gls_subcat_bp_roof_gables |
| `gls_stu_gable_8m` | Stucco Gable End, 30 deg (8m) | gls_mod_stu2_base | 2 | gls_subcat_bp_roof_gables |
| `gls_stu_parapet_2m` | Stucco Parapet (2m) | gls_mod_stu_base | 2 | gls_subcat_bp_parapets |
| `gls_stu_parapet_4m` | Stucco Parapet (4m) | gls_mod_stu_base | 2 | gls_subcat_bp_parapets |
| `gls_stu_parapet_corner` | Stucco Parapet, Corner | gls_mod_stu_base | 2 | gls_subcat_bp_parapets |
| `gls_stu_wall_1m` | Stucco Wall (1m) | gls_mod_stu2_base | 2 | gls_subcat_bp_stu_walls |
| `gls_stu_wall_2m` | Stucco Wall (2m) | gls_mod_stu2_base | 2 | gls_subcat_bp_stu_walls |
| `gls_stu_wall_4m` | Stucco Wall (4m) | gls_mod_stu2_base | 2 | gls_subcat_bp_stu_walls |
| `gls_stu_wall_8m` | Stucco Wall (8m) | gls_mod_stu2_base | 2 | gls_subcat_bp_stu_walls |
| `gls_stu_wall_corner` | Stucco Wall, Corner | gls_mod_stu_base | 2 | gls_subcat_bp_stu_walls |
| `gls_stu_wall_door_double_4m` | Stucco Wall, Double Door (4m) | gls_mod_stu_door_base | 2 | gls_subcat_bp_stu_walls |
| `gls_stu_wall_door_l_2m` | Stucco Wall, Door, Left (2m) | gls_mod_stu_door_base | 2 | gls_subcat_bp_stu_walls |
| `gls_stu_wall_door_pocket_4m` | Stucco Wall, Pocket Door (4m) | gls_mod_stu_door_base | 2 | gls_subcat_bp_stu_walls |
| `gls_stu_wall_door_r_2m` | Stucco Wall, Door, Right (2m) | gls_mod_stu_door_base | 2 | gls_subcat_bp_stu_walls |
| `gls_stu_wall_doorway_2m` | Stucco Wall, Doorway (2m) | gls_mod_stu2_base | 2 | gls_subcat_bp_stu_walls |
| `gls_stu_wall_doorway_4m` | Stucco Wall, Doorway, Double (4m) | gls_mod_stu2_base | 2 | gls_subcat_bp_stu_walls |
| `gls_stu_wall_window_2m` | Stucco Wall, Window (2m) | gls_mod_stu2_base | 2 | gls_subcat_bp_stu_walls |
| `gls_target_base` |  | Wall_F | 0 | gls_subcat_targets |
| `gls_target_etype` | Target, E-Type (Stand) | gls_target_zones_base | 2 |  |
| `gls_target_hostage_base` |  | gls_target_base |  |  |
| `gls_target_ipsc` | Target, IPSC (Stand) | gls_target_zones_base | 2 |  |
| `gls_target_ipsc_wall` | Target, IPSC (Wall) | gls_target_zones_base | 2 |  |
| `gls_target_ns_civ` | Target, No-Shoot, Civilian (Stand) | gls_target_zones_base | 2 |  |
| `gls_target_ns_civ_wall` | Target, No-Shoot, Civilian (Wall) | gls_target_zones_base | 2 |  |
| `gls_target_ns_hands` | Target, No-Shoot, Hands (Stand) | gls_target_zones_base | 2 |  |
| `gls_target_ns_hands_wall` | Target, No-Shoot, Hands (Wall) | gls_target_zones_base | 2 |  |
| `gls_target_ns_hostage` | Target, No-Shoot, Hostage (Stand) | gls_target_hostage_base | 2 |  |
| `gls_target_ns_hostage_wall` | Target, No-Shoot, Hostage (Wall) | gls_target_hostage_base | 2 |  |
| `gls_target_zones_base` |  | gls_target_base |  |  |

<details><summary><strong>Nested / sub-classes (217)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_door_1_close` | Close Door | `CfgVehicles/gls_cage_door_l_2m/UserActions` |
| `gls_door_1_locked` | Door Locked | `CfgVehicles/gls_cage_door_l_2m/UserActions` |
| `gls_door_1_open` | Open Door | `CfgVehicles/gls_cage_door_l_2m/UserActions` |
| `gls_door_1_close` | Close Door | `CfgVehicles/gls_cage_door_pocket_4m/UserActions` |
| `gls_door_1_locked` | Door Locked | `CfgVehicles/gls_cage_door_pocket_4m/UserActions` |
| `gls_door_1_open` | Open Door | `CfgVehicles/gls_cage_door_pocket_4m/UserActions` |
| `gls_door_1_close` | Close Door | `CfgVehicles/gls_cage_door_r_2m/UserActions` |
| `gls_door_1_locked` | Door Locked | `CfgVehicles/gls_cage_door_r_2m/UserActions` |
| `gls_door_1_open` | Open Door | `CfgVehicles/gls_cage_door_r_2m/UserActions` |
| `gls_door_1_close` | Close Shutter | `CfgVehicles/gls_cage_window_2m/UserActions` |
| `gls_door_1_locked` | Shutter Locked | `CfgVehicles/gls_cage_window_2m/UserActions` |
| `gls_door_1_open` | Open Shutter | `CfgVehicles/gls_cage_window_2m/UserActions` |
| `gls_arm_clear` | Clear Weapon | `CfgVehicles/gls_clearing_barrel/ACE_Actions/ACE_MainActions` |
| `gls_arm_level` | Keep Level | `CfgVehicles/gls_clearing_barrel/Attributes` |
| `gls_door_1_close` | Close Door | `CfgVehicles/gls_cmu_wall_door_double_4m/UserActions` |
| `gls_door_1_locked` | Door Locked | `CfgVehicles/gls_cmu_wall_door_double_4m/UserActions` |
| `gls_door_1_open` | Open Door | `CfgVehicles/gls_cmu_wall_door_double_4m/UserActions` |
| `gls_door_2_close` | Close Door | `CfgVehicles/gls_cmu_wall_door_double_4m/UserActions` |
| `gls_door_2_locked` | Door Locked | `CfgVehicles/gls_cmu_wall_door_double_4m/UserActions` |
| `gls_door_2_open` | Open Door | `CfgVehicles/gls_cmu_wall_door_double_4m/UserActions` |
| `gls_door_1_close` | Close Door | `CfgVehicles/gls_cmu_wall_door_l_2m/UserActions` |
| `gls_door_1_locked` | Door Locked | `CfgVehicles/gls_cmu_wall_door_l_2m/UserActions` |
| `gls_door_1_open` | Open Door | `CfgVehicles/gls_cmu_wall_door_l_2m/UserActions` |
| `gls_door_1_close` | Close Door | `CfgVehicles/gls_cmu_wall_door_pocket_4m/UserActions` |
| `gls_door_1_locked` | Door Locked | `CfgVehicles/gls_cmu_wall_door_pocket_4m/UserActions` |
| `gls_door_1_open` | Open Door | `CfgVehicles/gls_cmu_wall_door_pocket_4m/UserActions` |
| `gls_door_1_close` | Close Door | `CfgVehicles/gls_cmu_wall_door_r_2m/UserActions` |
| `gls_door_1_locked` | Door Locked | `CfgVehicles/gls_cmu_wall_door_r_2m/UserActions` |
| `gls_door_1_open` | Open Door | `CfgVehicles/gls_cmu_wall_door_r_2m/UserActions` |
| `gls_door_1_close` | Close Hatch | `CfgVehicles/gls_conc_floor_hatch_2m/UserActions` |
| `gls_door_1_locked` | Hatch Locked | `CfgVehicles/gls_conc_floor_hatch_2m/UserActions` |
| `gls_door_1_open` | Open Hatch | `CfgVehicles/gls_conc_floor_hatch_2m/UserActions` |
| `gls_arm_admin` | Storage (Admin) | `CfgVehicles/gls_locker_cage/ACE_Actions/ACE_MainActions` |
| `gls_arm_doorClose` | Close Doors | `CfgVehicles/gls_locker_cage/ACE_Actions/ACE_MainActions` |
| `gls_arm_doorOpen` | Open Doors | `CfgVehicles/gls_locker_cage/ACE_Actions/ACE_MainActions` |
| `gls_arm_open` | Open | `CfgVehicles/gls_locker_cage/ACE_Actions/ACE_MainActions` |
| `gls_arm_export` | Export to Clipboard | `CfgVehicles/gls_locker_cage/ACE_Actions/ACE_MainActions/gls_arm_admin` |
| `gls_arm_import` | Import from Text | `CfgVehicles/gls_locker_cage/ACE_Actions/ACE_MainActions/gls_arm_admin` |
| `gls_arm_saveNow` | Save Now | `CfgVehicles/gls_locker_cage/ACE_Actions/ACE_MainActions/gls_arm_admin` |
| `gls_arm_level` | Keep Level | `CfgVehicles/gls_locker_cage/Attributes` |
| `gls_arm_pid` | Persistent Storage ID | `CfgVehicles/gls_locker_cage/Attributes` |
| `gls_arm_admin` | Storage (Admin) | `CfgVehicles/gls_locker_gear/ACE_Actions/ACE_MainActions` |
| `gls_arm_editLabel` | Edit Name Plate | `CfgVehicles/gls_locker_gear/ACE_Actions/ACE_MainActions` |
| `gls_arm_open` | Open | `CfgVehicles/gls_locker_gear/ACE_Actions/ACE_MainActions` |
| `gls_arm_export` | Export to Clipboard | `CfgVehicles/gls_locker_gear/ACE_Actions/ACE_MainActions/gls_arm_admin` |
| `gls_arm_import` | Import from Text | `CfgVehicles/gls_locker_gear/ACE_Actions/ACE_MainActions/gls_arm_admin` |
| `gls_arm_saveNow` | Save Now | `CfgVehicles/gls_locker_gear/ACE_Actions/ACE_MainActions/gls_arm_admin` |
| `gls_arm_label` | Name Plate | `CfgVehicles/gls_locker_gear/Attributes` |
| `gls_arm_lbg` | Plate Color | `CfgVehicles/gls_locker_gear/Attributes` |
| `gls_arm_lbgc` | Plate Color (custom) | `CfgVehicles/gls_locker_gear/Attributes` |
| `gls_arm_level` | Keep Level | `CfgVehicles/gls_locker_gear/Attributes` |
| `gls_arm_lfg` | Text Color | `CfgVehicles/gls_locker_gear/Attributes` |
| `gls_arm_lfgc` | Text Color (custom) | `CfgVehicles/gls_locker_gear/Attributes` |
| `gls_arm_lfont` | Font | `CfgVehicles/gls_locker_gear/Attributes` |
| `gls_arm_lfontc` | Font (custom) | `CfgVehicles/gls_locker_gear/Attributes` |
| `gls_arm_lsize` | Text Size | `CfgVehicles/gls_locker_gear/Attributes` |
| `gls_arm_lsizec` | Text Size (custom) | `CfgVehicles/gls_locker_gear/Attributes` |
| `gls_arm_pid` | Persistent Storage ID | `CfgVehicles/gls_locker_gear/Attributes` |
| `gls_arm_admin` | Storage (Admin) | `CfgVehicles/gls_locker_team/ACE_Actions/ACE_MainActions` |
| `gls_arm_doorClose` | Close Doors | `CfgVehicles/gls_locker_team/ACE_Actions/ACE_MainActions` |
| `gls_arm_doorOpen` | Open Doors | `CfgVehicles/gls_locker_team/ACE_Actions/ACE_MainActions` |
| `gls_arm_editLabel` | Edit Name Plate | `CfgVehicles/gls_locker_team/ACE_Actions/ACE_MainActions` |
| `gls_arm_open` | Open | `CfgVehicles/gls_locker_team/ACE_Actions/ACE_MainActions` |
| `gls_arm_export` | Export to Clipboard | `CfgVehicles/gls_locker_team/ACE_Actions/ACE_MainActions/gls_arm_admin` |
| `gls_arm_import` | Import from Text | `CfgVehicles/gls_locker_team/ACE_Actions/ACE_MainActions/gls_arm_admin` |
| `gls_arm_saveNow` | Save Now | `CfgVehicles/gls_locker_team/ACE_Actions/ACE_MainActions/gls_arm_admin` |
| `gls_arm_label` | Name Plate | `CfgVehicles/gls_locker_team/Attributes` |
| `gls_arm_lbg` | Plate Color | `CfgVehicles/gls_locker_team/Attributes` |
| `gls_arm_lbgc` | Plate Color (custom) | `CfgVehicles/gls_locker_team/Attributes` |
| `gls_arm_level` | Keep Level | `CfgVehicles/gls_locker_team/Attributes` |
| `gls_arm_lfg` | Text Color | `CfgVehicles/gls_locker_team/Attributes` |
| `gls_arm_lfgc` | Text Color (custom) | `CfgVehicles/gls_locker_team/Attributes` |
| `gls_arm_lfont` | Font | `CfgVehicles/gls_locker_team/Attributes` |
| `gls_arm_lfontc` | Font (custom) | `CfgVehicles/gls_locker_team/Attributes` |
| `gls_arm_lsize` | Text Size | `CfgVehicles/gls_locker_team/Attributes` |
| `gls_arm_lsizec` | Text Size (custom) | `CfgVehicles/gls_locker_team/Attributes` |
| `gls_arm_pid` | Persistent Storage ID | `CfgVehicles/gls_locker_team/Attributes` |
| `gls_door_1_close` | Close Hatch | `CfgVehicles/gls_metal_floor_hatch_2m/UserActions` |
| `gls_door_1_locked` | Hatch Locked | `CfgVehicles/gls_metal_floor_hatch_2m/UserActions` |
| `gls_door_1_open` | Open Hatch | `CfgVehicles/gls_metal_floor_hatch_2m/UserActions` |
| `gls_mod_lock` | Locked | `CfgVehicles/gls_mod_door_base/Attributes` |
| `gls_mod_open` | Open at Start | `CfgVehicles/gls_mod_door_base/Attributes` |
| `gls_mod_paint` | Paint (Front) | `CfgVehicles/gls_mod_stu2_base/Attributes` |
| `gls_mod_paint2` | Paint (Back) | `CfgVehicles/gls_mod_stu2_base/Attributes` |
| `gls_mod_paint` | Paint | `CfgVehicles/gls_mod_stu_base/Attributes` |
| `gls_mod_paint` | Paint (Front) | `CfgVehicles/gls_mod_stu_door_base/Attributes` |
| `gls_mod_paint2` | Paint (Back) | `CfgVehicles/gls_mod_stu_door_base/Attributes` |
| `gls_bg_aroof` | Roof (Apartment Block) | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_catmat` | Porch and Balconies | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_ext` | Outer Walls | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_fbath` | Furniture: Bathroom | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_fbed` | Furniture: Bedroom | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_fhall` | Furniture: Hall | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_fkitchen` | Furniture: Kitchen | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_fliving` | Furniture: Living Room | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_floormat` | Floors and Ceilings | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_ftables` | Furniture: Tables (Middle of the Room) | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_furn` | Furniture | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_gfloor` | Ground Floor | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_hatch` | Roof Hatch (Flat Roof) | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_int` | Inner Walls | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_lock` | Locked Doors (%) | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_open` | Doors Open at Start (%) | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_paint` | Stucco Paint, Outside | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_paintin` | Stucco Paint, Inside | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_porch` | Front Porch (House) | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_roof` | Roof (House) | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_roofpropn` | Roof Prop Count | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_roofprops` | Roof Props (Flat Roof) | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_shape` | Footprint (House) | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_simple` | Roofs, Floors and Stairs as Simple Objects | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_stairmat` | Stairs | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_start` | Build at Mission Start | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_stories` | Stories | `CfgVehicles/gls_module_building/Attributes` |
| `gls_bg_type` | Type | `CfgVehicles/gls_module_building/Attributes` |
| `gls_sh_aicls0` | Enemy Class, OPFOR | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_aicls1` | Enemy Class, BLUFOR | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_aicls2` | Enemy Class, Independent | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_aihats` | Enemy Headgear | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_ailoadout` | Enemy Loadout | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_aiuniforms` | Enemy Uniforms | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_arsenal` | Arsenal Locker | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_arsfull` | Arsenal: Full ACE Arsenal | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_arsinit` | Arsenal: Custom Init | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_barrel` | Clearing Barrel | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_cat` | Catwalks (Single Story) | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_catmat` | Catwalks and Outside Stairs | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_clcls` | Clutter Classes | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_ctrl` | Control Point Class | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_extra` | Default: Extra Openings (%) | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_floormat` | Upper Floors and Roof | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_gfloor` | Ground Floor | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_lock` | Default: Locked Doors (%) | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_nscls` | No-Shoot Target Classes | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_nspct` | Default: No-Shoot Targets (%) | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_open` | Default: Doors Open at Start (%) | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_outer` | Outer Walls | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_pai` | Default: Enemies per Room | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_pclutter` | Default: Clutter | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_pdoors` | Default: Openings | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_plockrule` | Default: Locks On | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_proomsize` | Default: Room Size | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_pside` | Default: Enemy Side | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_pstairs` | Default: Inside Stairs | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_ptgt` | Default: Targets per Room | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_pwallmix` | Default: Interior Walls | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_simple` | Plain Walls as Simple Objects | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_start` | Generate Interior at Start | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_stories` | Stories | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_tgtcls` | Target Classes | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_tgtdir` | Target Heading Offset (deg) | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_wallpct` | Default: Wall-Mounted Targets (%) | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_winpct` | Default: Interior Windows (%) | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_wnscls` | Wall No-Shoot Target Classes | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_sh_wtgtcls` | Wall Target Classes | `CfgVehicles/gls_module_shoothouse/Attributes` |
| `gls_door_1_close` | Close Hatch | `CfgVehicles/gls_ply_floor_hatch_2m/UserActions` |
| `gls_door_1_locked` | Hatch Locked | `CfgVehicles/gls_ply_floor_hatch_2m/UserActions` |
| `gls_door_1_open` | Open Hatch | `CfgVehicles/gls_ply_floor_hatch_2m/UserActions` |
| `gls_door_1_close` | Close Door | `CfgVehicles/gls_ply_wall_door_double_4m/UserActions` |
| `gls_door_1_locked` | Door Locked | `CfgVehicles/gls_ply_wall_door_double_4m/UserActions` |
| `gls_door_1_open` | Open Door | `CfgVehicles/gls_ply_wall_door_double_4m/UserActions` |
| `gls_door_2_close` | Close Door | `CfgVehicles/gls_ply_wall_door_double_4m/UserActions` |
| `gls_door_2_locked` | Door Locked | `CfgVehicles/gls_ply_wall_door_double_4m/UserActions` |
| `gls_door_2_open` | Open Door | `CfgVehicles/gls_ply_wall_door_double_4m/UserActions` |
| `gls_door_1_close` | Close Door | `CfgVehicles/gls_ply_wall_door_double_4m_cmu/UserActions` |
| `gls_door_1_locked` | Door Locked | `CfgVehicles/gls_ply_wall_door_double_4m_cmu/UserActions` |
| `gls_door_1_open` | Open Door | `CfgVehicles/gls_ply_wall_door_double_4m_cmu/UserActions` |
| `gls_door_2_close` | Close Door | `CfgVehicles/gls_ply_wall_door_double_4m_cmu/UserActions` |
| `gls_door_2_locked` | Door Locked | `CfgVehicles/gls_ply_wall_door_double_4m_cmu/UserActions` |
| `gls_door_2_open` | Open Door | `CfgVehicles/gls_ply_wall_door_double_4m_cmu/UserActions` |
| `gls_door_1_close` | Close Door | `CfgVehicles/gls_ply_wall_door_l_2m/UserActions` |
| `gls_door_1_locked` | Door Locked | `CfgVehicles/gls_ply_wall_door_l_2m/UserActions` |
| `gls_door_1_open` | Open Door | `CfgVehicles/gls_ply_wall_door_l_2m/UserActions` |
| `gls_door_1_close` | Close Door | `CfgVehicles/gls_ply_wall_door_l_2m_cmu/UserActions` |
| `gls_door_1_locked` | Door Locked | `CfgVehicles/gls_ply_wall_door_l_2m_cmu/UserActions` |
| `gls_door_1_open` | Open Door | `CfgVehicles/gls_ply_wall_door_l_2m_cmu/UserActions` |
| `gls_door_1_close` | Close Door | `CfgVehicles/gls_ply_wall_door_pocket_4m/UserActions` |
| `gls_door_1_locked` | Door Locked | `CfgVehicles/gls_ply_wall_door_pocket_4m/UserActions` |
| `gls_door_1_open` | Open Door | `CfgVehicles/gls_ply_wall_door_pocket_4m/UserActions` |
| `gls_door_1_close` | Close Door | `CfgVehicles/gls_ply_wall_door_pocket_4m_cmu/UserActions` |
| `gls_door_1_locked` | Door Locked | `CfgVehicles/gls_ply_wall_door_pocket_4m_cmu/UserActions` |
| `gls_door_1_open` | Open Door | `CfgVehicles/gls_ply_wall_door_pocket_4m_cmu/UserActions` |
| `gls_door_1_close` | Close Door | `CfgVehicles/gls_ply_wall_door_r_2m/UserActions` |
| `gls_door_1_locked` | Door Locked | `CfgVehicles/gls_ply_wall_door_r_2m/UserActions` |
| `gls_door_1_open` | Open Door | `CfgVehicles/gls_ply_wall_door_r_2m/UserActions` |
| `gls_door_1_close` | Close Door | `CfgVehicles/gls_ply_wall_door_r_2m_cmu/UserActions` |
| `gls_door_1_locked` | Door Locked | `CfgVehicles/gls_ply_wall_door_r_2m_cmu/UserActions` |
| `gls_door_1_open` | Open Door | `CfgVehicles/gls_ply_wall_door_r_2m_cmu/UserActions` |
| `gls_arm_admin` | Storage (Admin) | `CfgVehicles/gls_rack_floor/ACE_Actions/ACE_MainActions` |
| `gls_arm_open` | Open | `CfgVehicles/gls_rack_floor/ACE_Actions/ACE_MainActions` |
| `gls_arm_export` | Export to Clipboard | `CfgVehicles/gls_rack_floor/ACE_Actions/ACE_MainActions/gls_arm_admin` |
| `gls_arm_import` | Import from Text | `CfgVehicles/gls_rack_floor/ACE_Actions/ACE_MainActions/gls_arm_admin` |
| `gls_arm_saveNow` | Save Now | `CfgVehicles/gls_rack_floor/ACE_Actions/ACE_MainActions/gls_arm_admin` |
| `gls_arm_level` | Keep Level | `CfgVehicles/gls_rack_floor/Attributes` |
| `gls_arm_pid` | Persistent Storage ID | `CfgVehicles/gls_rack_floor/Attributes` |
| `gls_arm_admin` | Storage (Admin) | `CfgVehicles/gls_rack_wall/ACE_Actions/ACE_MainActions` |
| `gls_arm_open` | Open | `CfgVehicles/gls_rack_wall/ACE_Actions/ACE_MainActions` |
| `gls_arm_export` | Export to Clipboard | `CfgVehicles/gls_rack_wall/ACE_Actions/ACE_MainActions/gls_arm_admin` |
| `gls_arm_import` | Import from Text | `CfgVehicles/gls_rack_wall/ACE_Actions/ACE_MainActions/gls_arm_admin` |
| `gls_arm_saveNow` | Save Now | `CfgVehicles/gls_rack_wall/ACE_Actions/ACE_MainActions/gls_arm_admin` |
| `gls_arm_pid` | Persistent Storage ID | `CfgVehicles/gls_rack_wall/Attributes` |
| `gls_door_1_close` | Close Door | `CfgVehicles/gls_stu_wall_door_double_4m/UserActions` |
| `gls_door_1_locked` | Door Locked | `CfgVehicles/gls_stu_wall_door_double_4m/UserActions` |
| `gls_door_1_open` | Open Door | `CfgVehicles/gls_stu_wall_door_double_4m/UserActions` |
| `gls_door_2_close` | Close Door | `CfgVehicles/gls_stu_wall_door_double_4m/UserActions` |
| `gls_door_2_locked` | Door Locked | `CfgVehicles/gls_stu_wall_door_double_4m/UserActions` |
| `gls_door_2_open` | Open Door | `CfgVehicles/gls_stu_wall_door_double_4m/UserActions` |
| `gls_door_1_close` | Close Door | `CfgVehicles/gls_stu_wall_door_l_2m/UserActions` |
| `gls_door_1_locked` | Door Locked | `CfgVehicles/gls_stu_wall_door_l_2m/UserActions` |
| `gls_door_1_open` | Open Door | `CfgVehicles/gls_stu_wall_door_l_2m/UserActions` |
| `gls_door_1_close` | Close Door | `CfgVehicles/gls_stu_wall_door_pocket_4m/UserActions` |
| `gls_door_1_locked` | Door Locked | `CfgVehicles/gls_stu_wall_door_pocket_4m/UserActions` |
| `gls_door_1_open` | Open Door | `CfgVehicles/gls_stu_wall_door_pocket_4m/UserActions` |
| `gls_door_1_close` | Close Door | `CfgVehicles/gls_stu_wall_door_r_2m/UserActions` |
| `gls_door_1_locked` | Door Locked | `CfgVehicles/gls_stu_wall_door_r_2m/UserActions` |
| `gls_door_1_open` | Open Door | `CfgVehicles/gls_stu_wall_door_r_2m/UserActions` |
| `gls_breach_charge` |  | `CfgVehicles/Item_gls_breach_charge/TransportMagazines` |

</details>


### CfgWeapons (weapons, items, headgear)

<details><summary><strong>Nested / sub-classes (1)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_breach_muzzle` | Breaching Charge | `CfgWeapons/Put` |

</details>


### Cfg3DEN (Eden editor)

<details><summary><strong>Nested / sub-classes (4)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_armory` |  | `Cfg3DEN/EventHandlers` |
| `gls_armory_building` |  | `Cfg3DEN/EventHandlers` |
| `gls_armory_modular` |  | `Cfg3DEN/EventHandlers` |
| `gls_armory_shoothouse` |  | `Cfg3DEN/EventHandlers` |

</details>


### CfgAmmo

**Top-level (2)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_breach_ammo` |  | DemoCharge_Remote_Ammo |  |  |
| `gls_breach_ammo_scripted` |  | gls_breach_ammo |  |  |


### CfgEditorCategories

**Top-level (2)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_cat_assets` | Glass Assets |  |  |  |
| `gls_cat_bp` | Glass Building Parts |  |  |  |


### CfgEditorSubcategories

**Top-level (25)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_subcat_armory` | Arms Room |  |  |  |
| `gls_subcat_bp_cage` | Cage Walls |  |  |  |
| `gls_subcat_bp_cmu_walls` | Cinder Block Walls |  |  |  |
| `gls_subcat_bp_conc_floors` | Concrete Floors |  |  |  |
| `gls_subcat_bp_conc_found` | Concrete Foundations |  |  |  |
| `gls_subcat_bp_metal_catwalks` | Metal Catwalks |  |  |  |
| `gls_subcat_bp_metal_floors` | Metal Floors |  |  |  |
| `gls_subcat_bp_metal_found` | Metal Foundations |  |  |  |
| `gls_subcat_bp_metal_stairs` | Metal Stairs |  |  |  |
| `gls_subcat_bp_parapets` | Roof Parapets |  |  |  |
| `gls_subcat_bp_ply_catwalks` | Plywood Catwalks |  |  |  |
| `gls_subcat_bp_ply_cmu_walls` | Plywood Walls, Cinder Block Core |  |  |  |
| `gls_subcat_bp_ply_floors` | Plywood Floors |  |  |  |
| `gls_subcat_bp_ply_found` | Plywood Foundations |  |  |  |
| `gls_subcat_bp_ply_rails` | Plywood Guardrails |  |  |  |
| `gls_subcat_bp_ply_stairs` | Plywood Stairs |  |  |  |
| `gls_subcat_bp_ply_walls` | Plywood Walls |  |  |  |
| `gls_subcat_bp_roof_gables` | Roof Gable Ends |  |  |  |
| `gls_subcat_bp_roof_metal` | Roofs, Corrugated Metal |  |  |  |
| `gls_subcat_bp_roof_shingle` | Roofs, Asphalt Shingle |  |  |  |
| `gls_subcat_bp_roof_thatch` | Roofs, Thatch |  |  |  |
| `gls_subcat_bp_roof_tile` | Roofs, Clay Tile |  |  |  |
| `gls_subcat_bp_stu_walls` | Stucco Walls |  |  |  |
| `gls_subcat_breach` | Breaching |  |  |  |
| `gls_subcat_targets` | Targets |  |  |  |


### CfgFactionClasses

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `GLS_ZeusModules` | Glass Modules |  |  |  |


### CfgPatches

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_armory` |  |  |  |  |


### Base classes this addon extends

Existing vanilla/ACE/SOG classes reopened to add content. Not new classnames.

| Config root | Class | Parent |
|---|---|---|
| Cfg3DEN | `Cfg3DEN` |  |
| Cfg3DEN | `EventHandlers` |  |
| CfgAmmo | `CfgAmmo` |  |
| CfgEditorCategories | `CfgEditorCategories` |  |
| CfgEditorSubcategories | `CfgEditorSubcategories` |  |
| CfgFactionClasses | `CfgFactionClasses` |  |
| CfgFunctions | `CfgFunctions` |  |
| CfgFunctions | `GLS` |  |
| CfgMagazines | `CfgMagazines` |  |
| CfgPatches | `CfgPatches` |  |
| CfgVehicles | `CfgVehicles` |  |
| CfgVehicles | `Module_F` | Logic |
| CfgWeapons | `CfgWeapons` |  |
| CfgWeapons | `Put` | Default |


---

## gls_briefing

*GLS Briefing Boards & Signs* - 262 classes.

### Registered in CfgPatches

These are the classes the engine advertises to Zeus and the editor.

<details><summary><code>units[]</code> - 26 entries</summary>

- `gls_brief_board_stand`
- `gls_brief_board_stand_map`
- `gls_brief_board_wall`
- `gls_brief_screen_tripod`
- `gls_brief_panel_1x1`
- `gls_brief_panel_2x1`
- `gls_brief_print`
- `gls_brief_sign_s_pole`
- `gls_brief_sign_s_wall`
- `gls_brief_sign_m_pole`
- `gls_brief_sign_m_wall`
- `gls_brief_sign_l_pole`
- `gls_brief_sign_l_wall`
- `gls_toc_sandtable`
- `gls_toc_sandtable_c`
- `gls_toc_sandtable_l`
- `gls_brief_screen_tripod_map`
- `gls_toc_crate`
- `gls_toc_net_green`
- `gls_toc_net_tan`
- `gls_toc_net_green_open`
- `gls_toc_net_tan_open`
- `gls_brief_sign_s_pole_clock`
- `gls_brief_sign_m_pole_clock`
- `gls_brief_board_stand_light`
- `weapon_gls_pointer_stick`

</details>

<details><summary><code>weapons[]</code> - 1 entries</summary>

- `gls_pointer_stick`

</details>


### CfgVehicles (objects, items, modules, ACE actions)

**Top-level (28)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_brief_board_stand` | Briefing Board (4x8, Stand) | gls_brief_ui_base | 2 | gls_subcat_brief_boards |
| `gls_brief_board_stand_light` | Briefing Board (4x8, Stand, Light Data) | gls_brief_board_stand |  |  |
| `gls_brief_board_stand_map` | Briefing Board (4x8, Stand, Live Map) | gls_brief_board_stand |  |  |
| `gls_brief_board_wall` | Briefing Board (4x8, Wall) | gls_brief_ui_base | 2 | gls_subcat_brief_boards |
| `gls_brief_panel_1x1` | Display Panel (1x1 m) | gls_brief_ui_base | 2 | gls_subcat_brief_boards |
| `gls_brief_panel_2x1` | Display Panel (2x1 m) | gls_brief_ui_base | 2 | gls_subcat_brief_boards |
| `gls_brief_print` | Recon Print (10x8 in) | gls_brief_ui_base | 2 |  |
| `gls_brief_screen_tripod` | Projection Screen (Tripod) | gls_brief_ui_base | 2 | gls_subcat_brief_boards |
| `gls_brief_screen_tripod_map` | Projection Screen (Tripod, Live Map) | gls_brief_screen_tripod |  |  |
| `gls_brief_sign_base` |  | NonStrategic | 0 | gls_subcat_signs |
| `gls_brief_sign_l_pole` | Sign (Large, Pole) | gls_brief_sign_base | 2 |  |
| `gls_brief_sign_l_wall` | Sign (Large, Wall) | gls_brief_sign_base | 2 |  |
| `gls_brief_sign_m_pole` | Sign (Medium, Pole) | gls_brief_sign_base | 2 |  |
| `gls_brief_sign_m_pole_clock` | Sign (Medium, Pole, Clock) | gls_brief_sign_m_pole |  |  |
| `gls_brief_sign_m_wall` | Sign (Medium, Wall) | gls_brief_sign_base | 2 |  |
| `gls_brief_sign_s_pole` | Sign (Small, Pole) | gls_brief_sign_base | 2 |  |
| `gls_brief_sign_s_pole_clock` | Sign (Small, Pole, Clock) | gls_brief_sign_s_pole |  |  |
| `gls_brief_sign_s_wall` | Sign (Small, Wall) | gls_brief_sign_base | 2 |  |
| `gls_brief_ui_base` |  | UserTexture1m_F | 0 | gls_subcat_brief_boards |
| `gls_toc_crate` | Field TOC Crate | ReammoBox_F | 2 | gls_subcat_logistics |
| `gls_toc_net_green` | Camo Net (Stable, Green, Large) | CamoNet_INDP_big_F | 2 | gls_subcat_logistics |
| `gls_toc_net_green_open` | Camo Net (Stable, Green, Open) | CamoNet_INDP_open_F | 2 | gls_subcat_logistics |
| `gls_toc_net_tan` | Camo Net (Stable, Tan, Large) | CamoNet_BLUFOR_big_F | 2 | gls_subcat_logistics |
| `gls_toc_net_tan_open` | Camo Net (Stable, Tan, Open) | CamoNet_BLUFOR_open_F | 2 | gls_subcat_logistics |
| `gls_toc_sandtable` | Sand Table (Terrain Relief) | NonStrategic | 2 | gls_subcat_brief_boards |
| `gls_toc_sandtable_c` | Sand Table (Terrain Relief, Coarse) | gls_toc_sandtable |  |  |
| `gls_toc_sandtable_l` | Sand Table (Terrain Relief, Large 4x4) | gls_toc_sandtable |  |  |
| `weapon_gls_pointer_stick` | Briefing Pointer Stick | Weapon_Base_F | 2 | gls_subcat_brief_boards |

<details><summary><strong>Nested / sub-classes (228)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_briefdefaults` |  | `CfgVehicles/gls_brief_board_stand` |
| `gls_align` | Text alignment | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_bgcolor` | Background | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_bgcolorc` | Background (custom) | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_edit` | Editable in game | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_finish` | Frame finish | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_finishc` | Frame finish (custom) | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_font` | Font | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_fontc` | Font (custom) | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_image` | Image path | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_livemap` | Live Map | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_maplocked` | Map: Zeus-only control | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_mapunits` | Map: show friendly groups | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_mode` | Content | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_photoaspect` | Photo aspect | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_photos` | Photos (one per line) | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_size` | Text size | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_sizec` | Text size (custom) | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_text` | Body text | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_textcolor` | Text color | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_textcolorc` | Text color (custom) | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_title` | Title | `CfgVehicles/gls_brief_board_stand/Attributes` |
| `gls_briefdefaults` |  | `CfgVehicles/gls_brief_board_stand_light` |
| `gls_mode` |  | `CfgVehicles/gls_brief_board_stand_light/Attributes` |
| `gls_size` |  | `CfgVehicles/gls_brief_board_stand_light/Attributes` |
| `gls_briefdefaults` |  | `CfgVehicles/gls_brief_board_stand_map` |
| `gls_livemap` |  | `CfgVehicles/gls_brief_board_stand_map/Attributes` |
| `gls_briefdefaults` |  | `CfgVehicles/gls_brief_board_wall` |
| `gls_align` | Text alignment | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_bgcolor` | Background | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_bgcolorc` | Background (custom) | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_edit` | Editable in game | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_finish` | Frame finish | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_finishc` | Frame finish (custom) | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_font` | Font | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_fontc` | Font (custom) | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_image` | Image path | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_livemap` | Live Map | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_maplocked` | Map: Zeus-only control | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_mapunits` | Map: show friendly groups | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_mode` | Content | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_photoaspect` | Photo aspect | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_photos` | Photos (one per line) | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_size` | Text size | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_sizec` | Text size (custom) | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_text` | Body text | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_textcolor` | Text color | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_textcolorc` | Text color (custom) | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_title` | Title | `CfgVehicles/gls_brief_board_wall/Attributes` |
| `gls_briefdefaults` |  | `CfgVehicles/gls_brief_panel_1x1` |
| `gls_align` | Text alignment | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_bgcolor` | Background | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_bgcolorc` | Background (custom) | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_edit` | Editable in game | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_finish` | Frame finish | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_finishc` | Frame finish (custom) | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_font` | Font | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_fontc` | Font (custom) | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_image` | Image path | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_livemap` | Live Map | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_maplocked` | Map: Zeus-only control | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_mapunits` | Map: show friendly groups | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_mode` | Content | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_photoaspect` | Photo aspect | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_photos` | Photos (one per line) | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_size` | Text size | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_sizec` | Text size (custom) | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_text` | Body text | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_textcolor` | Text color | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_textcolorc` | Text color (custom) | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_title` | Title | `CfgVehicles/gls_brief_panel_1x1/Attributes` |
| `gls_briefdefaults` |  | `CfgVehicles/gls_brief_panel_2x1` |
| `gls_align` | Text alignment | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_bgcolor` | Background | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_bgcolorc` | Background (custom) | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_edit` | Editable in game | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_finish` | Frame finish | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_finishc` | Frame finish (custom) | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_font` | Font | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_fontc` | Font (custom) | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_image` | Image path | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_livemap` | Live Map | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_maplocked` | Map: Zeus-only control | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_mapunits` | Map: show friendly groups | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_mode` | Content | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_photoaspect` | Photo aspect | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_photos` | Photos (one per line) | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_size` | Text size | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_sizec` | Text size (custom) | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_text` | Body text | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_textcolor` | Text color | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_textcolorc` | Text color (custom) | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_title` | Title | `CfgVehicles/gls_brief_panel_2x1/Attributes` |
| `gls_briefdefaults` |  | `CfgVehicles/gls_brief_print` |
| `gls_edit` | Editable in game | `CfgVehicles/gls_brief_print/Attributes` |
| `gls_finish` | Back finish | `CfgVehicles/gls_brief_print/Attributes` |
| `gls_finishc` | Back finish (custom) | `CfgVehicles/gls_brief_print/Attributes` |
| `gls_image` | Image path | `CfgVehicles/gls_brief_print/Attributes` |
| `gls_briefdefaults` |  | `CfgVehicles/gls_brief_screen_tripod` |
| `gls_align` | Text alignment | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_bgcolor` | Background | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_bgcolorc` | Background (custom) | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_edit` | Editable in game | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_finish` | Frame finish | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_finishc` | Frame finish (custom) | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_font` | Font | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_fontc` | Font (custom) | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_image` | Image path | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_livemap` | Live Map | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_maplocked` | Map: Zeus-only control | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_mapunits` | Map: show friendly groups | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_mode` | Content | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_photoaspect` | Photo aspect | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_photos` | Photos (one per line) | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_size` | Text size | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_sizec` | Text size (custom) | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_text` | Body text | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_textcolor` | Text color | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_textcolorc` | Text color (custom) | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_title` | Title | `CfgVehicles/gls_brief_screen_tripod/Attributes` |
| `gls_briefdefaults` |  | `CfgVehicles/gls_brief_screen_tripod_map` |
| `gls_livemap` |  | `CfgVehicles/gls_brief_screen_tripod_map/Attributes` |
| `gls_briefdefaults` |  | `CfgVehicles/gls_brief_sign_base` |
| `gls_bgcolor` | Sign Color | `CfgVehicles/gls_brief_sign_base/Attributes` |
| `gls_bgcolorc` | Sign Color (custom) | `CfgVehicles/gls_brief_sign_base/Attributes` |
| `gls_edit` | Editable in game | `CfgVehicles/gls_brief_sign_base/Attributes` |
| `gls_finish` | Frame / Pole Finish | `CfgVehicles/gls_brief_sign_base/Attributes` |
| `gls_finishc` | Frame / Pole Finish (custom) | `CfgVehicles/gls_brief_sign_base/Attributes` |
| `gls_font` | Font | `CfgVehicles/gls_brief_sign_base/Attributes` |
| `gls_fontc` | Font (custom) | `CfgVehicles/gls_brief_sign_base/Attributes` |
| `gls_image` | Image path | `CfgVehicles/gls_brief_sign_base/Attributes` |
| `gls_line1` | Line 1 | `CfgVehicles/gls_brief_sign_base/Attributes` |
| `gls_line2` | Line 2 | `CfgVehicles/gls_brief_sign_base/Attributes` |
| `gls_line3` | Line 3 | `CfgVehicles/gls_brief_sign_base/Attributes` |
| `gls_mode` | Content | `CfgVehicles/gls_brief_sign_base/Attributes` |
| `gls_size1` | Line 1 Size | `CfgVehicles/gls_brief_sign_base/Attributes` |
| `gls_size1c` | Line 1 Size (custom) | `CfgVehicles/gls_brief_sign_base/Attributes` |
| `gls_size2` | Line 2 Size | `CfgVehicles/gls_brief_sign_base/Attributes` |
| `gls_size2c` | Line 2 Size (custom) | `CfgVehicles/gls_brief_sign_base/Attributes` |
| `gls_size3` | Line 3 Size | `CfgVehicles/gls_brief_sign_base/Attributes` |
| `gls_size3c` | Line 3 Size (custom) | `CfgVehicles/gls_brief_sign_base/Attributes` |
| `gls_textcolor` | Text Color | `CfgVehicles/gls_brief_sign_base/Attributes` |
| `gls_textcolorc` | Text Color (custom) | `CfgVehicles/gls_brief_sign_base/Attributes` |
| `gls_bgcolor` | Sign Color | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_bgcolorc` | Sign Color (custom) | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_edit` | Editable in game | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_finish` | Frame / Pole Finish | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_finishc` | Frame / Pole Finish (custom) | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_font` | Font | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_fontc` | Font (custom) | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_glow` | Glow Tape | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_image` | Image path | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_line1` | Line 1 | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_line2` | Line 2 | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_line3` | Line 3 | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_mode` | Content | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_size1` | Line 1 Size | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_size1c` | Line 1 Size (custom) | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_size2` | Line 2 Size | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_size2c` | Line 2 Size (custom) | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_size3` | Line 3 Size | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_size3c` | Line 3 Size (custom) | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_textcolor` | Text Color | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_textcolorc` | Text Color (custom) | `CfgVehicles/gls_brief_sign_l_pole/Attributes` |
| `gls_bgcolor` | Sign Color | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_bgcolorc` | Sign Color (custom) | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_edit` | Editable in game | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_finish` | Frame / Pole Finish | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_finishc` | Frame / Pole Finish (custom) | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_font` | Font | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_fontc` | Font (custom) | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_glow` | Glow Tape | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_image` | Image path | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_line1` | Line 1 | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_line2` | Line 2 | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_line3` | Line 3 | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_mode` | Content | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_size1` | Line 1 Size | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_size1c` | Line 1 Size (custom) | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_size2` | Line 2 Size | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_size2c` | Line 2 Size (custom) | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_size3` | Line 3 Size | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_size3c` | Line 3 Size (custom) | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_textcolor` | Text Color | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_textcolorc` | Text Color (custom) | `CfgVehicles/gls_brief_sign_m_pole/Attributes` |
| `gls_briefdefaults` |  | `CfgVehicles/gls_brief_sign_m_pole_clock` |
| `gls_line1` |  | `CfgVehicles/gls_brief_sign_m_pole_clock/Attributes` |
| `gls_mode` |  | `CfgVehicles/gls_brief_sign_m_pole_clock/Attributes` |
| `gls_bgcolor` | Sign Color | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_bgcolorc` | Sign Color (custom) | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_edit` | Editable in game | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_finish` | Frame / Pole Finish | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_finishc` | Frame / Pole Finish (custom) | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_font` | Font | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_fontc` | Font (custom) | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_glow` | Glow Tape | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_image` | Image path | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_line1` | Line 1 | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_line2` | Line 2 | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_line3` | Line 3 | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_mode` | Content | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_size1` | Line 1 Size | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_size1c` | Line 1 Size (custom) | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_size2` | Line 2 Size | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_size2c` | Line 2 Size (custom) | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_size3` | Line 3 Size | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_size3c` | Line 3 Size (custom) | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_textcolor` | Text Color | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_textcolorc` | Text Color (custom) | `CfgVehicles/gls_brief_sign_s_pole/Attributes` |
| `gls_briefdefaults` |  | `CfgVehicles/gls_brief_sign_s_pole_clock` |
| `gls_line1` |  | `CfgVehicles/gls_brief_sign_s_pole_clock/Attributes` |
| `gls_mode` |  | `CfgVehicles/gls_brief_sign_s_pole_clock/Attributes` |
| `gls_briefdefaults` |  | `CfgVehicles/gls_toc_sandtable` |
| `gls_aopos` | AO center | `CfgVehicles/gls_toc_sandtable/Attributes` |
| `gls_aosize` | AO size | `CfgVehicles/gls_toc_sandtable/Attributes` |
| `gls_aosizec` | AO size (custom) | `CfgVehicles/gls_toc_sandtable/Attributes` |
| `gls_edit` | Editable in game | `CfgVehicles/gls_toc_sandtable/Attributes` |
| `gls_exag` | Relief | `CfgVehicles/gls_toc_sandtable/Attributes` |
| `gls_exagc` | Relief (custom) | `CfgVehicles/gls_toc_sandtable/Attributes` |
| `gls_finish` | Frame finish | `CfgVehicles/gls_toc_sandtable/Attributes` |
| `gls_finishc` | Frame finish (custom) | `CfgVehicles/gls_toc_sandtable/Attributes` |
| `gls_level` | Keep level | `CfgVehicles/gls_toc_sandtable/Attributes` |
| `gls_maplocked` | Zeus-only control | `CfgVehicles/gls_toc_sandtable/Attributes` |
| `gls_mapunits` | Show friendly groups | `CfgVehicles/gls_toc_sandtable/Attributes` |
| `gls_minis` | Miniatures | `CfgVehicles/gls_toc_sandtable/Attributes` |
| `gls_roads` | Roads | `CfgVehicles/gls_toc_sandtable/Attributes` |
| `gls_shade` | Hillshade | `CfgVehicles/gls_toc_sandtable/Attributes` |
| `gls_pointer_stick` |  | `CfgVehicles/weapon_gls_pointer_stick/TransportWeapons` |

</details>


### CfgWeapons (weapons, items, headgear)

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_pointer_stick` | Briefing Pointer Stick | hgun_P07_F | 2 |  |


### CfgEditorCategories

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_cat_assets` | Glass Assets |  |  |  |


### CfgEditorSubcategories

**Top-level (3)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_subcat_brief_boards` | Briefing Boards & Screens |  |  |  |
| `gls_subcat_logistics` | Logistics |  |  |  |
| `gls_subcat_signs` | Base Signs |  |  |  |


### CfgPatches

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_briefing` |  |  |  |  |


### Base classes this addon extends

Existing vanilla/ACE/SOG classes reopened to add content. Not new classnames.

| Config root | Class | Parent |
|---|---|---|
| CfgEditorCategories | `CfgEditorCategories` |  |
| CfgEditorSubcategories | `CfgEditorSubcategories` |  |
| CfgFunctions | `CfgFunctions` |  |
| CfgFunctions | `GLS` |  |
| CfgPatches | `CfgPatches` |  |
| CfgVehicles | `CfgVehicles` |  |
| CfgWeapons | `CfgWeapons` |  |


---

## gls_support

*GLS Radio Support* - 110 classes.

### Registered in CfgPatches

These are the classes the engine advertises to Zeus and the editor.

<details><summary><code>units[]</code> - 7 entries</summary>

- `gls_support_module_cas`
- `gls_support_module_transport`
- `gls_support_module_para`
- `gls_support_module_arty`
- `gls_support_module_logi`
- `gls_extract_module_base`
- `gls_extract_module_dz`

</details>


### CfgVehicles (objects, items, modules, ACE actions)

**Top-level (11)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_extract_module_base` | Support - Extraction Airbase | Module_F | 2 |  |
| `gls_extract_module_dz` | Support - Extraction Drop Zone | Module_F | 2 |  |
| `gls_extract_rig_base` | Extraction Rig | StaticWeapon | 1 |  |
| `gls_extract_rig_ladder` | Extraction Ladder | gls_extract_rig_base |  |  |
| `gls_extract_rig_penetrator` | Jungle Penetrator | gls_extract_rig_base |  |  |
| `gls_extract_rig_strings` | Extraction Strings | gls_extract_rig_base |  |  |
| `gls_support_module_arty` | Support - Artillery | Module_F | 2 |  |
| `gls_support_module_cas` | Support - CAS | Module_F | 2 |  |
| `gls_support_module_logi` | Support - Logistics | Module_F | 2 |  |
| `gls_support_module_para` | Support - Paradrop | Module_F | 2 |  |
| `gls_support_module_transport` | Support - Transport | Module_F | 2 |  |

<details><summary><strong>Nested / sub-classes (95)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_extract_menu` | Extraction | `CfgVehicles/CAManBase/ACE_SelfActions` |
| `gls_support_lift` | Lift Off | `CfgVehicles/CAManBase/ACE_SelfActions` |
| `gls_support_open` | Radio Support | `CfgVehicles/CAManBase/ACE_SelfActions` |
| `gls_support_rcRelease` | Release Controls | `CfgVehicles/CAManBase/ACE_SelfActions` |
| `gls_support_ripcord` | Pull Ripcord | `CfgVehicles/CAManBase/ACE_SelfActions` |
| `gls_support_taxi` | Talk To The Pilot | `CfgVehicles/CAManBase/ACE_SelfActions` |
| `gls_support_trNo` | Wrong Signal, Disregard | `CfgVehicles/CAManBase/ACE_SelfActions` |
| `gls_support_trYes` | Confirm Signal | `CfgVehicles/CAManBase/ACE_SelfActions` |
| `gls_extract_abort` | Cancel Extraction | `CfgVehicles/CAManBase/ACE_SelfActions/gls_extract_menu` |
| `gls_extract_call_ladder` | Rope Ladder | `CfgVehicles/CAManBase/ACE_SelfActions/gls_extract_menu` |
| `gls_extract_call_penetrator` | Jungle Penetrator | `CfgVehicles/CAManBase/ACE_SelfActions/gls_extract_menu` |
| `gls_extract_call_strings` | Strings | `CfgVehicles/CAManBase/ACE_SelfActions/gls_extract_menu` |
| `gls_extract_confirm` | Confirm Signal | `CfgVehicles/CAManBase/ACE_SelfActions/gls_extract_menu` |
| `gls_extract_deny` | Wrong Signal, Disregard | `CfgVehicles/CAManBase/ACE_SelfActions/gls_extract_menu` |
| `gls_extract_home` | Send Helicopter Home | `CfgVehicles/CAManBase/ACE_SelfActions/gls_extract_menu` |
| `gls_extract_call_ladder_here` | At My Position | `CfgVehicles/CAManBase/ACE_SelfActions/gls_extract_menu/gls_extract_call_ladder` |
| `gls_extract_call_ladder_map` | Mark On Map | `CfgVehicles/CAManBase/ACE_SelfActions/gls_extract_menu/gls_extract_call_ladder` |
| `gls_extract_call_penetrator_here` | At My Position | `CfgVehicles/CAManBase/ACE_SelfActions/gls_extract_menu/gls_extract_call_penetrator` |
| `gls_extract_call_penetrator_map` | Mark On Map | `CfgVehicles/CAManBase/ACE_SelfActions/gls_extract_menu/gls_extract_call_penetrator` |
| `gls_extract_call_strings_here` | At My Position | `CfgVehicles/CAManBase/ACE_SelfActions/gls_extract_menu/gls_extract_call_strings` |
| `gls_extract_call_strings_map` | Mark On Map | `CfgVehicles/CAManBase/ACE_SelfActions/gls_extract_menu/gls_extract_call_strings` |
| `gls_extract_callsign` | Callsign | `CfgVehicles/gls_extract_module_base/Attributes` |
| `gls_extract_heli` | Helicopter Class | `CfgVehicles/gls_extract_module_base/Attributes` |
| `gls_extract_isdz` | Also a Drop Zone | `CfgVehicles/gls_extract_module_base/Attributes` |
| `gls_extract_name` | Name | `CfgVehicles/gls_extract_module_base/Attributes` |
| `gls_extract_side` | Side | `CfgVehicles/gls_extract_module_base/Attributes` |
| `gls_extract_name` | Name | `CfgVehicles/gls_extract_module_dz/Attributes` |
| `gls_extract_side` | Side | `CfgVehicles/gls_extract_module_dz/Attributes` |
| `gls_extract_seat` |  | `CfgVehicles/gls_extract_rig_base` |
| `gls_seat1` |  | `CfgVehicles/gls_extract_rig_base/Turrets` |
| `gls_seat2` |  | `CfgVehicles/gls_extract_rig_base/Turrets` |
| `gls_seat3` |  | `CfgVehicles/gls_extract_rig_base/Turrets` |
| `gls_seat4` |  | `CfgVehicles/gls_extract_rig_base/Turrets` |
| `gls_seat5` |  | `CfgVehicles/gls_extract_rig_base/Turrets` |
| `gls_seat6` |  | `CfgVehicles/gls_extract_rig_base/Turrets` |
| `gls_seat7` |  | `CfgVehicles/gls_extract_rig_base/Turrets` |
| `gls_seat8` |  | `CfgVehicles/gls_extract_rig_base/Turrets` |
| `gls_seat1` |  | `CfgVehicles/gls_extract_rig_penetrator/Turrets` |
| `gls_seat2` |  | `CfgVehicles/gls_extract_rig_penetrator/Turrets` |
| `gls_seat3` |  | `CfgVehicles/gls_extract_rig_penetrator/Turrets` |
| `gls_support_callsign` | Callsign | `CfgVehicles/gls_support_module_arty/Attributes` |
| `gls_support_class` | Gun Class | `CfgVehicles/gls_support_module_arty/Attributes` |
| `gls_support_cond` | Call Condition | `CfgVehicles/gls_support_module_arty/Attributes` |
| `gls_support_cooldown` | Cooldown (s) | `CfgVehicles/gls_support_module_arty/Attributes` |
| `gls_support_flight` | Guns | `CfgVehicles/gls_support_module_arty/Attributes` |
| `gls_support_name` | Console Name | `CfgVehicles/gls_support_module_arty/Attributes` |
| `gls_support_side` | Side | `CfgVehicles/gls_support_module_arty/Attributes` |
| `gls_support_sorties` | Fire Missions | `CfgVehicles/gls_support_module_arty/Attributes` |
| `gls_support_tot` | Time To First Round (s) | `CfgVehicles/gls_support_module_arty/Attributes` |
| `gls_support_callsign` | Callsign | `CfgVehicles/gls_support_module_cas/Attributes` |
| `gls_support_class` | Aircraft Class | `CfgVehicles/gls_support_module_cas/Attributes` |
| `gls_support_cond` | Call Condition | `CfgVehicles/gls_support_module_cas/Attributes` |
| `gls_support_cooldown` | Cooldown (s) | `CfgVehicles/gls_support_module_cas/Attributes` |
| `gls_support_flight` | Flight Size | `CfgVehicles/gls_support_module_cas/Attributes` |
| `gls_support_name` | Console Name | `CfgVehicles/gls_support_module_cas/Attributes` |
| `gls_support_passes` | Max Passes | `CfgVehicles/gls_support_module_cas/Attributes` |
| `gls_support_side` | Side | `CfgVehicles/gls_support_module_cas/Attributes` |
| `gls_support_sorties` | Sorties | `CfgVehicles/gls_support_module_cas/Attributes` |
| `gls_support_tot` | Time On Target, Ground (s) | `CfgVehicles/gls_support_module_cas/Attributes` |
| `gls_support_totStack` | Time On Target, Stack (s) | `CfgVehicles/gls_support_module_cas/Attributes` |
| `gls_support_callsign` | Callsign | `CfgVehicles/gls_support_module_logi/Attributes` |
| `gls_support_class` | Aircraft Class | `CfgVehicles/gls_support_module_logi/Attributes` |
| `gls_support_cond` | Call Condition | `CfgVehicles/gls_support_module_logi/Attributes` |
| `gls_support_cooldown` | Cooldown (s) | `CfgVehicles/gls_support_module_logi/Attributes` |
| `gls_support_crate` | Crate Class | `CfgVehicles/gls_support_module_logi/Attributes` |
| `gls_support_name` | Console Name | `CfgVehicles/gls_support_module_logi/Attributes` |
| `gls_support_side` | Side | `CfgVehicles/gls_support_module_logi/Attributes` |
| `gls_support_sorties` | Sorties | `CfgVehicles/gls_support_module_logi/Attributes` |
| `gls_support_tot` | Time To Drop (s) | `CfgVehicles/gls_support_module_logi/Attributes` |
| `gls_support_wlAmmo` | Allowed: Ammunition | `CfgVehicles/gls_support_module_logi/Attributes` |
| `gls_support_wlGear` | Allowed: Special equipment | `CfgVehicles/gls_support_module_logi/Attributes` |
| `gls_support_wlGren` | Allowed: Grenades and explosives | `CfgVehicles/gls_support_module_logi/Attributes` |
| `gls_support_wlHead` | Allowed: Headgear | `CfgVehicles/gls_support_module_logi/Attributes` |
| `gls_support_wlMed` | Allowed: Medical | `CfgVehicles/gls_support_module_logi/Attributes` |
| `gls_support_wlPack` | Allowed: Backpacks | `CfgVehicles/gls_support_module_logi/Attributes` |
| `gls_support_wlUni` | Allowed: Uniforms | `CfgVehicles/gls_support_module_logi/Attributes` |
| `gls_support_wlVest` | Allowed: Vests and webbing | `CfgVehicles/gls_support_module_logi/Attributes` |
| `gls_support_wlWeap` | Allowed: Weapons | `CfgVehicles/gls_support_module_logi/Attributes` |
| `gls_support_callsign` | Callsign | `CfgVehicles/gls_support_module_para/Attributes` |
| `gls_support_class` | Aircraft Class | `CfgVehicles/gls_support_module_para/Attributes` |
| `gls_support_cond` | Call Condition | `CfgVehicles/gls_support_module_para/Attributes` |
| `gls_support_cooldown` | Cooldown (s) | `CfgVehicles/gls_support_module_para/Attributes` |
| `gls_support_name` | Console Name | `CfgVehicles/gls_support_module_para/Attributes` |
| `gls_support_side` | Side | `CfgVehicles/gls_support_module_para/Attributes` |
| `gls_support_sorties` | Sorties | `CfgVehicles/gls_support_module_para/Attributes` |
| `gls_support_tot` | Time To Drop (s) | `CfgVehicles/gls_support_module_para/Attributes` |
| `gls_support_callsign` | Callsign | `CfgVehicles/gls_support_module_transport/Attributes` |
| `gls_support_class` | Helicopter Class | `CfgVehicles/gls_support_module_transport/Attributes` |
| `gls_support_cond` | Call Condition | `CfgVehicles/gls_support_module_transport/Attributes` |
| `gls_support_cooldown` | Cooldown (s) | `CfgVehicles/gls_support_module_transport/Attributes` |
| `gls_support_flight` | Flight Size | `CfgVehicles/gls_support_module_transport/Attributes` |
| `gls_support_name` | Console Name | `CfgVehicles/gls_support_module_transport/Attributes` |
| `gls_support_side` | Side | `CfgVehicles/gls_support_module_transport/Attributes` |
| `gls_support_sorties` | Sorties | `CfgVehicles/gls_support_module_transport/Attributes` |
| `gls_support_tot` | Time To Pickup (s) | `CfgVehicles/gls_support_module_transport/Attributes` |

</details>


### CfgFactionClasses

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `GLS_ZeusModules` | Glass Modules |  |  |  |


### CfgPatches

**Top-level (2)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_extract` |  |  |  |  |
| `gls_support` |  |  |  |  |


### CfgSounds

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_extract_winch` |  |  |  |  |


### Base classes this addon extends

Existing vanilla/ACE/SOG classes reopened to add content. Not new classnames.

| Config root | Class | Parent |
|---|---|---|
| CfgFactionClasses | `CfgFactionClasses` |  |
| CfgFunctions | `CfgFunctions` |  |
| CfgFunctions | `GLS` |  |
| CfgPatches | `CfgPatches` |  |
| CfgSounds | `CfgSounds` |  |
| CfgVehicles | `CAManBase` | Man |
| CfgVehicles | `CfgVehicles` |  |
| CfgVehicles | `Module_F` | Logic |
| CfgVehicles | `StaticWeapon` | LandVehicle |


---

## gls_travel

*GLS Travel* - 15 classes.

### Registered in CfgPatches

These are the classes the engine advertises to Zeus and the editor.

<details><summary><code>units[]</code> - 1 entries</summary>

- `gls_module_shuttle`

</details>


### CfgVehicles (objects, items, modules, ACE actions)

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_module_shuttle` | Travel - Air Shuttle Station | Module_F | 2 |  |

<details><summary><strong>Nested / sub-classes (10)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_foot_travel` | Fast Travel | `CfgVehicles/CAManBase/ACE_SelfActions` |
| `gls_shuttle_class` | Helicopter | `CfgVehicles/gls_module_shuttle/Attributes` |
| `gls_shuttle_classCustom` | Helicopter (custom) | `CfgVehicles/gls_module_shuttle/Attributes` |
| `gls_shuttle_color` | Action Color | `CfgVehicles/gls_module_shuttle/Attributes` |
| `gls_shuttle_colorCustom` | Action Color (custom) | `CfgVehicles/gls_module_shuttle/Attributes` |
| `gls_shuttle_dist` | Arrival Distance (m) | `CfgVehicles/gls_module_shuttle/Attributes` |
| `gls_shuttle_locked` | Locked | `CfgVehicles/gls_module_shuttle/Attributes` |
| `gls_shuttle_name` | Station Name | `CfgVehicles/gls_module_shuttle/Attributes` |
| `gls_shuttle_safe` | Invulnerable | `CfgVehicles/gls_module_shuttle/Attributes` |
| `gls_shuttle_side` | Arrival Side | `CfgVehicles/gls_module_shuttle/Attributes` |

</details>


### Cfg3DEN (Eden editor)

<details><summary><strong>Nested / sub-classes (2)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_travel_light` | GLS: Travel | `Cfg3DEN/Object/AttributeCategories` |
| `gls_light_board` | Light Insertion Board | `Cfg3DEN/Object/AttributeCategories/gls_travel_light/Attributes` |

</details>


### CfgFactionClasses

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `GLS_ZeusModules` | Glass Modules |  |  |  |


### CfgPatches

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_travel` |  |  |  |  |


### Base classes this addon extends

Existing vanilla/ACE/SOG classes reopened to add content. Not new classnames.

| Config root | Class | Parent |
|---|---|---|
| Cfg3DEN | `Cfg3DEN` |  |
| Cfg3DEN | `Object` |  |
| CfgFactionClasses | `CfgFactionClasses` |  |
| CfgFunctions | `CfgFunctions` |  |
| CfgFunctions | `GLS` |  |
| CfgPatches | `CfgPatches` |  |
| CfgVehicles | `CAManBase` | Man |
| CfgVehicles | `CfgVehicles` |  |
| CfgVehicles | `Module_F` | Logic |


---

## gls_markers

*Advanced Markers* - 35 classes.


### CfgMarkers

**Top-level (34)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_mkr_abf` |  | gls_mkr_base | 2 |  |
| `gls_mkr_aslt` |  | gls_mkr_base | 2 |  |
| `gls_mkr_atc` |  | gls_mkr_base | 2 |  |
| `gls_mkr_atk` |  | gls_mkr_base | 2 |  |
| `gls_mkr_axis_main` |  | gls_mkr_base | 2 |  |
| `gls_mkr_base` |  |  | 0 |  |
| `gls_mkr_block` |  | gls_mkr_base | 2 |  |
| `gls_mkr_breach` |  | gls_mkr_base | 2 |  |
| `gls_mkr_bypass` |  | gls_mkr_base | 2 |  |
| `gls_mkr_catk` |  | gls_mkr_base | 2 |  |
| `gls_mkr_ccp` |  | gls_mkr_base | 2 |  |
| `gls_mkr_checkpoint` |  | gls_mkr_base | 2 |  |
| `gls_mkr_clear` |  | gls_mkr_base | 2 |  |
| `gls_mkr_decision` |  | gls_mkr_base | 2 |  |
| `gls_mkr_destroy` |  | gls_mkr_base | 2 |  |
| `gls_mkr_fix` |  | gls_mkr_base | 2 |  |
| `gls_mkr_ld` |  | gls_mkr_base | 2 |  |
| `gls_mkr_loa` |  | gls_mkr_base | 2 |  |
| `gls_mkr_lz` |  | gls_mkr_base | 2 |  |
| `gls_mkr_neutralize` |  | gls_mkr_base | 2 |  |
| `gls_mkr_obj` |  | gls_mkr_base | 2 |  |
| `gls_mkr_op` |  | gls_mkr_base | 2 |  |
| `gls_mkr_orp` |  | gls_mkr_base | 2 |  |
| `gls_mkr_penetrate` |  | gls_mkr_base | 2 |  |
| `gls_mkr_pl` |  | gls_mkr_base | 2 |  |
| `gls_mkr_poi` |  | gls_mkr_base | 2 |  |
| `gls_mkr_rally` |  | gls_mkr_base | 2 |  |
| `gls_mkr_sbf` |  | gls_mkr_base | 2 |  |
| `gls_mkr_search` |  | gls_mkr_base | 2 |  |
| `gls_mkr_secure` |  | gls_mkr_base | 2 |  |
| `gls_mkr_seize` |  | gls_mkr_base | 2 |  |
| `gls_mkr_suppress` |  | gls_mkr_base | 2 |  |
| `gls_mkr_vdo` |  | gls_mkr_base | 2 |  |
| `gls_mkr_waypoint` |  | gls_mkr_base | 2 |  |


### CfgPatches

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_markers` |  |  |  |  |


### Base classes this addon extends

Existing vanilla/ACE/SOG classes reopened to add content. Not new classnames.

| Config root | Class | Parent |
|---|---|---|
| CfgMarkerClasses | `AdvancedMarkers` |  |
| CfgMarkerClasses | `CfgMarkerClasses` |  |
| CfgMarkers | `CfgMarkers` |  |
| CfgPatches | `CfgPatches` |  |

---

## gls_mountain

*GLS Mountaineering* - 301 classes.

### Registered in CfgPatches

These are the classes the engine advertises to Zeus and the editor.

<details><summary><code>units[]</code> - 7 entries</summary>

- `item_gls_swissseat`
- `item_gls_rope`
- `gls_mountain_anchor`
- `item_gls_cargonet`
- `gls_mountain_netbar`
- `gls_mountain_wall20`
- `gls_mountain_tower40`

</details>

<details><summary><code>weapons[]</code> - 3 entries</summary>

- `gls_swissseat`
- `gls_rope`
- `gls_cargonet`

</details>


### CfgVehicles (objects, items, modules, ACE actions)

**Top-level (231)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_mountain_anchor` | Rope Anchor (Eyebolt Plate) | gls_mountain_anchor_base | 2 |  |
| `gls_mountain_anchor_base` |  | NonStrategic | 0 | gls_subcat_mountain |
| `gls_mountain_hang_<n>` (179 variants, n = 100 to 12000) |  | gls_mountain_hang_base |  |  |
| `gls_mountain_hang_base` |  | gls_mountain_hung_base |  |  |
| `gls_mountain_hung_base` | Rope (Rigged) | NonStrategic | 1 |  |
| `gls_mountain_net_<n>` (39 variants, n = 100 to 2000) |  | gls_mountain_net_base |  |  |
| `gls_mountain_net_base` | Cargo Net (Hung) | gls_mountain_hung_base |  |  |
| `gls_mountain_netbar` | Cargo Net Spar | gls_mountain_anchor_base | 2 |  |
| `gls_mountain_struct_base` |  | gls_mountain_anchor_base | 0 |  |
| `gls_mountain_tieoff` | Rope Tie-Off | gls_mountain_anchor_base | 1 |  |
| `gls_mountain_tower40` | Rappel Tower (40 ft) | gls_mountain_struct_base | 2 |  |
| `gls_mountain_wall20` | Rappel Wall, Long (20 ft) | gls_mountain_struct_base | 2 |  |
| `item_gls_cargonet` | Cargo Net | Item_Base_F | 2 | gls_subcat_mountain |
| `item_gls_rope` | Rappelling Rope | Item_Base_F | 2 | gls_subcat_mountain |
| `item_gls_swissseat` | Swiss Seat | Item_Base_F | 2 | gls_subcat_mountain |

<details><summary><strong>Nested / sub-classes (31)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_mountain` | Rope | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_mountain_climb` | Grab Rope | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_mountain` |
| `gls_mountain_edge` | Rig Rope Here | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_mountain` |
| `gls_mountain_edgeNet` | Hang Cargo Net Here | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_mountain` |
| `gls_mountain_heli` | Fast Rope | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_mountain` |
| `gls_mountain_net` | Hang Cargo Net | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_mountain` |
| `gls_mountain_off` | Get Off Rope | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_mountain` |
| `gls_mountain_rappel` | Rappel | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_mountain` |
| `gls_mountain_reach` | Reach for Rope | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_mountain` |
| `gls_mountain_recover` | Recover Rope | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_mountain` |
| `gls_mountain_recoverNet` | Recover Cargo Net | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_mountain` |
| `gls_mountain_rig` | Rig Rope | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_mountain` |
| `gls_mountain_tacOff` | Weapon Stowed | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_mountain` |
| `gls_mountain_tacOn` | Weapon Ready | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment/gls_mountain` |
| `gls_mountain_rigStart` | Rigged at Start | `CfgVehicles/gls_mountain_anchor/Attributes` |
| `gls_mountain_rigStart` | Ropes Rigged at Start | `CfgVehicles/gls_mountain_anchor_base/Attributes` |
| `gls_mountain_type` | Rappel Face | `CfgVehicles/gls_mountain_anchor_base/Attributes` |
| `gls_mountain_metal` | Metal Construction | `CfgVehicles/gls_mountain_netbar/Attributes` |
| `gls_mountain_rigStart` | Net Hung at Start | `CfgVehicles/gls_mountain_netbar/Attributes` |
| `gls_mountain_bg` | Slogan Background | `CfgVehicles/gls_mountain_struct_base/Attributes` |
| `gls_mountain_color` | Slogan Color | `CfgVehicles/gls_mountain_struct_base/Attributes` |
| `gls_mountain_colorCustom` | Slogan Color (custom) | `CfgVehicles/gls_mountain_struct_base/Attributes` |
| `gls_mountain_font` | Slogan Font | `CfgVehicles/gls_mountain_struct_base/Attributes` |
| `gls_mountain_fontCustom` | Slogan Font (custom) | `CfgVehicles/gls_mountain_struct_base/Attributes` |
| `gls_mountain_image` | Image | `CfgVehicles/gls_mountain_struct_base/Attributes` |
| `gls_mountain_imgPos` | Image Position | `CfgVehicles/gls_mountain_struct_base/Attributes` |
| `gls_mountain_l1` | Slogan Line 1 | `CfgVehicles/gls_mountain_struct_base/Attributes` |
| `gls_mountain_l2` | Slogan Line 2 | `CfgVehicles/gls_mountain_struct_base/Attributes` |
| `gls_mountain_l3` | Slogan Line 3 | `CfgVehicles/gls_mountain_struct_base/Attributes` |
| `gls_mountain_metal` | Metal Construction | `CfgVehicles/gls_mountain_struct_base/Attributes` |
| `gls_mountain_slogan` | Slogan | `CfgVehicles/gls_mountain_struct_base/Attributes` |

</details>


### CfgWeapons (weapons, items, headgear)

**Top-level (3)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_cargonet` | Cargo Net | ACE_ItemCore | 2 |  |
| `gls_rope` | Rappelling Rope | ACE_ItemCore | 2 |  |
| `gls_swissseat` | Swiss Seat | ACE_ItemCore | 2 |  |


### CfgEditorCategories

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_cat_assets` | Glass Assets |  |  |  |


### CfgEditorSubcategories

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_subcat_mountain` | Mountaineering |  |  |  |


### CfgGesturesMale

<details><summary><strong>Nested / sub-classes (3)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_rope_jump1` |  | `CfgGesturesMale/States` |
| `gls_rope_jump2` |  | `CfgGesturesMale/States` |
| `gls_rope_jump3` |  | `CfgGesturesMale/States` |

</details>


### CfgMovesBasic

<details><summary><strong>Nested / sub-classes (6)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_rope_actions` |  | `CfgMovesBasic/Actions` |
| `gls_rope_baseactions` |  | `CfgMovesBasic/Actions` |
| `gls_rope_deadactions` |  | `CfgMovesBasic/Actions` |
| `gls_rope_idleactions` |  | `CfgMovesBasic/Actions` |
| `gls_rope_idlepistolactions` |  | `CfgMovesBasic/Actions` |
| `gls_rope_pistolactions` |  | `CfgMovesBasic/Actions` |

</details>


### CfgMovesMaleSdr

<details><summary><strong>Nested / sub-classes (24)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_rope_aim` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_aim_frompistol` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_aim_frompistol_end` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_aim_idling` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_aim_no_actions` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_aim_pistol` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_aim_pistol_idling` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_aim_pistol_no_actions` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_aim_topistol` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_aim_topistol_end` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_base` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_base_aim` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_base_idle` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_base_idlepistol` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_base_marksman` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_base_pistol` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_die` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_die_pistol` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_idle` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_idle_idling` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_idle_no_actions` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_idle_pistol` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_idle_pistol_idling` |  | `CfgMovesMaleSdr/States` |
| `gls_rope_idle_pistol_no_actions` |  | `CfgMovesMaleSdr/States` |

</details>


### CfgPatches

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_mountain` |  |  |  |  |


### Base classes this addon extends

Existing vanilla/ACE/SOG classes reopened to add content. Not new classnames.

| Config root | Class | Parent |
|---|---|---|
| CfgEditorCategories | `CfgEditorCategories` |  |
| CfgEditorSubcategories | `CfgEditorSubcategories` |  |
| CfgFunctions | `CfgFunctions` |  |
| CfgFunctions | `GLS` |  |
| CfgGesturesMale | `Actions` |  |
| CfgGesturesMale | `BlendAnims` |  |
| CfgGesturesMale | `CfgGesturesMale` |  |
| CfgGesturesMale | `Default` |  |
| CfgGesturesMale | `ManActions` |  |
| CfgGesturesMale | `States` |  |
| CfgMovesBasic | `Actions` |  |
| CfgMovesBasic | `CfgMovesBasic` |  |
| CfgMovesBasic | `ManActions` |  |
| CfgMovesMaleSdr | `BlendAnims` | BlendAnims |
| CfgMovesMaleSdr | `CfgMovesMaleSdr` |  |
| CfgMovesMaleSdr | `States` |  |
| CfgPatches | `CfgPatches` |  |
| CfgVehicles | `CAManBase` | Man |
| CfgVehicles | `CfgVehicles` |  |
| CfgWeapons | `CfgWeapons` |  |


---

## gls_fishing

*GLS Fishing* - 231 classes.

### Registered in CfgPatches

These are the classes the engine advertises to Zeus and the editor.

<details><summary><code>units[]</code> - 99 entries</summary>

- `item_gls_fish_rod_branch`
- `item_gls_book_fish`
- `item_gls_fish_rod_spin`
- `item_gls_fish_rod_fly`
- `item_gls_dynamite`
- `item_gls_fish_junk_boot`
- `gls_module_fishpop`
- `gls_fishobj_snakehead`
- `gls_fishobj_walkingcat`
- `gls_fishobj_mekongcat`
- `gls_fishobj_tilapia`
- `gls_fishobj_climbperch`
- `gls_fishobj_gourami`
- `gls_fishobj_arowana`
- `gls_fishobj_barramundi`
- `gls_fishobj_mahseer`
- `gls_fishobj_pangasius`
- `gls_fishobj_milkfish`
- `gls_fishobj_betta`
- `gls_fishobj_mudskipper`
- `gls_fishobj_fwstingray`
- `gls_fishobj_grouper`
- `gls_fishobj_snapper`
- `gls_fishobj_mackerel`
- `gls_fishobj_yellowfin`
- `gls_fishobj_mahimahi`
- `gls_fishobj_blacktip`
- `gls_fishobj_bullshark`
- `gls_fishobj_hammerhead`
- `gls_fishobj_puffer`
- `gls_fishobj_clownfish`
- `gls_fishobj_moray`
- `gls_fishobj_barracuda`
- `gls_fishobj_parrotfish`
- `gls_fishobj_pomfret`
- `gls_fishobj_coraltrout`
- `gls_fishobj_gtrevally`
- `gls_fishobj_lionfish`
- `gls_fishobj_grasscarp`
- `gls_fishobj_goldfish`
- `gls_fishobj_koi`
- `gls_fishobj_eel`
- `gls_fishobj_ayu`
- `gls_fishobj_amberjack`
- `gls_fishobj_sturgeon`
- `gls_fishobj_rohu`
- `gls_fishobj_hilsa`
- `gls_fishobj_wallago`
- `gls_fishobj_goonch`
- `gls_fishobj_nileperch`
- `gls_fishobj_tigerfish`
- `gls_fishobj_seabream`
- `gls_fishobj_lungfish`
- `gls_fishobj_perch`
- `gls_fishobj_carp`
- `gls_fishobj_pike`
- `gls_fishobj_browntrout`
- `gls_fishobj_salmon`
- `gls_fishobj_wels`
- `gls_fishobj_zander`
- `gls_fishobj_cod`
- `gls_fishobj_herring`
- `gls_fishobj_seabass`
- `gls_fishobj_flounder`
- `gls_fishobj_halibut`
- `gls_fishobj_bream`
- `gls_fishobj_lmbass`
- `gls_fishobj_bluegill`
- `gls_fishobj_catfish`
- `gls_fishobj_rbtrout`
- `gls_fishobj_stripedbass`
- `gls_fishobj_crappie`
- `gls_fishobj_gar`
- `gls_fishobj_musky`
- `gls_fishobj_sockeye`
- `gls_fishobj_redfish`
- `gls_fishobj_tarpon`
- `gls_fishobj_walleye`
- `gls_fishobj_snook`
- `gls_fishobj_bonefish`
- `gls_fishobj_marlin`
- `gls_fishobj_piranha`
- `gls_fishobj_peacockbass`
- `gls_fishobj_arapaima`
- `gls_fishobj_pacu`
- `gls_fishobj_electriceel`
- `gls_fishobj_redtailcat`
- `gls_fishobj_dorado`
- `gls_fishobj_humuhumu`
- `gls_fishobj_murraycod`
- `gls_fishobj_char`
- `gls_fishobj_greenlandshark`
- `gls_fishobj_anglerfish`
- `gls_fishobj_sunfish`
- `gls_fishobj_coelacanth`
- `gls_fishobj_oarfish`
- `gls_fishobj_blobfish`
- `gls_fishobj_axolotl`
- `gls_fishobj_piranha_gold`

</details>

<details><summary><code>weapons[]</code> - 102 entries</summary>

- `gls_fish_rod_branch`
- `gls_book_fish`
- `gls_fish_rod_spin`
- `gls_fish_rod_fly`
- `gls_fish_junk_boot`
- `gls_fish_junk_can`
- `gls_fish_junk_sandal`
- `gls_fish_junk_line`
- `gls_fish_junk_branch`
- `gls_fish_junk_weeds`
- `gls_fish_snakehead`
- `gls_fish_walkingcat`
- `gls_fish_mekongcat`
- `gls_fish_tilapia`
- `gls_fish_climbperch`
- `gls_fish_gourami`
- `gls_fish_arowana`
- `gls_fish_barramundi`
- `gls_fish_mahseer`
- `gls_fish_pangasius`
- `gls_fish_milkfish`
- `gls_fish_betta`
- `gls_fish_mudskipper`
- `gls_fish_fwstingray`
- `gls_fish_grouper`
- `gls_fish_snapper`
- `gls_fish_mackerel`
- `gls_fish_yellowfin`
- `gls_fish_mahimahi`
- `gls_fish_blacktip`
- `gls_fish_bullshark`
- `gls_fish_hammerhead`
- `gls_fish_puffer`
- `gls_fish_clownfish`
- `gls_fish_moray`
- `gls_fish_barracuda`
- `gls_fish_parrotfish`
- `gls_fish_pomfret`
- `gls_fish_coraltrout`
- `gls_fish_gtrevally`
- `gls_fish_lionfish`
- `gls_fish_grasscarp`
- `gls_fish_goldfish`
- `gls_fish_koi`
- `gls_fish_eel`
- `gls_fish_ayu`
- `gls_fish_amberjack`
- `gls_fish_sturgeon`
- `gls_fish_rohu`
- `gls_fish_hilsa`
- `gls_fish_wallago`
- `gls_fish_goonch`
- `gls_fish_nileperch`
- `gls_fish_tigerfish`
- `gls_fish_seabream`
- `gls_fish_lungfish`
- `gls_fish_perch`
- `gls_fish_carp`
- `gls_fish_pike`
- `gls_fish_browntrout`
- `gls_fish_salmon`
- `gls_fish_wels`
- `gls_fish_zander`
- `gls_fish_cod`
- `gls_fish_herring`
- `gls_fish_seabass`
- `gls_fish_flounder`
- `gls_fish_halibut`
- `gls_fish_bream`
- `gls_fish_lmbass`
- `gls_fish_bluegill`
- `gls_fish_catfish`
- `gls_fish_rbtrout`
- `gls_fish_stripedbass`
- `gls_fish_crappie`
- `gls_fish_gar`
- `gls_fish_musky`
- `gls_fish_sockeye`
- `gls_fish_redfish`
- `gls_fish_tarpon`
- `gls_fish_walleye`
- `gls_fish_snook`
- `gls_fish_bonefish`
- `gls_fish_marlin`
- `gls_fish_piranha`
- `gls_fish_peacockbass`
- `gls_fish_arapaima`
- `gls_fish_pacu`
- `gls_fish_electriceel`
- `gls_fish_redtailcat`
- `gls_fish_dorado`
- `gls_fish_humuhumu`
- `gls_fish_murraycod`
- `gls_fish_char`
- `gls_fish_greenlandshark`
- `gls_fish_anglerfish`
- `gls_fish_sunfish`
- `gls_fish_coelacanth`
- `gls_fish_oarfish`
- `gls_fish_blobfish`
- `gls_fish_axolotl`
- `gls_fish_piranha_gold`

</details>

<details><summary><code>magazines[]</code> - 1 entries</summary>

- `gls_dynamite`

</details>


### CfgMagazines (magazines, carried items)

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_dynamite` | Dynamite | HandGrenade | 2 |  |


### CfgVehicles (objects, items, modules, ACE actions)

**Top-level (100)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_fishobj_amberjack` | Fish, Large (Amberjack) | gls_fishobj_base |  |  |
| `gls_fishobj_anglerfish` | Fish, Medium (Anglerfish) | gls_fishobj_base |  |  |
| `gls_fishobj_arapaima` | Fish, Huge (Arapaima) | gls_fishobj_base |  |  |
| `gls_fishobj_arowana` | Fish, Large (Asian Arowana) | gls_fishobj_base |  |  |
| `gls_fishobj_axolotl` | Fish, Medium (Axolotl) | gls_fishobj_base |  |  |
| `gls_fishobj_ayu` | Fish, Small (Ayu (Sweetfish)) | gls_fishobj_base |  |  |
| `gls_fishobj_barracuda` | Fish, Large (Barracuda) | gls_fishobj_base |  |  |
| `gls_fishobj_barramundi` | Fish, Large (Barramundi) | gls_fishobj_base |  |  |
| `gls_fishobj_base` | Fish | ThingX | 1 | gls_subcat_fishing |
| `gls_fishobj_betta` | Fish, Small (Siamese Fighting Fish) | gls_fishobj_base |  |  |
| `gls_fishobj_blacktip` | Fish, Large (Blacktip Reef Shark) | gls_fishobj_base |  |  |
| `gls_fishobj_blobfish` | Fish, Small (Blobfish) | gls_fishobj_base |  |  |
| `gls_fishobj_bluegill` | Fish, Small (Bluegill) | gls_fishobj_base |  |  |
| `gls_fishobj_bonefish` | Fish, Medium (Bonefish) | gls_fishobj_base |  |  |
| `gls_fishobj_bream` | Fish, Medium (Common Bream) | gls_fishobj_base |  |  |
| `gls_fishobj_browntrout` | Fish, Medium (Brown Trout) | gls_fishobj_base |  |  |
| `gls_fishobj_bullshark` | Fish, Huge (Bull Shark) | gls_fishobj_base |  |  |
| `gls_fishobj_carp` | Fish, Medium (Common Carp) | gls_fishobj_base |  |  |
| `gls_fishobj_catfish` | Fish, Large (Channel Catfish) | gls_fishobj_base | 2 |  |
| `gls_fishobj_char` | Fish, Medium (Arctic Char) | gls_fishobj_base |  |  |
| `gls_fishobj_climbperch` | Fish, Small (Climbing Perch) | gls_fishobj_base |  |  |
| `gls_fishobj_clownfish` | Fish, Small (Clownfish) | gls_fishobj_base |  |  |
| `gls_fishobj_cod` | Fish, Large (Atlantic Cod) | gls_fishobj_base |  |  |
| `gls_fishobj_coelacanth` | Fish, Large (Coelacanth) | gls_fishobj_base |  |  |
| `gls_fishobj_coraltrout` | Fish, Medium (Coral Trout) | gls_fishobj_base |  |  |
| `gls_fishobj_crappie` | Fish, Small (Crappie) | gls_fishobj_base |  |  |
| `gls_fishobj_dorado` | Fish, Large (Golden Dorado) | gls_fishobj_base |  |  |
| `gls_fishobj_eel` | Fish, Medium (Freshwater Eel) | gls_fishobj_base |  |  |
| `gls_fishobj_electriceel` | Fish, Large (Electric Eel) | gls_fishobj_base |  |  |
| `gls_fishobj_flounder` | Fish, Medium (Flounder) | gls_fishobj_base |  |  |
| `gls_fishobj_fwstingray` | Fish, Large (Giant Freshwater Stingray) | gls_fishobj_base |  |  |
| `gls_fishobj_gar` | Fish, Huge (Alligator Gar) | gls_fishobj_base |  |  |
| `gls_fishobj_goldfish` | Fish, Small (Goldfish) | gls_fishobj_base |  |  |
| `gls_fishobj_goonch` | Fish, Huge (Goonch Catfish) | gls_fishobj_base |  |  |
| `gls_fishobj_gourami` | Fish, Medium (Giant Gourami) | gls_fishobj_base |  |  |
| `gls_fishobj_grasscarp` | Fish, Large (Grass Carp) | gls_fishobj_base |  |  |
| `gls_fishobj_greenlandshark` | Fish, Huge (Greenland Shark) | gls_fishobj_base |  |  |
| `gls_fishobj_grouper` | Fish, Large (Grouper) | gls_fishobj_base |  |  |
| `gls_fishobj_gtrevally` | Fish, Large (Giant Trevally) | gls_fishobj_base |  |  |
| `gls_fishobj_halibut` | Fish, Large (Halibut) | gls_fishobj_base |  |  |
| `gls_fishobj_hammerhead` | Fish, Huge (Hammerhead Shark) | gls_fishobj_base |  |  |
| `gls_fishobj_herring` | Fish, Small (Herring) | gls_fishobj_base |  |  |
| `gls_fishobj_hilsa` | Fish, Medium (Hilsa) | gls_fishobj_base |  |  |
| `gls_fishobj_humuhumu` | Fish, Small (Humuhumunukunukuāpua‘a) | gls_fishobj_base |  |  |
| `gls_fishobj_koi` | Fish, Medium (Koi) | gls_fishobj_base |  |  |
| `gls_fishobj_lionfish` | Fish, Small (Lionfish) | gls_fishobj_base |  |  |
| `gls_fishobj_lmbass` | Fish, Medium (Largemouth Bass) | gls_fishobj_base |  |  |
| `gls_fishobj_lungfish` | Fish, Large (African Lungfish) | gls_fishobj_base |  |  |
| `gls_fishobj_mackerel` | Fish, Medium (Mackerel) | gls_fishobj_base |  |  |
| `gls_fishobj_mahimahi` | Fish, Large (Mahi-Mahi) | gls_fishobj_base |  |  |
| `gls_fishobj_mahseer` | Fish, Large (Golden Mahseer) | gls_fishobj_base |  |  |
| `gls_fishobj_marlin` | Fish, Huge (Blue Marlin) | gls_fishobj_base |  |  |
| `gls_fishobj_mekongcat` | Fish, Huge (Mekong Giant Catfish) | gls_fishobj_base |  |  |
| `gls_fishobj_milkfish` | Fish, Medium (Milkfish) | gls_fishobj_base |  |  |
| `gls_fishobj_moray` | Fish, Large (Moray Eel) | gls_fishobj_base |  |  |
| `gls_fishobj_mudskipper` | Fish, Small (Mudskipper) | gls_fishobj_base |  |  |
| `gls_fishobj_murraycod` | Fish, Large (Murray Cod) | gls_fishobj_base |  |  |
| `gls_fishobj_musky` | Fish, Large (Muskellunge) | gls_fishobj_base |  |  |
| `gls_fishobj_nileperch` | Fish, Huge (Nile Perch) | gls_fishobj_base |  |  |
| `gls_fishobj_oarfish` | Fish, Huge (Oarfish) | gls_fishobj_base |  |  |
| `gls_fishobj_pacu` | Fish, Medium (Pacu) | gls_fishobj_base |  |  |
| `gls_fishobj_pangasius` | Fish, Large (Iridescent Shark) | gls_fishobj_base |  |  |
| `gls_fishobj_parrotfish` | Fish, Medium (Parrotfish) | gls_fishobj_base |  |  |
| `gls_fishobj_peacockbass` | Fish, Medium (Peacock Bass) | gls_fishobj_base |  |  |
| `gls_fishobj_perch` | Fish, Small (Perch) | gls_fishobj_base | 2 |  |
| `gls_fishobj_pike` | Fish, Large (Northern Pike) | gls_fishobj_base |  |  |
| `gls_fishobj_piranha` | Fish, Small (Red-Bellied Piranha) | gls_fishobj_base |  |  |
| `gls_fishobj_piranha_gold` | Fish, Small (Golden Piranha) | gls_fishobj_base |  |  |
| `gls_fishobj_pomfret` | Fish, Medium (Pomfret) | gls_fishobj_base |  |  |
| `gls_fishobj_puffer` | Fish, Small (Pufferfish) | gls_fishobj_base |  |  |
| `gls_fishobj_rbtrout` | Fish, Medium (Rainbow Trout) | gls_fishobj_base |  |  |
| `gls_fishobj_redfish` | Fish, Large (Red Drum) | gls_fishobj_base |  |  |
| `gls_fishobj_redtailcat` | Fish, Large (Redtail Catfish) | gls_fishobj_base |  |  |
| `gls_fishobj_rohu` | Fish, Medium (Rohu) | gls_fishobj_base |  |  |
| `gls_fishobj_salmon` | Fish, Large (Atlantic Salmon) | gls_fishobj_base |  |  |
| `gls_fishobj_seabass` | Fish, Medium (European Sea Bass) | gls_fishobj_base |  |  |
| `gls_fishobj_seabream` | Fish, Medium (Sea Bream) | gls_fishobj_base |  |  |
| `gls_fishobj_snakehead` | Fish, Medium (Snakehead) | gls_fishobj_base |  |  |
| `gls_fishobj_snapper` | Fish, Medium (Red Snapper) | gls_fishobj_base |  |  |
| `gls_fishobj_snook` | Fish, Large (Snook) | gls_fishobj_base |  |  |
| `gls_fishobj_sockeye` | Fish, Large (Sockeye Salmon) | gls_fishobj_base |  |  |
| `gls_fishobj_stripedbass` | Fish, Large (Striped Bass) | gls_fishobj_base |  |  |
| `gls_fishobj_sturgeon` | Fish, Large (Sturgeon) | gls_fishobj_base |  |  |
| `gls_fishobj_sunfish` | Fish, Huge (Ocean Sunfish) | gls_fishobj_base |  |  |
| `gls_fishobj_tarpon` | Fish, Huge (Tarpon) | gls_fishobj_base |  |  |
| `gls_fishobj_tigerfish` | Fish, Medium (Tigerfish) | gls_fishobj_base |  |  |
| `gls_fishobj_tilapia` | Fish, Medium (Tilapia) | gls_fishobj_base |  |  |
| `gls_fishobj_walkingcat` | Fish, Medium (Walking Catfish) | gls_fishobj_base |  |  |
| `gls_fishobj_wallago` | Fish, Large (Wallago Catfish) | gls_fishobj_base |  |  |
| `gls_fishobj_walleye` | Fish, Medium (Walleye) | gls_fishobj_base |  |  |
| `gls_fishobj_wels` | Fish, Huge (Wels Catfish) | gls_fishobj_base |  |  |
| `gls_fishobj_yellowfin` | Fish, Huge (Yellowfin Tuna) | gls_fishobj_base |  |  |
| `gls_fishobj_zander` | Fish, Medium (Zander) | gls_fishobj_base |  |  |
| `gls_module_fishpop` | Fishing - Fish Population | Module_F | 2 |  |
| `item_gls_book_fish` | Fish: A Field Guide for the Hungry and the Bored | Item_Base_F | 2 | gls_subcat_books |
| `item_gls_dynamite` | Dynamite | Item_Base_F | 2 | gls_subcat_fishing |
| `item_gls_fish_junk_boot` | Junk: Old Boot | Item_Base_F | 2 | gls_subcat_fishing |
| `item_gls_fish_rod_branch` | Fishing Pole (Branch) | Item_Base_F | 2 | gls_subcat_fishing |
| `item_gls_fish_rod_fly` | Fishing Rod (Fly Reel) | Item_Base_F | 2 | gls_subcat_fishing |
| `item_gls_fish_rod_spin` | Fishing Rod (Spincast Reel) | Item_Base_F | 2 | gls_subcat_fishing |

<details><summary><strong>Nested / sub-classes (11)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_fish_cast` | Fish | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_fish_pole` | Make a Fishing Pole | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_fish_put` | Put Down Fish | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_fish_reel` | Reel In | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_fish_take` | Take Fish | `CfgVehicles/gls_fishobj_base/ACE_Actions/ACE_MainActions` |
| `gls_fish_odd` | Oddballs | `CfgVehicles/gls_module_fishpop/Attributes` |
| `gls_fish_pole` | Make a Fishing Pole | `CfgVehicles/gls_module_fishpop/Attributes` |
| `gls_fish_region` | Region | `CfgVehicles/gls_module_fishpop/Attributes` |
| `gls_fish_water` | Water | `CfgVehicles/gls_module_fishpop/Attributes` |
| `gls_fish_whole` | Whole Mission | `CfgVehicles/gls_module_fishpop/Attributes` |
| `gls_book_read` | Read | `CfgVehicles/item_gls_book_fish/ACE_Actions/ACE_MainActions` |

</details>


### CfgWeapons (weapons, items, headgear)

**Top-level (103)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_book_fish` | Fish: A Field Guide for the Hungry and the Bored | CBA_MiscItem | 2 |  |
| `gls_fish_amberjack` | Fish, Large (Amberjack) | gls_fish_base |  |  |
| `gls_fish_anglerfish` | Fish, Medium (Anglerfish) | gls_fish_base |  |  |
| `gls_fish_arapaima` | Fish, Huge (Arapaima) | gls_fish_base |  |  |
| `gls_fish_arowana` | Fish, Large (Asian Arowana) | gls_fish_base |  |  |
| `gls_fish_axolotl` | Fish, Medium (Axolotl) | gls_fish_base |  |  |
| `gls_fish_ayu` | Fish, Small (Ayu (Sweetfish)) | gls_fish_base |  |  |
| `gls_fish_barracuda` | Fish, Large (Barracuda) | gls_fish_base |  |  |
| `gls_fish_barramundi` | Fish, Large (Barramundi) | gls_fish_base |  |  |
| `gls_fish_base` | Fish | ACE_ItemCore | 2 |  |
| `gls_fish_betta` | Fish, Small (Siamese Fighting Fish) | gls_fish_base |  |  |
| `gls_fish_blacktip` | Fish, Large (Blacktip Reef Shark) | gls_fish_base |  |  |
| `gls_fish_blobfish` | Fish, Small (Blobfish) | gls_fish_base |  |  |
| `gls_fish_bluegill` | Fish, Small (Bluegill) | gls_fish_base |  |  |
| `gls_fish_bonefish` | Fish, Medium (Bonefish) | gls_fish_base |  |  |
| `gls_fish_bream` | Fish, Medium (Common Bream) | gls_fish_base |  |  |
| `gls_fish_browntrout` | Fish, Medium (Brown Trout) | gls_fish_base |  |  |
| `gls_fish_bullshark` | Fish, Huge (Bull Shark) | gls_fish_base |  |  |
| `gls_fish_carp` | Fish, Medium (Common Carp) | gls_fish_base |  |  |
| `gls_fish_catfish` | Fish, Large (Channel Catfish) | gls_fish_base |  |  |
| `gls_fish_char` | Fish, Medium (Arctic Char) | gls_fish_base |  |  |
| `gls_fish_climbperch` | Fish, Small (Climbing Perch) | gls_fish_base |  |  |
| `gls_fish_clownfish` | Fish, Small (Clownfish) | gls_fish_base |  |  |
| `gls_fish_cod` | Fish, Large (Atlantic Cod) | gls_fish_base |  |  |
| `gls_fish_coelacanth` | Fish, Large (Coelacanth) | gls_fish_base |  |  |
| `gls_fish_coraltrout` | Fish, Medium (Coral Trout) | gls_fish_base |  |  |
| `gls_fish_crappie` | Fish, Small (Crappie) | gls_fish_base |  |  |
| `gls_fish_dorado` | Fish, Large (Golden Dorado) | gls_fish_base |  |  |
| `gls_fish_eel` | Fish, Medium (Freshwater Eel) | gls_fish_base |  |  |
| `gls_fish_electriceel` | Fish, Large (Electric Eel) | gls_fish_base |  |  |
| `gls_fish_flounder` | Fish, Medium (Flounder) | gls_fish_base |  |  |
| `gls_fish_fwstingray` | Fish, Large (Giant Freshwater Stingray) | gls_fish_base |  |  |
| `gls_fish_gar` | Fish, Huge (Alligator Gar) | gls_fish_base |  |  |
| `gls_fish_goldfish` | Fish, Small (Goldfish) | gls_fish_base |  |  |
| `gls_fish_goonch` | Fish, Huge (Goonch Catfish) | gls_fish_base |  |  |
| `gls_fish_gourami` | Fish, Medium (Giant Gourami) | gls_fish_base |  |  |
| `gls_fish_grasscarp` | Fish, Large (Grass Carp) | gls_fish_base |  |  |
| `gls_fish_greenlandshark` | Fish, Huge (Greenland Shark) | gls_fish_base |  |  |
| `gls_fish_grouper` | Fish, Large (Grouper) | gls_fish_base |  |  |
| `gls_fish_gtrevally` | Fish, Large (Giant Trevally) | gls_fish_base |  |  |
| `gls_fish_halibut` | Fish, Large (Halibut) | gls_fish_base |  |  |
| `gls_fish_hammerhead` | Fish, Huge (Hammerhead Shark) | gls_fish_base |  |  |
| `gls_fish_herring` | Fish, Small (Herring) | gls_fish_base |  |  |
| `gls_fish_hilsa` | Fish, Medium (Hilsa) | gls_fish_base |  |  |
| `gls_fish_humuhumu` | Fish, Small (Humuhumunukunukuāpua‘a) | gls_fish_base |  |  |
| `gls_fish_junk_boot` | Junk: Old Boot | ACE_ItemCore | 2 |  |
| `gls_fish_junk_branch` | Junk: Waterlogged Branch | gls_fish_junk_boot |  |  |
| `gls_fish_junk_can` | Junk: Rusted Tin Can | gls_fish_junk_boot |  |  |
| `gls_fish_junk_line` | Junk: Tangled Fishing Line | gls_fish_junk_boot |  |  |
| `gls_fish_junk_sandal` | Junk: Sandal | gls_fish_junk_boot |  |  |
| `gls_fish_junk_weeds` | Junk: Water Weeds | gls_fish_junk_boot |  |  |
| `gls_fish_koi` | Fish, Medium (Koi) | gls_fish_base |  |  |
| `gls_fish_lionfish` | Fish, Small (Lionfish) | gls_fish_base |  |  |
| `gls_fish_lmbass` | Fish, Medium (Largemouth Bass) | gls_fish_base |  |  |
| `gls_fish_lungfish` | Fish, Large (African Lungfish) | gls_fish_base |  |  |
| `gls_fish_mackerel` | Fish, Medium (Mackerel) | gls_fish_base |  |  |
| `gls_fish_mahimahi` | Fish, Large (Mahi-Mahi) | gls_fish_base |  |  |
| `gls_fish_mahseer` | Fish, Large (Golden Mahseer) | gls_fish_base |  |  |
| `gls_fish_marlin` | Fish, Huge (Blue Marlin) | gls_fish_base |  |  |
| `gls_fish_mekongcat` | Fish, Huge (Mekong Giant Catfish) | gls_fish_base |  |  |
| `gls_fish_milkfish` | Fish, Medium (Milkfish) | gls_fish_base |  |  |
| `gls_fish_moray` | Fish, Large (Moray Eel) | gls_fish_base |  |  |
| `gls_fish_mudskipper` | Fish, Small (Mudskipper) | gls_fish_base |  |  |
| `gls_fish_murraycod` | Fish, Large (Murray Cod) | gls_fish_base |  |  |
| `gls_fish_musky` | Fish, Large (Muskellunge) | gls_fish_base |  |  |
| `gls_fish_nileperch` | Fish, Huge (Nile Perch) | gls_fish_base |  |  |
| `gls_fish_oarfish` | Fish, Huge (Oarfish) | gls_fish_base |  |  |
| `gls_fish_pacu` | Fish, Medium (Pacu) | gls_fish_base |  |  |
| `gls_fish_pangasius` | Fish, Large (Iridescent Shark) | gls_fish_base |  |  |
| `gls_fish_parrotfish` | Fish, Medium (Parrotfish) | gls_fish_base |  |  |
| `gls_fish_peacockbass` | Fish, Medium (Peacock Bass) | gls_fish_base |  |  |
| `gls_fish_perch` | Fish, Small (Perch) | gls_fish_base |  |  |
| `gls_fish_pike` | Fish, Large (Northern Pike) | gls_fish_base |  |  |
| `gls_fish_piranha` | Fish, Small (Red-Bellied Piranha) | gls_fish_base |  |  |
| `gls_fish_piranha_gold` | Fish, Small (Golden Piranha) | gls_fish_base |  |  |
| `gls_fish_pomfret` | Fish, Medium (Pomfret) | gls_fish_base |  |  |
| `gls_fish_puffer` | Fish, Small (Pufferfish) | gls_fish_base |  |  |
| `gls_fish_rbtrout` | Fish, Medium (Rainbow Trout) | gls_fish_base |  |  |
| `gls_fish_redfish` | Fish, Large (Red Drum) | gls_fish_base |  |  |
| `gls_fish_redtailcat` | Fish, Large (Redtail Catfish) | gls_fish_base |  |  |
| `gls_fish_rod_branch` | Fishing Pole (Branch) | ACE_ItemCore | 2 |  |
| `gls_fish_rod_fly` | Fishing Rod (Fly Reel) | gls_fish_rod_branch |  |  |
| `gls_fish_rod_spin` | Fishing Rod (Spincast Reel) | gls_fish_rod_branch |  |  |
| `gls_fish_rohu` | Fish, Medium (Rohu) | gls_fish_base |  |  |
| `gls_fish_salmon` | Fish, Large (Atlantic Salmon) | gls_fish_base |  |  |
| `gls_fish_seabass` | Fish, Medium (European Sea Bass) | gls_fish_base |  |  |
| `gls_fish_seabream` | Fish, Medium (Sea Bream) | gls_fish_base |  |  |
| `gls_fish_snakehead` | Fish, Medium (Snakehead) | gls_fish_base |  |  |
| `gls_fish_snapper` | Fish, Medium (Red Snapper) | gls_fish_base |  |  |
| `gls_fish_snook` | Fish, Large (Snook) | gls_fish_base |  |  |
| `gls_fish_sockeye` | Fish, Large (Sockeye Salmon) | gls_fish_base |  |  |
| `gls_fish_stripedbass` | Fish, Large (Striped Bass) | gls_fish_base |  |  |
| `gls_fish_sturgeon` | Fish, Large (Sturgeon) | gls_fish_base |  |  |
| `gls_fish_sunfish` | Fish, Huge (Ocean Sunfish) | gls_fish_base |  |  |
| `gls_fish_tarpon` | Fish, Huge (Tarpon) | gls_fish_base |  |  |
| `gls_fish_tigerfish` | Fish, Medium (Tigerfish) | gls_fish_base |  |  |
| `gls_fish_tilapia` | Fish, Medium (Tilapia) | gls_fish_base |  |  |
| `gls_fish_walkingcat` | Fish, Medium (Walking Catfish) | gls_fish_base |  |  |
| `gls_fish_wallago` | Fish, Large (Wallago Catfish) | gls_fish_base |  |  |
| `gls_fish_walleye` | Fish, Medium (Walleye) | gls_fish_base |  |  |
| `gls_fish_wels` | Fish, Huge (Wels Catfish) | gls_fish_base |  |  |
| `gls_fish_yellowfin` | Fish, Huge (Yellowfin Tuna) | gls_fish_base |  |  |
| `gls_fish_zander` | Fish, Medium (Zander) | gls_fish_base |  |  |

<details><summary><strong>Nested / sub-classes (1)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_muzzle_dynamite` |  | `CfgWeapons/Throw` |

</details>


### CfgAmmo

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_ammo_dynamite` |  | GrenadeHand |  |  |


### CfgEditorCategories

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_cat_assets` | Glass Assets |  |  |  |


### CfgEditorSubcategories

**Top-level (2)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_subcat_books` | Documents & Books |  |  |  |
| `gls_subcat_fishing` | Fishing |  |  |  |


### CfgFactionClasses

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `GLS_ZeusModules` | Glass Modules |  |  |  |


### CfgGesturesMale

<details><summary><strong>Nested / sub-classes (3)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_fish_calib` |  | `CfgGesturesMale/States` |
| `gls_fish_hold` |  | `CfgGesturesMale/States` |
| `gls_fish_hold_out` |  | `CfgGesturesMale/States` |

</details>


### CfgPatches

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_fishing` |  |  |  |  |


### CfgSounds

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_fish_fuse` |  |  |  |  |


### RscTitles (screen layers)

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_fish_bar` |  |  |  |  |

<details><summary><strong>Nested / sub-classes (4)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_fish_fill` |  | `RscTitles/gls_fish_bar/controls` |
| `gls_fish_frame` |  | `RscTitles/gls_fish_bar/controls` |
| `gls_fish_hint` |  | `RscTitles/gls_fish_bar/controls` |
| `gls_fish_label` |  | `RscTitles/gls_fish_bar/controls` |

</details>


### Base classes this addon extends

Existing vanilla/ACE/SOG classes reopened to add content. Not new classnames.

| Config root | Class | Parent |
|---|---|---|
| CfgAmmo | `CfgAmmo` |  |
| CfgEditorCategories | `CfgEditorCategories` |  |
| CfgEditorSubcategories | `CfgEditorSubcategories` |  |
| CfgFactionClasses | `CfgFactionClasses` |  |
| CfgFunctions | `CfgFunctions` |  |
| CfgFunctions | `GLS` |  |
| CfgGesturesMale | `BlendAnims` |  |
| CfgGesturesMale | `CfgGesturesMale` |  |
| CfgGesturesMale | `States` |  |
| CfgMagazines | `CfgMagazines` |  |
| CfgMovesBasic | `Actions` |  |
| CfgMovesBasic | `CfgMovesBasic` |  |
| CfgMovesBasic | `ManActions` |  |
| CfgPatches | `CfgPatches` |  |
| CfgSounds | `CfgSounds` |  |
| CfgVehicles | `CAManBase` | Man |
| CfgVehicles | `CfgVehicles` |  |
| CfgVehicles | `Module_F` | Logic |
| CfgWeapons | `CfgWeapons` |  |
| CfgWeapons | `Throw` | GrenadeLauncher |
| RscTitles | `RscTitles` |  |


---

## gls_sustain

*GLS Sustain* - 219 classes.

### Registered in CfgPatches

These are the classes the engine advertises to Zeus and the editor.

<details><summary><code>units[]</code> - 54 entries</summary>

- `gls_sustain_grill`
- `item_gls_food_fishmeat`
- `item_gls_food_rice`
- `item_gls_food_corn`
- `item_gls_food_banana`
- `item_gls_food_mango`
- `item_gls_food_peaches`
- `item_gls_food_candybar`
- `item_gls_food_chips`
- `item_gls_food_cookies`
- `item_gls_meal_hotchow`
- `item_gls_meal_square`
- `gls_sustain_grill_box`
- `gls_sustain_campfire`
- `gls_sustain_burner`
- `gls_sustain_parkgrill`
- `gls_sustain_cooler`
- `gls_sustain_cooler_empty`
- `gls_sustain_listerbag`
- `gls_sustain_watercan`
- `item_gls_water_canteen1qt`
- `item_gls_water_canteen2qt`
- `item_gls_water_flask`
- `item_gls_water_bottle20`
- `item_gls_water_bottle1l`
- `item_gls_water_camelbak`
- `item_gls_forage_bamboo`
- `item_gls_forage_cassava`
- `item_gls_forage_rambutan`
- `item_gls_forage_waterspinach`
- `item_gls_forage_physicnut`
- `item_gls_forage_blackberries`
- `item_gls_forage_pokeberries`
- `item_gls_forage_chanterelle`
- `item_gls_forage_jackolantern`
- `item_gls_forage_acorns`
- `item_gls_forage_wildonion`
- `item_gls_forage_pricklypear`
- `item_gls_forage_pinenuts`
- `item_gls_forage_gourd`
- `item_gls_book_edibles`
- `gls_module_forage`
- `item_gls_bev_drglass`
- `item_gls_bev_powerthirst`
- `item_gls_bev_glassweiser`
- `item_gls_bev_bloodymary`
- `item_gls_bev_flask`
- `item_gls_bev_nordicnice`
- `item_gls_food_meat`
- `item_gls_hunt_pelt`
- `item_gls_hunt_hide`
- `item_gls_hunt_snakeskin`
- `item_gls_sustain_firesteel`
- `item_gls_sustain_burner_kit`

</details>

<details><summary><code>weapons[]</code> - 125 entries</summary>

- `gls_sustain_firesteel`
- `gls_sustain_burner_kit`
- `gls_food_fishmeat`
- `gls_food_meat`
- `gls_hunt_pelt`
- `gls_hunt_hide`
- `gls_hunt_snakeskin`
- `gls_food_rice`
- `gls_food_corn`
- `gls_food_banana`
- `gls_food_mango`
- `gls_food_peaches`
- `gls_food_candybar`
- `gls_food_chips`
- `gls_food_cookies`
- `gls_meal_hotchow`
- `gls_meal_square`
- `gls_forage_bamboo`
- `gls_forage_cassava`
- `gls_forage_rambutan`
- `gls_forage_waterspinach`
- `gls_forage_physicnut`
- `gls_forage_blackberries`
- `gls_forage_pokeberries`
- `gls_forage_chanterelle`
- `gls_forage_jackolantern`
- `gls_forage_acorns`
- `gls_forage_wildonion`
- `gls_forage_pricklypear`
- `gls_forage_pinenuts`
- `gls_forage_gourd`
- `gls_meal_hotchow_x`
- `gls_meal_square_x`
- `gls_book_edibles`
- `gls_bev_drglass`
- `gls_bev_powerthirst`
- `gls_bev_glassweiser`
- `gls_bev_bloodymary`
- `gls_bev_flask_8`
- `gls_bev_flask_7`
- `gls_bev_flask_6`
- `gls_bev_flask_5`
- `gls_bev_flask_4`
- `gls_bev_flask_3`
- `gls_bev_flask_2`
- `gls_bev_flask_1`
- `gls_bev_flask_0`
- `gls_bev_nordicnice_6`
- `gls_bev_nordicnice_5`
- `gls_bev_nordicnice_4`
- `gls_bev_nordicnice_3`
- `gls_bev_nordicnice_2`
- `gls_bev_nordicnice_1`
- `gls_water_canteen1qt_8`
- `gls_water_canteen1qt_7`
- `gls_water_canteen1qt_6`
- `gls_water_canteen1qt_5`
- `gls_water_canteen1qt_4`
- `gls_water_canteen1qt_3`
- `gls_water_canteen1qt_2`
- `gls_water_canteen1qt_1`
- `gls_water_canteen1qt_0`
- `gls_water_canteen2qt_15`
- `gls_water_canteen2qt_14`
- `gls_water_canteen2qt_13`
- `gls_water_canteen2qt_12`
- `gls_water_canteen2qt_11`
- `gls_water_canteen2qt_10`
- `gls_water_canteen2qt_9`
- `gls_water_canteen2qt_8`
- `gls_water_canteen2qt_7`
- `gls_water_canteen2qt_6`
- `gls_water_canteen2qt_5`
- `gls_water_canteen2qt_4`
- `gls_water_canteen2qt_3`
- `gls_water_canteen2qt_2`
- `gls_water_canteen2qt_1`
- `gls_water_canteen2qt_0`
- `gls_water_flask_6`
- `gls_water_flask_5`
- `gls_water_flask_4`
- `gls_water_flask_3`
- `gls_water_flask_2`
- `gls_water_flask_1`
- `gls_water_flask_0`
- `gls_water_bottle20_5`
- `gls_water_bottle20_4`
- `gls_water_bottle20_3`
- `gls_water_bottle20_2`
- `gls_water_bottle20_1`
- `gls_water_bottle20_0`
- `gls_water_bottle1l_8`
- `gls_water_bottle1l_7`
- `gls_water_bottle1l_6`
- `gls_water_bottle1l_5`
- `gls_water_bottle1l_4`
- `gls_water_bottle1l_3`
- `gls_water_bottle1l_2`
- `gls_water_bottle1l_1`
- `gls_water_bottle1l_0`
- `gls_water_camelbak_24`
- `gls_water_camelbak_23`
- `gls_water_camelbak_22`
- `gls_water_camelbak_21`
- `gls_water_camelbak_20`
- `gls_water_camelbak_19`
- `gls_water_camelbak_18`
- `gls_water_camelbak_17`
- `gls_water_camelbak_16`
- `gls_water_camelbak_15`
- `gls_water_camelbak_14`
- `gls_water_camelbak_13`
- `gls_water_camelbak_12`
- `gls_water_camelbak_11`
- `gls_water_camelbak_10`
- `gls_water_camelbak_9`
- `gls_water_camelbak_8`
- `gls_water_camelbak_7`
- `gls_water_camelbak_6`
- `gls_water_camelbak_5`
- `gls_water_camelbak_4`
- `gls_water_camelbak_3`
- `gls_water_camelbak_2`
- `gls_water_camelbak_1`
- `gls_water_camelbak_0`

</details>


### CfgVehicles (objects, items, modules, ACE actions)

**Top-level (56)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_module_forage` | Foraging Area | Module_F | 2 |  |
| `gls_sustain_burner` | Tabletop Propane Grill | gls_sustain_cooker | 2 |  |
| `gls_sustain_campfire` | Campfire (Spit and Grill) | gls_sustain_cooker | 2 |  |
| `gls_sustain_cooker` | Cooker | NonStrategic | 0 | gls_subcat_sustain |
| `gls_sustain_cooler` | Cooler (Provisions) | ReammoBox_F | 2 | gls_subcat_sustain |
| `gls_sustain_cooler_empty` | Cooler (Empty) | gls_sustain_cooler |  |  |
| `gls_sustain_grill` | Barrel Grill (55 gal) | gls_sustain_cooker | 2 |  |
| `gls_sustain_grill_box` | Charcoal Grill (Square, Lid) | gls_sustain_cooker | 2 |  |
| `gls_sustain_listerbag` | Lister Bag (36 gal) | gls_sustain_watersource | 2 |  |
| `gls_sustain_parkgrill` | Park Grill (Pedestal) | gls_sustain_cooker | 2 |  |
| `gls_sustain_watercan` | Water Can (5 gal) | gls_sustain_watersource | 2 |  |
| `gls_sustain_watersource` | Water Source | NonStrategic | 0 | gls_subcat_sustain |
| `item_gls_bev_bloodymary` | Bloody Mary | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_bev_drglass` | Dr. Glass PhD | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_bev_flask` | Flask (Hard Liquor) | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_bev_glassweiser` | Glassweiser | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_bev_nordicnice` | Nordic Nice Aquavit | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_bev_powerthirst` | POWER THIRST | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_book_edibles` | Wild Food: Eat This, Not That | Item_Base_F | 2 | gls_subcat_books |
| `item_gls_food_banana` | Banana | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_food_candybar` | Candy Bar | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_food_chips` | Potato Chips | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_food_cookies` | Cookies (Oatmeal) | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_food_corn` | Corn (Ear) | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_food_fishmeat` | Fish Meat (Raw) | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_food_mango` | Mango | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_food_meat` | Game Meat (Raw) | item_gls_food_fishmeat |  |  |
| `item_gls_food_peaches` | Peaches (Can) | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_food_rice` | Rice (1 lb Bag) | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_forage_acorns` | Acorns | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_forage_bamboo` | Bamboo Shoots | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_forage_blackberries` | Blackberries | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_forage_cassava` | Cassava Root | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_forage_chanterelle` | Chanterelles | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_forage_gourd` | Desert Gourd | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_forage_jackolantern` | Jack-o'-Lantern Mushrooms | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_forage_physicnut` | Physic Nuts | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_forage_pinenuts` | Pine Cone | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_forage_pokeberries` | Pokeberries | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_forage_pricklypear` | Prickly Pears | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_forage_rambutan` | Rambutan | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_forage_waterspinach` | Water Spinach | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_forage_wildonion` | Wild Onions | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_hunt_hide` | Hide (Rolled) | item_gls_food_fishmeat |  |  |
| `item_gls_hunt_pelt` | Pelt (Small) | item_gls_food_fishmeat |  |  |
| `item_gls_hunt_snakeskin` | Snakeskin | item_gls_food_fishmeat |  |  |
| `item_gls_meal_hotchow` | Hot Chow | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_meal_square` | Square Meal | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_sustain_burner_kit` | Tabletop Propane Grill (Packed) | item_gls_food_fishmeat |  |  |
| `item_gls_sustain_firesteel` | Flint and Steel | item_gls_food_fishmeat |  |  |
| `item_gls_water_bottle1l` | Water Bottle (1 L) [Full] | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_water_bottle20` | Water Bottle (20 oz) [Full] | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_water_camelbak` | Hydration Bladder (3 L) [Full] | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_water_canteen1qt` | Canteen (1 qt, Plastic) [Full] | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_water_canteen2qt` | Canteen (2 qt, Collapsible) [Full] | Item_Base_F | 2 | gls_subcat_sustain |
| `item_gls_water_flask` | Flask (Soviet, 0.75 L) [Full] | Item_Base_F | 2 | gls_subcat_sustain |

<details><summary><strong>Nested / sub-classes (28)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_sustain_bev` | Beverages | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_sustain_burner_setup` | Set Up Portable Grill | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_sustain_campfire_build` | Build a Campfire | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_sustain_clean` | Clean Fish | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_sustain_drink` | Drink | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_sustain_eat` | Eat | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_sustain_forage` | Forage | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_sustain_pour` | Pour Water | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_sustain_status` | Food Boost | `CfgVehicles/CAManBase/ACE_SelfActions/ACE_Equipment` |
| `gls_forage_poison` | Poisonous Plants | `CfgVehicles/gls_module_forage/Attributes` |
| `gls_forage_region` | Region | `CfgVehicles/gls_module_forage/Attributes` |
| `gls_forage_whole` | Whole Mission | `CfgVehicles/gls_module_forage/Attributes` |
| `gls_forage_yield` | Abundance | `CfgVehicles/gls_module_forage/Attributes` |
| `gls_sustain_grillLight` | Light the Burner | `CfgVehicles/gls_sustain_burner/ACE_Actions/ACE_MainActions` |
| `gls_sustain_grillOut` | Turn Off the Burner | `CfgVehicles/gls_sustain_burner/ACE_Actions/ACE_MainActions` |
| `gls_sustain_lidClose` | Close the Lid | `CfgVehicles/gls_sustain_burner/ACE_Actions/ACE_MainActions` |
| `gls_sustain_lidOpen` | Open the Lid | `CfgVehicles/gls_sustain_burner/ACE_Actions/ACE_MainActions` |
| `gls_sustain_pack` | Pack Up the Grill | `CfgVehicles/gls_sustain_burner/ACE_Actions/ACE_MainActions` |
| `gls_sustain_lid` | Lid Open at Start | `CfgVehicles/gls_sustain_burner/Attributes` |
| `gls_sustain_lit` | Burner On at Start | `CfgVehicles/gls_sustain_burner/Attributes` |
| `gls_sustain_scatter` | Scatter the Fire | `CfgVehicles/gls_sustain_campfire/ACE_Actions/ACE_MainActions` |
| `gls_sustain_grillLight` | Light the Fire | `CfgVehicles/gls_sustain_cooker/ACE_Actions/ACE_MainActions` |
| `gls_sustain_grillOut` | Put Out the Fire | `CfgVehicles/gls_sustain_cooker/ACE_Actions/ACE_MainActions` |
| `gls_sustain_lit` | Lit at Start | `CfgVehicles/gls_sustain_cooker/Attributes` |
| `gls_sustain_lidClose` | Close the Lid | `CfgVehicles/gls_sustain_grill_box/ACE_Actions/ACE_MainActions` |
| `gls_sustain_lidOpen` | Open the Lid | `CfgVehicles/gls_sustain_grill_box/ACE_Actions/ACE_MainActions` |
| `gls_sustain_lid` | Lid Open at Start | `CfgVehicles/gls_sustain_grill_box/Attributes` |
| `gls_book_read` | Read | `CfgVehicles/item_gls_book_edibles/ACE_Actions/ACE_MainActions` |

</details>


### CfgWeapons (weapons, items, headgear)

**Top-level (129)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_bev_base` | Beverage | CBA_MiscItem | 0 |  |
| `gls_bev_bloodymary` | Bloody Mary | gls_bev_base | 2 |  |
| `gls_bev_drglass` | Dr. Glass PhD | gls_bev_base | 2 |  |
| `gls_bev_flask_0` | Flask, Empty | gls_bev_base | 2 |  |
| `gls_bev_flask_1` | Flask (Hard Liquor) (1 of 8 swigs) | gls_bev_base | 2 |  |
| `gls_bev_flask_2` | Flask (Hard Liquor) (2 of 8 swigs) | gls_bev_base | 2 |  |
| `gls_bev_flask_3` | Flask (Hard Liquor) (3 of 8 swigs) | gls_bev_base | 2 |  |
| `gls_bev_flask_4` | Flask (Hard Liquor) (4 of 8 swigs) | gls_bev_base | 2 |  |
| `gls_bev_flask_5` | Flask (Hard Liquor) (5 of 8 swigs) | gls_bev_base | 2 |  |
| `gls_bev_flask_6` | Flask (Hard Liquor) (6 of 8 swigs) | gls_bev_base | 2 |  |
| `gls_bev_flask_7` | Flask (Hard Liquor) (7 of 8 swigs) | gls_bev_base | 2 |  |
| `gls_bev_flask_8` | Flask (Hard Liquor) | gls_bev_base | 2 |  |
| `gls_bev_glassweiser` | Glassweiser | gls_bev_base | 2 |  |
| `gls_bev_nordicnice_1` | Nordic Nice Aquavit (1 of 6 swigs) | gls_bev_base | 2 |  |
| `gls_bev_nordicnice_2` | Nordic Nice Aquavit (2 of 6 swigs) | gls_bev_base | 2 |  |
| `gls_bev_nordicnice_3` | Nordic Nice Aquavit (3 of 6 swigs) | gls_bev_base | 2 |  |
| `gls_bev_nordicnice_4` | Nordic Nice Aquavit (4 of 6 swigs) | gls_bev_base | 2 |  |
| `gls_bev_nordicnice_5` | Nordic Nice Aquavit (5 of 6 swigs) | gls_bev_base | 2 |  |
| `gls_bev_nordicnice_6` | Nordic Nice Aquavit | gls_bev_base | 2 |  |
| `gls_bev_powerthirst` | POWER THIRST | gls_bev_base | 2 |  |
| `gls_book_edibles` | Wild Food: Eat This, Not That | CBA_MiscItem | 2 |  |
| `gls_food_banana` | Banana | gls_food_base | 2 |  |
| `gls_food_base` | Food | CBA_MiscItem | 0 |  |
| `gls_food_candybar` | Candy Bar | gls_food_base | 2 |  |
| `gls_food_chips` | Potato Chips | gls_food_base | 2 |  |
| `gls_food_cookies` | Cookies (Oatmeal) | gls_food_base | 2 |  |
| `gls_food_corn` | Corn (Ear) | gls_food_base | 2 |  |
| `gls_food_fishmeat` | Fish Meat (Raw) | gls_food_base | 2 |  |
| `gls_food_mango` | Mango | gls_food_base | 2 |  |
| `gls_food_meat` | Game Meat (Raw) | gls_food_base | 2 |  |
| `gls_food_peaches` | Peaches (Can) | gls_food_base | 2 |  |
| `gls_food_rice` | Rice (1 lb Bag) | gls_food_base | 2 |  |
| `gls_forage_acorns` | Acorns | gls_food_base | 2 |  |
| `gls_forage_bamboo` | Bamboo Shoots | gls_food_base | 2 |  |
| `gls_forage_blackberries` | Blackberries | gls_food_base | 2 |  |
| `gls_forage_cassava` | Cassava Root | gls_food_base | 2 |  |
| `gls_forage_chanterelle` | Chanterelles | gls_food_base | 2 |  |
| `gls_forage_gourd` | Desert Gourd | gls_food_base | 2 |  |
| `gls_forage_jackolantern` | Jack-o'-Lantern Mushrooms | gls_food_base | 2 |  |
| `gls_forage_physicnut` | Physic Nuts | gls_food_base | 2 |  |
| `gls_forage_pinenuts` | Pine Cone | gls_food_base | 2 |  |
| `gls_forage_pokeberries` | Pokeberries | gls_food_base | 2 |  |
| `gls_forage_pricklypear` | Prickly Pears | gls_food_base | 2 |  |
| `gls_forage_rambutan` | Rambutan | gls_food_base | 2 |  |
| `gls_forage_waterspinach` | Water Spinach | gls_food_base | 2 |  |
| `gls_forage_wildonion` | Wild Onions | gls_food_base | 2 |  |
| `gls_hunt_base` | Skin | CBA_MiscItem | 0 |  |
| `gls_hunt_hide` | Hide (Rolled) | gls_hunt_base | 2 |  |
| `gls_hunt_pelt` | Pelt (Small) | gls_hunt_base | 2 |  |
| `gls_hunt_snakeskin` | Snakeskin | gls_hunt_base | 2 |  |
| `gls_meal_hotchow` | Hot Chow | gls_food_base | 2 |  |
| `gls_meal_hotchow_x` |  | gls_meal_hotchow |  |  |
| `gls_meal_square` | Square Meal | gls_food_base | 2 |  |
| `gls_meal_square_x` |  | gls_meal_square |  |  |
| `gls_sustain_burner_kit` | Tabletop Propane Grill (Packed) | CBA_MiscItem | 2 |  |
| `gls_sustain_firesteel` | Flint and Steel | CBA_MiscItem | 2 |  |
| `gls_water_base` | Water | CBA_MiscItem | 0 |  |
| `gls_water_bottle1l_0` | Water Bottle (1 L) [Empty] | gls_water_base | 2 |  |
| `gls_water_bottle1l_1` | Water Bottle (1 L) [1/8] | gls_water_base | 2 |  |
| `gls_water_bottle1l_2` | Water Bottle (1 L) [2/8] | gls_water_base | 2 |  |
| `gls_water_bottle1l_3` | Water Bottle (1 L) [3/8] | gls_water_base | 2 |  |
| `gls_water_bottle1l_4` | Water Bottle (1 L) [4/8] | gls_water_base | 2 |  |
| `gls_water_bottle1l_5` | Water Bottle (1 L) [5/8] | gls_water_base | 2 |  |
| `gls_water_bottle1l_6` | Water Bottle (1 L) [6/8] | gls_water_base | 2 |  |
| `gls_water_bottle1l_7` | Water Bottle (1 L) [7/8] | gls_water_base | 2 |  |
| `gls_water_bottle1l_8` | Water Bottle (1 L) [Full] | gls_water_base | 2 |  |
| `gls_water_bottle20_0` | Water Bottle (20 oz) [Empty] | gls_water_base | 2 |  |
| `gls_water_bottle20_1` | Water Bottle (20 oz) [1/5] | gls_water_base | 2 |  |
| `gls_water_bottle20_2` | Water Bottle (20 oz) [2/5] | gls_water_base | 2 |  |
| `gls_water_bottle20_3` | Water Bottle (20 oz) [3/5] | gls_water_base | 2 |  |
| `gls_water_bottle20_4` | Water Bottle (20 oz) [4/5] | gls_water_base | 2 |  |
| `gls_water_bottle20_5` | Water Bottle (20 oz) [Full] | gls_water_base | 2 |  |
| `gls_water_camelbak_0` | Hydration Bladder (3 L) [Empty] | gls_water_base | 2 |  |
| `gls_water_camelbak_1` | Hydration Bladder (3 L) [1/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_10` | Hydration Bladder (3 L) [10/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_11` | Hydration Bladder (3 L) [11/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_12` | Hydration Bladder (3 L) [12/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_13` | Hydration Bladder (3 L) [13/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_14` | Hydration Bladder (3 L) [14/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_15` | Hydration Bladder (3 L) [15/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_16` | Hydration Bladder (3 L) [16/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_17` | Hydration Bladder (3 L) [17/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_18` | Hydration Bladder (3 L) [18/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_19` | Hydration Bladder (3 L) [19/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_2` | Hydration Bladder (3 L) [2/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_20` | Hydration Bladder (3 L) [20/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_21` | Hydration Bladder (3 L) [21/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_22` | Hydration Bladder (3 L) [22/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_23` | Hydration Bladder (3 L) [23/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_24` | Hydration Bladder (3 L) [Full] | gls_water_base | 2 |  |
| `gls_water_camelbak_3` | Hydration Bladder (3 L) [3/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_4` | Hydration Bladder (3 L) [4/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_5` | Hydration Bladder (3 L) [5/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_6` | Hydration Bladder (3 L) [6/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_7` | Hydration Bladder (3 L) [7/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_8` | Hydration Bladder (3 L) [8/24] | gls_water_base | 2 |  |
| `gls_water_camelbak_9` | Hydration Bladder (3 L) [9/24] | gls_water_base | 2 |  |
| `gls_water_canteen1qt_0` | Canteen (1 qt, Plastic) [Empty] | gls_water_base | 2 |  |
| `gls_water_canteen1qt_1` | Canteen (1 qt, Plastic) [1/8] | gls_water_base | 2 |  |
| `gls_water_canteen1qt_2` | Canteen (1 qt, Plastic) [2/8] | gls_water_base | 2 |  |
| `gls_water_canteen1qt_3` | Canteen (1 qt, Plastic) [3/8] | gls_water_base | 2 |  |
| `gls_water_canteen1qt_4` | Canteen (1 qt, Plastic) [4/8] | gls_water_base | 2 |  |
| `gls_water_canteen1qt_5` | Canteen (1 qt, Plastic) [5/8] | gls_water_base | 2 |  |
| `gls_water_canteen1qt_6` | Canteen (1 qt, Plastic) [6/8] | gls_water_base | 2 |  |
| `gls_water_canteen1qt_7` | Canteen (1 qt, Plastic) [7/8] | gls_water_base | 2 |  |
| `gls_water_canteen1qt_8` | Canteen (1 qt, Plastic) [Full] | gls_water_base | 2 |  |
| `gls_water_canteen2qt_0` | Canteen (2 qt, Collapsible) [Empty] | gls_water_base | 2 |  |
| `gls_water_canteen2qt_1` | Canteen (2 qt, Collapsible) [1/15] | gls_water_base | 2 |  |
| `gls_water_canteen2qt_10` | Canteen (2 qt, Collapsible) [10/15] | gls_water_base | 2 |  |
| `gls_water_canteen2qt_11` | Canteen (2 qt, Collapsible) [11/15] | gls_water_base | 2 |  |
| `gls_water_canteen2qt_12` | Canteen (2 qt, Collapsible) [12/15] | gls_water_base | 2 |  |
| `gls_water_canteen2qt_13` | Canteen (2 qt, Collapsible) [13/15] | gls_water_base | 2 |  |
| `gls_water_canteen2qt_14` | Canteen (2 qt, Collapsible) [14/15] | gls_water_base | 2 |  |
| `gls_water_canteen2qt_15` | Canteen (2 qt, Collapsible) [Full] | gls_water_base | 2 |  |
| `gls_water_canteen2qt_2` | Canteen (2 qt, Collapsible) [2/15] | gls_water_base | 2 |  |
| `gls_water_canteen2qt_3` | Canteen (2 qt, Collapsible) [3/15] | gls_water_base | 2 |  |
| `gls_water_canteen2qt_4` | Canteen (2 qt, Collapsible) [4/15] | gls_water_base | 2 |  |
| `gls_water_canteen2qt_5` | Canteen (2 qt, Collapsible) [5/15] | gls_water_base | 2 |  |
| `gls_water_canteen2qt_6` | Canteen (2 qt, Collapsible) [6/15] | gls_water_base | 2 |  |
| `gls_water_canteen2qt_7` | Canteen (2 qt, Collapsible) [7/15] | gls_water_base | 2 |  |
| `gls_water_canteen2qt_8` | Canteen (2 qt, Collapsible) [8/15] | gls_water_base | 2 |  |
| `gls_water_canteen2qt_9` | Canteen (2 qt, Collapsible) [9/15] | gls_water_base | 2 |  |
| `gls_water_flask_0` | Flask (Soviet, 0.75 L) [Empty] | gls_water_base | 2 |  |
| `gls_water_flask_1` | Flask (Soviet, 0.75 L) [1/6] | gls_water_base | 2 |  |
| `gls_water_flask_2` | Flask (Soviet, 0.75 L) [2/6] | gls_water_base | 2 |  |
| `gls_water_flask_3` | Flask (Soviet, 0.75 L) [3/6] | gls_water_base | 2 |  |
| `gls_water_flask_4` | Flask (Soviet, 0.75 L) [4/6] | gls_water_base | 2 |  |
| `gls_water_flask_5` | Flask (Soviet, 0.75 L) [5/6] | gls_water_base | 2 |  |
| `gls_water_flask_6` | Flask (Soviet, 0.75 L) [Full] | gls_water_base | 2 |  |


### CfgEditorCategories

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_cat_assets` | Glass Assets |  |  |  |


### CfgEditorSubcategories

**Top-level (2)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_subcat_books` | Documents & Books |  |  |  |
| `gls_subcat_sustain` | Food and Cooking |  |  |  |


### CfgFactionClasses

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `GLS_ZeusModules` | Glass Modules |  |  |  |


### CfgPatches

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_sustain` |  |  |  |  |


### RscTitles (screen layers)

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_sustain_hud` |  |  |  |  |


### Base classes this addon extends

Existing vanilla/ACE/SOG classes reopened to add content. Not new classnames.

| Config root | Class | Parent |
|---|---|---|
| CfgEditorCategories | `CfgEditorCategories` |  |
| CfgEditorSubcategories | `CfgEditorSubcategories` |  |
| CfgFactionClasses | `CfgFactionClasses` |  |
| CfgFunctions | `CfgFunctions` |  |
| CfgFunctions | `GLS` |  |
| CfgPatches | `CfgPatches` |  |
| CfgVehicles | `CAManBase` | Man |
| CfgVehicles | `CfgVehicles` |  |
| CfgVehicles | `Module_F` | Logic |
| CfgWeapons | `CfgWeapons` |  |
| RscTitles | `RscTitles` |  |


---

## gls_fauna

*GLS Fauna* - 60 classes.

### Registered in CfgPatches

These are the classes the engine advertises to Zeus and the editor.

<details><summary><code>units[]</code> - 22 entries</summary>

- `weapon_gls_crossbow`
- `gls_xb_quiver_holder`
- `gls_module_wildlife`
- `gls_tiger_b`
- `gls_tiger_o`
- `gls_tiger_i`
- `gls_tiger_c`
- `gls_deer_whitetail`
- `gls_deer_whitetail_doe`
- `gls_deer_sambar`
- `gls_deer_sambar_doe`
- `gls_gazelle`
- `gls_boar`
- `gls_ibex`
- `gls_cougar_b`
- `gls_cougar_o`
- `gls_cougar_i`
- `gls_cougar_c`
- `gls_panther_b`
- `gls_panther_o`
- `gls_panther_i`
- `gls_panther_c`

</details>

<details><summary><code>weapons[]</code> - 1 entries</summary>

- `gls_crossbow`

</details>


### CfgMagazines (magazines, carried items)

**Top-level (2)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_xb_bolt` | Crossbow Bolt (Bamboo) | CA_Magazine | 2 |  |
| `gls_xb_bolt_poison` | Crossbow Bolt (Poisoned) | gls_xb_bolt |  |  |


### CfgVehicles (objects, items, modules, ACE actions)

**Top-level (28)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_boar` | Wild Boar | gls_game_base | 2 |  |
| `gls_cougar_b` |  | gls_cougar_base | 2 |  |
| `gls_cougar_base` | Cougar | gls_tiger_base |  |  |
| `gls_cougar_c` |  | gls_cougar_base | 2 |  |
| `gls_cougar_i` |  | gls_cougar_base | 2 |  |
| `gls_cougar_o` |  | gls_cougar_base | 2 |  |
| `gls_deer_sambar` | Sambar Deer (Stag) | gls_game_base | 2 |  |
| `gls_deer_sambar_doe` | Sambar Deer (Hind) | gls_game_base | 2 |  |
| `gls_deer_whitetail` | White-tailed Deer (Buck) | gls_game_base | 2 |  |
| `gls_deer_whitetail_doe` | White-tailed Deer (Doe) | gls_game_base | 2 |  |
| `gls_fauna_base` | Animal | CAManBase | 0 | gls_subcat_wildlife |
| `gls_game_base` | Wildlife | gls_fauna_base | 0 |  |
| `gls_gazelle` | Thomson's Gazelle | gls_game_base | 2 |  |
| `gls_ibex` | Alpine Ibex | gls_game_base | 2 |  |
| `gls_module_wildlife` | Wildlife - Animal Population | Module_F | 2 |  |
| `gls_panther_b` |  | gls_panther_base | 2 |  |
| `gls_panther_base` | Black Panther | gls_tiger_base |  |  |
| `gls_panther_c` |  | gls_panther_base | 2 |  |
| `gls_panther_i` |  | gls_panther_base | 2 |  |
| `gls_panther_o` |  | gls_panther_base | 2 |  |
| `gls_tiger_b` |  | gls_tiger_base | 2 |  |
| `gls_tiger_base` | Tiger | gls_fauna_base | 0 |  |
| `gls_tiger_c` |  | gls_tiger_base | 2 |  |
| `gls_tiger_i` |  | gls_tiger_base | 2 |  |
| `gls_tiger_o` |  | gls_tiger_base | 2 |  |
| `gls_xb_bolt_stuck` | Crossbow Bolt | NonStrategic | 1 |  |
| `gls_xb_quiver_holder` | Crossbow Supply (Bolts) | Box_FIA_Ammo_F | 2 | gls_subcat_logistics |
| `weapon_gls_crossbow` | Crossbow (Montagnard) | Weapon_Base_F | 2 | EdSubcat_AssaultRifles |

<details><summary><strong>Nested / sub-classes (12)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_wild_clear` | Keep Clear of Players (m) | `CfgVehicles/gls_module_wildlife/Attributes` |
| `gls_wild_herds` | Herds | `CfgVehicles/gls_module_wildlife/Attributes` |
| `gls_wild_predators` | Predators | `CfgVehicles/gls_module_wildlife/Attributes` |
| `gls_wild_region` | Region | `CfgVehicles/gls_module_wildlife/Attributes` |
| `gls_wild_size` | Herd Size | `CfgVehicles/gls_module_wildlife/Attributes` |
| `gls_wild_wild` | Wild Predators | `CfgVehicles/gls_module_wildlife/Attributes` |
| `gls_xb_recover_one` | Recover Bolt | `CfgVehicles/gls_xb_bolt_stuck/ACE_Actions/ACE_MainActions` |
| `gls_xb_bolt` |  | `CfgVehicles/gls_xb_quiver_holder/TransportMagazines` |
| `gls_xb_bolt_poison` |  | `CfgVehicles/gls_xb_quiver_holder/TransportMagazines` |
| `gls_crossbow` |  | `CfgVehicles/gls_xb_quiver_holder/TransportWeapons` |
| `gls_xb_bolt` |  | `CfgVehicles/weapon_gls_crossbow/TransportMagazines` |
| `gls_crossbow` |  | `CfgVehicles/weapon_gls_crossbow/TransportWeapons` |

</details>


### CfgWeapons (weapons, items, headgear)

**Top-level (2)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_crossbow` | Crossbow (Montagnard) | Rifle_Base_F | 2 |  |
| `gls_crossbow_slung` |  | gls_crossbow | 1 |  |


### CfgAmmo

**Top-level (2)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_xb_bolt_ammo` |  | BulletBase |  |  |
| `gls_xb_bolt_poison_ammo` |  | gls_xb_bolt_ammo |  |  |


### CfgEditorSubcategories

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_subcat_wildlife` | Wildlife |  |  |  |


### CfgFactionClasses

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `GLS_ZeusModules` | Glass Modules |  |  |  |


### CfgPatches

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_fauna` |  |  |  |  |


### CfgRecoils

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_xb_recoil` |  |  |  |  |


### CfgSoundSets

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_xb_shot_soundset` |  |  |  |  |


### CfgSoundShaders

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_xb_shot_shader` |  |  |  |  |


### CfgWorlds

<details><summary><strong>Nested / sub-classes (8)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_names_boar` |  | `CfgWorlds/GenericNames` |
| `gls_names_cougar` |  | `CfgWorlds/GenericNames` |
| `gls_names_gazelle` |  | `CfgWorlds/GenericNames` |
| `gls_names_ibex` |  | `CfgWorlds/GenericNames` |
| `gls_names_panther` |  | `CfgWorlds/GenericNames` |
| `gls_names_sambar` |  | `CfgWorlds/GenericNames` |
| `gls_names_tiger` |  | `CfgWorlds/GenericNames` |
| `gls_names_whitetail` |  | `CfgWorlds/GenericNames` |

</details>


### Base classes this addon extends

Existing vanilla/ACE/SOG classes reopened to add content. Not new classnames.

| Config root | Class | Parent |
|---|---|---|
| CfgAmmo | `CfgAmmo` |  |
| CfgEditorSubcategories | `CfgEditorSubcategories` |  |
| CfgFactionClasses | `CfgFactionClasses` |  |
| CfgFunctions | `CfgFunctions` |  |
| CfgFunctions | `GLS` |  |
| CfgMagazines | `CfgMagazines` |  |
| CfgMovesAnimal_Base_F | `CfgMovesAnimal_Base_F` |  |
| CfgMovesDog_F | `Actions` | Actions |
| CfgMovesDog_F | `CfgMovesDog_F` |  |
| CfgMovesDog_F | `States` |  |
| CfgPatches | `CfgPatches` |  |
| CfgRecoils | `CfgRecoils` |  |
| CfgSoundSets | `CfgSoundSets` |  |
| CfgSoundShaders | `CfgSoundShaders` |  |
| CfgVehicles | `Alsatian_Base_F` | Dog_Base_F |
| CfgVehicles | `Alsatian_Black_F` | Alsatian_Base_F |
| CfgVehicles | `Alsatian_Random_F` | Alsatian_Base_F |
| CfgVehicles | `Alsatian_Sand_F` | Alsatian_Base_F |
| CfgVehicles | `Alsatian_Sandblack_F` | Alsatian_Base_F |
| CfgVehicles | `CatShark_F` | Fish_Base_F |
| CfgVehicles | `CfgVehicles` |  |
| CfgVehicles | `Cock_random_F` | Fowl_Base_F |
| CfgVehicles | `Cock_white_F` | Cock_random_F |
| CfgVehicles | `Dog_Base_F` | Animal_Base_F |
| CfgVehicles | `Fin_Base_F` | Dog_Base_F |
| CfgVehicles | `Fin_blackwhite_F` | Fin_Base_F |
| CfgVehicles | `Fin_ocherwhite_F` | Fin_Base_F |
| CfgVehicles | `Fin_random_F` | Fin_Base_F |
| CfgVehicles | `Fin_sand_F` | Fin_Base_F |
| CfgVehicles | `Fin_tricolour_F` | Fin_Base_F |
| CfgVehicles | `Fish_Base_F` | Animal_Base_F |
| CfgVehicles | `Fowl_Base_F` | Animal_Base_F |
| CfgVehicles | `Goat_Base_F` | Animal_Base_F |
| CfgVehicles | `Goat_random_F` | Goat_Base_F |
| CfgVehicles | `Hen_random_F` | Fowl_Base_F |
| CfgVehicles | `Mackerel_F` | Fish_Base_F |
| CfgVehicles | `Module_F` | Logic |
| CfgVehicles | `Mullet_F` | Fish_Base_F |
| CfgVehicles | `Ornate_random_F` | Fish_Base_F |
| CfgVehicles | `Rabbit_F` | Animal_Base_F |
| CfgVehicles | `Salema_F` | Fish_Base_F |
| CfgVehicles | `Sheep_random_F` | Animal_Base_F |
| CfgVehicles | `Snake_random_F` | Animal_Base_F |
| CfgVehicles | `Snake_vipera_random_F` | Snake_random_F |
| CfgVehicles | `Tuna_F` | Fish_Base_F |
| CfgVehicles | `Turtle_F` | Animal_Base_F |
| CfgWeapons | `CfgWeapons` |  |
| CfgWeapons | `Rifle_Base_F` | Rifle |
| CfgWorlds | `CfgWorlds` |  |
| CfgWorlds | `GenericNames` |  |


---

## gls_fauna_ace

*GLS Fauna - ACE* - 2 classes.

### CfgVehicles (objects, items, modules, ACE actions)

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_fauna_base` |  | CAManBase |  |  |


### CfgPatches

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_fauna_ace` |  |  |  |  |


### Base classes this addon extends

Existing vanilla/ACE/SOG classes reopened to add content. Not new classnames.

| Config root | Class | Parent |
|---|---|---|
| CfgPatches | `CfgPatches` |  |
| CfgVehicles | `CAManBase` | Man |
| CfgVehicles | `CfgVehicles` |  |


---

## gls_tracker

*GLS Tracker* - 15 classes.

### Registered in CfgPatches

These are the classes the engine advertises to Zeus and the editor.

<details><summary><code>units[]</code> - 1 entries</summary>

- `gls_module_tracker`

</details>


### CfgVehicles (objects, items, modules, ACE actions)

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_module_tracker` | Tracker Area | Module_F | 2 |  |

<details><summary><strong>Nested / sub-classes (12)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_trk_alert0` | Starting Alert | `CfgVehicles/gls_module_tracker/Attributes` |
| `gls_trk_classes` | Unit Classes (if nothing synced) | `CfgVehicles/gls_module_tracker/Attributes` |
| `gls_trk_condition` | Spawn Condition | `CfgVehicles/gls_module_tracker/Attributes` |
| `gls_trk_delay` | Spawn Delay (s) | `CfgVehicles/gls_module_tracker/Attributes` |
| `gls_trk_despawn` | Despawn Distance (m) | `CfgVehicles/gls_module_tracker/Attributes` |
| `gls_trk_dogClass` | Dog Classes | `CfgVehicles/gls_module_tracker/Attributes` |
| `gls_trk_dogPct` | Tracker Dogs | `CfgVehicles/gls_module_tracker/Attributes` |
| `gls_trk_groupSet` | Group Numbers | `CfgVehicles/gls_module_tracker/Attributes` |
| `gls_trk_maxUnits` | Unit Cap | `CfgVehicles/gls_module_tracker/Attributes` |
| `gls_trk_side` | Hunters' Side | `CfgVehicles/gls_module_tracker/Attributes` |
| `gls_trk_spawnMax` | Spawn Distance: Farthest | `CfgVehicles/gls_module_tracker/Attributes` |
| `gls_trk_spawnMin` | Spawn Distance: Closest | `CfgVehicles/gls_module_tracker/Attributes` |

</details>


### CfgFactionClasses

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `GLS_ZeusModules` | Glass Modules |  |  |  |


### CfgPatches

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_tracker` |  |  |  |  |


### Base classes this addon extends

Existing vanilla/ACE/SOG classes reopened to add content. Not new classnames.

| Config root | Class | Parent |
|---|---|---|
| CfgFactionClasses | `CfgFactionClasses` |  |
| CfgFunctions | `CfgFunctions` |  |
| CfgFunctions | `GLS` |  |
| CfgPatches | `CfgPatches` |  |
| CfgVehicles | `CfgVehicles` |  |
| CfgVehicles | `Module_F` | Logic |


---

## gls_trade

*GLS Trade* - 53 classes.

### Registered in CfgPatches

These are the classes the engine advertises to Zeus and the editor.

<details><summary><code>units[]</code> - 4 entries</summary>

- `gls_module_trade`
- `gls_trade_stall`
- `gls_trade_cart`
- `gls_trade_vending`

</details>


### CfgVehicles (objects, items, modules, ACE actions)

**Top-level (5)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_module_trade` | Trade - Trader | Module_F | 2 |  |
| `gls_trade_base` |  | NonStrategic | 0 | gls_subcat_trade |
| `gls_trade_cart` | Trade: Handcart (Tobacco and Liquor) | gls_trade_base | 2 |  |
| `gls_trade_stall` | Trade: Market Stall (General Store) | gls_trade_base | 2 |  |
| `gls_trade_vending` | Trade: Vending Machine (Drinks and Smokes) | gls_trade_base | 2 |  |

<details><summary><strong>Nested / sub-classes (44)</strong> - ACE action entries, UI controls, inherited variants</summary>

| Classname | Display name | Defined under |
|---|---|---|
| `gls_trade_amount` | Stock Amount | `CfgVehicles/gls_module_trade/Attributes` |
| `gls_trade_cond` | Condition (custom) | `CfgVehicles/gls_module_trade/Attributes` |
| `gls_trade_glut` | Has Too Much Of | `CfgVehicles/gls_module_trade/Attributes` |
| `gls_trade_intel` | Sells Intel | `CfgVehicles/gls_module_trade/Attributes` |
| `gls_trade_mood` | Mood | `CfgVehicles/gls_module_trade/Attributes` |
| `gls_trade_name` | Trader Name | `CfgVehicles/gls_module_trade/Attributes` |
| `gls_trade_preset` | Trader Type | `CfgVehicles/gls_module_trade/Attributes` |
| `gls_trade_restock` | Restock | `CfgVehicles/gls_module_trade/Attributes` |
| `gls_trade_side` | Trades With | `CfgVehicles/gls_module_trade/Attributes` |
| `gls_trade_stockCustom` | Stock (custom) | `CfgVehicles/gls_module_trade/Attributes` |
| `gls_trade_want` | Wants | `CfgVehicles/gls_module_trade/Attributes` |
| `gls_trade_amount` | Stock Amount | `CfgVehicles/gls_trade_cart/Attributes` |
| `gls_trade_cond` | Condition (custom) | `CfgVehicles/gls_trade_cart/Attributes` |
| `gls_trade_glut` | Has Too Much Of | `CfgVehicles/gls_trade_cart/Attributes` |
| `gls_trade_intel` | Sells Intel | `CfgVehicles/gls_trade_cart/Attributes` |
| `gls_trade_mood` | Mood | `CfgVehicles/gls_trade_cart/Attributes` |
| `gls_trade_name` | Trader Name | `CfgVehicles/gls_trade_cart/Attributes` |
| `gls_trade_preset` | Trader Type | `CfgVehicles/gls_trade_cart/Attributes` |
| `gls_trade_restock` | Restock | `CfgVehicles/gls_trade_cart/Attributes` |
| `gls_trade_side` | Trades With | `CfgVehicles/gls_trade_cart/Attributes` |
| `gls_trade_stockCustom` | Stock (custom) | `CfgVehicles/gls_trade_cart/Attributes` |
| `gls_trade_want` | Wants | `CfgVehicles/gls_trade_cart/Attributes` |
| `gls_trade_amount` | Stock Amount | `CfgVehicles/gls_trade_stall/Attributes` |
| `gls_trade_cond` | Condition (custom) | `CfgVehicles/gls_trade_stall/Attributes` |
| `gls_trade_glut` | Has Too Much Of | `CfgVehicles/gls_trade_stall/Attributes` |
| `gls_trade_intel` | Sells Intel | `CfgVehicles/gls_trade_stall/Attributes` |
| `gls_trade_mood` | Mood | `CfgVehicles/gls_trade_stall/Attributes` |
| `gls_trade_name` | Trader Name | `CfgVehicles/gls_trade_stall/Attributes` |
| `gls_trade_preset` | Trader Type | `CfgVehicles/gls_trade_stall/Attributes` |
| `gls_trade_restock` | Restock | `CfgVehicles/gls_trade_stall/Attributes` |
| `gls_trade_side` | Trades With | `CfgVehicles/gls_trade_stall/Attributes` |
| `gls_trade_stockCustom` | Stock (custom) | `CfgVehicles/gls_trade_stall/Attributes` |
| `gls_trade_want` | Wants | `CfgVehicles/gls_trade_stall/Attributes` |
| `gls_trade_amount` | Stock Amount | `CfgVehicles/gls_trade_vending/Attributes` |
| `gls_trade_cond` | Condition (custom) | `CfgVehicles/gls_trade_vending/Attributes` |
| `gls_trade_glut` | Has Too Much Of | `CfgVehicles/gls_trade_vending/Attributes` |
| `gls_trade_intel` | Sells Intel | `CfgVehicles/gls_trade_vending/Attributes` |
| `gls_trade_mood` | Mood | `CfgVehicles/gls_trade_vending/Attributes` |
| `gls_trade_name` | Trader Name | `CfgVehicles/gls_trade_vending/Attributes` |
| `gls_trade_preset` | Trader Type | `CfgVehicles/gls_trade_vending/Attributes` |
| `gls_trade_restock` | Restock | `CfgVehicles/gls_trade_vending/Attributes` |
| `gls_trade_side` | Trades With | `CfgVehicles/gls_trade_vending/Attributes` |
| `gls_trade_stockCustom` | Stock (custom) | `CfgVehicles/gls_trade_vending/Attributes` |
| `gls_trade_want` | Wants | `CfgVehicles/gls_trade_vending/Attributes` |

</details>


### CfgEditorCategories

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_cat_assets` | Glass Assets |  |  |  |


### CfgEditorSubcategories

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_subcat_trade` | Trade |  |  |  |


### CfgFactionClasses

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `GLS_ZeusModules` | Glass Modules |  |  |  |


### CfgPatches

**Top-level (1)**

| Classname | Display name | Parent | Scope | Editor subcategory |
|---|---|---|---|---|
| `gls_trade` |  |  |  |  |


### Base classes this addon extends

Existing vanilla/ACE/SOG classes reopened to add content. Not new classnames.

| Config root | Class | Parent |
|---|---|---|
| CfgEditorCategories | `CfgEditorCategories` |  |
| CfgEditorSubcategories | `CfgEditorSubcategories` |  |
| CfgFactionClasses | `CfgFactionClasses` |  |
| CfgFunctions | `CfgFunctions` |  |
| CfgFunctions | `GLS` |  |
| CfgPatches | `CfgPatches` |  |
| CfgVehicles | `CfgVehicles` |  |
| CfgVehicles | `Module_F` | Logic |


---

---

## gls_headlamp

*GLS Headlamp* - 19 classes.

### Registered in CfgPatches

<details><summary><code>units[]</code> - 1 entry</summary>

- `gls_module_headlamp_color`

</details>

<details><summary><code>weapons[]</code> - 9 entries</summary>

- `gls_headlamp_nv`
- `gls_headlamp_red_nv`
- `gls_headlamp_white_nv`
- `gls_flashlight_mx991_nv`
- `gls_flashlight_mx991_red_nv`
- `gls_flashlight_mx991_white_nv`
- `gls_flashlight_soviet_nv`
- `gls_flashlight_soviet_red_nv`
- `gls_flashlight_soviet_white_nv`

</details>

### CfgGlasses (face slot)

| Classname | Display name | Parent | Scope |
|---|---|---|---|
| `gls_headlamp` | Headlamp, Glass Werks (Off) | None | 2 |
| `gls_headlamp_red` | Headlamp, Glass Werks (Red On) | None | 2 (hidden in the arsenal) |
| `gls_headlamp_white` | Headlamp, Glass Werks (White On) | None | 2 (hidden in the arsenal) |
| `gls_flashlight_mx991` | Flashlight, MX-991/U Angle Head (Off) | None | 2 |
| `gls_flashlight_mx991_red` | Flashlight, MX-991/U Angle Head (Red On) | None | 2 (hidden in the arsenal) |
| `gls_flashlight_mx991_white` | Flashlight, MX-991/U Angle Head (White On) | None | 2 (hidden in the arsenal) |
| `gls_flashlight_soviet` | Flashlight, Soviet Army (Off) | None | 2 |
| `gls_flashlight_soviet_red` | Flashlight, Soviet Army (Red On) | None | 2 (hidden in the arsenal) |
| `gls_flashlight_soviet_white` | Flashlight, Soviet Army (White On) | None | 2 (hidden in the arsenal) |

### CfgWeapons (NVG slot)

| Classname | Display name | Parent | Scope |
|---|---|---|---|
| `gls_headlamp_nv` | Headlamp, Glass Werks (Off, NVG Slot) | NVGoggles | 2 |
| `gls_headlamp_red_nv` | Headlamp, Glass Werks (Red On, NVG Slot) | NVGoggles | 2 (hidden in the arsenal) |
| `gls_headlamp_white_nv` | Headlamp, Glass Werks (White On, NVG Slot) | NVGoggles | 2 (hidden in the arsenal) |
| `gls_flashlight_mx991_nv` | Flashlight, MX-991/U Angle Head (Off, NVG Slot) | NVGoggles | 2 |
| `gls_flashlight_mx991_red_nv` | Flashlight, MX-991/U Angle Head (Red On, NVG Slot) | NVGoggles | 2 (hidden in the arsenal) |
| `gls_flashlight_mx991_white_nv` | Flashlight, MX-991/U Angle Head (White On, NVG Slot) | NVGoggles | 2 (hidden in the arsenal) |
| `gls_flashlight_soviet_nv` | Flashlight, Soviet Army (Off, NVG Slot) | NVGoggles | 2 |
| `gls_flashlight_soviet_red_nv` | Flashlight, Soviet Army (Red On, NVG Slot) | NVGoggles | 2 (hidden in the arsenal) |
| `gls_flashlight_soviet_white_nv` | Flashlight, Soviet Army (White On, NVG Slot) | NVGoggles | 2 (hidden in the arsenal) |

### CfgVehicles

| Classname | Display name | Parent | Scope |
|---|---|---|---|
| `gls_module_headlamp_color` | Lights - Issue to Squad | Module_F | 1 (Zeus 2) |
