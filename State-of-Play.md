# State of Play November 2024


## New:

* ## Blender 4.3 breaks our SWTOR materials-processing tools! Stay on 4.2 or older.
  **4.3 fully deprecates SWTOR-style clip opacity, so, we have to implement it via nodes, which will take a liitle while**. That said, **you can open 4.2 projects in 4.3** and the existing SWTOR materials will work.


  Remember that **you can install as many versions of Blender you want at once**: each major/minor version of Blender (3.5, 3.6, 4.0, etc.) keeps its own preferences and add-ons completely separate, so, they don't interfere with each other.





* ## New tool: [ExtracTOR](https://github.com/UltimaKaosXIII/extracTOR).
  **Meant to replace Slicers GUI**, it's a pure game assets extractor app by fellow slicer **[UltimaKaosXIII](https://github.com/UltimaKaosXIII)** that spares us the complications of the former tool. **You can take advantage of it already while we update these guides**.





* ## Use the ZG SWTOR Tools versions of the Area and Character Assembler instead of their stand-alone add-ons.
  We still have to backport the more up-to-date ZG code to the stand-alones, but work is piling up 😑.



---

## General:

* ## Modding tools don't work yet with SWTOR 64 bits.

  We posted a **[Modding Status Report](https://discord.com/channels/751218867258392696/751219834104315966/1172001159586795602)** in the #modding channel. This is going to take quite long, so, please be patient. If you feel you are competent enough to colaborate on coding (serious callers only 🙂) please signal us so and we'll unlock the channel.





* ## SWTOR 64-bit (Game Update 7.2.1 onwards) and our tools and Blender Add-ons

  They are almost but not yet fully compatible with files extracted from SWTOR Game Update 7.2.1 (SWTOR 64-bit) or higher:

  * **Slicers GUI is usable: you have to install the appropriate version for 32 or 64 bit assets extraction. As processing ("Locate" tool) PC and NPC data folders is this bit buggy at the moment, we recommend using the [SWTOR Character Assembler Add-on](https://github.com/SWTOR-Slicers/SWTOR-Character-Assembler) or its equivalent in the [ZG SWTOR Tools Add-on](https://github.com/SWTOR-Slicers/ZG-SWTOR-Tools) for this, instead. The guides have been updated to reflect that**.  
    
    Its GR2 Viewer tool doesn't work. We recommend using **Jedipedia.net's [File reader](https://swtor.jedipedia.net/reader)** instead.

  * **The .gr2 Importer Addon is almost there: it imports objects and skeletons, and applies materials correctly, but the handling of animations from SWTOR 64 bits is yet to be solved (it's a difficult one).**  
      
    **It can import older SWTOR 32-bit animation files, though**. If you need those, you can grab them from **[here](https://drive.google.com/drive/folders/1hItkqGGX2ut9FMslTrxQV5GahbHYqT7F)**, already extracted and ready to be used (they are an old 32 asset extraction's `resources\anim` folder. Place them somewhere outside your current `resources` folder to avoid accidental overwriting when updating an extraction with new Game Update stuff.

