# SWTOR Character Assembler Add-on

**This Blender Add-on allows for the processing of [TORCommunity.com's Character Designer](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Using-TORCommunity-Character-Designer)'s .zipped SWTOR characters folders directly from Blender.**

**It combines the previous two-steps functionality of the [Slicers GUI Tool](https://github.com/SWTOR-Slicers/Slicers-GUI)'s Locate feature and the [.gr2 Importer Add-on](https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x)'s Character Importer as an automated one-button process. It also comes with a quick Objects / Materials / Collections prefixer to be able to do multiple imports in a single Blender project, and with a Materials converter to facilitate (to a little extent) baking operations for exporting SWTOR characters to other apps.**


![Alt text](images/swtor_char_assembler_010.png)

## **[Download the Add-on's latest release](https://github.com/SWTOR-Slicers/SWTOR-Character-Locator/releases/latest)**

## Requirements:
* **An enabled ["Modern" .gr2 Importer Add-on](https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x)**, as this one calls it to execute the actual character importing and assembling.
* **A SWTOR assets extraction** performed via Slicers GUI (with either the "Dynamic" or "All" presets) or EasyMYP.
* **TORCommunity.com's Character Designer-exported (unzipped) folders**, or non-Creature-type NPCs ones exported from its NPC database (which is down at the moment, sadly 🙁. We keep a stash of those in our Discord server, though).  
* **THERE'S NO NEED TO PROCESS THE FOLDERS WITH THE SLICERS GUI'S LOCATE FEATURE**. It's the whole point of this new Add-on 🙂.
## Features
The SWTOR Character Assembler:
* Fills a Player Character/NPC's folder (exported by TORCommunity.com's Character Designer or NPC database) with all the game assets required for assembling them in Blender.  
  
  **It gathers the character or NPC's skeleton rig**, saving it inside a "skeleton" folder next to "models" and "materials". **WARNING: we aren't yet compatible with SWTOR 64 bit (Game Update 7.2.1 onwards)'s skeletons**. This Add-on can work with skeletons from assets extractions previous to Game Update, though.

  It solves some long lingering issues, such as placing the typically **missing "black.dds" texturemap** in our SWTOR asset extractions if absent.  

  It also gathers some maps that weren't being covered by Slicers GUI:
  * **DirectionMaps**, that can be used by the Creature, SkinB, and HairC Shaders to produce anisotropic-like speculars.
  * **WrinklesMaps**, meant to be used in heads' SkinB Shaders to animate facial wrinkles. Our version of the shader doesn't support them yet, but some experiments are being carried in order to implement their use).


* Under the hood, the Add-on calls Darth Atroxa's .gr2 Importer Add-on's Character Import feature to assemble the character. It should be pointed out that this means this Add-on has the same limitations regarding Creature-type (single mesh) NPCs, and some bugs importing body and armor parts with two materials, such as underwear ones (the latter seems to be solved and is waiting for a revision before release).

* **It reports its progress and errors through Blender's Console**. It is recommended to keep it open to check for any error message, as it lists all the files it detects and copies, showing if any entry is malformed or leads to an inexistent file.

* It adds a series of "quality of life" options to the process, such as collecting armor parts by their in-game names.

