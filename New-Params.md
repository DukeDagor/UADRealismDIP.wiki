# Overview

A file populated with all of the param defaults is packed with releases post `TaF v3.20.1`, the following is a more in-depth explanation of the features controlled by these params.

# Mod Files

### Hot Reload

TAF supports hot-reloading for quick iteration. set `taf_hot_reload` to 1 in params and press F9 to hot-reload certain files.

Partial support (no new items, not all values updated):
- technologies.csv
- components.csv
- parts.csv
- randParts.csv
- randPartsRefit.csv

Full support:
- accuraciesEx.csv
- mounts.csv

TAF also supports dumping applicable RandParts. With hot reloading on, go to the constructor and press F10. This will dump all RandParts that fit the current hull into the console. If multiple sets of RandParts can be chosen, based on tech vars, then each set will be dumped.

### Caliber Length Modifier Logic

This replaces the existing `caliber_length_modifier_X` multiplier with direct-designation. This means you can use the actual desired caliber values rather than manipulating an arbitrary multiplier.
- `taf_guns_direct_assign_caliber_length_modifier`: Set to 1 to enable the new behavior.

# Predefined & Shared Designs

### Predefined Designs

Additional controls for predef parsing.
- `taf_predef_ignore_missing`: Ignore missing values. Only use for merging predef files. Will be replaced by a more sophisticated system in the future.
- `taf_predef_debug_enable`: Enable debugging to get ship class counts by year. More useful than erroring out as soon as a missing design/year is caught.
- `taf_predef_debug_print_all`: Print all predefined design file contents. If set to 0, will only print when design count falls outside min/max range.
- `taf_predef_debug_min_ship_count`: If design count is below this number, print to console.
- `taf_predef_debug_max_ship_count`: If design count is above this number, print to console. 
- `taf_predef_debug_format`: 0 is for a plain text list with indentation. 1 is for a csv table that can be opened in any spreadsheet editor.

### Better shared design support

Instead of matching purely based on year, shared designs now have year windows where they are selectable by the AI. All ships meeting that window are added, even if they were built with technology unavailable to the AI at that time, so long as that technology does not affect the ship. For example, a ship without torpedoes can be selected even if the AI lacks certain torpedo techs the design was created with. Within this set of possible ships, they are ranked based on tech commonality with the AI's current tech base, so newer ships are more likely to be selected. Various parameters can be added to params to control the behavior of this feature:
- `taf_shareddesign_maxYearsIntoFuture`: the maximum number of years ahead of the current year where a design will be considered. Default 10.
- `taf_shareddesign_yearsInPastForSplit`: ships beyond this number of years in the past will be placed in a lower priority bucket to be used only if there are no newer ships, or some of these ships are very close to the oldest new ship. Default 5.
- `taf_shareddesign_yearClosenessAroundSplit`: if an older ship's creation date is closer than this to the oldest new ship, it is included as well. Default 3.
- `taf_shareddesign_bestTechValue`: if at least one ship has greater than this tech commonality, that set of ships will be randomly selected from as the shared design. Default 0.9
- `taf_shareddesign_okTechValue`: if there are no `best` ships, any ships with greater tech commonality than this will be the next selection group. Default 0.75.
- `taf_shareddesign_minTechValue`: if no better ships are available, any ships with greater tech commonality than this will be the final selection group. If no ships make even this level of commonality, no shared design is returned. Default 0.5.
Lastly, when 1890 is the selected year in the shared design constructor, only actual starting techs will be enabled for the ship, rather than any tech with 1890 as its year. This prevents 1890 shared designs being actually unavailable to the AI on campaign start.

### Forced Tech for Predefined Ships (DEPRECATED)

This feature was bugged. It caused predefined designs to never be selected if a nation fell too far behind in one or more techs. The current behavior is to select a ship from the current year regardless of AI tech level. This may be changed in the future to better reflect the AI's tech level.
- `taf_no_force_tech_with_predefs`: No longer functional. Remove from your params.

### Disallow predefined designs

If you make changes to ships/parts/techs/new nations then you will either need a new predefined designs file (see Predefined Designs page) or disable the option to use predefined designs in the campaign ("Hybrid"/"Pregenerated").
- `taf_force_no_predef_designs`: Forces "Bespoke" mode for campaign creation.

