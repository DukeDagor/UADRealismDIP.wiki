# This page is a WIP!

# partModels.csv
partModels.csv is used to determine the model, scale, weight, and length of each gun and torpedo for every playable nation in the campaign.

## Explanation of general columns in file (columns A to F)

### @name
The internal name for each gun in the game.

### enabled
Determines if a model is activated (1) or deactivated (0). All models are set to 1 by default.

### #mm
Comment column, not necessary to change. Shows gun caliber in millimeters.

### subName
Sub-name for each gun. Must match one of the gun entries in parts.csv.

### countries
Specifies which countries a gun model applies to. If left blank, it will be considered the default model for that gun type.

### shipTypes
Specifies which ship types a gun model applies to. If left blank, it will be used for all ship types.

## Model-Specific columns (columns G to AE)
Note: if one set of these columns are left blank, the default gun model is used instead.
### model_N
Defines the model used for a gun, with N representing the mark of the gun. Gun marks go from 1 to 5.

### scale_N
Defines the scale of the model_N.

### max_scale_N
Defines the scale of the model_N for an x.9 inch gun, where x is the caliber of the gun in inches.

### weight_modifier_N
A modifier applied to model_N to determine its weight.

### caliber_length_modifier_N
Applies a modifier to model_N at scale_N to determine the length of the gun barrels. 