* Also, it comes with an **Items Prefixer**: it allows for adding a prefix to any item selected in the 3D View or the Outliner, including any Collections. What's more, it's smart enough to prefix any selected object's materials without needing to explicitly select them, too, plus any skeleton's internal data-block. Doing this to the results of a character import lets us make all those names unique enough **to be able to import several characters to the same Blender project** (for example, different sets of armor) without making an utter mess of their materials.  
  
  (If our renaming needs are more complex than that, then it's Blender's own Batch Renaming tool's turn. Just remember that it is crucial that the Materials are renamed, too, not just the objects)

* Finally, **it includes a Material converter to help baking the character's textures** into something we can export to other apps.
  
  The SWTOR shaders from the modern version of the .gr2 Importer Add-on are quite faithful to the game's ones, but to achieve that they reproduce the way SWTOR calculates certain material attributes, which doesn't work well with Blender's baking workflow.

  The older, "Legacy" version of the shaders wasn't as good, but happened to be more baking-friendly. So, we've included this simple converter: it converts every material in the Blender project that uses any of the basic SWTOR shaders (Uber, Creature, Garment, SkinB, Eye, HairC), and adds a texturemap node set as the Active node in the material, with a preloaded blank image, set to the resolution of the material's diffuse map. With such setup, one can just select the character's objects, set the baking parameters, and fire it up.

  It should be pointed out that this conversion works for any type of SWTOR objects, not just character ones. On the other hand, there are some other SWTOR shaders that we've added rather recently, such as AnimatedUV, that aren't covered yet.
  


## Importing options
The Add-on's importing options are:
* **Gather Assets Only**: it only locates and copies the asset files to the character folder, without importing them.
* **Don't Overwrite Assets**: if a located asset already exists in the folder, it preserves it instead of overwriting it. Useful if the files in the folder have been modified in some manner, such as retouching a texture, without changing the name (you *should* change the name when doing something like that).
* **Collect By In-Game Name**: it places each armor part's objects inside a Collection named after the armor's in-game name (say, "Canderous Ordo's Vest"). It does that by finding a `presets.json` file inside the character's folder. If unchecked, it just places all the objects in a common Collection named after the character folder's name.
* **Import Armor Gear Only**: discards the non armor-body parts of the character, expediting the creation of multiple sets of armor for a same character.
* **Import Rigging Skeleton**: imports the character's skeleton, without binding the character's objects to it. **As the current .gr2 Importer Add-on isn't compatible yet with SWTOR 64 bits, this option will fail unless the skeletons subfolder in the game assets extraction is replaced with one coming from an older, 32 bits SWTOR extraction**.
* **Bind Objects To Skeleton**: binds the character's objects to the imported skeleton.

## Installation
The installation process is the typical for any standard Blender Add-on: in Preferences > Add-Ons, install the Add-on's .zip file, and then enable it by ticking its checkbox. The Add-on will be available in the 3D Viewport's Sidebar as a "SWTOR Character Tools" tab.

In order to work, it requires us to set the path to a SWTOR assets extraction's `resources` folder. We do that in its Preferences panel.

![Alt text](images/swtor_char_assembler_020.png)

If not set, the Add-on's Status information will tell us what is missing, and set the affected tools to red. Generally, the tools' tooltips will explain what they do and what their requisites are.

![Alt text](images/swtor_char_assembler_030.png)

## Operation

To import our character, we just click on the `Select 'paths.json' File` button and do just that. **Remember: don't select the `IMPORT_THIS.json` file**: that one is for loading a character back into TORCommunity.com's Character Designer to let us keep on tinkering with it.

![Alt text](images/blender_autoassembling_20.png)

Processing the character is a matter of a couple of seconds.

(Something to take into account: SWTOR objects are all scaled down to a 10% of their real world counterparts. If you happen not to have deleted Blender's default cube, your character might have ended up inside it 😅)

![Alt text](images/blender_autoassembling_25.png)

With the default settings, the results are somewhat tidier than the plain .gr2 Importer Add-on's, as this one is able to read the TORCommunity.com Character Designer preset stored in the folder, which happens to hold the in-game names of the armor gear. This is an example of those results, with a main Collection named after the character's folder name as saved from TORC's Character Designer, and with each armor piece's objects collected by in-game name, plus a BODY Collection holding any non-armored bodypart (typically the head at the very least).

![Alt text](images/swtor_char_assembler_045.png)


## Baking-friendly Material Converter

As for the Material converter, this is an example of what happens when applied. The modern SWTOR shader is converted to a baking-*friendlier* Legacy version, and a image texturemap node is created alongside and set as the active node, so that it receives the texture baked for this material when the objects using it are selected and a bake is launched.

(We know this is a very minimal help, as baking tools go. Ideally, it would automate baking each texture type and doing a final Principled BSDF Shader replacement, leaving the model ready for a FBX export. That's being thought about, but it'll take time)

![Alt text](images/swtor_char_assembler_050.png)

We recommend being careful when thinking about saving the project after doing the conversion. It's maybe better to do the baking on a duplicate, as the original modern materials will disappear after saving because of becoming unused ("zero users", in Blender's parlance).

(The Legacy shaders that this Add-on uses for the conversion are stored as a .blend file inside the Add-on's folder. Those could be retouched manually, if you want to. As long as the names of the template materials, shader nodegroups, and their inputs, are preserved, the Converter tool will be able to deal with any changes to their internals)


## Limitations

* **At the moment, this Add-on requires to have the "resources" folder always available to it**, which shouldn't be necessary when dealing with a character folder that has been processed sometime in the past already (and, so, has all the necessary assets gathered inside). We'll solve that in some newer release.

  Darth Atroxa's .gr2 Importer Add-on (which this one calls under the hood) doesn't have this limitation, so, one can use it directly if in a pickle. It's at File > Import > SW:TOR (.JSON). That said, it lacks the little extras such as the organization into Collections by in-game names.

* **Be careful when doing multiple character imports in a same Blender project**. SWTOR recycles lots of objects and materials, which means that the chance of importing new elements that have the same names as previous ones is almost assured, messing things up.

  To avoid that, the Add-on comes with an **Items Prefixer**: it lets us add a prefix to any item selected in the 3D View or the Outliner, including any Collections. What's more, **it's smart enough to prefix any selected object's materials without needing to explicitly select them, too, plus any skeleton's internal data-block**. Doing this to the results of a character import lets us make all those names unique enough **to be able to import several characters to the same Blender project** (for example, different sets of armor) without making an utter mess of their materials.

  (If our renaming needs are more complex than that, then it's Blender's own Batch Renaming tool's turn. Just remember that **it is crucial that the Materials are renamed, too**, not just the objects)

  **In general, do one Blender project per character, and be careful to give unique names to everything**. When creating scenes combining several characters, just append or link them from those individual projects: if any naming conflict happens at that stage, Blender will do its usual .001, .002., etc.-suffixing dance and everything will be okay.


**This Add-on reports its progress and errors through Blender's Console**. If anything goes wrong, we can use Window > Toggle System Console to be able to retry and check for any error message: the Add-on lists all the files it detects and copies, letting us see if any entry in the paths.file is malformed or leads to an inexistent file.

## Importing options
The Add-on's importing options are:
* **Gather Assets Only**: it only locates and copies the asset files to the character folder, without importing them.
* **Don't Overwrite Assets**: if an asset already exists in the folder, it preserves it instead of overwriting it. Useful if the files in the folder have been modified in some manner, such as retouching a texture, without changing the name (you *should* change the name when doing something like that).
* **Collect By In-Game Name**: it places each armor part's objects inside a Collection named after the armor's in-game name (say, "Canderous Ordo's Vest"). It does that by finding a `preset.json` file inside the character's folder. If unchecked, it just places all the objects in a common Collection named after the character folder's name.
* **Import Armor Gear Only**: discards the non armor-body parts of the character, expediting the creation of multiple sets of armor for a same character.
* **Import Rigging Skeleton**: imports the character's skeleton, without binding the character's objects to it. **WARNING: remember we aren't compatible with SWTOR 64 bit's skeletons just yet**. Unless you replace the skeletons subfolder in the resources folder with one from an older SWTOR, don't tick this checkbox.
* **Bind Objects To Skeleton**: binds the character's objects to the imported skeleton. Ditto on SWTOR 64 bit's issues.