# UI Changes

### Version Text

If `taf_versiontext` is set, the version text in the lower right corner of the screen will be replaced.
- 0 is the default and means no change.
- 1 means append the supplied text (in the str column) to the existing version string.
- 2 means replace the text part of the version with the text in the str column but keep the base version number.
- 3 means entirely replace.

### Camera Controls

More fixes to camera controls to come.
- `taf_camera_disable_edge_scroll`: Disable edge scroll in battle and in the dockyard. I honestly don't know why devs keep including edge scroll in games...

### Map UI Controls

- `taf_hide_map_vignettes`: Disable the right and left black bars on the map screen. Helps with the few ports that land on the very edge of the map.
- `taf_hide_submarine_managment_buttons`: If your mod disables submarines (like the Dreadnought Improvement Project) this will remove the Submarine button from the top bar of the campaign screen and from the Move Ships pop-up.

### Politics Window Controls

Special controls for the addition of *many* additional nations.
- `taf_politics_window_relation_matrix_spacing`: Controls how far each flag is from each other in the relationship matrix.
- `taf_politics_window_relation_matrix_rotate_flags`: Rotate flags to hang down in the relationship matrix. Roughly doubles the density of the matrix. 

### Confirmation Popups

`taf_add_confirmation_popups`: Adds "are you sure?" popups to the following buttons (with more to come):
- Enter/Exit Constructor
- Save/Clear/Delete/Clone ship
- Reset settings

### Preview Controls

Previews are computationally expensive. More optimizations to come.
- `taf_ship_previews_disable`: Disable ship previews entirely. Speeds up some aspects of the game. Especially useful when generating a predefined designs pack.
- `taf_part_previews_enable_caching`: Gives a slight boost to performance in the constructor and in battle by caching the generated image.

### Dockyard UI

Controls for removing some UI elements/functions. I have plans to include these in the settings menu.
- `taf_dockyard_remove_per_design_copy_delete_buttons`: Remove the small copy/delete buttons from the design selector menu in the top left.
- `taf_dockyard_remove_hotkey_buttons`: Remove the key-bound buttons from the design selector and from the part selector.

# Constructor

### New Logic

Mirrored rotation, mirrored part pickup (RMB), force part centering (Ctrl), tower rotation, disabled auto-rotate, auto-rotate key bind (F), rotation increments (G), and many more features.
- `taf_dockyard_new_logic`: 1 to enable.

### Guns/Torpedo Tubes Ignore-For-Fire-Sector Controls

These control when one weapon can ignore another weapon for fire sector calculations.
- `taf_large_gun_ignore_small_gun_ratio`: If a large enough gun is placed next to a small enough gun, the large gun will be able to fire over the small gun (ignore it). E.X. With 0.25 ratio, 12" gun will ignore 4" guns and smaller.
- `taf_large_gun_ignore_torpedo_tubes`: A gun of this size or larger will ignore all torpedo tubes.
- `taf_torpedo_tubes_ignore_large_gun`: A gun of this size or larger be ignored by all torpedo tubes.

### Mount Controls

