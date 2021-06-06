Until very recently, the workflow to extract, assemble, texture, and pose SWTOR's game assets was rather convoluted and required some knowledge of the assets' organization. Now, everything has become far, _far_ easier:

There is an online tool, [**TORCommunity.com's Character Designer**](https://torcommunity.com/tools/character-designer), that simulates both SWTOR's Character Creator screen and the Outfit Designer panel, allowing us to build our **player characters** with their gear in a 3D view quite faithful to the game's own. This tool is able to export (and import, too) a .zip file containing a hierarchy of empty folders for each body and gear part and a set of .json files (human-readable text files) describing all the assets needed to replicate the character: meshes, textures, related .xml files, and materials' properties values.

Also, [**TORCommunity.com's database of NPCs**](https://torcommunity.com/database/search/npc) leads to pages on such **NPCs** incorporating a little 3D Viewer. Once activated, it shows the 3D model and, among others, a little disk icon that exports the same type of .zip file as the Character Designer's.

To fill the decompressed .zip's folders, in this Github we have this [**Python script**](https://github.com/SWTOR-Extractors-Modders-Dataminers/File-Locator-and-Populator) that reads those JSON files' data to find and copy the relevant assets (from an [**EasyMYP game assets extraction**](https://github.com/SWTOR-Extractors-Modders-Dataminers/WikiPedia/wiki/extracting-game-assets)). To be able to run the script we need to have a Python language interpreter installed in our Windows PC, which we can get for free from the [Microsoft Store](https://www.microsoft.com/en-us/p/python-39/9p7qfqmjrfp7?cid=msft_web_chart&activetab=pivot:overviewtab) or from the [Python Software Foundation](https://python.org/) (if during the installation process a checkbox appears saying "Add Python to PATH", make sure to tick it).

The typical process would be:

1. **First, we need to have used [EasyMYP](https://github.com/SWTOR-Extractors-Modders-Dataminers/WikiPedia/wiki/extracting-game-assets) (with a recent hash file) to extract all the assets from the game's .tor files related to characters, armor gear, and animation (the latter contain the posing "armature" files), and keep them at hand for this sort of tasks**.

    The process is relatively quick, but the results will fill about 20-30 GB of storage (as the way BioWare spreads the assets over the .tor files tends to make partial extractions prone to miss the rare needed bit, our advice is that, if you have the space (40 GB or so), extract _just everything_ but the audio).

2. Then we go to [TORCommunity.com's Character Designer](https://torcommunity.com/tools/character-designer) to simulate a character with their armor and export their data (as a .zip file). Or, if we are interested in a NPC (a Darth Marr, a creature, etc.), we use [TORCommunity.com's database](https://torcommunity.com/database/search/npc) to find it, activate the page's 3D viewer, and click on the little disk icon to export it as a .zip.

3. We decompress the .zip file and place the resulting folder wherever we like. It contains an empty hierarchy of subfolders and .json files describing what they should be filled with.

4. Then we use this [Python script](https://github.com/SWTOR-Extractors-Modders-Dataminers/File-Locator-and-Populator) (editing its configuration file to point it at both the results of the EasyMYP extraction and the uncompressed .zip file) so that it reads the .json files and copies the specific assets for that character to the subfolders.

5. Finally, if we are using [Blender](https://www.blender.org/) as the app where to assemble the assets, we can have its [SWTOR Granny2 import/export add-on](https://github.com/SWTOR-Extractors-Modders-Dataminers/Granny2-Plug-In-Blender-2.8x), published in this Github, to do it for us! By importing a specific .json file in the now populated folder, the add-on will read the data there and auto-assemble and texture the character.

**UPDATE**: there is a new tool being coded that will unify EasyMYP's asset extraction and the Python script's collecting processes into a single app with a comfier graphic user interface. So, watch this space 🙂 .

That's as far as player and non-player characters and armor gear is concerned. For other types of items (weapons, environments, architecture, etc.) we still need the old workflow and tools to manually locate them and their associated materials data. We are (slowly) filling this Wiki with its explanation.


## NEXT: [Using TORCommunity's Character Designer](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Using-TORCommunity's-Character-Designer)