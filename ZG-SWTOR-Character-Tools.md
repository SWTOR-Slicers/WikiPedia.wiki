This panel holds the SWTOR Character Assembler.


---

- [Character Assembler.](#character-assembler)
  - [Requirements.](#requirements)
  - [Features.](#features)
  - [Limitations.](#limitations)
  - [Importing options.](#importing-options)
  - [About multiple importings in a same Blender project.](#about-multiple-importings-in-a-same-blender-project)

---

# Character Assembler.

![Alt text](images/zg_swtor_tools_subpanel_character.png)

This tool combines the functionality of the **[Slicers GUI Tool](https://github.com/SWTOR-Slicers/Slicers-GUI)**'s Locate feature and the **[.gr2 Importer Add-on](https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x)**'s Character Importer as an automated one-button process.

(It also exists as a stand-alone Add-on: the [SWTOR Character Assembler](https://github.com/SWTOR-Slicers/SWTOR-Character-Assembler))

## Requirements.

* **A SWTOR assets extraction** performed via Slicers GUI (with either the "Dynamic" or "All" presets) or EasyMYP. It can work with assets from both the deprecated 32 bit version of SWTOR or the current 64 bit one (**for the time being, its additional skeletons-handling features only work with 32 bit skeletons**, which can be used alongside the 64 bit assets, anyway).

* **TORCommunity.com's Character Designer-exported description folders**, or non-Creature-type NPCs ones exported from its NPC database.

  (TORC is down at the moment, sadly 🙁. We keep a stash of such NPC files in our Discord for times like these).  
  
* **THERE'S NO LONGER THE NEED TO PROCESS THE FOLDERS WITH SLICERS GUI'S LOCATE FEATURE**. It's the whole point of this new tool 🙂.


## Features.

The Character Assembler:

* **Fills a Player Character/NPC's description folder** (exported by TORCommunity.com's Character Designer or the NPC database) **with all the game assets required for assembling them in Blender**.
  
  **It gathers the character or NPC's skeleton rig, too**, saving it inside a "skeleton" folder next to "models" and "materials".

  It solves some long lingering issues, such as placing the typically **missing "black.dds" texture map** in our SWTOR asset extractions if detected as missing.  

  It also gathers some maps that weren't being covered by Slicers GUI:
  * **DirectionMaps**, that can be used by the Creature, SkinB, and HairC Shaders to produce anisotropic-like speculars.
  
  * **WrinklesMaps**, meant to be used in heads' SkinB Shaders to animate facial wrinkles. Our version of SWTOR's skin shader for Blender doesn't support them yet, but some experiments are being carried in order to implement their use).

* **Under the hood, the tool calls Darth Atroxa's .gr2 Importer Add-on's Character Import feature** to assemble the character. It should be pointed out that this means this tool has the same limitations regarding Creature-type (single mesh) NPCs, and its current lack of support for SWTOR 64 bit's skeletons and other file types.
  
* It adds a series of "quality of life" options to the process, such as **collecting armor parts by their in-game names**.
  
* **It reports its progress and errors through Blender's Console**. It is recommended to keep it open to check for any error message, as it lists all the files it detects and copies, showing if any entry is malformed or leads to a missing file.

## Limitations.

* **The old limitation of requiring setting a 'resources' folder even if a character's assets were already collected in some previous session has been eliminated**. That said, this means that any missing asset (objects, textures, or material definition files) will produce an error and cancel the importing process. The solution is, of course, to set the 'resources' folder to let it gather the missing assets, or get them and put them manually into the character's relevant subfolders). 



## Importing options.

* **Gather Assets Only**: it only locates and copies the asset files to the character folder, without importing them.
  
* **Don't Overwrite Assets**: if an asset already exists in the folder, it preserves it instead of overwriting it. Useful if the files in the folder have been modified in some manner, such as retouching a texture, without changing the name (you *should* change the name when doing something like that).
  
* **Collect By In-Game Name**: it places each armor part's objects inside a Collection named after the armor's in-game name (say, "Canderous Ordo's Vest"). It does that by finding a `presets.json` file inside the character's folder. If unchecked, it just places all the objects in a common Collection named after the character folder's name.
  
* **Import Armor Gear Only**: discards the non armored body parts, expediting the creation of multiple sets of armor for a same character (take into account that there is armor that includes skin materials to simulate areas where the skin is exposed: those are considered armored body parts).
  
* **Import Rigging Skeleton**: imports the character's skeleton, without binding the character's objects to it. **TAKE INTO ACCOUNT THAT THE .GR2 IMPORTER ADD-ON ISN'T COMPATIBLE WITH SWTOR 64 BIT'S SKELETONS YET**. Don't use this option and the next one until that has been solved. It works with SWTOR 32 bit's skeletons, though. Replacing the relevant folder in the "resources" folder with the older one would solve the issue for the time being.
  
* **Bind Objects To Skeleton**: binds the character's objects to the imported skeleton.

Typical result of a character import with the default settings:

![Alt text](images/zg_swtor_char_tools_charassembler_020.png)

## About multiple importings in a same Blender project.

As the text following the options checkboxes points out, it is advisable to rename the imported character's objects and materials in some fashion, as that will allow for importing more characters or armor gear sets in the same project while avoiding objects and materials' naming conflicts (the .gr2 Importer Add-on which is doing the heavy lifting underneath doesn't cater to those, so, it's something we have to take care for by ourselves).

If we keep a single import result per Blender project, this renaming isn't strictly necessary for combining already imported characters in a new scene: Blender, when combining assets (via appending, linking, or its Asset catalog equivalents), uses ".00x" suffixes to avoid naming conflicts. Of course, the result of that is rather untidy, so, it's still convenient to rename things.

For that, there is a **Prefixer tool** in the SWTOR Misc. Tools section that allows us to select objects in both the 3D View and the Outliner (including Collections) and prefix their names with, say, the character's name. **It is smart enough to prefix the names of the materials assigned to those objects, too**.