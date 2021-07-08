Until very recently, the workflow to extract, assemble, texture, and pose SWTOR's game assets was rather convoluted and required some knowledge of the assets' organization. Now, everything has become far, _far_ easier:

There is now an online tool, [**TORCommunity.com's Character Designer**](https://torcommunity.com/tools/character-designer), that simulates both SWTOR's Character Creator screen and the Outfit Designer panel, allowing us to build our **player characters** with their gear in a 3D view quite faithful to the game's own. This tool is able to export (and import, too) a .zip file containing a folder with information that describes the assets and settings needed to assemble and texture the characters.

(Also, [**TORCommunity.com's database of NPCs**](https://torcommunity.com/database/search/npc) leads to pages on such **NPCs** incorporating a little 3D Viewer. Once activated, it shows the 3D model and, among others, a little disk icon that exports the same type of .zip file as the Character Designer's)

## Tools to download:

* The free, open source [**Blender 3d app**](https://www.blender.org/).
* Our [**SWTOR importer add-on**](https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x) for Blender.
* Our [**Slicers GUI**](https://github.com/SWTOR-Slicers/Slicers-GUI) tool.

## Steps:

* **Before being able to work on a character, we need to have extracted the assets of the game and stored them somewhere in handy** (it's a task we might repeat every time BioWare adds new stuff like armor or weapons to the game). For that, we'll use [**Slicers GUI**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Slicers-GUI-Installation). The process is relatively quick, but the results will fill about 20-30 GB of storage as a minimum (they can be extracted to secondary drives or external ones, if needed, or moved to other devices later on).

  * [**Slicers GUI app installation**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Slicers-GUI-Installation).
  * [**Extracting SWTOR's assets**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Extracting-SWTOR's-assets-with-the-Slicers-GUI).

Once done that, it goes like this:

1. [**Using TORCommunity's Character Designer.**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Using-TORCommunity's-Character-Designer):

    We go to [**TORCommunity.com's Character Designer page**](https://torcommunity.com/tools/character-designer) to simulate a character with their armor and export their data (as a .zip file). Or, if we are interested in a NPC (a Darth Marr, a creature, etc.), we use [**TORCommunity.com's database**](https://torcommunity.com/database/search/npc) to find it, activate the page's 3D viewer, and click on the little disk icon to export it as a .zip.

    We decompress the .zip file and place the resulting folder wherever we like. It contains an empty hierarchy of subfolders and .json files (human-readable text files) describing what they should be filled with.

2. [**Locating the character's assets with the Slicer GUI tool**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Locating-the-character's-assets-with-the-Slicer-GUI-tool):

    Then we use [**Slicers GUI**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Slicers-GUI-Installation), pointing it to both the collection of extracted assets and the character's folder, so that it reads the latter's .json files and copies the specific assets for that character to the subfolders. It does it in a matter of a few seconds.

3. [**Using Blender and the SWTOR importer add-on to auto-assemble the model**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Using-Blender-and-the-SWTOR-importer-add-on-to-auto-assemble-the-model):

    Finally, if we are using [**Blender**](https://www.blender.org/) as the app where to assemble the assets, we can have our [**SWTOR Granny2 import/export add-on**](https://github.com/SWTOR-Extractors-Modders-Dataminers/Granny2-Plug-In-Blender-2.8x), published in this Github, to do it for us! By importing a specific .json file in the now populated folder, the add-on will read the data, load the assets, and auto-assemble and texture the character.

    That's as far as player and non-player characters and armor gear is concerned. For other types of items (weapons, environments, architecture, etc.) we still need the old workflow and tools to manually locate them and their associated materials data. We are (slowly) filling this Wiki with its explanation.

So, let's go through the steps in detail:

## NEXT PAGE: [Using TORCommunity's Character Designer](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Using-TORCommunity's-Character-Designer)