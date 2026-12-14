# Croatia Expanded Upstream Merge Guide

This guide is for Millennium Dawn developers preparing to merge Croatia Expanded into the main Millennium Dawn mod in a future release. It records which files and gameplay changes to carry over and what to verify after the merge.

The comparison baseline is **Millennium Dawn 2.0.3**. Search for `CROATIA EXPANDED START` and `CROATIA EXPANDED END` to find the changes in shared scripts, other countries’ files, and legacy equipment graphics. The comments surround changed lines and nearby context.

The standalone submod includes full overrides where it changes an existing Millennium Dawn focus, decision, event, or scripted effect. Keep these overrides with the four-state map so the existing routes still cover the same territory. When integrating upstream, apply the marked changes to the target branch’s existing definitions and review the standalone `CRO_*` files that those definitions call.

## Country overrides

| Country | File | Gameplay change |
| --- | --- | --- |
| Italy and Sicily | `common/national_focus/05_italy.txt` | Demand Dalmatia checks ownership and cores for 127 and 1252 and grants Italy a core on 1252. Roma Ladrona and Greater Padania grant the Sicilian tag `SCL` a core on 1252 if Italy already has one. |
| Italy | `common/decisions/Italy.txt` | Romanize Balkan Regions requires full control of 1251 and 1252 and grants Italian cores on both. |
| Italy | `events/Italy.txt` | The threat and purchase options in `italy_md.52` send `italy_md.49` or `italy_md.50` to each non-Italian country controlling state 127 or 1252. |
| Serbia | `common/national_focus/05_serbia.txt` | Ratify Greater Serbia and Back To The Dream of Yugoslavia add claims on 1251 and 1252. The Phoenix Nation adds ownership of 1251 to its requirements. |
| Serbia | `common/decisions/Serbia.txt` | Territorial Defense of Croatia also requires 1251. Integration of Croatia requires ownership of all four Croatian states for visibility and grants cores on all four. |
| Bosnia | `common/national_focus/05_bosnia.txt` | Religious State adds a claim on 1252 alongside its existing claim on 127. |
| France | `common/decisions/France.txt` | Secure Central Europe adds claims on 1251 and 1252. Integrate the Napoleonic Empire requires, for each new state, either a French core or full control with more than 50% compliance. |
| France | `events/France.txt` | An Empire Reborn (`france_md.494`) grants cores on 1252 and 1251 alongside the corresponding upstream cores. |
| Slovenia | `history/countries/SLV - Slovenia.txt` | January 2000 influence changes from 80 to 53.517 domestic, 20 to 13.379 Austrian, 30 to 20.069 Italian, 10 to 6.690 German, 9 to 3 Croatian, and 5 to 3.345 Serbian. The new values total 100. |
| Greenland | `common/national_focus/05_greenland.txt` | Balkan Bounties and Operation: Scissors add both new states to their control checks. Southern Territorial Authority Commission includes both states in its compliance checks, bypass, transfers, and cores. |
| Ukraine | `common/scripted_effects/99_UKR_scripted_effects.txt` | `UKR_nazbols_revoult_croatia` gives the spawned Croatian rebels 1251 alongside 126. |
| Bulgaria | `common/decisions/05_bulgaria.txt` | Integration of Conquered State adds 1251 and 1252 to its target list. |
| Liechtenstein | `common/decisions/Liechtenstein.txt` | The Eastern Capital adds 1251 and 1252 to the Eastern Empire territory array. |
| Yugoslavia | `common/decisions/Yugoslavia.txt` | The generic Form Federation decision becomes unavailable to Croatia after The Parliamentary Crisis. The added condition permits other eligible countries to use it. |

### Croatian paths involving neighbors

Krško and Piran use the Croatian decisions, effects, and events named `CRO_krsko_*` and `CRO_piran_*`. The regional war and federation use `common/national_focus/05_croatia.txt`, `common/on_actions/CRO_regional_war_on_actions.txt`, `common/scripted_effects/CRO_focus_diplomacy_effects.txt`, and `events/CRO_focus_politics_events.txt`. Preserve these paths alongside the country overrides. The Slovenian history file only sets the starting influence values.

