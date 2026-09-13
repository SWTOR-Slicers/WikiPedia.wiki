# THE COMPLETE GUIDE TO AUTO-EXTRACTING AND ASSEMBLING PLAYER CHARACTERS AND NPCs

---

**BAD NEWS: TORCommunity.com is mostly down these days, and when it's not its Character Designer tool is either unresponsive or too slow to be usable.** Check our [**State of Play September 2026**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/state-of-play) page to see how that affects Player Character and NPC assembling (there are provisional solutions for PCs, and NPCs are solved via jedipedia.net). This wiki will have to be updated to reflect the new situation.

**For the Step 2 listed below (and Step 3 as it regards PCs), refer to the aforementioned State of Play**. This guide will be updated to reflect the new situation as soon as possible.

---


We encourage you to **read this guide's instructions without skipping any of them**. They aren't difficult: It's just that outrunning them might lead to unnecessary stumbles.

As usual, if you meet any unsurmountable difficulties, you can join our [**Discord Server**](https://discord.gg/XfHFjSN) where we'll be best able to help you.

## Tools to download and install:

* The **[ExtracTOR Windows app](https://github.com/UltimaKaosXIII/extracTOR)**, which extracts all the assets from the game files.
* The free, open source [**Blender 3d app**](https://www.blender.org/).
* Our [**SWTOR .gr2 Importer add-on**](https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x) for Blender. It's a .zip file. **Don't decompress it**: it's used as such .zip).
* Our **[ZG SWTOR Tools Add-on](https://github.com/SWTOR-Slicers/ZG-SWTOR-Tools)** for Blender, also a .zip file.  
  (typically **we include the .gr2 importer add-on in the ZG Tools download page, too**, because it is a way to make sure we download matching versions, as they talk to each other)

## Steps:

1. [**Installing the ExtracTOR app and extracting SWTOR's game assets**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Installing-ExtracTOR-and-extracting-the-game-assets):

    Before being able to work on a character, we need to have extracted the assets of the game and stored them somewhere in hand (it's a task we might repeat every time there is a big SWTOR game update). For that, we'll use our **ExtracTOR** app. The results of the extraction will fill about 90 GigaBytes of storage (they can be trimmed down to an extent afterwards).

2. [**Using TORCommunity's Character Designer to reproduce our character and their gear**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Using-TORCommunity-Character-Designer):


    There is an online tool, **TORCommunity.com's Character Designer**, that simulates both SWTOR's Character Creator screen and the Outfit Designer panel, allowing us to build our **player characters** with their gear in a 3D view quite faithful to the game's own. This tool is able to export (and import, too) a .zip file with information about the character.

    Then we decompress the .zip file and place the resulting folder wherever we like. It contains an empty hierarchy of subfolders and .json files (human-readable text files) describing what game assets (objects, textures, etc.) they should be filled with. **We don't need to read it: our tools will do it for us**.

    Please read this part of the guide before going to TORCommunity.com: it contains both a direct link to the tool's page and some necessary advice on its usage.
    
    [**…Or finding Non Playable Characters to auto-assemble, too!**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Using-TORCommunity-NPCs-Database)

    **TORCommunity.com's database of NPCs** leads to pages incorporating a little 3D Viewer. Once activated, it shows the 3D model of the NPC with a little diskette icon button that exports the same type of .zip file as the **Character Designer**.


3. [**Using our ZG SWTOR Tools' Character Assembler to auto-assemble the model**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Importing-the-character-with-the-Character-Assembler-Tool):

    Finally, we have **Blender** _automagically_ find and assemble the assets through the use of our **Character Assembler**! By importing that .json file, the assembler will read the data, fill the subfolders with the required assets, and import and texture them all by itself.


## Further possibilities

4. [**Rigging the character for posing and animation**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Binding-a-character-to-a-posing-skeleton):

    As our importer add-on preserves the rigging information embedded in SWTOR's models (vertex groups and weight maps), **our tools are able to import and apply the relevant armatures ("skeletons") automatically** to rig the characters. That said, **applying them manually is extremely easy**, a couple of clicks away, so, it's something worth learning.

5. [**Applying SWTOR animations to the character**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Applying-SWTOR-animations-to-a-skeleton):

    **This should interest to those who only intend to produce static images, too**. Not only it's a very simple process (select the skeleton, import the animation file, and that's it): **it's the easiest way to find interesting poses** and collect difficult to set ones for our characters, the same way we screencapture interesting frames from the game's cinematics.

    Also, there are other ways to get similar results, such as free online rigging and animating services like Mixamo, or those available for Blender itself.

    **IMPORTANT: at this moment, our animations importer addon isn't yet compatible with the animation files of SWTOR 64 bit (Game Update 7.2.1 and above)**. That said, **the ones from previous versions of the game do work, though**. We keep them stashed in **[this GDrive](https://drive.google.com/drive/folders/1hItkqGGX2ut9FMslTrxQV5GahbHYqT7F)**.

6. **Other sections follow**: adding bones to clothes and lekku, even physics, auto-hooking weapons to hands, etc.



That's as far as player and non-player characters and armor gear is concerned. For other types of items (weapons, environments, architecture, etc.) we are reduced to manually locating them and their associated materials data. We are (slowly) filling this Wiki with guides about that.

**So, let's go through the steps in detail:**

## NEXT PAGE: [Installing ExtracTOR and extracting SWTOR's game assets](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Installing-ExtracTOR-and-extracting-the-game-assets)