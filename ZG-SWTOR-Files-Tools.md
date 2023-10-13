
Here we group any tools that involve importing files. Although those should logically be in Blender's Import menu, that one is crowded enough, and having them all grouped here gives a certain clarity to them.

At the moment, the only one available is the Character Assembler (that also exists as a standalone Addon).

---

- [SWTOR Character Assembler](#swtor-character-assembler)
  - [Requirements](#requirements)
  - [Features](#features)
  - [Limitations](#limitations)
  - [Importing options](#importing-options)
  - [About multiple importings in a same Blender project](#about-multiple-importings-in-a-same-blender-project)

---

![Alt text](images/zg_swtor_tools_files_tools.png)

---

# SWTOR Character Assembler

This tool combines the functionality of the **[Slicers GUI Tool](https://github.com/SWTOR-Slicers/Slicers-GUI)**'s Locate feature and the **[.gr2 Importer Addon](https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x)**'s Character Importer as an automated one-button process.

## Requirements

* **A SWTOR assets extraction** performed via Slicers GUI (with either the "Dynamic" or "All" presets) or EasyMYP. It can work with assets from both the deprecated 32 bit version of SWTOR or the current 64 bit one.

* **TORCommunity.com's Character Designer-exported folders**, or non-Creature-type NPCs ones exported from its NPC database (which is down at the moment, sadly 🙁).  
  
* **THERE'S NO NEED TO PROCESS THE FOLDERS WITH SLICERS GUI'S LOCATE FEATURE**. It's the whole point of this new tool 🙂.


## Features

The SWTOR Character Assembler:

* Fills a Player Character/NPC's folder (exported by TORCommunity.com's Character Designer or the NPC database) with all the game assets required for assembling them in Blender.
* 
  **It gathers the character or NPC's skeleton rig**, saving it inside a "skeleton" folder next to "models" and "materials".

  It solves some long lingering issues, such as placing the typically **missing "black.dds" texturemap** in our SWTOR asset extractions if detected as missing.  

  It also gathers some maps that weren't being covered by Slicers GUI:
  * **DirectionMaps**, that can be used by the Creature, SkinB, and HairC Shaders to produce anisotropic-like speculars.
  
  * **WrinklesMaps**, meant to be used in heads' SkinB Shaders to animate facial wrinkles. Our version of SWTOR's skin shader for Blender doesn't support them yet, but some experiments are being carried in order to implement their use).

* Under the hood, the tool calls Darth Atroxa's .gr2 Importer Addon's Character Import feature to assemble the character. It should be pointed out that this means this tool has the same limitations regarding Creature-type (single mesh) NPCs, and some bugs importing body and armor parts with two materials, such as underwear ones (the latter seems to be solved and is waiting for a revision before release).
  
* It adds a series of "quality of life" options to the process, such as collecting armor parts by their in-game names.
  
* **It reports its progress and errors through Blender's Console**. It is recommended to keep it open to check for any error message, as it lists all the files it detects and copies, showing if any entry is malformed or leads to a missing file.

## Limitations

* At the moment, the tool always requires the presence of a "resources" folder even if the character folder has all its assets already fully gathered from some previous use. We are looking at ways to avoid that.



## Importing options

* **Gather Assets Only**: it only locates and copies the asset files to the character folder, without importing them.
  
* **Don't Overwrite Assets**: if a located asset already exists in the folder, it preserves it instead of overwriting it. Useful if the files in the folder have been modified in some manner, such as retouching a texture, without changing the name (you *should* change the name when doing something like that).
  
* **Collect By In-Game Name**: it places each armor part's objects inside a Collection named after the armor's in-game name (say, "Canderous Ordo's Vest"). It does that by finding a `presets.json` file inside the character's folder. If unchecked, it just places all the objects in a common Collection named after the character folder's name.
  
* **Import Armor Gear Only**: discards the non armor-body parts of the character, expediting the creation of multiple sets of armor for a same character.
  
* **Import Rigging Skeleton**: imports the character's skeleton, without binding the character's objects to it. **TAKE INTO ACCOUNT THAT THE .GR2 IMPORTER ADDON ISN'T COMPATIBLE WITH SWTOR 64 BIT'S SKELETONS YET**. Don't use this option and the next one until that has been solved. It works with SWTOR 32 bit's skeletons, though. Replacing the relevant folder in the "resources" folder with the older one would solve the issue for the time being.
  
* **Bind Objects To Skeleton**: binds the character's objects to the imported skeleton.

## About multiple importings in a same Blender project

As the text following the options points out, it is advisable to rename the imported character's objects and materials in some fashion, as that will allow for importing more characters or armor gear sets in the same project while avoiding objects and materials' naming conflicts (the .gr2 Importer Addon which is doing the heavy lifting underneath doesn't cater to those, so, it's something we have to take care for by ourselves).

For that, there is a Prefixer tool in the ZGSWTOR Misc. Tools section that allows one to select objects in both the 3D View and the Outliner (including Collections) and prefix their names with, say, the character's name, and is smart enough to prefix too the names of the materials assigned to those objects.