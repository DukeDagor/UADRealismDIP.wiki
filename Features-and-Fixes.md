# WIP! THIS PAGE IS NOT UP-TO-DATE WITH CURRENT FEATURES OR CHANGES SINCE I TOOK OVER!

## Player Features and Fixes

### Limit caliber counts and size
TAF can limit the number of calibers the autodesigner will use for a given battery (main/secondary/tertiary). Note that due to how various parts have different length multipliers, while the caliber may be kept the same, the caliber length may vary between guns. Also note that the game treats casemated guns and turreted guns differently, so a ship may have for example 6.2in secondary turrets but 6.6in casemates.

In shiptype param or hull param, you can add `calCount_main` (or sec or ter). This takes either a single value, which is used always, or a set of year;count pairs, for example `calCount_sec(1890;2;1905;0;1915;1)` or `calCount_main(1)`. Anything in a hull's param will override the shipType value for that battery. Note that the year used is the year the hull unlocks, not the year the ship was designed.

On a per-hull basis, TAF can also limit the maximum caliber the AI autodesigner is allowed to select for each battery. Add `ai_max_caliber_main(X)` (or sec or ter) to the hull's params, where X is the maximum caliber in inches that is allowed. This has no effect on the human player. Limits transfer down, so a main limit of 7in and a sec limit of 10in (or no sec limit at all) will still result in a sec limit of 7in. `ai_min_caliber_main`/`ai_min_caliber_sec`/`ai_min_caliber_ter` are also supported to set minimum calibers for these battery types.

### Keep Gun/Torpedo Marks on refit
When refitting a ship, guns and torpedo launchers will be kept at their original mark until the player actively decides to upgrade them (by clicking the Upgrade Mark button appropriate to the caliber, or by the torpedo size, respectively).

### Barbettes mount freely
Barbettes can be placed freely on the deck (like guns) rather than being snapped to the centerline or to mount points.

### Submarine rnage fix
Submarines can now travel across the map border normally rather than their operational range calculations breaking at the map border in the middle of the Pacific.

### Typo fixes for RandParts
Stock has some typos in its randParts and randPartsRefit assets, and moddders can sometimes have typos too. This detects some of those cases and fixes them.

### Fix too-large Message Boxes
For example, the War Erupts message is too long when there are new nations added. This fix will move text into a scrollbox.


## Modder Features
### Replace/Extend/Override assets with CSV files
TAF can replace existing data with csv files, override data with csv files, or do both. TAF will look in the Mods folder (where its dll lives) for any csv files named the same as game data TextAssets (for example parts.csv or shipTypes.csv). If such a file exists, it will be loaded rather than the data in resource.assets. This allows modders to distribute just text files rather than an entire resource.assets file. In addition, TAF will look for files named assetname_override.csv (for example parts_override.csv). Data in these files will override and extend the existing data (which was loaded either from resource.assets or from csv). Any lines with the name column matching an original entry will override that entry; other lines will be appended to the end of the asset before loading. Note that the "default" line can also be overridden in this way, since it has a valid name. Note that all filenames are case sensitive!

### Replace Language file lines
TAF will look in the Mods folder for files matching the languages that UAD loads (English.lng plus whatever the current language is). Any lines in these files will override the respective languages ingame. Note that only the changed lines need to be placed in these files, since they override one line at a time (like the xxx_override.csv files as described above).

### Override predefined designs
UAD 1.6.0.7 introduced a new feature where the game ships with a large number of predefined ship designs that can be used during campaign start or between turns to speed up ship design (rather than generating ships from scratch). However, there is no built-in way to mod these designs. TAF allows overriding this library of ships. Three new options are added to the File Converter popup in the main menu: one that converts Shared Designs in bindesign format to text (JSON) design format, one that exports all Shared Designs into `predefinedDesigns.bin`, and one that saves predefined designs to Shared Designs (either from `predefinedDesigns.bin` if present, or from vanilla resources).

