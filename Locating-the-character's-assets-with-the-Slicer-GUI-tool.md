Now that we have the unzipped folder containing the information about the character, we'll use the [**Slicers GUI**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Slicers-GUI-Installation) tool to automatically locate the assets needed to assemble it.

The only requisite for this process is to have a stash of character-related extracted assets already. This set of extracted assets could have been produced with either the [**Slicers GUI**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Slicers-GUI-Installation) or [**EasyMYP**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/extracting-game-assets), it doesn't matter which one.

## WARNING: for the time being we recommend using EasyMYP to perform the extraction, as the current version of Slicers GUI seems to fail to produce the full set of assets needed for character stuff.

So, we make sure that the Slicers GUI's Output Folder points to **the folder containing the extraction's "resources" folder** (not the "resources" one itself but the one containing it).

And we point the Data Folder to the unzipped character folder exported by [**TORCommunity.com's Character Designer**](https://torcommunity.com/tools/character-designer) (or by TORCommunity.com's database of NPC's 3D viewer).

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/slicers_gui_locating_010.png)

## Next: [Using Blender and the SWTOR importer add-on to auto-assemble the model.](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Using-Blender-and-the-SWTOR-importer-add-on-to-auto-assemble-the-model)
Then we press the Locate button, wait for a few seconds (it's very fast!) and see that the Slicers GUI's log panel shows that the job is finished.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/slicers_gui_locating_020.png)

How to know that it worked? Simple: the contents of the character's folder should have changed from a few KiloBytes to several MegaBytes.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/slicers_gui_locating_030.png)

Also, we can dive into the folders and see their contents, filled now with .gr2 meshes, .dds textures, and .mat xml files.

![](https://github.com/SWTOR-Slicers/WikiPedia/blob/main/images/extracting/locator-and-populator/slicers_gui_locating_040.png)

## Next: [Using Blender and the SWTOR importer add-on to auto-assemble the model.](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Using-Blender-and-the-SWTOR-importer-add-on-to-auto-assemble-the-model)