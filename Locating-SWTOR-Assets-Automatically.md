Until very recently, the workflow to extract, assemble, texture, and pose SWTOR's game assets was rather convoluted and required some knowledge of the assets' organization. Now, everything has become far, _far_ easier:

There is an online tool, [TORCommunity.com's Character Designer](https://torcommunity.com/tools/character-designer), that simulates both SWTOR's Character Creator screen and the Outfit Designer panel, allowing us to build our player characters with their gear in a 3D view quite faithful to the game's own. This tool is able to export (and import, too) a .zip file containing a hierarchy of empty folders for each body and gear part and a set of JSON files (human-readable text files) describing all the assets needed to replicate the character: meshes, textures, related .xml files, and materials' properties values.

To fill those folders, in this Github we have this [Python script](https://github.com/SWTOR-Extractors-Modders-Dataminers/File-Locator-and-Populator) that reads those JSON files' data to find and copy the relevant assets (from an [EasyMYP game assets extraction](https://github.com/SWTOR-Extractors-Modders-Dataminers/WikiPedia/wiki/extracting-game-assets)). To be able to run the script we need to have a Python language interpreter installed in our Windows PC, which we can get for free from the [Microsoft Store](https://www.microsoft.com/en-us/p/python-39/9p7qfqmjrfp7?cid=msft_web_chart&activetab=pivot:overviewtab).

The typical process would be:

1. First, we need to have used [EasyMYP](https://github.com/SWTOR-Extractors-Modders-Dataminers/WikiPedia/wiki/extracting-game-assets) (with a recent hash file) to extract all the assets from the game's .tor files related to characters, armor gear, and animation (those contain the posing "armature" files), and keep them at hand for this sort of tasks. The process is relatively quick, but the results will fill about 20-30 GB of storage.

2. Then we go to [TORCommunity.com's Character Designer](https://torcommunity.com/tools/character-designer) to simulate a character with their armor and export their data (as a .zip file).

3. We uncompress the .zip file and place the resulting folder wherever we like.

4. Then we use the [Python script](https://github.com/SWTOR-Extractors-Modders-Dataminers/File-Locator-and-Populator) (editing its configuration file to point it at both the results of the EasyMYP extraction and the uncompressed .zip file) so that it gathers the specific assets for that character. As Windows 10 doesn't include a Python interpreter, you might have to install one from, say, the [Microsoft Store](https://www.microsoft.com/en-us/p/python-39/9p7qfqmjrfp7).

**UPDATE**: there is a new tool being coded that will unify EasyMYP's asset extraction and the Python script's collecting processes into a single app with a comfier graphic user interface. So, watch this space 🙂 .

After all that, we could use [Blender](https://www.blender.org/) with the [SWTOR Granny2 import/export add-on](https://github.com/SWTOR-Extractors-Modders-Dataminers/Granny2-Plug-In-Blender-2.8x) published in this Github to assemble, texture, and pose the assets, or as a stepping stone to port the objects to some other app.

That's as far as characters and armor gear is concerned. For other types of items (weapons, environments, architecture, creatures, etc.) we still need the old workflow and tools to manually locate them and their associated materials data. We are (slowly) filling this Wiki with its explanation.