## Shared systems

| Area | Files | What to integrate |
| --- | --- | --- |
| Yugoslavia and Austria-Hungary | `common/decisions/categories/99_yugoslavia_decision_categories.txt`, `common/decisions/formable_nation_decisions.txt`, `common/scripted_effects/00_country_group_flags.txt`, `localisation/french/replace/zz_CRO_four_states_formable_l_french.yml` | Add both states to the Yugoslav map targets and to Austria-Hungary’s territorial highlights, purchase list, integration checks, transfers, cores, and French tooltip as applicable. |
| Regional checks and Czechia | `common/scripted_triggers/MD_regional_triggers.txt`, `common/scripted_triggers/MD_regional_owned_triggers.txt`, `common/achievements/MD_achievements.txt` | Extend Yugoslav and Austro-Hungarian state and ownership checks to both new states. CzechosloGRANDia also requires control of both. |
| Algeria | `common/bookmarks/blitzkrieg.txt` | Croatia takes Algeria’s featured slot in the 2000 bookmark. Algeria stays selectable in the minor-country list. |
| EU and NATO | `common/national_focus/02_EU_POTEF_shared.txt`, `common/decisions/categories/EU_voting_categories.txt`, `common/scripted_triggers/00_NATO_scripted_triggers.txt` | The shared EU investment focus prioritizes all four Croatian states. Croatia’s EU application category is hidden on the sovereign AI path or while Croatia is refusing Hague cooperation. The shared NATO eligibility trigger also blocks the sovereign Croatian AI path. |
| Croatian start and presentation | `events/Utilities.txt`, `common/difficulty_settings/00_difficulty.txt`, `common/names/00_names.txt`, `common/scripted_localisation/00_MD_politicsview_scripted_localisation.txt`, `interface/countrystateview.gui` | Integrate the welcome event hook, country strength settings, Croatian name lists, date-gated party display, and four new city terrain icons. |
| Equipment and legacy artwork | `common/script_enums.txt`, `common/scripted_effects/!_cwtools_dummy_effects.txt`, `interface/zz_CRO_legacy_equipment_icons.gfx`, `gfx/interface/equipmentdesigner/graphic_db/zz_CRO_legacy_equipment_icons.txt` | Include the acquired corvette IDs and Croatian starting equipment changes. Review the marked icon definitions for Serbia, Romania, Soviet-tag equipment, Ukraine, Switzerland, the United States, and Germany. These shared definitions can also affect the equipment’s original users. |

## Four-state map

| ID | Name | State history file |
| --- | --- | --- |
| 126 | Central Croatia | `history/states/126-Slavonia.txt` |
| 127 | Dalmacija i Lika | `history/states/127-Dalmatia.txt` |
| 1251 | Slavonija | `history/states/1251-Slavonija.txt` |
| 1252 | Istra i Kvarner | `history/states/1252-Istra i Kvarner.txt` |

Slavonija (1251) contains five provinces split from upstream state 126. Istra i Kvarner (1252) contains three provinces split from upstream state 127. The marked territorial checks follow that split.

Merge the four state history files, the state and city entries under `localisation/*/replace/`, and the corresponding data rows. In `map/buildings.txt`, compare rows for states 126, 127, 1251, and 1252. In `map/unitstacks.txt`, compare the row for province 11577. Check that the target branch can use state IDs 1251 and 1252 before merging the dependent scripts and map rows.

## Filename order and verification

`zz_` and `zzz_` sort these files after earlier definitions in the same directory. Keep their order during integration, especially in the portrait lists, sprite files, equipment graphics database, and localisation replacements. If an override is folded into an existing file, verify that each duplicate key still resolves to the intended definition.

On the integrated build, start the 2000 bookmark and verify the four states, city terrain artwork, and featured-country list. Check the Slovenian influence values and both diplomatic decision chains. Exercise the Croatia-related claims and cores, regional war and federation, and the equipment records with the relevant DLC configurations.
