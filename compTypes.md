# This page is a WIP!

# compTypes.csv
The compTypes.csv file is used to determine the various parameters around each of the possible components on a ship during construction.

## Explanation of all columns in file (left to right)

### @name
The name of the component.

### nameShort
The short name for the UI. Pulls data from the .lng file

### nameUI
The name shown in the constructor. Pulls data from the .lng file.

### category
Specifies which section of the constructor the component can be found in.

### shipTypes
Defines which ship types a component can be mounted on.

### param
Defines various parameters related to each component.

### weightDiscard
During AI shipbuilding, this value is used to determine what to discard.

### Comp_Need
Specifies any additional conditions that need to be met in order for this component to show up in the UI.