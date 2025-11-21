# Overview

THIS FEATURE IS A WIP!

The In-Game Testing Environment (IGTE) is a flat plane in which testing can be done on Part Models. You can enter this environment by pressing J+C in the Shared Designer.

Roadmap (Subject to Change!):
- Revise UI, formatting, text, etc.
- Add localization support.
- Add extra grid configurations.
- Add "What am I looking at?" display when hovering over models.
- Add other visual types (regular Part Models, placeable Parts from `parts.csv`, and ships from `parts.csv`)

# User Interface:

<img width=1280, height=720, alt="image" src="https://github.com/user-attachments/assets/ad8ba97b-63d1-431a-9ba6-3c59c4b3e6b7" />

## General

### Hot-Reloading

IGTE supports hot-reloading `partModels.csv`, though only for modifications, not for adding or removing entries.

### Grid

The size of grid squares is currently fixed at 1m x 1m.

### Text Editing

To edit a text field, click the pencil icon.
An ellipsis (...) will be displayed if the text is too long to display.
Example text can be seen by editing a text field, and clearing out all of the text.
Ensure the format is identical to the example text.

### Format Errors

Check the Melon Loader log for format errors if an input/action was rejected.

## Structure

The user interface is split into three sections:
1. Configuration
2. Visuals
3. Functions

## Configuration

More configurations will be added in the near future, such as grid scale and grid units.

### `Grid Size`

The side-lengths of the grid.

### `Save`/`Load`

The save file system is made of 3 UI elements:
1. `Filename` Input Field: Enter a valid filename to save to or load from.
2. `Save` Button: Create a new save file with the given file name.
3. `Load` Button: Load a the save file with the given file name and replace the current objects and configuration.

## Visuals

Visuals have different entries/controls based on their type.

### `partModels.csv` Visual

<img width=1280, height=720 alt="image" src="https://github.com/user-attachments/assets/443fdfb6-863a-42fb-95d7-dfa92f77af94" />

The Visual's controls can be broken into 4 colored sections:
* Model List: (Green)
  * A comma separated list of `partModels.csv` IDs (1st column).
* Transform: (Red)
  * `Position`: X,Y,Z position of the visual.
  * `Rotation`: The rotation of the displayed models (not the whole visual).
  * `Spacing`: The space between each displayed model.
* Axis controls: (Blue)
  * `Model Idx`: Select the index(s) from Model List to display. This must be used in either the x or y axis.
  * `Mark Idx`: Select the gun mark(s) to display (1 ~ 5). If not used in either axis, this must be set to a single value.
  * `Diameter`: Select the gun diameter(s) to display (-0.9 ~ 0.9). If not used in either axis, this must be set to a single value.
  * `Length`: (NOT IMPLEMENTED!!!) Select the gun length(s) to display (-0.9 ~ 0.9). If not used in either axis, this must be set to a single value.
  * `X-Axis`: Can be set to any of the variables above.
  * `Y-Axis`: Can be set to any of the variables above.
* Functions: (White)
  * `Delete`: Removes this visual from the list.
  * `Copy`: Will duplicate this visual.

## Functions

### Create

For now this button only creates `partModels.csv` visuals. In the future this will be expanded to other assets.

### Hide UI

This will hide the side menu for better viewing. The button can be clicked again to show the UI once more.