For more mount controls, see the [mounts.csv](https://github.com/DukeDagor/UADRealismDIP/wiki/mounts.csv) wiki page.
- `taf_mounts_sticky_disable`: Disable barbette and tower mounts from towers and barbettes. Originally intended to "stick" the superstructure together, but usually just results in frustration. Another system will replace this control at some point.

### Ship Generation Tweaks

Set `taf_shipgen_tweaks` to 1 to enable changes to the ship generator. Includes changes to armor controlled by `genarmordata.csv`, limits on caliber counts, improved weight reduction logic, and more.

Set `taf_genarmor_use_defaults` to 1 to use the default genarmordata.csv file found in the TAFData folder.

TAF can limit the number of calibers the autodesigner will use for a given battery (main/secondary/tertiary). Note that due to how various parts have different length multipliers, while the caliber may be kept the same, the caliber length may vary between guns. Also note that the game treats casemated guns and turreted guns differently, so a ship may have for example 6.2in secondary turrets but 6.6in casemates. These are the default caliber limits for each battery (main/secondary/tertiary) to use if no limit is specified in the shiptype params or hull params.
- `taf_shipgen_limit_calibercounts_main`
- `taf_shipgen_limit_calibercounts_sec`
- `taf_shipgen_limit_calibercounts_ter`

# Campaign

### Map overriding

TaF required additional internal logic to override map features.
- `taf_override_map`: Enable overrides for `ports.csv`, `provinces.csv`, `areas.csv`, and `canals.csv`.

### Improved Alliance Mechanics

When a nation A goes to war against a nation B, all A's allies declare war on B and B's allies immediately, and all B's allies declare war on A and A's allies immediately. If any nation is an ally of both A and B, it breaks its alliance with both and gets neutral relations with both.
- `taf_alliance_changes`: Set to 1 to enable.

### Naval Invasion Controls

Changes to many of these functions are planed.
- `taf_naval_invasion_tweaks`: Enable tweaks to minimum tonnage and new UI.
- `taf_naval_invasion_minimum_area_tonnage`: Minimum tonnage required in an area for the player. Does not affect the AI.

### Retirement Event

Replaces the old behavior of ending the game once you pass 1940.
- `taf_campaign_end_retirement_promt_every_x_months`: Ask the player if they want to retire every x number of turns/months. Recommended that it be a divisor or divisable by 12 (ex: 6, 12, 24, 60. Not: 5, 21, 43).
- `taf_campaign_end_retirement_date`: The first year to ask the player if they want to retire. Separate from the `campaign_max_year` param.

### Bailout Event

TaF recreates the player Bailout Event. 
- `taf_bailout_event_number`: Set the event number to reference from `events.csv`. The default should work without changes to the file.

### Improved Peace Checks

Stock has some minor bugs in its peace treaty offering checks which are fixed with this. There are ongoing bugs with this feature set, fixes are in the works.
- `taf_peace_check`: Set to 1 to enable.
- `taf_war_max_months_for_low_vp_war`: Check for wars that last longer than this and...
- `taf_war_low_vp_threshold`: The sum of both nation's VP is less than or equal to this amount.
- `taf_war_min_months_for_econ_collapse_peace`: The number of months after which economic collapse is checked.

### Tunable conquest events

The hardcoded values in conquest events are tunable now. These will likely change in the near future.
- `taf_conquest_event_chance_mult_starting_duration`: Controls the displayed chance and is the value used at the start of the duration.
- `taf_conquest_event_chance_mult_full_duration`: Controls the displayed chance and is the value used at the end of the duration.
- `taf_conquest_event_add_chance`: Added to the chance for non-land rebellions.
- `taf_conquest_event_kill_factor`: The extent to which soldier kill ratio influences conquest chance.

### Crew Pool Changes

Increase crew pool with non-home population.
- `taf_crew_pool_colony_pop_ratio`: This portion of non-home population will be added to home population when calculation base crew pool and per-turn crew pool income for a nation.

### Fleet Tension

Changes to this feature are planned.
- `taf_disable_fleet_tension`: Disables the tension created from fleets sailing nearby other nation's provinces. The player had little control over the resulting relations changes, and the AI would quickly spiral into endless wars.

### Medium/Minor Nation Land Invasions

Disables the feature introduced in 1.7.0.0 that allows medium and minor nations to invaide other nations when at war. 
- `taf_disable_minor_and_medium_nation_land_invasions`: Disables all minor and medium nation invasion logic.

### Improved Scrap Logic

The AI fleet scrapping behavior is optionally completely replaced. Now the AI will scrap ships based on their scrap score, which is `mothball score + age - (coefficient * build time)`. The target tonnage is `min tonnage + (coefficient * (shipbuilding cap ^ exponent))`. Minimum base tonnage is the base-game param `min_fleet_tonnage_for_scrap`.
- `taf_scrap_enable`: 1 = Enabled. 
- `taf_scrap_spread`: Spread scrapping out. If you want to run this on all nations each turn (like stock), set to 0.
- `taf_scrap_hysteresis`: In order to not scrap every turn, the AI will only scrap when its fleet tonnage is greater than the scrap target _plus_ this. Once scrapping, it will scrap down to the scrap target, however.
- `taf_scrap_buildTimeCoeff`: More expensive/longer to build ships are deprioritized.
- `taf_scrap_mothballScoreAddYears`: The score to add when a ship is mothballed.
- `taf_scrap_capacityCoeff`: The coefficient to (shipbuilding ^ exponent).
- `taf_scrap_capacityExponent`: An exponent to shipbuilding capacity. This is multiplied by the coefficient to get the scrap target tonnage.

### Mine Controls

Mine attacks on task forces have been reimplemented so they can be tuned. The following params are supported:
- `taf_mines_max_tf_per_player`: Max number of task forces that can be attacked by mines each turn (the same TF can be attacked any number of times by different fields and it counts only once).
- `taf_mines_max_tf_attacks_per_player`: Max number of times mines can attack task forces in a turn (each attack against a TF is a separate instance).
- `taf_mines_max_ships_per_player`: Max number of ships that can be attacked in a turn across all of the task forces of the player and all minefields.
- `taf_mines_max_ships_per_tf`: Max number of ships that can be attacked in a single task force (across any number of minefield attacks).
- `taf_mines_fleetfactor_mult_war`: Multiplier to fleet_factor when at war with the field owner.
- `taf_mines_fleetfactor_mult_peace`: Multiplier to fleet_factor when not at war with the field owner.
- `taf_mines_tonnagefactor_war`: Multiplier to task force battletonnage when at war (this is used as a cap to minefield damage).
- `taf_mines_tonnagefactor_peace`: Multiplier to task force battletonnage when at war (this is used as a cap to minefield damage).
- `taf_mines_max_randomdamagefactor`: This is the from value when remapping damage to number of ships hit. The damage is a random value between fleet_factor to tonnagefactor times field radius divided by detection value.
- `taf_mines_default_max_ships_per_tf`: When the random damage value is taf_mines_max_randomdamagefactor it gets remapped to this number of ships. A higher value will map to a higher number of ships; there is no clamping.
- `taf_mines_antimine_min`: The min value to use for the antimine tech.
- `taf_mines_antimine_max`: The max value to use for the antimine tech.
- `taf_mines_ship_damage_percent_min`: The minimum percent damage to apply to the ship when it hits a mine.
- `taf_mines_ship_damage_percent_max`: The maximum percent damage to apply to the ship when it hits a mine. This is before being multiplied by the dmg_factor_ships and by antimine and by the minefield damage mult. Values above 100 are clamped to 100 which means that the default range of 1 to 200 means half the time the ship is sunk and half the time it takes random damage between 1 and 100 percent.
- `taf_mines_crew_damage_percent_min`: The minimum percent damage to the crew of the ship.
- `taf_mines_crew_damage_percent_max`: The maximum percent damage to the crew of the ship. This is before being multiplied by the dmg_factor_crew and by antimine and by the minefield damage mult.

# Battle

### Torpedo Controls

More changes to torpedoes to come. Note that for these params, the value is converted to a percent like this: 0.1 = 10%.
- `taf_torpedo_duration_variation`: Percent variation to add to the torpedo's lifetime. Only adds, does not reduce. 
- `taf_torpedo_speed_variation`: Percent variation to add to the torpedo's speed. Only adds, does not reduce.
- `taf_torpedo_max_launch_range_percent`: The maximum range that torpedoes will be launched from. Helps prevent premature launches that explode before reaching their target.

### Time Acceleration

Many computers can handle additional time acceleration in battle. Especially useful in pre-deadnought era.
- `taf_disable_battle_simulation_speed_restrictions`: Disables the simulation speed restrictions in battle. Speed is still reduced when approaching close to an enemy ship, but can be increased again afterwords.

### Deck Hits

Thanks to Crux10086, TAF now restores deck hits. Previously, deck hits had a fixed hit chance, roughly equal to belt hit chance. Deck hit chance now varies with distance and gun mark. See the [Desmos Deck Hit Ratio Calculator](https://www.desmos.com/calculator/f5moibhemz) for the specifics.
- `taf_shell_deck_hit_percent_min`: The minimum deck area percent. 0 means no deck area, 1 means the normal (base game) deck area.
- `taf_shell_deck_hit_percent_max`: The maximum deck area percent. 0 means no deck area, 1 means the normal (base game) deck area.
