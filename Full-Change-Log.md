# Overview

This is a list of changes made to TaF by version. Split between Nathan's log and my log.

# Deprecated Features

### TweaksAndFixes.cfg

The .cfg file was deprecated in favor of using params.csv

# TaF-DIP (Duke Dagor)
* 3.20.3
  - Fix taf_peace_check related logic:
    - Treaties will now properly trigger for 0vp wars and for negative GDP growth after 24 turns.
    - See wiki for notes on existing params
  - Added Cylinder visualizer to the IGTE. (wiki article update tbd)
  - Fix truncation of new deck hit params.
  - Add cap to floatability (taf_ship_stat_floatability_cap) and endurance (taf_ship_stat_endurance_cap)
  - Fix BSG timekeeping, log file write errors, and batchShipGeneratorConfig.csv parsing errors.
  - Add param taf_ai_disable_tech_priorities to disable AI research priorities.
  - Fix retirement event "you've served for X years" not matching the campaign start date.
  - Fix indexing error in taf_alliance_changes, and added logging to display alliance actions upon war declaration.
  - Add new parts.csv and shipTypes.csv param shipgen_clamp(beam_min/max:#; draught_min/max:#; speed_min/max:#) to aid in AI ship generation. This replaces the old ai_beamdraughtlimits param.
  - Make various additions to the shipgen improvements to aid in reducing tonnage.
  - Fix camera freezing in campaign after using Hide Popups.
  - Fix events misfiring when using Hide Popups.
  - Fix error when upgrading mark while holding a part.
  - Add param taf_shared_designer_max_year to allow for the shared designer to go beyond 1960.
  - Add param taf_mounts_disable_hullscale to disable mount scaling based on hull size.
* 3.20.2
  - `accuraciesEx.csv` no longer supports modifying the gun mark accuracy modifiers.
  - The gun mark accuracy modifiers in `accuracies.csv` have all been disabled. The internal logic started misbehaving after fixes were made to `accuraciesEx.csv`.
  - Torpedo randomization is now only positive (Issue #4) .
  - The Set Crew button for crew count and mothballing now works when multiple ships are selected.
  - Add confirmation popup to the Reset button in the settings menu.
  - Add batch repetition to Batch Ship Generator. The generator will now continue producing designs until all requested designs are made.
  - Loading screen text is now centered rather than justified.
  - The battle and constructor camera can now zoom in further and view from higher angles.
  - Create the [In-Game Testing Environment](https://github.com/DukeDagor/UADRealismDIP/wiki/In%E2%80%90Game-Testing-Environment)
  - Replace surrendering with scuttling for warships that fall below 50% crew level. This is accompanied by an animation and the sinking of the ship.
  - Add new params to `shipTypes.csv` to control engine weight/cost.
  - Minor fixes to confirmation popups.
  - Fix bug-reporter not being hidden in some cases.
  - Fix buggy behavior for Delete Ship button.
  - Fix AI ships locking onto an unreachable ship with their torpedoes.
  - Add direct fix to the Moving Ships freeze (thank you Crux10086).
  - Fix broken deck hits (thank you Crux10086).
  - Fix gun barrel visual bug (thank you Crux10086).
  - The `accuraciesEx.csv` file now works for all languages and supports localized text for name replacements.
  - Fix buggy logic for the Fleet window buttons.
  - Fix camera Q/E rotation keys being too sensitive.
  - Fix missing localization text for "(ship) has surrendered due to high casualties!"
  - Fix layout issues in the Politics window.
  - Other misc fixes.
  - New [Deck Hit Params](https://github.com/DukeDagor/UADRealismDIP/wiki/New-Params#deck-hits)
  - New [Caliber Length Behavior Param](https://github.com/DukeDagor/UADRealismDIP/wiki/New-Params#caliber-length-modifier-logic)
* 3.20.1
  - Hide range text in battle when hovering over it with your mouse
  - Change Shared Designer year selector to text field
  - Disable undo button in all designers (Too much buggy behavior, not worth fixing for now)
  - Add Hide Popups button (in bottom corner when popup covers the screen)
  - Implement custom govt. bailout event. For some people, the base-game bailout event does not trigger. A new bailout event has been implemented in it's place. See new params for controls.
  - Flags can now be any size, not just 256x128
  - Map overrides now support canals.csv and areas.csv
  - Fixes to mount parsing & consistency
  - Fix fleet window top-ship selection bug
  - Fix ship selection logic in dockyard
  - Add torpedo variation & fix buggy torpedo lifetime
  - Fix event GDP modifiers
  - Fix minor nations not appearing as naval invasion targets
  - Fix missing "Sold to: Nation" text in fleet tab
  - Fix "No Mounts" for towers/funnels bug
  - Fix refit names
  - Fix game ending as soon as cash drops below zero
  - Fix Set Crew not being available in some cases
  - Custom Battle ship type buttons no longer disappear when changing resolution
  - Fix map overrides not being applied in some cases
  - Other minor fixes
* 3.20.0
  - Update armor quality preview gets the actual armor quality and correctly updates in the settings.
  - Fix predefined designs not being used and fix ships not being built
  - Fix various null reference exceptions
  - Fix flags failing to load in some cases
  - Fix UI bug in custom battle constructor
  - Fix `Error: Mount 1` when viewing a ship with free-placed barbettes
  - Fix another cause of minor nation game freezes
  - Fix Fleet tab ship names not accepting utf characters
  - Fix dockyard left panel scroll bar displaying above component selection buttons.
  - Fix ships being uneditable in the Shared Designer after saving them (still requires you to select another ship and return to the one you just saved)
  - Fix sub-sub-children and greater not being destroyed when the root part is destroyed in the dockyard
  - Full implementation of mount overrides
    - Create, remove, and modify mount points
    - Override fire angles and set collision checks
    - Disable sticky mounts
    - Hot reload for quick in-editor changes
    - Debug mounts and parts with J+M. Select a part and hover over a mount, then press J+M for mount debug. Hover over a part and press J+M for part debug. Or hover over nothing an press J+M for ship debug.
  - Add confirmation prompts to campaign scrap ship and delete design buttons
  - Large guns can ignore small guns, large guns can ignore Torpedo tubes, and torpedo tubes can ignore big guns.
  - Add new part params to control mount point size.
  - Add param to allow for all part types to be mountable on all ships.
  - Add keybind for quick saving: Ctrl+S
  - Add forced saves after exiting a battle and after saving a ship
  - Add new setting for controlling UI scale
  - Reorganize Fleet and Design tabs in the campaign to make use of empty space.
  - Change refit names to the following format: `Name (Month. Year)`, for example `New York (Jan. 1923)`
  - Hide bug reporter UI element
  - Add param for disabling edge scroll for battle and dockyard cameras. The campaign camera needs more work before it can have it's edge scroll disabled.
  - New part.csv params:
    - `mount_min`: Set the minimum mount size for all mount points attached to this part.
    - `mount_max`: Set the maximum mount size for all mount points attached to this part.
    - `mount_mult`: Multiply the minimum and maximum mount size for all mount points attached to this part.
  - New keybinds & new params
* 3.19.2
  - When cloning (MMB) or picking up (RMB) a part, rotation will be preserved.
  - Add option to save exporter to import shared design ships from `json` to `bindesign`.
  - Fix shared designs being loaded with incorrect tonnage.
  - Fix dictionary error for `armor_quality` techs that don't specify a `armor_str(x)`.
  - Fix dictionary error when loading a ship with no attached nation.
* 3.19.1
  - When selecting a part, it will be auto-rotated to face the bow or stern of the ship instead of setting it to 0.
  - Predefined design debugging can now print to the console in csv or plain text format.
  - Updated `TAFData/locText.lng` file with new entries, make sure it gets updated.
  - Add new controls for predefined design debugger to `params.csv`
  - Fix new buttons not showing due to faulty logic.
  - Fix Predefined design debugger not catching zero count ships for some year-nation-type pairs.
* 3.19.0
  - Add support for loading `predefinedDesigns.bin` from the mod folder. Instead of requiring a `predefinedDesignsData.csv` file, add support for loading the bin file directly from the mod folder.
  - Implement new battle simulation speed logic: All speeds are unlocked, the current speed will be bumped down within certain ranges; however, the player can still increase the speed afterwords.
  - Minor changes to new rotation behavior.
  - Add built-in predefined design check for low/no ships per nation per year.
  - Add option to disable ship preview generation to reduce load time.
  - Add `Are you sure?` prompts to all top bar actions in the Dockyard (Refit, Destroy, Clear, etc.).
  - Add `Rotation Increment` button. Shows current increment and the keybind for it.
  - Add `Rotation Value` button. Shows current part rotation and the keybind for auto-orient.
  - Add `Update Armor Quality Setting` button to update current armor quality preview.
  - New text was added to `TAFData/locText.lng`, please ensure it gets updated.
  - Add features to `params.csv`
  - Disable new part selection behavior because the devs don't know how to use colliders.
  - Fix part mounts dislocating when using forced centering. Does not work for indirect mounts (generated mounts in front or behind a barbette).
  - Fix Duel barbette rotation.
  - Fix part preview caching.
  - Swap keybind for precision + forced centering to Left Ctrl instead of Left Shift
* 3.18.2 (Unstable)
  - Mirroring now respects rotation
  - Picking up a part (LMB by default) will now destroy it's mirror when mirroring is enabled
  - Rotation increments (temporary key-bind to Left Alt) of 15, 30, and 45
  - Auto-Rotate is now bound to a key instead of being always active (temporary key-bind to F key)
  - Towers can be rotated 180 degrees
  - Case-mates can now be rotated like normal parts
  - Shift and Alt both activate precision mode, Shift will now force the selected component to the center of the ship, Alt was left unchanged
  - Part previews are now cached, expect a minor-medium performance improvement when switching between part categories
  - Fixed inconsistent part selection with the mouse: hovering over an object should no longer select the object behind it
* 3.18.1
  - Province controllers by-decade (1890-1940) will now be filled by the default Controller column when left empty. This mirrors the base game parse behavior.
* 3.18.0
  - `TweaksAndFixes.cfg` has been deprecated, all current and future config values will be put into `params.csv`.
  - New params for removing left and right map vignettes, Submarines management tab, and Move Submarines port button.
  - When choosing ships to move, ship info & preview will update on hover instead of on interact.
  - Add new configuration csv file for modifying accuracy multipliers called `accuraciesEx.csv`. I attached a blank CSV with all the accuracy multiplier values that I could find. All unknown multipliers (i.e. any that I missed) will be printed out into the Melon Loader logger as `Unknown accuracy modifier: name : subname : value`. Supports hot-reloading with the F9 key, hot-reloading needs to be enabled in `params.csv`.
  - Fix another bug with the new naval invasion UI. It wasn't clearing the cached naval invasion target after the end of the turn. This should now be fixed.
  - Minor fix for preventing double loading localization overrides.
* 3.17.3
  - Fix visual bugs for new naval invasion UI
  - Fix warning about non-existent neighbor when province has no neighbors
  - Add error catch for missing TAF_ShipData
  - Add current/required tonnage for ongoing naval invasions
* 3.17.2
  - Change "Insufficient Tonnage" category name to "Lacking Tonnage In Region".
  - Add naval invasion province list category names to localized text file
  - Fix potential visual bug where a selected naval invasion target could end up in the insufficient tonnage category.
* 3.17.1
  - When the player selects a naval invasion target, all other targets are made non-interactive. Naval invasion buttons in the politics menu are now active after setting a naval invasion target.
  - Naval invasion target list is now split into 4 categories, with section headers and indentation for readability.
* 3.16.10
  - Fix double naval invasions.
  - All new UI now use localization tags instead of raw strings.
  - New retirement dialogue with the built-in option to decline retirement and continue the campaign.
  - Config Campaign End Date can now be any date after 1890.
  - Added new option to the config for how often to ask about retirement.
* 3.16.9
  - Introduced TweaksAndFixes.cfg
  - Disabled medium nation land invasions for the same reason as minor nations. Both of these can be re-enabled with the new config file (though I wouldn't recommend it).
  - Disabled fleet tension. Can be re-enabled in the config. In the future I hope to make fleet tension (and big-boat diplomacy) more a balanced feature.
  - Added early retirement config. Currently unable to extend the campaign beyond its default end date. Next update should complete this feature, unless I broke something important...
  - Added minimum naval invasion tonnage option in config.
  - Gave the naval invasion UI a touch-up. Cannot be disabled in config. Deal with it.
* 3.16.8
  - Force disable minor nation land invasions to fix game freeze.

# TaF (Nathan)

* 3.16.7 - Update to UAD 1.6.1.4 x4
* 3.16.6 - Update to UAD 1.6.1.4
* 3.16.5 - Support enforcing max speed limits (set the multiplier in the shiptype or hull to negative)
* 3.16.4 - Default peace changes to off. Add RandPart dumping for hulls in constructor. Add support for ai_min_caliber_. Update to UAD 1.6.1.2.
* 3.16.3 - Fix peace VP difference param typo. Default white peace param to off. Update to UAD 1.6.1.1 Optx2
* 3.16.2 - Support overriding tech group sprites too. Make scrapping occur once per nation per turn, not all nations at once, for performance (controllable with param). Don't scrap during campaign generation. Update for UAD 1.6.0.9Optx3.
* 3.16.1 - Fixed typo in peace treaty code causing the player to get prompts for AI-AI peace deals
* 3.16.0 - Improve peace treaty generation to account for long wars with no or few VPs. Fix copied designs not getting their grades copied.
* 3.15.2 - Hot-reload components as well as parts/randParts. Fix "force no predefined designs" defaulting to true. Works with Optx4 or Optx5.
* 3.15.1 - Show error messages on launch if TAF is not compatible with this version of UAD, or if TAF was not installed correctly. Update to UAD 1.6.0.7 Optx4.
* 3.15.0 - Include TAFData folder, which includes localization strings for the mod. These can be overridden in <Language name>.lng in the Mods folder, like usual for loc overrides. In addition, support forcing players to only be able to choose AI Design Usage: Slow when creating campaigns, allowing mods to be used with 1.6.0.7 even without predefined designs. Starting from this version, TAF must be downloaded as an archive, not just a dll (see revised installation instructions).
* 3.14.2 - Fix too-large messageboxes (for example, the War Erupts message) by putting some text in the scrollbox
* 3.14.1 - Fix another super dumb typo: actually save the copied gun mark data when refitting ships
* 3.14.0 - New Feature: Support overlaying predefined ships sets. See readme for details (updated description of the overriding predefined ships feature). Update to 1.6.0.7 Optx2
* 3.13.0 - New Feature: Enable Batch Ship Generator. Press G in main menu, see Readme for further details
* 3.12.0 - New Features: Support overriding and exporting predefined designs. Support non-home (colony) population used for crew pool. Support not forcing AI tech to be in lockstep with the year when in Fast mode for AI design usage. Support using fallback improved armor generation rules (for vanilla or DIP) thanks to @brothermunro . Updated for 1.6.0.7.
* 3.11.2 - Updated for 1.6.0.6 Opt x5.
* 3.11.1 - Fixed an exception on startup.
* 3.11.0 - New feature: sprite overriding. For now, just component icons. See readme for details. Also fixed an oversight with the alliance changes, where a nation's allies wouldn't declare war on the other nation's allies, only the other nation. Now allies declare war on each other too.
* 3.10.0 - New feature: Set taf_alliance_changes to 1 and when one nation goes to war, all its allies will join the war immediately. Any nation allied to both sides when two nations go to war will break its alliance with both of them and have relations reset to neutral with both of them.
* 3.9.2 - Fixed a bug where the mines changes would never activate
* 3.9.1 - Fixed guns not being upgraded on instances of refitted ships even if the refit design had upgraded guns. Recompiled for 1.6.0.6, not that anything changed.
* 3.9.0 - Now displays UAD log/error messages in console, if Unity Explorer is not installed. Rewrote scrapping. Updated for 1.6.0.5Optx2 to fix a new incompatibility with that update.
* 3.8.3 - Changed how version text is replaced. Now there is only the taf_versiontext param (no more taf_versiontext_mode). Set both the value and the str columns of it.
* 3.8.2 - Rewrote per-shiptype component weights for speed. Added support for ai_beamdraughtlimits. See readme for details.
* 3.8.1 - Fixed some cases where serializing numbers to disk would not serialize in InvariantCulture
* 3.8.0 - Allow overriding of localization tokens in lng files by placing lng files in the Mods folder. See readme for details.
* 3.7.3 - [Modder Support] New Feature: read the "surv_min" param in shipTypes. It works like range_min. Rework caliber-limiting feature so it now applies per battery like caliber count limits. Params have changed, see the readme. Recompile for 1.6.0.5 (though that doesn't seem to have been necessary).
* 3.7.2 - [Modder Support] New Feature: allow replacing the version text in the lower right corner of the screen.
* 3.7.1 - Allow ai_max_caliber(X) in hull params.
* 3.7.0 - [Modder Support] New Feature: allow limiting the count of distinct calibers (per battery, i.e. main/secondary/tertiary) the autodesigner will use. Turning this feature on will slow down ship generation slightly. See readme for details.
* 3.6.0 - Implemented score-based scrapping per suggestion from @XerMGGW-2 where age of ship is weighed against its build time to determine its scrapping score. See updated scrapping section of readme for details.
* 3.5.4 - Fixed an exception generating armor. No longer allow DD/TB bulkheads to go below the second-highest value when ship generation tweaks are enabled. Fix an issue with Custom Battle flag selection where years were being compared incorrectly (and log error messages when the list of goverments-by-year is formatted incorrectly).  Describe per-shiptype speed params in the readme. Recompile for 1.6.0.4 (no changes seem needed).
* 3.5.3 - [Modder Support] New Feature: control min and max multipliers (to speedLimiter) for speed for ship types and for hulls. Fixed a bug where secondary turret armor could fail to be clamped to main gun values.
* 3.5.2 - Fixed an issue with turret armor generation when using the armor generation feature.
* 3.5.1 - Use invariant culture when parsing numbers. This means . is used for decimals and , as a thousands separator regardless of the user's country. This means that mod files will be loaded consistently.
* 3.5.0 - Rewrote asset replacing/overriding/extending and fixed some issues parsing double-quotes in CSV files. The feature is now simpler to use as well as much safer and cleaner code.
* 3.4.9 - [Modder Support] Support overriding as well as replacing the game's TextAssets, i.e. support parts_override.csv as well as parts.csv. See Readme for details.
* 3.4.8 - Fix some issues with ship generation (including zero turret armor) due to wrong stop conditions when varying speed and armor.
* 3.4.7 - Fix for 1.6.0.3R
* 3.4.6 - Rewrote barbette patch, should allow rotation and highlight properly now.
* 3.4.5 - Fixed a bug in task force mine damaging where it could break on subsequent runs when vessels sunk.
* 3.4.4 - Reworked barbette patch and fixed crash. Now no part changes are needed; barbettes behave exactly as they used to in terms of hull requirements and what is needed in their mountPoints and params, but they can be placed freely on the deck. The crash with funnels is also fixed. If it's desired to restrict barbettes to the centerline (like the old behavior), put `center` in the barbette's param column.
* 3.4.3 - [Modder Support] New Feature: when a barbette has `free` in its mountPoints (e.g. "free, si_barbette") then it can mount freely like a gun. Note that it will need excluding from old hulls via adding need/exclude tags to its params.
* 3.4.2 - Fixed a typo in AdjustHullStats leading to weird initial speeds when manually choosing a hull.
* 3.4.1 - New Feature: minor tweaks to ship autodesign, including making speed selection saner.
* 3.4.0 - [Modder Support] New Feature: allow changing the ship armor generation behavior (see readme).
* 3.3.0 - New Feature: Reimplement some ship autodesign methods, fixing some bugs
* 3.2.0 - Update to UAD 1.6.0.2
* 3.1.4 - Performance increase via changing how GameData is patched in the allow-override-csv-files patch
* 3.1.3 - Fixed highlight color not being assigned for new major nations.
* 3.1.2 - Typo fix. The ports/province overriding was loading portsDump and provincesDump and writing to ports and provinces. Oops. Fixed the reversal.
* 3.1.1 - Fixed a bug with config loading
* 3.1.0 - [Modder Support] New AI fleet scrapping behavior (disabled by default). Also fixed a bug with flags not showing in battle results and fixed a bug override-loading the relations matrix 
* 3.0.1 - Better fix for the bug where length/diameter and armor settings would be lost from guns when upgrading their mark on refit.
* 3.0.0 - [Modder Support] New Features: Support Mark 6+ guns, and support loading from csv files in Mods rather than requiring distribution of an entire resource.assets file. See Source link for readme details on these features.
* 2.5.0 - Fixed a bug where length/diameter and armor settings would be lost from guns when upgrading their mark on refit. Changed serialization behavior to fix some serializer bugs.
* 2.4.1 - Fixed an issue with map overriding on campaign start. Allow outputting map data (set taf_override_map to 2).
* 2.4.0 - [Modder Support] when taf_override_map is added to params and set to 1, the ports and provinces TextAssets will be used by the game. This allows for map modding.
* 2.3.0 - [Modder Support] New Feature: Overriding flags. Just edit a text file and add images and you're good. See here for docs.
* 2.2.0 - [Modder Support] New Feature: Allow tuning of mine behavior by means of adding params to the params file
* 2.1.1,2.1.2 - Keep torpedo marks as well, and fix an issue where the AI would keep old marks on refit.
* 2.1.0 - New feature: Keep gun marks as they are when refitting ships until the player chooses to upgrade them.
* 2.0.5 (and previous) - improvements to serializer. Supports loading BaseData (i.e. the game's own csv-format serialized data) and supports leaving default values in place if no value specified (managed serializer)
* 2.0.0 - [Modder Support] New feature: Add a CSV serializer/deserializer which works with managed (rather than Il2Cpp) classes. Code is from my KSP work.
* 1.3.2 - Enforce setting a part's CaliberInch during game load. Otherwise there's a chance that the first time it's run, it will set the wrong value (based on rounding rather than flooring the caliber), leading to, say, a 5.7in gun being treated as a 6in instead of 5in for stats/grade (mark) purposes.
* 1.3.1 - Fix typos in RandPart listings. Stock has a few of these, but the fix here will also fix most mods' typos if there are typos there too.
* 1.3.0 - When 1890 is selected in the Shared Designs constructor, only 'start' techs will be available, not techs that, while dated 1890, must be unlocked in campaign. This makes it so that the player can create shared designs the AI will use when starting an 1890 campaign.
* 1.2.2 - Fixed a bug with shared designs where ships would not be properly erased during selection
* 1.2.1 - Make shared design selection outside of campaign depend only on year, since tech matching is less reliable here (the game doesn't do it at all, for example).
* 1.2.0 - [Modder Support] New Feature: Added tunable conquest (with bugfix)
* 1.1.0 - New Feature: Added submarine movement range fix
* 1.0.0 - Initial release. Better shared design handling, per-shiptype component weights