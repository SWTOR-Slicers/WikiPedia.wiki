# State of Play May 2024

## We are now compatible with the recently released [Blender 3.6.12 LTS](https://www.blender.org/download/lts/3-6/).

* There was a **Blender bug** that was making our SWTOR Shaders lose their custom panel UI (it showed up empty of inputs upon undo or reload). This started happening in Blender 3.6.8 and just now **[3.6.12](https://www.blender.org/download/lts/3-6/)** has corrected that.

* 4.0.x worked correctly, but the bug resurfaced in 4.1.0. **4.1.1 solved it again**. That means that **projects started in up to 3.6.7 or in the new 3.6.12 ought to be openable in 4.0.x and 4.1.1**.

* We are going to try tidying up **[our 4.0.x-compatible beta of the .gr2 Importer Add-on](https://github.com/SWTOR-Slicers/Granny2-Plug-In-Blender-2.8x/tree/Blender-4.x-support)** so that, at the very least, we can fully support 4.0.x.

* Known changes in 4.1's BMesh API affect the construction of the objects. We aren't sure how we are meant to use the new means available, so, that will take a while.

Most other tools: Character and Area Assemblers, etc., depend on the .gr2 importer to work. They are being checked for any gotchas.

Remember that **you can install as many versions of Blender you want at once**: each major/minor version of Blender (3.5, 3.6, 4.0, etc.) keeps its own preferences and add-ons completely separate, so, they don't interfere with each other. You can prep SWTOR projects on 3.6.7 and open them in 4.0 or 4.1. **What you can't do is have, say, a 3.6.11 and a 3.6.12 side by side: installing a higher third number version will fully replace a lower one**.


## Modding tools don't work yet with SWTOR 64 bits.

We've posted a **[Modding Status Report](https://discord.com/channels/751218867258392696/751219834104315966/1172001159586795602)** in the #modding channel. This is going to take quite long, so, please be patient. If you feel you are competent enough to colaborate on coding (serious callers only :slight_smile:) please signal us so and we'll unlock the channel.


## New version and guide of the SWTOR Terrain Extractor command line executable.

For converting SWTOR height maps to terrain objects that our Area Assemblers can read. Check the guide **[here](SWTOR-Terrain-Extractor)**.


## SWTOR 64 bits (Game Update 7.2.1 onwards) and our tools and Blender Add-ons

They are almost but not yet fully compatible with files extracted from SWTOR Game Update 7.2.1 (SWTOR 64 bit) onwards:

* **Slicers GUI is usable: you have to install the appropriate version for 32 or 64 bit assets extraction. As processing ("Locate" tool) PC and NPC data folders is this bit buggy at the moment, we recommend using the [SWTOR Character Assembler Add-on](https://github.com/SWTOR-Slicers/SWTOR-Character-Assembler) or its equivalent in the [ZG SWTOR Tools Add-on](https://github.com/SWTOR-Slicers/ZG-SWTOR-Tools) for this, instead. The guides have been updated to reflect that**.  
  
  Its GR2 Viewer tool doesn't work. We recommend using **Jedipedia.net's [File reader](https://swtor.jedipedia.net/reader)** instead.

* **The .gr2 Importer Addon is almost there: it imports objects and skeletons, and applies materials correctly, but the handling of animations from SWTOR 64 bits is yet to be solved (it's a difficult one).**  
    
  **It can import older SWTOR 32 bit animation files, though**. If you need these, you can extract them from SWTOR's .tor files previous to the Game Update (which you can download from **[here](https://drive.google.com/drive/folders/1ZkBNz1cK_IXBxBd4OIYL1jRImnnfHXKW?usp=sharing)**. You'll need to use an **[older version of Slicers GUI, 1.11.1](https://github.com/Tormak9970/Slicers-GUI/releases/tag/v1.11.1)**, to do the extraction, though.
  
  (Only the .tor files with an "anim" in their names are needed, and they can be processed by placing them in some folder, selecting it as Slicers GUI's "Assets Folder", and using the "All" preset on them).

