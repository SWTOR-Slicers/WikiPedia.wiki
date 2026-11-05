# State of Play November 2026
## New

* ### New SWTOR IO Tools Blender add-on. Test the Beta release!
  **[SWTOR IO Tools](https://github.com/UnconventionalError/SWTOR-Import-Export-Tools/releases)** is a new Blender add-on that puts under a single umbrella vastly improved versions of our tools. We expect it to replace both **Darth Atroxa's** [**.gr2 importer add-on**](https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x) and separate tools like the [**ZG SWTOR Tools**](https://github.com/SWTOR-Slicers/ZG-SWTOR-Tools)' **Area and Character Assemblers**.

  This new add-on provides:
  * Improved .gr2 object and skeletons import.
  * **Cloth physics!**
  * **64 bit animations!**
  * Conventional SWTOR materials (no custom panels, .blend template file-based for easy maintenance) that are far easier to modify and customize. Smart to conventional materials converter. The old smart materials are still available. New supported materials!
  * **Character Assembler** that grabs the assets directly from a game asset extraction. 
  * **Area Assembler** that imports and textures terrain patches, scatters objects (grass, rocks, etc.), and many other improvements.
  * fxspec-defined objects import (decorations, etc.).
  * Etc.

    (.gr2 export for modding isn't tested yet, specially because it intends to support attachments)

  **Fellow Slicer Crunch (AKA [UnconventionalError](https://github.com/UnconventionalError)) has been working on this for months**, with help from Jedipedia.net developer **C-3PO**, contributions by **Captn. Koda**, and others. We hope to be able to deprecate the older tools (which we'll keep around for those who still need them: people who have built their own tools around them, modders, and those that can't run Blender 4.5 and higher), and create new ones around this add-on.

  You can download the latest versions [here](https://github.com/UnconventionalError/SWTOR-Import-Export-Tools/releases). It can coexist with the .gr2 Importer and with the ZG Tools in a same Blender installation, but only one of the two sets can be enabled at once to avoid issues. Please disregard the new add-on's ReadMe, as for now it is a copy of the original one and needs a full rewrite.

* ### About TORCommunity.com and its Character Designer.
  Its owner transplanted the site to a new server, so, TORC is now downraight zippy 🙂. BUT:
  * **The Character Designer didn't survive the move**.
  * **The site's data is still stuck in Game Update 7 or older**.

  The NPC database's exporters still work, but at this moment it's better to use Jedipedia.net's ones: they are up-to-date and compatible with both the ZG SWTOR Tools' Character Assembler and the new SWTOR IO Tools' one.

  There is hope that TORC can eventually be updated, but it would involve a considerable amount of work. So, for the time being and the foreseeable future, we must live without its Character Designer.

  There are two provisional solutions to this:

* **Player Characters (PC)**:
  
  1. **The next most user-friendly tool is fellow slicer [jecand1mixer's JC SWTOR Tools Blender Add-on](https://github.com/jecandone/JC-SWTOR-Tools)**.  

      It provides a PC Designer tool with sliders that replicate the game's Appearance Booth's ones, plus armor, dyes, and NPC importers. It's been recently updated to be up to date with the game's latest gear offerings.
  
      **Its only limitation is that it has to run on[ Blender 3.6 LTS](https://www.blender.org/download/lts/3-6/) only**. That's not that terrible an issue: we can install several Blender versions at once (I have seven, because *reasons* 😭), and each keeps its own preferences and add-ons. So, one could assemble a PC in 3.6.23 LTS, save the project, and open it or append it to a 4.5 LTS one.

      (Note that **it requires to install the [ZG SWTOR Tools and .gr2 Importer Add-ons](https://github.com/SWTOR-Slicers/ZG-SWTOR-Tools/releases/latest), too**)

  2. Then there's **the manual route**, using guides such as [**Understanding In-Game Head Slider Values**](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Understanding-In-Game-Head-Slider-Values), or learning to use **Jedipedia's [File Reader](https://github.com/SWTOR-Slicers/WikiPedia/wiki/Jedipedia-File-Reader)** (Why Not Both&trade;😏, et cetera).

* **Non Player Characters (NPC)**:  
  Fortunately, **the NPC situation is mostly solved: through Jedipedia.net**.  
  
  Fellow slicer **Crunch**, with help from **C-3PO** (Jedipedia.net's owner), has been working on improving the site's export features. We now have, in Jedipedia's NPCs pages, a button in their Appearance panels (next to its "3D Model Viewer" title) that exports JSON data compatible with our Character Assemblers.  
  
  **The ZG SWTOR Tools and .gr2 Import Add-ons have been updated to accept these Jedipedia JSON files, too. Please [download their latest versions](https://github.com/SWTOR-Slicers/ZG-SWTOR-Tools/releases/latest)**.

We know that we will need a better Player Character export and assembling solution, able to keep pace with the game's updates. We are looking at options.


### Custom shaders showing up as black in Blender 5.x:

The ZG SWTOR Tools's "custom shaders" (a variation of our shaders that make tinkering easier and also add some extras) used a trick for feeding normals to DirectionMaps in an almost circular way that 5.0 rejects (a noodle goes from the shader's output to the DirectionMap texturemap node's vector input), showing the material as black. It's been corrected for new conversions, but **old projects opened in 5.x need those circular noodles to be deleted**.

## About Blender versions, support, and related:

* **We only "officially" support [LTS (Long Time Support) versions of Blender](https://www.blender.org/download/lts/) for our tools** : that is, Blender **3.6 LTS**, **4.2 LTS**, and **4.5 LTS**, so far. **5.2 LTS was released very recently**. It didn't seem to break anything.
  
  **Before asking for help, make sure that the versions you use have been updated to their latest minor number versions** (the version's third number. For example, 3.6.**23** is the last 3.6.x ever released. Some early minor versions had a bug that broke our shaders.

* **If you are on 4.0.x or 4.1.x, see if you can move to 4.2 or higher**, as those two series were extremely transitional and problematic (the bug that broke our shaders reappeared in 4.1).

**Remember that you can have several Blender versions at once in your computer: they keep their settings and add-ons isolated from each other.**