To actually override these designs, TAF offers two approaches. The simplest is to use a single `predefinedDesigns.bin` file in the Mods folder. If it exists, then TAF will load it rather than the built-in predefined designs. Note that any year that has any ships must have at least one ship for each campaign-available nation, since otherwise the game will break. To prevent this breakage, TAF will fail to load a `predefinedDesigns.bin` that has missing nation(s) in at least one of the years in question. For context, UAD ships with 20 designs per ship type per nation in the camapign start years (up to 40 for destroyers!), and 5-10 designs per ship type per nation in various other years (1893, 1914, 1927, 1946, etc) when major tech changes occur in vanilla. For this reason, saving vanilla predefined designs will take some time since there are almost 20,000 of them.

The more complex version of overriding involves creating a `predefinedDesignsData.csv` file in the Mods folder. It lets modders layer multiple sets of predefined designs together in a priority order. This allows, for example, creating a small set of curated, human-designed ships that are used at high priority by the AI (and do not need to cover all nations, all years, and all shiptypes), and a large set of autogenerated ships as a fallback. The system works by trying the highest-priority set first. If the skip chance is met, or the set does not have a ship that matches the criteria (of the given nation and type, within the year range specified) then the next set is tried, and so forth. Any number of sets can be specified. Here is an example `predefinedDesignsData.csv` file:
The name is unused and simply for descriptive purposes. The filenmae is the file in Mods. The skipChance is the chance this set of designs will be skipped entirely; a nonzero chance means that players can still have variety in their AI opponents even if high priority sets of designs have very few designs. yearRange is the range that defines which designs are acceptable. If this is set to -1, then TAF will follow vanilla rules, trying the desired year and the closest previous year that has ships. If 0 or greater, then any year set within this many years of the desired years will be checked, in order of closest to the desired year. For non-comprehensive sets (i.e. sets that don't contain every shiptype for every nation in every year set) it is strongly recommended to not use -1.

Note that you can specify a filename of `--` which means to use the built-in predefined designs asset. This lets you layer a small set of custom, high-quality predefined designs on top of the large set of built-in designs. Referencing this file will cause issues if mod(s) are installed that change ship parts and stats such that stock designs are no longer legal or working.

### Batch ship generation
To ease in creating predefined designs, TAF reimplements the UI for the built-in batch ship generator. In the main menu, press G. You can then show the years panel and toggle on the years you wish to generate ships for, set the nation(s) to generate for, set the ship type(s), and set the number of ships per nation and per type. When you press Generate, the specified designs will be generated. At the end, you will need to quit the game and relaunch it to get back to the main menu.

### Mark 6+ guns
Both the guns and partModels TextAssets can have a `param` column added. For a given gun, any of the mark-based values can be added to the param value with a list of mark followed by value. For example the 5in gun could have a param of `firerate(6;30;7;40), shellV(6;800;7;810)`. This would make it so that the Mark 6 5in gun would have a base fire rate of 30 and shell velocity of 800, and the mark 7 would have 40 and 810 respectively. The mark 5 values are extended for all other mark-based stats if no new value is specified (so mark 5 barrel weight, accuracy, etc would be used for marks 6 and 7. This also holds true for partModels, for example param for a gun could have `model(6;hood_gun_140_x2)` and all other mark 5 parameters would be extended to mark 6 (and 7, if there is a mark 7 of that gun). These new marks can be enabled in the technologies TextAsset just like any other mark.

### Per-shiptype component selection weights
The `param` value of a component now supports `weight_per`. This takes a set of ship types and weights. For example, `weight_per(bb;20;dd;0)` means that for BB ship types, the component's selection weight will be 20, for DD types it will be 0, and for all other types it will be the regular selection weight.

### Overriding beam/draught limits during AI ship autodesigning
A ship hull can have ai_beamdraughtlimits() in its param column. ai_beamdraughtlimits takes 4 values: new beamMin, new beamMax, new draughtMin, new draughtMax. If the value is 0 for one of them, the original value is kept. For example ai_beamdraughtlimits(-1;1;-2;2) would limit the AI to offets of +/-1% each in beam and +/-2% in draught. ai_beamdraughtlimits(-1;1;0;2) would leave min draught unchanged. If you desire no offset, use a very small number like 0.001.

### Sprite overriding
If the file sprites.csv exists in the Mods folder, TAF will override the specified sprites. Component type (`Components/`) and tech group (`TechGroups/`) sprites are supported for now.

### Flag overriding
If the file flags.csv exists in the Mods folder, TAF will override the specified flags with the specified flag files (in Mods\Flags).
Assuming you put a png called `britain.png` in the Flags folder under Mods, then Britain's flag will be replaced in all instances by that new png. If you followed the commented example instead, then Britain's flag would be replaced by brtain.png except for its civil flag when government is communist (which would be britainCommunist.png) and when a democracy (which would be britainRepublic.png). Note that you can do this for any player, not just majors, although only majors have government-specific flags.

### Replacement armor generation behavior
TAF supports replacing the game's existing armor generating, both the defaults when switching to a new hull and the armor the auto designer creates for ships. It works by constraining armor based on a set of rules which are per-shiptype and vary by year. If the design year is between two rules, the values are interpolated between the rules that exist. If the year lies outside the rules, the nearest rule is used. For example, consider a ruleset with a battleship rule for year 1900 and a battleship rule for 1920. Any battleship designed before 1900 would use the 1900 rule, any battleship designed after 1920 would use the 1920 rule, and a battleship designed in 1915 would use numbers 3/4 of the way from the 1900 rule to alliance_changesthe 1920 rule. The rules are placed in genarmordata.csv in the Mods folder. The file format is as follows (thicknesses are in inches):
turretSideMult is the multiplier to belt armor used as the default for turrets. barbetteMult also uses belt as its base value, but turretTopMult uses deck. The belt/deckExtendedMult values are multipliers to belt and deck used by fore/aft belt and deck areas respectively. citadelMult is the portion of maximum possible citadel armor used. foreAftVariation is the maximum multiplier to fore/aft armor by which that armor can vary, so a value of 0.02 means the fore armor can be up to +/-2% as thick as default, and aft armor can be up to -/+2% as thick as default. If `taf_genarmor_use_defaults` is set to 1, then the feature will use fallback defaults even if no `genarmordata.csv` file is present; otherwise the feature is only enabled if the file is present.

### Per-shiptype speed min/max params
TAF supports adding the following to each shipType's param: speedMultByGen_max, speedMultByGen_min, and speedMultByGen_rand. These take a list of ship generation and multiplier (or in the case of rand, maximum randomness). They can also take a single value which will apply to all ships of that type regardless of generation.

For example you could add for ca: `speedMultByGen_max(g1;1.01;g2;1.1;g3;1.02;g4;1), speedMultByGen_min(g1;0.8;g2;0.78;g3;0.82;g4;0.85), speedMultByGen_rand(0.05)` and that would, for gen2 ca hulls, have a min speed of 0.78 +/- 5% times speedLimiter and a max of 1.1 +/- 5% times speedLimiter.

Note that you can also override these on a hull-by-hull basis by putting any or all of those params in the hull's param set. So if a particular ca hull had `speedMultByGen_max(1.03)`, the max speed would be speedLimiter times 1.03 +/-5% rather than that specified in shipTypes.

By default, like stock, the max is a soft maximum: if there is weight left over after everything else, additional tonnage is spent on speed. To enforce maximum speeds, make the value negative. For example `speedMultByGen_max(-1.03)` means a multiplier of 1.03 will not be exceeded, even if there remains spare tonnage.

### Serialization support
TAF includes a serialization library for reading and writing CSV files to managed data, as well as the ability to read to BaseData formats on demand from arbitrary files/strings. In addition, a number of the HumanXtoY methods have been reimplemented in managed code, and support exists to read a set of params and update indexed dictionaries (as used by guns, torpedos, and partModels).
