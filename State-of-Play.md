# State of Play July 2024

---

## We are now compatible with [Blender 4.0.2](https://download.blender.org/release/Blender4.0/).

* Blender 4.1 introduced some important changes in its API that we are still dealing with (they are documented in the .gr2 Importer Add-on's README and Wiki entry). In the meantime, projects started in 3.6 or 4.0 can be opened in 4.1 and 4.2 (which brings changes of its own).

  Remember that **you can install as many versions of Blender you want at once**: each major/minor version of Blender (3.5, 3.6, 4.0, etc.) keeps its own preferences and add-ons completely separate, so, they don't interfere with each other. You can prep SWTOR projects on 3.6.7 and open them in 4.0 or 4.1. **What you can't do is have, say, a 3.6.11 and a 3.6.12 side by side: installing a higher third number version will fully replace a lower one**.


## New versions of the .gr2 Importer and ZG SWTOR Tools' Add-ons.
* **Both of them sport new features** (maybe too many, in the former's case 🤔).
* **We are in the process of updating the Area and Character Assembler Add-ons. Until we finish them, please use their versions inside the ZG SWTOR Tools, instead**.


## New version of the SWTOR Terrain Extractor command line executable.

* Solves the gaps between terrain patches issue.

---

## Modding tools don't work yet with SWTOR 64 bits.

We posted a **[Modding Status Report](https://discord.com/channels/751218867258392696/751219834104315966/1172001159586795602)** in the #modding channel. This is going to take quite long, so, please be patient. If you feel you are competent enough to colaborate on coding (serious callers only :slight_smile:) please signal us so and we'll unlock the channel.




---

## SWTOR 64-bit (Game Update 7.2.1 onwards) and our tools and Blender Add-ons

They are almost but not yet fully compatible with files extracted from SWTOR Game Update 7.2.1 (SWTOR 64-bit) or higher:

* **Slicers GUI is usable: you have to install the appropriate version for 32 or 64 bit assets extraction. As processing ("Locate" tool) PC and NPC data folders is this bit buggy at the moment, we recommend using the [SWTOR Character Assembler Add-on](https://github.com/SWTOR-Slicers/SWTOR-Character-Assembler) or its equivalent in the [ZG SWTOR Tools Add-on](https://github.com/SWTOR-Slicers/ZG-SWTOR-Tools) for this, instead. The guides have been updated to reflect that**.  
  
  Its GR2 Viewer tool doesn't work. We recommend using **Jedipedia.net's [File reader](https://swtor.jedipedia.net/reader)** instead.

* **The .gr2 Importer Addon is almost there: it imports objects and skeletons, and applies materials correctly, but the handling of animations from SWTOR 64 bits is yet to be solved (it's a difficult one).**  
    
  **It can import older SWTOR 32-bit animation files, though**. If you need those, you can grab them from **[here](https://drive.google.com/drive/folders/1hItkqGGX2ut9FMslTrxQV5GahbHYqT7F)**, already extracted and ready to be used (they are an old 32 asset extraction's `resources\anim` folder. Place them somewhere outside your current `resources` folder to avoid accidental overwriting when updating an extraction with new Game Update stuff.

