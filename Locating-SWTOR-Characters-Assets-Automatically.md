## NEW AVAILABLE TOOL: the SWTOR Character Assembler Addon:
### Improving upon the features of the Slicers GUI and the .gr2 Importer Addon, we have now a new one: the [SWTOR Character Assembler Addon for Blender](https://github.com/SWTOR-Slicers/SWTOR-Character-Assembler). It combines in a single button operation the steps #4 and #5 in this overview, adding a few options of its own.
### It is still recommended that you read those two pages to understand what this new Addon does under the hood.

___
## WARNING: our tools aren't yet fully compatible with files extracted from the recent SWTOR Game Update 7.2.1:
* **Slicers GUI is usable: it both extracts and locates game assets.**
* **The .gr2 Importer Addon is half-way there: it imports objects and applies materials correctly, but the handling of skeletons and animations is yet to be solved.**

**If you need these last specific features, you could keep on using the older versions of the tools on assets from a SWTOR previous to the Game Update, which you can download from [here](https://drive.google.com/drive/folders/1ZkBNz1cK_IXBxBd4OIYL1jRImnnfHXKW?usp=sharing)).**
___

Until very recently, the workflow to extract, assemble, texture, and pose SWTOR's game assets was rather convoluted and required some knowledge of the assets' organization. Now, everything has become far, _far_ easier, as this guide aims to demonstrate.

To follow the guide, click on the links at each of the steps shown below, or just get to the end of each page (including this one) where you'll find a link to the next one. We encourage you to read this guide's instructions without skipping any of them. Outrunning them might lead to unnecessary surprises or scares (we've tried to cover the process in detail, explaining the _what_ and especially the _why_ of everything).

As usual, if you meet any difficulties, we encourage you to join our [**Discord Server**](https://discord.gg/XfHFjSN) where we'll be best able to help you.

## Tools to download and install:

* Our **Slicers GUI** tool. As its download and installation requires to make some decisions regarding available hard disk/SSD space, we dedicate the guide's first step to that, including download links.
* The free, open source [**Blender 3d app**](https://www.blender.org/). It's a simple installer with no gotchas.
* Our [**SWTOR importer add-on**](https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x) for Blender. It's a .zip file. **Don't decompress it**: it's used as such .zip).

## Steps:

1. [**Installing the Slicers GUI app and extracting SWTOR's game assets**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Installing-Slicers-GUI-and-extracting-SWTOR-game-assets):

    Before being able to work on a character, we need to have extracted the assets of the game and stored them somewhere in hand (it's a task we might repeat every time BioWare adds new stuff like armor or weapons to the game, every few months or so). For that, we'll use our **Slicers GUI** app. The results of the extraction will fill about 32 GigaBytes of storage (they can be extracted to secondary drives or external ones, if needed, or moved to other devices later on). Our guide provides with some advice on how to handle that.

2. [**Using TORCommunity's Character Designer to reproduce our character and their gear**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Using-TORCommunity-Character-Designer):

    There is an online tool, **TORCommunity.com's Character Designer**, that simulates both SWTOR's Character Creator screen and the Outfit Designer panel, allowing us to build our **player characters** with their gear in a 3D view quite faithful to the game's own. This tool is able to export (and import, too) a .zip file containing a folder with information that describes the assets and settings needed to assemble and texture the characters.

    Then we decompress the .zip file and place the resulting folder wherever we like. It contains an empty hierarchy of subfolders and .json files (human-readable text files) describing what game assets (objects, textures, etc.) they should be filled with. **We don't need to read it: the tools will do it for us**.

    Please read this part of the guide before going to TORCommunity.com: it contains both a direct link to the tool's page and some necessary advice on its usage.

3. [**…Or finding Non Playable Characters to auto-assemble, too!**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Using-TORCommunity-NPCs-Database)

    **WARNING: torc'S NPC EXPORT FUNCTION IS DOWN AT THE MOMENT 🙁.**

    **TORCommunity.com's database of NPCs** leads to pages incorporating a little 3D Viewer. Once activated, it shows the 3D model of the NPC with a little diskette icon button that exports the same type of .zip file as the **Character Designer**.

4. [**Gathering the character's assets with the Slicer GUI tool**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Gathering-the-character-assets-with-the-Slicer-GUI-tool):

    Then we use the **Slicers GUI** tool again, pointing it to both the collection of extracted assets and the character's folder, so that it reads the latter's .json files and copies the specific assets for that character to the subfolders. It does it in a couple of seconds!

5. [**Using Blender and the SWTOR importer add-on to auto-assemble the model**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Using-Blender-and-the-SWTOR-importer-add-on-to-auto-assemble-the-model):

    Finally, we have **Blender** _automagically_ assemble the assets through the use of our **SWTOR Importer add-on**! By importing that .json file in the now populated folder, the add-on will read the data, load the assets, and auto-assemble and texture the character all by itself.

6. [**Rigging the character for posing and animation**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Binding-a-character-to-a-posing-skeleton):

    As our importer add-on preserves the rigging information embedded in SWTOR's models (vertex groups and weight maps), we can directly apply the game's skeletons. It's extremely easy!

7. [**Applying SWTOR animations to the character**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Applying-SWTOR-animations-to-a-skeleton):

    This should interest to those who only intend to produce static images, too. Not only it's a very simple process (select the skeleton, import the animation file, and that's it): it's the easiest way to find interesting poses and collect difficult to set ones for our characters, the same way we screencapture interesting frames from the game's cinematics.

Other sections follow: adding bones to clothes and lekku, even physics, hooking weapons to hands, etc.

That's as far as player and non-player characters and armor gear is concerned. For other types of items (weapons, environments, architecture, etc.) we still need the old workflow and tools to manually locate them and their associated materials data. We are (slowly) filling this Wiki with its explanation.

So, let's go through the steps in detail:

## NEXT PAGE: [Installing Slicers GUI and extracting SWTOR's game assets](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Installing-Slicers-GUI-and-extracting-SWTOR-game-assets)