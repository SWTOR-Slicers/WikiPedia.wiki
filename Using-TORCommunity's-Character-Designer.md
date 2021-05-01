**[TORCommunity.com's Character Designer](https://torcommunity.com/tools/character-designer)** works as a combination of SWTOR's Character Designer screen and the Outfit Designer panel. The controls you see there should be pretty much self-explanatory out of familiarity with the game.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/torc_char_designer_05.jpg)

The way it works is simple: we play with the controls until we have our character the way we want him, and then export it with the **`File > Save`** menu option:

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/torc_char_designer_20.png)

The tool asks us for a character's name. We enter it and confirm.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/torc_char_designer_30.png)

Then it produces a save file dialog window so that we can drop the results anywhere in our computer's storage medium. It'll be in the form of a compressed .zip file with the character's name.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/torc_char_designer_90.png)

This .zip file, once unzipped, will show a series of empty assets folders, and .json files (a human-readable text file format, comparable to .xml) that describe the assets that should go inside those folders. With a PC tool available at this Github we can collect them and populate the folders, as explained **[here](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Using-the-File-Locator-and-Populator)**.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/torc_char_designer_95.png)


There are a few details that are important to mention, though.

### Export several versions of your character if you need them

TORC's Character Designer exports the information describing exactly what we build in it. If we want variations, we need to export each separately. Given that, it's useful to save them as URLs with the Sharing URL option, as they are a very quick way to recall a variant to further modify it.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/torc_char_designer_80.png)


They can be recalled through the exported data, too, by using the tool's **`File > Import`** menu option and importing the file named "IMPORT_THIS.json" but the URLs are faster to use by just double-clicking them).

### Don't skip on selecting the class of your character!

![Step 1.png](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/torc_char_designer_10.jpg)

BioWare, evil game developer company that it undoubtly is, shuffles several of the characters' attributes between classes, so, the sliders values of your Player Character might mean different things depending on whether they are a Jedi Knight or a Smuggler or an Imperial Agent. We aren't talking things like having tattoos in the Empire that aren't available in the Republic but changes in the order of head shapes or complexions. It is important that you select the class to nail down your characters' looks.

### Select your character's degree of Dark Side Corruption.

Dark Side Corruption is, to all effects, another Complexion (a texture file of the same family) that SWTOR plays with. We need to select it if we want it in the data we'll export to assemble our character.

### Exporting our characters with their armor vs. in their undies.



### The Light Gradient doesn't affect the exporting of data.

The Light Gradient is more of a demonstration of the tool's faithfulness to SWTOR's rendering system. It reproduces the game's "color gradient lighting" (if you want to know more about it, check [Game Developers Conference 2011: Cinematic Character Lighting in SWTOR.
](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Game-Developers-Conference-2011:-Cinematic-Character-Lighting-in-SWTOR). It only acts on the tool's 3D view.