# This page is a WIP!

# How .lng files work
The .lng file stores various text which is called upon by the .csv files for things such as names and descriptions. Many modifications to the game will require patching the .lnf file.

## An example of how it works
In the picture below, we take a look at players.csv, and see that the values in the desc1890 column, specifically Korea in this example, don't actually give a description. This is because they are calling text from the .lng file.
<img width="2560" height="1312" alt="image" src="https://github.com/user-attachments/assets/e220fd1f-a9a5-4b0f-b9b9-1ded11e800ff" />

When looking at the English.lng file in the picture below, we see the exact same format as in players.csv. This is where the text data seen in game is stored in order to reduce the clutter in the .csv files. In  this specific case, the country description for Korea in 1890 in DIP Extended is highlighted, just as it was in players.csv.
<img width="2560" height="1283" alt="image" src="https://github.com/user-attachments/assets/a5ca366c-5e15-488a-899c-ecb421cdf66d" />

## Using .lng files for mods
The .lng files in the Mods folder overrides the text used in vanilla, so renaming something is a simple matter of knowing the code for the text you want to change and following the pattern shown in the file. The same applies when creating new text files, just remember to reference the text everywhere it is needed.

